# The tape

Part of the [harness specification](../SPEC.md#the-tape).

The tape is a record of what happened, one line for each event, so that a
particular exchange can be replayed later and not just an exchange like it.
It is a table in [the store](store.md#the-tape-as-stored). Nothing searches
it and nothing on the message path waits for it. A tape is not worth an
outage, so a line that cannot be written is dropped and counted.

## Turns

A turn is one exchange. It opens when a message arrives, and opening a turn
is the only thing that starts one. Whether a message is worth searching for
is a different question from whether it is a new exchange, so a message too
short to search still opens a turn.

- Turn numbers are one counter across every chat, starting at 1.
- At start the counter carries on from the highest number on the tape. If
  the tape is stopped and started again in one process, it carries on from
  the larger of the table and its own count, because a turn can be opened
  before any line for it is written. A number must mean one exchange for
  ever.
- A line belongs to the turn its writer names, or else to the turn that is
  current when it is written. A reply can belong to an exchange that another
  message has opened since, so the conscience and the searches name their
  turn.
- Turn 0 is the background. A background job (the pulse, instinct, the
  consolidator, and any judge call they make) writes its lines with turn 0
  and its own name, so its work is never filed as part of an exchange it
  was not in. The names are `pulse`, `instinct` and `consolidator`.
- A specialist is in the background too. What it does through memory (a
  search, a write, a review of its own words, a wake it answers, and the
  judge calls and conscience lines inside them) is written with turn 0
  under its caller identity, such as `specialists:ci`. A line a
  specialist's call names a turn for still goes in turn 0. A wake answered
  with no caller on the call is filed under the wake's owner.
- Every writer shares one queue and one turn counter, so the lines of all of
  them are written in the order they were made.

## Lines

Each line has a number, a turn, a time, the name of a background writer or
nothing, a kind, and a set of named fields. The time is the moment the line
was written, except on a `message` line, which carries the time the message
was sent.

These are the kinds of line. Every kind but `sent` is in files the older
store wrote, with the field names given here, and readers depend on those
names. `sent` is newer, and no file the older store wrote holds one. Times
in milliseconds are whole numbers.

| Kind | Written by | When | Fields |
|---|---|---|---|
| `message` | Recall, for the core | A turn opens | `text` (the start of the message), `where` (the chat id up to its first colon), `chat_id`, `from_operator`, `sender` |
| `search` | Recall | Every unasked or asked search that reached the store | `query`, `unasked`, `judged_by` (`judge`, `distance` or `rank`), `ms`, `offered` (a count), `hits`, and `chat_id` on an unasked search |
| `review` | Recall, for [the conscience](conscience.md) | Every review of a draft | `draft` (the start of it), `verdict`, `ms`, `chat_id`, `objections` (each with `how`, `guideline` and a `score` when it has one: the voice score out of 3 for a voice objection, and the judge's probability for any other), and `silent_for_ms` when known. When the draft had [sources](conscience.md#sources-and-the-record), also `sources` (redacted and cut to 2,000 bytes), `recorded` (whether a record was read) and `borne_out` (the borne-out score to three places, when there is one) |
| `sent` | The core | Reviewed words went out: a reply, an edit, or the caption or text of a channel tool that speaks, which may name no chat | The chat, when there is one, and the start of the draft. See [which drafts went out](#which-drafts-went-out). |
| `write` | Recall | Every `remember` and every accepted proposal | `written` (ids), `older_than_stored` (ids of writes not made), and `proposal` (its number) when it came from one |
| `wake_done` | Recall | A wake is answered | `wake`, `outcome` |
| `judge` | The judge line, below | Every judge call that was made | Below |
| `wake`, `would_chase` | [The pulse](pulse.md) | A wake is made, or a chase is held back | Under [tape lines](data.md#tape-lines) |
| `disagreement`, `prefrontal_gate`, `prefrontal` | [The conscience](conscience.md) | The store argues with a draft, and the claim check runs | Under [tape lines](data.md#tape-lines) |

Each entry of `hits` on a `search` line is one candidate that was
considered, whether or not it was kept:

| Field | Meaning |
|---|---|
| `id`, `kind`, `title` | The record |
| `kept` | Whether it was offered or returned |
| `relevance` | The judge's probability for it, to three places. Present only for a candidate the judge answered for. |
| `distance` | To four places. Present only when the vector half found it. |
| `held` | Why a candidate that passed was not offered: `given`, `repeat`, `limit` or `budget` |

### Which drafts went out

A `review` line says a draft was checked. It does not say the draft reached
anybody. After a send succeeds, the core writes a `sent` line in the turn
the reply answers. It names the reviewed draft that went out: the chat, and
the start of the text as its `review` line holds it, so a reader can pair
the two.

| What happened to the draft | `review` line | `sent` line |
|---|---|---|
| Reviewed and sent | Yes | Yes |
| Checked with the conscience tool and not sent | Yes | No |
| Stopped by the conscience | Yes | No |
| Reviewed, and the send failed | Yes | No |

A reply is a draft with a `sent` line. The reply of a turn is the last one,
with one exception. A `sent` line with no chat, from a channel tool that
sends to a person and not to a chat, is the turn's reply only when nothing
in that turn was sent to a chat. Taken last-wins, a direct message sent
after the answer stood as the answer, and instinct filed it as said to the
room.

A `sent` line is filed under the turn its review was filed under, an edit's
as a reply's: the turn open in that chat, or the one the chat was left
with, and otherwise the current turn. So an edit made while a turn is open
in its chat counts as a reply in that turn, whichever message it changed.

The field names of a `sent` line are the rebuilder's choice. It has to hold
the chat and the start of the draft, cut to the same length as the `draft`
of a `review` line.

A tape written before `sent` lines existed has none. Its turns are read the
old way, so that nothing already on the tape loses its reply:

1. Find the first `sent` line on the tape.
2. For a turn older than that line's turn, or for every turn when there is
   no `sent` line at all, the reply is the turn's last `review` line whose
   verdict is not `stop`.
3. From that turn on, only `sent` lines count.

## Redaction

Every text in every field of every line, however deeply nested, is passed
through one pattern before it is written, and each match is replaced with
`[redacted]`. The [pattern](exact-text.md#tape-redaction-pattern) matches the
shapes of common credentials and nothing else. It does not read meaning.

It is done by the tape and not by each writer. The tape is written before
any verdict, so a draft the conscience stops for carrying a key has already
been taped, and a writer that forgot would put the key on disk. The writer's
own copy of the fields is not changed.

## Writing

1. A line is put on a bounded queue and the writer returns at once.
2. If the queue is full the line is dropped and a counter goes up. A warning
   is logged for the first drop and then for every hundredth.
3. One worker takes a line from the queue, gathers any more that arrive
   within a short window, up to a batch size, and writes them in one
   transaction under a clock.
4. A batch that fails to write is logged and lost.
5. A flush writes everything queued and returns when it is on disk.
6. Stopping the tape writes what is queued. A line written while the tape is
   stopped is written straight to the store, so a one-shot command still
   leaves a record.

## Who reads it

| Reader | What it reads |
|---|---|
| [Instinct](instinct.md) | The turn index, to find exchanges worth keeping. It takes a turn's reply from its `sent` lines. |
| [The pulse](pulse.md) | The newest lines, to find loose ends. It reads replies from `sent` lines. |
| The operator, from the store file | Anything. The file is plain SQLite. |

The turn index is one row for each of the newest turns, read whole: the
turn, the time of its first line, the message, where it came from, the chat,
whether the operator sent it, the sender, how many records were offered and
how many candidates were considered, how many asked searches ran, the
verdict of the last review, the reply ([the turn's reply](#which-drafts-went-out)),
and the ids written. The message comes from the `message` line and not from
the search it set off, because a short message never sets one off.

The store offers reads by turn, by newest lines and by newest whole turns.
See [the store](store.md#the-tape-as-stored). Nothing reads the tape from a
mark. Instinct keeps a turn number as its mark and reads whole turns, because
a turn's lines go on arriving after its message, and the pulse needs every
reply inside a window of time.

## The judge line

Every call to [the judge](judge-and-writer.md), whichever driver answers,
leaves one `judge` line. It goes in the current turn, or in turn 0 under the
job's name when a background job made the call, or in turn 0 under a
specialist's caller identity when the call was made for a specialist. A
driver never has to know about the tape. It only reports the tokens the
provider counted.

| Field | Meaning |
|---|---|
| `kind` | The decision being made. The name the caller gave the call: `relevant` from recall, and `breaks_rule`, `claim` and `same_subject` from [the conscience](conscience.md). For a call with one question and no name, that question's key, such as `owed`, `will_answer`, `contradicts`, `makes_claims`, `keep` or `lasting`. Otherwise `unnamed`. |
| `ms` | How long the call took |
| `answered` | Whether it came back with an answer and no error |
| `questions` | How many questions were asked |
| `about` | The question keys, sorted, up to a limit. A relevance call over many candidates is many ids, and the tape is a record, not a copy. |
| `in_tokens`, `out_tokens` | Tokens as the provider counted them, summed over every request in the call. Left out when the provider said nothing, so a missing count never reads as free. |
| `why` | On a failure: the error, or that the caller's clock ended, or `no answer` |
| `missing` | On an answer: the keys that were asked and not answered |

Nothing is written for a judge that is off, for a call with no questions, or
before the tape exists.

## The roles watch

A run of failed judge or writer calls is told to the operator once by
[the roles watch](judge-and-writer.md#the-roles-watch). It counts calls as
they are made and does not read the tape. The `judge` line above is the
tape's own record of the same calls, with `answered` false and a `why` on
each failure.

## When something is wrong

| Situation | What happens |
|---|---|
| The queue is full | The line is dropped and counted |
| The store cannot take a batch | The batch is logged and lost |
| The highest turn cannot be read at start | Recall does not start |
| A line is written after the tape has stopped | It is written at once, without the queue |
| The judge fails | The `judge` line says why |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Queue | 1,024 lines | Lines waiting for the worker before drops begin. A thousand events of a few kilobytes is a burst no conversation produces. | not recorded |
| Batch | 256 lines or 20 ms | What one transaction gathers | not recorded |
| Write clock | 5 s | Writing one batch | not recorded |
| Drop warning | the 1st and every 100th | Dropped lines that are logged | not recorded |
| Message and draft text | 2,000 bytes | The `text` of a message line, and the `draft` and `sources` of a review line | not recorded |
| Sender | 80 bytes | The `sender` of a message line | not recorded |
| Keys on a judge line | 24 | Question keys listed in `about` | not recorded |
| Turn index size | 20 turns | The turn index when no size is asked for | not recorded |
| Writer name | 80 bytes | The name of a background writer on a line. A specialist's identity is at most 65. | not recorded |
