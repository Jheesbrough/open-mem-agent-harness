# The consolidator

Part of the [harness specification](../SPEC.md#the-consolidator).

The consolidator keeps [the store](store.md) from becoming a landfill. It
runs on its own clock, so the worth of an old record is never judged at the
moment a new one arrives. It has two passes:

- The weekly sweep hides a record that another plainly replaces, and merges
  two that overlap when [the judge](judge-and-writer.md) agrees and the merge
  loses nothing.
- The daily fold takes the short-term notes that [instinct](instinct.md)
  filed and that have come due, and folds each into the lasting record it
  belongs to, or lets it go.

The worst the consolidator can do is hide a record, which is one flag to
undo. It is never on the path of a conversation.

## The clocks

The consolidator checks its two clocks when the harness starts and then once
a minute.

- The sweep is due a week after it last ran. The fold is due a day after it
  last ran. On a new store both are due at once.
- "Last ran" is the later of the time kept in the store and the time this
  process last started that pass.
- The time is noted in the process before the pass starts. A pass that fails
  is then tried again when its clock comes round, and not on the next tick.
  Retrying every minute would be forty judge questions a minute.
- When a pass finishes without an error, its result is stored first and its
  clock second. A clock with no result behind it would say the pass ran with
  nothing to show. If the result cannot be stored, the clock is left alone and
  the pass runs again after the next start.
- When both are due, the sweep runs first, so a note folds into the record
  the sweep has just settled.
- Only one pass runs at a time. Two passes deciding from the same snapshot
  would land the same merge twice.

The sweep is weekly because two records written days apart need hindsight to
show that they say the same thing. The fold is daily because notes come due
on a date.

## The weekly sweep

The sweep reads every live record that has an embedding, in id order. That
snapshot is what it decides from. It can run as a dry run that reports what
it would do and writes nothing.

### Step one: geometry

No model is involved. For each record that is not a guideline and has not
already been settled in this pass:

1. Fetch its neighbours in its own branch of [the store](store.md), nearest
   first. The store is asked for a fixed number of the nearest records (see
   [Numbers](#numbers)). Hidden records among them, and the record itself,
   are left out, so fewer may come back. Only the record's own branch is
   read, because a note and a rule can sit close together and one must never
   replace the other.
2. For each neighbour not yet settled, in order of distance:
   - If the record replaces the neighbour by the rule below, mark the
     neighbour to be hidden behind the record. The neighbour is settled.
   - Otherwise, if the neighbour replaces the record, mark the record to be
     hidden behind the neighbour. The record is settled. Stop looking at its
     neighbours.
   - Otherwise, if the two are within the consider distance and of the same
     kind, remember the pair as a candidate for the judge. Each pair is
     remembered once.

A newer record replaces an older one without anybody being asked when all of
these hold:

1. They are the same kind.
2. They are within the supersede distance.
3. The older is not already hidden.
4. Both carry an update time, and the newer's is strictly later. Times are
   compared as moments. A time written with a UTC offset and the same time
   written without one are equal.
5. The newer's text, title and body together, is at least the swallow ratio
   times as long as the older's, or the two are within the identical
   distance.

Condition 5 exists because a shorter record is a summary, and a summary that
replaced its source would lose the detail. Text that is identical replaces
whatever its length.

### Step two: the judge

The candidate pairs are sorted closest first. Only a limited number are
considered in one pass, so a store that doubles in size cannot quietly become
a bill. A pair with a member already settled is passed over and does not
count against the limit.

In a pair, the first record is the one whose id sorts first as plain text,
and the second is the other. Wherever a question or the writer's prompt
speaks of record A and record B, A is the first and B is the second.

The newer of the two is the one with the later update time, compared as
moments. A record with no update time is older than one that has one. If
the times are equal, the first record counts as the newer.

For each pair:

1. Ask whether keeping only the newer record would lose nothing. See
   [the same question](exact-text.md#consolidator-same-question). If the
   answer is at or over the surely-same threshold, mark the older to be
   hidden behind the newer and move on. This catches a record that contains
   another but sits far from it because it is much longer.
2. Ask whether one record carrying both would serve better than two. See
   [the merge question](exact-text.md#consolidator-merge-question). This is a
   different question from the first. Asked as one, nothing ever merged.
3. If the merge answer is missing or under the merge threshold: when the
   first answer was given and was under the not-the-same threshold, drop the
   pair without a word. Otherwise list the pair as one to look at, with its
   scores.
4. Ask [the writer](judge-and-writer.md#the-four-operations) to merge the two.
   If there is no writer, or it fails or writes nothing, list the pair with
   that reason.
5. If the merged body is longer than the store's body limit, in characters,
   list the pair with the body for a person to deal with. One overlong merge
   must not end the pass before the hides from step one land.
6. Ask whether anything in either original is missing from the merged body.
   See [the lost question](exact-text.md#consolidator-lost-question). It is
   asked as the fault. Asking whether the merge contains every fact always
   finds a rewording. If the answer is missing or over the loss threshold,
   list the pair with the merged body, so that accepting it is a matter of
   reading and agreeing.
7. Otherwise the merge lands, as below. Both records are settled.

### Step three: hiding

After step two, each hide marked in steps one and two is applied, in the
order it was marked: step one's in the order found, then step two's. Minutes
may have passed, so each is checked again:

- The replacing record must still be live with the body and update time the
  pass read.
- The record to hide is hidden by a single conditional write that succeeds
  only if it is still live with the body and update time the pass read.

If either moved, nothing is hidden and the pair is listed as changed during
the pass. A correction made while the judge was being asked wins, because the
decision was never made about the new text.

A record can replace one record and then be replaced itself in the same
pass. It is only ever replaced after it has done its replacing, so applying
the hides in order lands both. The first record ends hidden behind a record
that is itself hidden. That chain is left as it is and nothing is pointed
again at the last record.

### The result

The sweep's result holds when it ran, how many records it read, how many
pairs of one kind sat inside the consider distance, the records
hidden with what replaced each and the distance, the merges that landed with
their scores, the pairs to look at with their scores, any merged body and the
reason, whether any judge answer was used, and whether it was a dry run. The
pairs to look at are ordered by merge score and then same score, highest
first. The latest result is kept in [the store](store.md).

[The command's `report`](command-line.md#report) prints the latest sweep and
fold results. That is where a person reads the pairs listed for them.

## Landing a merge

The inputs are the pair's first and second records, as defined in step two
of the sweep.

1. Choose the id. Start with `merged:` followed by the first input's id, and
   look at what the store holds under it.

   | Under the id | What to do |
   |---|---|
   | Nothing | Use the id |
   | A live record with exactly this merged body | This is the same merge from a pass that did not finish. Use the id, skip steps 3 to 6, and go on to the hiding |
   | Any other live record | The id is taken. Try the next |
   | A hidden record | A merge that was withdrawn. The id is taken, and nothing is hidden behind it again. Try the next |

   The next id is the same with `-2` on the end, then `-3` and so on.
2. Check the inputs. Both must still be what the pass read. If not,
   nothing is written and the pair is listed as changed.
3. Write the merged record.

   | Field | Value |
   |---|---|
   | Kind | The first input's |
   | Title | The first input's, or the second's when the first has none |
   | Body | The writer's merged body |
   | Source | The first input's, or the second's when the first has none |
   | Update time | The later of the two inputs'. A merge is dated by what it was made from |
   | Parent | See step 4 |
   | Meta | The two ids it was merged from, the merge score, the loss score, and any other sources |

4. Work out where the merge came from. Order the inputs older and newer by
   update time. If the times are equal, the first input is the older.
   - Make a list of sources: the older's parent, the newer's parent, the
     other sources the older already carried in its meta, then those the
     newer carried. Leave out anything empty and either input's own id.
   - The first source in the list is the merged record's one parent.
   - The rest, without repeats and without the parent, are the merged
     record's other sources, kept in its meta. That list is shown and never
     walked.

   For example, input `a` is older, has parent `s1` and already carries the
   other source `x`. Input `b` has parent `s2`. The merge gets parent `s1`
   and other sources `s2`, `x`. If `b`'s parent were `a` itself, the merge
   would get parent `s1` and the other source `x`.
5. If [the store](store.md) refuses the parent because the chain would loop
   or run too deep, the parent is moved to the front of the other-sources
   list and the record is written with no parent.
6. If the write does not land because something newer took the id, nothing is
   hidden.
7. Hide both inputs behind the merge, each with the same conditional
   write as in the sweep. An input that another pass already hid behind this
   merge counts as done.
8. Withdraw if an input moved. If an input cannot be hidden because it
   changed after the merge was written, the merge is taken back. Any input
   already hidden is revived first. Then the merge itself is hidden behind
   the input that moved. In that order, the worst moment in between is a
   duplicate and never a record nobody can see. Leaving the merge live would
   keep text the input no longer says, and the next sweep could not see the
   duplicate because the merge has no embedding yet.

## The daily fold

The fold looks at every live record of kind `note` whose meta carries an
expiry time that has passed, in id order. A record of any other kind is not
looked at, whatever its meta says. It can also run as a dry run.

Where the lost question or the writer's merge prompt speaks of record A and
record B, A is the home and B is the note.

For each note:

1. Ask whether the note is still worth knowing. See
   [the still-worth question](exact-text.md#consolidator-still-worth-question).
   The date given with it is today's date in UTC. With no answer the note is
   left for the next pass.
2. If the answer is under the still-worth threshold, let the note go. It is
   hidden with the marker `expired` in place of a replacing record's id. The
   marker names no record, and [the store](store.md) does not check that a
   replacement exists.
3. Find the note a home. Fetch the note's neighbours as the sweep does, with
   the larger number given in [Numbers](#numbers). Of those, take the first
   few of kind `project` or `memory`, nearest first. Ask the judge about
   each. A note with no embedding yet has no neighbours, so it has no home
   on this pass. See
   [the belongs question](exact-text.md#consolidator-belongs-question). The
   home is the highest answer at or over the belongs threshold. Distance
   alone cannot pick the record. Guidelines, identity, standing and open-work
   records are never a home, because they are edited by hand.
4. With no home, the note waits. It is asked about again on the next pass.
5. Ask the lost question with the home's body as it stands in the place of
   the merged text. If the answer is given and is at or under the loss
   threshold, the home already says what the note says. The note is carried:
   it is hidden behind the home and the home is not changed.
6. Otherwise ask the writer to merge the home and the note, and ask the lost
   question about the result. The note waits if the writer wrote nothing, if
   the answer is missing or over the loss threshold, or if the merged body is
   over the store's body limit. The limit is measured in characters here as
   it is in the sweep and in the store, so a body the store would take is
   never refused for its bytes.
7. Read the home again. If it was hidden, or its body or update time
   changed, the note waits. A correction wins and a retired record stays
   retired.
8. Fold. Write the home with the merged body, dated now, with its previous
   body and the note's id added to its meta. Every other field of the home
   stays as it was: its kind, title, source, parent, creation time and the
   rest of its meta. Then hide the note behind the home.

The home is written before the note is hidden. A crash between the two then
leaves a visible duplicate that the next pass carries. The other order could
leave a note hidden behind a record that does not say it.

If the note changed after the pass read it and cannot be hidden, the home is
put back, provided it still holds the folded body. It is written again as
the record the pass read, body and meta, so the previous body and the note's
id that the fold added go too. The write is dated now, because the store
refuses a write dated before the fold's. A correction to the home made in
between is newer than both and stays.

Only the body before the latest fold is kept. A second fold into the same
record replaces it.

The fold's result holds when it ran, how many notes the judge answered about,
and four lists: folded, carried, let go and waiting, each with its scores and,
for a waiting note, the reason. The latest result is kept in the store, and
the command's `report` prints it with the sweep's.

## The never-delete rules

- The consolidator deletes nothing. Hiding a record sets one field on it.
- It never rewrites an existing body, with one exception: the fold rewrites
  the home record and keeps the body it replaced.
- It never sweeps a guideline. The conscience's rules are corrected by hand.
- It applies a decision only when every record involved is still exactly what
  it read.
- A merge whose input changed is withdrawn, never left beside it.
- Clearing the hidden mark on purpose is the only way back. An ordinary write
  to a hidden record is refused by [the store](store.md).

## When something is missing, slow or wrong

| Situation | What the consolidator does |
|---|---|
| No judge | The sweep still hides by geometry. Up to the limit of candidate pairs are listed to look at with no scores. Nothing merges. No note is let go or folded |
| No writer, or the writer fails or writes nothing | Nothing merges. The pair is listed, or the note waits |
| The lost question is unanswered | The merge is refused and listed for a person. In the fold the note waits |
| A judge answer is not a finite number | Treated as no answer. Every gate here refuses on a comparison, and such a value would pass them all |
| A record changed during the pass | Left for the next pass |
| A pass ends in an error | Logged. Tried again when its clock comes round |
| The result cannot be stored | The clock is not moved. The pass runs again after the next start |

## Numbers

Distances are L2 between unit vectors.

| Number | Value | Applies to | Source |
|---|---|---|---|
| Supersede distance | 0.25 | Two records at or under this distance may be settled by geometry. Near-duplicates land under 0.25, and two different records about one project sit at 0.4 to 0.6 | tuned |
| Identical distance | 0.08 | At or under this the newer replaces the older whatever its length. This is the same text, embedded again | tuned |
| Consider distance | 0.55 | A pair at or under this is worth a question. A rewrite that adds a page sat at 0.489, and unrelated records sit past 0.7 | tuned |
| Swallow ratio | 1.2 | The newer's length divided by the older's, in bytes of title and body, must reach this | not recorded |
| Neighbours | 6 | Most neighbours looked at for each record in the sweep. The store is asked for the 7 nearest, and the record itself and hidden records are dropped | not recorded |
| Pairs considered | 40 | Candidate pairs put to the judge in one sweep. The band out to the consider distance held about a thousand pairs on a real store | not recorded |
| Surely-same threshold | 0.85 | A same answer at or over this hides the older. High, because hiding hides a record | not recorded |
| Not-the-same threshold | 0.3 | A same answer under this, with no merge worth making, drops the pair unlisted | not recorded |
| Merge threshold | 0.7 | A merge answer at or over this asks the writer | not recorded |
| Loss threshold | 0.25 | A lost answer over this refuses a merge or a fold. Low, because a merge is the only thing here that produces words and a dropped line is gone | not recorded |
| Still-worth threshold | 0.8 | A still-worth answer under this lets the note go. At 0.5 a first dry run kept 82 of 94 notes, stale ones included | tuned |
| Belongs threshold | 0.7 | A belongs answer at or over this makes the record a home | not recorded |
| Home candidates | 3 | Records asked about as a home | not recorded |
| Home neighbours | 12 | Most neighbours fetched to find those candidates. The store is asked for the 13 nearest, and the note itself and hidden records are dropped | not recorded |
| Sweep clock | 7 days | Between sweeps | tuned |
| Fold clock | 24 h | Between folds | tuned |
| Tick | 1 min | How often the clocks are checked | not recorded |
| Body limit | 8000 characters | Longest merged or folded body. It is [the store's](store.md) limit for any record | the operator's instruction, set at twice the largest thing legitimately written |
| Id suffixes tried | up to 99 | For a merged record's id | not recorded |
| Record text | 8000 bytes | Of each body and of the merged body shown to the judge | not recorded |
