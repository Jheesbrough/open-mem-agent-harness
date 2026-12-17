# Interfaces

Part of the [harness specification](../SPEC.md#interfaces).

Every way into or out of the system, grouped by kind. Each group has its
table first and the detail a rebuild needs under it.

The Format column says `Free` when both ends belong to the project, so the
layout is the rebuilder's choice and what is given here is what it must hold.
It says `Fixed, owned by` and a name when another program, or data that
already exists, depends on the format. A fixed format is given exactly, here
or in the part file linked.

Wording that a model reads (tool descriptions, tool answers, pasted lines) is
in [exact text](exact-text.md) and is not repeated here.

## Commands

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| The command's subcommands `run`, `doctor`, `status`, `import`, `report`, `replay`, `login` and `version` | Anyone who can run programs as the harness's user | The operating system's permissions on the configuration file, the state directory and the secret files | Free |
| The `statusline` subcommand | The CLI, which runs it on every redraw of its status line | None. It runs as the same user | Input: fixed, owned by the CLI. The printed line is free |
| The `mcp` subcommand | The CLI, which starts it as its one tool server | The tool bus socket's permissions | Fixed, owned by the Model Context Protocol. The revision, the transport and what the bridge must answer are under [mcp](command-line.md#mcp) |
| Report and results printout, the `report` subcommand | The operator, through the command | As the command's other subcommands | Free |
| Environment variables | Whoever starts the process | None | Free for the three the harness names. The others are fixed, owned by the library or service that reads them |
| The console | Whoever is at the terminal the command runs on | None. That person is the operator | Free |
| Log lines | Whoever holds the process's standard error | Not applicable | Free |

### Subcommands and flags

The behaviour of each subcommand is in [the command](command-line.md).

| Subcommand | Flags and arguments | What it does |
|---|---|---|
| `run` | `-config` | Runs the harness. It is the default when no subcommand is given |
| `doctor` | `-config`, `-skip-model`, `-offline` | Reports what would run and what is missing. Fails when any finding is a failure |
| `status` | `-config` | Prints the running harness's status, asked for over the tool bus socket |
| `import` | `-config`, then exactly one file | Loads records from [the import file](command-line.md#the-import-file) into the store |
| `report` | `-config` | Prints the pulse's switch-off report and the consolidator's latest sweep and fold results, read from the store |
| `replay` | `-config`, `-last`, `-offer-above`, `-grades`, `-pool`, `-pool-offers`, `-sample`, `-seed`, `-gate-only`, then at most one store file | Holds this build against [a store's tape](command-line.md#replay), on a snapshot. Writes nothing to the store. [The pool file](command-line.md#the-pool-and-the-grades) is the one format it reads and writes |
| `login` | `-save` or `-restore`, both optional | Runs a login on the terminal and files the credential. `-save` only files it. `-restore` only puts the filed one back |
| `statusline` | `-state`, optional. The CLI's JSON on standard input | Writes the session file and prints the status line |
| `mcp` | `-socket`, required | Bridges the CLI's tool calls to the tool bus |
| `version` | none | Prints the command's name and version |

| Flag | Meaning |
|---|---|
| `-config` | Path of the configuration file. Without it, the `HARNESS_CONFIG` variable, and without that, `harness.toml` in the current directory |
| `-skip-model` | `doctor` does not fetch or load the embedding model |
| `-offline` | `doctor` does not ask the judge and the writer a question |
| `-save`, `-restore` | The two short forms of `login` |
| `-state` | The state directory the statusline hook writes to, when the environment does not name it |
| `-socket` | The tool bus socket the bridge connects to |

`-config`, `-skip-model` and `-offline` may be written before the subcommand.
For `run`, `doctor`, `status`, `import` and `report` they may also follow it. For
`login`, `-config` must come before the word `login`. A failure prints one
line to standard error and exits with status 1. Success exits with 0.

The environment variables are listed with the settings, under
[environment variables](configuration.md#environment-variables).

### Report and results printout

The `report` subcommand prints
[the pulse's switch-off report](pulse.md#the-switch-off-report) and the
consolidator's latest [sweep and fold results](consolidator.md#the-result),
read from the store. What it holds is under
[report](command-line.md#report). The wording of its lines is free.

### The console and the log

The console channel reads lines from standard input and writes to standard
output. See [the console channel](channels.md#the-console-channel). What it
prints is free. The refusal of a send to any other chat id is in
[console refusal](exact-text.md#console-refusal).

Log lines go to standard error, as plain text or as one JSON object for each
line, chosen by `[log] format`. No program reads them, so their fields are
free. A credential never appears in one.

## Tools the agent has

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| The tool server `harness` | The agent in a session whose CLI started the bridge | By the caller's identity and each tool's scope. The identity is set by whoever launched the session and is not verified | Fixed, owned by the Model Context Protocol, for the framing. See [mcp](command-line.md#mcp). Tool names, arguments and answers are free |
| The core's tools `reply`, `skip`, `edit`, `react` and `history` | The primary | Tool bus scope | Free |
| The core's tools `conscience` and `status` | The primary and every specialist | Tool bus scope | Free |
| The core's tool `request_secret` | The primary | Tool bus scope. The chat named must belong to a channel that can ask for a secret | Free |
| Memory's tools `recall`, `remember`, `open`, `revive` and `wake_done` | The primary and every specialist, when a store is attached | Tool bus scope | Free |
| Memory's tools `proposals`, `accept_proposal` and `drop_proposal` | The primary, when a store is attached | Tool bus scope. A specialist is told there is no such tool | Free |
| The Discord channel's tools, named `discord_` and the tool | The primary, when the channel is on | Tool bus scope, then the channel's access rules for the chat named | Free |
| The Signal channel's tools, named `signal_` and the tool | The primary, when the channel is on | Tool bus scope, then the allowlist and the group check | Free |
| The specialists' tools for the primary: `specialists_add`, `specialists_task`, `specialists_cancel`, `specialists_retire`, `specialists_list`, `specialists_clear` and `specialists_hold` | The primary, when the specialists are on | Tool bus scope | Free |
| The specialists' tools for a specialist: `specialists_tell` and `specialists_wait` | A running specialist | Tool bus scope, then the tool checks again that the caller is on the roster and running | Free |
| The `specialists` channel, chat `specialists:<name>` | The primary, through `reply`, `skip` and `history` | The chat must name a specialist on the roster. A reply needs it running | Free |

### How a tool is called

Every tool takes a JSON object of arguments and answers with text, or with a
tool error and its text. Scopes, the bridge and what happens to a call for a
tool the caller may not see are in [the tool bus](tool-bus.md).

Tool names and argument names are free. They are also written into the
descriptions the agent reads, the specialist brief and the agent's own
instructions, so a rebuild that renames one changes those texts with it. The
descriptions are in
[core tool descriptions](exact-text.md#core-tool-descriptions),
[memory tool descriptions](exact-text.md#memory-tool-descriptions),
[Discord tool descriptions](exact-text.md#discord-tool-descriptions),
[Signal tool descriptions](exact-text.md#signal-tool-descriptions),
[specialist tool descriptions](exact-text.md#specialist-tool-descriptions)
and
[the secret request tool description](exact-text.md#secret-request-tool-description).

`chat_id` is always a chat id from a message header. Its forms are under
[chat ids by channel](#chat-ids-by-channel).

### The core's tools

The wording of the answers is in
[core tool answers](exact-text.md#core-tool-answers), and the note a review
adds to an answer is [the verdict note](exact-text.md#verdict-note).

#### `reply`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `chat_id` | text | yes | Where to send |
| `text` | text | no | What to say. May be empty when there are attachments |
| `reply_to` | text | no | Message id to reply to |
| `ping` | true or false | no | With `reply_to`, also notify that message's author. Ignored without `reply_to` |
| `attachments` | list of text | no | Local file paths, absolute or relative to the agent's working directory |
| `sources` | text | no | What the agent read or ran to back the text, and what it showed. Never sent. Held against [the tool record](message-path.md#the-tool-record) |

Answers that it was sent, with the ids the channel returned, then the verdict
note when the review had something to say. A retry of the same call answers
that the reply already went and is not sent again.

Errors: no channel for the chat id, a file refused by
[the upload check](channels.md#the-upload-check), empty text with no file, a
stop from the conscience, and the channel's own send error. The steps are in
[the reply tool](message-path.md#the-reply-tool).

#### `skip`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `chat_id` | text | yes | The chat whose turn to close |
| `reason` | text | no | Why, in a few words, for the log |

Answers that the turn was skipped. Nothing is sent.

#### `edit`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `chat_id` | text | yes | The chat |
| `message_id` | text | yes | A message the agent sent |
| `text` | text | yes | The new text. Blank is an error |
| `sources` | text | no | As for `reply` |

Answers that it was edited, then the verdict note. Errors: a stop from the
conscience, and the channel's own error.

#### `react`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `chat_id` | text | yes | The chat |
| `message_id` | text | yes | The message to react to |
| `emoji` | text | yes | One emoji |

Answers that the reaction was made. A reaction closes the chat's turn when
the message reacted to is the open one.

#### `history`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `chat_id` | text | yes | The chat |
| `n` | whole number | no | How many. 20 when absent or not positive |
| `before` | text | no | A message id to read back from |

Answers one line for each message, newest last, with its time, id, author
and text, then the channel's marks for what the text would hide, each in
brackets. With none, a line that says so.

#### `conscience`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `draft` | text | yes | The text that would be sent. Blank is an error |
| `chat_id` | text | no | The chat it is for, so the review sees the conversation |
| `sources` | text | no | As for `reply` |

Sends nothing and leaves the turn open. Answers a JSON object with two
members:

| Member | Value |
|---|---|
| `verdict` | `clear`, `check`, `stop` or `unchecked` |
| `objections` | A list, empty when there are none. Each has `how`, `guideline`, `says` and `serious`. When they apply it also has `matched`, `probability`, `score`, `source`, `record` (with `id`, `title` and `written`), `claim` and `claims` |

What the verdicts and the objection fields mean is in
[the conscience](conscience.md#objections).

#### `status`

No arguments. Answers a JSON object:

| Field | Present | Meaning |
|---|---|---|
| `agent` | always | The agent's name |
| `session` | always | The session driver's name |
| `model` | with a session | The model id in use |
| `window_tokens` | with a session | The context size after the last entry |
| `busy` | with a session | Whether the session is working |
| `channels` | always | Each enabled channel's own status, by channel name |
| `health` | always | The model-health state. See [status](command-line.md#status) |
| `open_turns` | always | Chat ids with an open turn, sorted |
| `typing` | always | Chat ids with a typing indicator up, sorted |

The operator's status command and the command's `status` subcommand print
the same object.

A specialist that calls `status` gets a scoped object in its place: its own
model, its own window size and its open asks, which the module that runs it
supplies, and whether the primary is busy. It holds nothing about the
primary's model or window, the channels, the other specialists, or the chats
with an open turn or an indicator up. See
[the tools on the bus](tool-bus.md#the-tools-on-the-bus).

| Field | Present | Meaning |
|---|---|---|
| `model` | when the module knows the caller and its model | The specialist's own model id |
| `window_tokens` | when the module knows the caller | The specialist's own context size, 0 with no session |
| `open_asks` | when the module knows the caller | Its tasks and asks not yet answered |
| `primary_busy` | always | Whether the primary's session is working. False when the primary runs no session or cannot say |

#### `request_secret`

All three arguments are required.

| Argument | Meaning |
|---|---|
| `chat_id` | The chat the request is made in. The channel decides where the form is really posted |
| `name` | The file name the value is written under in `[session] secrets_dir`. Lowercase letters, digits, dot, dash and underscore, starting with a letter or digit, 61 characters at most. Never a path |
| `reason` | One line saying what the secret is for. The operator reads it on the form |

Answers as soon as the form is posted, with one sentence saying where it was
posted and the path the value will be written to. It does not wait for the
operator, and the value is never returned.

Errors: a refused name, a channel that cannot ask for a secret, a request
already open for the same name, and a request that could not be posted. The
steps are in
[the secret request tool](login-and-model-health.md#the-secret-request-tool)
and the answers in
[secret request answers](exact-text.md#secret-request-answers).

### Memory's tools

These exist only when a store is attached. What each does is in
[the memory tools](recall.md#the-memory-tools). The wording of the answers is
in [memory tool answers](exact-text.md#memory-tool-answers) and the refusals
of a write in [store refusals](exact-text.md#store-refusals).

#### `recall`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `query` | text | yes | The words to search for |
| `branch` | text | no | `main`, `rules` or `context`, in any letter case. Empty searches `main` and `rules` |
| `kinds` | list of text | no | Keep only records of these kinds |
| `k` | whole number | no | How many hits. 8 when absent or not positive |
| `budget_tokens` | whole number | no | Return as much as fits in this many tokens, best first |

Answers the hits, best first. Each has a header line (id, kind, date,
distance, title), [the passage](recall.md#the-passage) of its body for the
words, at most 2,000 characters, with a line saying how much was shown and
that `open` reads the rest when the passage is not the whole body, the
source when it has one, and its parent's card (id, kind, title, size in tokens, or that it is missing) when
it has a parent. With no
hits, a line that says so. When the words could not be embedded, the hits
found by the words alone and a last line carrying
[the words-only search note](exact-text.md#words-only-search-note).

Errors: no words, a branch that does not exist, and any other store error.

#### `remember`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `id` | text | yes | The record's id. An existing id corrects that record, and the correction keeps what it leaves out |
| `body` | text | yes | At most 8,000 characters. Required in a correction too, and it replaces the stored body: there is no write that changes the other fields alone |
| `kind` | text | no | Left out means `memory` under a new id. Under an existing id it keeps the stored kind |
| `title` | text | no | One line. Left out or empty keeps the stored value under an existing id |
| `parent` | text | no | Id of the record this belongs under. Left out or empty keeps the stored value under an existing id |
| `source` | text | no | A link to where it happened. Left out or empty keeps the stored value under an existing id |
| `superseded_by` | text | no | Id of the record that replaces this one |
| `meta` | object of text values | no | Anything else, such as `{"boot": "true"}`. A value that reads as JSON true, false, a number, a list or an object is stored as that value. A number that would not read back as the same text stays text. Under an existing id the fields given are merged over the stored ones key by key, a key given as `null` is removed, and a key not given is kept. Under a new id a key given as `null` is not stored. The full table is under [remember](recall.md#remember) |

Answers that the record was written or updated, with its id, and a second
line naming a nearby record when the store gives
[a write hint](store.md#the-write-hint). A body of 6,000 characters or more
adds a last line saying the record is nearly full. The steps, and what a
correction keeps, are under [remember](recall.md#remember).

Errors: a body over the limit, an empty id or a blank body, a parent that
loops or is too deep, a stored record that is
newer, and a stored record that is superseded.

#### `open`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `id` | text | yes | The record's id |
| `up` | whole number | no | How many parents to include. None when absent or below zero. Capped at 4 |

Answers the record and its parents, nearest first. Each has a header line
(id, kind, date, parent) and its whole body. An id that names nothing answers
with nothing.

#### `revive`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `id` | text | yes | The superseded record's id |

Answers that it was revived, with the id. Error: an id that names nothing.

#### `wake_done`

| Argument | Type | Required | Meaning |
|---|---|---|---|
| `id` | text | yes | The wake id from the heartbeat line |
| `outcome` | text | yes | `acted` or `nothing` |
| `note` | text | no | One line |

Answers that it was noted. Errors: a store with no pulse, any other outcome,
and an id that names no wake. See [delivery and outcomes](pulse.md#delivery-and-outcomes).

#### `proposals`, `accept_proposal` and `drop_proposal`

| Tool | Arguments | Answers |
|---|---|---|
| `proposals` | none | Up to 50 pending proposals, oldest first, each with its number, kind, suggested id and body, and its reason on a line of its own when it has one. With none, a line that says so. With no instinct, a line that says that |
| `accept_proposal` | `id` (required), the proposal's number. `new_id` (the id to write it under), `kind`, `title` and `body`, all text and none required. Each left out keeps the proposal's own | As `remember` answers |
| `drop_proposal` | `id` (required), the proposal's number. `why` (text, not required), the reason, kept with the proposal | That it was dropped |

Errors for the last two: a number that is not one, no such proposal, and one
already decided. `accept_proposal` also gives every refusal of a write. What
accepting does is in [proposals](store.md#proposals).

### The Discord channel's tools

Each name below has `discord_` in front of it on the bus. `chat_id` is a
Discord chat id. A star marks a required argument. Every result that is an
object is returned as JSON text. What each tool does and its rules are in
[extra tools](discord.md#extra-tools), and its errors in
[Discord tool errors and notes](exact-text.md#discord-tool-errors-and-notes).

| Tool | Arguments | Result |
|---|---|---|
| `upload_file` | `chat_id`*, `path`*, `caption`, `filename`, `description`, `spoiler` (true or false) | `message_id`, `filename`, `size`, and `url` when Discord returned one |
| `list_channels` | `guild` | An object keyed by guild id. Each value has `guild_id`, `name` and `channels`, a list sorted by name of `chat_id`, `name`, `type` and, where there is one, `parent`. Only channels the agent may act in, and the threads under them, are listed |
| `pin` | `chat_id`*, `message_id`* | A line saying it was pinned |
| `unpin` | `chat_id`*, `message_id`* | A line saying it was unpinned |
| `fetch_message` | `chat_id`*, `message_id`* | A message object, below |
| `delete_message` | `chat_id`*, `message_id`*, `force` (true or false) | `deleted` (true), `message_id`, `chat_id`, `pinned`, `attachments` (a count), `excerpt` (the first 140 characters), `author_id`, `mine` |
| `list_pins` | `chat_id`* | `pins`, a list of message objects, and `has_more` |
| `send_dm` | `user_id`*, `text`* | `chat_id` of the direct message and `message_ids` |
| `create_thread` | `chat_id`* (the parent), `name`*, `message_id` | `chat_id` of the thread, `name`, `parent` |
| `create_channel` | `name`*, `guild`, `topic`, `kind` (`text` or `category`), `category`, `private` (true or false) | `chat_id`, `name`, `kind`, `guild_id`, and for a text channel a `note` |
| `fetch_attachment` | `url`*, `filename`. The link must be to a file posted in a channel the agent may act in, or to [a forwarded file](discord.md#fetching-a-forwarded-file) the agent has been shown | `path` and `size` |

A channel's `type` is one of `text`, `dm`, `voice`, `group`, `category`,
`announcements`, `thread`, `forum` and `stage`, or the word `type` followed by
Discord's number for a kind not listed.

A message object has `message_id`, `chat_id`, `content`, `timestamp`,
`pinned` and `author` (`id`, `name`, `bot`). It has `edited_timestamp` when
edited and `reply_to` when it is a reply. When the message has them it has
`attachments` (each `filename`, `url`, `content_type`, `size`, and `alt` when
given), `stickers` (each `name`, and `description` when known) and
`forwarded` (each `content`, with `attachments` and `stickers` in the same
form).

`upload_file` and `send_dm` speak to a person, so the core reviews the
caption or text first, and adds a `sources` argument to each, as `reply`
has. The core reads it and passes the call on whole, so the channel's own
handler has to ignore an argument it does not know. `upload_file` closes the turn for its chat. `send_dm`
closes none, because it names no chat. See
[tools that speak](message-path.md#tools-that-speak).

### The Signal channel's tools

Each name below has `signal_` in front of it on the bus. A star marks a
required argument. What each tool does is in
[extra tools](signal.md#extra-tools), and its answers in
[Signal tool results and errors](exact-text.md#signal-tool-results-and-errors).

| Tool | Arguments | Result |
|---|---|---|
| `list_groups` | none | A JSON list of `name`, `id` (the internal id), `members` (a count), `pending` and `has_allowed_member` |
| `join_group` | `group`* (either form of the id) | A line saying which group was joined |
| `send_sticker` | `chat_id`*, `sticker`* (32 hexadecimal characters, a colon, 1 to 3 digits) | A line with the sent timestamp |
| `list_sticker_packs` | none | A text listing, one block for each pack |
| `fetch_attachment` | `id` or `sticker`, exactly one of them. `name` | A line with the saved path and size |
| `add_sticker_pack` | `link`, or `pack_id` and `pack_key` | A line with the pack id |
| `upload_sticker_pack` | `path`* | A line with the title, the count and the link, and whether it was installed |
| `set_profile` | `name`*, `about`, `avatar` (a path) | A line listing what was updated |

`send_sticker` speaks to a person, and the core closes the turn. It has no
caption to review.

A pack link carries the pack's id and key as `pack_id` and `pack_key`, in the
part after `#` or after `?`. The two written bare and joined by `&` are
accepted too.

### The specialists' tools for the primary

Every tool that names a specialist trims the name once and uses that spelling
throughout. Behaviour is in [the specialists](specialists.md).

#### `specialists_add`

| Argument | Required | Meaning |
|---|---|---|
| `name` | yes | The specialist's name |
| `role` | no | Id of its role record |
| `brief` | when the role record does not exist | The role record's text |
| `model` | no | The model it starts on |
| `dir` | no | Its working directory |
| `always` | no | Keep it running and woken with nothing open |
| `wake_every` | no | Its own regular-wake interval |

Answers with the name, the role record's id and the working directory,
whether the role record was written or made active again, and that nothing
was started.

Refused when the name breaks the name rule or is `primary`, the name is
already on the roster, the name would give its session the primary's
session name, the interval is not a duration or is under the
minimum, the role record does not exist and no brief was given, or the store
or the directory fails. A configured name that was retired may be added
again. See
[declaring a specialist](specialists.md#declaring-a-specialist).

#### `specialists_task`

| Argument | Required | Meaning |
|---|---|---|
| `name` | yes | The specialist |
| `text` | yes | The task |
| `due` | no | An RFC 3339 time, or a duration from now such as `2h`. Either must be still to come: a duration must be positive and a time must be later than now. A time that has passed is refused, and the refusal gives the time now. Taken, it fell due on the next pass, so a wrong year or a local hour written as UTC used up the task's one wake as it was given |

Answers with the task id and the specialist. It adds whether the paste was
queued, because the specialist is held or because earlier queued blocks are
still going in.

Refused when the specialist is not on the roster, the text is empty, there is
no store with a pulse, the due cannot be read or has passed, the limit on running
specialists is reached, the start fails, the wait cannot be opened, or the
paste fails. The refusal at the limit gives the count and names the running
specialists with no unfinished task. See
[giving a task](specialists.md#giving-a-task).

#### `specialists_cancel`

| Argument | Required | Meaning |
|---|---|---|
| `name` | yes | The specialist |
| `task` | yes | The task id |
| `note` | no | One line on why, passed to the specialist |

Closes the task's wait as expired when it is still open, ends the task,
closes the turn it opened, and tells the specialist. A task block still on
the paste queue is taken off and nothing is pasted. A stopped specialist is
not started. Answers with the task id and whether the specialist was told,
the withdrawal was queued, the task had never been seen, or the specialist
is not running and was not started. It adds when the store would not close
the wait.

Refused when the specialist is not on the roster, the task is not one of
its unfinished tasks, or the specialist's done or stuck for it is on its
way to the primary at that moment. Refused too for a task that was answered
done and whose message has not reached the primary; the refusal gives the
message. The answer gives the words of a stuck that had not arrived. See
[withdrawing a task](specialists.md#withdrawing-a-task).

#### `specialists_retire`

| Argument | Required | Meaning |
|---|---|---|
| `name` | yes | The specialist |
| `note` | no | One line on why, kept on the role record |

Answers with the name, the tasks that were expired, any whose wait the store
would not close, a reminder to remove a configured specialist from the
configuration file, and whether the role record could not be marked. It
gives any done or stuck of the specialist's that had not reached the
primary. Failing to mark the record does not fail the call. See
[stopping and retiring](specialists.md#stopping-and-retiring).

#### `specialists_list`

No arguments. Answers one line for each specialist, in name order: the name
and state, then, when there is something to say, the model, the window size
in thousands of tokens, whether it is busy, when it last spoke, its
unfinished tasks (id, age, first line cut short), how many asks are waiting
(its open turns, tasks and peer asks alike),
and since when it has been held. The states are stopped, starting, running,
stopping and held. With an empty roster it says so and points at
`specialists_add`.

#### `specialists_clear`

| Argument | Required | Meaning |
|---|---|---|
| `name` | yes | The specialist |

Answers that it was cleared and which record it is booting from. Its
unfinished tasks are pasted again after the boot. Refused when
the specialist is not running, since a stopped one boots fresh anyway, and
when the boot after the clear cannot be pasted. A held specialist is
cleared and booted all the same, and its tasks land when the hold lifts. See
[context clearing](specialists.md#context-clearing).

#### `specialists_hold`

| Argument | Required | Meaning |
|---|---|---|
| `name` | yes | The specialist |
| `on` | yes | True to hold, false to resume |

A call that leaves `on` out, or sends nothing for it, is refused. It is never
read as false, which would resume the specialist. Refused when the specialist
is not running. Resuming one that was not held by hand says so and changes
nothing. See
[queues and the three holds](specialists.md#queues-and-the-three-holds).

### The specialists' tools for a specialist

#### `specialists_tell`

| Argument | Required | Meaning |
|---|---|---|
| `to` | yes | `primary`, or the name of a running specialist |
| `text` | yes | What to say. One line is asked for and not enforced |
| `kind` | no | `report` (the default), `ask`, `done` or `stuck`, in any letter case |
| `task` | for `done` and `stuck` | The task id |

Answers with who was told and the message id. It adds that the block was
queued when a peer is held. It adds a second line with the conscience's
objection on a `check` verdict, or with the reason when nothing could read
the text. When the call ends before the primary has taken a `done` or
`stuck`, the answer says it is recorded and will be handed over, so there
is nothing to send again.

Refused when:

- the caller is not a specialist, is not on the roster or is not running
- the text is empty, or the kind is not one of the four
- the recipient contains a colon, or is neither `primary` nor shaped like a
  name
- `done` or `stuck` comes with no task id, with a task that is not one of
  the caller's unfinished tasks, which includes one the primary has
  withdrawn, or while an earlier tell for the same task is still in flight.
  A task already answered done is refused with a line that says it is
  finished, while this run still knows it
- the conscience says `stop`
- for a peer, the kind is `done` or `stuck`, peers are off, the recipient is
  the caller, or the recipient is not on the roster or not running

See [reporting back](specialists.md#reporting-back).

#### `specialists_wait`

| Argument | Required | Meaning |
|---|---|---|
| `what` | yes | What it is waiting for |
| `due` | yes | An RFC 3339 time, or a duration from now. Still to come, as for [a task](#specialists_task) |
| `waiting_on` | no | Who or what it waits on |

Opens a wait owned by the caller and answers with its id and the due time.
The pulse treats a second wait of the same owner on the same thing, due close
to the first, as the same wait. Refused when the caller is not a running
specialist, when `what` or `due` is empty or unreadable, when the due has
passed, and when there is no store with a pulse.

#### Shared tools as a specialist sees them

| Tool | What is different for a specialist |
|---|---|
| `remember` | The parent defaults to the specialist's role record, and the record's meta `by` is set to the specialist's name from the caller's identity |
| `wake_done` | The specialists hear the answer and reset that specialist's run of ignored wakes |
| `status` | Shows its own model, window and open asks, and whether the primary is busy |
| `conscience` | The draft is reviewed as the specialist's own words are: with no chat, no voice score and no sources. A `chat_id` and any `sources` given are ignored. See [what a draft carries](conscience.md#what-a-draft-carries) |
| `recall`, `open`, `revive` | Nothing |

### The specialists channel

The primary talks to a specialist with the core's ordinary tools, on the chat
`specialists:<name>`.

- `reply` pastes a reply block into that specialist and returns one message
  id. When the block had to queue, because the specialist is held or
  earlier queued blocks are still going in, the answer says so after the
  id. Files become paths in the text. `reply_to` is ignored, since a
  specialist's session has no threads and the message id in the header is
  what it answers to.
- `history` returns the last messages either way, newest last, and can read
  back from before a given message id.
- `edit`, `react` and the typing indicator are accepted and do nothing.
- A specialist's message is never read as an operator command, whatever its
  text. It reaches the primary as a message.
- The channel's entry in `status` is the roster: the limit, whether peers
  are on, since when the account hold has stood, and for each specialist its
  state, role record id, working directory, whether it is always on, whether
  it came from the configuration, what holds it and since when, how many
  blocks are queued, its wake interval, pending and ignored wakes, when it
  last spoke, open asks, whether it shares the primary's login, its model,
  window size and busy state, and its unfinished tasks with id, age, first
  line, state and due time.

The blocks a specialist is pasted, and the header the primary reads a
specialist's message under, are in
[blocks pasted into a specialist](exact-text.md#blocks-pasted-into-a-specialist)
and
[a specialist message as the primary reads it](exact-text.md#a-specialist-message-as-the-primary-reads-it).

## Operator commands in chat

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| Harness commands, a chat message that starts with `!` and a word | Anyone can type one. Only the operator's are run | The channel's operator mark on the message | Free |
| Slash lines for the CLI, a chat message that starts with `/` or `!/` and a word | The operator. Anyone else's is ordinary text | The channel's operator mark on the message | Fixed, owned by the CLI, for the commands themselves |
| Discord slash commands, buttons and forms | Anyone in a served guild can see them | Only the operator's are acted on, and a slash command only in a room on the allowed list. Anything else gets a private refusal | Fixed, owned by Discord, for the interaction format. The set of commands is free |

### The commands

A command is a whole chat message. Names are matched without regard to
letter case. How a message is read as a command, who may run one and how it
is acknowledged are in
[operator commands](message-path.md#operator-commands). The reactions a
command is acknowledged with are in
[operator command answers](exact-text.md#operator-command-answers). The
wording of an answer in words is free.

| Command | Argument | Effect |
|---|---|---|
| `!quiet <length>` | A number and a unit: `min` or `m` for minutes, `h` for hours, `d` for days. The number may have a fraction and must be above zero. Capped at 14 days | [The pulse](pulse.md#quiet) holds wakes until then |
| `!quiet off` | Also `stop`, `end` or `0` | Wakes resume now |
| `!quiet` | none, or a length that cannot be read | Answers with how to say it |
| `/word …` or `!/word …` | Anything | The line is typed at the CLI as `/word …`, on one line with control characters removed. The leading `!` of the second form is not typed |
| `!clear` | none | The CLI's clear, a short pause, then the boot block again |
| `!compact` | none | The CLI's compact |
| `!model` | none | Answers with the model in use, the model table and the aliases |
| `!model <name>` | One word: a model id from `[session] models`, or one of `default`, `opus`, `sonnet` and `haiku`, with or without the suffix `[1m]`. 2 to 64 characters: a letter or digit, then letters, digits, `.`, `_`, `-`, `[` or `]` | [Changes the model](login-and-model-health.md#changing-the-model), confirms it, undoes it if it does not answer, and keeps it for later launches. One change at a time |
| `!effort <level>` | `low`, `medium`, `high`, `xhigh` or `max` | Sets the CLI's effort and keeps it for later launches |
| `!status` | none | Answers with the same object the `status` tool gives |
| `!auth`, `!reauth`, `!login` | none | Starts [a re-login](login-and-model-health.md#the-re-login) for the session, unless one is running. On a gateway it answers that there is none to renew |

An unknown model name is answered with the three closest ids from the table.
The lines the core types at the CLI are in
[slash commands typed into the CLI](exact-text.md#slash-commands-typed-into-the-cli).

### The Discord slash commands

The Discord channel registers `quiet`, `clear`, `compact`, `model`, `effort`,
`status` and `auth` as slash commands in each guild it serves. One is
accepted only in a room on the allowed list, where the typed line would be
heard. It arrives at the core as a message from the operator in the channel
where it was typed, with the text `!`, the command's name and the option
values. It is addressed,
has no message id and has no attachments. From there it is the typed command
above. See [slash commands](discord.md#slash-commands) and, for the
descriptions and options Discord is given,
[Discord slash commands](exact-text.md#discord-slash-commands).

## Local sockets and HTTP

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| The tool bus socket | Any process running as the same user | The socket file's mode, owner only. The caller identity is whatever the request says | Free |
| The door, `POST /inject` on a loopback port | Programs on the same machine | A loopback address, then the shared token in the `X-Inject-Token` header, then a rate limit | Fixed, owned by this project. Client programs are written against it |
| The door's reply post | The door, outbound to the address configured for a source | The client checks the same token | Fixed, owned by this project, as above |

### The tool bus socket

A Unix socket in the state directory, readable and writable by its owner
only, with a lock file beside it. Binding, limits on a request and stopping
are in [the socket](tool-bus.md#the-socket). The wire format is free, since
both ends are the harness. Today it is HTTP over the socket:

| Request | Body | Answer |
|---|---|---|
| `GET /tools` | none | A JSON list of the tools the caller may see, sorted by name. Each has `name`, `description` and `inputSchema` |
| `POST /call` | JSON with `name` and `arguments` | JSON with `text`, and `isError` set to true for a tool error |

The caller identity travels in the request header `X-Harness-Caller`. Absent
or empty means the primary. The bridge takes it from the `HARNESS_AS`
environment variable.

A body that cannot be read is refused with a client error. A call to a tool
that is missing or out of the caller's scope is a normal answer with
`isError` true, carrying the text under
[tool bus errors](exact-text.md#tool-bus-errors).

### The door

One request, `POST /inject`, on the IPv4 loopback address at
`[modules.door] port`. The body is JSON with `source`, `from`, `text` and
`unlisted`. The answer to an accepted message is JSON with `accepted`,
`chat_id` and `message_id`. A reply is posted as JSON with `source`, `to`,
`text` and `reply_to` to the address configured for the source, which must be
on loopback too, carrying the same token. The format is fixed and the
project's own.

The order of the checks, each field's cleaning, the status codes and the
examples are given exactly in
[the request and the answer](door.md#the-request-and-the-answer),
[how access is checked](door.md#how-access-is-checked) and
[where replies go](door.md#where-replies-go). The refusal texts are in
[door refusals and errors](exact-text.md#door-refusals-and-errors).

## Outside services the harness calls

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| The CLI's program and launch line | The session driver starts it | The operating system user | Fixed, owned by the CLI |
| The CLI's launch environment | The session driver sets it in the pane's own shell | Not applicable | Fixed, owned by the CLI, for the variable names |
| The CLI's screen | The session driver reads it and types at it | The multiplexer session | Fixed, owned by the CLI, and the most likely to change |
| The CLI's slash commands | The core, through the session driver | Not applicable | Fixed, owned by the CLI |
| Text pasted into the primary's session | The core only | Not applicable | Free. The wording is exact text, because the agent's instructions are written against it |
| Text pasted into a specialist's session, and lines about specialists pasted into the primary | The specialists only | Not reachable from outside | Free. The wording is exact text |
| The terminal multiplexer | The session driver. The operator can attach to the session to look or to type | The operating system user | Fixed, owned by tmux |
| The Discord gateway and REST API | The Discord channel, outbound | The bot token | Fixed, owned by Discord |
| Discord messages in | Anyone who can post where the bot is | The access rules: served guilds, allowed channels, room users, the direct message rule. Every member of a group direct message must pass it | Fixed, owned by Discord |
| The Signal daemon's websocket, REST API and JSON-RPC socket | The Signal channel, on the same machine | None by the daemon. Its ports are kept on loopback | Fixed, owned by `signal-cli-rest-api` and `signal-cli` |
| Signal messages in | Anyone who knows the number | The allowlist, by number or account id | Fixed, owned by the daemon |
| The judge's provider: Anthropic's Messages API, an OpenAI-compatible chat completions endpoint, Google's Decisions API, or an endpoint that speaks the systemone protocol | The judge, outbound | An API key from a file named in the configuration | Fixed, owned by the provider |
| The writer's provider: Anthropic's Messages API | The writer, outbound | An API key from a file named in the configuration | Fixed, owned by Anthropic |
| The embeddings endpoint, for the HTTP driver | The embedder, outbound | A bearer key from `[memory] embed_key_file`, when set | Fixed, owned by OpenAI's embeddings API |
| The model download, for the in-process driver | The embedder, outbound, when a model file is missing | None, or a bearer token from `HF_TOKEN` | Fixed, owned by Hugging Face |
| `systemctl`, for the systemd check | The pulse, through the check | The harness's user | Fixed, owned by systemd |
| A `command` check's program | The pulse, through the check | The program runs as the harness's user, started directly and never through a shell | Fixed, owned by this project. The operator's scripts are written against it |

### The CLI

Everything the harness relies on in the CLI belongs to the CLI and can
change with a release. Each piece is given where it is used.

| Piece | Given in |
|---|---|
| The launch line, its flags and the variables set on the session | [The launch line](session.md#the-launch-line) |
| The credential prefixes on the launch line | [Launch line prefixes](exact-text.md#launch-line-prefixes) |
| What is matched on the screen | [Exact text](exact-text.md#busy-pattern), from the busy pattern onwards |
| The slash commands typed in | [Slash commands typed into the CLI](exact-text.md#slash-commands-typed-into-the-cli) |
| The statusline hook's input | [The statusline hook and the session file](session.md#the-statusline-hook-and-the-session-file) |
| The files the CLI reads and writes | [Files](#files) |

What the primary's session is pasted starts with
[the inbound message header](exact-text.md#inbound-message-header). The order
of a paste is in
[what the session is pasted](message-path.md#what-the-session-is-pasted).

### The terminal multiplexer

The commands asked of tmux are listed in
[what the driver asks of tmux](session.md#what-the-driver-asks-of-tmux). A
different session driver that meets
[the session contract](session.md#the-session-contract) needs none of them.

### Chat services

The gateway events, message fields and REST calls relied on are in
[what Discord expects](discord.md#what-discord-expects). The daemon's calls,
frames and socket are in
[what the daemon expects](signal.md#what-the-daemon-expects). Both are to be
checked against the service's current documentation before building.

### Judge and writer providers

The URL, headers, request body and reply read for each judge driver are
given in full under [drivers](judge-and-writer.md#drivers), and the writer's
under [the writer](judge-and-writer.md#the-writer). They belong to the
providers and are to be checked against current documentation.

### The embeddings endpoint

The HTTP driver of [the embedder](embedder.md#http) sends one request for
each call.

- Method and path: `POST` to `/v1/embeddings` under `[memory] embed_url`. A
  bare host, a base ending in `/v1` and the full endpoint all resolve to the
  same address.
- Headers: `Content-Type: application/json`, and
  `Authorization: Bearer <key>` when a key is set.
- Body:

  ```json
  {"model": "BAAI/bge-small-en-v1.5", "input": ["first text", "second text"]}
  ```

  `model` is `[memory] embed_model`. A text that is a search already has
  [the query prefix](exact-text.md#the-query-prefix) on it.
- Reply read:

  ```json
  {"data": [{"index": 0, "embedding": [0.01, -0.02]}, {"index": 1, "embedding": [0.03, 0.04]}]}
  ```

  There must be one entry for each input. The indexes must be exactly 0 to
  n − 1 in some order. Each embedding must be 384 numbers. Other fields are
  ignored.
- A status outside the 200s is an error. The message is the server's
  `error.message` when the body has one, and the body otherwise.

### The model download

The in-process driver of [the embedder](embedder.md#in-process-the-default)
fetches each of `config.json`, `tokenizer_config.json`, `vocab.txt`,
`modules.json`, `1_Pooling/config.json` and `model.safetensors` that is
missing or empty:

- `GET https://huggingface.co/BAAI/bge-small-en-v1.5/resolve/<revision>/<file>`,
  with [the model's pinned revision](embedder.md#the-model)
- Header `User-Agent: harness-embed/1.0`, and
  `Authorization: Bearer <token>` when the environment has `HF_TOKEN`.
- Only a 200 reply is accepted. The body is the file.

### Host check programs

The systemd check's calls are in [the systemd kind](checks.md#the-systemd-kind).
A `command` check's program answers with exit code 0 for clean, 1 for dirty
and anything else for a broken check, and with the first two lines of its
standard output. The table is in
[the command kind](checks.md#the-command-kind).

## Files

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| The configuration file | The operator writes it. Every subcommand that needs it reads it | File permissions | Free. TOML today, with the keys in [Configuration](configuration.md) |
| Credential files named by a setting ending `_file` | The operator writes them. The part that owns the setting reads them | File permissions. Never sent as an attachment | Free. Plain text, trimmed |
| The state directory | The harness | Owner only | Free. See [Data](data.md#files-in-the-state-directory) |
| The secrets directory | `request_secret` writes one file for each name. The agent reads them | Owner only. Never sent as an attachment | Free. Each file holds the value as the channel handed it over: a typed value without the whitespace around it, a file byte for byte |
| The store file | Any program that can read the file | File permissions | Fixed, owned by existing store files. SQLite, with the schema under [Data](data.md#the-store-file) |
| The import file | Whoever runs `import` | File permissions | Fixed, owned by existing exports |
| The Discord access file | The operator, by editing it | File permissions | Free |
| The Signal channel's groups file and identity file | The Signal channel | Owner only | Free |
| The seed rules file | The operator. Read at start | File permissions | Free. The current layout is below |
| The voice file | The operator. Read at start | File permissions | Free. Plain text |
| The boot file | Written by the core, read by the agent | Owner only | Free |
| The CLI's user settings, two files in the agent's home | The session driver writes its keys. The CLI reads them | File permissions | Fixed, owned by the CLI |
| The CLI's transcript | The CLI writes it. The session driver reads it | File permissions | Fixed, owned by the CLI |
| The CLI's credential file | The CLI writes it. The session driver reads it, copies it and restores it at start | Owner only | Fixed, owned by the CLI |
| The instructions file in a session's working directory | The operator, or the specialists for a specialist. The CLI reads it | File permissions | Fixed, owned by the CLI, for the name `CLAUDE.md`. The content is free |
| The embedding model's files | The embedder reads them from the model cache or from `[memory] model_dir` | File permissions | Fixed, owned by the model's publisher |
| A sticker pack folder for upload | The agent prepares it. The Signal daemon reads it | The shared folder's permissions | Fixed, owned by `signal-cli` |
| Files people send and files the agent sends | A channel writes received files into its own directory. `reply` and the upload tools read files to send | [The upload check](channels.md#the-upload-check), on the open file | Free |

### The configuration file and credential files

The rules for the whole file, every section and every setting are in
[Configuration](configuration.md). A secret is never in the configuration
file. A setting that needs one names a file, the file's content is read
whole and trimmed, and the value never reaches a log, a record or a chat.

The Discord token file may also hold the token after `DISCORD_TOKEN=` or
`DISCORD_BOT_TOKEN=`, with or without double quotes round it. See
[connecting](discord.md#connecting).

### The store file and the import file

The store's schema is under [the store file](data.md#the-store-file), and
what each piece means is in [the store](store.md). The import file's layout,
its record keys and the date shapes it accepts are in
[the import file](command-line.md#the-import-file).

### The Discord access file

A JSON object of lists of ids, read again for every message. Its keys and
what each allows are in [who is heard](discord.md#who-is-heard). The keys are
also listed with their defaults under
[the Discord access file](configuration.md#the-discord-access-file).

### The seed rules file

A JSON array. Each element is an array of exactly three strings: the rule's
name, the mistake, and the reason.

```json
[
  ["no-waffle", "A reply longer than the answer needs.", "Corrected more often than anything else."],
  ["no-lecturing", "Explaining at length why a request is unwise.", "Nobody asked."]
]
```

- `[]` and `null` both mean no rules.
- Anything else is an error that stops the harness from starting: text that
  is not JSON, an empty file, a row with two or four items, a row that is an
  object, an item that is not a string, or anything after the array.

What a seed rule becomes is in
[seed rules](conscience.md#seed-rules).

### The voice file

Plain text, read whole and trimmed of surrounding whitespace. Only its first
3,000 bytes reach the judge. See [the voice spec](conscience.md#the-voice-spec).

### The boot file

`boot.md` in the session's working directory, readable by the owner only. It
holds the part of the boot that did not fit the paste, and a final line end.
It is replaced at every boot that has records for it and removed at every
boot that has none. The lines that point the agent at it are in
[boot file lines](exact-text.md#boot-file-lines). See
[boot delivery](message-path.md#boot-delivery).

### The CLI's files

| File | What the harness does with it | Given in |
|---|---|---|
| The two user settings files | Merges in the tool server registration, the folder trust for the working directory, the onboarding flag and the statusline hook, and keeps every other key | [Files written before launch](session.md#files-written-before-launch) |
| The transcript | Reads new entries to learn what the agent did | [Reading the transcript](session.md#reading-the-transcript) |
| The credential file | Reads two fields, and copies and restores the file as bytes | [The filed credential](data.md#the-clis-credential-file) and [keeping the credential](login-and-model-health.md#keeping-the-credential) |
| The instructions file | For a specialist, written from [the specialist brief](exact-text.md#the-specialist-brief) when the working directory has none | [What a specialist holds](specialists.md#what-a-specialist-holds) |

### The embedding model's files

For the in-process driver, the six files named under
[the model download](#the-model-download), as published for
`BAAI/bge-small-en-v1.5`. For the ONNX driver, a directory holding
`vocab.txt` and `model.onnx` or `model_optimized.onnx`, read from
`[memory] model_dir`. The ONNX model is used like this:

- Inputs: `input_ids`, `attention_mask` and `token_type_ids`, each a row of
  64-bit whole numbers, one for each token, in a batch of one.
- Output read: `last_hidden_state`, 32-bit floats shaped 1 by tokens by 384.

### A sticker pack folder

A `manifest.json` with `title`, `author`, `stickers` (a list of `file` and
`emoji`) and an optional `cover` (`file`), beside the picture files it names.
See [what the daemon expects](signal.md#what-the-daemon-expects).

## Contracts inside the process

These are not reachable from outside. They are the seams a rebuild keeps so
that a channel, a session driver or a check kind can be swapped. All are
free.

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| The channel contract | Modules built into the program | In process | Free. See [channels](channels.md#what-a-channel-provides) |
| The session contract | The core, and a module that runs its own sessions | In process | Free. See [the session contract](session.md#the-session-contract) |
| The host surface | A module built into the program | In process | Free. See [the host surface](host.md#what-it-offers) |
| The check contract | A check kind built into the program | In process | Free. See [the check contract](checks.md#the-check-contract) |
| Memory operations | The core | In process | Free. Below |
| Wakes | The core | In process | Free. Below |
| Waits and the beat | Instinct and the specialists | In process | Free. Below |

### What each channel fills on an inbound message

The core builds the pasted header from these fields. "No" means the channel
never sets the field. The fields themselves are defined in
[what it reports with a message](channels.md#what-it-reports-with-a-message).

| Field | Discord | Signal | Door |
|---|---|---|---|
| Chat | `discord:` and the channel's id. A thread has its own id. A direct message has its own channel id | `signal:` and the id the allowlist names the sender by, whichever id the frame carried. With both of their ids on the allowlist, the number. For a group, `signal:group:` and the group's internal id | `door:` and the source, then `:` and the sender without spaces when there is a sender |
| Room | `dm` for a direct message. `group #name` or `group` for a group direct message. `#name` for a guild channel or thread, `#` and the id when it has no name. `#unknown` when the channel could not be looked up in a guild | The group's title, else the last title seen for it, else `group`. For a direct message the sender's profile name, else `dm` | The source |
| Author id | The user's id | The number, or the account id when there is no number | The sender as cleaned, spaces kept. Empty when nobody was named |
| Author handle | The username | The same as the id | The sender, or `?`. With ` unlisted` after it when the request said so |
| Author display | The guild nickname, else the global name, else the username | The profile name on the frame | The same as the handle |
| Operator | True for the configured operator's user id | True when either of the sender's ids is the operator's, directly or by learned alias | Never |
| Text | The message content and nothing else | The message with each mention written as `@name` | The cleaned text |
| Attachments | Name, type, size, link and alt text for each file, including a forward's. The path too once downloaded | Name, type, size and path for each file. A link in place of the path when the download failed. The sticker's picture when it could be fetched | No |
| Reply to me | True when the message replied to exists and the bot wrote it | True when the quote's author is the agent | No |
| Reply to | The id of the message replied to | The quoted message's timestamp | No |
| Quote | No | The quoted message's id, its author by learned name or id, and its first line with words | No |
| Mentioned | True for a mention of the bot or of a role it holds | True when a mention is of the agent | No |
| Addressed | See [whether a message is addressed](discord.md#whether-a-message-is-addressed). Always true for a slash command | See [whether a message is addressed](signal.md#whether-a-message-is-addressed) | Always true |
| Shared | True in a guild room outside the home guilds, and in a group direct message | True in a group that is not a home group | Never |
| Command only | True for a `!word` line in a mentions-only room that is not addressed | No | No |
| Edit | Set for an edit, with the text last delivered when the channel still holds it, cut to 1,000 characters | Set for an edit, with the text from the chat's history when it is still there | No |
| Message id | The message's id. Empty for a slash command | The message's timestamp in milliseconds. For an edit, the original's | A counter from 1 since the harness started |
| Time | The message's time | The timestamp | When the request arrived |
| Stickers | For each sticker, its name, and its description when known, including the stickers of a forwarded message | The pack id, a colon and the sticker's number | No |
| Forwards | For each forwarded message, the forwarded words | No | No |

The core writes the sticker and forwarded markers into the paste from the
last two rows. No channel writes one into the text. The forms are
[the sticker marker](exact-text.md#sticker-marker) and
[the forwarded marker](exact-text.md#forwarded-marker).

The console fills the chat `console`, the room `console`, the name from
`[modules.console] name` as handle and display name, the operator mark, and a
message id counted from 1. Every console message is addressed and none is
shared.

The specialists fill the chat `specialists:<name>`, the room `<name>`, the
author id `specialists:<name>`, and the name as handle and display name. The
message id is `c-` and a number from one counter for all specialists, and
the time is when the specialist spoke. Every such message is addressed. None
is shared, from the operator, a reply, a mention or an edit, and none carries
files. See [reporting back](specialists.md#reporting-back).

### Optional abilities each channel has

The abilities are defined under
[optional capabilities](channels.md#optional-capabilities).

| Ability | Discord | Signal | Door | Console |
|---|---|---|---|---|
| Names a directory of received files that may be sent again | Yes | Yes | No | No |
| Can ask one person for a secret | Yes, by a form in the operator's direct messages. Only the operator can answer | Yes, as the next direct message of anyone on the allowlist | No | Yes, as the next line typed, with the terminal's echo off |
| Says which id a chat is filed under | Yes. A direct message named by its person's user id is filed under its channel id | Yes. A person named by either id, and a group in either form | No | No |
| Says when a chat id has passed to another chat | No | Yes, for a number that has changed hands | No | No |
| Says its settings keep notices out of the operator chat | Yes, for a direct message under a policy of no direct messages | No | No | No |
| Can show a presence | Yes | No | No | No |
| Says a reaction lands on the person's message | Yes | Yes | No | No |
| Asks for its typing indicator to be renewed | Every 8 seconds | Every 10 seconds | No | No |

### Chat ids by channel

The general rule is in [chat ids](channels.md#chat-ids).

| Chat | Form | Example |
|---|---|---|
| The console | `console` | `console` |
| A Discord channel, thread or direct message | `discord:` and the channel's id | `discord:111111111111111111` |
| A Signal person | `signal:` and their number or account id, whichever the allowlist names them by | `signal:+447700900001` |
| A Signal group | `signal:group:` and the group's id | `signal:group:R3JvdXAgb25l` |
| A door source | `door:` and the source | `door:cron` |
| A door sender | `door:`, the source, `:` and the sender | `door:sms:+447700900002` |
| A specialist | `specialists:` and the name | `specialists:ci` |

- Discord accepts bare digits for a chat id. A user's id in place of a
  channel id reaches that user's direct messages, if the direct message rule
  allows them.
- A Signal group id is accepted in either of the daemon's two forms, in a
  chat id, in `[modules.signal] home_groups` and by `join_group`. The channel
  stores and shows the internal form.
- A door sender is everything after the first colon that follows the source.
- A speaking tool's chat argument is `chat_id`. A value with no channel
  prefix given to a channel's own tool is read as that channel's chat.

### Memory operations

What the core asks of memory. The shape is the rebuilder's. What must be
there:

| Operation | Takes | Gives |
|---|---|---|
| Boot | A token budget | The records in reading order, tokens used, the budget, what was left out by kind and by id, and the away line. Also the live rules, the voice spec and the name of the shared-room rule, for the boot file |
| Scoped boot | A role record's id and a budget | The same, with no away line, and the rules without the shared-room rule and no voice spec |
| Open a turn | Chat, sender, text, time, whether from the operator | The turn number |
| Unasked search | Text, optional vector, chat, the caller when there is no chat, turn, count, token budget, ids already given | The records to offer, each with the passage that was charged for, and a note when only the words were searched |
| Asked search | Text, optional vector, branch, kinds, count, token budget, ids already given, turn | The hits, each with its passage, whether that is the whole body, and a card for its parent when it has one, and the same note |
| Remember | A record, and whether it is a correction that keeps what it leaves out | Its id, whether it replaced one, whether it was older than the stored one, and a hint |
| Note a send | The turn the reply answers, the chat, and the start of the reviewed draft that went out | Nothing. It writes the `sent` line on [the tape](tape.md#which-drafts-went-out) |
| Open | An id and how far up | The record and its parents |
| Children | An id | The live records filed directly under it |
| Revive | An id | Nothing |
| Review, owed, will-answer | See [the conscience](conscience.md) | See the conscience |
| Wakes and waits | Below | Below |
| Proposals | List, accept by number with optional changes to the id, kind, title and body, drop by number with an optional reason | The pending proposals, or what was written |

A caller recognises "only the words were searched" by a property of the
error, so it needs to know nothing about recall to treat the hits as the
answer.

The core hands memory the caller identity of a specialist with each search,
write and review it makes for one. Memory keys a chat-less unasked search by
it, and files what the call leaves on [the tape](tape.md#turns) in turn 0
under it. The primary has no caller.

### Wakes

What [the pulse](pulse.md) offers the core:

| Operation | Takes | Gives |
|---|---|---|
| Listen | Nothing | The undelivered backlog, oldest first, then every new wake in order. Each wake has an id, a kind, a text, a night flag, a time and an owner |
| Mark delivered | A wake id | Nothing. Marking twice is harmless |
| Answer | A wake id, an outcome of `acted` or `nothing`, a note | An error for any other outcome or an unknown id |
| Quiet | A time, or none to end it | Nothing |

### Waits and the beat

What the pulse offers instinct and modules:

| Operation | Takes | Gives |
|---|---|---|
| Add a wait | Owner, what, waiting on, due time, whether it is a wait of its own, and for instinct the turn and whether it may be chased | The wait's id and whether it was new. A wait of its own is always new and is never merged with an open one. The specialists ask for one for each task. See [waits](pulse.md#waits) |
| Close a wait | A wait id and a final state of `closed` or `expired` | Nothing. A wait that is not open is left as it is |
| List open waits | An owner, or all owners | The waits, soonest first |
| Beat | An owner and a text | The new wake's id, or none during quiet |
