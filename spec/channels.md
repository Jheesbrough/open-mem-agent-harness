# Channels

Part of the [harness specification](../SPEC.md#channels).

A channel is a bridge to one place people talk: [the Discord channel](discord.md),
[the Signal channel](signal.md), [the door](door.md), the console channel
described at the end of this file. This file is the contract every channel
meets, and the three things channels share: chat ids, message splitting and
the upload check.

A channel owns its own policy: who is allowed, which rooms are heard, who the
operator is, and what counts as addressed to the agent. It owns its platform's
limits and its own extra tools. It does not know memory exists, it does not
write what the session reads, and it makes no typing decisions: no timers, no
renewals, no caps. The core writes
the paste from what the channel reports, and the channel's send is the only
way a word reaches a person.

## Building a channel

Every channel is a module with a name of its own, and the program knows every
module built into it by name. Two modules with one name is a fault in the
build and stops the start.
Nothing is on unless `[modules.<name>] enabled` is true, and a module that is
enabled and was not built in is an error.

When the core builds a channel it hands it:

| Given | What it is for |
|---|---|
| Its name | The prefix of its chat ids and its tool names. |
| A reader for its own configuration section | The core does not read the section. A key the channel does not know is an error. |
| A state directory of its own | Already created, under the core's state directory, owner-only. |
| A path resolver | Turns a configured path into an absolute one the way the core does. A leading `~` is the home directory. A relative path is relative to the configuration file. |
| The model names the operator's model command accepts | The configured table first, then the CLI's aliases. For a channel that offers them as the name is typed. |
| A way to say "I sent something to this chat myself" | For a message the channel puts into a chat by a path of its own, such as an upload. The core takes that chat's typing indicator down. |

## What a channel provides

| Operation | Contract |
|---|---|
| Name | The channel's name. |
| Start | Is given the queue for accepted messages and a stop signal. It returns once the channel is set up to receive. A channel whose service is not answering yet may return and keep trying in the background, and says so in its status. It fails only for a fault that waiting will not mend, such as a bad setting. Until the stop signal fires, it puts every message it accepts on the queue. There is no separate stop operation: when the signal fires the channel stops receiving and lets go of its connection. |
| Send | Sends one outgoing message to a chat it issued, and returns the ids of the messages that made. It splits the text to its own limit. |
| Edit | Replaces the text of a message it sent. |
| React | Puts one emoji on a message. |
| Typing | Shows the typing indicator once, or clears it where the platform can. Where the platform cannot clear one, clearing succeeds and does nothing. |
| History | Returns up to a number of recent messages in a chat, optionally before a given message: id, author, text and time for each, and its marks. A mark is the words inside one marker for something the text alone would hide, such as a sticker, a forward or that the message is pinned. The text holds only what its author wrote. The core writes the marks after it, as [the message path](message-path.md#what-the-session-is-pasted) describes. |
| Tools | Its own extra tools. See [channel tools](tool-bus.md#channel-tools). |
| Status | Anything that can be shown in the status report. |

The core calls send, edit, react and history only with chat ids whose prefix
is the channel's name.

### What it reports with a message

| Field | Meaning |
|---|---|
| Chat id | Where it came from and where a reply goes. |
| Room | The place as a reader would name it, such as `#general`. It goes in the header and is not used for routing. |
| Author | An id, a handle, a display name, and whether this is the operator. The operator mark is the channel's own judgement from its allow-list, and the core trusts it. |
| Text | What was written. |
| Attachments | For each: a name, a content type, a size, the local path once the channel has fetched it or an address when it has not, and the sender's description of it if any. |
| Reply to me | The message replies to one of the agent's own. |
| Reply-to id | The id of the message replied to, when known. |
| Quote | The message replied to as the channel was shown it: its id, its author's name and how it began. Absent when the channel was not given it. |
| Mentioned | The agent was mentioned. |
| Addressed | The channel's judgement that the message is for the agent: a direct message, a mention, a reply, its name, the middle of a conversation. |
| Shared | Other people can read the room. The conscience then treats a reply as said in company. |
| Command only | The channel would not have delivered this as talk (it was said without a mention in a room that asks for one) and passed it on only because it is shaped like an operator command. The core runs or refuses it as a command and otherwise drops it. |
| Edit | The message is a change to one already sent, with the earlier text when the channel knows it. The core [pastes it and does nothing else](message-path.md#an-edited-message). |
| Message id | The platform's id for the message. May be empty. |
| Time | When it was sent. |
| Stickers | Each sticker the message carried, apart from the text: the words that go inside its marker. On Signal that is the reference its own sticker tool takes. On Discord it is the sticker's name and, when known, its description. |
| Forwards | Each forwarded message the message carried, apart from the text: the forwarded words. The forward's files join the attachments. |

The text holds only what the person wrote. A channel never writes a sticker
or forward marker into it. The core writes the markers into the paste after
the text, unquoted, and quotes only the person's own lines that open with a
bracket. See [what the session is pasted](message-path.md#what-the-session-is-pasted).

### What it is given to send

| Field | Meaning |
|---|---|
| Text | May be empty when there are attachments. |
| Reply to | The id of the message to reply to. A channel with no such notion ignores it. |
| Ping | Also notify the author of the message replied to. Off unless the agent asks, because a run of replies would otherwise notify the author on every line. A channel with no such notion ignores it. |
| Attachments | Files to send. Each carries the open, already checked file. The channel sends from that and opens the path only when no open file came with it. |

## Optional capabilities

A channel may also offer any of these. The core asks each channel which it has.

| Capability | What the channel does | What the core uses it for |
|---|---|---|
| Receives files | Keeps files people send in one directory of its own inside its state directory, and names it. Before any channel starts, each such channel is told every channel's received directory. | A reply may send a file from a received directory although the state directory around it is closed. A picture that came in on one channel can go out through another's tool. |
| Asks for a secret | Asks one person for a secret where the room cannot read it, and returns the value to the caller only. It reports where the prompt went as soon as it is out, which may not be the chat that was named. An ask that fails before the prompt is out never reports a place. A secret may arrive as a file of at most 256 KiB. What comes back follows [one rule for every channel](#the-value-of-a-secret). | Re-login and `request_secret`. See [login and model health](login-and-model-health.md). A channel without this cannot be used to log in again. |
| Says who answers a secret | Says whether a secret asked of a chat would be answered by the operator. | `request_secret` lets only the operator's answer [replace a secret already filed](login-and-model-health.md#the-secret-request-tool). A channel that asks for secrets and does not have this is taken to be answered by somebody else. Discord and the console always say yes. Signal says yes for the operator's own direct messages only. |
| Files a chat under one id | Says which chat id a chat is filed under, for any id the channel would accept for it, and gives back the id unchanged when it knows no other. It may ask its service, within the time it is given. Asked with no time at all, it answers from what it already holds. | [One chat, one id](#one-chat-one-id). The Signal and Discord channels have it. |
| Says when a chat id has changed hands | Lists each chat id of its own that has passed from one chat to another. For each it gives the id the earlier chat is filed under now, or none when that chat is nobody's the channel still hears, and the time the change falls at, on the clock its messages are timed by. It answers from what it holds. It goes on listing a change for as long as it keeps a record of it, and it records a change before it hands over the first message of the id's new chat. It records nothing new between being built and being started: what it lists before it is started is taken as an earlier run's. | [An id that changes hands](#an-id-that-changes-hands). The Signal channel has it, for a number that passes to another account. |
| Checks the operator chat | Says, without sending anything, whether its own settings will keep the core's notices out of a chat, and what to change. It answers from what it can know at the time: from the configuration before it is connected, and from its service afterwards. | `doctor` warns. The core logs the same warning at start, and does not start a re-login whose link could not be delivered. See [the re-login](login-and-model-health.md#the-re-login). The Discord channel has it, for a direct message under a policy of no direct messages. |
| Shows presence | Shows a colour and a short line to everyone who can see the agent. Online means it answers as usual. Idle means it answers, on a fallback model. Do-not-disturb means what is sent gets no answer. | Quota, model and login state. See [login and model health](login-and-model-health.md). |
| Reactions land | Says whether a reaction lands on a person's message where they see it. | Acknowledging operator commands with a tick or a cross. Without it the core answers a command in words. The cross on a message that could not be pasted is sent as a reaction either way, and is simply not seen where reactions do not land. |
| Indicator lapses | Gives the interval at which its typing indicator must be shown again. | The core renews the indicator at that interval. A channel without it is taken to hold one show until cleared. |
| Notes a send | Sends as Send does, and hands back a short note with the ids when there is something the sender should know about a message it took. | The answer to `reply` carries the note after the ids. [The specialists](specialists.md) have it, to say a reply was queued behind a hold. Nothing in the note reaches a person. |
| Runs sessions | Receives the core's surface for modules that run sessions. See [the host surface](host.md). | [The specialists](specialists.md). A message such a module hands in is never read as an operator command. |
| Waits for its own work | Does work in the background beyond answering the core's calls. Asked to wait, it begins no new work and returns when what was in flight is over, or when the time it is given runs out. | [Shutting down](message-path.md#shutting-down): the core waits for such a channel before it lets go of the session and returns, so the channel's last saves are on disk and nothing of it reaches the store afterwards. [The specialists](specialists.md) have it. |

### The value of a secret

A channel that asks for a secret hands back the secret as the person meant
it. The channel is the one that knows how it arrived, so the rule is the
channel's to keep, and it is the same for every channel:

- A value somebody typed or pasted, into a form, a message or a line, comes
  back without the whitespace around it. A pasted token picks up a line end
  or a space nobody chose, no client shows either, and a token filed with
  one fails wherever it is used.
- A value sent as a file comes back byte for byte. A key file's last line
  end is part of the key, and OpenSSH refuses a private key without it.
- Whitespace inside a value is never touched.
- A value that is only whitespace is no answer. The request stays open.

The caller files what it is handed and trims nothing. See
[`request_secret`](login-and-model-health.md).

## Chat ids

A chat id names one place a message can come from or go to. It is the
channel's name, or the channel's name, a colon, and the channel's own id for
the place. The channel's own id may contain colons.

| Example | Channel | The channel's own part |
|---|---|---|
| `console` | console | none |
| `discord:111111111111111111` | discord | `111111111111111111` |
| `signal:group:abc` | signal | `group:abc` |

The text before the first colon is the channel. With no colon the whole id is
the channel. The prefix lets the core route a reply without asking any
channel.

### One chat, one id

A channel may accept more than one id for one chat. A Signal person can be
named by their number or their account id. A Discord direct message can be
named by its own channel id or by the user id of the person in it. Every
message from the chat carries one of them: the id the channel files the chat
under. The core keeps everything it holds for a chat by that id: its open
turn, when the agent last spoke there, what was sent, its recent lines, and
the chat id on the tape.

So wherever a chat is named to the core from outside, the core first asks the
chat's channel which id the chat is filed under, and uses that id from then
on. This holds for every core tool that takes a chat id, for a channel's own
tools that speak, for the chat a draft is checked for, and for a message as
it is taken off the queue. A reply typed to a person's other id then answers
the turn that person's message opened, and is not kept as a word said in a
chat nobody wrote in.

A channel's answer can change while it runs. Signal learns that a number and
an account id are one person from the first message that carries both. So
each time a message arrives or a chat is named, the core also asks about the
ids it already holds for that channel, and moves what it holds under an id
that is no longer the chat's. Where both ids hold something, the newer
stays: one chat has one open turn, for its latest message. A typing
indicator or a typing plan under the old id is ended, not moved.

How long the channel has to answer depends on who is asking. A message never
waits: on the message path, and for the nudge, every id is asked about with
no time at all. A call the agent made has time, and the ids the core holds
are asked about with the same time as the id the call named. So something
held under an id the channel could not place when it was written is moved
the next time the agent names the chat by any of its ids, and not only when
the channel happens to learn the id by itself. One held id is asked about
with time at most once a minute, because an id the channel can never place,
such as a room since deleted, would otherwise be looked up on every call for
as long as the core holds it.

The answer is asked for again wherever something is kept after a wait, and
what is kept is written in the same short lock that moves things, so it
cannot land under an id that was emptied a moment before. A message's turn
is opened under the id the chat is filed under once its paste has landed,
which may not be the id it had when it was taken off the queue.

Nothing held under an id is moved while a call that holds
[the chat's send lock](message-path.md#locks-and-ordering) is in flight for
that id. Such a call reads the chat's open turn when it starts and closes it
when it ends, seconds later, and it ends under the id it began with. What it
held moves when it ends. Meanwhile:

- A call that names the chat, by either id, waits for the call in flight
  before anything moves. The same reply sent again by the chat's other id is
  then a retry of the first, and is not sent twice.
- A message does not wait. It is kept under the id the chat is filed under
  now, and the chat holds something under both ids until the call ends.
- The nudge for a turn still held under the old id looks under that id too.

A call is counted as in flight under the id its channel gave, and by then
that answer is a moment old. A channel that paired two ids in that moment
left one call counted under an id that was no longer its chat's, and a retry
by the other id, counted in the same moment, took the other lock: both
sent. So once a call is counted it asks the channel again, for what the
channel holds and no more:

- If its id is no longer the one the chat is filed under, it gives the id up
  before it has read or written anything, and starts again under the id that
  is.
- If another id with a call in flight is now filed under its own, it gives
  its id up, waits for that call, and starts again. This is for the call
  counted later of the two. The ids in flight are listed before the channel
  is asked, so a call counted after that listing was not asked about.

A call goes on only when an answer given after it was counted agrees with
what it is counted under. What is left is a pairing the channel learns after
both calls have been counted and have asked again. Nothing can see that one
in time, and both calls send.

A channel may learn where a chat is filed only by sending to it. Discord
learns the id of a direct message named by its person by opening it. When
that fails each time the channel is asked before a call, and works inside
the send, the call was counted under the id as typed. It read no turn there
and closed none, and the message it had answered stayed open. So after a
call has put something in front of a chat, the channel is asked once more,
for what it holds. When it now files the chat under another id:

- The turn kept under that id is closed by
  [the rule every such call closes by](message-path.md#turns), the chat's
  last-spoke time is set there, and its indicator comes down.
- The message the call answered there is the one it named, in `reply_to` or
  as the message reacted to. With none named, it is the one that was open
  when the call began. A turn opened since then is left open: it may have
  replaced an earlier one, and a message pasted during a send has not been
  answered.
- The line on the tape for what went out names that id, and a channel tool's
  send is recorded for [the resend check](message-path.md#the-resend-check)
  with that id in its key, as a retry will spell it.
- What the call was counted under is still let go under the id it began
  with, and what it kept there moves when it is.

The review comes before the send, so a reply in this state is still judged
with nothing asked.

A channel without this capability has one id for each chat, and the core
uses the id as given. The store is not rewritten: turns already on the tape
under an earlier id stay under it.

### An id that changes hands

Filing says which id a chat is kept under. It cannot say that an id now
names a different chat. A Signal number that passes to another account is
still filed under itself, and what the core holds under it belongs to the
person who had the number before. Left there, their unanswered message would be
nudged about, and the answer would go to whoever holds the number now.

A channel that can tell says so: which id, the id the earlier chat is filed
under now, or none when the channel no longer hears whoever that was, and
the time the change falls at. The core asks each time it asks where chats
are filed, after it has asked, and takes each change once.

- What it holds under the id goes to the earlier chat's id: the open turn,
  what the chat was left with, the last-spoke time, the recent lines, and
  the note that this was the chat pasted most recently. Where that chat
  already holds something, the newer stays. With no earlier chat it is
  dropped. A typing indicator or a typing plan under the id is ended.
- A change is taken after any move between ids that was learned in the same
  pass. A number and an account id that were one chat until the number
  changed hands can come as a move into the number and a change out of it,
  and taken the other way round everything would end with the number's new
  holder.
- The record of recent sends stays under the id. It is a record of calls by
  the id they named, kept so that a retry is not sent twice, and a retry
  names the same id.
- A change does not wait for a call in flight under the id, where a move
  between a chat's two ids does. There the call and what it holds are one
  chat's. Here they are not, and what the earlier holder left would be
  mixed with what the new holder's first message put there meanwhile. A
  call that holds the id asks the channel again just before it puts
  anything in front of the chat. If the id has changed hands since the call
  was counted, the call fails and nothing is sent, and the answer says
  where the earlier holder is now. This holds for `reply`, `edit`, `react`
  and a channel's own tools that speak.
- From a change until a message of the id's present holder has been pasted
  to the session, every call that would put something in front of the chat
  under that id fails and nothing is sent. The session has read nobody
  under the id but its earlier holder, so whatever it sends there is for
  them, whenever the call was made. The answer says where the earlier
  holder is now, in words of its own. This is the agent answering from a
  header it was pasted before the number moved. A message of the earlier
  holder's that arrives late does not end it. An edit from the present
  holder does, as a new message does.
- That holds only for a change that falls in this run. A channel that keeps
  its record across a restart lists changes from years back, and the
  session outlives a restart: it may long since have met the id's present
  holder, and nothing of theirs is pasted again at start-up. A change is
  from an earlier run when the channel lists it before it is started. It is
  not judged by its time against the clock, because a change found in a
  backlog read at start-up carries the time its message was sent, which is
  before the run began, and its holder is new to the session all the same.
  Which ids are still waiting for their present holder's first message is
  held in memory only.
- The earlier chat may be filed under another id later, as any chat may.
  The channel then lists the same change with that id. Nothing is taken a
  second time: the channel says so for the id the chat was filed under, as
  [for any chat](#one-chat-one-id), and what went there moves with the rest
  of what the core holds for that chat. A late message goes to the id the
  channel lists now.
- A message that still carries the id is held against the time of the
  change, when it is taken off the queue and again when its turn is opened
  after the paste. One sent before that time belongs to the earlier chat. It
  is handled under that chat's id, and dropped when there is none. A
  message with no time is taken as the present holder's.
- [The nudge](message-path.md#the-owed-a-word-nudge) follows its turn. Armed
  under the id, it finds the turn under the earlier chat's id and names that
  chat.

The channel records a change before it hands over the first message of the
id's new chat, so nothing of the earlier chat is left under the id when
that message is handled. A channel that keeps its record across a restart
goes on listing the change, and the time still decides whose a late message
is.

A send already handed to the channel when the change is learned goes where
the service delivers it. The check before a send and the send are two steps,
and a channel learns of a change from its service in its own time, so a
change read in between is not seen. A call made after the present holder's
first message was pasted, by a turn of the session's that was already
running and has not read that message yet, is not refused either, unless it
names a message the channel can tell is from before. See
[the Signal channel](signal.md#the-author-of-an-older-message). The store is not rewritten here either: turns on
the tape from before the change stay under the id.

## Message splitting

Channels share one splitter. It cuts a text into pieces that each fit a limit.
Each channel calls it with its own limit. The limit and every length here
count Unicode code points, never bytes, so no character is torn. A channel
whose platform counts some other way picks a limit that is safe under the
platform's count.

What a rebuild must keep:

1. No piece is longer than the limit. A limit below 1 is read as 1.
2. Nothing is lost. The pieces in order hold the whole text, less the one
   separator dropped at each cut (a blank line, a line end or a space) and
   plus the fence lines added under rule 4.
3. Every text splits in finite time, whatever the limit.
4. No piece leaves a code fence open. A fence that spans a cut is closed at
   the end of one piece and reopened with the same language tag at the start
   of the next. An unclosed fence renders as monospace that swallows the rest
   of the message.
5. Line endings are normalised first. Empty text gives no pieces. Pieces are
   not trimmed.

Where it cuts, best first:

1. At a blank line outside any fence, when at least half the limit, rounded
   down, is in the piece before it. The last such blank line is used.
2. At a line end.
3. Inside a line that is too long for a piece of its own: at the last space
   with more than half the available room, rounded down, before it.
4. Otherwise in the middle of a word, at exactly the available room.

Fences:

- A fence line is a line whose first characters, after spaces and tabs, are
  three backticks. Outside a fence it opens one, and the rest of the line,
  trimmed, is the tag. Inside a fence it closes it.
- A piece that ends inside a fence gets a line end and three backticks added.
  The next piece begins with three backticks and the tag. Room for both is
  held back while lines are fitted: 4 characters for the closer on any piece
  that may end inside a fence, and the reopened header with its line end on
  the piece after a cut.
- A fence is carried this way only when a piece can hold the reopened header,
  a line end, one character and the closer, which is the header's length plus
  6. Under a smaller limit the fence lines are split as ordinary text. This
  is what makes rule 3 hold.
- A text that ends inside a fence has the closer added to its last piece.

Beyond these rules the exact cut points are the rebuild's choice. The table
shows what the rules give. A line end inside a piece is written as `⏎`.

| Input | Limit | Pieces | Why |
|---|---|---|---|
| `one two three`, a blank line, `four five six seven` | 16 | `one two three`, `four five six`, `seven` | The blank line, then the last space |
| `alpha⏎beta⏎gamma` | 11 | `alpha⏎beta`, `gamma` | A line end |
| `alpha beta gamma` | 11 | `alpha beta`, `gamma` | The last space that fits |
| `aaaa bbbbbbbbbbbb` | 10 | `aaaa bbbbb`, `bbbbbbb` | The only space has 4 characters before it, not more than half of 10, so the word is cut |
| `a`, a blank line, `b`, a blank line, `c d e f g h` | 8 | `a⏎⏎b`, `c d e f`, `g h` | The first blank line has too little before it. The second is used |
| 25 letters with no space | 10 | 10, 10 and 5 letters | No space to cut at |
| 7 two-byte letters | 3 | 3, 3 and 1 letters | Counted in code points |
| A fence tagged `go` holding `line one`, `line two`, `line three` | 24 | Three pieces. Each is the header, one of the lines and the closer | The fence is carried |
| Three backticks, then `open never closed`, with no closing line | 12 | Four pieces: `open`, `neve`, `r cl`, `osed`, each between three backticks and a closer | The room inside a carried fence is 4, and every piece is closed |
| A fence tagged `go` holding `x` | 5 | The header alone, then `x⏎` and three backticks | The limit is under the header's length plus 6, so the lines are split as text |

## The upload check

Sending a file is the one thing that can move a secret off the machine, and no
credential ever leaves in any form. Every outgoing file passes one check,
whether the core is sending a reply's attachment or a channel is running its
own upload tool.

The caller supplies a list of denied directories, a list of received
directories (see [Optional capabilities](#optional-capabilities)), and a list
of credential files refused by identity. The check, in order:

1. Make the path absolute and resolve every symlink. Every later check runs on
   where the path lands.
2. Refuse anything that is not a regular file, before opening it. Opening a
   named pipe for reading waits for a writer, and opening one at all wakes a
   writer on the other end.
3. Open the file without waiting.
4. On the open file: refuse if it is not regular. Refuse if the path no longer
   resolves to itself, or no longer names this same file. It was swapped
   between the look and the open.
5. Refuse a file with more than one name on disk. A hard link has no symlink
   to resolve, and the other name may be the credential's.
6. Refuse a file that is the same file as any listed credential file.
7. Refuse a file inside a denied directory. The directory is resolved too,
   because a secrets directory is often a link into a mount. One exception: if
   the file is inside a received directory, a denied directory that contains
   that received directory does not count.
8. Refuse a file with a credentials directory anywhere on its path. For a
   received file only the path below the received directory is read, because
   where the operator put the state directory is not the file's doing.
9. Refuse a [credential-shaped file name](exact-text.md#credential-shaped-file-names).

Directory names refused wherever they sit on a path, compared without regard
to case: `secrets`, `.secrets`, `secret`, `.secret`, `credentials`,
`.credentials`, `.ssh`, `.gnupg`, `.aws`, `.azure`, `.kube`, `.docker`,
`gcloud`, `.gcloud`, `.password-store`, `.claude`, and the pairs `.config/gh`
and `.config/harness`.

Directories denied under the agent's home: `.secrets`, `.ssh`, `.gnupg`,
`.aws`, `.azure`, `.kube`, `.docker`, `.password-store`, `.claude`,
`.config/gh`, `.config/gcloud`, `.config/harness` and the default state
directory. A caller adds the state directory it was actually given. The core
also adds `[session] secrets_dir`, and lists as credential files every key and
token file the configuration names, for every module whether enabled or not,
and the configuration file itself.

A name refused by mistake can be renamed. A credential let through cannot be
undone. So the name rules lean towards refusing, and a refusal says how to
proceed. The wording is in [upload refusals](exact-text.md#upload-refusals).

What comes back is the open file and its size at that moment. The sender reads
from that open file and never reopens the path, since a path checked and then
reopened by name could be swapped in between. Reading hands out at most the
checked size. A file that grew or shrank while it was being read is an error.
What goes out is never something other than what was checked.

On a platform with no hard-link count and no named pipes, steps 2 and 5 pass.

## The console channel

The console channel is standard input and output, so the harness can be talked
to with no bridge at all. It has one room, with the chat id `console`. The
person at the keyboard is the operator, named by `[modules.console] name`.

- On start it prints one line of instructions and a prompt.
- It reads input a line at a time, with no cap on line length, so a long paste
  arrives whole. Blank lines are skipped. A last line with no line end is
  still delivered. At end of input it stops reading.
- Each line becomes a message in the room `console`, from the operator, marked
  addressed and not shared, with the next number from a counter as its id.
- Send prints the text and a fresh prompt and returns the next number from the
  same counter as the id. It refuses any chat id but its own. Attachments and
  the reply-to id are not shown.
- Edit and react each print one line saying what was done.
- Typing shows nothing. The console only notes the last value it was given, so
  that its status can report it. History is always empty. It has no tools.
  Its status is the configured name and that last typing value.

Of the optional capabilities it offers two: it asks for a secret, and it says
the operator answers one, since whoever is at the keyboard started the
harness. Reactions do not land there, so operator commands are answered in
words.

### The console's secret prompt

The person at the keyboard is the only reader of a terminal, so the console
asks as the Signal channel does in a direct message: it prints the prompt, and
the next line typed is the answer. What a terminal adds is the echo. Every key
typed is drawn on the screen and kept in the scrollback of whatever the
console runs under, so the echo is off for as long as the ask waits, and
through the grace after an ask that ran out.

1. Refuse any chat id but `console`. Refuse when the console has not started
   reading or has stopped, and when an ask is already waiting.
2. Turn the terminal's echo off. The terminal still edits and ends the line,
   and the line end is still drawn, so Enter is seen to land. Input that is
   not a terminal, such as a pipe, has no echo and is read as it is. So is a
   terminal that already does not echo: it was handed over that way, as an
   editor that draws the typing itself hands over its shell buffers, and
   nothing about it is changed. If the echo of a terminal cannot be turned
   off, refuse, before anything is printed. A secret asked for and then shown
   is worse than one not asked for.
3. Record the ask, then print the prompt and a line saying that what is typed
   next is not shown and goes to the harness only. Report the chat `console`
   as where the prompt went.
4. The next line with anything on it is the answer. It is taken before it can
   become a message, trimmed as [a typed secret](#the-value-of-a-secret) is,
   and handed to the asker. The console prints only how long it was. A blank
   line is not an answer and not a message. The ask stays open and says so.
5. However the ask ends, the echo is put back as it was. An ask that ran out
   has not ended until its grace has. An ask can begin a moment before the
   one before it, already answered, has let go of the terminal. The echo is
   then turned off once, and put back when the last of them lets go.

When the asker's time runs out with no answer, the console says the request
has expired and a grace of one minute begins. The next line typed in that
minute is discarded unread and the person is told. A line being typed as the
time ran out is most likely the secret, and a line that reached the core
would be pasted into the session. The cost is one ordinary line, which has to
be typed again. A blank line does not use the grace up.

The echo stays off through the grace, and the console says so when it says
the request has expired. The line the grace discards is as likely the secret
as the one the ask waited for, and with the echo back it would be drawn on the
screen while it was thrown away unread. The echo is put back by whichever
comes first:

- the late line is discarded;
- the minute passes with nothing typed. The console does this on a clock of
  its own, since no line arrives to end the grace and the next thing typed
  would otherwise be typed unseen;
- the console stops;
- a new ask begins. It takes the hidden terminal over as it is and puts the
  echo back when it ends. It does not turn the echo off a second time, which
  would record "off" as the state to go back to.

When the console stops, an ask that is still waiting ends with an error, and
a grace that is still open ends. The echo is back by the time the stop is
done. The stop puts it back itself and does not leave it to the asker: the
core's wait for a requested secret outlasts the stop signal, and after a fault
in the reading of the keyboard nothing else of the harness runs again.

A harness that is told to stop puts the echo back once more before the
process ends, and asks for no secret after that. A channel is told to stop
and is not waited for, so the console's own restore could otherwise lose to
the exit. An interrupt, a terminate and a hang-up all stop the harness this
way. See [run](command-line.md#run).

A process that is killed outright cannot put the echo back, and neither can
one that ends on a fault outside the console. The terminal is then left not
echoing, as it is after any program killed while it read a password. The
next harness started on that terminal undoes it. The state a hiding leaves,
echo off with the line end still drawn, is one nothing else leaves a terminal
in, and the echo was on before the hiding began. So a console that finds a
terminal in that state at its start turns the echo back on, puts the line
end's echo back off, and says so in one line. It does not turn on an echo
that is only off: that terminal was handed over not echoing, and turning it
on would draw every line twice there and stay so after the harness had gone.

The value is never printed, logged or kept by the console.

A read that is waiting on an open terminal cannot be interrupted. It ends with
the process.

## When something is missing, slow or wrong

| Situation | What happens |
|---|---|
| A module is enabled and not built in | The core refuses to start and lists the modules it has. |
| A module's `enabled` is not true or false | The core refuses to start. |
| A channel fails to start | The core stops with an error. |
| A reply names a chat id whose channel is not running | The tool call fails and lists the channels that are. |
| A message arrives from a channel that is not running | Logged and dropped. |
| A channel call for typing or a notice is slow | The core bounds each such call. See [the core](message-path.md#numbers). |
| A file fails the upload check | The call fails with the reason. Nothing is sent. |
| A file changes size while being sent | The read fails and the send with it. |
| The channel cannot land a reaction | The core says the same thing in words. |
| The channel cannot ask for a secret | `request_secret` fails and names the channel. |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Fence closer | 4 characters | Room held back in a piece that ends inside a code fence | derived from the closer itself |
| Fence overhead | header length plus 6 | The least a limit must be for a fence to be carried across a cut | derived |
| Paragraph cut | half the limit, rounded down | A blank line is a cut point only with at least this many characters in the piece before it | not recorded |
| Word cut | half the room, rounded down | A space is a cut point only with more than this many characters before it | not recorded |
| Names on disk | more than 1 | A file with this many names is refused | not recorded |
| Secret as a file | 256 KiB | The largest file taken as a secret | the earlier system. Far above any credential and far below a mistaken upload |
| Console secret grace | 1 minute | How long after a console ask ran out the next line is discarded unread | first guess. Signal's grace is ten minutes for a phone that was offline. Here only a line being typed can be late |
