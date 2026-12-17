# The core

Part of the [harness specification](../SPEC.md#the-core).

The core turns each message a channel accepts into one paste for the session,
and it is the only route by which a word reaches a person. It also delivers the
boot block, keeps the context window bounded, delivers wakes, decides when a
person sees a typing indicator, and tells the operator about faults the room
cannot see.

The core knows nothing about a channel's policy, limits or wire format. It
knows nothing about how the store searches or judges. It knows nothing about
the session's terminal. It sees the session as four things: paste this text,
type this command, are you busy, and a stream of events. Those belong to
[the session driver](session.md).

One of those events is named "turn ended". The session driver reports it for
every entry the agent writes to its transcript, so it arrives many times in
one round of work. This file says "the agent wrote an entry" for it.

## Starting up

In this order:

1. Create the state directory, readable by its owner only.
2. Bind [the tool bus](tool-bus.md) socket. This comes before anything that
   will dial it. The session's bridge lists tools from this socket, and if
   another harness already answered there the bridge would attach to that one.
3. Start serving the tool bus.
4. If a session is configured, start it. Then resume any model-health state
   from the last run ([login and model health](login-and-model-health.md)),
   paste the boot block with the reason "harness started", and start the
   auto-clear clock and the typing watcher. A boot that fails here is logged
   and the harness keeps running.
5. Tell the judge and writer outage reporter to speak in the operator's chat.
6. Start wake delivery. It runs even when the primary has no session, because
   [the specialists](specialists.md) launch sessions of their own whatever
   `[session] driver` is, and their wakes are routed from here.
7. Start every enabled channel and hand each the one inbound queue.
8. Start the message loop. It takes one message at a time, in order, on a task
   of its own. A slow search or paste must never delay hearing that the session
   crashed or stalled, so session events are handled on a separate loop.

A session that fails to start, a channel that fails to start and a socket that
another harness serves each stop the run with an error. A module that is
enabled in the configuration and not built into the program is also an error.
A bridge that silently does not exist is the worst kind of quiet.

A restart of the harness keeps the conversation. The session is left running
where the setup allows, and is otherwise continued from its transcript
([the session driver](session.md#start)). The new run pastes a fresh boot
block into it.

With no session configured (`[session] driver` set to `none`) every paste for
the primary is logged in place of being pasted. Turns still open, wakes are
still marked delivered, and there is no typing, nudge, boot or auto-clear.

[The command](command-line.md#run) always attaches a store, and a store that
cannot be opened stops the start. No setting turns the store off. Where this
file and [the tool bus](tool-bus.md) say "with no store", they mean a build
that embeds the core and hands it none. The core then pastes messages as they
are, has no boot, nudge, auto-clear or memory tools, and marks every review
unchecked. A rebuild that only ever runs through the command can leave those
branches out.

Lengths given in characters, here and in [channels](channels.md), count
Unicode code points.

## An inbound message

The channel has already applied its own policy. The core receives only messages
the channel accepted, with the channel's marks on them: who the author is,
whether they are the operator, and whether the message is addressed to the
agent, said in a shared room, a mention, a reply to the agent, an edit, or
passed on only because it looks like a command. The core trusts those marks.

```mermaid
flowchart TD
    A[A channel accepts a message] --> B{Operator command?}
    B -- run or refused --> X[Stop. Nothing is pasted]
    B -- no --> C{Passed on only as a command?}
    C -- yes --> X
    C -- no --> M{An edit?}
    M -- yes --> P[Paste only. No turn]
    M -- no --> D[Start the typing plan]
    D --> E[Embed, open the tape turn, unasked search]
    E --> F[Paste header, text and relevant block]
    F -- failed three times --> G[Cross on the message. No turn]
    F -- landed --> H[Open the turn. Arm the nudge]
```

1. Find the channel from the chat id's prefix. A message from a channel that is
   not running is logged and dropped. From here on the message's chat is the
   id its channel files the chat under now, which is the id the header shows.
   See [one chat, one id](channels.md#one-chat-one-id). A message sent
   before its chat id [changed hands](channels.md#an-id-that-changes-hands)
   is handled under the id of the chat its sender has now, and is dropped
   here when its sender is no longer heard.
2. Check for an operator command. See [Operator commands](#operator-commands).
   A command that was run or refused ends the path here. A message handed in
   by a module that runs sessions of its own, such as
   [the specialists](specialists.md), skips this check whatever its text.
3. A message the channel passed on only because it is shaped like a command,
   and that was neither run nor refused, is dropped. It was never said to the
   agent. It is not pasted and opens no turn.

   An edit of a message already sent leaves the path here and is
   [pasted only](#an-edited-message).
4. Note the author and text in the chat's recent lines, and start a typing plan
   if the message is addressed. See [Typing](#typing). The plan's judge call
   runs alongside the steps below.
5. Decide whether the message is short: fewer than 8 characters after trimming
   space from both ends.
   A short message still opens a turn on the tape and is pasted, and it is not
   embedded or searched. Whether a message is worth searching for is a
   different question from whether it is a new exchange.
6. Embed the text once, under `[memory] embed_budget`. A failure leaves no
   vector and the path carries on. The vector is for the search. The tape
   stores none.
7. Open the turn on [the tape](tape.md) off the path. The write is given the
   chat, the author's handle, whether they are the operator, the text and
   the message's time. It finishes whatever happens to the path, and
   shutdown waits for it. The path waits 50 ms for the turn's id and carries on
   without it.
8. Run [the unasked search](recall.md) under `[memory] relevant_budget`, with
   the text, the vector, the turn id if it arrived, the chat id and a budget of
   600 tokens. Whatever came back is rendered as the
   [relevant block](exact-text.md#relevant-block). No hits means no block.
9. Paste the header, the body and the relevant block as one paste, under a 2 s
   budget. See [What the session is pasted](#what-the-session-is-pasted) and
   [What the core needs of a paste](#what-the-core-needs-of-a-paste).
10. If the paste failed, try it again, up to 3 attempts in all with 3 s
    between them. Each attempt has the same budget and pastes the same text.
    The embed and the search are not run again. The typing plan is kept while
    attempts remain, and later messages wait behind this one in order.
    Only when the last attempt fails does the core log it, put a cross
    reaction on the message, drop the typing plan and stop. No turn is opened
    then. The cross is a reaction and nothing else. On a channel where
    reactions do not land, or for a message with no id, nothing is said in the
    chat and the failure is in the log only.
11. If the turn id had not arrived, wait up to 200 ms more for it. The review
    of the reply is the next thing that wants it.
12. Record the chat's open turn: when it was pasted, the message id, the tape
    turn id, the text, and whether the room is shared. This replaces any turn
    already open for the chat. Note the chat as the one pasted most recently.
    The chat's id is asked for again here, since the channel may have filed
    the chat under another id while the paste was going in. See
    [one chat, one id](channels.md#one-chat-one-id). The id may also have
    [changed hands](channels.md#an-id-that-changes-hands) in that time. The
    turn is then opened under the id of the chat the sender has now, and no
    turn is opened when the sender is no longer heard.
13. Arm [the nudge](#the-owed-a-word-nudge).

With no store, steps 5 to 8 and 11 are skipped and the message is pasted as it
is.

### What the core needs of a paste

Every paste goes through [the session driver](session.md#paste-and-verify):
a message, a boot, a wake, a nudge, a warning. The core relies on three
things.

- Pastes take turns. A paste that finds another going in waits for it, and
  its own budget starts when its turn comes. A message queued behind a boot
  paste is not failed by the wait.
- A paste either lands or leaves nothing behind. One that is cut off by its
  deadline, or that the CLI never took, must not leave its text in the input
  box. Otherwise the next attempt would put the same text in front of the
  agent twice, or glue the next paste to it.
- A paste is refused at once while a re-login is driving the screen
  ([the re-login](login-and-model-health.md#the-re-login)). The core does not
  hold messages for the login, which can take many minutes. A message that
  arrives then fails its three attempts within a few seconds and gets the
  cross. The person sees the cross and can say it again. A wake is not lost,
  because it is tried again until it lands.
- A paste is refused at once from the moment the agent process is seen to
  have exited until its boot is in the window of the process started in its
  place. The core asks the driver to
  [hold pastes after an exit](session.md#holding-pastes-after-an-exit), and
  the boot is what it gives the driver to put first. See
  [boot delivery](#boot-delivery). Everything else is refused as it would be
  by a process that has exited, and each caller does what it does for any
  paste that fails. A message has its three attempts and gets the cross. A
  wake is tried again until it lands. A nudge, a line a module asked to be
  pasted and the model check are not sent. An auto-clear warning is tried at
  the next check. A slash command is refused as well, and the operator who
  typed one is told it failed.

### An edited message

An edit is news about a message the agent already has. It is pasted and
nothing else happens.

1. It never runs a command, whatever the new text is.
2. It is pasted with the word `edit` in its header and, when the channel knows
   the earlier text, the [edit lines](exact-text.md#edit-lines) showing what it
   was and what it is now. The paste has the same budget and the same attempts
   as any message, and a cross on the last failure.
3. It opens no turn and does not replace the chat's open turn. A message still
   waiting for an answer goes on waiting, with its nudge.
4. It opens no turn on the tape, and is not embedded or searched, so it
   carries no relevant block.
5. It starts no typing plan, arms no nudge, and is not added to the chat's
   recent lines.

If the agent answers an edit, the reply is judged against whatever turn is
open or was left in that chat, as any reply is.

### What the session is pasted

One paste per message, built from lines the core writes and text people wrote.
The exact forms are in the exact-text file:

1. The [header](exact-text.md#inbound-message-header): the channel, the room,
   the chat id the agent must reply to, who wrote it, and the channel's marks.
   The `addressed` field is always present, as yes or no. A field that only
   appears when true leaves "no" and "the header was cut short" looking the
   same. The author's id follows the handle in brackets only when it adds
   something. It is left out when it is the handle, when it is the chat id,
   and when the handle already contains it. So a sender [the door](door.md)
   marks as unknown reads as the sender followed by `unlisted`, with nothing
   repeated in brackets.
2. The [reply-to line](exact-text.md#reply-to-line), when the channel was shown
   the message being replied to. It is written for a reply to anyone. The
   header's `reply_to` field stays the one mark that the reply is to the agent.
3. For an edit whose earlier text is known, the
   [edit lines](exact-text.md#edit-lines).
4. The text. Only these lines, the person's own, are quoted when they open
   with a bracket.
5. The markers for what the message carried besides words, after the text and
   outside its quoting: a [sticker marker](exact-text.md#sticker-marker) for
   each sticker and a forwarded marker for each forward
   ([forwarded marker](exact-text.md#forwarded-marker)). The channel
   reports these apart from the text and the core writes them. A marker a
   person typed is words, and is quoted as words. A message that is only a
   sticker or only a forward is pasted as the bare marker.
6. One [attachment line](exact-text.md#attachment-line) per file.
7. The relevant block.

Every line the core writes opens with `[` or `<`. Nothing a person wrote may
pass for one. These rules make that hold:

| Where the outside words go | Rule |
|---|---|
| A header field, a sticker reference, an attachment's name and type | The characters `\|`, `[`, `]`, `=` and control characters become spaces. Runs of whitespace collapse to one space. Cut at 80 characters. |
| Quoted text in the reply-to line, an attachment's description | `[`, `]` and control characters become spaces. A double quote becomes a single quote. Whitespace collapses. Cut at the length limit and marked with an ellipsis. |
| The text of a forward, inside its marker | The same as quoted text, with no cut. It stays on one line and cannot close the marker or open a line of its own. |
| A file path or address, an error inside a system line, a wake's reason | Line ends and `]` become spaces. |
| The message text, the earlier text of an edit, text in a history listing | Line endings are normalised first. Any line whose first non-space character is `[` or `<` is prefixed with `> `. |
| A channel's mark on a message in a history listing | Control characters become spaces and whitespace collapses, so the mark stays on its line. The core writes it in brackets after the message's text and never quotes it. |
| The argument of an operator command | Control characters are removed and only the first word is kept, because the session driver types the command and presses Enter. |

The chat id is the one the channel files the chat under, written as the
channel gives it.

A history listing follows the same rule as a paste. The text of each message
is what its author wrote, and is quoted where a line opens with a bracket. The
channel's [marks](channels.md#what-a-channel-provides) follow it on the same
line, each in brackets with one space before it, or alone when the message
has no text. A sticker or a forward with no words is then listed as the bare
marker, not as a marker somebody typed.

### Steps and their clocks

Each step on the path runs under a deadline equal to its budget and reports
what it spent. A step with no budget has no deadline. A step that overruns is
reported as timed out, and the caller decides what failing open means. The
deadline only bounds work that honours cancellation.

Every pass along a path (inbound, outbound, a conscience check, a boot, a wake)
leaves one summary line in the log with the total time and each step's spend,
and marks any step that timed out. The log's layout is free.

## Turns

A turn is the core's note that a chat has a message pasted and nothing said
back yet. There is one per chat, for the latest message.

```mermaid
stateDiagram-v2
    [*] --> Open: message pasted
    Open --> Open: a newer message replaces it
    Open --> Closed: reply, speaking tool, reaction or skip
    Open --> Left: session went idle without answering, or its answer was filtered
    Left --> Closed: a later word answers it
    Closed --> [*]
```

Each call that puts something in front of a chat names the message it
answers:

| Call | The message it answers |
|---|---|
| `reply` | The one given in `reply_to`. With none given, the chat's open message |
| A speaking channel tool | The message that was open when the call began |
| `react` | The message reacted to |
| `skip` | None |

After such a call succeeds:

1. The turn closes if the call answers no message, or the open message has no
   id, or the message answered is the open one. Otherwise it stays open. A
   newer message than the one answered has not been answered, and its nudge
   and its place in the review are still wanted. A call whose channel placed
   the chat only by sending closes the turn under the id the channel gives
   afterwards, by this same rule. See
   [one chat, one id](channels.md#one-chat-one-id).
2. When it closes, the chat's typing plan is cancelled.

The rest happens whether or not the turn closed:

3. Whatever the chat was left with is forgotten. It is answered or overtaken.
4. The chat's last-spoke time is set to now.
5. The chat's typing indicator comes down.
6. Per-chat state past its window is dropped: sends older than the resend
   window, last-spoke times and left turns older than 7 days, recent lines
   older than an hour.

A skip does steps 1, 2, 3, 5 and 6 and leaves the last-spoke time alone.
Nothing reached the chat.

Clearing the window and a restart of the agent process change none of this.
Open turns stay open, typing plans and nudges stand, and the last wake is
kept. After a clear the agent no longer holds the message, and a nudge for
it still names the chat and the person, which is enough to read the history
and answer.

## An outbound word

### The reply tool

`reply` is the only way the agent says something. In order:

1. Find the channel from the chat id's prefix. An unknown prefix fails the
   call. The chat is then the id its channel files it under, whichever of the
   chat's ids was typed. Every step below, and every other tool that takes a
   chat id, uses that id. See [one chat, one id](channels.md#one-chat-one-id).
2. Open and check each attachment with [the upload check](channels.md#the-upload-check).
   Blank entries are skipped. A relative path is read from the agent's working
   directory. The check also refuses the state directory, the secrets
   directory and every credential file the configuration names. Files a
   channel received from people may be sent on. A refusal fails the call with
   the reason. The files stay open until the call ends, and the channel sends
   from the open files.
3. Refuse a reply whose text is blank and that carries no file.
4. Take the chat's send lock. See [Locks and ordering](#locks-and-ordering).
   The call is then counted as in flight under the chat's id, and asks its
   channel again before it goes on. See
   [one chat, one id](channels.md#one-chat-one-id).
5. Run [the resend check](#the-resend-check). A retry is answered without
   sending.
6. Work out which message is being answered: the one named in `reply_to`, or
   the chat's open message.
7. If there is text, put it through [the conscience](conscience.md) under
   `[memory] review_budget`, with [what the conscience is told](#what-the-conscience-is-told).
   A verdict of stop fails the call and nothing is sent. Files alone carry no
   words to review.
8. If the chat id has [changed hands](channels.md#an-id-that-changes-hands)
   since the call was counted, fail the call. Fail it too when the id
   changed hands earlier in this run and nothing from its present holder
   has been pasted to the session since. Nothing is sent, and the error says
   where the id's earlier holder is now. The reply was written for them.

   Send through the channel: the text, `reply_to`, the files, and the ping flag
   only when `reply_to` is set. The channel splits the text to its own limit
   and returns the ids of the messages it made. This step has no budget of its
   own. A send error fails the call, and the steps below do not run: the turn
   stays open, nothing is recorded for the resend check and no `sent` line is
   written. That includes a split message that failed part-way. The channel's
   error says which piece failed, and a retry by the agent sends the whole
   text again.
9. If the text was reviewed, write a `sent` line on [the tape](tape.md#which-drafts-went-out)
   in the turn the reply answers, naming the draft that went out, under the
   id the chat is filed under once the send has gone. The tape's
   readers take a reply to be a draft with a `sent` line. A draft that was
   stopped, a draft checked with the `conscience` tool, and a draft whose send
   failed get none and are not replies.
10. Add the reply to the chat's recent lines, marked as the agent's.
11. Answer with the ids and the [verdict note](exact-text.md#verdict-note).
12. Record the send for the resend check.
13. Close the turn as described under [Turns](#turns).

The review fails open. A review that errors or runs out of time is recorded as
unchecked with the reason, and the reply is sent. The answer says so, so that a
reply nothing read does not look like a clean one. With no store there is no
conscience, and the answer says that too.

### The resend check

A tool call can time out on its way back and be retried by the CLI. The same
call must not put the same thing in front of a chat twice.

Every call that puts something in front of a chat records a send: a key, the
message it answered, what it answered the agent, the verdict note, and the
time. A chat keeps its last 8 sends, each for 10 s.

The key is what makes two calls the same call:

- for `reply`: the text, `reply_to`, and the resolved paths of the attachments.
  The same file named relative, absolute or through a symlink is one file.
- for a channel tool: the tool's name and its arguments in a canonical form,
  so spacing does not matter. `sources` is one of those arguments, so the
  same call with other sources is a new call, where a reply's key leaves it
  out. A chat id given without its channel prefix is
  completed first, and a chat id is replaced by the id the chat is filed
  under, so a retry that names the chat by its other id is still a retry.

A call is a retry when a recorded send in that chat has the same key, is less
than 10 s old, and answered the same message this call would answer, or no
turn is open now. The same words to a newer message are a second message and
are sent. Any of the chat's recent sends may be the match, newest first,
because other calls may have gone between the first run and the retry.

Only `reply` and speaking channel tools record sends and are checked. `edit`
and `react` are not. A retried edit sets the same text again and a retried
reaction puts the same emoji on again, which nobody sees. A speaking tool
that names no chat has its sends remembered together under one entry for
"no chat".

A retry is answered with what the first call was told, how long ago it went,
and the first call's verdict note. See
[core tool answers](exact-text.md#core-tool-answers). The check runs under the
chat's send lock, so two identical calls at once cannot both pass.

### What the conscience is told

Besides the text, the conscience is given facts it cannot see in it. They
are worked out in this order.

1. If no chat is named, pass the text alone, with its sources as in the
   last step, and stop. This is a message to a
   person whose chat exists only after the send, or a draft checked with no
   room. No turn, no silence and no wake stands in for the question.
2. If the agent has spoken in this chat before, pass how long ago as the
   silence. Otherwise the silence is unknown.
3. Decide what the draft answers. The first of these that holds is used.

| Order | Condition | What is passed |
|---|---|---|
| 1 | A turn is open in the chat | Its tape turn id, the message asked, and whether the room is shared. |
| 2 | The chat was left with a message, and no wake on record was pasted after that message was | The left message, as if its turn were open. A late word answers it. |
| 3 | A wake is on record, and the agent has never spoken in this chat or the wake was pasted after its last word here | The wake's line as what was asked. |
| 4 | The agent has spoken in this chat, and the draft is not an edit | Nothing asked. The draft is a second message, and the silence is also passed as how long the first has gone unanswered. |
| 5 | None of these | Nothing asked. |

4. If the call carried `sources`, pass them, and pass [the tool record](#the-tool-record)
   beside them. This holds whether or not a chat is named. With no sources
   no record is read.

### The tool record

`reply`, `edit`, `conscience` and every speaking channel tool that has words
take a `sources` argument: what the agent read or ran to back the text, and
what it showed. It is never sent. The rules that turn on having looked can
only be judged from the draft otherwise, and the one way past a stop for
them was to paste the proof into the message. The conscience holds the
sources against what the session actually ran.

The record is read only for the primary, and only when the sources are not
blank. A specialist's words carry no sources: any it gives are dropped, and
no record is read, because the only record there is to read is the
primary's, and a specialist's checks are never in it.

1. Ask the session driver for [the tools the agent ran](session.md#the-tool-record)
   in the last 30 minutes, with 1 s to answer. A driver that cannot say, an
   error or a timeout leaves the draft with its sources and no record, marked
   as having none to read. That is different from a record that is empty
   because the session ran nothing.
2. Leave out the harness's own `reply`, `edit`, `react`, `skip` and
   `conscience` calls. A stopped draft is in the transcript as a reply call,
   and it is no evidence for the next one. The transcript names a tool as
   the CLI does, with the tool server in front, so these are matched as
   `mcp__harness__reply` and so on.
3. Keep a channel's own [speaking tool](#tools-that-speak) that carries
   words, but without those words and without its `sources`: decode its
   input, remove the argument the channel named and `sources`, and write
   the rest back as JSON. Both are the agent's own claim, and left in the
   record the sources of one message bear out the next message that repeats
   them, whether the first was stopped or sent. The call stays because that
   a file went, or did not, is something a later message can cite. An input
   that is not a JSON object is written as `(arguments not read)`. Such a
   tool is named in the transcript as `mcp__harness__` followed by the
   channel's name, an underscore and the tool's name.
4. Write each call in the form under
   [the tool record](exact-text.md#conscience-tool-record): its time, the
   tool, its input cut to 300 characters and its result cut to 600, each
   keeping its start and its end, because a command's verdict is as often at
   its end as at its start.
5. Keep the newest calls that fit in 8,000 bytes, always at least one, and
   list them oldest first. The count is of each call as written, time and
   tool name included, and of the line end that joins it to the next. It is
   in bytes because the conscience cuts the record at the same 8,000 bytes:
   a record counted in characters runs over that as soon as a result holds
   one wider than a byte, and calls are lost there.

The record rides in the judge call that asks every rule, which is why it is
held to a cap. What the conscience does with it is in
[sources and the record](conscience.md#sources-and-the-record).

### Tools that speak

A channel may mark one of its own tools as speaking: it puts words or media in
front of a person (an upload, a sticker, a direct message). It may also name
the argument that holds the tool's words. The core wraps such a tool:

1. Refuse a call with an argument that is `chat_id`, `sources` or one of the
   tool's own arguments spelt in other capitals, and say which name it
   should be. The core reads an argument by its exact name. A channel may
   read its arguments more loosely, and then words under `Caption` would be
   sent as the caption without having been reviewed.
2. Take the send lock for the tool's chat. A tool with no chat shares one lock.
3. Run the resend check.
4. If the named argument holds words, put them through the conscience as a
   reply's text is. A stop means the channel's tool never runs.
5. Run the channel's tool, unless the chat id has changed hands in either of
   the ways that fail a reply, which fails this call as well. If the tool
   succeeds and its words were reviewed, write a `sent` line on the tape as
   a reply does.
6. Record the send and close the turn for the message that was open when the
   call began. A message pasted while the channel was sending stays open.
7. Answer with the tool's own answer and the verdict note.

A tool with no chat is reviewed as words alone and closes no turn.

### Edit, react, skip and the conscience check

| Tool | Reviewed | Closes the turn | Moves the last-spoke time | Other |
|---|---|---|---|---|
| `edit` | Yes, as an edit. An edit is never a second message. | No | No | Takes the send lock, so it lands after the send it follows. An edit that landed writes a `sent` line, as a reply does: the new text is what the message now says, and it was reviewed. |
| `react` | No | Yes, if the message reacted to is the open one | Yes, whichever message it is on | Takes the send lock, so a reply in review sees the turn closed before or after, never during. |
| `skip` | No | Yes, whatever is open | No | Optional. Logs the reason, one line of at most 200 characters. |
| `conscience` | Runs the same review and returns it | No | No | Never fails on a stop. Sends nothing, so it writes no `sent` line. |

`edit` and `react` are counted in flight as a reply is, and fail in the same
two cases of a chat id that has changed hands. A reaction whose channel placed
the chat only by sending it closes the turn under the id the channel gives
afterwards.

## Typing

The agent is never asked whether it is typing and never told. The core watches
the session and decides. A channel only shows an indicator once or clears one.

The bar for showing one is high. On some platforms an indicator cannot be taken
back and shows for about ten seconds. A missing indicator before a reply costs
nothing. A false one is the agent pretending to type at someone it is about to
ignore.

A message goes through read, think, type:

1. A plan starts only for a message the channel marked as addressed. A newer
   addressed message in the same chat replaces the plan. A message that is
   not addressed leaves it alone.
2. Ask whether the agent will answer. The question is
   [the conscience's](conscience.md) and [the judge](judge-and-writer.md)
   answers it. It is given the agent's name, the author, the room, the text,
   the channel's marks and the chat's lines before this one (at most 6). The
   call has 3 s. The plan goes on if the probability is at least 0.6. It also
   goes on with no store, on an error, or when the judge does not answer,
   because the channel's own reading then stands.
3. Read. Wait until the session driver reports a prompt taken event whose
   text names this chat's id. A prompt can hold several
   pastes, because messages queued mid-turn reach the model together. Give up
   after 10 minutes.
4. Think. Wait until 1.5 s after the read. Then wait for the agent's next
   written entry, or until 5 s after the read.
5. Check that the session is busy now. Unreadable counts as not busy. Putting
   an indicator up wants evidence.
6. Raise the indicator, if this plan is still the chat's. One that is already
   up is left alone, so a room talking fast cannot hold one past the cap.

While an indicator is up, one loop makes every channel call for it, in order.
The loop first waits for the chat's previous loop to finish, so a clear never
lands after the next show. It shows the indicator at once and again at the
channel's renewal interval, if the channel has one. It ends at 3 minutes, on
shutdown, or when the indicator is lowered, and then it sends the clear. Each
channel call has its own 10 s bound and is detached from whatever caused it,
so a clear still goes out after the tool call that caused it has returned.

The indicator comes down when:

- a turn closes (reply, speaking tool, reaction, skip, or left alone),
- the channel reports a message it sent by a path of its own,
- the session's answer was blocked by the content filter,
- the 3 minute cap is reached,
- the session goes idle.

For the last, the core reads the session's busy state every 2 s while any
indicator is up. An indicator comes down when the session was idle at two
checks in a row that both began after it went up. One frame without a spinner
must not drop it mid-turn. A busy state that cannot be read counts as busy, and
the cap still holds.

## Operator commands

Some lines in chat are for the harness or the CLI and never reach the agent.
The syntax and effect of each command are in
[the commands](interfaces.md#the-commands), and the reactions that answer
them in [operator command answers](exact-text.md#operator-command-answers).

Reading a message as a command:

1. A message from a module that runs sessions of its own is never read as a
   command. A specialist's report that begins with a command word is delivered
   to the primary as a report.
2. An edit never runs a command. Editing an old message into a clear command
   would clear the window from a line nobody saw sent. The edit is pasted as an
   edit.
3. A message that starts with `/` and a letter, or with `!/` and a letter, is a
   slash line for the CLI. It is typed as one line with control characters
   removed. The leading `!` of the second form is dropped, so `!/context` is
   typed as `/context`.
4. A message that starts with `!` and a letter is a harness command. The word
   up to the first whitespace is the name, lower-cased. The rest is the
   argument.
5. Anything else is ordinary text.

Who may run one:

- From the operator, a slash line is typed at the CLI and a harness command is
  run. An unknown `!word` from the operator is theirs to say to the agent and
  is pasted.
- From anyone else, a harness command is refused and not pasted, so a room
  cannot type at the harness. A slash line, or a `!word` that is not one of the
  harness's (another bot's prefix in a shared room), is only text and is
  pasted.

Answering a command:

- A command that changes something is acknowledged on the command itself: a
  tick when done, a cross when it failed, a no-entry sign for someone who
  is not the operator, and an hourglass when the login command has started a
  re-login that will report for itself. A line of text for every command
  would be the harness talking in a conversation it is not part of.
- A failure also gives the reason in words. A cross alone does not say what to
  fix.
- Where a reaction cannot land (a channel without visible reactions, a command
  with no message id, a message already gone) the same is said in words, as a
  reply to the command. That holds on every channel. Someone who is not the
  operator and sends a harness command through [the door](door.md) is sent
  the refusal in words.
- A command whose answer is information always answers in words.

Behaviour worth keeping:

- The clear command types the CLI's clear, waits 2 s, and pastes the boot block
  again. The tick waits for the boot. A tick before memory is back would be a
  tick on an agent that knows nothing. It does not start the auto-clear
  holdoff. Its boot is one [the floor](#the-floor) is read after.
- The quiet command asks [the pulse](pulse.md) to hold wakes until a time. The
  time is capped at 14 days ahead, so a typo cannot silence the heartbeat for a
  year. The quiet command is acknowledged like any other: a tick where one
  lands. Where it cannot, the words say until when, in `[agent] timezone`, or
  that wakes are back on.
- The model command checks the name against `[session] models` and the CLI's
  aliases before anything is typed, takes one change at a time, and confirms
  the change in the background. See
  [login and model health](login-and-model-health.md).
- The effort command accepts five levels and remembers the level for the next
  launch.
- Commands run on the message loop, so the next message waits for them.

## Boot delivery

The boot block is the agent's memory of itself, read from
[the store](store.md). It is pasted at four moments:

| Moment | Reason given in the paste |
|---|---|
| The harness starts | harness started |
| The agent process exited and was relaunched | agent restarted, and that the process exited |
| Auto-clear cleared the window | context auto-cleared, with the window size |
| The operator cleared the window | context cleared by the operator |

The steps:

1. Boots take turns. One lock is held across the store read, the file write
   and the paste, so the file and the inline block the session reads are from
   the same boot.
2. Read the boot from the store under `[memory] boot_budget` tokens, with 8 s
   to answer.
3. If the read failed, or it returned no records, no rules, no voice and no
   text, the paste is the
   [unreadable store line](exact-text.md#unreadable-store-line). An agent with
   no memory has to say so before it says anything else.
4. Otherwise split the records between the paste and a file, as below.
5. Put the [boot reason line](exact-text.md#boot-reason-line) in front.
6. Paste, with 5 s. The paste goes in even when the store failed. Every
   boot, at any of the four moments and on any attempt, is given to the
   session driver as the text that comes first. While the driver is
   [holding pastes after an exit](session.md#holding-pastes-after-an-exit)
   the boot is let through and ends the hold as it lands. At any other time
   it is an ordinary paste.
7. If the paste fails, try it again in the background: 3 attempts in all,
   3 s apart, with the same text. Start-up, the clear command and an
   auto-clear wait for the first attempt only, so a message can be pasted
   before the boot lands. A retry stands down when the process exits or a
   newer boot begins, because either brings a boot of its own. If the last
   attempt fails, log it and tell the operator that the agent is running
   without its memory. The driver is then told that nothing is coming
   first, so it does not go on refusing every paste, and the clear the
   operator is told to send, for a boot that will not arrive. The clear
   command gives its tick or cross when the boot settles, which can be
   after the command has returned.

The split exists because the paste path turns anything large into a
placeholder. A boot that arrives as a placeholder, or cut short, leaves the
agent without memory and unaware of it. So the part that must not depend on
anything is pasted whole, and the rest goes to a file the agent is told to
read.

1. Records of the kinds `identity`, `standing-limits`, `standing-working` and
   `standing-craft` are inline. Every other record goes to the file.
2. If the inline bodies total more than 12,000 characters, cut every inline
   body to 1,600 characters. If still over, to 900. If still over, to 500.
3. If still over, drop inline records from the end until the total fits.
4. If anything was cut or dropped, the file carries every record whole, the
   inline kinds included, so nothing exists only as a fragment.
5. The file is `boot.md` in the session's working directory. It is written
   under a temporary name and renamed into place, so a reader sees the old
   whole or the new whole. Two boots writing the same directory take turns.
6. The conscience's rules and voice go to the file after the records, as the
   [rules block and voice block](exact-text.md#rules-block-and-voice-block).
   They are the set the next review reads, so the agent writes against its
   rules from the first draft instead of learning them one objection at a
   time. They go to the file and not the paste because the default set alone
   is some 5,600 characters, and the inline half is already held under its
   limit for the standing records.
7. A boot with nothing for the file removes the last boot's file. Left there,
   it would read as current.
8. After the inline [boot block](exact-text.md#boot-block) come the
   [boot file lines](exact-text.md#boot-file-lines): where the rest is, or
   that it could not be written, or that an old file could not be removed.
   A pointer at a file that is not there would be a lie the session reads as
   memory.
9. Last is the [away line](exact-text.md#away-line), when the store gives one.

After an exit, the operator is told at once, at every exit.
[The session driver](session.md#exit-and-respawn) waits before each relaunch,
and the wait grows through a run of exits, so a process that keeps dying
produces about one notice a minute at worst. The boot is pasted when the
driver reports its restarted event: the process was started again, got past
its start-up dialogs and is ready for a paste. One boot is pasted for each
restarted event. An exit that is followed by another exit before the process
is ready reports no restarted event and so pastes nothing. A process that
dies on every start therefore gets no stack of boot pastes, and one that
comes up gets exactly one.

Nothing reaches the process that came back ahead of its boot. The driver
takes no paste from the moment it sees the exit, and the boot is what ends
that. A message that arrives in between was pasted, on its second attempt,
into a process that had been started and not yet told what it is. It is now
refused, and gets the cross if the boot has not landed within its three
attempts. That is some seconds: the driver's wait before the relaunch, its
dialog sweep, and the store read for the boot.

Whichever boot lands first after an exit ends the hold, not only the one
the restarted event asks for. A retry of an earlier boot, or the boot of a
clear, is the same block in the same window, and the restart's own boot may
stand down for it. With no boot to paste (no store, or no session) the core
answers the restarted event by telling the driver that nothing comes first.

The same rendering serves a specialist's boot, which
[the specialists](specialists.md) ask for through [the host surface](host.md)
with the records [recall](recall.md#the-scoped-boot-for-a-specialist) scopes
to its role. The lines that speak to the reader suit whoever reads them:

| Line | For the primary | For a specialist |
|---|---|---|
| The store could not be read | Tell the room before answering anything | Tell the primary before doing anything |
| The boot file could not be written | Say so in the room | Tell the primary |
| The pointer to the boot file | Lists goals, open work, people and the index | Says the file holds the rest of the records under its role |
| The away line | Present when the store gives one | Never present, whatever the store gives |

A specialist has no room to tell, and its file does not hold the primary's
people or index. The away line is the primary's wakes and waits. The wording
of each line is under [boot file lines](exact-text.md#boot-file-lines) and
[the unreadable store line](exact-text.md#unreadable-store-line).

## Auto-clear

Auto-clear keeps the context window bounded. Past the line the session is told
once to write down what it is holding, as [the hand-off note](recall.md#the-hand-off-note):
one record under an id the warning names, which each clear replaces. Once it
has answered and gone quiet the window is cleared and the boot pasted again,
with that note in it. A clear loses only what was not written down. It is off with no store or when `[memory] autoclear_tokens` is 0, which leaves the
window to [the CLI's own compaction](#auto-clear-and-the-clis-own-compaction).

A check runs every 5 s and after every written entry. Only one runs at a time.
A second check that arrives while one is running does nothing. The clock
matters: the check wants two quiet minutes, which is never true at the moment
the agent writes, so a check made only then would never act.

Each check reads the window size in tokens and whether the session has been
quiet for 2 minutes, both from [the session driver](session.md). Quiet means
every paste is answered and nothing has been written or pasted for that long.

1. Work out the line. It is `[memory] autoclear_tokens`, or half that
   setting above [the floor](#the-floor) when that is more. If the window is
   below the line, forget any warning: a clear from elsewhere dropped the
   window. A window of exactly that many tokens is over the line.
2. Do nothing if the window is below the line, the session is not quiet, or
   the last auto-clear was less than 10 minutes ago. Only an auto-clear
   starts that holdoff. The operator's clear command does not.
3. If no warning is outstanding, paste the
   [auto-clear warning](exact-text.md#auto-clear-warning). Stamp the warning
   time after the paste lands. An entry written while it was going in was not
   the answer to it.
4. If a warning is outstanding and the agent has written an entry since, type
   the CLI's clear command, record the clear time, wait 2 s, and paste the
   boot block. The size named in the boot's reason is the size read in this
   check, in thousands of tokens rounded down.

Because the warning is itself a paste, the clear comes no sooner than two
quiet minutes after the agent answers it.

### The floor

A clear cannot take the window below where its boot leaves it. The warning
tells the agent to write down what is in flight, the boot hands that back, and
the agent carries on with it in the boot's own turn. When that turn ends past
the setting, a line measured from nothing has the window cleared again as soon
as the holdoff allows, and again after that: a whole boot of tokens each time,
and the work cut into pieces that each start cold.

So the harness reads the floor: the window's size the first time the session
is quiet after a boot that followed a clear, the operator's clear command
included. The line is never less than half the setting above it. Half is the
room a plain boot leaves under the default settings, so a window that booted
small is cleared where it always was.

- The floor is asked for when the boot has landed, not at the clear. Between
  the two the driver still reports the old window's size.
- A boot that did not land leaves no floor, and the setting is the line.
- A reading of no tokens is not a floor.
- A window that later reads below its floor was cleared or compacted from
  elsewhere. The floor is forgotten and the setting is the line again.
- A window no clear began has no floor: the one a start carried on from the
  last run, or one booted at start-up.
- When the floor is read at or past the setting, that is logged once as a
  warning with the size, the setting and the line that now applies. The
  setting is lower than a boot leaves the window, and should be raised.

### Auto-clear and the CLI's own compaction

The CLI keeps its own window bounded too. It compacts a conversation by
itself, replacing what came before with its own summary, and it does so
below the window size it reports. Where it compacts is the CLI's, differs by
model, and is not in anything the driver reads. See
[the statusline hook](session.md#the-statusline-hook-and-the-session-file).

The harness does not watch for a compaction. It sees one only as the window
size dropping. A warning outstanding is forgotten, as for any drop below the
line, and a floor above the new size is forgotten as one cleared or
compacted from elsewhere. Nothing is pasted. The boot block is not pasted
again after a compaction by the CLI, or after the operator's compact
command, so the identity, the standing rules and the records the boot
carries survive in that window only as far as the CLI's summary kept them.
The next restart of the harness or of the agent process, or the next clear,
pastes the boot again.

So the line has to sit below where the CLI compacts, with room for one turn
to cross it, or it never fires: the CLI compacts first, the window drops,
and no warning, hand-off note or clear ever happens. One turn can add a
great deal. See [the measurements](measurements.md#the-core) for how much.

`[memory] autoclear_tokens` set to 0 turns the harness's auto-clear off and
leaves the window to the CLI's compaction. It is a setup choice with a cost
either way:

| | The harness's auto-clear | The CLI's compaction alone (`0`) |
|---|---|---|
| What the next window holds | The boot block, with the hand-off note in it, and nothing else of the conversation | The CLI's summary of the conversation. No boot is pasted |
| What is lost | Whatever the agent did not write into the note or a record | Whatever the summary left out, the boot's records included, until the next restart or clear |
| What has to be set | A line below where the CLI compacts for that model | Nothing |

The specialists have their own setting and their own hand-off note. See
[context clearing](specialists.md#context-clearing). Pasting the boot again
after a compaction from outside was considered and not built.

## Wakes

[The pulse](pulse.md) writes a wake and hands it to the core once, in process.
There is no poll, and delivery does not depend on any channel being up.

A wake with an owner belongs to a specialist. The core gives it to the module
that registered for the longest matching owner prefix, and does not paste it.
If nobody is registered, or the module refuses it, the core marks it delivered
unread and logs a warning, so a wake nobody can take never sits in front of
the primary's own. See [the specialists](specialists.md).

A wake with no owner is the primary's:

1. Build the [heartbeat line](exact-text.md#heartbeat-line). Its last field is
   the instruction for the wake's kind: a digest asks for one message, a night
   wake asks for silent work, anything else asks the agent to look and act.
2. Record the wake as the last wake, before the paste. The answer to a wake can
   land between the paste and the record, and it must find the wake to clear.
3. Paste it, with 5 s. If the paste fails, try again every 30 s until it lands
   or the core stops. The pulse hands a wake over once, so a wake dropped here
   would be heard only after a restart. Later wakes wait behind it, in order.
4. Set the last wake's time to the moment the paste landed, if it is still the
   last wake.
5. Mark it delivered in the store. If the mark fails, try again every 30 s.
   The mark comes after the paste on purpose. A crash between the two pastes
   the wake again after the restart, which is the better side to err on.

The last wake is what a reply is judged against when no turn is open. See
[What the conscience is told](#what-the-conscience-is-told). When the agent
answers a wake with `wake_done`, the store records the outcome, the last wake
is cleared if it is that wake, and a module that asked to hear of answered
wakes is told the wake's id and who answered.

## The owed-a-word nudge

One line into the session, once per message, only while its turn is open
`(minimally tested)`.

1. When a message is pasted, start a 150 s wait. Not armed with no store or no
   session.
2. After the wait, stop if the chat's open turn is no longer this message.
   The turn is looked for under the id the chat is filed under now, under
   the id it was opened with while a call in flight keeps it there, and,
   when that id has [changed hands](channels.md#an-id-that-changes-hands),
   under the id of the chat it went with. The line names the chat the turn
   is in.
3. Ask the store whether a word is owed, giving the message's text and the
   time since the message was pasted. That time is what the
   [conscience's owed question](conscience.md#is-a-word-owed) carries as the
   agent's silence. The question and the paste share one 5 s deadline.
4. Paste the [nudge line](exact-text.md#nudge-line) only if the store answered,
   said a word is owed, and the score is at least 0.7.

No answer from the judge means no nudge. A watchdog that fires when its judge
is down fires at the worst time.

## Silence closes a turn

The agent does not have to call anything for a message it means to leave.

1. Each time the agent writes an entry, note the time and wait 3 s.
2. If the session is busy, or its state cannot be read, do nothing. A message
   queued behind the work that just ended is being read now, and closing it
   would put out its indicator and drop its nudge. It is looked at again after
   the next entry.
3. Otherwise close every turn that was opened at or before the noted time.
   Turns opened after it belong to the next round.
4. For each closed turn: remember the message as what the chat was left with,
   take down the indicator, cancel the typing plan, and log it.

Nothing is sent, the nudge finds the turn gone, and the chat's last-spoke time
is not touched. A later reply in that chat is read as answering the message
that was left.

## Every line the session is pasted

Everything the agent reads from the harness arrives as a paste. These are all
of them. Nothing else is ever pasted into the primary.

| Paste | When | Wording |
|---|---|---|
| A message | A channel accepted it | [What the session is pasted](#what-the-session-is-pasted) |
| The boot | At start, after a restart of the agent process, after a clear | [Boot delivery](#boot-delivery) |
| A heartbeat | The pulse wrote a wake for the primary | [Heartbeat line](exact-text.md#heartbeat-line) |
| The nudge | A word is owed | [Nudge line](exact-text.md#nudge-line) |
| The auto-clear warning | The window is over the line | [Auto-clear warning](exact-text.md#auto-clear-warning) |
| The model check | A model change is being confirmed. It asks the agent to answer nothing in any room. See [changing the model](login-and-model-health.md#changing-the-model) | [Model check line](exact-text.md#model-check-line) |
| A line from the specialists module | A specialist's hold, stop or failure the primary should know of | [The specialists](specialists.md) |

There is no line for a channel losing or regaining its connection. The
`status` tool shows that.

## What the session driver reports

The events and how each is detected are in
[the session driver](session.md#what-counts-as-each-event).

| Event | What the core does |
|---|---|
| Prompt taken | Marks as read every typing plan whose chat id is in the prompt. |
| Turn ended (the agent wrote an entry) | Ends the think for plans already read. Resets the count of error turns. Counts as the answer to an auto-clear warning. Tells model health a turn was served. Starts the silence check and an auto-clear check. |
| Exited | Tells the operator. Nothing is pasted yet. |
| Restarted | Pastes the boot block with the reason "agent restarted", as described under [Boot delivery](#boot-delivery). The boot is what lets other pastes in again. With no boot to paste, tells the driver that nothing comes first. |
| API error | Adds one to the count of error turns since the agent last wrote an entry. Model health gets the first look. If it recognises the error (a dead login, a model that cannot be served, a usage limit, a model change being checked) it deals with it and sends the operator its own message, and the core sends nothing more for that error. One fault gets one message. Otherwise the content-filter check below runs, and the operator is told when the count is 1, 10, 20, 30 and so on. The count runs whoever handled the error, so an error that model health claimed still uses up a number. |
| Stalled | Tells the operator how to attach and to look for a dialog before restarting anything. |
| Dialog cleared | Tells the operator which, how long messages waited, and that an unknown dialog would need them. |
| Model changed, Quota, Login needed | Passed to [login and model health](login-and-model-health.md). |
| Transcript changed | Logged. |

When an error turn says the model's output was blocked by the content filter
(the [content filter pattern](exact-text.md#content-filter-pattern)), the
session cannot say so, because saying so is an output too. From the room it
looks dead. The core does three things for the chat that was pasted most
recently:

1. Takes down its typing indicator and cancels its typing plan.
2. Sends it the one-word [filtered notice](exact-text.md#filtered-notice), at
   most once in 5 minutes. A blocked session fails on every message, and a
   room full of identical notices helps nobody.
3. Closes its open turn quietly, exactly as a message left alone is closed
   under [Silence closes a turn](#silence-closes-a-turn). The message is
   remembered as what the chat was left with, the nudge finds the turn gone,
   and a later reply is read as answering it. This happens each time, whether
   or not a notice was sent.

It does not clear the window. Clearing throws away what the session holds, and
that is the operator's call. The notice does not go through the conscience and
does not count as the agent having spoken.

Notices to the operator go to `[agent] operator_chat`, each with 15 s to send.
With no operator chat they are not sent. The wording is free.

## Shutting down

One stop signal reaches everything the core started.

1. The channels stop receiving. Each channel was given the stop signal when it
   was started and needs no separate call. The core does not wait for them
   before the next step. A channel with background work of its own is
   waited for in step 4.
2. The tool bus stops taking calls and waits for calls in flight, up to its
   own bound. See [stopping](tool-bus.md#stopping).
3. The session driver stops watching. The core does not call the session's
   stop operation, which would end the agent process. The session is left as
   it is for the next run. See [start](session.md#start).
4. The core waits for every task it started, then for each channel that
   [waits for its own work](channels.md#optional-capabilities), then for
   the driver's watcher, up to 10 s in all. Past that it returns with a
   warning. The channels come before the driver, because their last work may
   still paste a line into the primary.
5. While it waits, it keeps taking messages from the inbound queue, so a
   channel is never blocked handing over its last one. Each is logged as not
   delivered.

The store is closed by the caller only after this returns, so nothing of the
core's can still reach it.

A channel call that nobody waits for (a cross on a failed paste) runs detached
from whatever started it, with a 10 s bound, and shutdown waits for it. A tool
call's own context ends as the call returns, and a clear sent under it would be
cancelled on the way out.

## Locks and ordering

A rebuild must keep these.

| What is serialised | Why |
|---|---|
| Everything that leaves for one chat: replies, edits, reactions and speaking tools. The lock is one of 64, chosen by hashing the chat id. | Tool calls run in parallel. Two replies for one chat must not both pass review against the same open turn and both send. An edit must land after the send it follows. A reaction must not close a turn while a reply is in review. A fixed set of locks holds no more state however many rooms there are, and two chats sharing one costs nothing anyone sees. |
| A chat's state moving to another id, against a call holding that chat's lock: the move waits, or is left until the call ends | The lock is by id and a chat can have two. Moved mid-send, the turn a reply was answering was no longer where the reply closed it, and the same reply by the other id took a different lock and was sent twice. See [one chat, one id](channels.md#one-chat-one-id). |
| A call being counted under a chat's id, against the channel pairing that id with another: the call asks the channel again once it is counted, and gives the id up if the answer has moved or another call in flight is now the same chat's | The channel is asked outside the core's lock and the call counted under it, and the channel's own lock cannot be held across the two. A pairing learned in between left two calls for one chat behind two locks. |
| The message loop: one inbound message at a time | Pastes arrive in the order messages did. |
| Boots: the store read, the file write and the paste together | Start-up, a boot after an exit, auto-clear and the clear command can overlap. Two at once could leave the file half-written, or holding one boot's records under the other's inline block. |
| Writing the boot file in one directory | A specialist's start and its auto-clear could race on the same temporary file. |
| Auto-clear checks: one at a time, and a second does not wait | The clock and every written entry start a check. Two reading the same state would both warn, or both clear. |
| Calls to a channel's typing for one chat: one loop, and the next loop waits for the last | A clear is a request of its own on some platforms. One that lands after the next show wipes it. |
| Wakes: one at a time, in the order the pulse wrote them | A wake being retried holds the ones behind it. |

Ordering inside a step:

- The tool socket is bound before the session starts.
- A wake is recorded as the last wake before it is pasted, and marked delivered
  after.
- The auto-clear warning time is stamped after the paste lands.
- The open turn is recorded after the paste lands.
- The per-chat state is held under one short lock that is never held across a
  channel call, a review or a paste.

## When something is missing, slow or wrong

| Situation | What the core does |
|---|---|
| No store (only in a build that embeds the core without one) | Pastes messages as they are. No boot, nudge, auto-clear or memory tools. Every review is unchecked and says why. |
| No embedder, or the embed fails or overruns | The search runs on the words alone. |
| The tape write is slow | The path does not wait past 50 ms. The turn id is picked up after the paste if it arrives within 200 ms. |
| The unasked search fails or overruns | The message is pasted with whatever came back. |
| The paste fails or overruns | Tried again, 3 attempts in all. If the last fails: logged, a cross on the message, no turn. The message is then lost to the agent. |
| A message arrives while a re-login is driving the screen | Each attempt is refused at once. The message gets the cross within a few seconds and is not held for the login. |
| A boot paste fails | Tried again in the background, 3 attempts in all. If the last fails: logged, and the operator is told the agent is running without its memory. |
| The review fails or overruns | Unchecked, with the reason. The reply is sent. |
| The review says stop | The call fails and nothing is sent. |
| The store cannot be read at boot | A line saying so is pasted in place of the block. |
| The boot file cannot be written or removed | The paste says so in place of pointing at it. |
| The judge does not answer the typing question | The channel's reading stands and the plan goes on. |
| The judge does not answer the owed question | No nudge. |
| The session's busy state cannot be read | Treated as busy for lowering an indicator and for closing turns left alone. Treated as idle for raising an indicator. |
| A wake's paste or mark fails | Retried every 30 s until it lands. |
| No operator chat is set, or its channel is not running | Notices are not sent. The second case is logged. |
| The session, a channel or the socket cannot start | The run stops with an error. |
| The boot at start-up fails | Tried again as any boot paste is. If the last attempt fails, the operator is told when their channel is up by then, and the failure is logged either way. The harness keeps running. |
| Work is still in flight 10 s into shutdown | The core returns with a warning. |

Open turns, last-spoke times, recent sends, the last wake and auto-clear state
are held in memory only. After a restart no nudge fires for a message pasted
before it, a reply is not judged against that message, and a window already
warned is warned again. A wake pasted and not yet marked is pasted again.
Which chat ids are waiting for their present holder's first message after a
[change of hands](channels.md#an-id-that-changes-hands) is held in memory
too, so after a restart a call under such an id is no longer refused for it.

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Inbound queue | 64 messages | Messages waiting for the message loop | not recorded |
| Short message | fewer than 8 characters | Trimmed text length. Below it nothing is embedded or searched | the earlier system this was ported from |
| Turn id wait | 50 ms | How long the path waits for the tape before searching | not recorded |
| Late turn id wait | 200 ms | Extra wait after the paste when the id had not arrived | not recorded |
| Unasked search budget | 600 tokens | The most the relevant block may take, passed to the search | tuned |
| Inbound paste | 2 s | Deadline for each attempt at pasting a message | first guess |
| Paste attempts | 3 | Attempts at pasting one message before it is marked with a cross, and at pasting a boot before the operator is told | first guess |
| Paste retry gap | 3 s | Between attempts at pasting one message or one boot | first guess |
| Header field | 80 characters | Any name a channel passed on, before it goes in a core-written line | not recorded |
| Quoted excerpt | 120 characters | The start of the message being replied to | the earlier Signal bridge |
| Attachment description | 300 characters | A file's description from its sender | not recorded. The platform allows 1,024 |
| Relevant line body | 700 characters | Each record's body in the relevant block | not recorded |
| Resend window | 10 s | Age below which the same call is a retry | not recorded |
| Sends remembered | 8 per chat | Recent sends kept for the resend check | first guess. A round of work puts a handful of things in front of a chat |
| Per-chat memory | 7 days | Last-spoke times and left turns | not recorded |
| Send locks | 64 | Locks shared by all chats | not recorded |
| Held-id lookup | 1 min | How often, at most, one chat id the core holds is asked about with time for its channel to look it up. See [one chat, one id](channels.md#one-chat-one-id) | first guess. An id the channel cannot place stays held for the per-chat memory, and would be looked up on every call |
| Skip reason | 200 characters | The reason kept in the log | the earlier system |
| History default | 20 messages | The `history` tool when no count is given | not recorded |
| Will-answer bar | 0.6 | The judge's probability that the agent will reply. At or above it the plan goes on | not recorded. Set above the conscience's own owed threshold, because a false indicator is seen and a missing one is not |
| Will-answer budget | 3 s | The judge call for typing | not recorded |
| Read wait | 10 minutes | How long a plan waits for the agent to reach a queued message | not recorded |
| Think | 1.5 s to 5 s | After the read: the least and the most before an indicator | not recorded |
| Recent lines | 6 lines, 1 hour | Lines kept per chat for the typing judge | not recorded |
| Indicator cap | 3 minutes | The longest an indicator stays up | the earlier Discord bridge |
| Typing call | 10 s | One show or clear on a channel | not recorded |
| Idle check | 2 s | Interval for reading busy while an indicator is up. Two idle readings in a row lower it | not recorded |
| Record lookback | 30 minutes | How far back a tool call still backs a reply's sources | not recorded. What a reply checks (what is running, how full a disk is, whether a build passed) moves on a scale of minutes |
| Record read | 1 s | Asking the session driver for the tool record | not recorded |
| Record size | 8,000 bytes, each call's input 300 characters and result 600 | The tool record handed to the review | not recorded. It rides in the judge call that asks every rule |
| Boot read | 8 s | Reading the boot from the store | not recorded |
| Boot paste, wake paste | 5 s | Deadline for those pastes | not recorded |
| Inline boot cap | 12,000 characters | Total of the inline records' bodies | first guess. The size at which a paste becomes a placeholder is not known |
| Inline body cuts | 1,600, 900, 500 characters | Tried in turn when the inline half is over the cap | not recorded |
| Pause after a clear | 2 s | Between the CLI's clear and the boot paste | not recorded |
| Auto-clear quiet | 2 minutes | How long the session must be quiet before a warning or a clear | not recorded |
| Auto-clear tick | 5 s | Interval of the check | not recorded |
| Auto-clear holdoff | 10 minutes | No warning or clear this soon after a clear | not recorded |
| Auto-clear room above the floor | half of `[memory] autoclear_tokens` | How far past where its boot left it a window grows before the exchange starts | what a plain boot leaves under the specialists' defaults: about 60k of 120k |
| Wake retry | 30 s | Between tries of a wake's paste or mark | not recorded |
| Nudge wait | 150 s | From paste to the owed question | not recorded |
| Owed bar | 0.7 | The probability the owed question returns. The nudge is pasted when it is at or above this and the conscience also reports it as owed by its own lower threshold | not recorded |
| Owed deadline | 5 s | The owed question and the nudge paste together | not recorded |
| Silence wait | 3 s | After a written entry, before a still-idle session is read as having left its messages | not recorded. A message queued behind the work starts the next round by then |
| Quiet cap | 14 days | The longest the quiet command can hold wakes | not recorded |
| Error notice | at counts 1, 10, 20, 30 and so on | The count of error turns since the agent last wrote an entry. The operator is told at these counts | not recorded. Hours of errors with nobody told had happened |
| Filtered holdoff | 5 minutes | Between filtered notices | not recorded |
| Operator notice | 15 s | Sending one notice | not recorded |
| Detached channel call | 10 s | A call nobody waits for | not recorded |
| Shutdown wait | 10 s | For the core's own tasks | not recorded |
