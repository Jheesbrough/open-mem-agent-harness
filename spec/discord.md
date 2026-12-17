# The Discord channel (optional)

Part of the [harness specification](../SPEC.md#the-discord-channel-optional).

The Discord channel is one bot account. It hears the rooms and direct messages
the operator allows, and it gives the agent what a Discord room has: uploads,
pins, threads, a map of the channels, a private form for handing over a secret,
slash commands for the operator and a status line. It runs as a bot only. A
login as an ordinary user account is not part of this design.

It implements the contract in [channels](channels.md). The core builds the
pasted header from the fields this channel fills, which are listed in
[what each channel fills on an inbound message](interfaces.md#what-each-channel-fills-on-an-inbound-message).
The channel knows nothing about memory, the session or the conscience.

## What Discord expects

Everything in this section is Discord's format and is fixed. It was written
against version 9 of Discord's HTTP API and gateway, as documented in December
2026. The names below are what the channel relies on. Check each against
Discord's current documentation before building, because Discord changes
them.

The bot token is sent as `Bot <token>`.

### The gateway

The connection asks for these intents: guilds, guild messages, guild message
reactions, guild message typing, direct messages, direct message reactions,
direct message typing, and message content. Message content is a privileged
intent that has to be switched on for the bot in Discord's developer portal.
The server members and presence intents are not needed. The identify message
carries a presence of `online`.

No typing event is read for what it says. Every gateway event, typing
included, counts as a sign of life for [the watchdog](#the-gateway-watchdog),
so the two typing intents only make probes rarer in rooms where people type.
A build may leave them out.

Gateway events the channel reads:

| Event | What is read from it |
|---|---|
| Ready | The bot's own user, the application id, the list of guilds |
| Resumed | Only that it happened |
| Message create | The message, and its raw body for `attachments[].description` |
| Message update | The same, and `edited_timestamp` |
| Message reaction add | The user, the message id and the emoji |
| Channel update | The channel id. What the channel remembers about that channel is dropped |
| Guild member update | The guild and the user. When the user is the bot, the roles remembered for that guild are dropped |
| Interaction create | Button presses, form submissions, slash commands and autocomplete |

Thread update events are not read. A thread's name and parent are kept as
first looked up.

Message fields relied on: `id`, `channel_id`, `guild_id`, `type` (0 for an
ordinary message and 19 for a reply), `author` (`id`, `username`,
`global_name`, `bot`), `member.nick`, `content`, `timestamp`,
`edited_timestamp`, `mentions`, `mention_roles`,
`message_reference.message_id`, `referenced_message.author.id`, `attachments`
(`id`, `filename`, `content_type`, `size`, `url`, `description`),
`sticker_items` (`id`, `name`), `message_snapshots[].message` for a forward,
and `pinned`.

Channel fields relied on: `id`, `guild_id`, `name`, `parent_id`, `recipients`
and `type`. The types used are 0 (text), 1 (direct message), 2 (voice), 3
(group direct message), 4 (category), 5 (announcements), 10, 11 and 12
(threads), 13 (stage) and 15 (forum). A guild's `premium_tier` (0 to 3) sets
the upload limit.

To change the status line the channel sends a presence update with `status`
(`online`, `idle` or `dnd`), `afk` false, `since` null, and `activities`. With
a line of text, `activities` holds one activity with `type` 4 (custom),
`name` `Custom Status` and the text in `state`. With no text it is empty.

### REST calls

| Call | Used for |
|---|---|
| Create message | Replies, uploads, the secret prompt |
| Edit message | Edits, and taking the secret button down |
| Delete message | The delete tool, and removing a secret sent as a file |
| Create and delete own reaction | Reactions, and the watchdog's probe |
| Trigger typing | The typing indicator |
| Get channel, create direct message channel | Resolving a chat id |
| Get channel messages (`limit`, `before`), get one message | History and the fetch tool. Read as raw JSON, for the alt text |
| Pin, unpin, list pins | The pin tools |
| List guild channels, list active guild threads | The channel map |
| Create guild channel, start thread, start thread from message | The create tools |
| Get guild member | The roles the bot holds |
| Get current user | The watchdog's check that REST answers |
| Get sticker | A sticker's `description` |
| Bulk overwrite guild application commands | Registering slash commands |
| Create interaction response | Answers visible only to their user, the form, autocomplete choices |

What the channel puts in a created message:

| Field | Value |
|---|---|
| `content` | The text |
| `allowed_mentions` | `{"parse": ["users", "roles"]}`. With `"replied_user": true` added when the caller asked for the author of the message replied to to be notified |
| `message_reference` | `message_id`, `channel_id`, and `fail_if_not_exists` false, on a reply |
| Files | Multipart parts, with an `attachments` array beside the message giving each file's index as `id`, its `filename`, and its alt text as `description` |
| `components` | For the secret prompt: one action row (`type` 1) holding one button (`type` 2, `style` 1, a `label` and a `custom_id`) |

The two pin listings are the paged one, `GET /channels/{id}/messages/pins`
with `limit`, which answers `items` (each with a `message`) and `has_more`,
and the older `GET /channels/{id}/pins`, which answers a plain list of
messages. The older one is used only when the paged one answers 404 with no
Discord error code, meaning the route is unknown.

A thread is started with `name`, `auto_archive_duration` and, when it is not
started from a message, `type` 11 (public thread). A channel is created with
`name`, `type` (0 or 4), `topic`, `parent_id` and, for a private one, two
`permission_overwrites`: view channel (bit 1024) denied to the role whose id
is the guild's id, which is `@everyone`, and allowed to the bot as a member.

Slash commands are registered with one bulk overwrite for each guild. Each
command has a `name` and a `description`. Each option has `type` 3 (text), a
`name`, a `description`, `required`, and either `autocomplete` true or a list
of `choices`, each a `name` and a `value`.

### Interactions

An interaction carries `id`, `token`, `type`, `guild_id`, `channel_id` and the
user who acted, as `member.user` in a guild and `user` in a direct message.

| Interaction `type` | What it is | Read from `data` |
|---|---|---|
| 2 | A slash command | `name`, and `options` with each `name` and `value` |
| 3 | A button press | `custom_id` |
| 4 | Autocomplete | `name`, and the option marked `focused` with what has been typed |
| 5 | A form submitted | `custom_id`, and the text field's `custom_id` and `value`, nested in rows |

| Response `type` | What it is | `data` |
|---|---|---|
| 4 | A message | `content`, with `flags` 64 to make it visible only to the user |
| 8 | Autocomplete choices | `choices`, each a `name` and a `value`. The field must be present even when empty |
| 9 | A form | `custom_id`, `title`, and one action row holding one text input (`type` 4, `style` 2 for a paragraph, `custom_id`, `label`, `required`, `max_length`) |

### Limits and other facts

- One message holds 2,000 characters. The channel counts Unicode code points,
  as [the shared splitter](channels.md#message-splitting) does. Check what
  Discord counts.
- A file's alt text holds 1,024 characters.
- A form's title and a field's label hold 45 characters each, a custom id 100
  and one text field 4,000.
- An interaction must be answered within three seconds.
- One autocomplete answer holds 25 choices.
- A typing call shows for about ten seconds and cannot be cleared.
- The upload size limit depends on the guild's boost tier.
- Attachments are served from `cdn.discordapp.com` and
  `media.discordapp.net`. The path of an attachment link is `/attachments/`,
  the channel id, the attachment id and the file name.
- A file whose name starts `SPOILER_` is hidden behind a click.

## Connecting

Nothing connects until the core starts the channel. Construction only reads the
settings and the access file, so a bad file is reported at start, when someone
is watching.

Starting does this, in order:

1. Read the bot token from `[modules.discord] token_file`, or from the
   environment variable named by `token_env`. The file's content is trimmed.
   A leading `DISCORD_TOKEN=` or `DISCORD_BOT_TOKEN=` and surrounding double
   quotes are removed. No token is an error that stops the start. The token is
   never logged.
2. Open the gateway with the intents above. A failure is an error that stops
   the start.
3. Make the attachments directory. A failure here is a warning only.
4. Start the gateway watchdog, the single worker that handles events, and
   the sweep of old downloads.

A channel is started once. A restart is a new channel.

Events are taken off the gateway in order and only queued. One worker handles
them one at a time. This keeps an edit after its original, and keeps a slow
download from holding up the socket. When the queue is full the gateway is made
to wait. Nothing is dropped, because the gateway does not send a message twice.

The channel keeps one word for the gateway's state and shows it in status:

| State | Meaning |
|---|---|
| stopped | Not started, or shut down |
| connecting | Opening the gateway |
| failed | The first open failed |
| connected | The socket is up, and Discord has not yet sent ready or resumed |
| ready | Discord has sent ready or resumed on this socket |
| disconnected | The socket dropped. It is reopened without the watchdog's help, resuming where Discord allows |
| reconnecting | The watchdog has closed the socket and is reopening it, or is still trying to after an open that failed |

A healthy gateway reads `ready`. Gateway libraries can report the socket's
connection after ready or resumed, so a connection reported on a socket
that is already ready leaves the state at `ready`. The watchdog treats
`connected` and `ready` alike.

On every ready the channel records its own user and application id, and builds
the pattern of names it answers to: its username, its global name and
`[modules.discord] names`. Then, away from the event queue, it registers the
slash commands in every guild it serves and sends its presence again if that is
anything other than plain online. It does both on every ready because a fresh
identify starts from the default presence, and a guild joined since the last
ready has no commands yet.

## Who is heard

Policy comes from two places laid over each other: the `[modules.discord]`
settings and an access file named by `access_file`. The access file is the
project's own and no other program reads it. Its keys are below. Every id is a
string.

| Key | Meaning |
|---|---|
| `operator` | The one operator's user id. The setting of the same name wins when both are given |
| `guilds` | The guilds served. Joined with the `guilds` setting. With no list anywhere, every guild the bot is in is served |
| `home_guilds` | The operator's own guilds. Joined with the `home_guilds` setting |
| `guild` | One guild, for older files. It counts as a home guild, and it is the default guild for creating a channel. A file with `guild` and no `guilds` list still serves every guild. When a `guilds` list exists, in the file or the settings, this guild is served as if it were on that list |
| `allowed_channels` | The guild channels heard and acted in |
| `allowed_users` | Who may exchange direct messages with the agent, besides the operator |
| `room_users` | Who is heard inside the allowed guild channels: the operator and these users. Left out, everyone in an allowed channel is heard. Present and empty, only the operator is. It has no effect on direct messages |
| `mentions_only` | Guilds, channels or thread parents heard only when a message points at the agent |
| `always_on` | Channels inside a mentions-only guild or channel that are heard in full anyway |

The file is read again every time the rules are consulted and compared byte
for byte with the last read. That is for every inbound message and
interaction, and for every send, edit, reaction and tool call. A change takes
effect at once with no restart. Taking a room off the list stops the agent's
next post there even if nobody has spoken since.

### The rules

A guild is served when no list limits the guilds, or when it is on the list. A
direct message has no guild and passes.

Direct messages follow one rule, set by `dm_policy`, used in both directions:

| `dm_policy` | Who the agent exchanges direct messages with |
|---|---|
| `allowlist` | The operator and everyone in `allowed_users` |
| `operator` | The operator |
| `none` | Nobody |

A message is heard when all of these hold:

1. Its guild is served.
2. If it is a direct message, its author passes the direct message rule. If
   it is a group direct message, its members are known and every one of them
   passes the rule. A group with one member who is not allowed is not heard at
   all, whoever wrote the message.
3. Otherwise its channel is in `allowed_channels`, or it is in a thread whose
   parent is. A channel under an allowed category does not count. Only a
   thread follows its parent.
4. In a guild channel or thread, if `room_users` is present, the author is
   the operator or is on it. Direct messages are not filtered by
   `room_users`. Rule 2 alone decides them.

A message that is not heard is dropped with no reaction, no reply and nothing
in the log above debug level. A stranger who cannot be answered should not
learn that a bot is listening.

The agent may act in a channel (send, upload, pin, fetch, delete, start a
thread) when:

- it is a direct message or group direct message whose members are known and
  every one of them passes the direct message rule, or
- it is a guild channel in `allowed_channels`, or a thread whose parent is.

So outbound follows inbound, and the places the agent may act are exactly the
places it hears. A channel the agent creates is on nobody's list until the
operator adds it. Every send, edit, reaction, typing call and tool is bound by
this, with one exception: [the secret prompt](#asking-for-a-secret) reaches
the operator's direct messages whatever `dm_policy` says. Notices the core
sends to the operator are not an exception. Under `none`, point
`[agent] operator_chat` at a room.

When `[agent] operator_chat` is a direct message and `dm_policy` is `none`,
no fault notice arrives, and a re-login cannot send its notice or its login
link. The channel says so when asked, with the advice to point the chat at a
room. It is asked by `doctor`, by the core at start, and before a re-login.
See [the operator chat check](channels.md#optional-capabilities). From the
configuration alone it can tell only for a chat named by the operator's user
id. A chat named by a direct message's channel id is recognised once the
channel is connected, so `doctor` does not catch that form and the start
does.

A room is mentions-only when its guild, its channel or its thread parent is in
`mentions_only`, unless the channel or the thread's parent is in `always_on`. A
direct message is never mentions-only.

A room is shared, meaning a reply there is said in company, in these cases: a
group direct message always, a one-to-one direct message never, and a guild
channel unless its guild is a home guild. With no home guild named, every guild
room is shared.

The operator is the one configured user and nobody else. Other bots are heard
like people. `room_users` is the only thing that keeps one out. The bot's own
messages are never delivered. Only ordinary messages and replies are heard.
Join notices, pin notices and the like are ignored. Other people's reactions
and deleted messages are not reported to the agent.

### When the access file cannot be read

| Situation | What happens |
|---|---|
| No access file is configured | The rules come from the settings alone |
| The file has never read cleanly | One warning. Only the configured operator is heard, by direct message, and no rooms |
| The file read cleanly once and is now broken or gone | The last good rules stay in force until it reads again. One warning for each break |

With neither an operator nor an access file configured the channel refuses to
start, because nobody could be heard.

## Whether a message is addressed

The channel decides whether each message is for the agent. The core uses that
judgement for the typing indicator, and it is shown to the agent.

In a mentions-only room a message is addressed when it mentions the agent or
replies to it. Nothing else counts there. A busy room says the agent's name in
passing all day.

Anywhere else a message is addressed when any of these holds:

- it is a direct message
- it mentions the agent
- it replies to one of the agent's messages
- the text contains one of the agent's names as a whole word, in any case
- its author is inside the follow-up window for that channel

A mention is an @ of the bot, or an @ of a role the bot holds in that guild.
`@everyone` is not a mention. The roles the bot holds are looked up once for
each guild and kept for ten minutes, and dropped at once when the bot's own
member record changes. A reply counts only when the message replied to still
exists and the bot wrote it.

### The follow-up window

A conversation does not restate who it is with, so the message after an answer
carries no @. The window covers that case. It is kept in memory only.

The channel keeps two things for each Discord channel: who addressed it and
when, and at most one open window.

| When | What happens |
|---|---|
| An addressed message has been handed to the core | Its author is recorded as having addressed that channel, with the time |
| One of the bot's own messages lands in the channel | A window opens there for five minutes, replacing any window already open. It covers everyone recorded as having addressed the channel in the last ten minutes. Older records are dropped |
| A message arrives while a window is open | It is addressed if the window covers its author |

When a window opens and nobody is on record, it covers anyone in the channel.
This is so after a restart, which empties the record, and equally when the
agent posts where nobody addressed it in the last ten minutes, such as a
message sent on a wake. After a restart, the person answered half a minute ago
must not read as a stranger. After an unprompted post, whoever speaks next is
most likely answering it. The cost is an occasional typing indicator at the
wrong person.

A message from a covered author is addressed, so it is recorded in turn, and
the agent's next reply opens a fresh window for them. A conversation carries
on this way for as long as it is kept up.

A window never makes a message addressed in a mentions-only room.

#### When a window opens

"Lands" above means the bot's own message has come back from the gateway and
taken its turn in the event queue. The window does not open at the moment of
sending. Opened then, it would catch a message that arrived before the reply
and treat it as a follow-up to that reply.

1. When Discord accepts a send, the channel notes the message id and waits
   five seconds for the gateway to hand that message back.
2. If it comes back in time, the window opens when the event queue reaches it.
3. If it does not, a stand-in for it is put on the end of the queue, and the
   window opens when the queue reaches the stand-in. This covers a socket
   that is dead while REST still answers.
4. The window opens once for each message, whichever of the two arrives
   first. The other is ignored.

A message of the bot's that this process did not send, such as one from
another program using the same token, opens a window in the same way. Each of
the bot's messages landing also tells the core a message went out, and makes
that message the watchdog's probe target.

## The inbound path

For each message, in order:

1. Ignore it if the bot wrote it (it only opens the window) or if it is not an
   ordinary message or a reply.
2. If it is a file sent in reply to an open secret request, handle it as in
   [Asking for a secret](#asking-for-a-secret) and stop. This comes before the
   rules, so the operator's file is taken even when `dm_policy` is `none`.
3. Find its channel, from memory or from Discord, waiting no more than ten
   seconds. Run the rules above. Drop it if it is not heard.
4. If the room is mentions-only and the message is not addressed:
   - If its text, trimmed, is `!` followed by a letter, pass it to the core
     marked as command-only. The core runs or refuses it and never pastes it.
     Nothing is downloaded and nothing is remembered for it. This is how the
     operator's harness commands, such as `!compact`, work in a quiet room.
     See [operator commands](message-path.md#operator-commands).
   - Otherwise drop it. That includes a slash line for the CLI, such as
     `/compact` or `!/compact`. In a quiet room one of those needs a mention
     or a reply to the agent, like anything else said there.
5. Download its attachments, as below.
6. Hand it to the core, waiting up to ten seconds. If the core does not take
   it, drop it and log an error.
7. Only when the core took it: remember its text for a later edit, and note
   its author for the follow-up window if it was addressed.

The text the channel reports is the message's content and nothing else. Each
sticker is reported apart from the text, as its name and, when known, its
description. Each forwarded message is reported apart from the text too, as
the forwarded words, and the forward's files and stickers join the message's
own. The channel never writes a marker into the text. The core writes the
markers after the text, as [channels](channels.md#what-it-reports-with-a-message)
and [the message path](message-path.md#what-the-session-is-pasted) describe.
The forms are in [the exact text](exact-text.md#discord-markers-in-text).

### Edits

Discord sends an update for link previews and pins as well as for edits. Only
an update with an edited time is treated as an edit. The bot's own edits are
ignored.

1. If the new content equals the text last delivered for that message, drop it.
2. Run the rules. Drop it if it is not heard, or if the room is mentions-only
   and the edit is not addressed. An edit never takes the command-only route.
3. Deliver it as an edit. The earlier text is the text as the session last saw
   it, cut to 1,000 characters, and is given only when the channel still holds
   it. An edit that was filtered out does not become the earlier text of the
   next one.

An edit that adds a mention counts as its author turning to the agent, and
notes them for the follow-up window.

## Attachments

A file on a heard message is downloaded when its size is within
`[modules.discord] attachment_cap_mb` and every filter has already passed, so
chatter nobody hears costs no download. A larger file is passed by its link
only. The link is always kept as well as the path, because Discord's links
expire and the agent may want a fresh one.

- Files land in the attachments directory under the state directory, in a
  folder named by the message id.
- When two files on one message share a name, the second and later ones take
  their position as a prefix, such as `2-image.jpg`.
- Each download has thirty seconds. The cap is applied to the bytes that
  arrive as well as to the size Discord stated.
- A download is written beside its destination under a temporary name and
  moved into place whole. A fetch that fails leaves no file behind.
- A file that cannot be fetched is passed by its link, with a warning.
- A folder untouched for a day is removed. The sweep runs when the channel
  starts and every hour after, whether or not anything is being downloaded,
  so what a quiet room was last sent does not outlive its day. A sweep never
  waits for a download in flight. It gives way and looks again a minute
  later.

An attachment's alt text, when its sender gave one, travels with it. It is read
from the raw gateway event.

The attachments directory sits inside the state directory, which no outgoing
file may come from. It is the one exception: a file someone sent can be
uploaded again, through this channel or another. See
[channels](channels.md) for the upload rules.

## Sending

Every send, edit, reaction, typing call and tool that names a chat first
resolves the chat id:

1. The id must be `discord:` and digits. Bare digits are accepted too.
2. Look the channel up.
3. If no channel has that id and the id is a user who passes the direct message
   rule, open the direct message with that user and use it. This is how the
   operator's own chat can be configured by their user id.
4. Refuse a channel that cannot be found, a guild that is not served, and a
   channel the agent may not act in. The refusals are in
   [the exact text](exact-text.md#discord-refusals-when-resolving-a-chat).

A message id or a guild id given by the caller is checked to be an id, digits
and nothing else, before any request is made. These ids are written into the
request's address, and one that carried a path or a query would name a
different request from the one the rules passed. This covers the message id
of an edit, a reaction and every message tool, the "before" id of history,
and the guild id of `list_channels` and `create_channel`. A reaction's emoji
is written there too, and one holding a slash, a question mark or a percent
sign is refused.

Before the channel has been started, every send and every tool answers that
Discord is not connected yet. The tool bus is serving before the channels
start, so this can happen in the first moments of a run. Once the channel has
started, sends and tools go ahead whatever the gateway's state, because they
use REST. A reply during a `disconnected` or `reconnecting` spell is sent as
usual.

A reply is cut into pieces of at most 2,000 characters by the shared splitter
described in [channels](channels.md). The pieces go in order.

- The first piece carries the reply reference and all the files. The reference
  is sent so that a deleted original does not fail the send.
- Mentions of users and roles written in the text notify them. `@everyone`
  never does. The author of the message replied to is notified only when the
  caller asks for it.
- A file with alt text sends that text as the file's description, cut to 1,024
  characters.
- Every file is checked against the upload rules and against the size limit
  for the place it is going, before any piece is sent. One file over the
  limit refuses the whole reply, words included. The token file and the
  access file are refused by identity.
- The ids of all the messages sent are returned, including those sent before a
  failure. The error says which piece failed.
- Files with no text go as one message with no words. No text and no files
  is an error.

When a piece fails, the pieces before it have already been delivered. The
channel returns their ids together with the error. What the agent is then
told, and what the resend check records, is in
[the reply tool](message-path.md#the-reply-tool).

An edit longer than 2,000 characters is refused, since an edit cannot be
split. A reaction adds one emoji. Typing shows the indicator once, and the
core renews it. Discord has no call to take one down. A typing call resolves
its chat like a send, so the indicator shows only where the agent may act,
and a chat named by a user's id shows it in that user's direct messages. See
[typing](message-path.md#typing) for when the core shows it.

History returns the most recent messages of a chat, oldest first, twenty by
default and at most a hundred in one call, optionally before a given message.
Each message is its text, which is the message's content and nothing else,
and marks for what the text alone would hide: the message it replies to, that
it is pinned, that it was edited, each attachment with its alt text and link,
each sticker, and each forward. The marks are reported apart from the text,
as a received message's stickers and forwards are, and the core writes them
after it. The forms are in
[the exact text](exact-text.md#discord-markers-in-text).

A direct message can be named by the user id of the person in it as well as
by its own channel id, wherever the agent may write to that person. Every
message from it carries the channel id, so that is the id the chat is filed
under, and the channel tells the core so when asked. It opens the direct
message to learn its id, as a send would, and holds the answer. Asked with no
time to wait, it answers only from what it holds. An id it may not act in is
given back unchanged, and the call it was typed for refuses it. See
[one chat, one id](channels.md#one-chat-one-id).

The channel adds no rate limiting of its own beyond honouring Discord's. A
build must respect the rate limit headers and retry-after answers of
Discord's REST interface, by a library or by hand.

## Stickers

The gateway gives a sticker's id and name only. Its description is fetched
from Discord once for each sticker and kept.

- The inbound path never waits for a description. The first message with a
  sticker the channel has not seen carries the name alone. The next one
  carries the description.
- History, the pin listing and the fetch tool start every lookup they need at
  once and wait up to three seconds for them together.
- A lookup that fails stands for ten minutes before it is tried again.
- Only one lookup runs for a sticker at a time.

## Asking for a secret

The channel can ask the operator for a secret so that the value never passes
through a room, a log or the session. The core uses this for
[re-login](login-and-model-health.md) and for the request-secret tool on
[the tool bus](tool-bus.md).

1. An operator must be configured. The chat the agent asked from must be one
   it may act in, or the operator's own direct messages. The second case
   holds under any `dm_policy`, so a re-login can be asked for from the
   operator's chat even under `none`. The operator's direct messages may be
   named by their channel id or by the operator's user id, the form
   `[agent] operator_chat` takes. Nobody else's direct messages pass this
   way.
2. The prompt always goes to the operator's direct messages, whatever chat was
   named. The value is private either way, but the prompt carries the agent's
   reason for wanting it, and a shared room would read that. Only the operator
   can answer, so that is where the request belongs. When the prompt goes
   somewhere other than the chat asked from, a line naming that chat is added.
   The prompt is the one exception to `dm_policy`. Under `none` it is still
   sent, and the operator's answer to it, by the form or by a file, is still
   taken. Nothing else in the operator's direct messages is heard under
   `none`.
3. The message has one button. The request is held in memory under a random
   key that is part of the button's id.
4. The caller is told which chat the prompt went to as soon as it is posted.
5. Pressing the button opens a form with one text field. Submitting the form
   hands the value to the caller and to nothing else, without the whitespace
   around it, as [every typed secret](channels.md#the-value-of-a-secret) is
   handed over. Only its length is logged.
6. The request ends when a value arrives or the caller's time runs out. Either
   way the button is removed and the message gains a line saying which
   happened.

Refusals, each shown only to the person who acted:

| Situation | Answer |
|---|---|
| Someone other than the operator presses the button or submits the form | That it is the operator's |
| The button is pressed with no request waiting | That nothing is waiting, ask again |
| The form is submitted empty | That nothing was entered. The request stays open |
| The form is submitted after the request ended | That it expired, ask again |

A value that arrived just as the time ran out is kept, not thrown away. Open
requests live in memory only. A restart forgets them, and the cost is asking
again.

A value too long for the form's field, such as a key file, can come as a file.
The operator replies to the message that has the button and attaches the file.

1. The first attachment is read into memory, never to disk, up to 256 KiB.
2. Its content is handed to the caller byte for byte. A file is not trimmed
   as a typed value is: its last line end is part of a key file. See
   [the value of a secret](channels.md#the-value-of-a-secret). A file that is
   empty or only whitespace is refused, and the request stays open.
3. The operator's message is deleted whatever happened, because a refused
   upload is still a credential sitting in a channel. In a direct message a
   bot cannot delete someone else's message, so the answer asks the operator
   to delete it.
4. The channel answers with the size taken, or the reason it was not taken.

A file from anyone else in reply to the request goes no further. A file in
reply to any other message is an ordinary attachment.

The wording of the prompt lines, the form and the answers is free.

## Slash commands

At every ready the channel registers the operator's commands in each guild it
serves, replacing whatever was there. They are registered for each guild and
not globally, because guild commands appear at once and global ones can take
an hour. A guild that is not served is left alone.

The commands are `quiet`, `clear`, `compact`, `model`, `effort`, `status` and
`auth`. Their descriptions and options are in
[the Discord slash commands](interfaces.md#the-discord-slash-commands) and
[the exact text](exact-text.md#discord-slash-commands). What each does is in
[operator commands](message-path.md#operator-commands).

When the operator runs one:

1. The channel checks the room. A slash command is accepted only where a
   typed command from the operator would be heard: a channel in
   `allowed_channels` or a thread under one. Anywhere else the operator is
   told, visibly only to them, that the agent does not act in that room, and
   the command does not run. The check is the one a message from the
   operator gets, so a thread whose channel Discord will not describe is
   refused too. Commands are registered in guilds and a direct message does
   not offer them. One that arrives from a direct message all the same is
   held to the direct message rule.
2. The channel answers, visibly only to the operator, that the command was
   sent.
3. It hands the core a message from the operator in that channel whose text is
   `!`, the command's name, and the option values in the order Discord sent
   them. The message is addressed and carries no message id. An interaction is
   not a message, so there is nothing to react to.
4. The core handles it exactly as the typed line, and its answer arrives in
   the channel.

Anyone else is told, visibly only to them, that the command is the
operator's. A command from a guild that is no longer served is left
unanswered.

The `model` command offers names as its value is typed: the names the core
accepts that contain what has been typed so far, in the core's own order, 25
at most. Anyone in a served guild can see the list. Only the operator can run
the command.

## Presence

The core can set a status dot (online, idle or do not disturb) and a short
line of text shown as the bot's custom status. No text clears the line. The
channel remembers the last presence that Discord accepted and sends it again
after every ready. What the core shows there is in
[login and model health](login-and-model-health.md).

## The gateway watchdog

A socket can stay open, answer heartbeats and deliver nothing, while REST
still works. Nothing else notices. Silence alone proves nothing, because a
small guild is quiet for hours. So the watchdog provokes the one event that
notifies nobody: it reacts to a message of the bot's own and waits for the
gateway to hand the reaction back.

Every thirty seconds, while the gateway is connected or ready:

1. Do nothing unless the last gateway event and the last probe are both at
   least `[modules.discord] watchdog_silence` old, and no probe is running.
2. Check that REST answers. If it does not, count it and stop. A reconnect
   would not fix that.
3. Pick the target: the message named by `probe_message` if set, otherwise the
   last message the bot sent. With neither, count it and stop. The last
   message sent is used only while its chat is one the agent may act in. The
   probe is a reaction, and a room taken off the list since the message was
   sent gets none. A message named by `probe_message` is the operator's
   choice and is not held to the list.
4. Make one attempt, as below.
5. If the attempt could not place its reaction, count the target as unusable
   and stop. REST answered a moment ago, so the fault is the target, deleted
   or in a room the bot has lost. That says nothing about the socket.
6. If the attempt saw its echo, stop. The socket is alive.
7. Otherwise make a second attempt, and treat it by steps 5 and 6.
8. If the second attempt also saw no echo, the receive path is dead. Close
   the gateway and open it again with a fresh identify, unless a forced
   reconnect happened in the last five minutes.

When that open fails, the socket is closed and nothing else will open it. The
gateway library reopens a socket that dropped, not one it was told to close.
So the watchdog owes the open and tries it again: first after thirty seconds,
then after twice the last wait each time, up to ten minutes, until it
succeeds. The state stays `reconnecting` for as long. While the open is owed a
tick does nothing else, since there is no socket to probe. If the socket is
found up at a tick, because the library's own reconnect was racing the forced
one, nothing is owed any more.

One attempt:

1. Add the probe reaction to the target.
2. Wait up to fifteen seconds for the bot's own reaction, with that emoji on
   that message, to arrive from the gateway.
3. If it has not arrived, wait up to thirty seconds more, and count the echo
   as late if it comes.
4. Remove the reaction, and wait for the removal before going on, so a second
   attempt does not race it.

Only the probe's own reaction counts as the echo. The bot reacts to its own
messages for other reasons.

The channel never tells the session about a reconnect. It is logged and shown
in status, with counts of probes, late echoes, retries, failures, REST
failures, missing targets, forced reconnects and further tries at an open that
failed, and the last result. Messages sent to the bot during the silence are
lost.

## Status

The channel's entry in the status tool shows the gateway state, the bot's
user, the gateway latency, the time and kind of the last event and how long
the socket has been silent, the last heartbeat, counts of connects and
disconnects, the guilds by name, the watchdog's counters, and a summary of the
access rules. The summary gives counts and never ids. Status is read by the
session, and the session does not need a copy of the allowlist.

## Extra tools

The tool bus offers these with `discord_` in front of each name. Arguments and
results are in [the Discord channel's tools](interfaces.md#the-discord-channels-tools), and the descriptions
the agent reads are in
[the exact text](exact-text.md#discord-tool-descriptions). Every tool that
takes a chat resolves it as [Sending](#sending) does.

| Tool | What it does | Rules |
|---|---|---|
| `upload_file` | Sends one local file to a chat, with an optional caption, shown name, alt text and spoiler flag | The upload rules apply. The size limit follows the guild's boost tier. A caption over 2,000 characters is refused, since it goes on the one message that carries the file and cannot be split. The core reviews the caption and closes the turn |
| `list_channels` | Lists the channels and active threads the agent may act in, grouped by guild id | Only allowed channels and the threads under them are listed. Threads are asked for separately, because the channel listing leaves them out |
| `pin`, `unpin` | Pins or unpins a message | |
| `fetch_message` | Returns one message in full | |
| `delete_message` | Deletes a message and returns what went | A pinned message is refused unless the caller forces it. What went is captured before the delete, since afterwards it is the only trace |
| `list_pins` | Lists a chat's pinned messages, fifty at most, and whether there are more | Falls back to the older listing only when Discord does not know the newer one |
| `send_dm` | Opens a direct message with a user and sends text | The direct message rule is checked before the conversation is opened. The core reviews the text. It closes no turn |
| `create_thread` | Starts a thread in a channel, from a message when one is given | A thread cannot start from a thread. The thread archives after a week of quiet |
| `create_channel` | Creates a text channel or a category | Private unless asked otherwise. The result says the operator must list it before the agent can use it |
| `fetch_attachment` | Downloads a file by its Discord link and returns the path | Only secure attachment links on Discord's two attachment hosts. The link names the channel the file was posted in, and that channel must be one the agent may act in, except for [a forwarded file](#fetching-a-forwarded-file). Up to 512 MiB, with five minutes to arrive |

For `create_channel`, the guild is the one named, else the access file's
single `guild`, else the only guild served. With several served and none named
the tool asks which. A private channel denies view access to `@everyone` and
allows it to the bot.

`list_channels` lists a served guild with nothing allowed in it as an empty
list.

### Fetching a forwarded file

A forwarded file keeps the link of the channel it was first posted in, and
that is often a channel the agent may not act in. The file was still put in
front of the agent by someone it hears, and under the attachment cap it was
downloaded on arrival without asking. So the channel remembers the attachment
id of every file on a forward it shows the agent, with every chat it was
shown in. A forward is shown when it arrives on a heard message, and when
history, `fetch_message` or `list_pins` lists it.

`fetch_attachment` takes a link whose channel fails the rule when its
attachment id is remembered and the agent may still act in a chat the
forward was shown in. Any one of them is enough: a file shown in two chats
stays fetchable when one of them comes off the list. When none is left, the
refusal is that of the chat it was last shown in. Nothing else from the
first channel is let through by this: another file's link from the same
channel is refused. The list is held in memory only, 1,024 files, the one
shown longest ago dropped first. A file that is kept keeps every chat it was
shown in, however many: a showing is never dropped while its file is on the
list, so the first chat is as good as the last. The chats the agent may act
in are what bound them. After a restart, or once a file has dropped out,
`fetch_message` on the forward shows it again.

`pin` and `unpin` are (minimally tested).

## When something is missing, slow or wrong

| What | What the channel does |
|---|---|
| No token, or the gateway will not open | The start fails with the reason |
| The access file is unreadable | See [above](#when-the-access-file-cannot-be-read) |
| Discord is slow to describe a channel | The lookup is given ten seconds. A guild message is then judged on the ids it carried. A thread whose channel is unknown is not heard through its parent. A direct message is judged on its author alone, because nothing on the message says whether it came from a group. The agent still cannot answer there until the channel can be described |
| The core does not take a message in ten seconds | The message is dropped with an error in the log, and is not remembered |
| The event queue is full | The gateway waits. Nothing is dropped |
| A download fails or runs over | The message is delivered with the link only |
| The gateway delivers nothing while REST works | The watchdog reconnects |
| The watchdog's reconnect cannot open the gateway again | The watchdog keeps trying the open, further apart each time, until it succeeds |
| REST is down as well | The watchdog records it and waits |
| An interaction cannot be answered in three seconds | It fails on Discord's side, and a warning is logged |
| A component or form the channel did not post | Left unanswered, which Discord shows as failed |
| `[agent] operator_chat` is a direct message and `dm_policy` is `none` | Every notice to it is refused and logged. The channel reports it to `doctor`, to the core at start and before a re-login, which is then not started |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Message length | 2,000 characters | One message, the split size, the longest edit | Discord's limit |
| Alt text length | 1,024 characters | A file's description on the way out | Discord's limit |
| Earlier text on an edit | 1,000 characters | How much of the old text an edit carries | not recorded |
| Remembered texts | 4,096 messages | Texts kept for edits, oldest dropped first | not recorded |
| Core handoff wait | 10 seconds | How long a message waits for the core | not recorded |
| Discord lookup wait | 10 seconds | Channel, member, sticker and own-user lookups | not recorded |
| Event queue | 1,024 events | Events waiting for the worker | not recorded |
| Role memory | 10 minutes | How long the bot's roles in a guild are kept | not recorded |
| Follow-up window | 5 minutes | How long a window stays open after the bot's message lands | not recorded |
| Recent addresser | 10 minutes | How recently someone must have addressed the channel to be covered | not recorded |
| Echo wait | 5 seconds | How long a send waits for its own message before the stand-in | not recorded. The echo normally lands well inside a second |
| Download wait | 30 seconds | One inbound attachment | not recorded |
| Attachment life | 24 hours | How long a downloaded folder is kept | not recorded |
| Sweep interval | 1 hour | The time between sweeps of old downloads | not recorded |
| Sweep retry | 1 minute | How soon a sweep that gave way to a download looks again | not recorded |
| Forwarded files remembered | 1,024 files | Files on forwards the agent was shown, for the fetch tool. The chats kept for one file have no number of their own | not recorded |
| History default and most | 20 and 100 messages | One history call | 100 is Discord's page size. 20 is not recorded |
| Sticker listing wait | 3 seconds | How long a listing waits for sticker descriptions | not recorded |
| Sticker retry | 10 minutes | How long a failed sticker lookup stands | not recorded |
| Interaction deadline | 3 seconds | Answering a button, form or command | Discord's limit |
| Form field length | 4,000 characters | The secret form's one field | Discord's limit |
| Form title and label | 45 characters each | The secret form | Discord's limit |
| Custom id | 100 characters | Button and form ids | Discord's limit |
| Secret key | 12 random bytes | The key of an open secret request | not recorded |
| Secret file size | 256 KiB | A secret sent as a file | not recorded. It is far above any credential and far below a mistaken upload |
| Secret file handling | 40 seconds | Reading, deleting and answering a secret file | not recorded |
| Autocomplete choices | 25 | The `model` command | Discord's limit |
| Command registration | 30 seconds | Registering commands and presence after a ready | not recorded |
| Watchdog tick | 30 seconds | How often the watchdog looks | not recorded |
| Probe echo wait | 15 seconds | The first wait for the reaction to come back | first guess: a REST round trip and the event back |
| Late echo wait | 30 seconds | The further wait before an echo is given up | first guess |
| Reconnect gap | 5 minutes | The least time between forced reconnects | Discord limits how often a bot may identify |
| Reopen wait | 30 seconds, doubling to 10 minutes | Between tries at an open that failed after a forced reconnect | 30 seconds is one watchdog tick. 10 minutes is where the gateway library caps its own reconnect |
| Upload limit | 10, 50 or 100 MiB | A file sent, by boost tier (none or one, two, three) | Discord's limits |
| Fetch limit | 512 MiB | A file fetched by link | Discord's ceiling is 500 MiB |
| Fetch wait | 5 minutes | A file fetched by link | not recorded |
| Thread archive | 10,080 minutes | A created thread's quiet time before it archives | not recorded. It is one week |
| Pins listed | 50 | One pin listing | Discord's page size |
| Deleted excerpt | 140 characters | The text kept of a deleted message | not recorded |
| Typing renewal | 8 seconds | How often the core should renew the indicator | Under the ten seconds Discord shows one call for |
