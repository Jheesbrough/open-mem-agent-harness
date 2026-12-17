# The store

Part of the [harness specification](../SPEC.md#the-store).

The store is one SQLite file. It holds the records, a full-text index over
the same rows, a vector index of their embeddings, the waits and wakes of
[the pulse](pulse.md), the proposals of [instinct](instinct.md),
[the tape](tape.md) and the re-offer memory of [recall](recall.md). It is one
file so that the vector index cannot drift from the records it indexes.

The file is a fixed format, because existing data has to open. The schema is
given word for word under [the store file](data.md#the-store-file). This file says what each
piece means and how it behaves.

The store never calls a model. A write never waits for an embedding, and the
boot pack is read with no embedding, no ranking and no model, so that a boot
that goes wrong can be reasoned about.

## The file

- SQLite with the FTS5 extension and the sqlite-vec extension loaded on every
  connection.
- Write-ahead logging, so readers run beside the one writer. Normal
  synchronous mode.
- A connection waits on a lock for a fixed time before it gives up.
- Every transaction that writes takes the write lock when it begins. A check
  made inside one (is the stored record newer, does this parent loop, is this
  proposal still pending) then holds until the commit.
- A small fixed pool of connections.
- An empty or blank path is refused. SQLite would open a temporary database
  that vanishes with the process.
- The characters `?`, `#` and `%` in the path are escaped for the file URI.
  Nothing else in the path is changed.

A snapshot is a copy of the file at one moment, for a command that measures
a store and must not be able to change it. The file is opened read only,
so it may be one a running harness has open, and copied whole into a new
file that must not exist yet. The copy keeps every row number, since both
indexes join on them. It is then opened like any store, older files brought
forward and all, and the original is never written.

## Records

A record is one row of `memories`.

| Field | Meaning |
|---|---|
| `id` | Text chosen by the writer. Stable and meaningful, so writing the same thing again updates it. Leading and trailing spaces are trimmed. No other rule. |
| `kind` | Free text. It decides the branch, the search weight and whether the record boots. Not checked against a list. |
| `title` | Optional, one line. Searched at twice the weight of the body and embedded with it. |
| `body` | The text. Limited in length, counted in characters. |
| `source` | Free text, such as a link to where it happened. |
| `updated` | When this version was written. |
| `created` | When the record was first written. Set once. |
| `superseded_by` | Null for a live record. Otherwise the id of the record that replaced it. |
| `meta` | A JSON object of anything else. |
| `space` | The branch. |
| `parent` | Null, or the id of the one larger record behind this one. |
| `written_at` | When the row was last written, as Unix seconds. |
| `embedded_at` | When its vector was saved, as Unix seconds. Null means it is waiting for an embedding. |

`superseded_by` and `parent` hold null when there is nothing to name, never
the empty text. A write that gives either as the empty text stores null.
Every query that asks for live records tests for null.

SQLite's own row number for a record is the key that joins it to its
full-text row and its vector row. Updating a record by id keeps the row
number.

Keys in `meta` that the store or recall read:

| Key | Meaning |
|---|---|
| `boot` | A truthy value pins a by-invitation record into the [boot pack](recall.md#the-boot-pack). |
| `specialist` | A non-empty value marks a specialist's role record. |
| `proposal` | The number of the proposal the record was accepted from. |
| `also_from` | Other sources of the record. Never walked. |
| `expires`, `topic` | Used on notes by [instinct](instinct.md) and [the consolidator](consolidator.md). |
| `by` | Which specialist wrote it. Set by the core, see [the specialists](specialists.md). |

A record whose `meta` is not readable JSON still reads, with empty meta.

The text that is embedded, searched as the query for a hint and counted for
tokens is the title, a blank line and the body when there is a title, and the
body alone when there is none.

## Kinds and branches

A record lives in exactly one of three branches. The vector index is split
along them, so a query against one never touches another.

| Branch | Holds | Kinds that land in it |
|---|---|---|
| `main` | Everything written as memory | Every kind not listed below |
| `rules` | The corpus of [the conscience](conscience.md) | `guideline` |
| `context` | Records that exist to be pointed at | `context` |

| Reader | Branches read |
|---|---|
| The asked search | `main` and `rules`, or one branch named by the caller |
| The unasked search | `main` |
| The conscience | `rules` |

`rules` is a branch of its own because a rule must never surface as an
unasked answer, and no threshold can promise that. No default search returns
a `context` record. One is reached through a record that names it as its
parent, or by a search that names the branch.

When a write changes a record's kind so that its branch changes, its vector
is removed from the old branch at once and the record waits for a new
embedding, whether or not its words changed.

Two combinations of kind and id have a meaning of their own:

- A record of kind `project` whose id is all digits is a line of imported
  chat. [Recall](recall.md#choosing-what-to-offer) asks more of it.
- A record whose id begins `identity:specialists/`, or whose `meta.specialist`
  is set, is a specialist's role record. [The specialists](specialists.md)
  keep that mark on a role record with any other id. One role record serves
  every purpose: it is the root of the specialist's
  [scoped boot](recall.md#the-scoped-boot-for-a-specialist), the default
  parent of what it writes, the record whose children say whether it holds a
  goal, and what the primary's boot leaves out.

## Parents

A record has at most one parent, so the links form chains and never a graph.

A write that names a parent is checked inside its transaction:

1. Start at the named parent and walk upward, one parent at a time.
2. If the walk reaches the record being written, or any record already
   visited, refuse the write and say which record it looped back through.
3. If the walk goes past the depth limit, refuse the write and say so.
4. If a record on the walk does not exist, stop. The write is allowed. An
   importer writes lines before their session as often as after.

So a record can have as many ancestors as the depth limit and no more. The
check walks upward only. A record that already has records under it can be
given a parent, and those records are not checked again, so every read that
walks a chain sets its own bound.

A write that names no parent keeps the parent the record already has. A
write cannot remove a parent.

## Ids and times

Record ids are text. Proposals, waits, wakes and tape lines are numbered by
the database. Turn numbers on the tape are one counter across every chat.

Three time shapes are in use. Each is compared as text in queries, so every
writer has to use the right one.

| Shape | Used for |
|---|---|
| `YYYY-MM-DDTHH:MM:SS`, UTC, no zone suffix | `updated` and `created` on records, the time on a tape line, the times on a proposal |
| `YYYY-MM-DDTHH:MM:SSZ`, UTC with the letter Z | Every time on a wait or a wake, and the end of a quiet window |
| Unix seconds as a decimal number | `written_at`, `embedded_at`, and the times in the re-offer memory |

A time given by a caller, on a write, an import or a wait, is read in one of
the forms below and stored in the shape its column uses. This table is the
one list of what is accepted.

| Form | Example | Notes |
|---|---|---|
| Date, `T`, time to the second, an offset or `Z` | `2026-09-19T08:00:00+02:00` | Converted to UTC. Fractional seconds are allowed. |
| Date, `T`, time to the second, no offset | `2026-09-20T10:00:00` | Read as UTC. Fractional seconds are allowed. |
| Date, `T`, time to the minute | `2026-09-20T10:00` | Read as UTC |
| Date, a space, time to the second | `2026-09-20 10:00:00` | Read as UTC. No offset and no fraction. |
| Date, a space, time to the minute | `2026-09-20 10:00` | Read as UTC. No offset. |
| Date alone | `2026-09-20` | Its midnight, UTC |

Fractional seconds are cut, not rounded. Leading and trailing spaces are
ignored. Anything else is refused. It is refused, and not stored as given,
because one stray shape would sort wrongly against every other record from
then on. `2026-09-19T08:00:00+02:00` is stored as `2026-09-19T06:00:00`.

An id that is 17 to 20 digits is read as a Discord message id, which carries
its own creation time. Each time the file is opened, every such record has
`created` set from its id when the two differ. A write does not do this. A
record written under such an id keeps the `created` it was given until the
next open. The rule exists for records imported from Discord. A store with
no such ids is not touched by it.

## Writing a record

A write is one of two kinds.

| Kind | Who makes it | What a field left out means |
|---|---|---|
| A whole write | An import, an accepted proposal, and every part that writes a record of its own | The field becomes empty. The parent and the creation date are still kept. |
| A correction | The `remember` tool, under an id that already exists | The field keeps its stored value |

Both go through the same checks. One transaction, in this order:

1. Refuse a body over the length limit. It is refused and not cut, because a
   cut record looks complete and has lost its ending, where the conclusion
   usually is.
2. Read `updated` and `created` into the store's shape. Refuse either if it
   cannot be read.
3. If the write has no `updated`, use now. The boot pack orders by this
   field, and a record without it reads as undated.
4. Read the stored record with this id, if there is one.
5. For a correction, fill in what the write left out from the stored record:

   | Field | In a correction |
   |---|---|
   | `kind`, `title`, `source`, `parent` | Left out or empty keeps the stored value. Given replaces it. |
   | `meta` | Merged over the stored meta key by key. A key that is given replaces that key. A key given as null is removed. A key not given is kept. |
   | `body` | Always given |

   Every step after this one sees the filled record.
6. If the write itself named a parent, run the parent check. A parent kept
   from the stored record was checked when it was written and is not checked
   again.
7. If the stored record has an `updated` later than the write's, make no
   change and report that the write was older. Equal times are written. This
   is not an error.
8. If the stored record is superseded, refuse the write unless it carries the
   same `superseded_by`. See [Supersede and revive](#supersede-and-revive).
9. Work out the branch from the kind. If it differs from the stored record's
   branch, remove the old vector.
10. Insert, or update by id. On an update:

    | Field | Becomes |
    |---|---|
    | `kind`, `title`, `body`, `source`, `updated`, `meta`, `space` | The write's values, after the fill in step 5 for a correction |
    | `created` | Kept, unless it was empty |
    | `superseded_by` | Kept if set, otherwise the write's |
    | `parent` | The write's if it names one, otherwise kept |
    | `written_at` | Now |
    | `embedded_at` | Set to null if the record changed branch, or its title or body changed. Otherwise kept. |

    On an insert, `created` is the write's, or else its `updated`, and
    `embedded_at` is null.
11. After the commit, if the write's kind or the stored kind is `guideline`,
    the stamp the conscience watches for changed rules moves.

The size and date checks can also be run alone, without the database, so a
caller can refuse a whole batch before writing any of it.

Writing the same words again does not ask for a new embedding.

## The write hint

When a record is written under a new id, the answer may name an existing
record it sits close to, so the agent can correct that record by its id
and not leave a duplicate. The hint comes after the write and never replaces
it.

1. Skip the hint unless the embedder already has its model loaded. A cold
   load would make a write wait on a model. Only the in-process driver can
   be unloaded. The other two drivers always count as loaded.
2. Under one short clock, embed the record's text as a passage.
3. Run the [hybrid search](#hybrid-search) with the record's title, a blank
   line and the start of its body as the words, that vector, the full
   candidate count as the limit, the record's own kind as the only kind, and
   the record's own branch.
4. Of the results that are another record, were found by the vector half
   and are at or under the hint distance, take the closest.
5. Hand back its id and title, the distance, and the cosine similarity,
   which for unit vectors is 1 − d²/2. The `remember` tool prints the id,
   the title and the distance.

If any step fails or the clock runs out there is no hint. The write has
already landed.

## Supersede and revive

Replacing a record sets `superseded_by` on the old one. A superseded record
is left out of search and out of the boot pack. It stays readable by id.

| Operation | Behaviour |
|---|---|
| Supersede a record by another | Sets the field if it is empty or already names the same replacement. An id that names nothing is an error. A record another has already replaced is an error that names the first replacement, which stands. |
| Supersede only if unchanged | The same, in one statement, only while the record is live and still has the body and the `updated` the caller read. Reports whether it happened. A correction written in between is kept and not hidden. |
| Revive | Clears the field. An id that names nothing is an error. A live record is left as it is. This is the only way back. |
| A write to a superseded record | Refused, naming the record that took over, unless the write carries the same `superseded_by`. That case is a re-import of the hidden record and lands hidden. |
| A write that carries `superseded_by` to a live or new record | Lands, and the record is hidden from then on. The id it names is not checked. |

A write never clears `superseded_by`. A correction to a hidden record would
be hidden with it, and clearing the flag on the way would undo a supersede
nobody meant to undo.

Superseding or reviving a `guideline` moves the stamp the conscience watches
for changed rules, as a write to one does. Superseding or reviving any other
record leaves the stamp alone, so a consolidator sweep does not have the
rules read again.

How records are merged, and what a merged record says about where it came
from, is in [the consolidator](consolidator.md).

## What is never deleted or rewritten

- Nothing deletes a record. A record that is wrong is superseded or
  corrected.
- `created` is never changed by a write once set. The rule for Discord
  message ids at open is the one exception.
- `superseded_by` is never cleared by a write.
- Proposals are never deleted. Accepted and dropped ones stay, so what
  instinct proposes can be counted against what survives.
- Tape lines are never changed or deleted.

The body of an existing record changes only through these writers:

| Writer | When |
|---|---|
| The agent, with `remember` under an existing id | A correction |
| The agent, accepting a proposal under an id that already exists | A whole write over that record |
| An import, under an existing id with a later date | A whole write |
| [The consolidator](consolidator.md)'s daily fold | It rewrites the home record and keeps the body it replaced. It may put that body back. |
| [The conscience](conscience.md)'s seed at start | Only a seeded rule that is still word for word what was last seeded |
| [The specialists](specialists.md) | A role record, when a retired specialist is added again with a new brief |

Nothing else rewrites a body. Superseding, reviving, the embed queue and the
steps at open leave bodies alone. A merge writes a new record and hides its
inputs.

## The embed queue

A record whose `embedded_at` is empty is waiting. A background worker wakes
on a fixed interval and drains the queue:

1. Read a batch of waiting records, oldest write first.
2. Embed their texts as passages in one call, under a clock for the batch.
3. If the embedder returns a different number of vectors than texts, stop
   with an error.
4. For each record, save the vector only if the record's text is still the
   text that was embedded. Saving removes any vector for that record in any
   branch, inserts the new one in the record's branch and sets `embedded_at`.
   A record rewritten while its old words were at the model stays waiting.
5. Repeat until nothing is waiting.

An error ends that drain and is logged. The next tick tries again. Two
drains at once are safe.

Until its first drain a new record can be found only by its words. After an
edit that keeps the branch, the old vector goes on answering until the new
one is saved.

## Hybrid search

Two searches are fused by rank. An embedding finds the thing nobody named,
and only exact text finds a model number.

Inputs: the words, an optional vector, a limit, an optional list of kinds,
whether to include superseded records, an optional largest distance, and the
branches to read.

1. Vector half, when there is a vector: ask the vector index for the nearest
   candidates in the chosen branches. With more than one branch the index
   may give the candidate count for each. Put them in one list, nearest
   first, and do not cut it. A record's rank is its position in that list,
   from 1. Keep each one's distance.
2. Text half, when the words give a query: match the full-text index within
   the chosen branches, best first by BM25 with the title weighted over the
   body, up to the candidate count. A record's rank is its position, from 1.
3. The full-text query is built from the words: split on every character
   that is not a letter or a digit in Unicode's sense, so `naïve` is one
   piece, drop pieces of one byte, put each piece
   in double quotes and join them with `OR`. `what's the widget's cost?`
   becomes `"what" OR "the" OR "widget" OR "cost"`. Punctuation is dropped
   because the full-text engine reads an apostrophe or a hyphen as syntax.
4. For every record either half found, vector finds first: drop it if it no
   longer exists, if kinds were given and its kind is not among them, or if
   it is superseded and superseded records were not asked for. These filters
   run after the candidates are fetched, so a filtered record still took a
   rank.
5. Score = (the sum, over the halves that found it, of 1 ÷ (60 + rank)) ×
   the weight of its kind.
6. If a largest distance was given, drop every record with no distance or a
   greater one. A record found only by its words has no distance, so it
   cannot pass.
7. Sort by score, highest first, ties by id. Return up to the limit.

Each result carries the record, the score, which halves found it, and the
distance when the vector half found it.

Distance is the straight-line (L2) distance between two unit vectors, from 0
to 2. It is not a cosine distance. Every distance threshold in the system is
written in this measure: the floor of the unasked search in
[recall](recall.md#numbers), the hint distance here, and those of
[the conscience](conscience.md) and [the consolidator](consolidator.md).

Weights by kind. A kind not listed has weight 1.

| Weight | Kinds |
|---|---|
| 1.30 | `identity`, `standing-limits`, `standing-working`, `standing-craft` |
| 1.25 | `goal`, `open-work`, `people-summary`, `projects-summary` |
| 1.20 | `journal-summary`, `memory` |
| 1.15 | `reference`, `person` |
| 1.10 | `index` |
| 1.00 | `guideline` |
| 0.95 | `journal` |
| 0.90 | `doc` |
| 0.60 | `project` |

A record somebody sat down and wrote beats a line typed in passing, and a
summary beats the thing it summarises.

## Other reads by vector

For [the conscience](conscience.md) and [the consolidator](consolidator.md):

| Read | Returns |
|---|---|
| Nearest in one branch | Asks the index for the given number of closest records to a vector in one branch, then drops superseded ones unless they were asked for. Nearest first, with distances. Fewer than the number can come back. It does not ask again to make up the number. |
| Neighbours of a record | The same read around a stored record's own vector, in its own branch, asking for one more than the number and dropping the record itself. Only its own branch, because a note and a rule can sit close together and one must never supersede the other. |
| A record's vector | The stored vector, or nothing if it has none yet. |
| Everything embedded | Every live record that has a vector. |

## Open and children

Opening a record returns it and up to a given number of records above it,
nearest first. The number is capped at the depth limit, and a number below
zero means the record alone. The walk stops quietly at a parent that does not
exist. An id that names nothing returns nothing.

A card describes a record's parent without its body: id, kind, title, size
in tokens and whether it has a parent of its own. When the parent id names
nothing, the card says it is missing.

The children of a record are the live records that name it as their parent,
one level only, ordered by the boot order of their kinds and newest first
within a kind, with records of the same date by id, lowest first. A parent
that names nothing has no children, which is not an error.

## Proposals

A proposal is a record [instinct](instinct.md) thinks is worth writing,
waiting for the agent to keep or drop it. Proposals have a table of their
own. A row there is in no index that anything searches, so a proposal cannot
be offered, cannot argue with a draft and cannot boot.

| Step | Behaviour |
|---|---|
| Propose | Refuses a body over the length limit. Stores the suggested id, kind, title, body, source and meta, with state `pending`. The date of the exchange it came from and the suggested parent ride in the meta as `when` and `parent`. |
| List | One state, oldest first, so a review starts where it left off. |
| Accept | One transaction. The proposal must exist and be pending. The record is written through the normal write path with the suggested id and kind, or ones the caller gives, and the proposal's title and body, or ones the caller gives. Its `updated` and `created` are a date the caller gives, or else the proposal's `when`. Its meta is the proposal's without `when` and `parent`, plus `proposal` set to the number. Every refusal of the write path applies, and a stored record that is newer refuses the accept. Then the proposal is marked `accepted` with the time and the id it was written as. |
| Drop | The proposal must exist and be pending. It is marked `dropped` with the time and the reason. |

Accept is one transaction so that two deciders cannot both find it pending
and both write a record. A decided proposal answers a second decision with
what it already is.

## Waits and wakes as stored

The store keeps these rows and decides nothing. The rules are in
[the pulse](pulse.md).

A wait is something left waiting on somebody, with a time: what, who, when
it is due, the turn it came from, its state, whether the agent may chase, and
its owner. An empty owner is the primary. Any other owner is a specialist.

| Wait state | Set when |
|---|---|
| `open` | Written |
| `done` | The wake about it was answered `acted` |
| `closed`, `expired` | A caller ends it. Only an open wait moves. |

A wake is one reason to wake the agent: its kind, the line to paste, a list
of items, when it was made, when it was delivered, the outcome, the agent's
note, whether it was a night wake, and its owner. An item may carry the
number of a wait and a key used to avoid waking twice for one thing.

| Operation | Behaviour |
|---|---|
| Pending wakes | Not delivered and with no outcome, oldest first |
| Mark delivered | Only if not yet delivered. Reports whether it changed anything. |
| Answer a wake | The outcome must be `acted` or `nothing`. Sets the outcome and the note, and the delivered time if it had none. With `acted`, every wait named in the wake's items that is `open` or `expired` becomes `done`. A wait somebody closed while its wake was being written stays closed. A late answer still lands. |
| Expire | Delivered wakes with no outcome and a delivered time at or before one cut-off become `ignored`. Undelivered wakes made at or before another become `stale`. |
| Overdue waits | Open, with a due time at or before now, soonest first |
| Move a wait | Only from a named state, so expiring an open wait cannot reopen one the agent closed |
| Change a wait's due time | Only while open. A closed wait is left alone without an error. |
| Quiet window | One small fact holding the time it ends. Reading it after that time gives none. |
| Counts | Wakes made after a time, whatever became of them. Three counts: every owner's, with nothing left out. One owner's, where the empty owner is the primary, without the regular `beat` wake. All specialists' together, without `beat`. Which count a cap uses is in [the pulse](pulse.md). |
| Woken for a key | Whether any wake since a time carried an item with that key |
| Night wakes | Night wakes of the primary since a time, without the digest itself |

A table of small facts, one value for each key, holds the quiet window and
the marks other parts keep of how far they have read.

## The tape as stored

One row for each line: its number, the turn, the time, the name of a
background writer or nothing, the kind of line, and its fields as a JSON
object. Nothing searches it. What the lines mean is in [the tape](tape.md).

| Read | Returns |
|---|---|
| One turn | Every line of that turn, oldest first |
| The newest lines | The newest so many lines, oldest first |
| The newest turns whole | Every line of the newest so many turns. By turn and not by a count of lines, because a sample of the newest lines loses whichever end was busiest. |
| The last turn | The highest turn number, or 0 |
| The first `sent` line | The turn of the first `sent` line on the tape, or that there is none. See [which drafts went out](tape.md#which-drafts-went-out). |
| Lines of one kind | The newest so many lines of one kind, or all of them, oldest first. [Replay](command-line.md#replay) reads the searches with it. |

## The re-offer memory as stored

One row for each chat, or for each caller whose searches name no chat. A
caller's row is keyed `caller:` and its identity, so it is never the row of
the chat the primary talks to that specialist on, whose id is the same
identity. The
row holds the count of unasked searches the chat has seen, and
a JSON object of what it was offered. Each entry is keyed by record id and
holds the chat's count when it was offered, the time, the judge's score and
whether the judge answered. The score is the judge's own probability,
before any multiplier. When the judge did not answer the score is 0 and the
flag is false. The row also holds when the chat was last touched. A row is written whole. The rule that uses it is in
[recall](recall.md#the-re-offer-rule).

## Opening an older file

Files written by an earlier version of the store have to open, and a file
written here should still open there. There is no version number. Every
open runs the table definitions, each of which does nothing if the table
exists, and then one write transaction that looks at what is there and
brings it forward:

1. Add `space`, `created` and `parent` to the records table if missing.
2. Create the indexes on branch and parent. Where `created` is empty and
   `updated` is not, copy `updated` into it.
3. Set `created` from the id for every record whose id is a Discord message
   id.
4. Give every record with no branch the branch its kind maps to.
5. Create the wait, wake, small-fact, proposal, tape and re-offer tables if
   missing.
6. Add `owner` to waits and wakes if missing. Existing rows get the empty
   owner, which is the primary.
7. If there is no vector index, create it. If there is one with no branch
   column, read every vector out, drop the index, create it with branches,
   and put each vector back under its record's branch. The embeddings are
   carried over and not computed again. Only two columns of the old index
   are read, the record's row number and the vector, so its exact
   definition does not matter. `(minimally tested)`
8. Check which model the vectors came from. See
   [when the model changes](#when-the-model-changes).

Two processes that open the file together do this once. The second waits for
the first and finds nothing left to do.

Additions keep the older store able to open the file. It ignores the tape
and re-offer tables, and never reads `owner`. Beyond that, what the older
store needs of a file is not written down anywhere. A rebuild that only adds
tables and columns with defaults, and changes nothing that is listed as
fixed, is as safe as this one.

Vectors written by the older store were made with a quantised copy of the
same model. Searched with vectors from the full-precision model, distances
move in the third decimal place. That is below the gap between any two
thresholds, so stored vectors are kept.

That holds while the model is the one the older store ran. The older store
does not make the check [below](#when-the-model-changes). After a change of
model, a file opened there again would have the new model's vectors searched
with the old model's, which finds nothing it should, and going back would
mean embedding every record again on that side.

## When the model changes

A vector from one model and a query from another have no meaningful distance.
The search still sorts them and they still pass floors, and nothing reports
an error. So the file records which model made its vectors, as the small fact
`embedding_model`, and every open compares it with
[the model](embedder.md#the-model) the command runs:

1. A file with no name is from before the name was kept, and its vectors
   are bge-small-en-v1.5's.
2. If the vectors are this model's, they stay.
3. If they are another model's, the vector index is dropped and created
   empty, every record is put back in the [embed queue](#the-embed-queue),
   and a warning says which model the vectors came from, which they go to
   and how many there were.
4. The name is set to this model's.

Records, the full-text index and every other table are untouched. Until the
queue has drained, a record is found by its words alone. The drain takes
about as long as embedding the whole store once: seconds for a few thousand
records on a recent processor, minutes on one without the instructions the
in-process driver leans on.

The name says what the command believes it runs. [The probe](embedder.md#the-probe)
is what makes that belief true before any vector is written.

## When something is wrong

| Situation | What happens |
|---|---|
| Body over the limit, a time that cannot be read, a parent that loops or is too deep, a write to a superseded record | The write is refused with an error that says what to do. The wording is under [Store refusals](exact-text.md#store-refusals). |
| A write older than the stored record | Not made. Reported as older, not as an error. |
| A parent that does not exist | Allowed |
| A query vector of the wrong width | An error |
| A vector to save for an id that names no record | An error. Nothing deletes a record, so it is not one that went while it waited. |
| Vectors in the file came from another model | Dropped on open and embedded again. See [when the model changes](#when-the-model-changes). |
| Unreadable `meta` | Read as empty |
| Another writer holds the lock | Wait for the lock time, then fail |
| The embedder fails or hangs during a drain | That drain ends at the batch clock. Records stay waiting. |
| The re-offer rows cannot be read at start | A warning. The memory starts empty, which costs a repeat. |
| Shutting down with calls in flight | Background workers stop first, calls in flight finish, the tape is flushed, then the file closes. |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Embedding width | 384 | Every stored and query vector | The model |
| Candidates | 40 | How many each half of the hybrid search contributes | tuned |
| Fusion constant | 60 | Added to the rank in 1 ÷ (60 + rank). Rank 1 gives 0.0164. | The reciprocal rank fusion paper's value |
| Text weights | title 2, body 1 | BM25 column weights in the text half | not recorded |
| Kind weights | 0.60 to 1.30, table above | Multiplies the fused score. Kind `memory` at rank 1 in both halves scores (1/61 + 1/61) × 1.20 = 0.0393. | measured: over twenty real questions the first hit went from 6 right to 9 and the top three from 12 to 15 |
| Default result count | 5 | A search that gives no limit | not recorded |
| Shortest word | 2 bytes | Pieces of the full-text query shorter than this are dropped | not recorded |
| Body limit | 8,000 characters | Characters in a body, on a write and on a proposal. 3,000 characters of three bytes each pass. | The operator's ruling, set at twice the longest record legitimately written (4,000) |
| Parent depth limit | 4 | Ancestors above a written record, and parents returned by an open | The longest real chain in the system this was ported from |
| Hint distance | 0.55 | L2 distance from the new record to an existing one of its kind. 0.30 gives a hint with similarity 0.955. | tuned (the same band the consolidator considers) |
| Hint words | 1,500 bytes | How much of the body the hint's search uses as words | not recorded |
| Hint clock | 500 ms | The embed and the search for a hint | not recorded |
| Hint rounding | 3 places, 4 places | The similarity and the distance reported | not recorded |
| Queue interval | 2 s | How often the embed worker wakes | not recorded |
| Queue batch | 32 | Records embedded in one call | not recorded |
| Batch clock | 30 s | One embed call for a batch. A local batch takes under a second and one over HTTP a few. | not recorded |
| Lock wait | 5 s | How long a connection waits on a lock | not recorded |
| Connections | 4 | Open connections to the file | not recorded |
| Discord id length | 17 to 20 digits | An id read as a Discord message id | Discord's id format |
| Discord epoch | 1,420,070,400,000 ms, after a shift of 22 bits | Turning such an id into a creation time | Discord's id format |
| Note and reason length | 500 bytes | The note on an answered wake and the reason on a dropped proposal | not recorded |
| Default read sizes | lines 200, turns 20, nearest 5, proposals 50 | Reads that give no size | not recorded |
