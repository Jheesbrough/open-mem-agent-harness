# The command

Part of the [harness specification](../SPEC.md#the-command).

The command is the one program, `harness`. It runs the core, the memory and
every enabled module in one process, and it has a handful of smaller
subcommands for checking a configuration, asking a running harness for its
status, loading records, holding a build against a store's own tape, logging
in, and the two helpers the CLI itself starts.

## General behaviour

| Subcommand | Purpose | Needs the configuration | Needs a running harness |
|---|---|---|---|
| `run` | Run the harness. It is the default when no subcommand is given. | Yes | No |
| `doctor` | Say what would run and what is missing | Yes | No |
| `status` | Print the running harness's status | Yes | Yes |
| `import` | Load records from a file into the store | Yes | No |
| `report` | Print the pulse's switch-off report and the consolidator's latest results | Yes | No |
| `replay` | Hold this build against what a store's tape recorded | Yes | No |
| `login` | Log the agent's account in and file the credential | Yes | No |
| `statusline` | The CLI's statusline hook | No | No |
| `mcp` | The tool bridge the CLI starts | No | Yes |
| `version` | Print the version | No | No |

Flags that belong to the command as a whole:

| Flag | Meaning |
|---|---|
| `-config` | Path of the configuration file. Without it, the `HARNESS_CONFIG` environment variable, and without that, `harness.toml` in the current directory. |
| `-skip-model` | For `doctor`: do not fetch or load the embedding model. |
| `-offline` | For `doctor`: do not ask the judge and the writer a question. |

These may be written before the subcommand. For `run`, `doctor`, `status`,
`import`, `report` and `replay` they may also be written after it. A `-config` after
the subcommand that was silently ignored would start the harness on the
wrong file. An extra word that is not a flag is an error for `run`,
`doctor`, `status` and `report`.

Every failure prints one line to standard error, starting with the
command's name, and exits with status 1. Success exits with 0. An unknown
subcommand prints the usage text and fails. The usage text names every
subcommand in the table above with its own flags. Log lines go to standard
error in the form `[log] format` chooses.

## run

1. Load the configuration. Any fault in it stops the start: a key that is
   not known, a value outside a setting's fixed list of choices, a
   negative duration, half a gateway. The error names the setting and,
   for a list of choices, the choices. See
   [the configuration](configuration.md).
2. Check that each directory the harness keeps things in can be written:
   the state directory, the directory each enabled module has inside it,
   the directory a module's section names with `state_dir` where it names
   one, the directory the store is in, and the secrets directory. One that
   is
   missing is made. Then one file is written in it and removed, because
   only a write shows that a directory can be written. One that cannot
   stops the start, and the error names the directory and its setting, and
   for a link where it points. A link to a directory that is not there yet
   is made where it points. The harness does not run with a directory it
   cannot write, wherever that directory is: a secrets directory found out
   at the first secret handed over costs the operator the secret they
   typed. This comes before anything is built or opened, so the refusal
   does not wait for a model to load.
3. Build the core, every enabled module and the session driver. A module
   that is enabled and not part of this build stops the start.
4. Arrange for an interrupt, a terminate or a hang-up signal to stop the
   harness cleanly. A harness started with the hang-up ignored, as under
   `nohup`, goes on ignoring it.
5. Open the memory, in this order. Each failure stops the start.
   1. Load `[agent] timezone`. Running in UTC over a typing mistake would
      silently shift every night and every date.
   2. Build every [host check](checks.md). This comes before anything is
      opened.
   3. Open the embedder, fetch its model if needed and embed one short
      text, so the model is loaded before the first message and not inside
      that message's time budget.
   4. Open the judge and the writer.
   5. Log a warning for a judge or writer set to `none`, saying what stops
      working without it.
   6. Open the store.
6. Start the core. It binds the tool bus before the session starts, starts
   the session, pastes the boot, starts the channels and then handles
   messages and events. See [the message path](message-path.md) and
   [the tool bus](tool-bus.md).

When told to stop, the core stops taking tool calls and waits a bounded time
for work in flight. The harness then puts the terminal's echo back if the
console still held it off for a secret (see
[the console's secret prompt](channels.md#the-consoles-secret-prompt)), and
closes the store and the embedder. It does not end the session. The next
`run` attaches to it if it is still there, and otherwise continues the
conversation from its transcript. See [start](session.md#start).

## doctor

Doctor reads the configuration and reports, one line for each finding, what
would run and what is missing. It opens the embedder, the judge and the
writer with the same options `run` uses, and it builds each module and each
host check the way `run` does. A configuration that passes here starts
there. It never starts the session or a channel. A directory `run` would
refuse to start over is a failed line here and not a stop: doctor runs to
the end and names each one.

Each line has a level, an area and a sentence. The level is `ok`, `warn` or
`fail`. If any finding is `fail`, the command fails. A warning alone does
not. The lines come out in the order of the table below, the same on every
run, so two reports can be compared line for line. The multiplexer's
version line comes before the CLI's.

| Area | What is checked | Level when it is wrong |
|---|---|---|
| config | The file that was read | |
| config | Each [retired setting](configuration.md#retired-settings) the file still sets: read and ignored, with what replaced it. One line for each | warn |
| agent | The name and timezone. The timezone must load. | fail |
| session | With the tmux driver: tmux and the CLI each answer a version request, `tmux -V` and `claude --version`. The first line printed is shown. | fail |
| session | On a gateway: the key file exists and is not empty. | fail |
| session | The driver is `none`: there is no agent and pastes go to the log. | warn |
| session | The driver is not one this build has. | fail |
| memory | The store's directory can be written to. | fail |
| memory | The store file does not exist yet. It will be created empty. | warn |
| memory | The embedder opens. Without `-skip-model`, its model loads and embeds one text. | fail |
| memory | With `-skip-model`: the model was not loaded, so a missing or corrupt model would still stop `run`. | warn |
| memory | The judge opens. | fail |
| memory | A judge that needs a key has no key file. It will answer nothing. | warn |
| memory | Without `-offline`, and when the judge says it is available: it answers one yes-or-no question. | fail |
| memory | The writer opens. | fail |
| memory | Without `-offline`, and when a writer is set: it answers one small request. | fail |
| memory | The judge or the writer is `none`. One warning for each, saying what stops working without it. | warn |
| memory | A voice file or seed rules file is named and does not exist. | fail |
| memory | The three time budgets in force: the numbers the message path and the store run on. A budget written as zero shows as its default. | |
| checks | Each host check: built, built with a preflight warning, or refused | warn or fail |
| modules | The modules this build has | |
| modules | Each module section: off, on, enabled and not in this build, or refused by the module's own reading of its section | fail |
| modules | No module is enabled, so nothing can reach the agent. | warn |
| agent | The operator chat's channel says its own settings keep notices out of that chat. Today that is a Discord direct message under `dm_policy = "none"`, named by the operator's user id. The line says to point `[agent] operator_chat` at a room. `run` logs the same warning at start. | warn |
| session | The state directory can be written to, by the test `run` makes at its start. The line names the directory. | fail |
| modules | An enabled module's directory cannot be written to, by the same test: the one inside the state directory, or the one its section names with `state_dir`. There is a line only when it fails. | fail |
| session | The secrets directory can be written to, by the same test. The line names the directory. | fail |

Opening a role proves only that the configuration reads. A role can open
and then be refused on every call, and from a chat that failure is silent.
So doctor asks each role one thing. The judge is asked whether a sentence
about a nightly backup is about a backup, and any answer passes. The writer
is asked for the claims in the same sentence, and any reply passes,
including an empty list. A key can be accepted for one model and refused
for another, and only a question shows it.

Doctor closes the embedder on every path, because a container healthcheck
may run it every few minutes.

## status

Asks the running harness for its status over the tool bus socket and prints
the answer. It is the same text the agent's status tool and the operator's
status command give. When nothing answers on the socket, it fails and says
the harness is not running there.

The status holds: the agent's name, the session driver, the model in use,
the context size, whether the session is busy, each channel's own status,
the chats with a turn open, the chats showing a typing indicator, and the
model health. Model health holds the last model that answered, whether a
swap is in progress, and, when they apply, the time a limited state ends,
the fallback record, the rate-limit windows, a dead login, on a gateway a
refused key, and a re-login in progress.

## import

Loads records from one file into the store. It takes exactly one file.

Each record is a whole write to the store, as described under
[writing a record](store.md#writing-a-record). The record in the file is
the entire record. A field the file leaves out becomes empty, and nothing
is kept from a stored record with the same id. That is the difference from
the agent's remember tool, which corrects a record and keeps what it leaves
out. The store's other checks apply as they do to any write: the length
limit, the dates, the parent check, the refusal of a write older than what
is stored, and the refusal of a write to a superseded record. When the file
is done, the records waiting to be embedded are embedded before the command
exits.

### The import file

The file format is fixed, because exports made by the system this was
ported from must still load.

The file is JSON text. It holds one or more values, one after another, with
any whitespace between them. Each value is one of:

| Value | Meaning |
|---|---|
| An object with a `memories` key holding an array | Each element of the array is a record. Other keys of the object are ignored, and so is a second `memories` key. |
| An array | Each element is a record. |
| Any other object | One record. A file with one such object on each line is therefore valid. An object whose `memories` key holds anything but an array is read this way too, and the key is ignored. |

Anything else at the top level is an error. A byte order mark at the start
of the file is skipped. An empty file is an error.

A record is an object with these keys:

| Key | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | Yes | The record's id. Surrounding whitespace is removed. |
| `body` | string | Yes | The text. It must not be blank. |
| `kind` | string | No | Defaults to `memory`. |
| `title` | string | No | |
| `source` | string | No | |
| `updated` | string | No | When the record was last changed. Empty means undated, and the store uses the time of the import. |
| `created` | string | No | When it was first written. |
| `superseded_by` | string or null | No | The id of the record that replaced it. |
| `parent` | string | No | The id of its parent record. |
| `meta` | object | No | Extra fields, stored as the record's meta. See below for how values are kept. |

A key that is not in this table is ignored and the record is still loaded.
Exports from the earlier system carry keys the store works out for itself,
such as a branch or a vector.

Each `meta` value is stored as the file gives it. Text stays text, and a
number, a true or false, a null, a list or an object stays what it is.
Nothing is read into another type. Only the agent's remember tool does
that, because all of its values arrive as text. See [recall](recall.md).

| In the file | Stored |
|---|---|
| `"boot": true` | `true` |
| `"count": 3` | `3` |
| `"tag": "backups"` | `"backups"` |
| `"boot": "true"` | `"true"`, the text |
| `"count": "3"` | `"3"`, the text |
| `"tags": ["a", "b"]` | `["a", "b"]` |

`updated` and `created` are read in any of the shapes the store accepts
from a caller, listed under [ids and times](store.md#ids-and-times). A date
with no offset is UTC, and a bare date is its midnight.

A date that cannot be read refuses the record. It is never replaced with
the current time. An import that silently re-dated a record would make
every newer correction look older than the store.

### How the file is read

The file is read as a stream, one record at a time, and each record is
written before the next is read. A large export is never held whole.

| What goes wrong | What happens |
|---|---|
| A record has a value of the wrong type for a key | That record is refused. Reading goes on with the next one. |
| A record has no id or a blank body, or a date that cannot be read | That record is refused. |
| The store refuses the record | Counted as refused, with the store's reason. |
| The store already holds a newer version | Counted as older than stored. |
| The file is cut short or stops being JSON part-way | Reading ends there. Everything before it stays written. The rest counts as one refusal, and the message says after which record the file went bad. |
| Nothing in the file could be read | The command fails. |
| The command is interrupted | It stops and fails. What was written stays. |
| Embedding fails at the end | The command fails after printing the counts. |

One bad record is not a reason to lose the other thousand.

Output goes to standard output. Each refusal is one line with the record's
position or id and the reason. The last line is always the counts: written,
updated, older than stored, refused, embedded.

## report

Prints three things that are otherwise only data in the store:
[the pulse's switch-off report](pulse.md#the-switch-off-report), and the
consolidator's latest [sweep result](consolidator.md#the-result) and
[fold result](consolidator.md#the-daily-fold).

It reads the store and nothing else. It opens no embedder, judge or writer
and needs no running harness, and it may be run beside one. A store file
that does not exist is an error, and the command does not create it: a
report on a mistyped path must not leave an empty store behind. A store
written by an older version is brought forward as it is opened, as it is by
any other open. See [the store](store.md).

Output goes to standard output as plain lines. The wording is free. What it
holds is fixed:

| Part | What is printed |
|---|---|
| Switch-off report | The rule. For each reason over the last 14 days: the wakes, how many were `acted`, `nothing` and `ignored`, the acted rate, and a mark when the rate is below one in four. Then the same counts for each ISO week and reason. |
| Sweep | When it ran, whether it was a dry run, how many records it read and whether any judge answer was used. Each record hidden, with what replaced it and the distance. Each merge that landed, with its inputs and scores. Each pair left to look at, with its scores, the reason and any merged body that was not kept. |
| Fold | When it ran, whether it was a dry run and how many notes were due. The four lists, folded, carried, let go and waiting, each note with its scores and, for a waiting note, the reason. |

A score the judge did not give is printed as a dash, never as zero. When no
wake has been written, or no sweep or no fold has run, the part says so.

## replay

Holds this build against what really happened on a store. [The tape](tape.md)
keeps every search with every candidate the judge was shown and what it said
of each, so a changed setting can be tried on the traffic a store has had
before it is tried on the agent.

It takes one store file, or none for the configured one. It may be the file
a running harness has open. The command reads it through a snapshot: a copy
made in a private temporary directory, opened in place of the store and
removed at the end. Nothing is written to the store itself, and the judge
and the writer are never asked anything.

It answers three questions, and prints counts only. Nothing a search said
and nothing from a record is printed.

| Question | How it is answered |
|---|---|
| The gate | For every unasked search on the tape, [the choice](recall.md#choosing-what-to-offer) is made again from the candidates and the judge's probabilities as the tape has them. One row is what the tape recorded. One is this build at its built-in threshold. One more is printed for each threshold given with `-offer-above`. Each row counts the searches offered something, the records offered, and the records held back by reason. This needs no model and is exact, with two limits: the re-offer memory starts empty at the first search replayed, and a record is charged for its body as the store has it now. |
| The search | Every search on the tape is run again with this build's embedder, weights and depth. A record written after a search is left out of that search's list. The answer is how many of the tape's candidates this build found, how many of those the tape offered or returned, and how far the distance for the same search and record has moved. What an agent's search narrowed to, a branch or some kinds, is not on the tape, so those are run over both branches and every kind. |
| The floors | Where this build's distances fall on this store: the share of unasked searches with a candidate inside [the distance floor](recall.md#choosing-what-to-offer), the share of reviewed drafts with a record inside [the disagreement distance](conscience.md#whole-draft-disagreement-check), and for [the consolidator](consolidator.md#step-one-geometry) the pairs inside the consider distance and the pairs it would hide by distance alone. These are the shares a new embedding model's floors are matched to. |

A snapshot whose vectors came from another model opens with them dropped,
as [the store](store.md#when-the-model-changes) does for any file. The
command embeds every record of the snapshot again before it answers, and
says how many. So a build with another model can be held against a store
without that store being touched.

| Flag | Meaning |
|---|---|
| `-last` | Replay only the newest so many searches. Without it, all of them. |
| `-offer-above` | Thresholds to try beside the build's own, separated by commas. Each must be over 0 and at most 1. |
| `-grades` | [A pool file](#the-pool-and-the-grades) with grades filled in. |
| `-pool` | Write the candidates nobody has graded to this file. The file must not exist, and is made readable by its owner only. |
| `-pool-offers` | With `-pool`: the pool is every record any gate row offered, over all the searches replayed. Without it the pool is a sample of whole searches. |
| `-sample`, `-seed` | With `-pool` and no `-pool-offers`: how many searches to sample, and which sample. The same seed is the same sample. |
| `-gate-only` | Answer the gate alone. No embedding model is loaded, and the search and the floors are left out. |

### The pool and the grades

The counts above say how much a setting offers or finds. Whether it was any
use takes a grader: a person, or a model that is told nothing but the
message and the record.

The pool is JSON text, one object to a line:

| Field | Type | Meaning |
|---|---|---|
| `search` | number | The id of the search's line on the tape |
| `unasked` | true or false | Whether it was the unasked search |
| `query` | string | The message, or the search words |
| `record` | string | The record's id |
| `kind`, `title`, `body` | string | The record, as the store has it now |
| `grade` | number or null | Null as written. The grader fills it in. |

A pool of whole searches holds, for each sampled search, the candidates on
the tape and the candidates this build found, as one shuffled list. The
grader cannot tell which search found a record or where it ranked. A pool of
offers is shuffled over all the searches, so the grader cannot tell which
threshold offered a record or how sure the judge was.

The grades:

| Grade | Meaning |
|---|---|
| 3 | The reply needs it |
| 2 | It would inform or change the reply |
| 1 | The same subject and no more |
| 0 | Nothing to do with the message |

Grades 2 and 3 count as relevant. The filled-in pool is given back with
`-grades`. Only `search`, `record` and `grade` are read, a line whose grade
is null is not graded yet, and a grade outside 0 to 3 is an error that names
its line. With grades, each gate row also counts the offered records that
were relevant, top grade, not relevant and not graded, and the searches with
a top-grade candidate that were offered one. The search is compared over the
searches that have any grade.

The pool holds what people said and what the records say. It is as private
as the store.

## login

Logs the agent's account in from a terminal, away from the agent's pane,
and files the credential so a wiped home can be restored. See
[keeping the credential](login-and-model-health.md#keeping-the-credential).

| Form | What it does |
|---|---|
| `login` | Says how to proceed, then runs the CLI on the terminal in the session's working directory with the agent's home. The CLI is started with no tool servers at all. A second CLI on the same account with the harness's tools would be a second connection as the same agent. When the CLI exits, however it exits, the live credential is filed. |
| `login -save` | Files the live credential and stops. No login is run. |
| `login -restore` | Puts the filed credential back as the live one and stops. |

Each form prints one line saying what it did: filed, already current,
restored, or nothing to restore. With no credential to file, the command
fails. On a gateway there is no login to run or file, and the command fails
saying so.

The `-config` flag must come before the word `login`.

## statusline

The CLI's statusline hook. It reads the CLI's JSON from standard input,
writes the session file and prints the line the CLI shows. All of it is
described in
[the statusline hook and the session file](session.md#the-statusline-hook-and-the-session-file).

It takes one optional flag, `-state`, naming the state directory. Input
that is not JSON makes it fail and write nothing. It also fails when there
is no way to tell where the state directory is.

## mcp

The tool bridge. The CLI starts it as its one tool server. It forwards the
tool list and every tool call to the running core over the socket named by
its required `-socket` flag. It holds no state. What it forwards is in
[the tool bus](tool-bus.md#the-bridge).

Towards the CLI the bridge is a server of the Model Context Protocol, the
open standard published at <https://modelcontextprotocol.io/specification>.
That side is fixed by the protocol.

| What | Value |
|---|---|
| Transport | The protocol's stdio transport: one JSON-RPC 2.0 message on each line, requests on standard input and answers on standard output. Nothing else is written to standard output. |
| Revision | `2026-07-28` is the newest the project speaks. It also accepts `2025-11-25`, `2025-06-18`, `2025-03-26` and `2024-11-05`, and uses the newest one the CLI offers, as the protocol's version negotiation describes. |
| Server name and version | `harness`, and the command's version |
| What the bridge must answer | `initialize` and the `initialized` notice, `ping`, `tools/list` and `tools/call`. The tools capability is the only one it needs to declare. It offers no prompts and no resources. |
| A tool in `tools/list` | Its name, description and input schema, exactly as the tool bus gave them |
| A `tools/call` result | One content item of type `text` holding the answer, with `isError` set when the tool bus reported the call as failed. A call that could not reach the core at all is answered the same way, as a failed tool result with the reason as its text. It is never a protocol error. |

The caller's identity is taken from the `HARNESS_AS` environment variable,
which is unset for the primary and set for a specialist. With no socket
named, or with nothing answering on it, the bridge fails at start.

## version

Prints the command's name and its version on one line. The version is the
short form of the source revision the program was built from, marked when
the source tree had uncommitted changes. When that is not known it is the
release version, and failing that the word `dev`.

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Role question limit | 20 s | How long doctor waits for the judge's answer, and for the writer's. It is longer than any budget `run` gives a role, so a slow answer still counts. | not recorded |
| Version request limit | 5 s | How long doctor waits for tmux and for the CLI to print a version | not recorded |
| Status call limit | 10 s | How long `status` waits for the running harness | not recorded |
| Revision length | 12 characters | The short form of the source revision in the version | not recorded |
