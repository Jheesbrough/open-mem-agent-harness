# The Signal channel (optional)

Part of the [harness specification](../SPEC.md#the-signal-channel-optional).

Signal has no bot interface. The agent has a Signal number of its own, and the
account lives in a separate daemon: `signal-cli`, run behind the
`signal-cli-rest-api` wrapper. The Signal channel talks to that daemon. It
never speaks the Signal protocol itself.

The number must be the agent's own. Linking the daemon as a second device on
somebody else's account would make the agent be that person.

A Signal number can be guessed, so nothing from outside the allowlist reaches
the session, in a direct message or a group. A group is written to only while
someone on the allowlist is in it.

The channel implements the contract in [channels](channels.md). The fields it
fills on an inbound message are listed in
[what each channel fills on an inbound message](interfaces.md#what-each-channel-fills-on-an-inbound-message).

## What the daemon expects

Everything in this section belongs to `signal-cli-rest-api` or to `signal-cli`
and is fixed. It was written against the wrapper's interface and
`signal-cli`'s JSON-RPC interface as documented in December 2026, with the
wrapper run from its latest release at that time. Check each call and field
against their current documentation before building. The wrapper has changed
its answers between releases, and the channel reads every shape it has seen.

The wrapper is run in its JSON-RPC mode with manual receive. In manual receive
the daemon fetches from Signal only while a client is subscribed, so messages
wait at Signal while the harness is down and a restart delays a message
instead of losing it.

There are three ways in, all on the same machine:

| Way | Address setting | Used for |
|---|---|---|
| A websocket on the wrapper | `[modules.signal] daemon` | Everything that arrives |
| REST on the wrapper | `[modules.signal] daemon` | Sending, reactions, typing, groups, profile, installing a sticker pack, fetching a received file |
| The daemon's own JSON-RPC socket | `[modules.signal] rpc` | Sticker calls the wrapper has no route for |

REST calls, where `{number}` is the agent's own number, written in the path
as it is, `+` included:

| Call | Body or answer |
|---|---|
| Websocket `GET /v1/receive/{number}` | One JSON frame for each event |
| `GET /v1/attachments/{id}` | The file's bytes |
| `POST /v2/send` | `number` (the agent's), `recipients` (a list of one), `message` (text, empty when there are no words), and optionally `quote_timestamp` (a number) with `quote_author`, `base64_attachments` (a list of data links), `edit_timestamp` (a number), `sticker` (text: pack id, a colon, the sticker's number). No other quote field is sent |
| `POST /v1/reactions/{number}` | `recipient`, `reaction`, `target_author`, `timestamp` |
| `PUT` and `DELETE /v1/typing-indicator/{number}` | `recipient`. Put shows the indicator and delete clears it |
| `GET /v1/groups/{number}` | A list of groups, each with `name`, `id` (the form a send wants), `internal_id` (the form frames give) and `members` (a list of numbers or account ids). Some wrapper releases add `member`, true or false, saying whether this account has joined |
| `POST /v1/groups/{number}/{group id}/join` | Nothing. `{group id}` is the form a send wants, escaped for a path |
| `POST /v1/sticker-packs/{number}` | `pack_id`, `pack_key` |
| `PUT /v1/profiles/{number}` | `name`, and optionally `about` and `base64_avatar` |

A person is named to the daemon by a number or by a bare account id. This
goes for a direct recipient, for `quote_author` and for `target_author`. A
group is named as described below. The `recipient` of a reaction or a typing
call takes the same form as a send's.

The listing has no field that says an invite is pending. The channel reports
a group as pending when the account has not joined it: `member` false where
the wrapper gives it, and otherwise none of the account's own ids in
`members`.

The answer to a send has been one object and, on later wrappers, a list of
them. Each carries `timestamp`, as a string or as a number, and may carry
`errors.recipients`, a list of `number`, `uuid`, `username` and `reason`.

An outgoing file is a data link that names the file:
`data:<content type>;filename=<name>;base64,<data>`.

A frame is `{"account": …, "envelope": {…}}`. Envelope fields read: `source`,
`sourceNumber`, `sourceUuid`, `sourceName`, `timestamp`, `dataMessage`, and
`editMessage` (`targetSentTimestamp` and a `dataMessage`). Data message fields
read: `timestamp`, `message`, `attachments` (`id`, `filename`, `contentType`,
`size`), `groupInfo` (`groupId`, `groupName`), `quote` (`id`, `author`,
`authorNumber`, `authorUuid`, `text`, `mentions`, `attachments`), `mentions`
(`name`, `number`, `uuid`, `start`, `length`) and `sticker` (`packId`,
`stickerId`). A mention is marked in the message text by the placeholder
character U+FFFC.

A group has two ids. Frames give the internal id, which is base64 text. A send
wants `group.` followed by the base64 encoding of that internal id's text.

The JSON-RPC socket is plain TCP with one JSON object on each line, both ways.
The channel opens a new connection for each call. A request has `jsonrpc`
(`2.0`), `id`, `method` and `params`. An answer has the same `id` and either
`result` or `error` with a `message`. Notifications about incoming messages
can arrive on the same connection and are skipped by id. In every call
`account` is the agent's number.

| Method | Parameters | Result read |
|---|---|---|
| `listStickerPacks` | `account` | A list of packs, each with `packId`, `title`, `author`, `installed`, `url` and `stickers`, a list of `id` and `emoji` |
| `getSticker` | `account`, `packId`, `stickerId` | The picture in base64, as a bare string or as an object with `data` |
| `uploadStickerPack` | `account`, `path` (the pack's manifest file, as the daemon sees it) | The pack's link, as a bare string or as an object with `url` |

A sticker pack folder for upload is `signal-cli`'s format: a `manifest.json`
with `title`, `author`, `stickers` (a list of `file` and `emoji`) and an
optional `cover` (`file`), beside the picture files it names.

## Starting and staying connected

Starting makes the attachments directory, begins the receive loop and waits up
to five seconds for the first connection. A daemon that is down is logged and
is not an error. The loop keeps trying, and the daemon holds what arrives in
the meantime. The start returns after those five seconds whether or not the
daemon has answered, which the start rule in
[channels](channels.md#what-a-channel-provides) allows for a service that is
not answering yet.

The receive loop (minimally tested):

1. Open the websocket.
2. Read frames and put each on a queue for one handler. One handler across
   reconnects keeps an edit after its original and a reply after the message
   it quotes.
3. Send a ping every thirty seconds. Treat ninety seconds with no frame and no
   pong as a dead connection. The wrapper sends nothing while Signal is quiet,
   so a dead connection otherwise looks like silence.
4. When the socket closes, wait and open it again. The wait starts at two
   seconds and doubles to a ceiling of five minutes. A connection that lasted
   more than a minute resets the wait to two seconds.
5. When the queue is full, close the socket at once, keep the frame in hand
   at the front, and wait until the queue has drained to half before opening
   the socket again. The daemon keeps messages while nobody is subscribed, so
   waiting loses nothing.

Handing a message to the core has no time limit. A core that is not taking
messages fills the queue, and step 5 follows.

## Who is heard

`[modules.signal] allow` lists the people heard, by number or by account id.
Signal hides numbers by default, so a message often names its sender by
account id alone. List people by both where possible.

A message is heard when its sender's number or account id is on the list, or
is a learned alias of someone on it. A group does not widen the list. A
stranger in an allowed person's group is still a stranger. A message that is
not heard is dropped, counted and logged.

### Learned ids

The channel learns four things Signal only says in passing.

| What is learned | From | Kept |
|---|---|---|
| The other id of someone on the allowlist | A message from them that carries both their number and their account id | In the identity file |
| The agent's own account id | A frame from the agent's own number (another of its devices), or a mention or quote that pairs its number with an account id | In the identity file |
| For a number that has changed hands, since when its present holder has had it, and who had it before | The frame that shows the number with a different account. The time kept is that frame's own, or the time it arrived if that is earlier | In the identity file |
| Display names | The sender's name on any frame, strangers included | In memory |

Learning an alias widens nothing, because Signal itself vouched for the pair.
A stranger's pair teaches nothing about who is allowed. Names are kept for
everyone because Signal sends a name only with the sender, never with a
mention or with a quote's author. A name lets nobody in. A profile named "you"
is never used as a name, because in what the agent reads that word means the
agent.

A number can change hands. Before the allowlist is consulted, if a frame pairs
a number with a different account from the one its alias was learned for, and
the number is not itself on the list, the alias is forgotten. The new holder
is a stranger.

A number that is itself on the list stays on it, and its new holder is heard,
because the configuration names the number. Every pairing of that number
with the account that had it is forgotten:

- If that account's id is on the list too, the two are no longer one person.
  The new holder of the number is then not the operator when `operator`
  names the account id, and cannot answer a secret asked of the account id.
- If it is not, the account was heard only as the number, and it stops being
  heard as the number. Two people are never filed into one chat. From then
  on the earlier account is heard only as itself: when the list names its
  own account id, or names a number it holds now, and then under that id.
  This shuts out a person who changed numbers while the configuration still
  names the old one, once somebody else has that number. The log line below
  is what says so.

The channel logs each change of hands once, as a warning that names the
number.

In both cases what the channel holds of the earlier holder leaves the number
in the same step. See
[what a number that changes hands leaves behind](#what-a-number-that-changes-hands-leaves-behind).

One account holds a number at a time. If the identity file pairs a number on
the list with more than one account id, the next frame that shows which
account has the number ends the others' pairing with it. What the number's
chat holds by then stays, because it cannot be told apart.

The identity file is what lets a group check and a mention by account id
work straight after a restart.

### The operator

`[modules.signal] operator` names one entry of the allowlist. A sender is the
operator when either of their ids is the operator's, directly or through a
learned alias. This holds however the allowlist names the operator, including
when both of their ids are on it. Two ids on the allowlist are one person
only through a learned alias, read either way round.

Nothing in the configuration pairs a number with an account id, so until
Signal has delivered a message carrying both of the operator's ids, only the
id `operator` names is the operator's. With both ids on the allowlist, a
message carrying the other one alone is heard and is not marked as the
operator's. Signal puts the account id on every message and the number only
when the person shares it, so naming the operator by account id avoids the
wait. When the operator is named by number, an account id is on the
allowlist and no pair has been learned for that number, the channel logs a
warning at start that says so.

### What counts as a message

A frame is a message when it carries a data message, or an edit of one, with
words, a file or a well-formed sticker. Receipts, typing notices and copies of
the agent's own sends from its other devices are not messages. Reactions and
deletions by other people are not reported to the agent.

A sticker is well formed when its pack id is 32 hexadecimal characters and its
number in the pack is 0 to 999. That is the one form the `send_sticker` and
`fetch_attachment` tools take, so every sticker named to the agent is one it
can send back and fetch. Any other sticker is not named. Words or files that
came with it are still delivered, and a frame that carried nothing else is not
a message.

## Where a reply may go

A direct message goes only to someone on the allowlist, by either id.

A group reply depends on `[modules.signal] group_check`:

| `group_check` | Rule |
|---|---|
| `live` | The daemon's member list must show someone on the allowlist in the group. The check is skipped when it passed in the last five minutes. A message from an allowed person in the group counts as a pass, so a reply to them needs no listing. A check that cannot be made refuses the send |
| `saved` | A group already in the groups file is written to as it stands, with no listing. A group never seen is checked as under `live` |

Under `live`, a group remembered from an earlier run earns nothing. A person
taken off the allowlist, or who has left the group, takes the agent's replies
with them.

The channel never accepts a group invite by itself. An invite waits until the
agent calls the `join_group` tool, and the tool accepts it only when someone
on the allowlist is already in that group. A stranger's invite cannot pull
the agent into their group.

A group is a shared room, where a reply is said in company, unless its id is
in `[modules.signal] home_groups`. A direct message is never shared.

## Whether a message is addressed

A direct message is always addressed. A group message is addressed when any of
these holds:

- `[modules.signal] groups_addressed` is `always`
- it mentions the agent
- it quotes one of the agent's messages
- the agent sent something in that group in the last ten minutes

The ten-minute rule covers everyone in the group. It is kept in memory only.

A group message that is not addressed is still delivered, marked as not
addressed, and the agent is expected to stay out. This differs from the
Discord channel's mentions-only rooms, where such a message never reaches the
session.

## The inbound path

For each frame, in order:

1. Learn the agent's own account id and the sender's display name, where the
   frame gives them.
2. Stop if the frame is not a message.
3. Forget a number that has changed hands.
4. Drop the message if its sender is not heard.
5. Learn the sender's other id.
6. If the message is the answer to an open secret ask, hand it to the asker
   and stop. See [Asking for a secret](#asking-for-a-secret).
7. For a group, remember the group and its title, and record that the
   membership check has passed.
8. Build the inbound message, as below.
9. Download its files and, for a sticker, the sticker's picture.
10. Keep it in the chat's history.
11. Hand it to the core.

What the message carries:

- The chat for a direct message is the sender, filed under the id the
  allowlist names them by, whichever id the frame carried. One person is one
  chat, with one history and one conversation rule. When both of a person's
  ids are on the allowlist and the pairing has been learned, the chat is filed
  under the number. For a group the chat is the group's internal id. See
  [one chat for each person and group](#one-chat-for-each-person-and-group).
  The author is still named as the frame named them: by number, or by account
  id when the frame gave no number.
- The room is the group's title, or the sender's name for a direct message.
- The message id is the message's Signal timestamp, in milliseconds.
- Each mention placeholder in the text is replaced by `@` and a name: `you`
  for the agent, the display name learned for anyone else, and otherwise the
  name, number or account id the frame gave. Placeholders are matched to
  mentions in order of their start positions. The positions themselves are
  counted in UTF-16 units and are not used to index the text.
- A quote gives the id of the message replied to, who wrote it (by learned
  name, else by id) and its first line with words on it. A quoted file with no
  words reads `(attachment)`. The message is a reply to the agent when the
  quote's author is the agent.
- A sticker is reported apart from the text, as pack id, a colon and the
  sticker's number in the pack, the form the send-sticker tool takes. The
  channel never writes a marker into the text. The core writes it after the
  text, as [the message path](message-path.md#what-the-session-is-pasted)
  describes.
- An edit carries the original message's timestamp as its id, because quotes
  and reactions point at the original. The earlier text is given when the
  original is still in the chat's history. The history entry then takes the
  new text.

### One chat for each person and group

What the channel keeps for a chat is its history, who wrote each message, and
when the agent last spoke there. All of it is kept under one chat id for each
person and each group.

- A person's chat id is the id the allowlist names them by. With both of
  their ids on the allowlist and the pairing learned, it is the number. The
  pairing is read either way round, as it is for
  [the operator](#the-operator).
- A group's chat id is `group:` and the internal id.
- The core may name a person by either id and a group in either form, in a
  send, an edit, a reaction or a history call. The call goes to the recipient
  as named, and what is kept is kept under the one chat id. The core is told
  of a send under that id too.
- The channel tells the core the one chat id for any of these, without
  asking the daemon, so the core keeps a chat's turn and its tape lines under
  the id the channel keeps its history under. See
  [one chat, one id](channels.md#one-chat-one-id).

With both of a person's ids on the allowlist, nothing pairs them until Signal
delivers a message carrying both. Until then a message carrying the account id
alone is filed under the account id. When the pairing is learned the chat
becomes the number's, and what the channel holds under the account id moves
into it, in order of time: the history, and who wrote each message. Where the
two together are over what a chat keeps, the oldest go, whichever id they were
under. The channel moves only what it holds itself, which
is in memory. The core moves its own: the channel tells the core which chat id
a chat is filed under whenever the core asks, and the core asks about the ids
it holds each time a message arrives or a chat is named. See
[one chat, one id](channels.md#one-chat-one-id). What the store has recorded
under the earlier chat id stays under it and is not given the new one. Naming
a person by one id on the allowlist avoids the change.

When a number on the allowlist changes hands, the number and the account id
it was paired with are two people again, and two chats.

#### What a number that changes hands leaves behind

The new holder of a number is never shown what its earlier holder said or was
told, and nothing the earlier holder said is put under the new holder's name.
This holds whether or not the number is itself on the allowlist. In the step
that [forgets the pairing](#learned-ids), before the message that showed the
change is filed:

1. What the channel holds for the number's chat goes to the chat of the
   account id the number was paired with: its history, who wrote each
   message, and when the agent last spoke there. The number's chat starts
   empty.
2. If that account id is not on the allowlist it has no chat of its own, and
   what the channel holds for the number's chat is dropped. The account is
   [no longer heard as the number](#learned-ids).
3. A message that carried both ids names its author by the number. In every
   chat, groups included, each message the channel holds by the number is
   renamed to the account id, in the history and in who wrote each message. A
   later quote of it or reaction to it then names the person who wrote it.
4. If the message that showed the change carries no display name, the name
   kept for the number is forgotten. It was the earlier holder's.
5. A secret that was asked for in the number's chat and is still waiting, or
   is in its grace, was asked of the earlier holder. It goes on waiting for
   them under their account id when that id is on the allowlist, and its
   notes go to that chat. Otherwise it is dropped, and the asker's wait runs
   out. The new holder's first words are an ordinary message either way.
6. The change is recorded: the number, the time of the message that showed
   it, and who had the number before. The record is kept in the identity
   file, so it outlasts a restart. The time is the message's own timestamp,
   because that is the clock message ids are on, and it is never later than
   the moment the message arrived: a timestamp is its sender's clock, and
   one from a phone running ahead would put what the new holder sends next
   on the earlier holder's side.

Where the number was learned for someone the allowlist names by another
number, because they changed numbers and kept their account, that other number
stands in for the account id in steps 1, 3 and 5.

This errs one way on purpose. A message the new holder sent by number alone,
before one that carried their account id, cannot be told from the earlier
holder's, and goes with the rest.

The channel can do this only for what it holds itself. For the rest it goes
by the record of the change:

- The core holds an open turn, a last-spoke time and recent lines for the
  number's chat. The channel tells the core that the number has
  [changed hands](channels.md#an-id-that-changes-hands): the number's chat
  id, the chat id of the account that had it, or none when that account is
  not on the allowlist, and the time of the change. The core takes what it
  holds to that chat or drops it, and treats a message of the number's that
  was sent before that time as the earlier holder's.
- A quote, a reaction or an edit in the number's chat that names a message
  from before the change names one the channel no longer holds there. See
  [the author of an older message](#the-author-of-an-older-message).

What the store has recorded under the number's chat id stays under it.

### Received files

Each file is downloaded on arrival into the attachments directory under the
state directory, named by its id and then its file name, so two people sending
`image.jpg` do not collide. A file with no name is named by its id and an
extension for its type. A file over 100 MiB is refused whole. One that could
not be downloaded is still listed, by a link ending in its id, and the fetch
tool can try again.

A sticker's picture is asked of the daemon and saved as an attachment, typed
by its bytes. The daemon can only give the picture once it has fetched the
sticker's pack. Until then the message is delivered with the sticker's
reference and no picture, and the fetch tool can try again later.

A file or a sticker's picture is written beside its destination under a
temporary name and moved into place whole, as on
[the Discord channel](discord.md#attachments). Two fetches of one file can
run at once, on arrival and by the fetch tool, and the path then holds the
whole of whichever finished last. A fetch that fails leaves no part of a file
behind, and leaves a file an earlier fetch saved as it was.

A received file is removed a day after it was saved, as on
[the Discord channel](discord.md#attachments). The sweep runs when a file is
about to be fetched, and no more than once an hour. The attachments directory
is the one part of the state directory a file may be sent from. See
[channels](channels.md) for the upload rules.

## Sending

A reply's text is trimmed. Its files are all checked and encoded before
anything is posted, so a refused file stops the whole send.

One Signal message holds 64 KiB of text. The daemon sends the first 2,000
bytes as the body and the whole text as a long-text attachment, and the
official apps show that as one message folded behind "Read more". So a reply
is one message unless it is over 64 KiB. `[modules.signal] split_at` cuts
into shorter pieces instead, for an operator who wants each one shown
unfolded.

The shared splitter in [channels](channels.md#message-splitting) counts
characters, and Signal's limit is in bytes. So with `split_at` unset the
limit is found by trying:

1. Split the text with a limit of 65,536 characters.
2. If every piece is at most 65,536 bytes, send those pieces.
3. Otherwise reduce the limit by a quarter of itself, rounded down, and split
   again. Repeat until every piece fits.

A reply of plain ASCII under 65,536 characters is one message. One of 70,000
ASCII characters is two. A quarter of the byte limit always fits, since a
character is at most four bytes, so the search ends.

With `split_at` set, the text is split once at that many characters.

- The first piece carries the quote and the files.
- A quote needs the quoted message's timestamp and author. The channel
  remembers who wrote each of a chat's last 1,000 messages, the agent's own
  included, which is far longer than it keeps their text. For a message it
  never saw, which after a restart is every earlier one, a direct message
  takes the author to be the other person, and a group leaves the quote off.
  See [the author of an older message](#the-author-of-an-older-message).
- A file must be on disk, pass the upload rules and be at most 100 MiB. It is
  read to exactly the size that was checked. A file that grew or shrank since
  is refused.
- The ids returned are the sent timestamps. If the daemon accepted a message
  but its answer carried no timestamp, the send still succeeds and the id is
  the current time. Reporting a failure there would make the agent send the
  message twice.
- To one person, a recipient the daemon could not deliver to fails the send.
  In a group the others have the message, so the reply stands and the log says
  who missed it.
- No text and no files is an error.
- When a piece fails, the pieces before it have already gone. The channel
  returns their ids together with the error. What the agent is then told is
  in [the reply tool](message-path.md#the-reply-tool).

An edit re-sends the text with the original's timestamp. Its text is trimmed
as a reply's is. It is refused when nothing is left after trimming, and when
the text would not fit in one piece. A reaction needs the author of the target
message, found as for a quote, and is refused in a group when the author is
not known. Typing shows or clears the indicator. The core renews it, because
Signal's apps drop one after fifteen seconds.

A reaction lands on the person's own message where they see it, and the
channel says so. The core therefore acknowledges the operator's commands on
Signal by a reaction on the command, as it does on Discord. See
[operator commands](message-path.md#operator-commands).

History is what this process has seen: the last fifty messages of each chat,
including the agent's own replies, edits and stickers. A sticker is kept as
a mark beside the message's text, never in it, received or sent, so the core
lists it as [the sticker marker](exact-text.md#signal-markers-in-text) and
not as words somebody typed, and an edit's earlier text is the words alone. A
sticker the agent sent is kept the same way, with no text, so it can be
quoted and reacted to afterwards. The daemon keeps none.

### The author of an older message

Signal finds the target of a quote or a reaction by its timestamp and its
author together, so the channel has to name the author. It keeps the author
of each of a chat's last 1,000 messages, in memory.

For a message outside that, the choice differs by chat:

- In a direct message there are two possible authors, and the channel takes
  the other person. The agent mostly quotes and reacts to what it was sent.
  A wrong guess costs a quote that does not link to its original, or a
  reaction that does not show. No quoted text is ever sent, so a wrong author
  puts no words in anyone's mouth. Refusing instead would lose every quote
  and reaction that points at a message from before a restart.
- In a group there is no likely author. The quote is left off and the
  reaction is refused.
- In the chat of a number that has changed hands, a message from before its
  present holder had the number has no author either. The other person in
  that chat is the one person who can neither have written it nor been sent
  it. A reaction to one is refused, as in a group. A reply that names one,
  or an edit of one, is refused whole and nothing is sent: it is the agent
  answering the number's earlier holder, and the text would go to whoever
  the chat is with now. That refusal says where the earlier holder is now,
  by the chat id of the account that had the number, or that they are no
  longer heard. A message is from before when its timestamp is lower than
  the time kept for the change and the chat holds no author for it. What
  the chat held from before left with the earlier holder, so a message it
  still holds an author for was heard or sent since, whatever a clock a
  little behind says. The time is in the identity file, so this holds after
  a restart, when no author is held for any message.

Every send notes the time for the ten-minute rule and tells the core a message
went out.

The reaction and typing calls are (minimally tested).

## Asking for a secret

A Signal direct message is read by one person and the agent, so a secret can
be asked for in it as plain words. The prompt goes out, and the next message
that person sends there is the answer. It is taken before the core sees it, so
the value never reaches the session, the history or the log. The core uses
this as described in [login and model health](login-and-model-health.md).

1. Refuse a group. Everyone in it would read the answer.
2. Refuse anyone who is not on the allowlist. Anyone on it may be asked, in
   their own direct messages, whether or not they are the operator and
   whether or not `[modules.signal] operator` is set. See
   [who may be asked](#who-may-be-asked).
3. Refuse when that person already has an ask waiting. The check is by person,
   through both of their ids.
4. Record the ask, then send the prompt. Recording first means an answer can
   never slip in between the send and the wait.
5. The answer is that person's next direct message with words in it. An edit,
   or a file or sticker alone, is not an answer and goes to the core as
   usual. The words are trimmed and handed to the asker, as
   [every typed secret](channels.md#the-value-of-a-secret) is.

When the asker's time runs out:

1. An answer already in hand is still taken.
2. Otherwise the person is told the request has expired, and a grace of ten
   minutes begins.
3. During the grace, that person's next words are discarded unread and they
   are told so. An answer typed as the time ran out, or held on a phone that
   was offline, arrives minutes late and is still the secret. The cost is one
   ordinary message, which has to be sent again.
4. The grace ends after that one message, after ten minutes, or when a new ask
   for the same person starts.
5. If a newer ask has already replaced the expired one, nothing is said.

The wording of the two notes is free. Open asks live in memory only.

### Who may be asked

Anyone on the allowlist may be asked for a secret in a one-to-one chat. This
is deliberate. It lets the agent ask a person for something that is theirs to
give, such as their own code or their own key. It is unlike
[the Discord channel](discord.md#asking-for-a-secret), where the prompt always
goes to the operator's direct messages and only the operator can answer.

The risk is in what happens to the answer. The channel hands over whatever
that person types next, and the
[secret request tool](login-and-model-health.md#the-secret-request-tool) files
it under the name the agent chose, in the directory where the agent's other
credentials live. The channel cannot tell whose credential a name stands for.
So the agent must ask a person only for a credential that is theirs to give,
and never under the name of one that is the operator's. The tool's
description says so to the agent.

What the channel can tell is whether the person asked is the operator, and it
says so to the core: yes for the operator's own direct messages, by either of
their ids once Signal has paired them, and no for everyone else and when
`[modules.signal] operator` is not set. The tool lets only the operator's
answer replace a secret already filed, so a name the agent got wrong costs a
refused request and not the operator's credential.

The re-login asks in `[agent] operator_chat` and nowhere else, so its code
comes from whoever that chat is with.

## Extra tools

The tool bus offers these with `signal_` in front of each name. Arguments and
results are in [the Signal channel's tools](interfaces.md#the-signal-channels-tools), and the descriptions
the agent reads are in
[the exact text](exact-text.md#signal-tool-descriptions).

| Tool | What it does | Rules |
|---|---|---|
| `list_groups` | Lists the groups the account is in or invited to | Says for each whether the invite is still pending and whether someone on the allowlist is in it |
| `join_group` | Accepts an invite | Only for a group someone on the allowlist is in |
| `send_sticker` | Sends one sticker with no words | The official apps do not show words sent with a sticker. The pack must be one the account holds. The sticker is kept in the chat's history. The core closes the turn |
| `list_sticker_packs` | Lists the packs the account holds, with each sticker's number and emoji and the link the pack installs from | Asked of the daemon directly, since the wrapper's list leaves the stickers out |
| `add_sticker_pack` | Installs a pack from its link, or from its id and key | |
| `upload_sticker_pack` | Uploads a folder as a new pack, returns its link and installs it | See below |
| `set_profile` | Sets the account's name, about line and picture | The name is always needed. An about line left out stays as it is. The picture goes through the upload rules |
| `fetch_attachment` | Fetches a received file or a sticker's picture again and returns its path | For a download that failed on arrival |

`list_groups`, `join_group` and `send_sticker` are (minimally tested).

Uploading a sticker pack needs `[modules.signal] share_dir`, a folder both the
harness and the daemon can read, because the daemon loads the pack from its
own side.

1. Check the whole folder before copying anything. The manifest must be a real
   file with a title, an author and between 1 and 200 stickers. Every file it
   names must be a plain file name inside the folder, a PNG, APNG or WebP by
   its extension, a real file and not a link to one, and at most 300 KiB. A
   pack refused here costs nothing. One refused by Signal has already been
   half uploaded.
2. Copy each file into a fresh folder under the shared folder, readable by the
   daemon. Each copy passes the upload rules and takes exactly the bytes that
   were checked.
3. Ask the daemon to upload the pack, giving the folder as the daemon sees it
   (`share_dir_daemon`).
4. Remove the copy whatever happened.
5. Install the pack on the account, and return the link with a note saying
   whether the install worked.

## Status

The channel's entry in the status tool shows the websocket's state, the time
of the last frame, and counts: reconnects, messages dropped for a sender not
on the allowlist, groups on file and home groups. It also gives the
`groups_addressed` and `group_check` settings.

It gives counts and settings and never an id, as
[the Discord channel's](discord.md#status) access summary does. The operator's
status command posts the whole status into the chat it was typed in, which
may be a group, and the session reads status and may repeat it. So it does not
show:

- The agent's number. Signal hides a number from the people it talks to
  unless its holder shares it, and a group may hold strangers.
- The daemon's address. It is the machine's own wiring, and the daemon takes
  calls from anything that can reach it.
- Anyone on the allowlist, a learned id, or a group's id or title.

The operator has the number and the address in the configuration.

## When something is missing, slow or wrong

| What | What the channel does |
|---|---|
| The daemon is down at start | Logs it and keeps trying. The start does not fail |
| The websocket drops or goes silent | Reconnects with the growing wait above |
| The handler falls behind | Closes the socket until the queue has drained to half |
| A frame is not valid JSON | Logs a warning and skips it |
| A file or sticker picture cannot be fetched | Delivers the message with the link or the marker alone |
| The group listing cannot be read | Refuses the send, under `live` |
| The daemon refuses a call | The error carries the daemon's status and the start of its reason |
| The daemon's answer to a send has no timestamp | The send succeeds with the current time as its id, and a warning says the message cannot be quoted or edited |
| The identity file or groups file is unreadable | Starts without it and learns again |
| A setting has a value that is not allowed | The start fails and names the setting |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Text in one message | 64 KiB of UTF-8 bytes | The most a single message holds before the reply is split | The official Android app's total body limit |
| Body before folding | 2,000 bytes | Where the daemon moves the text into a long-text attachment | signal-cli's behaviour |
| File size | 100 MiB | One file in or out, and a sticker picture | Signal's limit on one file |
| Received file life | 24 hours | How long a received file or sticker picture is kept | The Discord channel's figure |
| Sweep interval | 1 hour | The least time between sweeps of old files | The Discord channel's figure |
| First connection wait | 5 seconds | How long the start waits for the daemon | not recorded |
| Reconnect wait | 2 seconds doubling to 5 minutes | Between attempts to reopen the websocket | not recorded |
| Healthy connection | 1 minute | A connection this long resets the reconnect wait | not recorded |
| Ping interval | 30 seconds | Websocket pings | not recorded |
| Read idle limit | 90 seconds | Silence before the connection is taken as dead | not recorded |
| Frame queue | 1,024 frames, resumed at half | Frames waiting for the handler | not recorded |
| REST wait | 20 seconds | Ordinary calls to the wrapper, and the websocket dial | not recorded |
| Send wait | 2 minutes | Sends, profile and pack install | not recorded. Files upload through the daemon |
| File fetch wait | 60 seconds | A received file or sticker picture | not recorded |
| Typing wait | 5 seconds | One typing call | not recorded |
| Typing renewal | 10 seconds | How often the core should renew the indicator | Signal's apps send one every ten seconds and drop it after fifteen |
| History | 50 messages for each chat | What history and an edit's earlier text can find | not recorded |
| Authors | 1,000 messages for each chat | Whose author a quote or a reaction can name | first guess. Twenty times the history, at about 50 KB for each chat |
| Display names | 2,000 | Names remembered, one dropped for each new one past that | not recorded |
| Display name length | 80 characters | A remembered name | not recorded |
| Conversation rule | 10 minutes | How long after the agent speaks a group message counts as addressed | not recorded |
| Membership check life | 5 minutes | How long a passed group check holds | not recorded |
| Secret grace | 10 minutes | How long late words are discarded after an ask expires | not recorded |
| Largest `split_at` | 16,384 characters | A quarter of the byte limit, since a character is at most four bytes | derived |
| Profile name and about | 26 and 140 characters | The profile tool | Signal's apps cut them there |
| Profile picture | 5 MiB | The profile tool | first guess |
| Sticker size | 300 KiB | One sticker in an uploaded pack | Signal's sticker guidelines |
| Stickers in a pack | 200 | An uploaded pack | Signal's sticker guidelines |
| Pack upload wait | 5 minutes | Uploading a pack through the daemon | not recorded |
| Pack id and key | 32 and 64 hex characters | Installing a pack | Signal's format |
