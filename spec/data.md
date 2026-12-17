# Data

Part of the [harness specification](../SPEC.md#data).

Everything the system stores, and what it holds in memory where losing it
changes behaviour. The tables come first, grouped by where the data lives.
The fixed formats follow: [the store file](#the-store-file), which existing
files have to open in, and [two smaller ones](#other-fixed-formats).

Nothing outside those two sections has a fixed storage format. No other
program reads it, so each row says what must be held and the layout is the
rebuilder's choice.

Every file the harness writes in the state directory is readable by its
owner only. A file that is rewritten is written whole under a temporary name
and moved into place, so a reader never sees half of one and a crash leaves
the last good file.

## In the store

One SQLite file at `[memory] store`. What each piece means is in
[the store](store.md).

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| Records | One row each: id, kind, title, body, source, updated, created, superseded-by, meta, branch, parent, when written, when embedded. See [records](store.md#records) | For ever. Superseded records stay, readable by id | Yes |
| Full-text index | Title and body of every record, stemmed, kept in step by triggers | As long as the record | Yes |
| Vector index | One 384-number vector for each embedded record, split by branch | As long as the record. Replaced when the title or body changes | Yes |
| Seeded rules | Guideline records with a seeded mark and a fingerprint of the body | Until retired by hand | Yes |
| Instinct's notes | Note records with who wrote them, the scores, a topic and a horizon, dated by the exchange | For ever. Short-term ones are hidden by the fold | Yes |
| Merged records | Records with the ids they were merged from and their scores | For ever | Yes |
| Folded records | The home record with its previous body and the ids folded into it | The previous body lasts until the next fold of that record | Yes |
| Hidden records | A record with the id of what replaced it, or the marker `expired` | For ever, until revived | Yes |
| A specialist's role record | A record of kind `identity` whose body is the brief, marked active or retired | For ever | Yes |
| Records a specialist wrote | Ordinary records, filed under the role record by default and stamped with the specialist's name | For ever | Yes |
| Proposals | Suggested id, kind, title, body, source, meta, state, when decided, what it was accepted as, drop reason | For ever, decided or not | Yes |
| Waits | What is waited for, on whom, when due, the turn it came from, state, whether it may be chased, owner. One for each task given to a specialist, and a specialist's own | For ever. A closed or expired wait keeps its row. A task's wait is open until the task is done, withdrawn or retired, or the pulse expires it at the due, and the task outlives its wait | Yes |
| Wakes | Kind, reason, items, when made and delivered, outcome, note, night flag, owner | For ever | Yes |
| Small facts | One value for each key: the end of the quiet window, and the marks and last results other parts keep | Until overwritten or cleared | Yes |
| The tape | One row for each line: turn, time, writer, kind, fields | For ever. Nothing prunes it | Yes |
| Re-offer memory | One row for each chat, or for each caller whose searches name no chat: its count of unasked searches, what it was offered and when, when last touched | The 256 most recently touched chats. An offer leaves when it passes the re-offer window | Yes |
| Turn counter | The number of the current turn | The life of the process | Yes, as the highest turn on the tape |

## Files in the state directory

The directory at `[session] state_dir`, with one directory inside it for
each enabled module.

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| The state directory | A directory, owner only, holding the files below and one directory for each enabled module | For good | Yes |
| The tool bus socket | A Unix socket, owner only | While the core runs. Removed on a clean stop if it is still this run's file | No. A stale one is removed at the next start |
| The tool bus socket's lock | An empty file beside the socket, owner only | For good. It is never removed | Yes |
| The session file | What the CLI last reported through the statusline hook: model id, display name, transcript path, the CLI's conversation id and version, the rate-limit windows and the context window as received, and the time written. The session driver reads the model id, transcript path and rate limits, and the context window once after a start. The rest is for a person reading the file | Replaced on every status line redraw | Yes. The driver reads the last run's file on its first pass |
| The operator's kept choices | A model and an effort level, either of which may be absent. Removed when both are | Until the operator changes them, or recovery drops a model that cannot be served | Yes. They are added to every launch line |
| The filed credential | A byte-for-byte copy of [the CLI's credential file](#the-clis-credential-file) | Until the live credential changes | Yes. Restored into a home that has lost its own |
| The fallback record | The original model, the model fallen back to (absent when no fallback landed), the model families found spent, when it began, and when to try the original again | Until the session is back on the original model | Yes. The loop that goes back starts from it |
| Discord: downloaded attachments | Files in the channel's directory, one folder for each message id, and one for each file fetched by link | A day after the folder was last touched | Yes |
| Signal: received files | Files in the channel's directory, named by attachment id and file name, and sticker pictures named by pack and number | A day after the file was saved | Yes |
| Signal: groups file | Each group the account has seen an allowed person in, by internal id, with its last title | For ever | Yes |
| Signal: identity file | For each learned alias, the other id and the allowlist id it belongs to. The account's own account ids. For each number that has changed hands, the time and who had it before. On load an alias is kept only while the person it points at is still on the allowlist | Until the person leaves the allowlist or the number changes hands | Yes |
| Specialists: saved roster and tasks | One file. The specialists added at run time with the options the tool can set (role id, working directory, model, always, wake interval, never the brief text). The names of configured specialists retired at run time. For every specialist, whether it was running when its state last changed. Holds every task: id, specialist, full text, wait id, when given, due, whether it has landed in the specialist's session, and state (open, stuck, done and closing, ended and closing, as in [a task's states](specialists.md#a-tasks-states)). A task withdrawn while its withdrawal was still waiting to be pasted is kept, ended and closing, with the words of that withdrawal, until the specialist has been pasted them. A done or stuck that was taken and not yet handed to the primary is kept with its task, with the words of the message, until the primary has them. A finished task whose block is in a window that has still to be told is kept the same way a withdrawn one is. An open or stuck task is kept until it is answered done, withdrawn, or its specialist is retired, whatever has become of its wait | Until changed | Yes |
| Specialists: history, one for each specialist | One entry for each message either way: id, who from, text, time. Appended as messages land, and cut back to the last 200 once the file has grown by 800 lines | The last 200 messages | Yes |
| Specialists: session state, one directory for each specialist | The session driver's own files for that session: its session file and kept choices. Beside them, a sum of the instructions file as the specialists last wrote it, by which they know the file is still their own | As the rows above | Yes |
| Specialists: working directory, one for each specialist by default | The instructions file, the boot file, and anything the specialist itself keeps there | Until removed by hand | Yes |

What goes into a specialist's history: tasks and replies from the primary,
peer messages, heartbeat lines (under the wake's id), and the specialist's
own tells. A tell to the primary is kept with its kind prefix. A tell to a
peer is kept in the sender's history with `(to <peer>) ` in front. The
harness's other lines and the boot are not kept. Message ids read `c-<n>`
from one counter for all specialists, which starts past the highest id in
any history.

## Kept elsewhere

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| The boot file | `boot.md` in the session's working directory: the part of the boot that did not fit the paste | Until the next boot, which replaces or removes it | Yes, until that boot |
| Secrets from the operator | One file for each name in `[session] secrets_dir`, holding the value as the channel handed it over: a typed value without the whitespace around it, a file byte for byte | Until replaced | Yes |
| The embedding model's files | The six files of the model, in the model cache directory or in `[memory] model_dir` | Until removed by hand | Yes |
| Keys in the CLI's user settings | The tool server registration, the folder trust for the working directory, the onboarding flag and the statusline hook. Fixed, the CLI's. See [files written before launch](session.md#files-written-before-launch) | Permanent. Rewritten only when they differ | Yes |
| The CLI's conversation | The CLI's own transcript files. Fixed, the CLI's | The CLI's own keeping | Yes. A launch continues the conversation when one exists |
| The running sessions | The primary's CLI process and each specialist's, under the session driver | Until stopped. A specialist's is stopped by the specialists | Yes. They are left running when the harness stops, where the setup allows. At the next start the primary's is attached to, or its conversation is continued from the transcript. A specialist that was running and has work is adopted the same way, with no second boot, and one with no work is stopped |
| Signal: shared folder copy | A copy of a sticker pack being uploaded, readable by the daemon | The length of one upload | No. It is removed whatever happens |

## Held in memory only

None of this is written down. After a restart each starts empty, and the
last column says what that means.

### The core

The per-chat entries with a time limit are dropped when a word next goes out
to any chat. They are not swept on a clock. Each is kept under the chat id
the chat's channel files it under, and moves when the channel files the chat
under another id. See [one chat, one id](channels.md#one-chat-one-id).

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| Open turn, for each chat | When the message was pasted, its message id, its tape turn, its text, whether the room is shared | Until answered, skipped, reacted to, left alone, or replaced by a newer message in the chat | No |
| Left turn, for each chat | The same fields, for the message the session went quiet on, or whose answer was filtered | Until a word goes to that chat, or 7 days | No |
| Last-spoke time, for each chat | A time | 7 days | No |
| Recent sends, for each chat | Up to 8 entries: the call's key, the message it answered, what the agent was told, the verdict note, the time | 10 s each | No |
| Recent lines, for each chat | Up to 6 lines: who, the text, whether it was the agent's | 1 hour after the last line | No |
| Typing indicator, for each chat | When it went up | At most 3 minutes | No |
| Typing plan, for each chat | Whether the message was read and when, and whether the agent has written since | Until the indicator goes up, the plan is replaced or dropped, or 10 minutes unread | No |
| Last wake | The wake's id, its heartbeat line, when it was pasted | Until the agent answers it, or a newer wake | No |
| Last chat pasted | A chat id | While the core runs | No |
| Last filtered notice | A time | While the core runs | No |
| Error turns in a row | A count | Until a turn is served | No |
| Auto-clear state | When the warning was pasted, when the agent last wrote after it, when the window was last cleared | The warning is forgotten when the window drops below the line | No |
| Wake takers | For each owner prefix, the module that takes those wakes, and one listener for answered wakes | While the core runs | No |
| Tool table | Every tool's name, description, argument schema and scope | While the core runs | No. Rebuilt at start |

### The session driver and model health

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| The driver's clocks | When the last paste, the last answer and the last transcript write happened. When a stall was last reported and a dialog key last pressed. The count of exits in the current run of exits | The life of the process | No. They start fresh, and a respawn also clears a waiting paste |
| The driver's last readings | The model id, rate-limit windows and context size last seen | The life of the process | The model, the windows and the context size are read again from the session file. The context size is unknown only when the file holds none, or after a start that asked for a new conversation, until the agent's next turn |
| Model health | The last model that answered. Whether the login is dead, or on a gateway the key was refused. When a limited state ends. When the last recovery, fallback, limit notice and re-login were. Whether a swap, a probe or a re-login is running. The presence last shown. The names with a secret request open | The life of the process | No. There is no last model that answered until a turn is served, and every holdoff starts again |
| A file age check's stuck look | Whether a look at the filesystem has still not returned | The life of the process | No |

### Memory, the conscience, instinct, the consolidator and the pulse

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| Tape queue | Up to 1,024 lines waiting to be written | Milliseconds | No. Flushed on a clean stop |
| Rules cache | The live rules, a version stamp and when it was checked | 2 s between checks | No |
| The consolidator's pass times | When each pass last started in this process | The life of the process | No. The stored clocks remain |
| Instinct's fallback clock | When the last notes pass ran | The life of the process | No. It starts again at start |
| The pulse's check results and timers | The last result of each host check, when checks last ran, when the tape was last read | The life of the process | No. Both run on the first pass after a start |
| Listeners' queues | Wakes waiting to be read by a listener | Until read | No. Rebuilt from the undelivered wakes |
| The roles watch's counts | Failed calls in a row for the judge and for the writer, whether the operator was told, and anything held for the operator | The life of the process | No |

### The Discord channel

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| Message texts | The text last delivered for each message id, for an edit's earlier text | The latest 4,096 messages | No |
| Follow-up window | For each channel, who addressed it and when, and the open window with its end time and the users it covers | 10 minutes for an addresser, 5 minutes for a window | No |
| Sends awaiting their echo | Message ids sent and not yet seen back from the gateway | Seconds | No |
| Looked-up channels, roles and sticker descriptions | What Discord said about a channel, the bot's roles in a guild, and a sticker's description or the time its lookup failed | Channels until Discord reports a change. Roles 10 minutes. A failed sticker lookup 10 minutes | No |
| Open secret requests | A random key for each, the message its button is on, and where the answer goes | Until answered or expired | No, on purpose |
| Forwarded files shown | The attachment id of each file on a forward the agent was shown, with the chats it was shown in, for [the fetch tool](discord.md#fetching-a-forwarded-file) | The latest 1,024 files, and the latest 8 chats of each | No. Fetching the forward's message shows it again |
| Presence | The last status and text Discord accepted | Until changed | No. The core sets it again |
| Last message sent | The chat and id of the bot's most recent message, the watchdog's target | Until the next one | No |
| Access rules | The rules built from the access file and the settings, with the file's bytes as last read | Until the file changes | Read again at start |
| Counters | Connects, disconnects, the time of the last ready, the watchdog's counts and last result | The run | No |

### The Signal channel

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| Chat history | For each chat, the id, author, text and time of each message, and its sticker as a mark apart from the text, the agent's own replies and stickers included. An edit replaces its original | The last 50 messages of each chat | No |
| Message authors | For each chat, the id of each message and the id of whoever wrote it, for naming the target of a quote or a reaction | The last 1,000 messages of each chat | No. A direct message then takes the other person as the author, and a group leaves the quote off |
| Last send time | For each chat, when the agent last sent there | 10 minutes of use | No |
| Display names | The name last seen for a number or account id | Up to 2,000 names | No |
| Membership checks | For each group, when it was last confirmed to hold an allowed person | 5 minutes | No |
| Open secret asks | For each person asked, the ask or its grace period | Until answered, or 10 minutes after expiry | No |

### The console

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| The open secret ask | The one ask waiting on the keyboard, or its grace period. Never the value | Until answered, or 1 minute after expiry | No |
| The terminal's settings | What the terminal's echo was before an ask turned it off | While the ask waits, and through its grace period | No. The echo is put back when the ask is answered, when its grace ends or the console stops |

### The door

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| Senders | For each chat, the sender as cleaned, spaces kept, and when they last wrote | The 256 most recent chats | No. A reply then reads its recipient from the chat id |
| Counters | Accepted and refused requests, the time of the last inbound, and the message id counter | The run | No |

### The specialists

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| Paste queue, one for each specialist | Blocks waiting on a hold, in order, each with what to record when it lands | Until landed, retired, or for a task block the task withdrawn. Survives a stop and start of the specialist | No |
| Wake queue, one for each specialist | Wakes handed over by the core and not yet pasted or given up | Until delivered | No. The pulse hands over again what was not marked delivered |
| Open turns | For each task or ask a specialist has not answered: who asked, since when, whether nudged, whether reported | Until the specialist's next tell or stop, or the task is withdrawn | No |
| Holds | For each specialist, which holds stand, since when, and the notice. For all of them, whether the account hold stands, since when, why, and when a limit error raised it | Until lifted or the specialist stops | No |
| Pending and ignored wakes | For each specialist, the wakes pasted and not answered with their paste time, the run of ignored wakes, and whether the primary was told | Pending is cleared by a stop | No |
| Exit times | The last three exits of each specialist | Kept through a stop | No |
| Clocks | For each specialist: started, last pasted, last spoke, last turn end, last regular-wake look, idle warning, auto-clear warning, answer and last clear | Reset at start or stop | No |
| Start check list | The specialists still to be looked at, each with a not-before time | Until started or found to have nothing to do | No |

## The store file

The store is one SQLite file. Existing files have to open, and a file
written by a rebuild should still open in the older store, so everything
in this section is fixed. The vectors are the exception: they belong to
[one model](store.md#when-the-model-changes), and a file whose vectors
came from another has them made again.

### Connection

- The FTS5 extension and the sqlite-vec extension (`vec0` virtual tables,
  version 0.1.6 or later) are loaded on every connection.
- `journal_mode = WAL`, `synchronous = NORMAL`, a busy timeout, and write
  transactions begun with `BEGIN IMMEDIATE`.

### Records, the full-text index and its triggers

```sql
CREATE TABLE IF NOT EXISTS memories (
  id            TEXT PRIMARY KEY,
  kind          TEXT NOT NULL,
  title         TEXT NOT NULL DEFAULT '',
  body          TEXT NOT NULL,
  source        TEXT NOT NULL DEFAULT '',
  updated       TEXT NOT NULL DEFAULT '',
  created       TEXT NOT NULL DEFAULT '',
  superseded_by TEXT,
  meta          TEXT NOT NULL DEFAULT '{}',
  space         TEXT NOT NULL DEFAULT '',
  written_at    REAL NOT NULL,
  embedded_at   REAL
);

CREATE INDEX IF NOT EXISTS memories_kind ON memories(kind);
CREATE INDEX IF NOT EXISTS memories_pending ON memories(embedded_at) WHERE embedded_at IS NULL;

CREATE VIRTUAL TABLE IF NOT EXISTS memories_fts USING fts5(
  title, body, content='memories', content_rowid='rowid', tokenize='porter unicode61'
);

CREATE TRIGGER IF NOT EXISTS memories_ai AFTER INSERT ON memories BEGIN
  INSERT INTO memories_fts(rowid, title, body) VALUES (new.rowid, new.title, new.body);
END;
CREATE TRIGGER IF NOT EXISTS memories_ad AFTER DELETE ON memories BEGIN
  INSERT INTO memories_fts(memories_fts, rowid, title, body) VALUES('delete', old.rowid, old.title, old.body);
END;
CREATE TRIGGER IF NOT EXISTS memories_au AFTER UPDATE ON memories BEGIN
  INSERT INTO memories_fts(memories_fts, rowid, title, body) VALUES('delete', old.rowid, old.title, old.body);
  INSERT INTO memories_fts(rowid, title, body) VALUES (new.rowid, new.title, new.body);
END;
```

The statements above are the ones run on every open today, and they create
a new file. The table they create has `space` and `created` and has no
`parent`. `parent` is never in the `CREATE TABLE` statement. It is always
added by the `ALTER` below, so in a new file it is the last column, after
`embedded_at`.

An older file's table was created without `space` and `created` as well. In
such a file all three columns were added by `ALTER` and come after
`embedded_at`, in the order they were added. So the order of columns differs
between files. Name the columns in every statement and never rely on their
order.

The statements below are run on open, each only when the column is missing.
After any open a file has all three columns and both indexes:

```sql
ALTER TABLE memories ADD COLUMN space TEXT NOT NULL DEFAULT '';
ALTER TABLE memories ADD COLUMN created TEXT NOT NULL DEFAULT '';
ALTER TABLE memories ADD COLUMN parent TEXT;
CREATE INDEX IF NOT EXISTS memories_space ON memories(space);
CREATE INDEX IF NOT EXISTS memories_parent ON memories(parent) WHERE parent IS NOT NULL;
```

The full-text table is an external-content table over `memories`, keyed by
the implicit `rowid` of `memories`. The text search orders by
`bm25(memories_fts, 2.0, 1.0)`.

### The vector index

```sql
CREATE VIRTUAL TABLE IF NOT EXISTS memories_vec USING vec0(
  space TEXT PARTITION KEY,
  memory_rowid INTEGER PRIMARY KEY,
  embedding FLOAT[384]
);
```

- `memory_rowid` is the implicit `rowid` of the record in `memories`.
- `space` is the record's branch: `main`, `rules` or `context`.
- `embedding` is 384 little-endian IEEE 754 32-bit floats, 1,536 bytes, the
  same bytes sqlite-vec's own float32 serialiser writes.
- The distance is the table's default, L2.
- A file from before branches has this table without the `space` column.
  Its exact definition is not recorded. Only `memory_rowid` and `embedding`
  are read from it, with the same meaning and the same bytes, before it is
  dropped and created again as above. See
  [opening an older file](store.md#opening-an-older-file).

### Waits, wakes and small facts

```sql
CREATE TABLE IF NOT EXISTS waits (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  what        TEXT NOT NULL,
  waiting_on  TEXT NOT NULL DEFAULT '',
  due         TEXT NOT NULL,
  turn        INTEGER,
  created     TEXT NOT NULL,
  state       TEXT NOT NULL DEFAULT 'open',
  chase_ok    INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS waits_open ON waits(due) WHERE state = 'open';
CREATE TABLE IF NOT EXISTS wakes (
  id           INTEGER PRIMARY KEY AUTOINCREMENT,
  kind         TEXT NOT NULL,
  why          TEXT NOT NULL,
  items        TEXT NOT NULL DEFAULT '[]',
  created      TEXT NOT NULL,
  delivered_at TEXT,
  outcome      TEXT,
  note         TEXT NOT NULL DEFAULT '',
  night        INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS wakes_created ON wakes(created);
CREATE TABLE IF NOT EXISTS pulse_state (key TEXT PRIMARY KEY, value TEXT NOT NULL);
```

Added on open when missing, to both tables:

```sql
ALTER TABLE waits ADD COLUMN owner TEXT NOT NULL DEFAULT '';
ALTER TABLE wakes ADD COLUMN owner TEXT NOT NULL DEFAULT '';
```

- `waits.state` is `open`, `done`, `closed` or `expired`.
- `wakes.outcome` is null, `acted`, `nothing`, `ignored` or `stale`.
- `wakes.items` is a JSON list of objects. See [wake items](#wake-items).
- `owner` is the empty text for the primary, or a specialist's identity such
  as `specialists:ci`.
- `pulse_state` holds the keys under [small facts](#small-facts).

### Proposals

```sql
CREATE TABLE IF NOT EXISTS proposals (
  id           INTEGER PRIMARY KEY AUTOINCREMENT,
  suggested_id TEXT NOT NULL,
  kind         TEXT NOT NULL DEFAULT 'note',
  title        TEXT NOT NULL DEFAULT '',
  body         TEXT NOT NULL,
  source       TEXT NOT NULL DEFAULT '',
  meta         TEXT NOT NULL DEFAULT '{}',
  created      TEXT NOT NULL,
  state        TEXT NOT NULL DEFAULT 'pending',
  decided_at   TEXT,
  accepted_as  TEXT,
  note         TEXT NOT NULL DEFAULT ''
);
CREATE INDEX IF NOT EXISTS proposals_state ON proposals(state, id);
```

- `state` is `pending`, `accepted` or `dropped`.
- `meta` is a JSON object. It may hold `when` (the time of the exchange) and
  `parent` (a record id), which the table has no columns for. Both are taken
  out again on acceptance and become the record's dates and parent.
  Instinct's pass always gives `when` and gives no parent, so `parent` is
  present only for a proposal made some other way.
- `note` holds the reason a proposal was dropped, when one was given.

### The tape and the re-offer memory

The older store does not have these two tables and ignores them.

```sql
CREATE TABLE IF NOT EXISTS tape (
  id       INTEGER PRIMARY KEY AUTOINCREMENT,
  turn     INTEGER NOT NULL DEFAULT 0,
  at       TEXT NOT NULL,
  runtime  TEXT NOT NULL DEFAULT '',
  event    TEXT NOT NULL,
  fields   TEXT NOT NULL DEFAULT '{}'
);
CREATE INDEX IF NOT EXISTS tape_turn ON tape(turn, id);
CREATE TABLE IF NOT EXISTS recent (
  room     TEXT PRIMARY KEY,
  turn     INTEGER NOT NULL DEFAULT 0,
  offered  TEXT NOT NULL DEFAULT '{}',
  touched  REAL NOT NULL
);
```

- `tape.runtime` is the name of a background writer, or the empty text for
  the message path. A background writer is `pulse`, `instinct`,
  `consolidator`, or a specialist by its caller identity (such as
  `specialists:ci`), and its lines have `turn` 0. `tape.event` is the
  kind of line. `tape.fields` is a JSON object. See [tape lines](#tape-lines).
- `recent.room` is the chat id, or `caller:` and the caller's identity (such
  as `caller:specialists:ci`) for a search that names no chat. `recent.offered` is a JSON object keyed by
  record id. Each value is
  `{"turn": <whole number>, "at": <Unix seconds>, "relevance": <number>, "judged": <true or false>}`.
  `relevance` is the judge's own probability, before any multiplier. When
  the judge did not answer it is `0` and `judged` is `false`. All four keys
  are always present. `recent.touched` is Unix seconds. A search with
  neither a chat nor a caller uses the empty text as its `room`.

### Times

| Columns | Shape |
|---|---|
| `memories.updated`, `memories.created`, `tape.at`, `proposals.created`, `proposals.decided_at`, and `when` in a proposal's meta | `YYYY-MM-DDTHH:MM:SS`, UTC, no zone suffix |
| `waits.due`, `waits.created`, `wakes.created`, `wakes.delivered_at`, and the values of `quiet_until`, `consolidate_at` and `fold_at` | `YYYY-MM-DDTHH:MM:SSZ`, UTC, with the letter Z |
| `expires` in a record's meta | `YYYY-MM-DDTHH:MM:SS+00:00`, UTC with the offset written out |
| `memories.written_at`, `memories.embedded_at`, `recent.touched`, and `at` in an offer | Unix seconds as a decimal number |

Each text shape is compared as text in queries.

### Values with a fixed meaning

| Where | Values |
|---|---|
| `memories.space` | `main`, `rules`, `context`. The empty text only in a file from before branches |
| `memories.kind` | Free text. `guideline` lands in `rules` and `context` in `context` |
| `memories.meta` | A JSON object. The fields some part reads or writes are under [record meta](#record-meta) |
| `memories.id` | Free text. The ids with a meaning are under [record ids and kinds](#record-ids-and-kinds) |
| `memories.superseded_by` | Null for a live record, never the empty text. The id of the record that replaced it, or `expired` for a record the fold hid as not worth keeping. A write or an import that gives the empty text stores null |
| `memories.parent` | Null for a record with no parent, never the empty text. Otherwise a record id, which need not exist. A write or an import that gives the empty text keeps the stored parent, or stores null on a new record |
| `memories.embedded_at` | Null while the record waits for an embedding |

### Record meta

These fields live in existing stores, so a rebuild that opens one reads and
writes the same names.

| Field | Written by | Value |
|---|---|---|
| `boot` | The agent, through `remember` | A truthy value pins a by-invitation record into the boot pack |
| `by` | The core, on a specialist's write | The specialist's name |
| `specialist` | The specialists, on a role record | The specialist's name. A non-empty value marks a role record |
| `state` | The specialists, on a role record | `active` or `retired` |
| `retired_note` | The specialists, on a role record | The retirement note, when one was given |
| `seeded` | Seeding | `true` |
| `seed_hash` | Seeding | The first 16 hexadecimal characters of the SHA-256 of the body |
| `written_by` | Instinct | `instinct` |
| `keep` | Instinct | The worth-keeping score |
| `turn` | Instinct | The turn number, when there is one |
| `topic` | Instinct | The writer's topic, or null |
| `horizon` | Instinct | `long` or `short` |
| `lasting` | Instinct | The lasting score, or null when the judge did not answer |
| `expires` | Instinct, on a short-term note | When the note stops being worth keeping. Compared as text |
| `merged_from` | The consolidator, on a merge | The two input ids |
| `worth_merging`, `lost` | The consolidator, on a merge | The two scores |
| `also_from` | The consolidator, on a merge | Other source ids. Shown, never walked |
| `previous_body` | The consolidator, on a fold | The home's body before the fold |
| `folded` | The consolidator, on a fold | The ids of the notes folded in, in order |
| `proposal` | The store, on accepting a proposal | The proposal's number |

### Record ids and kinds

| Record | Id | Kind |
|---|---|---|
| A seeded rule | `guideline:{name}` | `guideline` |
| A note from instinct | `instinct:{slug}`, with `-2` and up when taken | `note` |
| A merge | `merged:{first input id}`, with `-2` and up when taken | The first input's |
| A specialist's role record | `identity:specialists/<name>` by default | `identity` |
| The primary's hand-off note | `handoff`, the id the auto-clear warning names | `handoff` |
| A specialist's hand-off note | `handoff:specialists/<name>`, filed under its role record | `handoff` |
| A line of imported chat | All digits | `project` |

An id of 17 to 20 digits is read as a Discord message id, and the record's
`created` is taken from it. A role record's title is `specialist: <name>`.

### Waits

| Wait | Fixed values |
|---|---|
| A task given to a specialist | No owner, since it is the primary's. `waiting_on` is `specialists:<name>`. `what` is the first line of the task, cut to 120 characters with an ellipsis when cut. The task's id is `t-` followed by the wait's id |
| A specialist's own wait | `owner` is `specialists:<name>` |

### Small facts

| Key | Value | Written by |
|---|---|---|
| `quiet_until` | When quiet ends. Absent when there is none | The core, for the pulse |
| `consolidate_at` | When the last sweep started | The consolidator |
| `consolidate_result` | The last sweep's result, as JSON | The consolidator |
| `fold_at` | When the last fold started | The consolidator |
| `fold_result` | The last fold's result, as JSON | The consolidator |
| `instinct_watermark` | The last turn the notes pass dealt with, as a number | Instinct |
| `instinct_waits_watermark` | The last turn the waits pass dealt with | Instinct |
| `embedding_model` | The model the stored vectors came from, as its repository name. Absent in a file from before it was kept | The store, on open |

The two results are free in layout. [The command's `report`](command-line.md#report)
prints them.

### Wake items

Each item in `wakes.items` holds `trigger`, `key` and `why`. When they apply
it also holds `wait` (the wait's id), `chat_id` and `would_chase` (who a
chase would have gone to).

| Reason | `trigger` | `key` |
|---|---|---|
| Overdue wait | `wait` | `wait:{id}` |
| Loose end | `loose-end` | `loose-end:{chat}:{turn}:{time of the reply}` |
| Dirty check | `check:{name}` | `check:{name}:{state}` |
| Digest | `digest` | `digest:{YYYY-MM-DD}`, the date on the operator's clock |
| Beat | `beat` | `beat:{owner}:{time}` |

`wakes.kind` is the items' trigger when they share one, and `batch`
otherwise. The keys are how the pulse knows it has already woken for
something, so they have to stay stable.

- In a loose end's key, `{time of the reply}` is the time of the reply's
  line as the tape stores it: `YYYY-MM-DDTHH:MM:SS`, UTC, no zone.
- In a beat's key, `{time}` is `YYYY-MM-DDTHH:MM:SSZ`.
- In a check's key, `{state}` is the state the check gave. When it gave
  none, the reason is used in its place. When both are empty that part is
  empty and the key ends with the colon.

### Tape lines

Every kind of line and its fields are listed under
[lines](tape.md#lines) and [the judge line](tape.md#the-judge-line). The
lines the conscience and the pulse write hold these fields:

| Line | Written by | Fields |
|---|---|---|
| `disagreement` | The conscience | `record`, `score`, and either `distance` (the whole-draft check) or `claim` (the claim check) |
| `prefrontal_gate` | The conscience | `score`, or null when the judge did not answer |
| `prefrontal` | The conscience | `claims`, `pairs`, `answered`, `contradicted`, `unsure`, all counts |
| `wake` | The pulse | `wakes`, the ids written in a pass |
| `would_chase` | The pulse | `wake`, `wait`, `waiting_on`, `why` |
| `wake_done` | Recall, for the pulse | `wake`, `outcome` |

The `sent` line, which the core writes after a send succeeds, is in no
file the older store wrote, so its field names are free. It holds the chat and the start
of the draft as the turn's `review` line holds it. See
[which drafts went out](tape.md#which-drafts-went-out).

## Other fixed formats

### The CLI's credential file

`.claude/.credentials.json` in the agent's home. It belongs to the CLI. Only
this much is read:

```json
{ "claudeAiOauth": { "accessToken": "<non-empty text>", "expiresAt": 1798761600000 } }
```

`expiresAt` is milliseconds since 1970 and may be absent. The file is copied
and restored as bytes and never rewritten field by field. See
[keeping the credential](login-and-model-health.md#keeping-the-credential).

### The model cache

Fixed by the model's publisher. A directory holding `config.json`,
`tokenizer_config.json`, `vocab.txt`, `modules.json`,
`1_Pooling/config.json` and `model.safetensors`, as published for
`BAAI/bge-small-en-v1.5`. For the ONNX driver, a directory holding
`vocab.txt` and `model.onnx` or `model_optimized.onnx`. See
[the embedder](embedder.md).

### Given in other files

| Format | Given in |
|---|---|
| The CLI's two settings files | [Files written before launch](session.md#files-written-before-launch) |
| The CLI's transcript lines | [Reading the transcript](session.md#reading-the-transcript) |
| The statusline hook's input | [The statusline hook and the session file](session.md#the-statusline-hook-and-the-session-file) |
| The import file | [The import file](command-line.md#the-import-file) |
