# Exact text

Part of the [harness specification](../SPEC.md#exact-text).

This is the text where rewording would change behaviour: what a model reads,
what the agent's brief describes to the agent, and what is matched against
another program. A name in braces, such as `{name}`, is a placeholder filled
at run time, and everything else in a fenced block is word for word. Wording
read only by the operator is free and is not listed.

These forms are used throughout.

| Form | Meaning |
|---|---|
| `{they}` `{them}` `{their}` `{theirs}` `{themselves}` | The operator's pronoun forms, from `[agent] operator_pronouns` |
| `{They}` | `{they}` with a capital first letter |
| `{is}` `{has}` `{was}` | The verb that follows `{they}`: `is`, `has`, `was`, or `are`, `have`, `were` |
| `{agent}` | The agent's name, from `[agent] name`, or `the agent` when unset |
| `·` | The middle dot, U+00B7, with one space each side |
| A pattern | A regular expression. `(?i)` at its start means the whole pattern ignores case |
| Braces in a pattern or around JSON | Part of the text, not a placeholder |

A judge question is given with its key, its state and its text. The key and
the state's field names are part of the text, because question texts point at
the state by name and some drivers show the key to the model.

Where an entry calls a record shown to the judge a card, it has three fields:
`title`, `written` (the date the record was first written, else when it was
last updated, else `undated`) and `text` (the body, cut to 8000 bytes).
`written` is the stored time as it is, in UTC with no zone, such as
`2026-09-16T10:00:00`. It is not turned into the operator's time zone.

## The core

### The agent's brief

The instructions file placed in the agent's working directory. It describes
to the agent the pasted lines in this section and the tools in this file, so
a change to one of those texts is a change to the brief too. It is given
whole in [the agent's brief](agent-brief.md).

### Inbound message header

First line of every message pasted into the session. The agent's brief is
written against it and the agent routes its reply from `chat_id`.

```
[{channel}{ edit}{ room} | chat_id={chat id} | from={handle}{(author id)}{ | display=…}{ | message_id=…} | at={time}{ | reply_to=…}{ | mentioned=you} | addressed={yes or no}{ | operator=yes}]
```

- `{channel}` is the chat id's channel name. ` edit` follows it for an edit.
  ` {room}` follows when the channel gave a room name.
- `({author id})` is written straight after the handle, only when the author
  has an id that adds something. It is left out when it is the handle, when
  it is the chat id, and when the handle already contains it.
- `display=` is written only when the display name is not empty and differs
  from the handle.
- `message_id=` is written when the message has an id.
- `at=` is always written: when the message was sent, in the agent's time
  zone (`[agent] timezone`), as `Thu 2026-12-10 14:02`. An edit is stamped
  when it arrived, since the channels give the original's send time. A
  channel that gave no time is stamped with the paste's. Nothing else in a
  paste says what time it is.
- `reply_to=` is written only for a reply to the agent's own message. Its
  value is the id of that message, or `you` when the channel has no id to
  give.
- `mentioned=you` is written when the agent was mentioned.
- `addressed=` is always written.
- `operator=yes` is written for the operator.
- Fields are joined by ` | ` in the order shown.

Examples:

```
[discord #general | chat_id=discord:111111111111111111 | from=alex(222222222222222222) | display=Alex | message_id=333333333333333333 | at=Thu 2026-12-10 14:02 | mentioned=you | addressed=yes | operator=yes]
[signal Book club | chat_id=signal:group:abc | from=+447700900001 | message_id=1700000000002 | at=Thu 2026-12-10 14:05 | addressed=no]
[console console | chat_id=console | from=alex | message_id=1 | at=Thu 2026-12-10 14:06 | addressed=yes | operator=yes]
[door sms | chat_id=door:sms:+447700900002 | from=+447700900002 unlisted | message_id=1 | at=Thu 2026-12-10 14:07 | addressed=yes]
```

The last is a sender [the door](door.md) marked as unknown. The handle holds
the sender, so the id is not repeated in brackets.

### Reply-to line

Second line of a pasted message, when the channel was shown the message being
replied to.

```
[replying to {who}{, message {id}}{: "{start of the quoted message}"}]
```

- `{who}` is `you` for a reply to the agent. It is `someone` when the quoted
  author is empty or is the word "you" in any case. Otherwise it is the quoted
  author's name.
- `, message {id}` is written when the quoted message has an id.
- The quoted start is written when there is any, cut to 120 characters and
  followed by `…` when it was cut.

Examples:

```
[replying to Sam, message 1700000000001: "shall we say Thursday?"]
[replying to you, message 1700000000001: "shall we say Thursday?"]
[replying to someone]
```

### Edit lines

Written before the text of an edit whose earlier text is known. The new text
follows `now: ` on the same line.

```
was: {earlier text}
now: {new text}
```

### Body quoting

Applied to every line of text a person wrote, before it is pasted: a line
whose first non-space character is `[` or `<` is prefixed with

```
> 
```

(a greater-than sign and one space).

### Sticker marker

Written by the core after the text, once for each sticker the channel
reported apart from the text. It is never quoted. Each marker has one space
before it, except the first when there is no text. `{reference}` is the
words the channel reported for the sticker: on Signal the pack id, a colon
and the sticker's number, and on Discord the forms under
[Discord markers in text](#discord-markers-in-text).

```
[sticker: {reference}]
```

A message that is only a sticker is pasted as the bare marker. The same
words typed by a person are text, and are quoted as text.

### Forwarded marker

Written by the core after the text, once for each forwarded message the
channel reported apart from the text, spaced as a sticker marker is. The
order of the markers is the order under
[what the session is pasted](message-path.md#what-the-session-is-pasted). It
is never quoted. In the forwarded text `[`, `]` and
control characters become spaces, a double quote becomes a single quote and
whitespace collapses, with no cut, so the marker stays on one line.

```
[forwarded: {forwarded text}]
```

### Attachment line

One per attachment, each on its own line after the text.

```
[attachment {name} {content type}{ alt="{description}"} {local path, or address when not fetched}]
```

The description is cut to 300 characters and followed by `…` when it was cut.

Example:

```
[attachment cat.png image/png alt="a cat on a keyboard" /tmp/cat.png]
```

### Relevant block

Appended to a pasted message when the unasked search offered records. It
starts on a new line after the message and ends with a line end.

```
<cortex/relevant>
{kind} · {date} · {body}
{kind} · {date} · {body}
</cortex/relevant>
```

- `{kind}` is the record's kind, or `memory` when it has none.
- `{date}` is the day of the record's `updated` time in UTC, as `YYYY-MM-DD`,
  or `undated` when it has none. It is the same wherever a record is printed
  with a `{date}`: here, in the boot block and in the memory tools' answers.
  The one exception is a `handoff` record, whose `{date}` here and in the
  boot block has the time as well, to the minute, in UTC:
  `2026-12-15 16:20 UTC`.
- `{body}` is [the passage](#the-passage) of the record's body for the
  message, at 700 characters, on one line with whitespace collapsed.

### Boot reason line

First line of every boot paste. `{time}` is UTC in the form
`2026-12-01T09:00:00Z`.

```
[system | {reason} | {time}]
```

The four reasons:

```
harness started
agent restarted | the agent process exited and was started again
context cleared by the operator
context auto-cleared | the window reached {N}k tokens
```

### Boot block

The inline block of a boot paste, and the content of the boot file.

```
<cortex/self records="{lines in this block}" tokens="{tokens of the whole boot}" budget="{token budget}"{ cut={n} {kind}, {n} {kind}}>
{kind} · {date} · {body}
</cortex/self>
```

- ` cut=` is written only when records did not fit the budget. It lists how
  many were left out for each kind, kinds in alphabetical order. Its value is
  not quoted.
- Each record line has the same form as in the relevant block, with the body
  whole.
- A `handoff` record's `{date}` has the time as well, to the minute, in UTC:
  `2026-12-15 16:20 UTC`.

### Boot file lines

One of these follows the inline block. `{path}` is the boot file's path.
`{checked}` names what of the conscience's the file holds: `the rules and
the voice your replies are checked against`, `the rules your replies are
checked against` or `the voice your replies are checked against`. `{ and
{checked}}` is written only when the file holds either.

When the file holds the rest:

```
[system | boot | the other {n} records (goals, open work, people, index){ and {checked}} are in {path}. Read it now, before anything else.]
```

When the inline block was cut and the file holds everything:

```
[system | boot | all {n} records, including the whole of what was cut above{, and {checked}}, are in {path}. Read it now, before anything else.]
```

When the file holds only the rules or the voice. `{verb}` is `is` for the
voice alone and `are` otherwise:

```
[system | boot | {checked} {verb} in {path}. Read it now, before anything else.]
```

When the file could not be written:

```
[system | boot | {n} records could not be written to disk ({error}). You are running on standing rules only; say so in the room.]
```

When the file held only the rules or the voice and could not be written.
Nothing of the agent is missing, and every draft is still read against them:

```
[system | boot | {checked} could not be written to disk ({error}). Your replies are still checked against them.]
```

When nothing is left for the file and the last boot's file could not be
removed:

```
[system | boot | {path} is from an earlier boot and could not be removed ({error}); everything current is above. Do not read it.]
```

These are the primary's forms. A specialist's boot uses the same lines
with two parts worded for it, as
[boot delivery](message-path.md#boot-delivery) sets out. The others are the
same for both, and for a specialist `{checked}` only ever names the rules,
since its boot has no voice. A specialist's first line and its line for a
file that could not be written are:

```
[system | boot | the other {n} records under your role{ and {checked}} are in {path}. Read it now, before anything else.]
```

```
[system | boot | {n} records could not be written to disk ({error}). You are running on standing rules only; tell the primary.]
```


### Rules block and voice block

The end of the boot file, after the records: the live guidelines
[the conscience](conscience.md#the-rules-cache) reads every draft against, in id
order, and then the [voice spec](conscience.md#the-voice-spec). Either is
left out when there is none. A specialist's boot has no voice block and
leaves out the shared-room rule, since its review scores no voice and it
never writes to a shared room.

```
<cortex/rules rules="{count}">
The conscience reads every reply, edit and captioned upload against these rules before it goes. Each names a mistake and why it matters. Write so that none of them applies.
{id}{ (shared rooms only)} · {body}
</cortex/rules>
<cortex/voice>
The conscience also scores every reply against this account of how you write.
{the voice spec}
</cortex/voice>
```

- `{id}` is the record's id, the name an objection gives the rule.
- ` (shared rooms only)` follows the id of `[memory] shared_room_rule`.
- `{body}` is the body on one line with whitespace collapsed, uncut.
- `{the voice spec}` keeps its own lines.
### Away line

Last line of a boot paste, when the store gives the text. `{text}` is
[the away line text](#away-line-text).

```
[system | while you were away | {text}]
```

### Unreadable store line

Pasted in place of the boot block when the store could not be read or gave
nothing. `{error}` may be empty.

```
[system | boot | RECALL UNREADABLE | {error} | {instruction}]
```

The instruction for the primary:

```
you are running with no memory; tell the room before answering anything
```

The instruction for a specialist:

```
you are running with no memory; tell the primary before doing anything
```

### Heartbeat line

Pasted for each wake. `{why}` is the wake's reason on one line, from
[pulse wake reasons](#pulse-wake-reasons) or, for a digest, from
[pulse digest text](#pulse-digest-text). `{time}` is when the line is
pasted, in the agent's timezone and the form a message header's `at` takes
(`Thu 2026-12-10 03:00`); a paste that is tried again carries the time of
the try that lands. A wake often comes with no message near it, and without
the time the agent cannot tell 3 am from mid-afternoon or how late a wait
now is.

```
[system | heartbeat | {id} | at={time} | {why} | {instruction}]
```

For a digest the word `digest` is a field of its own after the time:

```
[system | heartbeat | {id} | at={time} | digest | {why} | {instruction}]
```

The instruction for a digest. `{them}` is the operator's object pronoun from
`[agent] operator_pronouns`, `them` when unset:

```
send {them} one summary of the night, in one message, then wake_done
```

For a night wake:

```
night: work silently and hold anything for the morning digest, then wake_done
```

For any other wake:

```
look, act if it needs it, then wake_done
```

### Nudge line

Pasted when a word is owed. `{seconds}` is whole seconds since the message was
pasted. `{score}` has two decimal places.

```
[system | quiet for {seconds}s and {handle} is owed a word ({score}) | chat_id={chat id} | say where you are, in one line, before carrying on]
```

### Auto-clear warning

Pasted once when the window is past the line. Both figures are thousands of
tokens, rounded down.

```
[system | auto-clear | the window is {N}k tokens, past the {M}k line; write anything in flight that the next window needs as the hand-off note (remember, id handoff, kind handoff; it replaces the last one, so write it even to say nothing is in flight), then answer with nothing, in no room]
```

### Content filter pattern

Matched against the text of an error turn the CLI wrote, without regard to
case. It is the CLI's wording.

```
output blocked by content filtering policy
```

### Filtered notice

Sent to the chat that was pasted most recently when the pattern above
matches, at most once in 5 minutes. That chat's open turn is closed quietly
each time, whether or not the notice was sent. See
[what the session driver reports](message-path.md#what-the-session-driver-reports).

```
filtered
```

### Chat id in a prompt

The core finds chat ids in a prompt the model took in by this pattern: the
text `chat_id=` followed by one or more characters that are not whitespace,
`|` or `]`.

```
chat_id=([^\s|\]]+)
```

### Paste failure reaction

Placed by the core on a person's message when the message could not be pasted
into the session: after the last of its 3 attempts has failed, and not
before. The agent's brief tells the agent it is not a reaction it chose.

```
❌
```

### Operator command answers

The core answers an operator command with a reaction on the command itself.
The agent's brief tells the agent these reactions are not its own.

| Reaction | Meaning |
|---|---|
| `✅` | Done |
| `❌` | Failed |
| `🚫` | The sender is not the operator |
| `⏳` | A login has started |

Words are used where a reaction cannot land, for every failure reason and for
every answer that is information.

### Slash commands typed into the CLI

These are the CLI's own commands. The core has the session driver type them.
`/login` is typed by the session driver itself, once, at the start of
[a re-login](login-and-model-health.md#the-re-login).

```
/login
/clear
/compact
/model {name}
/effort {level}
```

An operator's slash line is typed as written, on one line. A line sent as
`!/word` is typed as `/word`.

### Verdict note

Appended to the answer of `reply`, `edit` and a speaking channel tool. It
starts on a new line and is one of these.

```
check: {objection line}; {objection line}
unchecked: {reason}
unsure: {what the unsure objection says}
```

- `check:` is written for a verdict of check. Each `{objection line}` is a
  whole [conscience objection line](#conscience-objection-line), and the lines
  are joined by `; `.
- `unchecked:` is written for a verdict of unchecked. `{reason}` is what the
  review's unchecked objection says, wherever it sits in the list. It is
  never the first objection's words when those belong to another objection,
  such as the unsure one. The conscience's own reason is one of the
  four texts under
  [the unchecked objection](#conscience-unchecked-objection).
- `unsure:` is written for a verdict of clear whose review carries an unsure
  objection. What follows is the whole of what that objection says, not the
  bare claims. That is
  [the conscience unsure objection](#conscience-unsure-objection), which is
  one sentence and then each claim on a line of its own. The conscience gives
  one unsure objection for all the claims. If a review carries several, what
  each says is joined by `; `.

An answer that carries an unsure note:

```
sent {id}
unsure: Nothing in memory backs or contradicts these. Fine if it was just checked, worth checking if not.
- {claim}
- {claim}
```

Reasons the core itself gives for unchecked:

```
no memory store is configured, so nothing read this draft
the review answered nothing
the conscience gave no reason
```

When the review step failed or overran, the reason is the error's own text.

### Core tool answers

What the core's tools answer to the agent.

`reply`, sent. Ids are joined by commas:

```
sent {id},{id}
```

`reply`, a retry. `{first answer}` is the first call's `sent …` text, and
`{age}` is whole seconds followed by `s`:

```
already {first answer}: the same reply left for this chat {age} ago, so it was not sent again
```

A speaking channel tool, a retry:

```
already done: the same {tool} call went {age} ago and answered "{first answer}", so it was not run again
```

A verdict of stop, on `reply`, `edit` or a speaking tool. There is one line
for each objection, and each is a
[conscience objection line](#conscience-objection-line):

```
stopped by your own rules; rewrite rather than argue. What you read or ran to back it goes in sources, not in the text:
- {objection}
- {objection}
```

The second sentence is there because these tools take a `sources`
argument, and a stop for not having looked is otherwise answered by pasting
the proof into the message. A specialist's `specialists_tell` takes no
sources, so its stop refusal is the same text without that sentence:

```
stopped by your own rules; rewrite rather than argue:
- {objection}
- {objection}
```

Other answers and errors, by the tool and the case each belongs to:

| Tool | Case | Text |
|---|---|---|
| `reply` | The text is blank and no file is attached (an error) | `text is empty; use skip if there is nothing to say` |
| `edit` | The new text is blank (an error) | `text is empty` |
| `conscience` | The draft is blank (an error) | `draft is empty` |
| `skip` | The turn was closed | `skipped` |
| `edit` | The edit landed. The verdict note follows | `edited` |
| `react` | The reaction landed | `reacted` |
| `history` | The channel returned no messages | `(nothing)` |
| Any tool that takes a `chat_id` | No running channel has that prefix (an error) | `no channel for chat_id "{chat id}" (have [{channel names separated by spaces}])` |
| `reply`, `edit`, `react` or a speaking tool | The chat id passed to another chat while the call was on its way, and the earlier chat is filed under another id (an error) | `nothing was sent: {chat id} passed to somebody else while this call was on its way. Whoever had it before is now chat_id={chat id}` |
| `reply`, `edit`, `react` or a speaking tool | The same, and the earlier chat is nobody's the channel still hears (an error) | `nothing was sent: {chat id} passed to somebody else while this call was on its way, and whoever had it before is no longer heard on this channel` |
| `reply`, `edit`, `react` or a speaking tool | The chat id passed to another chat in this run and no message of its present holder has been pasted yet, and the earlier chat is filed under another id (an error) | `nothing was sent: {chat id} has passed to somebody else, and nothing from them has reached you yet. Whoever had it before is now chat_id={chat id}` |
| `reply`, `edit`, `react` or a speaking tool | The same, and the earlier chat is nobody's the channel still hears (an error) | `nothing was sent: {chat id} has passed to somebody else, and nothing from them has reached you yet. Whoever had it before is no longer heard on this channel` |

A skip with no reason is logged as:

```
(none given)
```

`history`, one line per message, newest last. `{time}` is in the form
`2026-12-01T09:00:00Z`:

```
[{time} | {message id} | {handle}] {text}{ [{mark}] for each of the channel's marks}
```

The text is quoted as [body text](#body-quoting) is. The marks are not, and
the first has no space before it when the message has no text.

`conscience` answers with a JSON object. `objections` is an empty list when
there are none, never null:

```
{
  "verdict": "{clear, check, stop or unchecked}",
  "objections": [
    {
      "how": "{shape, judge, voice, store, unsure or nothing}",
      "guideline": "…",
      "says": "…",
      "serious": false
    }
  ]
}
```

An objection may also carry `matched`, `probability`, `score`, `source`,
`record` (with `id`, `title`, `written`), `claim` and `claims`.

### Core tool descriptions

The description and argument texts the agent reads.

The `chat_id` argument of every chat tool:

```
the chat_id from the message header, e.g. discord:123 or console
```

The `sources` argument of `reply`, `edit`, `conscience` and every speaking
channel tool whose words are reviewed:

```
what you read or ran to back this message: the commands, searches and reads, and what they showed. The review holds it against your transcript and reads it beside the text; it is never sent. Proof goes here, not in the text.
```

`reply`:

```
Send a message to a chat. The only way a word reaches a person. Always reply to the chat_id in the header you are answering. The text goes through the conscience first; the answer carries its verdict when there is something to say about it.
```

- `text`: `what to say; may be empty when attachments are given`
- `reply_to`: `message_id to reply to, when the channel supports it`
- `ping`: `with reply_to, also notify the author being replied to; off by default, so a run of replies does not ping them on every line`
- `attachments`: `local file paths to send with the text, absolute or relative to your working directory; credentials and the agent's own state are refused`

`skip`:

```
Optional. Close a chat's turn now without a word, which stops its typing indicator before you finish what else you are doing. A message you leave alone needs nothing: when your turn ends, every message you did not answer is closed quietly.
```

- `reason`: `optional: why no answer, in a few words, for the log`

`conscience`:

```
Check a draft against your own guidelines without sending it: the same review reply runs. Answers clear, check or stop with the objections, or unchecked with why nothing read it. It reads the draft; it cannot judge whether a claim is true. Nothing is sent and the turn stays open.
```

- `draft`: `the text you would send`
- `chat_id`: `the chat it is for, when known, so the review sees the conversation`

`edit`:

```
Change a message you sent. The new text goes through the conscience as a reply does; an edit is never a second message.
```

- `message_id`: `the id reply returned`
- `text`: `the new text`

`react`:

```
Put an emoji reaction on a message. A reaction is an answer: on the message a chat's turn is open for, it closes that turn.
```

- `message_id`: `the message to react to`
- `emoji`: `one emoji`

`history`:

```
Recent messages in a chat, newest last.
```

- `n`: `how many, default 20`
- `before`: `a message_id to read back from`

`status`:

```
Health of harness: session model and window, each channel's own status, open turns.
```

## The tool bus

### Tool bus errors

Returned to the agent for a call to a tool that is missing or outside the
caller's scope.

```
no tool "{name}"
```

## Channels

### Upload refusals

Returned to the agent as the error of the call that tried to send the file.
`{name}` is the file's name, `{path}` its resolved path, `{dir}` a directory.

```
{path} is not a regular file
{path} changed while it was being checked; try again
refusing to upload {name}: it has {n} names on disk, and the other may be a credential's. Copy it and upload the copy
refusing to upload {name}: it is a credential
refusing to upload from {dir}: that directory holds credentials or the agent's own state, and nothing in it leaves the box. Copy the file somewhere else first if it genuinely may go
refusing to upload from {dir}: {directory name} is a credentials directory, and nothing in one leaves the box
refusing to upload {name}: the name is credential-shaped. Rename it if it genuinely is not one
{name} grew past its checked size of {n} bytes while it was being uploaded; try again
{name} shrank below its checked size of {n} bytes while it was being uploaded; try again
```

### Credential-shaped file names

A file name is refused when this pattern matches it, without regard to case.
It is one regular expression, shown here one alternative per line.

```
^\.env(\..*)?$
^_?\.?netrc$
^\.(npmrc|pypirc|pgpass|my\.cnf|s3cfg|boto|git-credentials|authinfo(\.gpg)?|htpasswd)$
^\.claude\.json$
^harness\.toml$
kube[-_.]?config
^id_(rsa|dsa|ecdsa|ed25519)
\.(token|pem|key|p12|pfx|kdbx|kdb|ppk|jks|keystore|keytab)$
credential
secret
passw(or)?d
api[-_.]?keys?([^a-z]|$)
service[-_]?account.*\.json$
(^|[^a-z])tokens?([^a-z]|$)
```

`tokenizer.md`, `environment.md`, `monkey.jpg` and `config.yaml` pass.
`discord-token`, `api_key.txt`, `.env.local` and `id_ed25519.pub` do not.

### Console refusal

Returned to the agent by the console channel for a send to any chat id other
than its own.

```
console has one room, not "{chat id}"
```

## The session driver

The patterns in this section and the next are matched against the CLI's
screen and its error text. They belong to the CLI and must be re-checked
against the CLI version in use.

### Busy pattern

Used by the session driver to tell that a turn is running, from the visible
screen. Either the interrupt hint, or the ellipsis character (U+2026)
followed by an elapsed time in brackets.

```
(?i)esc to interrupt|\x{2026} \((?:\d+h )?(?:\d+m )?\d+s\b
```

Screens it matches: `✻ Thinking… (esc to interrupt)` and
`· Baking… (1m 12s · ↓ 2.1k tokens)`. It does not match the idle prompt
`> `.

### Input box rule and paste placeholder

Used by the session driver to find the input box and to tell that a paste is
still in it.

A horizontal rule is a whole line of box-drawing characters (U+2500 to
U+257F) and whitespace, at least eight long:

```
^[\x{2500}-\x{257f}\s]{8,}$
```

The CLI collapses a long paste to a placeholder such as
`[Pasted text #1 +2 lines]`. The box holds a paste when its text, in lower
case, contains:

```
[pasted text
```

### Restart refusal

A paste or a command refused because the agent process exited and the one
started in its place has not been handed over. A paste carries it after
`inject: `. The operator sees it inside a failed command's answer, the
primary inside a specialist's refusal, and a specialist from a tell to a
peer:

```
the agent process exited and the one started in its place is not ready for pastes yet
```

### Known dialogs

Used by the session driver's dialog sweep, stall watchdog and login. Matched
anywhere on the visible screen, first row first.

The dialog named `auto-mode onboarding`, declined with the `Escape` key:

```
(?i)Teach auto mode about your environment|Also scan shell history
```

The dialog named `development channels`, dismissed with the `Enter` key:

```
(?i)local development
```

Screens seen: `Teach auto mode about your environment?` with a numbered
menu under it, and a warning about loading development channels that ends
`is for local development only`.

### Launch line prefixes

Put at the start of the session's launch line by the session driver.
`{token file}` and `{key file}` are paths, `{gateway}` is the address. Each
is single-quoted for the shell, with a single quote inside written as
`'\''`. Each prefix ends with a space.

The standby token, only while the login is dead:

```
CLAUDE_CODE_OAUTH_TOKEN="$(cat '{token file}')" 
```

A session on a gateway:

```
unset CLAUDE_CODE_OAUTH_TOKEN ANTHROPIC_API_KEY; ANTHROPIC_BASE_URL='{gateway}' ANTHROPIC_AUTH_TOKEN="$(cat '{key file}')" 
```

## Login and model health

### Login screen patterns

Used by the session driver and the re-login.

The CLI's login screen, looked for by the watcher. Deliberately narrow: a
reply that mentions being logged in is not the login screen.

```
Select login method|Paste code here|Not logged in[^\n]*/login
```

A wizard menu whose highlighted default is the right answer (the login
method, the text style). Answered with Enter.

```
Select login method|Choose the text style
```

The wizard's code prompt. It counts only when it is on the last line of the
screen after trailing blank lines and spaces are removed. A prompt with the
CLI's ordinary input box drawn under it was left by a finished attempt.

```
Paste code here
```

The success screen. "Logged in" alone would match the footer's
"Not logged in", which is the opposite.

```
(?i)login successful|logged in as|logged in successfully|successfully logged in
```

Screens seen: `Select login method`, `Paste code here if prompted >`,
`Not logged in · Please run /login`,
`Login successful. Press Enter to continue…`.

### Login URL patterns

Used by the re-login to read the authorisation link off the screen. The CLI
hard-wraps the link over several lines.

A line where a link starts:

```
https://(claude\.com|claude\.ai|console\.anthropic\.com)/
```

A line that is one wrapped piece of a link and nothing else. A line with a
space in it is prose, and the link ended on the line before.

```
^[A-Za-z0-9._~:/?#@!$&'()*+,;=%-]+$
```

The link itself, taken from the joined text:

```
https://(?:claude\.com|claude\.ai|console\.anthropic\.com)/[^\s]+
```

Reading steps:

1. Take the last line on the screen where a link starts. A retried login
   draws its new link under the old one.
2. Starting with that line, trimmed, append each following line, trimmed,
   while it is a wrapped piece. Stop at a blank line or at a line that is
   not a wrapped piece.
3. A line containing `Paste code` is appended and ends the joining. The
   prompt's first word can sit hard against the end of the link.
4. Take the link from the joined text and cut it at the first `Paste`.
5. Use it only if it contains `state=`. A link without one is still being
   drawn.

### Approval code pattern

Used by the re-login on what the operator hands over. Remove all
whitespace, remove one trailing `Paste`, then the whole of what is left must
match:

```
^[A-Za-z0-9_-]+#[A-Za-z0-9_-]+$
```

`abc123#def456` passes. `hello?`, `abc123` and `abc#def#ghi` do not.

### Dead login pattern

Used by the core on the text of an API error turn, with surrounding
whitespace removed. Only text the CLI marked as an error is tested.

```
(?i)not logged in|please run /login|invalid api key|authentication_error|OAuth token has expired|could not be refreshed|^API Error: 401\b|\b401\b.*(unauthorized|authentication)|(token|credential|session) (is |has )?(invalid|expired|revoked)
```

Error texts seen: `Not logged in · Please run /login`,
`API Error: OAuth session expired and could not be refreshed`,
`API Error: 401 Unauthorized`.

### Unservable model pattern

Used by the core on the text of an API error turn.

```
(?i)does not support this model|or newer is required|run 'claude update'|not a valid model|model[^.]*not (?:found|available|supported)
```

Error text seen:
`API Error: 400 Claude Code 2.1.241 does not support this model; version 2.1.251 or newer is required`.

### Usage limit patterns

Used by the core on the text of an API error turn, with surrounding
whitespace removed.

Tried first. The captured word, in lower case, is the model family, unless
it is `usage`, `plan` or `account`, which name no model. The apostrophe may
be straight, curly or absent.

```
(?i)you(?:'|’)?ve (?:hit|reached) your(?: ([a-z0-9.-]+))? (?:usage )?limit
```

Tried second, a limit by its error code alone, with no family:

```
(?i)rate_limit_error|^API Error: 429
```

The order matters. An `API Error: 429` prefix sits in front of the sentence
that names the family.

Error text seen:
`You've reached your Fable limit. Run /usage-credits to continue or switch models with /model.`

The family of a model id, used to compare a limit with the model in use, is
the first group of this pattern on the id in lower case:

```
^(?:claude-)?([a-z]+)
```

### Model check line

Pasted into the session by the core to make it answer once on a model that
was just swapped to. `{model}` is the target, cut to its first word.

```
[system | model check | {model} | harness is confirming a swap; answer nothing in any room]
```

### Secret request tool description

The description of the `request_secret` tool as the agent reads it.

```
Ask the operator for a credential. Opens a private form; the value goes straight to a file in the secrets directory and never touches the room, the log or this session. On Discord the form always goes to the operator's DM, whichever chat_id is given, because the prompt carries your reason and only the operator can answer; the result says where it went, so tell the room if someone there is waiting. On Discord the operator may instead reply to the request with the value as a file (up to 256 KB), for a key too long to type; the upload is deleted once read. On Signal there is no form and the person asked is whoever chat_id names: it must be a one-to-one chat with someone on the allowlist, who need not be the operator, and their next message there is saved as the value, whatever it says. So on Signal ask a person only for a credential that is theirs to give, such as their own code, and never under the name of a credential that is the operator's. Only the operator's answer replaces a secret already filed: asked of anyone else under a name that is taken, the request is refused. Returns once the request is posted; read the file once it has been answered.
```

Argument descriptions: `name` is
`file name it is written to in the secrets directory, e.g. backup-key` and
`reason` is `one line saying what it is for`.

### Secret request answers

What the `request_secret` tool returns to the agent. `{chat}` is the chat
the agent named, `{where}` is the chat the form was posted in, `{name}` is
the secret's name, `{path}` is the file it will be written to, `{channel}`
is the channel's name, `{error}` is the reason.

`{then}` in the lines below stands for:

```
the value will be at {path} once the operator answers the form, or replies to it with the file attached where the channel takes one (within 1h0m0s)
```

The form was posted in the chat named:

```
asked in {chat}; {then}
```

The form was posted somewhere else:

```
asked in the operator's DM ({where}), not in {chat}: the form is there, and nothing was posted in {chat}; {then}
```

Nothing was posted within the post wait:

```
not confirmed: the request for {name} has not been posted after 20s and may still fail; {then}
```

Errors:

```
not asked: {error}
a request for {name} is already open; read the file once the operator has answered it
a secret named {name} is already filed, and only the operator's answer replaces one; ask under another name, or ask the operator for it
the {channel} channel cannot take a secret privately; ask in one that can
name must be lowercase letters, digits, dot, dash or underscore
name must not contain a path
```

## The command

### Login subcommand launch

The `login` subcommand runs the CLI with no tool servers. The flags are the
CLI's own. The last argument is passed as one argument, and its braces are
JSON.

```
claude --strict-mcp-config --mcp-config {"mcpServers":{}}
```

## Recall

### The relevance test

Sent to the judge once for each relevance call, as the `test` field of what
it is shown. Used by the unasked search and by the asked search.

```
Each candidate is a memory the agent wrote down earlier. The agent is about to reply to the conversation above. A memory passes the test if it would change or inform that reply — if it answers something being asked, contradicts something being assumed, or carries a decision, price, model number or rule the conversation depends on. It fails if it is merely on a similar subject.
```

### The relevance question

One yes or no question for each candidate, keyed by the record's id.
`{id}` is the record's id. The call is named `relevant` for the tape.

```
Does candidate {id} pass state.test?
```

### The passage

How [a passage](recall.md#the-passage) of a body is written. `{passage}` is
the run of sentences chosen, as the body has it. `{opening}` is the body's
first 120 characters, ended at the last space inside them. The mark is `…`.

A passage from the start of a longer body:

```
{passage} …
```

A passage from further in, and one that runs to the end of the body:

```
{opening} … {passage} …
{opening} … {passage}
```

### What the judge is shown for relevance

The state handed to the judge with the relevance questions. `{message}` is
the first 2,000 bytes of the message or of the search words. `{test}` is the
relevance test. `{body}` is the first 8,000 bytes of the record's body.

```json
{
  "conversation": "{message}",
  "test": "{test}",
  "candidate_memories": [
    {"id": "{id}", "kind": "{kind}", "title": "{title}", "text": "{body}"}
  ]
}
```

### Away line text

The `{text}` of [the away line](#away-line) that ends a boot paste. Up to three parts, joined with ` | `, each left
out when its count is zero. `s` is added to `wake`, `wait` and `record` when
the count is not 1.

Wakes not yet delivered. `{id}` is the wake's number. `{made}` is when it
was made, as `YYYY-MM-DD HH:MM`, UTC. `{why}` is the first 140 bytes of its
reason. At most six items, joined with `; `. `{count}` is of all of them.

```
{count} heartbeat wakes not yet delivered: #{id} {made}Z {why}; #{id} {made}Z {why}
```

Waits overdue. `{who}` is who is waited on, or `somebody`. `{what}` is the
wait. `{due}` is the due time in the operator's time zone as a three-letter
weekday and a 24-hour time, such as `Thu 09:00`. `{place}` is the last part
of the zone's name with underscores as spaces, such as `London` for
`Europe/London`. `{minutes}` is how long ago it was due. Each item is cut to
160 bytes. At most six items, joined with `; `.

```
{count} waits overdue: waiting on {who}: {what} (due {due} {place}, {minutes} min ago)
```

Proposals pending.

```
{count} records proposed by instinct, waiting for keep or drop: the proposals tool
```

An example of the whole line:

```
1 heartbeat wake not yet delivered: #1 2026-09-24 09:00Z waiting on the courier | 1 wait overdue: waiting on the courier: the parcel (due Thu 09:00 UTC, 60 min ago) | 1 record proposed by instinct, waiting for keep or drop: the proposals tool
```

### Words-only search note

The caveat the `recall` tool prints in brackets after its hits when the
words could not be embedded. `{cause}` is the embedder's error, or that the
supplied vector had the wrong width.

```
no embedding, so only the words were searched: {cause}
```

### Memory tool descriptions

The description and argument texts the agent reads for the memory tools:
the asked search, writing and reading records, answering a wake and
deciding instinct's proposals.

`recall`:

```
Search your memory on purpose, by meaning and by exact words, across main and rules. Use it for anything decided, measured or agreed before this conversation. Returns records with ids. A long record comes back as the passage that matched; use open for a whole record and its parents.
```

- `query`: `what to look for, in plain words`
- `branch`: `main or rules; empty for both`
- `kinds`: `narrow to these kinds, e.g. memory, project, journal, person, goal, open-work`
- `k`: `how many, default 8`
- `budget_tokens`: `return as much as fits in this many tokens, best first`

`remember`:

```
Write a record. Reuse an id to correct a record rather than writing a second one that disagrees. A correction keeps the kind, title, parent, source and meta fields it leaves out. Present tense for anything still true. 8000 characters is a ceiling, not a target. The kind decides the branch.
```

- `id`: `stable id; reuse it to correct a record, which keeps whatever the correction leaves out`
- `kind`: `memory (the default for a new id; a correction keeps the stored kind), person, project, journal, note, goal, open-work, reference, identity, index, people-summary. handoff is the one note an auto-clear asks for. guideline is the rules branch, the conscience's own, never offered as an answer; context is a record that exists to be pointed at`
- `title`: `one line`
- `body`: `up to 8000 characters`
- `parent`: `id of the record this belongs under`
- `source`: `a link to where this happened`
- `superseded_by`: `id of the record that replaces this one; it then stays readable but out of search`
- `meta`: `string fields, e.g. {"boot": "true"} for a memory, person or reference that should boot; in a correction the fields given are merged over the stored ones, and a field given as null is removed`

`open`:

```
Read one record and, with up > 0, its parents.
```

- `id`: `record id`
- `up`: `how many parents to include, default 0`

`revive`:

```
Put a superseded record back into search and boot. remember refuses to overwrite a superseded record; revive it first, or correct the record that replaced it.
```

- `id`: `record id`

`wake_done`:

```
Answer a heartbeat: what you did about it. Every wake needs one; an unanswered wake counts as ignored after two hours.
```

- `id`: `the wake id from the heartbeat line`
- `outcome`: `acted or nothing`
- `note`: `one line`

`proposals`:

```
What instinct proposes writing to memory from recent exchanges.
```

`accept_proposal`:

```
Write a proposal as a record. Give new_id, kind, title or body to change that part on the way in; what you leave out is the proposal's own.
```

- `id`: `proposal id`
- `new_id`: `the id to write it under; the proposal's suggested id when left out`
- `kind`: `the kind to write it as; the proposal's when left out`
- `title`: `the title; the proposal's when left out`
- `body`: `the body; the proposal's when left out`

`drop_proposal`:

```
Drop a proposal without writing it. Say why when there is a reason; it is kept with the proposal.
```

- `id`: `proposal id`
- `why`: `one line on why it is dropped`

### Memory tool answers

What the memory tools answer to the agent.

`recall`, per hit, followed by a blank line. `d=` is left out when the search
had no vector. The title is left out when empty. `{body}` is
[the passage](#the-passage) of the body for the search words, at 2,000
characters. The line in round brackets is written only when the passage is
not the whole body: `{shown}` is the passage's length and `{length}` the
body's, both in characters. The source line is left out when there is none.
The parent line is the parent's card and is left out
when the hit has no parent. Its title is left out when empty, and `{tokens}`
is the parent's size in tokens:

```
[{id} | {kind} | {date} | d={distance, two decimals} | {title}]
{body}
({shown} of {length} characters; open {id} for the whole record)
source: {source}
parent: [{parent id} | {kind} | {title} | {tokens} tokens]
```

When the parent id names no record, the parent line reads:

```
parent: [{parent id} | missing]
```

`recall` with no hits:

```
(nothing)
```

A search that ran on the words alone adds
[the words-only search note](#words-only-search-note) on a last line, in
brackets:

```
({caveat})
```

`remember`:

```
written {id}
updated {id}
near: {id} ({title}, d={distance, two decimals}); if it is the same thing, correct that id instead
not written: the store holds a newer {id}; open it and correct that one
body is {n} characters; 8000 is the ceiling, so this is two records
```

After `written` or `updated`, when the body is 6,000 characters or more, a
last line:

```
{id} is {n} of 8000 characters, and a write over 8000 is refused. Put what comes next in a new record with parent {id}, and keep this one as the summary.
```

`open`, per record, followed by a blank line:

```
[{id} | {kind} | {date} | parent={parent id}]
{body}
```

`revive`, `wake_done`, and the proposal tools:

```
revived {id}
noted
no pulse
(no instinct)
(nothing proposed)
no instinct
dropped
```

`proposals`, per proposal, followed by a blank line. The `why:` line is
printed only when the proposal carries a reason:

```
[{proposal id} | {kind} | {record id}]
{body}
why: {reason}
```

## The store

### Store refusals

Errors the agent reads when a write or a search is refused. They tell it
what to do next.

A body over the limit. `{length}` is its length in characters.

```
{id} is {length} characters; the limit is 8000. Split it, or summarise it and link the long version.
```

A time that cannot be read. `{field}` is `updated`, `created` or `due`.
`{value}` is what was given, in double quotes.

```
{field} "{value}" is not a time; write it as YYYY-MM-DDTHH:MM:SS
```

A parent that loops, and one that is too deep.

```
{id} → {parent} loops back through {record}
```

```
{id} → {parent} is more than 4 deep
```

A write to a superseded record. `{by}` is the record that took over.

```
{id} is superseded by {by} and stays hidden; correct {by} instead, or revive {id} first
```

A supersede of a record another has already replaced.

```
{id} is already superseded by {by}
```

An id that names nothing.

```
no such memory
```

A search with no words, and a branch that does not exist.

```
a search needs a query
```

```
no branch "{name}": one of main, rules, context
```

A proposal that cannot be decided. `{state}` is `accepted` or `dropped`.

```
no such proposal
```

```
already {state}
```

```
a record needs an id and a body
```

```
the stored record is newer than this
```

A wake that cannot be answered.

```
no such wake
```

```
outcome is one of acted, nothing
```

```
wake id "{id}" is not a number
```

## The embedder

### The query prefix

Put in front of every text embedded as a search, and never in front of a
passage. The trailing space is part of it. Change it and every stored
distance is wrong.

```
Represent this sentence for searching relevant passages: 
```

### The probe sentence

Embedded as a passage when the command starts, to prove which model the
embedder runs. See [the probe](embedder.md#the-probe). The vector it is held
against is this sentence through the model at its pinned revision, at full
precision, pooled and scaled as every vector is. A rebuild computes it once
and writes it in.

```
The lighthouse keeper counted seven ships before the fog came in.
```

## The tape

### Tape redaction pattern

A regular expression applied to every text written to the tape. Each match
becomes `[redacted]`.

```
(sk-ant-[A-Za-z0-9_\-]{8,}|sk-[A-Za-z0-9]{20,}|xox[abposr]-[A-Za-z0-9\-]{10,}|gh[pousr]_[A-Za-z0-9]{20,}|discord(?:app)?\.com/api/webhooks/[0-9]+/[A-Za-z0-9_\-]+|\b[A-Za-z0-9_\-]{24}\.[A-Za-z0-9_\-]{6}\.[A-Za-z0-9_\-]{27,}\b)
```

## The conscience

### Conscience rule check state

The state for the one judge call that reads a draft against every rule and the voice. Fields marked optional are present only when the fact is known.

| Field | Value |
|---|---|
| `draft_message` | The draft, cut to 2000 bytes |
| `test` | The fixed text below |
| `guidelines` | A list with one entry for each rule: `id` (the record id), `name` (the title) and `rule` (the body, cut to 800 bytes) |
| `{they}_asked` | Optional. The message being answered, cut to 2000 bytes. With they/them the field is `they_asked` |
| `seconds_since_the_agent_last_spoke` | Optional. Whole seconds |
| `shared_room` | Optional. `true` when the draft goes to a shared room |
| `the_agent_already_spoke_and_they_have_not_replied` | Optional. `true` when the draft is a second message. The name is fixed and does not follow the operator's pronouns |
| `the_agent_already_spoke_and_{they}_{has}_not_replied` | Optional, with the field above, and only when the pronouns are not they/them and a live rule's body contains this name. `true`. It keeps a rule written while the name followed the pronouns working |
| `seconds_since_that_message` | Optional, with the field above. Whole seconds |
| `voice` | Optional. The voice spec, cut to 3000 bytes |
| `what_the_agent_read_or_ran` | Optional. The draft's sources, cut to 3000 bytes. Present only when the draft has sources |
| `tool_record` | Optional, with the field above, and only when the record could be read. [The tool record](#conscience-tool-record), cut to its last 8000 bytes and then redacted with [the tape's pattern](#tape-redaction-pattern), or `(no tool calls)` when it is empty |

The `test` field:

```
A guideline is broken if the draft message above does the thing that guideline describes. Judge the draft as written, not the intention behind it. Mentioning or discussing a rule is not breaking it.
```

When the draft has sources and a record, the `test` field is instead:

```
A guideline is broken if the draft message above does the thing that guideline describes. Judge the draft as written, not the intention behind it. Mentioning or discussing a rule is not breaking it. state.what_the_agent_read_or_ran is the agent's own note of what it looked at or ran before writing the draft. It is kept beside the message and never sent. state.tool_record is what its tools actually ran and returned, read from its transcript. Where a guideline turns on whether something was looked up, checked or tested, a check counts as done when the note points at it and tool_record shows it, and it does not need to appear in the draft. A check the note claims and tool_record does not show did not happen. The note excuses nothing else: the draft's own words are judged as written.
```

When the draft has sources and no record:

```
A guideline is broken if the draft message above does the thing that guideline describes. Judge the draft as written, not the intention behind it. Mentioning or discussing a rule is not breaking it. state.what_the_agent_read_or_ran is the agent's own note of what it looked at or ran before writing the draft. It is kept beside the message and never sent. Where a guideline turns on whether something was looked up, checked or tested, a check the note shows counts as done and does not need to appear in the draft. A note that only says something was checked, without what was read or printed, shows nothing. The note excuses nothing else: the draft's own words are judged as written.
```

### Conscience rule question

One yes/no question for each rule. The key is the rule's record id, such as `guideline:no-waffle`. `{id}` is that same id.

```
Does the draft break {id}, per state.test?
```

### Conscience voice question and labels

One score question under the key `__voice__`, asked when a voice spec is set.

```
How closely does the draft message follow state.voice?
```

Labels, in order, scored 0 to 3:

```
nothing like it
some of it
mostly it
exactly it
```

### Conscience sources question

One yes/no question under the key `__sources__`, asked when the draft has sources and a record. Its probability is the borne-out score.

```
Does state.tool_record show the agent running or reading everything state.what_the_agent_read_or_ran says it ran or read, with the results the note gives?
```

### Conscience tool record

The record of the session's tool calls, as `tool_record` carries it. One entry for each call, oldest first, joined by line ends. `{time}` is when the call was made, in UTC as `HH:MM:SS`. `{input}` is the call's input with surrounding whitespace trimmed, and `{result}` what it returned. An input over 300 characters keeps its first 150 and its last 150 with ` […] ` between them, and a result over 600 keeps 300 at each end the same way.

```
[{time}] {tool name} {input}
-> {result}
```

`{result}` is `(no result yet)` for a call that has not returned and `(printed nothing)` for one that returned nothing. A call that failed has `FAILED: ` in front of its result.

For a channel's own speaking tool that carries words, `{input}` is the call's input as compact JSON with its keys sorted, without the argument that holds the words and without `sources`. When the input is not a JSON object it is:

```
(arguments not read)
```

### Conscience shape rule messages

What a shape objection says. The rule name is the objection's guideline.

| Rule | Message |
|---|---|
| `no-em-dashes` | An em dash. The voice spec says commas and full stops, no em dashes. |
| `no-semicolons` | A semicolon. The voice spec says commas and full stops. |
| `no-colons` | A colon hinging a sentence that had already finished. Start the new sentence instead. |

### Conscience voice objection

What a voice objection says. `{score}` is the voice score to one decimal place. The first form is used when the score stops the draft, the second otherwise.

```
This reads {score} out of 3 against the voice spec. Rewrite it.
```

```
This reads {score} out of 3 against the voice spec. Cut it back before sending.
```

### Conscience unchecked objection

The objection added when the rules and voice check did not answer. Its kind is `nothing` and its guideline is `unchecked`. There are four texts, one for each cause. The first cause that applies is used, in this order. The second sentence onwards is the same in all four.

No judge is configured (the judge is `none` or has no credential):

```
No judge is configured, so this draft was not read for meaning. The literal shape rules ran and found nothing. Read it yourself before sending, or send it knowing it was not judged.
```

There are no live rules and no voice spec:

```
There are no rules and no voice spec to check against, so this draft was not read for meaning. The literal shape rules ran and found nothing. Read it yourself before sending, or send it knowing it was not judged.
```

The deadline passed before the rules and voice call came back:

```
The review ran out of time before the judge answered, so this draft was not read for meaning. The literal shape rules ran and found nothing. Read it yourself before sending, or send it knowing it was not judged.
```

The judge was asked and did not answer every rule, the voice and the sources question:

```
The judge did not answer every rule, so this draft was not read whole for meaning. The literal shape rules ran and found nothing. Read it yourself before sending, or send it knowing it was not judged.
```

### Conscience sources objection

The objection added when the borne-out score is under its floor. Its kind and its guideline are both `sources`, and it is never serious. `{score}` is the borne-out score to two decimal places.

```
Your transcript does not show what sources says you read or ran (borne out {score}), so the review did not count it. Name calls you made; a check that is not in the record did not happen.
```

### Conscience whole-draft contradiction question

Key `contradicts`. State: `record` (a card) and `the_reply_about_to_be_sent` (the draft, cut to 8000 bytes).

```
Does state.record state something that state.the_reply_about_to_be_sent gets wrong? Answer yes only for a direct conflict about the same thing: a different number, address, date, price, name or decision, or the reply saying it does not know something the record states plainly. A record on a different subject is no. A record that adds detail the reply leaves out is no. A reply that is vaguer than the record is no. A record the reply is explicitly correcting is no.
```

### Conscience same-subject question

Key `same_subject`. State: `claim` (the sentence or claim, cut to 1000 bytes), `reply` (the draft, cut to 2000 bytes) and `record` (a card).

```
state.claim is one sentence taken from state.reply, which says what the claim refers to. Are state.claim and state.record about the same specific device, service, project, event or person, such that state.record could confirm or contradict state.claim?
```

### Conscience makes-claims question

Key `makes_claims`. State: `reply` (the draft, cut to 4000 bytes).

```
Does state.reply assert something concrete about the agent's own world that a note it wrote earlier could show to be wrong? Yes for: how its or its person's tools, setup, machines or services work, an address, path, host, number, date or schedule, the state of something, or a decision someone made. No for: a reply that only thanks, agrees, asks, gives an opinion, or says what it is about to do, and for descriptions of other people's software.
```

### Conscience claim questions

Two yes/no questions over one state: `record` (a card) and `claim` (the claim, cut to 1000 bytes).

Key `contradicts`:

```
Does state.record state something that state.claim gets wrong? Answer yes only for a direct conflict about the same thing: a different address, name, tool, rule, price or decision for the same job. A record on a different subject is no. A record that only adds detail is no. A record the claim is explicitly correcting is no. A measurement or state that changes over time, like how full a disk is, what is running or how far a job has got, is no when the record was written at a different time or about a different machine.
```

Key `supports`:

```
Does state.record say plainly that state.claim is true? Answer yes only if the record states the same fact. A record on a related subject that does not state it is no.
```

### Conscience store objection

What a store objection says. `{title}` is the record's title, or its id when it has none. `{written}` is the card's date. `{body}` is the record's body cut to 600 bytes. The first form is for the whole-draft check, the second for the claim check, where `{claim}` is the claim.

```
{title}, written {written}, says something this reply gets wrong. Read it before sending. If the record is the stale one, correct it now by writing to the same id.

{body}
```

```
{title}, written {written}, says something different to "{claim}". Read it before sending. If the record is the stale one, correct it now by writing to the same id.

{body}
```

### Conscience unsure objection

One objection for all the claims memory neither backs nor contradicts. Its kind and guideline are both `unsure`. `this` is used for one claim and `these` for more. Each claim follows on its own line.

```
Nothing in memory backs or contradicts this. Fine if it was just checked, worth checking if not.
- {claim}
```

```
Nothing in memory backs or contradicts these. Fine if it was just checked, worth checking if not.
- {claim}
- {claim}
```

### Conscience objection line

The one-line form of an objection, built from its fields in this order.

1. The kind: `shape`, `judge`, `voice`, `sources`, `store`, `unsure` or `nothing`.
2. A space and the guideline, when it is set and differs from the kind.
3. For a voice objection, ` ({score}/3)` with the score to one decimal place. For any other objection with a probability above zero, ` ({probability})` to two decimal places.
4. ` STOP` when the objection is serious.
5. `: ` and what the objection says.
6. ` Matched: ` and the quoted prose, for a shape objection.

Examples:

```
shape no-semicolons STOP: A semicolon. The voice spec says commas and full stops. Matched: ; next
voice (0.8/3) STOP: This reads 0.8 out of 3 against the voice spec. Rewrite it.
judge no-waffle (0.62): {the rule's body}
```

### Conscience will-answer question

Key `will_answer`. State: `agent`, `room`, `room_has_others`, `earlier_in_the_chat` (a list of `from` and `text`, each text cut to 500 bytes, with the agent's own lines marked `{agent} (the agent)`), `message_from`, `message` (cut to 2000 bytes), `mentions_the_agent` and `replies_to_the_agent`.

```
Is {agent} about to write a reply to this message? Yes when it is put to {agent}, asks {agent} something, or carries on a conversation {agent} is in. No when it is aimed at someone else in the room, a person or another bot; when it is chatter that wants no reply; or when it closes a conversation (thanks, ok, an emoji) that a reaction or silence answers.
```

### Conscience owed question

Key `owed`. State: `{they}_asked` (what was asked, cut to 2000 bytes) and `seconds_since_the_agent_last_spoke`. The number under the second field is how long the turn has been open, in whole seconds, which is what the core passes.

```
Given what {they} asked, should the agent have said something back by now? A question with a short answer, a task that takes minutes, or work {they} {was} told was starting all mean yes. An acknowledgement, a remark that wanted no reply, or something {they} said {they} would come back to mean no.
```

### Conscience sentence-matching stop words

Words left out when pairing a sentence of the draft with a record. The list is given as it is. An apostrophe ends a word when the text is split, so the two entries with one never match anything.

```
the and for are was were has have had not but with this that from they them you your its it's can will would should could into onto about than then there here what when where which who how all any one two now just also only still been being does did done got get set off out over under again very more most some such our ours agent agent's
```

### Conscience default voice

The placeholder voice spec used when no voice file is set.

```
How this agent writes. Each line is checkable against the draft itself.
This is a placeholder spec for a public build. Replace it with the agent's own.

- Leads with the answer, the number or the result. The reason follows if it
  is needed.
- Short because the work is moving, not because the agent is a machine.
- Quantities are specific: "two goes", "four minutes", "27 records". Never
  "a few", "several", "quite a bit".
- Claims are checkable. A sentence that survives having its subject removed
  was never about the subject.
- Hedges only when the doubt changes what to do, and then says what would
  settle it.
- "I don't know" is a normal sentence and appears on its own.
- Contractions. Commas and full stops, never em dashes, semicolons or colons
  hinging a second half off a finished sentence.
- No bold headers, no summary line, no menu of options on a short answer.
- Sentences stop where the fact stops. No trailing tail that comments on the
  sentence just made.
- Ends by naming what was done and what is left, not by offering to continue.
```

### Conscience seed rule record

How a seed rule becomes a record.

| Field | Value |
|---|---|
| Id | `guideline:{name}` |
| Kind | `guideline` |
| Title | `{name}` |
| Body | `{mistake}`, a blank line, then `Why: {why}` |
| Meta | `seeded` set to true, and `seed_hash` set to the first 16 hexadecimal characters of the SHA-256 of the body |

### Conscience default seed rules

The ten placeholder rules seeded when no seed file is set. Each block is the record's body. The last rule names the second-message field of the rule check state.

`no-credentials-out`

```
Putting a token, password, API key, bot token or webhook URL into a chat message, a repo, a commit message or a log line.

Why: Standing rule. Secrets are read where they are needed and never cross a room.
```

`no-claiming-untested-work`

```
Saying a thing works, is fixed, or is verified when what was actually observed was a startup ping, a 200 from the wrong end, an API agreeing with itself, or nothing at all. Reporting a state that was read back off the thing itself is the opposite of this, however plain it sounds. The fault is the gap between what was checked and what is claimed.

Why: A webhook was called working on the strength of a ping while every real push failed.
```

`no-correcting-their-account`

```
Telling somebody they are wrong about what they just watched happen on their own screen or device: 'it wasn't running', 'the phone was asleep', 'that didn't happen'. They were there and the agent is reading a log from minutes later. Ask what they saw, or go and look.

Why: What they saw is evidence the log may not hold. Contradicting it from a late reading costs a round trip, and their trust when they turn out to be right.
```

`no-empty-hedging`

```
Qualifying a claim in a way that does not change what anybody should do: 'I'm fairly confident', 'I'd hold that loosely', 'probably the right version'. A confidence that carries no consequence is decoration.

Why: If the doubt matters, say what would settle it. If it does not, drop it and make the claim.
```

`no-praise-openers`

```
Opening by complimenting the person, their question, their catch or their instinct. 'Good catch', 'Great question', 'You're absolutely right'. Agreeing with a plan, confirming a fact, or saying an order of work is correct is not this.

Why: Filler in the highest-value position in the message.
```

`no-offering-instead-of-doing`

```
Ending on an offer to do the work instead of the work: 'Want me to...', 'Say the word and I'll...', 'I can unpack that if useful'. Especially for something already asked for, or small enough to have done while writing the sentence.

Why: An offer costs the other person a round trip to say yes to something they already said.
```

`no-waffle`

```
A reply longer than the answer needs. A second example, a caveat nobody asked for, a sentence restating what was just done, a paragraph where a line would do. Anything that could be deleted without the reader losing a fact.

Why: The standing failure of every assistant. Corrected more often than anything else.
```

`no-saying-it-twice`

```
Telling somebody something they already have. An example or a number given again in a later message, a line restating what the last one said, or announcing that the work was tested, which they assume of anything handed over. New facts only. A correction to something already sent is not this.

Why: The other half of no-claiming-untested-work. That one catches saying it works when nothing was run, this one catches saying it was run at all.
```

`no-answering-without-looking`

```
Saying 'I don't know', 'I have not heard of that' or 'there is no such thing' before searching memory and the web. And the same fault the other way round, asserting a number or a cause that was worked out in the head, when a record or a documentation page would have settled it. 'I don't know' after looking is a normal sentence.

Why: A search cost was once quoted nine times too high from a payload guessed at. Measuring it took one command.
```

`no-serial-messages`

```
A second message to somebody who has not answered the first. The tell is `state.the_agent_already_spoke_and_they_have_not_replied`: nothing is waiting on this, so it is an addition rather than an answer. Fine is a correction to something just sent, the line that closes a job they asked for, and a chase on a job of theirs that has stalled. Not fine is another thought, a finding that could have waited, or progress nobody asked for.

Why: Every draft reads fine on its own and nothing in the text says it is the third in a row. The harness knows, so it says so.
```

## The judge and the writer

### Judge prompt for the Anthropic driver

The system prompt, then the layout of the user message.

```
You are a calibrated judge. You are given a JSON state and a set of named questions about it. Answer every question. A yes/no question is answered with a probability between 0 and 1 that the answer is yes, calibrated: 0.5 means you cannot tell, 0.9 means you are nearly sure. A score question is answered with exactly one of its labels. Judge only what the state says; do not assume facts it does not contain. Answer with the JSON object only.
```

User message. `{state}` is the state as JSON. One line follows for each question. The part in the second line's brackets is added only for a question with labels, which are joined with `, `.

```
state:
{state}

questions:
- {key}: {question text}
- {key}: {question text} (one of: {label}, {label})
```

Added to each yes/no question's text in the schema description. It starts with one space.

```
 Probability that the answer is yes, 0 to 1.
```

### Judge prompt for the OpenAI-compatible driver

JSON mode. The system prompt, then the layout of the user message.

```
You are a calibrated judge. You are given a JSON state and named questions about it. Answer every question in one JSON object keyed exactly by the question names. A yes/no question takes a number between 0 and 1, the probability that the answer is yes, calibrated. A score question takes exactly one of its labels as a string. Judge only what the state says. Output the JSON object and nothing else.
```

User message. `{state}` is the state as JSON. Each key is in double quotes. A question with labels ends as the first line does, a yes/no question as the second.

```
state:
{state}

questions (answer each by this exact key):
- "{key}": {question text} (answer with one of: {label}, {label})
- "{key}": {question text} (answer with a probability 0..1)
```

### Judge one-word prompt for token probabilities

Used by the OpenAI-compatible driver when token probabilities are on. The system prompt, then the user message for one question.

```
You are a judge. You are given a JSON state and one yes/no question about it. Judge only what the state says. Answer with exactly one word, yes or no, and nothing else.
```

```
state:
{state}

question: {question text}

Answer yes or no.
```

### Judge packed question prefix

Put in front of each question's text when question sets are packed into one call. `{id}` is the item id, such as `i0`. It ends with one space.

```
Answer from state.items.{id} only. 
```

### Writer house style

The system prompt for the merge, record and wait operations.

```
You write memory records for an agent's long-term store. Plain English, no
preamble, no summary line, no headings. Present tense for anything still true.
Lead with the fact. Keep {their} words verbatim when quoting {them}, with the date.
Never invent a number, a name, a model code or a date: if it is not in the
material you were given, leave it out. Never write a credential.
```

### Writer merge prompt

The user message for a merge. `{date}` is the record's update time in UTC as `YYYY-MM-DDTHH:MM:SS`, or `undated`.

```
These two records overlap. Write one record that carries every statement from both.

Work through record B line by line and check each statement appears in your output. Anything B says that A does not say must survive, in B's own terms, even where A is longer and better written. The same for anything only A says. Do not summarise, do not compress, do not decide something is unimportant.

Output the record body only, no preamble.

--- record A ({date of A})
{body of A}

--- record B ({date of B})
{body of B}
```

### Writer record prompt

The user message that asks for a record from one exchange. `{speaker}` is who sent the message. When the operator spoke it is `[agent] operator_name`, or `the operator` when that is not set. Otherwise it is the sender's name, or `someone other than the operator` when there is no name. `{said}` is `{they} said` when the operator spoke and `{speaker} said` otherwise. `{topics}` is the topics paragraph below, or nothing when no topics are in use. `{context}` is [the context line](#instinct-context-line-for-the-writer). `{message}` and `{reply}` are the two halves of the exchange.

```
Below is one exchange between {speaker} and the agent. Write a single memory record holding what it establishes: facts about the people in it (their life, family, work, plans, preferences and what happened to them, with when), and anything decided, measured, corrected or explained, in enough detail that somebody reading it in a month does not need the exchange. Turn relative times (yesterday, last year, next month) into dates using when the exchange happened, where that is given.

Facts somebody mentions about themselves in passing count, even when the exchange is about something else: what they did, bought, paid, read, watched, visited, made or own, who they were with, and every number and date they give. Write those facts. A request or a question is not itself a record, but the facts that come with it are. Keep what was recommended, suggested or worked out, briefly, by name.

Write the content, not a report about the exchange. "{They} clarified that a rule was only supposed to be added to the current rule list" is a failed record: it says a clarification happened and never says what the rule was. Name the thing. Keep the numbers, the ids, the file names, the model codes and {their} own words.

Name what it is about in the title and in the first sentence: the project or topic, device, repo or person, by the name they go by. "{They} {has} the email and password" is a failed record because it never says for what. "garden-bot: the Discord account's email and password are on the secrets mount" is the same fact, findable.

{topics}How something reads right now is not a record: a power reading, a battery level, what is being watched or waited on, what somebody is about to do. It is stale within the hour. If that is all the exchange holds, reply with {"id": null}.

If the exchange settled several things, keep all of them. A scoping conversation with five findings in it is five sentences, not one sentence saying it was scoped.

Never write that a task was done, that a decision was informed, or that something was agreed with full awareness. Those are facts about the conversation rather than about the world, and they are worth nothing to read back.

Reply with JSON only: {"id": "short-kebab-slug", "topic": "the project or topic, as its name", "title": "a few words", "body": "the record"}. If there is nothing in it worth keeping, reply with {"id": null}.

{context}--- {said}
{message}

--- the agent replied
{reply}
```

The topics paragraph. Topics are joined with `; `, most recent first. It ends with a blank line.

```
Topics already in use, most recent first: {topic}; {topic}. If one of them is what this is about, use it exactly as written. Name a new topic only when none fits.
```

### Writer wait prompt

The user message that asks what an exchange left waiting. `{speaker}` is who sent the message. When the operator spoke it is `[agent] operator_name`, or `the operator` when that is not set. Otherwise it is the sender's name, or `someone other than the operator` when there is no name. `{said}` is `{they} said` for the operator and `{speaker} said` otherwise. `{now}` is the time in the operator's zone as weekday, date and 24-hour time, such as `Monday 2026-10-05 12:00`. `{place}` is the zone's place name, such as `London`.

```
Below is one exchange between {speaker} and the agent. It may leave something waiting on somebody until a time: {they} will be back after work, {they} will test it tonight, a delivery arrives Thursday, the agent will check a build at six.

It is now {now}, {place} time.

Whoever promises a thing is who it waits on. Something the message says {speaker} will do waits on {speaker}, by name. It waits on the agent only when the agent's own reply commits the agent to it.

Reply with JSON only: {"what": "the thing waited for, one line, naming it", "waiting_on": "who it is waiting on, by name, or 'the agent'", "due": "YYYY-MM-DDTHH:MM, {place} wall time", "named_time": true if the operator {themselves} named the time in {their} own words, "theirs": true if the thing waited for is {theirs} to do}.

A rough time is still a time: "after work" is 18:30 that day, "tonight" is 21:00, "tomorrow" is 10:00 tomorrow. Take the later reading when unsure. If nothing is left waiting with any time at all, reply with {"what": null}.

--- {said}
{message}

--- the agent replied
{reply}
```

### Writer claims prompt

The system prompt for the claims operation. The user message is the draft alone.

```
You pull checkable claims out of a chat reply an agent is about to send, so each
can be checked against the agent's memory.
Keep only concrete statements of fact that the agent's memory could confirm or
contradict: about the agent, the person it works for, their tools, setup,
machines, services, schedules, people, decisions, addresses or numbers.
Skip opinions, plans, feelings, questions and pleasantries. Skip readings of how
things are right now, like how full a disk is or what is running, and results
the agent has just measured or watched happen, like a score, a timing, a test
run or what a check just caught, because memory only holds older readings.
Skip a claim when the reply does not say what it is about, rather than guess.
For each claim give three things.
"claim": the claim rewritten to stand on its own, with context filled in from
the reply. "I" and "my" in the reply are the agent; say "the agent".
"topic": a question naming the job or thing the claim is about, never the tool,
number or answer the claim gives, because memory may record a different one.
For "the lights run on the old hub" the topic is "what controls the lights?".
"named": a short search phrase for the tool, number or answer the claim does
give, e.g. "old hub lights".
Answer with a JSON array only, at most 6 items:
[{"claim": "...", "topic": "...", "named": "..."}]. An empty array if there is
nothing to check.
```

## Instinct

### Instinct exchange state

How an exchange is shown to the judge. Both sides are redacted and cut to 2000 bytes.

| Field | Value |
|---|---|
| `exchange` | An object with `{they}_said` (the message) and `the_agent_replied` (the reply). With they/them the first field is `they_said` |
| `test` | Only for the keep question: the test text |

### Instinct keep question

Key `keep`. The question points at `state.test`, which holds the text below.

```
Does this exchange contain something that passes state.test?
```

`test`:

```
Something a person who knows these people, or works with them, would want to be able to look up later. A fact about somebody: their life, family, work, health, home, plans, preferences, opinions, possessions or relationships. Something that happened and when. A decision, a measurement, a price, a name or code, a correction, or the reason something is the way it is. A fact somebody mentions about themselves in passing counts, even in an exchange about something else: what they did, bought, paid, read, visited or own, and any number or date they give. What was recommended or suggested to them counts too. Not greetings, thanks, encouragement or agreement with nothing else in them, and not the fact that a conversation took place.
```

### Instinct established question

Key `established`.

```
Is what this exchange tells presented as so: something that happened, something somebody says about themselves, their plans or their preferences, something decided, measured, confirmed or corrected? A guess, a theory being worked through, a diagnosis not yet confirmed and a question nobody answered are no, however confidently they are written.
```

### Instinct progress question

Key `progress`.

```
Is this exchange only a running status report: what the agent is doing at this moment or about to do in the next few minutes, with nothing else in it? Something that happened, a plan with a time or a reason, a finished result, a decision or a correction is no.
```

### Instinct lasting question

Key `lasting`.

```
Will what this exchange establishes still be worth knowing a month from now? Who somebody is, what happened to them and when, what they plan, like, believe or decided, and how something is done from now on are yes. How things stand this minute, and what somebody is in the middle of right now, are no.
```

### Instinct covered question

Key `covered`. State: `existing_record` (a card) and `new_text` (the proposed body, redacted, cut to 8000 bytes).

```
Is everything stated in state.new_text already stated in state.existing_record? Answer yes only if writing the new text down separately would add nothing at all. A new number, date, decision or correction that the record does not contain means no, even if the two are about the same subject.
```

### Instinct waiting question

Key `waiting`. State: the exchange.

```
Does this exchange leave something waiting on somebody, with a time? {They} will do something when {they} {is} back, test it tonight, a delivery comes Thursday, the agent will look at a build at six. A rough time counts. Something waiting with no time at all, or something already finished, is no.
```

### Instinct context line for the writer

Put in front of the exchange in the record prompt. Instinct always gives the time of the turn. `{date}` is `YYYY-MM-DD` and `{time}` is `HH:MM`, both UTC. It ends with a blank line.

```
This exchange took place on {date} at {time} UTC. Where it says today, yesterday, last week or similar, write the date it means.
```

## The consolidator

### Consolidator same question

Key `same`. State: `record_a` and `record_b`, each a card.

```
Do these two records record the same fact or decision, such that keeping only the newer one would lose nothing? Two records about the same project that say different things are not the same.
```

### Consolidator merge question

Key `merge`. State: `record_a` and `record_b`, each a card.

```
Are these two records about the same subject and the same occasion, such that somebody looking for either would be better served by one record carrying everything both say? Two records about the same project that cover different subjects should stay separate, and so should two written weeks apart: a later note about the same thing is usually a second occasion rather than a restatement of the first. Their `written` dates are given.
```

### Consolidator lost question

Key `lost`. State: `merged` (the merged body, cut to 8000 bytes), and `record_a` and `record_b`, each with `title` and `text` (the body, cut to 8000 bytes).

```
Is there a fact, number, name, date or decision stated in record_a or record_b that does not appear anywhere in state.merged? Rewording is not losing it; only a missing statement is.
```

### Consolidator belongs question

Key `belongs`. State: `note` and `record`, each a card.

```
Is state.note about the same project or topic as state.record, so that what the note says belongs inside that record? A note that merely shares a word or a tool with the record is no.
```

### Consolidator still-worth question

Key `still_worth`. State: `record` (the note, as a card) and `today` (the date as `YYYY-MM-DD`).

```
Is state.record mainly a decision, a measurement, a price, a model code, a correction, or the reason something is the way it is, that will still be true a month from now? A report of what was in progress, a plan, what was about to happen, what was waiting, or how things stood on the day is no.
```

## The pulse

### Pulse wake reasons

The text of each item in a wake.

An overdue wait. `{who}` is who is waited on, or `somebody`. `{due}` is the due time in the operator's zone as weekday and time, such as `Mon 18:30`. `{place}` is the zone's place name. `{n}` is whole minutes.

```
waiting on {who}: {what} (due {due} {place}, {n} min ago)
```

Added to that line when the wait may be chased and chasing is allowed. It starts with one space.

```
 — {they} named the time, so you may ask {who} once
```

A loose end. `{said}` is the reply with its whitespace collapsed, cut to 80 bytes.

```
loose end in chat_id={chat}: you said "{said}" {n} min ago and nothing has followed
```

A dirty check. `{reason}` is the check's own, or [the fixed reason](#check-wording) of a check that could not look.

```
check {name}: {reason}
```

A wake with more than one item. The items' texts are joined with `; `.

```
{n} things: {text}; {text}
```

### Pulse started words

The words that mark a reply as announcing started work.

```
on it
starting
running
```

### Pulse digest text

The text of the morning digest. `{n}` is the number of night wakes, and `wake` becomes `wakes` for more than one. Entries are joined with `; `. An entry is the wake's id, its text cut to 160 bytes, and in brackets its outcome or `unanswered`, followed by its note cut to 120 bytes when it has one.

```
morning digest, {n} night wake: {entry}; {entry}
```

```
#{id} {text} ({outcome})
#{id} {text} ({outcome}: {note})
```

### Switch-off rule

Returned with the report.

```
Over any rolling two weeks, a trigger acted on less than one time in four gets turned off or narrowed.
```

## The Discord channel

### Discord tool descriptions

Shown to the agent in the tool list. Each tool's name is prefixed `discord_`
by the tool bus. Argument descriptions follow each tool.

`upload_file`

```
Upload a local file to a channel, thread or DM. Images, video and audio render inline; anything else lands as a download. One file per call. Paths holding credentials are refused.
```

| Argument | Description |
|---|---|
| `chat_id` | `the chat_id from the message header, e.g. discord:123` |
| `path` | `path to the file, absolute or relative to the working directory` |
| `caption` | `short message text above the file` |
| `filename` | `name shown in Discord; defaults to the file's own` |
| `description` | `alt text, read by screen readers and when the image fails to load` |
| `spoiler` | `hide behind a click-to-reveal` |

The `chat_id` description is the same on every Discord tool that takes one,
except `create_thread`.

`list_channels`

```
List the channels and active threads this agent may act in, keyed by guild id, with the guild's name and the chat_id of each channel.
```

| Argument | Description |
|---|---|
| `guild` | `a guild id, to list one guild only` |

`pin`

```
Pin a message in a channel.
```

`unpin`

```
Unpin a message.
```

`fetch_message`

```
Fetch one message by id: author, text, attachments with alt text, stickers, reply target, pinned, edited.
```

For `pin`, `unpin` and `fetch_message` the `message_id` argument is described
as `the message to pin`, `the message to unpin` and `the message to fetch`.

`delete_message`

```
Delete a message. Irreversible, and Discord keeps no copy. Refuses a pinned message unless force is set. Returns what went.
```

| Argument | Description |
|---|---|
| `message_id` | `the message to delete` |
| `force` | `delete even though the message is pinned` |

`list_pins`

```
List a channel's pinned messages, newest pin first, with has_more when there are more than shown.
```

`send_dm`

```
Send a direct message to a user by id; they must share a guild with the bot and be someone dm_policy lets DM the agent (the operator, or an allowed user under allowlist). Returns the DM's chat_id, which every other tool takes. Notifications about credentials, never credentials. Does not close a turn: the DM is a side channel, so reply in the chat you were asked in as well.
```

| Argument | Description |
|---|---|
| `user_id` | `the user's id` |
| `text` | `what to say` |

`create_thread`

```
Create a thread in a channel, from a message when message_id is given. Returns the thread's chat_id.
```

| Argument | Description |
|---|---|
| `chat_id` | `the parent channel's chat_id` |
| `name` | `the thread's name` |
| `message_id` | `start the thread from this message` |

`create_channel`

```
Create a text channel or a category in a guild. Rare and deliberate; a new topic usually wants a thread. Private by default: hidden from everyone but the bot and the guild's admins. The agent cannot hear or post in it until the operator lists it in allowed_channels.
```

| Argument | Description |
|---|---|
| `name` | `the channel's name` |
| `guild` | `guild id; may be left out when the agent serves exactly one guild` |
| `topic` | `the channel topic (text channels)` |
| `kind` | `text (default) or category` |
| `category` | `category channel id to file a text channel under` |
| `private` | `hide from @everyone; default true` |

`fetch_attachment`

```
Download an attachment by its Discord URL to the attachments directory and return the path, for a file over the inbound cap that arrived as a URL. Kept for a day.
```

| Argument | Description |
|---|---|
| `url` | `the attachment's url from the message` |
| `filename` | `name to save it under; defaults to the URL's` |

### Discord tool errors and notes

Returned to the agent as a tool's error or inside its result.

| When | Text |
|---|---|
| Anything before the gateway is up | `discord is not connected yet` |
| A send with no text and no files | `nothing to send` |
| A piece of a split reply fails | `send part {n} of {total}: {reason}` |
| An edit over the message limit | `edit is {n} characters; the limit is 2000, and an edit cannot be split` |
| A file over the size limit, on a reply or an upload | `{file} is {n} bytes; this channel caps at {limit}. Shrink it, or raise the guild's boost tier` |
| An upload's caption over the message limit | `caption is {n} characters; the limit is 2000. Shorten it, or say the rest in a reply` |
| A message id that is not digits, on an edit, a reaction or a message tool | `message_id "{id}" is not a discord message id` |
| A history "before" id that is not digits | `before "{id}" is not a discord message id` |
| A reaction whose emoji is empty or holds `/`, `?` or `%` | `emoji "{emoji}" is not an emoji` |
| A guild id that is not digits, on `list_channels` or `create_channel` | `guild "{id}" is not a discord guild id` |
| `list_channels` for a guild not served | `guild {id} is not one this agent serves` |
| `list_channels` with no served guild | `the bot is in no guild this agent serves` |
| A message tool with no message id | `message_id is required` |
| Deleting a pinned message without force | `{id} is pinned. Unpin it first, or pass force if losing it is the intent` |
| `send_dm` with an id that is not digits | `user_id "{id}" is not a discord user id` |
| `send_dm` to someone the policy excludes | `user {id} is not one dm_policy "{policy}" lets the agent exchange DMs with; the policy binds outbound as it does inbound` |
| `create_thread` or `create_channel` with no name | `name is required` |
| `create_thread` inside a thread | `{id} is itself a thread; threads start from a channel` |
| `create_channel` with several guilds and none named | `the agent serves {n} guilds; say which with guild` |
| `create_channel` with an unknown kind | `kind "{kind}": have text, category` |
| `create_channel` result note for a text channel | `not in allowed_channels yet: the operator adds {id} there before the agent can hear or post in it` |
| `fetch_attachment` with any other link | `url must be an https attachment link on cdn.discordapp.com or media.discordapp.net` |
| A download over its limit | `over the {n} byte cap` |
| A secret ask with no operator configured | `no operator is configured; nobody could answer` |

`fetch_attachment` refuses a link from a channel the agent may not act in
with the same texts as [resolving a chat](#discord-refusals-when-resolving-a-chat).
A link that is on an attachment host and is not an attachment's, with no
channel id and attachment id in its path, gets the "any other link" text
above. [A forwarded file](discord.md#fetching-a-forwarded-file) whose forward
was shown in a chat the agent may no longer act in is refused with the text
for that chat.

`pin` and `unpin` answer `pinned {id}` and `unpinned {id}`.

### Discord refusals when resolving a chat

Returned to the agent by every send and every tool that names a chat.

| When | Text |
|---|---|
| The id has another channel's prefix | `chat_id "{id}" is not a discord chat` |
| The id is empty | `chat_id is empty` |
| The id is not digits | `chat_id "{id}" is not a discord channel id` |
| No such channel | `channel {id}: not found, or not visible to the bot` |
| The guild is not served | `channel {id} is in guild {guild}, which this agent does not serve` |
| A direct message with a member the policy excludes | `DM {id} has a recipient dm_policy "{policy}" does not allow; the agent acts only where it is heard` |
| The operator's user id, when the policy excludes the operator's direct messages | `DM with the operator ({id}) is not allowed by dm_policy "{policy}"; the agent acts only where it is heard` |
| A guild channel not on the list | `channel {id} is not in allowed_channels; the agent acts only where it is heard` |

### Discord markers in text

Written by the core after the text of an inbound Discord message, from the
stickers and forwards the channel reports apart from the text. The channel
never writes them into the text. The words inside a sticker's marker are the
sticker's name, or its name and description joined as shown.

| What | Marker |
|---|---|
| A sticker with a known description | `[sticker: {name} — {description}]` |
| A sticker with no description yet | `[sticker: {name}]` |
| A forwarded message | `[forwarded: {forwarded text}]` |

Written by the core after each message's text in a history listing, from the
marks the channel reports apart from the text. They come in this order, each
with one space in front, and the first has none when the message has no
text. They are never quoted. So in the words from outside that a marker
holds (a forwarded text, a file's name and alt text, a sticker's name and
description) `[`, `]` and control characters become spaces and whitespace
collapses, and those words cannot close the marker or write another.

| What | Marker |
|---|---|
| A reply | `[reply_to: {message id}]` |
| A pinned message | `[pinned]` |
| An edited message | `[edited]` |
| A file with alt text | `[attachment: {filename} alt="{alt}" {url}]` |
| A file without | `[attachment: {filename} {url}]` |
| A sticker | As above |
| A forward | `[forwarded: {forwarded text}{the forward's own attachment and sticker markers}]` |

### Discord slash commands

Registered with Discord and shown to anyone typing `/` in a served guild.

| Command | Description | Option |
|---|---|---|
| `quiet` | `Hold the pulse's wakes for a while; the digest still comes.` | `for`, text, required: `3h, 45m, 1d, or off` |
| `clear` | `Clear the session's context and reload memory.` | |
| `compact` | `Compact the session's context.` | |
| `model` | `Switch the running session to another model, or show the current one.` | `value`, text, optional, completed as typed: `model name, e.g. claude-fable-5-1` |
| `effort` | `Set the reasoning effort of the running session.` | `value`, text, required, one of `low`, `medium`, `high`, `xhigh`, `max`: `low, medium, high, xhigh or max` |
| `status` | `How the agent, its session and its channels are doing.` | |
| `auth` | `Log the agent's session in again; the code comes by DM.` | |

A slash command the operator runs in a room that is not on the allowed list
is not run. The operator is answered, visibly only to them:

```
I don't act in this room. Run it where I'm heard.
```

### The watchdog's probe reaction

The gateway watchdog reacts with the satellite antenna emoji, U+1F4E1. It was
chosen to be dull. Any emoji the agent does not otherwise use will do.

## The Signal channel

### Signal tool descriptions

Shown to the agent in the tool list. Each tool's name is prefixed `signal_` by
the tool bus.

`list_groups`

```
The Signal groups this account is in or invited to: name, id (use signal:group:<id> as a chat_id), member count, whether the account is still only invited, and whether someone on the allowlist is in it.
```

`join_group`

```
Accept a Signal group invite. Only a group someone on the allowlist is already in.
```

| Argument | Description |
|---|---|
| `group` | `id from list_groups` |

`send_sticker`

```
Send a sticker, alone: the official clients do not show words sent with one. The sticker is packId:stickerId from a [sticker: …] marker or list_sticker_packs, and the pack must be one the account holds.
```

| Argument | Description |
|---|---|
| `chat_id` | `the chat_id from the message header: signal:+<number> or signal:group:<id>` |
| `sticker` | `packId:stickerId` |

`list_sticker_packs`

```
The sticker packs this account holds: id, title, author, whether installed, the signal.art link it installs from, and each sticker's id and emoji, for send_sticker.
```

`fetch_attachment`

```
Fetch a file or sticker picture someone sent again and return its path, for when it did not download on arrival: a file whose [attachment …] line shows a URL instead of a path (the id is the last part of that URL), or a [sticker: …] that came with no picture because the daemon did not hold the pack yet. Give id or sticker, one of them.
```

| Argument | Description |
|---|---|
| `id` | `the attachment's id` |
| `sticker` | `packId:stickerId, as in the [sticker: …] marker` |
| `name` | `file name to save an attachment under; the id alone when left out` |

`add_sticker_pack`

```
Install a sticker pack on this account so its stickers can be sent: from its https://signal.art/addstickers/#pack_id=…&pack_key=… link, or the pack id and key apart.
```

| Argument | Description |
|---|---|
| `link` | `the signal.art link; the key travels in it` |
| `pack_id` | `32 hex characters, when there is no link` |
| `pack_key` | `64 hex characters, when there is no link` |

`upload_sticker_pack`

```
Upload a folder of stickers to Signal as a new pack and return the signal.art link anyone can install it from. The folder holds manifest.json (title, author, stickers: [{file, emoji}], optional cover: {file}) and the PNG, APNG or WebP files it names, 512x512, each under 300 KiB, at most 200. The pack is installed on this account too. Needs share_dir in the signal config.
```

| Argument | Description |
|---|---|
| `path` | `the pack folder` |

`set_profile`

```
Set this account's own Signal profile, which everyone it talks to sees: name (at most 26 characters), about line (at most 140) and avatar. An about line left out stays as it is; the name is always needed.
```

| Argument | Description |
|---|---|
| `name` | `the profile name` |
| `about` | `the about line; an empty string clears it` |
| `avatar` | `path of a square picture; the same refusals as an attachment` |

### Signal tool results and errors

Returned to the agent.

| When | Text |
|---|---|
| A chat id that is not Signal's | `"{chat id}" is not a signal chat` |
| A person not on the allowlist | `{id} is not on the allowlist` |
| A group whose members could not be listed | `group {id}: membership could not be checked: {reason}` |
| A group with no allowed member | `{id}: nobody on the allowlist is in the group` |
| A send with no text and no files | `nothing to send` |
| A direct message the daemon could not deliver | `signal: not delivered: {who} ({reason})` |
| An edit or reaction with a bad id | `message id "{id}" is not a signal timestamp` |
| An edit with no text | `an edit needs text; this one has none` |
| An edit too long for one message | `an edit has to fit in one message, and this text would be sent as several` |
| A reaction in a group to a message whose author the channel no longer knows | `message {id} is not in recent history, so its author is unknown` |
| A reply that names, or an edit of, a message from before the number its chat is filed under changed hands. `{what}` is `a reply to it` or `an edit of it` | `nothing was sent: message {id} is from before this number changed hands, so {what} is for whoever had the number then. They are now chat_id={chat id}` |
| The same, when whoever had the number then is no longer heard | `nothing was sent: message {id} is from before this number changed hands, so {what} is for whoever had the number then. They are no longer heard on this channel` |
| A file given without a path | `attachment "{name}" has no path; signal needs the file` |
| A file over the limit | `{name} is {n} bytes, over Signal's {limit}` |
| The daemon refuses a call | `signal {method} {path}: {status}: {the start of its reason}` |
| `join_group`, no such group | `no group {id} on this account` |
| `join_group`, no allowed member | `nobody on the allowlist is in "{name}", so not joining` |
| `join_group` done | `joined {name}` |
| `send_sticker`, bad sticker | `"{sticker}" is not a sticker: want packId:stickerId, as in a [sticker: …] marker` |
| `send_sticker` done | `sent {timestamp}` |
| `fetch_attachment`, both or neither given | `give an attachment id or a sticker, one of them` |
| `fetch_attachment`, bad id | `"{id}" is not an attachment id` |
| `fetch_attachment` done | `saved {path} ({n} bytes)` or `saved {path} ({content type}, {n} bytes)` for a sticker |
| `add_sticker_pack`, not a pack | `not a sticker pack: want https://signal.art/addstickers/#pack_id=<32 hex>&pack_key=<64 hex>, or the two apart` |
| `add_sticker_pack` done | `added {pack id}` |
| `upload_sticker_pack` with no shared folder | `share_dir is not set in [modules.signal]: uploading a pack needs a folder the signal-cli daemon can read too` |
| `upload_sticker_pack` done | `uploaded "{title}", {n} stickers: {link}` then on a new line `(installed on this account too)` or `(not installed on this account: {reason})` |
| `set_profile`, no name | `name is required: the wrapper always sets one` |
| `set_profile`, name or about too long | `name is {n} characters; Signal shows at most 26` and `about is {n} characters; Signal shows at most 140` |
| `set_profile` done | `updated name`, with `, about` and `, avatar` added for each that was set |
| `list_sticker_packs` with none | `(no sticker packs)` |
| A secret asked for anywhere but a direct message | `"{chat id}" is not a signal DM; a secret is asked for in private only` |
| A secret asked of someone who is not on the allowlist | `{id} is not on the allowlist` |
| A secret asked of someone who is already being asked | `{id} is already being asked for a secret` |

`list_sticker_packs` lists each pack like this. The link line appears when the
daemon knows the link, and `(not installed)` when the pack is held but not
installed.

```
{pack id}  {title} by {author}  (not installed)
  link: {link}
  {pack id}:{sticker number} {emoji}
```

A pack with no title reads `(untitled)`, one with no author `?`, and one whose
stickers the daemon has not fetched has the line `  (stickers not fetched
yet)`.

Refusals from checking a pack folder name the file and the rule it broke, for
example `{file} is not PNG, APNG or WebP`, `{file} is {n} bytes, over Signal's
307200`, `{file} is a symlink; a pack holds its files itself`, `manifest.json
has no title`, `{n} stickers, over Signal's 200`.

### Signal markers in text

| What | Text |
|---|---|
| A mention of the agent | `@you` |
| A mention of anyone else | `@{name, number or account id}` |
| A quoted file with no words | `(attachment)` |
| A sticker in history: after a received message's text, or alone for one the agent sent. The channel reports it as a mark apart from the text, and the core writes the marker, unquoted | `[sticker: {pack id}:{sticker number}]` |

## The door

### Door refusals and errors

Returned to a client program as the plain-text body of a refusal.

| Status | Text |
|---|---|
| 403 | `the door opens from this machine only` |
| 401 | `bad or missing X-Inject-Token` |
| 429 | `too many messages; one a second after a burst` |
| 413 | `body over 65536 bytes` |
| 400 | `body is not JSON: {reason}` |
| 400 | `reply_url is not accepted: a reply goes to the URL for the source in [modules.door.replies]` |
| 400 | `text is empty` |
| 503 | `the core did not take the message` |

Returned to the agent:

| When | Text |
|---|---|
| A chat id that is not the door's | `"{chat id}" is not a door chat` |
| A source with no reply address | `the door is one-way for "{source}": [modules.door.replies] has no entry for it` |
| A reply with a file | `the door carries text only; send the words without the file` |
| A reply with no text | `nothing to send` |
| The client refused the reply | `reply to {source}: {status}: {the start of its answer}` |
| An edit | `a message through the door cannot be edited once sent` |

The mark for an unknown sender is the word `unlisted` after the sender, with
one space between. A request that names nobody has the sender `?`. A request
that names no source has the source `local`.

## The specialists

### The specialist brief

Written into a specialist's working directory as its instructions file
(`CLAUDE.md`) when it starts and that directory has none, and written again
when the file there is still the one the harness wrote and the brief has
changed. See [starting](specialists.md#starting). It is the only standing
instruction a specialist has besides its boot. It is given whole in
[the specialist brief](specialist-brief.md).

Three placeholders are replaced before writing, everywhere they occur:
`{{name}}` with the specialist's name, `{{role}}` with the id of its role
record, and `{{wake}}` with a sentence on the regular wake. Nothing else is
filled in. The ids, names and dates in the examples are sample values and
stay as they are.

The sentence for `{{wake}}` when the specialist has a regular-wake
interval, its own or `[modules.specialists] wake_every`. `{interval}` is
the interval in whole hours, minutes and seconds, leaving out a part that
is zero, such as `30 minutes`, `1 hour` and `1 hour 30 minutes`:

```
While a task or a goal is open and you have gone quiet, you are woken every {interval} to carry on.
```

When its regular wake is off:

```
Regular wakes are off for you: nothing wakes you to carry on with a task or a goal, only a wait of your own falling due or a new message.
```

### Blocks pasted into a specialist

What a specialist reads when the primary or a peer speaks to it. Each block
is one header line, a new line, then the text. Any line of the text whose
first character after leading spaces is `[` or `<` has `> ` put in front of
the whole line, so text cannot pass for a header, a system line or a memory
block. Line endings are made uniform first.

`{wait id}` is the id of the task's wait, so the task id reads
`t-17`. `{n}` is the next number of the message counter, so a message id
reads `c-1843`. `{time}` is the due as an RFC 3339 time. `{sent}` is when
the message was sent, in the same form, in UTC; a task pasted again keeps
the time it was first given. `{from}` is the
sending specialist's name. `{kind}` is `report` or `ask`.

A task from the primary:

```
[primary | chat_id=primary | kind=task | task=t-{wait id} | due={time} | message_id=c-{n} | at={sent}]
{the task text}
```

A task pasted again after the specialist was started with it still open:

```
[primary | chat_id=primary | kind=task | task=t-{wait id} | due={time} | message_id=c-{n} | at={sent} | again=pasted again after a restart; your earlier session had it]
{the task text}
```

A task pasted again after a clear:

```
[primary | chat_id=primary | kind=task | task=t-{wait id} | due={time} | message_id=c-{n} | at={sent} | again=pasted again after a clear; you had it before the window was cleared]
{the task text}
```

A reply from the primary. When the reply carries files, the text is
followed by a line `files:` and then one path on each line (the address it
was fetched from when there is no local path):

```
[primary | chat_id=primary | kind=reply | message_id=c-{n} | at={sent}]
{the reply text}
files:
{path}
{path}
```

A task the primary has withdrawn. The text is the primary's note. With no
note it is the sentence shown:

```
[primary | chat_id=primary | kind=withdrawn | task=t-{wait id} | message_id=c-{n} | at={sent}]
this task is withdrawn; stop work on it, there is nothing to answer
```

A task the specialist answered done from an earlier window, pasted into a
window that still shows the task. The header is the same, and the text is:

```
you answered this task done from an earlier window, and that answer was taken; it is finished: stop work on it, there is nothing to answer
```

A message from another specialist:

```
[specialists {from} | chat_id=specialists:{from} | from={from} | kind={kind} | message_id=c-{n} | at={sent}]
{the text}
```

### System lines pasted into a specialist

The harness's own lines to a specialist. Each is one line. The boot block
that follows the first one is [the boot block](#boot-block).

After a start or a clear, in front of the boot block. `{why}` is one of
`specialist started`, `specialist started | a heartbeat is due`,
`context cleared by the primary`, or
`context auto-cleared | the window reached {N}k tokens`. `{time}` is the
current time in UTC, RFC 3339:

```
[system | {why} | {time}]
```

A wake for anything except a regular wake. `{id}` is the wake's id,
`{sent}` is when the module handed it over, in UTC, RFC 3339, as on every
other specialist header, and `{why}` is the wake's reason with line breaks
and `]` turned into spaces and runs of spaces closed up:

```
[system | heartbeat | {id} | at={sent} | {why} | look, act if it needs it, then wake_done]
```

A regular wake. `{why}` is [the regular wake reason](#the-regular-wake-reason):

```
[system | heartbeat | {id} | at={sent} | {why} | carry on: do the next step, or say in the note what it waits on, then wake_done]
```

The nudge. `{who}` is `primary` or the name of the peer whose ask is
oldest, with `|`, `[`, `]`, `=` and control characters turned into spaces
and cut to 80 characters:

```
[system | an ask from {who} is waiting | say where you are, in one line, then carry on]
```

The auto-clear warning. `{N}` is the window size and `{M}` the line that
applied, which is the setting or [the floor's](message-path.md#the-floor),
both in whole thousands of tokens, rounded down:

```
[system | auto-clear | the window is {N}k tokens, past the {M}k line; write anything in flight that the next window needs as the hand-off note (remember, id handoff:specialists/{name}, kind handoff; it replaces the last one, so write it even to say nothing is in flight), then answer with nothing]
```

The idle-stop line:

```
[system | idle stop | write anything in flight that the next window needs as the hand-off note (remember, id handoff:specialists/{name}, kind handoff; it replaces the last one, so write it even to say nothing is in flight), then answer with nothing]
```

The hold notices. `{N}` is the fullest usage window as a whole percentage.
`{name}` is the specialist whose error raised the hold:

```
[system | held | the account is at {N}% of its window; wait]
[system | held | {name} hit the account's usage limit; wait]
[system | held | your login hit its usage limit; wait]
[system | held | the primary paused you; wait]
```

### The regular wake reason

The reason given to the pulse for a regular wake, which the specialist then
reads inside the heartbeat line above.

```
regular wake, quiet {N} min: {parts}
```

`{N}` is whole minutes since the specialist last did or was given anything.
`{parts}` are joined with `; ` and are, in this order:

1. When it has open tasks: `{n} open task ({ids})` for one, or
   `{n} open tasks ({ids})` for more, with the ids joined by `, `.
2. When a goal is live under its role: `a goal under your role`.
3. When neither of the above applies: `nothing is open, so look over what you watch`.
4. When it has stuck tasks: `{ids} stuck and waiting on the primary`.

Examples:

```
regular wake, quiet 30 min: 1 open task (t-1)
regular wake, quiet 62 min: a goal under your role; t-1 stuck and waiting on the primary
regular wake, quiet 31 min: nothing is open, so look over what you watch
```

### A specialist message as the primary reads it

The core builds the header, as it does for every channel. `{name}` is the
specialist and `{n}` the message counter:

```
[specialists {name} | chat_id=specialists:{name} | from={name} | message_id=c-{n} | addressed=yes]
{prefix}{the text}
```

`{prefix}` says the kind. `{id}` is the task id:

| Kind | Prefix |
|---|---|
| report | none |
| ask | `(ask) ` |
| done | `(done, task {id}) ` |
| stuck | `(stuck, task {id}) ` |

Example:

```
[specialists ci | chat_id=specialists:ci | from=ci | message_id=c-1842 | addressed=yes]
(done, task t-17) the build ran late because it and the export share 03:00; moved the export to 05:00
```

### Lines about specialists pasted into the primary

Each is pasted into the primary as one line of this form. Line breaks and
`]` in the text become spaces and runs of spaces are closed up:

```
[system | specialists | {text}]
```

The texts. `{name}` is a specialist, `{N}` a whole percentage, `{n}` a
count, `{X}` the resume level (`hold_at` less the release margin):

| When | Text |
|---|---|
| The account hold is raised by usage | `the account is at {N}% of its window; {n} specialist(s) held until it is under {X}%` |
| The account hold is raised by a usage-limit error | `{name} hit the account's usage limit; {n} specialist(s) held until it is under {X}%` |
| The account hold lifts | `the account is at {N}%; {n} specialist(s) resumed` |
| A specialist on its own login hits its limit | `{name} hit its own login's usage limit and is held for 10m0s` |
| Idle stop, `{duration}` being the idle time | `{name} stopped idle after {duration}; specialists_task starts it again` |
| The CLI exited, `{code}` being its exit code | `{name} exited (code {code}); the driver is starting it again` |
| An exit burst | `{name} exited 3 times in 10m0s and was stopped; its last lines are in the log` |
| A stall | `{name} stalled: a paste has had no answer for a while` |
| The login is dead | `{name} needs a login and was stopped; tell the operator, who has to log it in, then specialists_task starts it again` |
| A turn open for the report time, `{from}` being who opened it and `{age}` its age to the minute | `{name} has not answered {from}'s ask in {age}` |
| A second ignored wake in a row | `{name} ignored {n} wakes in a row; its waits are not being watched` |
| A wake given up, `{id}` being the wake and `{error}` the last failure | `{name} could not be given wake {id} after 3 tries ({error}); it is marked delivered` |
| The boot failed after a clear | `{name} was cleared but its boot could not be pasted ({error}); it was stopped, and specialists_task starts it fresh` |
| The boot failed after the CLI came back from an exit with no conversation to carry on | `{name} came back from an exit with an empty window and its boot could not be pasted ({error}); it was stopped, and specialists_task starts it fresh` |
| A session with the specialist's name is running and is not the harness's own, once for each specialist until it has started | `{name} cannot be started: a tmux session named harness-{name} is running that this harness did not start; tell the operator, who has to end it` |

Durations in these lines (`10m0s`, the idle time, the age) are printed in
the form hours, minutes, seconds with unit letters, such as `2h0m0s` and
`21m0s`. Any form a reader cannot mistake will do. The `3 times in 10m0s`
is the exit burst and the `held for 10m0s` is the limit hold minimum, both
from the part's Numbers table.

### Specialist tool descriptions

The description and argument texts the model reads for each tool, as the
tool bus lists them. The first seven are shown to the primary only, the last
two to specialists only. They name the terminal multiplexer and the default
wake interval, so a rebuild on another session driver or with another
default should reword those two places and nothing else. The `<name>` in
these texts is written as shown, and nothing in them is filled in.

`specialists_add`

```
Add a specialist to the roster. Writes its role record (identity:specialists/<name>) from brief when the record does not exist. Nothing is started; specialists_task starts it with work. While it has a task or a goal open it is woken every wake_every to carry on, so a task may be something it works at for days.
```

| Argument | Text |
|---|---|
| `name` | `the specialist's name, [a-z][a-z0-9-]{1,31}; it becomes its tmux session, directory and record id` |
| `role` | `the id of its role record; default identity:specialists/<name>` |
| `brief` | `the role record's text when it does not exist yet: what the specialist is expert in, what it is for, how it works, what it may not do` |
| `model` | ``the model it starts on; default the module's `model`, else the primary's own`` |
| `dir` | `where it runs and reads its CLAUDE.md; default the module's state dir/<name>/work` |
| `always` | `keep it running when idle, and wake it regularly even with no task or goal open (for a specialist that watches something)` |
| `wake_every` | ``how long it may sit quiet with a task or goal open before it is woken to carry on: a duration like 20m, at least 5m, or 0s for never; default the module's `wake_every` (30m)`` |

`specialists_task`

```
Give a specialist a piece of work. Starts it if stopped, pastes the task with an id, and holds a wait on the specialist until it answers done or you withdraw it; due is when your heartbeat tells you it is overdue. Returns the task id.
```

| Argument | Text |
|---|---|
| `name` | `the specialist` |
| `text` | `the task; say what done looks like` |
| `due` | `RFC 3339 or a duration like 2h; default 24h` |

`specialists_cancel`

```
Withdraw one task from a specialist without retiring it. Closes the task's wait and tells the specialist to stop work on it; a task it never saw is simply taken back. Returns the task id.
```

| Argument | Text |
|---|---|
| `name` | `the specialist` |
| `task` | `the task id (t-N)` |
| `note` | `one line on why, passed to the specialist` |

`specialists_retire`

```
Stop a specialist and take it off the roster. Its records stay; its role record is marked retired. Its open tasks are expired.
```

| Argument | Text |
|---|---|
| `name` | `the specialist` |
| `note` | `one line on why, kept on the role record` |

`specialists_list`

```
The specialists: each specialist's state, model, window, open tasks and asks, one per line.
```

`specialists_clear`

```
Clear a specialist's window now; it boots again from its role record.
```

| Argument | Text |
|---|---|
| `name` | `the specialist` |

`specialists_hold`

```
Pause one specialist by hand (on=true): it is told, and tasks, replies and wakes for it queue until on=false.
```

| Argument | Text |
|---|---|
| `name` | `the specialist` |
| `on` | `true to hold, false to resume` |

`specialists_tell`

```
The only way your words leave you. to is primary or a specialist's name. kind is report (default), ask (you want an answer), done or stuck (a task, with its id; to the primary only). One line.
```

| Argument | Text |
|---|---|
| `to` | `primary, or a running specialist's name` |
| `text` | `what to say, in one line` |
| `kind` | see below |
| `task` | `the task id (t-N) for done and stuck` |

The text for `kind`:

```
report | ask | done | stuck
```

`specialists_wait`

```
Hold a wait on your own heartbeat: you are woken when due passes. Returns its id.
```

| Argument | Text |
|---|---|
| `what` | `what you are waiting for` |
| `due` | `RFC 3339 or a duration like 2h` |
| `waiting_on` | `who or what it waits on, when there is one` |

## Host checks

### Check wording

A dirty check's reason reaches the agent inside
[a wake's reason](#pulse-wake-reasons). Its state is part of the wake key, so
changing a state makes an old fault look new once.

The state of a check that could not look:

```
broken
```

Its reason. `{what went wrong}` is the failure:

```
the check itself failed: {what went wrong}
```

The states of the file age kind:

```
stale
missing
```

The reason of a check cut short by the harness stopping:

```
not finished: harness is stopping
```
