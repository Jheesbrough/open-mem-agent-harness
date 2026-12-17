# Instinct

Part of the [harness specification](../SPEC.md#instinct).

Instinct writes things down without being told to. It reads finished
exchanges off [the tape](tape.md), asks [the judge](judge-and-writer.md)
whether each one carries something worth keeping, and has
[the writer](judge-and-writer.md#the-writer) put it into words. It also finds
things left waiting on somebody and hands them to [the pulse](pulse.md).

Its gate is low on purpose, the opposite of the gate on the unasked search. A
redundant record is a cheap problem for [the consolidator](consolidator.md).
A decision nobody wrote down is gone.

Instinct never runs on the path of a reply. It can wait for a batch worth
judging.

## What it reads

An exchange is one turn on the tape: the message that opened it, who sent it
and whether that was the operator, where it came from, the agent's reply, and
the ids of any records the agent wrote by hand during the turn.

The reply is taken from the turn's `sent` lines, and is the last draft in
the turn that went out. A draft that was stopped, a draft that was only
checked through the conscience tool, and a send that failed are not replies.
See [which drafts went out](tape.md#which-drafts-went-out). A turn with no
`sent` line has no reply. The one exception is a tape written before `sent`
lines existed, whose older turns the tape reads the old way.

Before any text goes to the judge or the writer, credential shapes in it are
redacted the way [the tape](tape.md) redacts them. Both roles are models
behind an API.

Instinct keeps two watermarks in [the store](store.md), one for notes and one
for waits. Each is the number of the last turn it has dealt with, so a restart
does not file the same afternoon twice.

A turn is settled once a newer turn has opened, or once it is older than the
settle time. Before that its reply may still be coming. Neither pass reads a
turn that is not settled.

### Finding the turns after a watermark

Both passes need the turns just after a watermark, oldest first, up to the
pass's limit. The tape only hands back its newest turns, so:

1. Ask the tape for as many of its newest turns as the pass's limit.
2. If that reaches back to the watermark, or is every turn there is, take
   the turns after the watermark, oldest first, up to the limit.
3. Otherwise double the number asked for and try again, up to the furthest
   instinct will look back.
4. At that point take what was found. Turns older than that are let go. This
   only happens after a judge has been down for weeks.

The count of unread turns in the loop below is a separate, cheaper read. It
only decides whether a pass is worth starting.

## The loop

Once a minute:

1. Run the waits pass.
2. Count the unread turns: those after the notes watermark among the newest
   60 turns on the tape. The count therefore tops out at 60.
3. Run a notes pass when that count has reached the batch size, or when it
   has reached the smaller fallback batch and the fallback time has passed
   since the last notes pass. The fallback is there so that nothing sits
   unwritten overnight. Its clock starts again when the harness starts.

## The notes pass

A pass takes the turns after the watermark, oldest first, up to its limit.
It stops at the first turn that is not settled and leaves it for the next
pass. A settled turn is dealt with as follows.

| Turn | What happens |
|---|---|
| Message and reply together are shorter than the minimum length | Skipped as too short. The judge is not asked |
| There is no reply, and the message alone reaches the minimum length | Judged on the message alone, with an empty reply |
| The agent wrote a record by hand in the turn | Skipped as already written |
| Anything else | Judged, as below |

The pass stops early in two cases:

- A turn comes back unanswered. The watermark stays before that turn, so it
  is asked about again.
- A write to the store fails. The watermark moves over what landed before
  it, so the retry does not write those twice.

Every other outcome uses the turn up, and the watermark moves past it.

## The gates for one exchange

The gates run in this order. Each score is kept with the result.

| Step | Passes when | No answer | Otherwise |
|---|---|---|---|
| 1. Length | Message and reply together reach the minimum length | | Skipped |
| 2. Writer | A writer is configured | | Skipped. An unanswered turn here would hold the watermark for ever |
| 3. Worth keeping | The judge's answer is at or over the keep gate | Unanswered. One refused call must not lose the exchange | Skipped |
| 4. Established | The answer is at or over the established gate | Unanswered | Skipped as still being worked out |
| 5. Progress report | The answer is under the progress gate | Passes | Skipped as a progress report |
| 6. Writing | The writer returns a record with a body | Unanswered, when the writer's call failed | Skipped, when the writer found nothing |
| 7. Already said | No existing record covers it | Passes | Skipped, naming the record that covers it |
| 8. Size and dates | The store would accept the record | | Skipped. Asking the writer again would get the same record |

The judge sees the exchange as two fields, what the sender said and what the
agent replied, each redacted and cut to a length limit. See
[the exchange state](exact-text.md#instinct-exchange-state).

Steps 3 to 5 are separate questions, and each is its own judge call, made
in order. A step that skips or holds the exchange saves the calls after it.
The keep call's state carries the exchange and the test. The others carry
the exchange alone. Folded into one test the questions measured worse than
either alone. The texts are under
[the keep question](exact-text.md#instinct-keep-question),
[the established question](exact-text.md#instinct-established-question) and
[the progress question](exact-text.md#instinct-progress-question).

The questions ask about people as much as about work: facts about
somebody's life and plans, what happened and when, and decisions,
measurements and corrections. There is one set of these questions. A rebuild
must not add other gate sets or a setting that chooses between them.

The writer is given the redacted message and reply, who spoke, when the
exchange took place, and the topics that notes are already filed under, most
recent first. See [the record prompt](exact-text.md#writer-record-prompt).

The topics are those of note records and of pending proposals. Two that
differ only in case are one topic. They are ordered by the most recent note
or proposal filed under each, and the list is cut to its limit. Pending
proposals count because in propose mode nothing becomes a note until the
agent accepts it, and a backlog would otherwise be filed under a new name
each time.

The prompt names the speaker, so a note about what somebody else said in a
shared room is not written as if the operator said it. Who spoke is what
the tape recorded for the turn. A message that was not the operator's and
carries no name is somebody other than the operator, and is never read as
the operator's because the name is missing.

The time is the turn's own. The writer is told the date through
[a context line](exact-text.md#instinct-context-line-for-the-writer), so it
can turn "yesterday" into a date. The note is dated by its exchange and not
by when the pass ran, which can be hours later. A note has no parent.

### Already said

The check is directional. It asks whether an existing record already covers
the new text, not whether the two are interchangeable.

1. Embed the new body as a passage, not as a search. If the embedder fails,
   carry on without a vector.
2. Run [the store's](store.md) combined search and take the top three
   records. The words searched for are the whole new body. The vector is the
   one from step 1. The search reads the branches the asked search reads,
   takes any kind, and leaves hidden records out. Short-term notes, imported
   chat and guidelines can all be candidates.
3. Take the pending proposals most like the new body. This needs the vector
   from step 1. The newest pending proposals, up to a limit, are embedded in
   one batch as passages, each as its title, a blank line and its body. The
   three with the highest dot product with the new body's vector are taken,
   closest first. Proposals are in no search index, so this is the only way
   to see them.
4. Ask the judge about each candidate in turn, the store's three first and
   then the proposals, one call for each. See
   [the covered question](exact-text.md#instinct-covered-question).
5. The first candidate at or over the already-said threshold declines the
   write, and no further candidate is asked about. A pending proposal is
   named as `proposal:` and its number.

Pending proposals count because a decision mentioned in three exchanges
before anybody looked at the first proposal would otherwise be proposed three
times. The threshold is lower than the consolidator's for the same question.
The consolidator hides a record. This only declines to add one.

### The record

| Field | Value |
|---|---|
| Id | `instinct:` followed by the writer's slug |
| Kind | `note`. A record written unasked is worth searching and not worth reading at boot |
| Title, body | The writer's, with the body redacted |
| Source | Where the turn's message came from |
| Created, updated | The time of the exchange |
| Meta | That instinct wrote it, the keep score, the turn number, the topic, and the horizon |

The slug comes from the content, so two different exchanges can produce the
same one. An id is taken when a live record with a different body holds it,
when any retired record holds it, or when a pending proposal with a different
body holds it. Instinct then tries the id with `-2`, `-3` and so on, and
after a limit falls back to the id, a hyphen and the time now in whole
seconds since 1970. The slug is used as the writer gave it, trimmed of
whitespace at both ends and not otherwise cleaned. The same
body under the same id is the same record and keeps its id.

### Short-term notes

After the gates, the judge is asked whether what the exchange establishes
will still be worth knowing in a month. See
[the lasting question](exact-text.md#instinct-lasting-question).

| Answer | Horizon | Effect |
|---|---|---|
| At or over the lasting gate | Long | The note stays, and may argue with a draft in [the conscience](conscience.md) |
| Under the gate, or no answer | Short | The note gets an expiry time, a few days after the exchange took place |

No answer files the note short term. A note that goes when it should have
stayed is cheaper than one that stays when it should go.

A short-term note is searchable but never argues with a draft. When its
expiry passes, [the consolidator's fold](consolidator.md#the-daily-fold)
decides whether to let it go or fold it into a lasting record. The expiry is
written as UTC with an explicit offset, `YYYY-MM-DDTHH:MM:SS+00:00`, because
the fold compares it as text.

### Proposals against direct writes

`[memory] instinct_mode` decides what happens to a record that passed.

| Mode | What happens |
|---|---|
| `propose` | The record becomes a pending proposal. The agent lists proposals and accepts or drops each through [the tool bus](tool-bus.md) |
| `write` | The record is written to the store directly |

Any other value is refused at start. With the setting left out the mode is
`propose`, because the safe default is the one that writes nothing. Proposals live in their own table in [the store](store.md),
outside every search index, so a proposal cannot be offered by recall, cannot
argue with a draft and cannot appear at boot. A decided proposal is kept with
its outcome, so what instinct proposes and what survives can be counted.

A proposal carries the time of its exchange. An accepted proposal becomes a
record under its suggested id, dated by that time.

## The waits pass

"Back after work", said at nine, should not wait for the afternoon's notes
pass. So the waits pass runs on every tick of the loop.

The first time it ever runs, it sets its watermark to the newest turn and
reads nothing. A wait mentioned three days ago is not something to be woken
for this minute.

It does nothing without a pulse and a writer. Otherwise it takes the turns
after its watermark, oldest first, up to its limit. For each turn, in order:

1. If the turn is not settled, stop.
2. If there is no reply, or the exchange is under the minimum length, the
   turn is used up.
3. Ask the judge whether the exchange leaves something waiting on somebody,
   with a time. See [the waiting question](exact-text.md#instinct-waiting-question).
   No answer stops the pass, and the turn is asked about again next minute.
   An answer under the wait gate uses the turn up.
4. Ask the writer for the wait. A failed call stops the pass without using
   the turn up. Nothing found uses it up.
5. Read the due time as wall-clock time in the operator's time zone and
   convert it to UTC. The writer is asked for `YYYY-MM-DDTHH:MM`. Seconds, a
   space in place of the `T`, and a time that carries its own offset are also
   read. A time that cannot be read uses the turn up, because
   asking again would get the same answer.
6. A due time earlier than the exchange itself is a misreading. No wait is
   made.
7. Decide whether the wait may be chased. All four must hold: the message was
   the operator's, the writer says the operator named the time in their own
   words, the writer says the thing is theirs to do, and the judge's answer
   reached the chase gate.
8. Hand the wait to [the pulse](pulse.md#waits) for the primary: what is
   waited for, redacted and cut to a length limit, on whom, the due time, the
   turn, and whether it may be chased.

The watermark moves to the last turn used up.

## When something is missing, slow or wrong

| Situation | What instinct does |
|---|---|
| No writer | Nothing is proposed and the judge is not asked |
| No judge, or the judge does not answer the keep or established question | The pass stops with the watermark held. The turn is asked about again |
| The progress question is unanswered | The exchange is treated as not a progress report |
| The lasting question is unanswered | The note is filed short term |
| The covered question is unanswered | The candidate is treated as not covering it |
| The writer's call fails | The turn is not used up and the pass stops |
| The search for duplicates fails | Logged. The check goes on with pending proposals only |
| The embedder fails | Pending proposals are not checked |
| The store refuses the record for size or dates | The turn is used up |
| A judge answer is not a finite number | Treated as no answer |

## Numbers

Lengths are in bytes, cut on a character boundary.

| Number | Value | Applies to | Source |
|---|---|---|---|
| Keep gate | 0.4 | The worth-keeping answer must be at or over this. The unasked search offers at 0.8 by comparison | measured, with an earlier wording of the question that asked about work only |
| Established gate | 0.4 | The established answer must be at or over this. A theory in the middle of a hunt scored 0.20 and a measurement 0.49 | measured, with an earlier wording of the question that asked about work only |
| Progress gate | 0.5 | A progress answer at or over this skips the exchange | measured, no figures recorded |
| Lasting gate | 0.5 | A lasting answer at or over this makes the note long term | measured, no figures recorded |
| Already-said threshold | 0.7 | A covered answer at or over this declines the write | tuned |
| Short-term life | 3 days | From the time of the exchange to the note's expiry | tuned |
| Minimum length | 40 bytes | Message and reply together. It filters "kk", not brevity. A short question with a number for an answer is under sixty and worth keeping | measured, no figures recorded |
| Wait gate | 0.6 | A waiting answer at or over this asks the writer | measured, no figures recorded |
| Chase gate | 0.9 | A waiting answer at or over this, with the other three conditions, allows a chase | measured, no figures recorded |
| Settle time | 5 min | Age at which the newest turn counts as settled | not recorded |
| Batch | 15 turns | Unread turns that trigger a notes pass | not recorded |
| Fallback batch | 3 turns | Unread turns that trigger a notes pass once the fallback time has passed | not recorded |
| Fallback time | 6 h | Since the last notes pass | not recorded |
| Loop tick | 1 min | How often the loop runs | not recorded |
| Notes pass limit | 20 turns | Most turns one notes pass reads | not recorded |
| Waits pass limit | 40 turns | Most turns one waits pass reads | not recorded |
| Unread count window | 60 turns | Newest turns looked at when counting what is unread | not recorded |
| Furthest look back | 2000 turns | Widest window used to find a watermark | not recorded |
| Store candidates | 3 | Records asked about in the already-said check | not recorded |
| Pending proposals embedded | 200 | Most pending proposals compared with the new body | not recorded |
| Pending proposals asked | 3 | Closest pending proposals asked about | not recorded |
| Topics offered | 40 | Topics in use handed to the writer | not recorded |
| Id suffixes tried | up to 99 | Before falling back to the time | not recorded |
| Exchange side | 2000 | Bytes of the message and of the reply shown to the judge | not recorded |
| New text | 8000 | Bytes of the proposed body in the covered question | not recorded |
| Wait text | 300 | Bytes of what is waited for | not recorded |
| Wait person | 80 | Bytes of who is waited on | not recorded |
