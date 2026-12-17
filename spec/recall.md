# Recall

Part of the [harness specification](../SPEC.md#recall).

Recall is what the core and the agent see of memory. It reads the boot pack
from [the store](store.md), runs the unasked search before each message and
the asked search behind the `recall` tool, and carries the agent's writes to
the store. It ties the store, [the embedder](embedder.md),
[the judge](judge-and-writer.md) and [the tape](tape.md) together in one
process. There is no network hop between the core and its memory.

Its rule for failure is: fail open on memory, fail loud on boot. Every step
on the message path returns what it has, with the error beside it, and the
message is delivered whatever memory did. The boot is the one step allowed
to fail, because an agent with no memory has to say so before it says
anything else.

## The boot pack

The boot pack is who the agent is, read at the start of a session and after
a clear. It is deterministic. Nothing is embedded, ranked or judged.

1. Take the token budget from `[memory] boot_budget`.
2. Select every live record whose kind is in the boot order, newest
   `updated` first. Records with the same `updated` are ordered by id,
   lowest first, so the pack is the same on every read.
3. Leave out every record that is a specialist's role record or is filed
   under one at any depth, unless its kind is a standing kind. See
   [the scoped boot](#the-scoped-boot-for-a-specialist).
4. Leave out every record of a by-invitation kind whose `meta.boot` is not
   truthy.
5. Order by the kind's place in the boot order, keeping newest first within
   a kind.
6. Keep the newest `handoff` record and leave out every other. See
   [the hand-off note](#the-hand-off-note).
7. Fill greedily. Walk the list in order. If a record's tokens would take
   the total over the budget, count it as left out under its kind, note its
   id, and carry on, since a smaller record further down may still fit.
   Otherwise include it. A record that brings the total exactly to the
   budget fits.

The boot order, most defining first, so that a budget that runs out runs out
at the bottom, where the loss is a fact and not a self:

| Place | Kind | Boots |
|---|---|---|
| 1 | `identity` | Always |
| 2 | `standing-limits` | Always. A standing kind. |
| 3 | `standing-working` | Always. A standing kind. |
| 4 | `standing-craft` | Always. A standing kind. |
| 5 | `handoff` | The newest one only |
| 6 | `goal` | Always |
| 7 | `open-work` | Always |
| 8 | `people-summary` | Always |
| 9 | `index` | Always |
| 10 | `person` | By invitation |
| 11 | `reference` | By invitation |
| 12 | `memory` | By invitation |

By invitation means the record boots only when its `meta.boot` is truthy.
The safe default for these kinds is to be searchable. A memory nobody pinned
is still found the moment a conversation needs it.

Truthy is read like this:

| Value of `meta.boot` | Truthy |
|---|---|
| Absent or null | No |
| True or false | As it says |
| A number | Yes, unless it is zero |
| Text | Yes, unless it is empty, the word `false` in any letter case, or `0` |
| A list or an object | Yes |

The date on a record's line is the day of its `updated` time, in UTC, or
`undated` when it has none. The same date is shown wherever a record is
printed with one date: the relevant block and the hits of the `recall` and
`open` tools. The operator's time zone is not applied to it.

A [hand-off note's](#the-hand-off-note) line in a boot or a relevant block
has the time too, to the minute, as `2026-12-15 16:20 UTC`. The line in
front of a boot says what time it is, and the two together say whether the
note was written for this clear or is an older one.

The result is the records in reading order, the tokens used, the budget, how
many records were left out under each kind, and their ids. Nothing is
dropped quietly. The session is the only thing that can tell anybody that
half of it did not fit.

The pack is rendered as the [boot block](exact-text.md#boot-block), one line
for each record. A line has the kind, the date and the body, and no id,
title or score. Each of those would
cost tokens to answer a question nobody asked. How the core pastes the
block, and which part of it goes to a file, is in
[the message path](message-path.md).

### The hand-off note

The hand-off note is what a session was in the middle of when its window was
about to be cleared, written for the next window and for nothing else. It is
a record of kind `handoff`.

| Rule | Why |
|---|---|
| A session boots with the newest `handoff` record of its own, and no other. | A note is about one window. The one before it is about work that has since moved on or finished. |
| The [auto-clear warning](exact-text.md#auto-clear-warning) names the id to write it under: `handoff` for the primary, `handoff:specialists/{name}` for a specialist. | Written under one id, each note replaces the last and the store holds one. A specialist has an id of its own because ids belong to the whole store, and a specialist writing under the primary's id would replace the primary's note. |
| The warning asks for the note even when nothing is in flight. | The note left otherwise is the last window's, and it boots again as if it were this one's. |
| It comes straight after the standing rules. | It is the first thing in the boot file, and the last thing a short budget costs. |
| An older note left out by the first rule is not counted as left out. | It did not fail to fit. It is still a record: a search finds it and `open` reads it. |

Nothing removes a note. One written at a clear stays in the boot through
every restart of that window and the windows after it, until the next one is
written. A window that ends with no warning, by the operator's clear or a
restart, leaves the last note as it was, which is why its line carries the
time it was written.

A `memory` record pinned with `meta.boot` still boots, as before. It is for
what should be read at the start of every window until somebody takes the
pin off, which is not what a hand-off note is.

### Pins pile up

The hand-off note closes one way the boot filled, and leaves another open.

Before the note had a kind, the warning said only to write what was in
flight into memory. An agent that wanted it back wrote a new `memory` record
at each clear and pinned it with `meta.boot`. Nothing ever takes a pin off:
no job on a clock, no age, no count. On one store such pins came to half the
boot budget, the boot ran a few hundred tokens under it, and the greedy fill
cut three records at every boot. One of them was recent feedback from the
operator. See [what pins cost the boot](measurements.md#what-pins-cost-the-boot).

What the hand-off note changed:

- The warning names one id and the `handoff` kind, so each note replaces
  the last, and the boot keeps only the newest note whatever ids the agent
  used.
- [The brief](agent-brief.md) tells the agent not to pin a record for what
  is in flight.

What it left as it was:

- Records already pinned stay pinned. The harness cannot tell an old
  in-flight note from a `memory` record somebody means to boot, so an
  install with such pins takes them off by hand.
- A pin still has no end. A record pinned for any reason boots until a
  write gives `meta.boot` as null, and nothing counts the pins or warns as
  they grow. The by-invitation kinds come last in the boot order, so when
  pins fill the budget the records cut are pinned ones, chosen by size and
  age and not by worth.

Taking a pin off is a correction through `remember`, and
[there is no change-only write](#remember): the body goes with it, whole.
Unpinning a long record means sending all of it again. The tool takes no
date, so the correction also dates the record now.

### The away line

After the block comes one line of what is outstanding, so a restart does not
open on a session that believes nothing is owed. It has up to three parts,
each present only when it has something to say:

| Part | Says |
|---|---|
| Wakes not yet delivered | How many, then the first few with their number, when they were made and why |
| Waits overdue | How many, then the first few with who is waited on, for what, when it was due in the operator's time zone, and how many minutes ago |
| Proposals pending | How many, and the name of the tool that lists them |

Only the primary's wakes and waits are listed. A specialist's reach it
through [the specialists](specialists.md). The wording is under
[away line text](exact-text.md#away-line-text). If reading any of the three
fails, that part is skipped with a warning and the boot goes ahead.

### The scoped boot for a specialist

A specialist boots from its role record and not from the whole store. The
role record is the one record [the specialists](specialists.md) name for it,
whatever its id. The same record is the root of this boot, the default
parent of what the specialist writes, the record whose children say whether
it holds a goal, and what the primary's boot leaves out.

1. Take the budget the caller gives.
2. The root is the role record, named by id. If it does not exist the boot
   fails and names it. The root is included even when it is superseded,
   because it was asked for by name.
3. The rules are every live record of a standing kind, wherever it is filed.
4. The tree is every live record whose chain of parents reaches the root. It
   is found a generation at a time, within fixed bounds on depth and count.
   A superseded record is left out, and the walk still passes through it to
   the records filed under it.
5. Order the rules, and separately the tree, by the kind's place in the boot
   order and then newest first, with records of the same `updated` by id,
   lowest first. A kind that is not in the boot order comes after every kind
   that is.
6. Keep the newest `handoff` record in the tree and leave out every other,
   as [the primary's boot](#the-hand-off-note) does. Every other record
   under the role boots, so this is the one kind a specialist can write
   again and again without its boot growing.
7. Read the rules, then the root, then the tree. A record that appears twice
   boots once, where it first appears.
8. Fill greedily under the budget, as above. The root is charged like any
   other record and has no place kept for it. The rules are read first, so
   a store with enough standing rules to use the whole budget leaves the
   role record out, and says so in what was left out.

There is no away line. The role records the primary leaves out in step 3 of
its own boot are every record whose id begins `identity:specialists/` and
every record whose `meta.specialist` is set, superseded or not, with
everything under each by the same walk. The specialists keep that mark on a
role record with any other id, so the two ways of recognising one cover
every role record.

The lines the core puts around a boot block are worded for whoever reads
them. A specialist whose boot cannot be read is told it is running with no
memory and to tell the primary before doing anything, where the primary is
told to tell the room. The lines about the boot file say the same for a
specialist: tell the primary, and what the file holds for it. See
[the message path](message-path.md) and [the host](host.md).

## The unasked search

Before a message reaches the session, recall looks for records worth
putting in front of an agent that did not ask. Most searches offer nothing.
The whole search runs under `[memory] relevant_budget`.

The core does not search for a very short message. See
[the message path](message-path.md).

1. Trim the message. If nothing is left, offer nothing.
2. Use the vector the core embedded for the message. If there is none, embed
   the message as a search under `[memory] embed_budget`. If that fails, or
   a vector of the wrong width was supplied, go on with the words alone and
   return a note beside the answer that says so.
3. Fetch the candidates: the [hybrid search](store.md#hybrid-search) over
   the `main` branch, with no filter on kind and no distance limit, keeping
   the top candidates by fused score. Records found only by their words are
   among them.
4. Ask [the relevance question](#the-relevance-question), in one call for
   all candidates, under the judge's share of the budget.
5. [Choose what to offer](#choosing-what-to-offer).
6. For each chosen record, take [the passage](#the-passage) of its body for
   this message, at the offered length. That is what the block carries and
   what the choice charged for.
7. Write a `search` line to [the tape](tape.md#lines) that lists every
   candidate, including the ones held back. A threshold cannot be judged
   from its survivors alone.

The chosen records are pasted under the message as the
[relevant block](exact-text.md#relevant-block).

### The relevance question

The judge is shown the message, one paragraph that defines the
[relevance test](exact-text.md#the-relevance-test), and every candidate with
its id, kind, title and the start of its body. It is asked one
[yes or no question](exact-text.md#the-relevance-question) for each
candidate, keyed by the record's id, and answers each with a probability.
The test is written once and not inside every candidate, which would repeat
the same paragraph for each. The field names are under
[what the judge is shown for relevance](exact-text.md#what-the-judge-is-shown-for-relevance).
How a question set is asked is in
[the judge and the writer](judge-and-writer.md).

The judge has not answered when it is off, when the call fails or runs out
of time, or when it comes back with no answer for any candidate. An answer
for some candidates and not others is an answer. The skipped ones score
nothing.

### Choosing what to offer

Each candidate has a multiplier by what it is:

| Candidate | Multiplier |
|---|---|
| A line of imported chat: kind `project` with an id that is all digits | 0.9 |
| Kind `note`, which instinct wrote and nobody reviewed | 0.95 |
| Anything else | 1 |

1. The gate.
   - If the judge answered, a candidate passes when its probability times
     its multiplier is at least the offer threshold. The threshold is
     `[memory] offer_above`, or the default when that is not set.
   - If the judge did not answer, a candidate passes when the vector half
     found it and its distance is at most the distance floor times its
     multiplier. This is the fallback, and the tape line says which of the
     two decided.
2. Order the candidates that passed. With the judge, by probability times
   multiplier, highest first, and ties keep the order of the hybrid search.
   Without the judge, by distance, nearest first.
3. Open the chat's next turn in the re-offer memory. A search that offers
   nothing still counts as a turn.
4. Walk the ordered list. The first of these that applies holds the
   candidate back, and the reason goes on the tape:

   | Reason | When |
   |---|---|
   | `given` | The caller listed its id as already handed over |
   | `repeat` | [The re-offer rule](#the-re-offer-rule) holds it |
   | `limit` | The most records for one turn are already chosen |
   | `budget` | Its tokens would take the chosen total over the token ceiling. The walk carries on, and a smaller one may still fit. |

   Otherwise it is chosen.
5. Record the chosen records in the chat's re-offer memory with the turn,
   the time, the judge's own probability and whether the judge answered.
   When the judge did not answer, the probability recorded is 0. Forget offers
   that have left the window.

The repeat and already-given checks come before the limit. Three records
offered last turn must not leave this turn with nothing when a fourth and a
fifth passed too.

The limit and the token ceiling hold whatever the caller asks for. A caller
may ask for less. A candidate is charged for what is pasted: the tokens of
[the passage](#the-passage) of its body as the relevant block carries it, at
the offered length. So any record can be offered however long it is, and
three always fit under the ceiling.

Steps 3 to 5 are one critical section for the chat. Two searches for one
chat at the same moment cannot both open a turn before either has written
down what it offered.

### The re-offer rule

The judge sees one message and has no idea what the agent was shown a minute
ago. So a record offered in a chat is held back there for a while.

A candidate is held when it was offered in this chat before, and both of
these are true:

1. It is inside the window. Both parts hold: the chat's turn count now,
   minus its count at the offer, is at most the turn window, and the time
   since the offer is at most the hour window.
2. It is not much surer. Either the judge did not answer this time, or

   probability now < floor + margin

   The floor is the probability it was offered at, if the judge answered
   then, and the offer threshold if not. The probability is the judge's
   own, without the multiplier. Offered at 0.8, a record is held at 0.9 and
   comes back at 0.96.

An offer is forgotten as soon as it is outside either part of the window.

A chat's turn is one unasked search for that chat that got as far as the
choice. A search counts when it found no candidates at all, and when every
candidate failed the gate. It does not count when the message was empty or
too short to search, or when the search itself failed before the choice.
Each chat has its own window. A search that names no chat is keyed by its
caller, so each specialist has a window and a turn count of its own. The
caller's key is `caller:` and its identity, such as
`caller:specialists:ci`. It is not the bare identity, because that is
also the id of the chat the primary talks to the specialist on, and the two
would share one window. A search that names a chat uses the chat's window
whoever calls. A search with neither a chat nor a caller uses one shared
window.

The re-offer memory survives a restart. It is kept in memory and saved to
[the store](store.md#the-re-offer-memory-as-stored) a chat at a time, after
the lock is let go, so a slow save stalls one chat and not all of them.
Saves for one chat are numbered, and a save that an earlier one has already
passed is dropped, so a late save cannot take the row backwards. Only so
many chats are remembered. Past that, the least recently touched is
forgotten, and never the one just opened.

## The passage

A record can run to the body limit, and neither search has room to show one
whole. The passage is the part of a body shown for a message or a search, in
a given number of characters.

1. A body that fits is shown whole.
2. Otherwise the body is split into sentences and lines. One longer than a
   quarter of the room is split again at a space.
3. Each word of the message that is in the body is given a weight: high when
   few of the sentences hold it, low when most do. Words are compared in
   lower case with the commonest endings taken off.
4. The passage is the run of whole sentences that fits the room and holds
   the most weight. A word counts once for the run, and a little more each
   time a sentence repeats it. Of two runs with the same weight the earlier
   wins.
5. A passage that starts after the beginning is led by the record's opening
   and a mark, and a passage that stops before the end is followed by the
   mark. The opening and the marks are counted in the room.
6. When no word of the message is in the body, the passage is the start of
   the body.

No model is asked. The passage is chosen on the message path, where one
embedding already takes a third of a second on a slow processor. It decides
what is shown of a record that was already found, and never whether a record
is found. The form of the mark and the opening is under
[the passage](exact-text.md#the-passage).

## The asked search

The search behind the `recall` tool. The agent asked, so it looks in `main`
and `rules`, and it is worth a second or two of being right.

1. Trim the words. No words is an error.
2. The count wanted is the caller's, or a default.
3. If the judge is on, fetch at least the rerank depth. Otherwise fetch the
   count wanted.
4. Use the vector supplied, or embed the words as a search. On a failure or
   a vector of the wrong width, search by the words alone and return a
   [note](exact-text.md#words-only-search-note) beside the hits that says
   so. The hits are still the answer.
5. Search the branch the caller names, in any letter case, or else `main`
   and `rules`. A name that is not a branch is an error that lists the
   branches. It is not an empty answer.
6. Run the hybrid search with the caller's kinds, if any.
7. If the judge is on and there are hits, ask the relevance question about
   them under a clock of its own. If it answers, order the hits by its
   probability, highest first. A hit it did not answer for counts as zero.
   Ties keep the order of the hybrid search. If it does not answer, keep the
   order of the hybrid search.
8. Cut to the count wanted.
9. For each hit, take [the passage](#the-passage) of its body for the search
   words, at the printed length.
10. If the caller gave a token budget, keep each hit, best first, whose
    tokens still fit, and skip any id the caller listed as already handed
    over. A hit costs the tokens of its title and its passage, which is what
    is printed. With no budget that list is not used.
11. Write a `search` line to the tape.

Each hit carries the record, its passage and whether the passage is the
whole body, the fused score, which halves found it, the distance when it has
one, the judge's probability when the judge answered for that record, and a
[card](store.md#open-and-children) for its parent when it has one. The
`recall` tool prints the passage. Under a passage that is not the whole body
it prints how much was shown, how long the record is, and that `open` reads
all of it. It prints the card with the hit: the parent's id, kind, title and
size in tokens, or that the parent is missing. The agent can then decide
whether to open the record or its parent without paying for either body.

## Token counting

Tokens are an estimate: the number of characters divided by four, rounded
down, and at least one. Characters, not bytes, so a line of accented or
Chinese text is not counted as three times its neighbour.

A record's tokens are counted over its title, a blank line and its body, or
its body alone when it has no title. That count is used for the boot
budget, the budget of the asked search and the size on a parent card. The
unasked search charges a record for the cut text it pastes, as above.

## The memory tools

The agent reaches memory through tools on [the tool bus](tool-bus.md). Their
arguments and results are under [memory's tools](interfaces.md#memorys-tools). The
text the agent reads is under
[memory tool descriptions](exact-text.md#memory-tool-descriptions) and
[memory tool answers](exact-text.md#memory-tool-answers).
The tool that answers a wake is in [the pulse](pulse.md).

| Tool | Who has it | What it does |
|---|---|---|
| `recall` | The primary and every specialist | The asked search. It embeds the words first, and a failed embed is a search by words alone. Each hit is printed with its id, kind, date, distance, title, the passage of its body and source, and its parent's card when it has a parent. A record longer than the passage says so. A search by words alone says so at the end. |
| `remember` | The primary and every specialist | Writes a record. |
| `open` | The primary and every specialist | Reads one record and, when asked, some of the records above it. |
| `revive` | The primary and every specialist | Puts a superseded record back into search and boot. |
| `proposals` | The primary | Lists pending proposals, oldest first. A proposal that carries a reason prints it on a line of its own. One with none prints no such line. |
| `accept_proposal` | The primary | Writes a proposal as a record. The agent may change the id, the kind, the title and the body on the way in. What it leaves alone is the proposal's. |
| `drop_proposal` | The primary | Marks a proposal dropped, with a reason when the agent gives one. The reason is kept as evidence for tuning instinct. |

### remember

1. Refuse a body over the length limit, with a line that says it is two
   records.
2. Refuse an empty id or a blank body.
3. Under a new id, a kind left out is `memory`. Under an existing id the
   write is a correction: kind, title, source and parent keep their stored
   values when left out, and one that is given replaces the stored one. A
   goal corrected without its kind stays a goal.
4. Each value in `meta` arrives as text, because the tool can carry nothing
   else. It is read like this:

   | The text | Stored as |
   |---|---|
   | `true` or `false` | The boolean. So `"true"` for `boot` is stored as true. |
   | A number that reads back as the same text, such as `3` or `0.5` | The number |
   | A number that would not, such as a 20-digit id | The text, unchanged |
   | A JSON list or object | That list or object |
   | `null` | Nothing. Under a new id the key is not stored. Under an existing id the key is removed. |
   | Anything else, including text in double quotes | The text, exactly as given |

   In a correction the fields given are merged over the stored ones key by
   key, and a key not given is kept. A pin stays unless it is taken off.
   A value that arrives as a real JSON boolean, number or null, not as
   text, is taken as that value: a model that sent one meant it. So a pin
   comes off whether `boot` is given as null or as the text `null`.
   This reading is for the tool only. An import gives real values and they
   are stored as they are, so text stays text.

   The body is the one field a correction cannot leave out. It is required,
   and the body given replaces the stored one. There is no write that
   changes only the meta or the title, so a correction to either sends the
   whole body again. A long record costs its whole length to unpin.
5. For a specialist, the core files a record written under a new id under
   the specialist's role record unless it named a parent, and stamps who
   wrote it. A correction keeps the parent it had: a specialist correcting
   one of the primary's records must not pull it under its own role, out of
   the primary's boot. The role record
   is the one the specialists name for it, whatever its id, and is never
   made its own parent. See [the specialists](specialists.md).
6. Write through the [store's write path](store.md#writing-a-record).
7. Write a `write` line to the tape.
8. Answer with what happened:

   | Outcome | Answer |
   |---|---|
   | A new record | Written, with the id |
   | An existing id | Updated, with the id |
   | New, and close to an existing record of its kind | Written, and a second line naming the [nearby record](store.md#the-write-hint) and its distance |
   | The body is at or over the nearly-full length | Written or updated as above, and a last line that says how full the record is, that a write over the limit is refused, and to put what comes next in a new record filed under this one |
   | The stored record is newer | An error that says it was not written and to correct the stored one |
   | The stored record is superseded | An error naming the record that took over |

9. If the record is a guideline, [the conscience](conscience.md) drops its
   cached rules, so a rule corrected in mid conversation is the one that
   judges the next draft.

The fill is done by [the store](store.md#writing-a-record) inside the
write's transaction. An import goes through the same checks, writes the same
`write` line to the tape and is a whole write: it replaces the whole record
and keeps nothing it leaves out but the parent and the creation date. See
[the command](command-line.md).

### open, revive and the proposal tools

`open` prints each record with its id, kind, date and parent, then its body.
The number of parents is capped by the store. `revive` clears a supersede
and says so. Accepting a proposal answers as `remember` does and writes a
`write` line that carries the proposal's number. The lifecycle is in
[the store](store.md#proposals).

## When something is missing, slow or wrong

| Situation | What happens |
|---|---|
| The store cannot be read at boot | The boot fails. The core pastes a line that says memory is unreadable. See [the message path](message-path.md). |
| A wake, wait or proposal count cannot be read at boot | That part of the away line is left out |
| The embedder fails or is slow on a message | The search uses the words alone and returns a note that says so. Without a vector nothing can pass the distance floor, so without a judge nothing is offered. |
| A vector of the wrong width is supplied | The same as no vector |
| The judge is off, slow, fails, or answers for no candidate (unasked) | The distance floor decides, and the tape line says so |
| The judge is off, slow or fails (asked) | The order of the hybrid search is kept |
| The search budget runs out | What there is so far is returned with the error. The message is pasted without a block. |
| An unknown branch is named | An error that lists the branches |
| The asked search has no words | An error |
| The re-offer memory cannot be saved | A warning. The memory in the process carries on. |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Characters to a token | 4 | Every token count. 400 characters are 100 tokens. | not recorded |
| Scoped boot depth | 8 generations | The walk down from a role record | Twice the parent depth limit |
| Scoped boot count | 2,000 records | Records collected under a role record. It exists to end a walk over a loop, not to shape a boot. | not recorded |
| Away line items | 6 | Wakes listed, and waits listed. The counts are of all. | not recorded |
| Away line lengths | 140 bytes, 160 bytes | The reason of each wake, and each wait's line | not recorded |
| Candidates shown to the judge | 20 | The top of the hybrid search, for the unasked search | tuned |
| Offer threshold | 0.8 | The judge's probability times the multiplier. 0.82 for a written record passes. `[memory] offer_above` replaces it. | tuned on the previous store. Held against one real store on 2026-12-10: see [where the offer bar sits](measurements.md#where-the-offer-bar-sits) |
| Chat line multiplier | 0.9 | Imported chat. It needs the judge at 0.89. At 0.82 it fails and at 0.95 it passes. | tuned |
| Note multiplier | 0.95 | Kind `note`. It needs the judge at 0.84. | tuned |
| Distance floor | 0.78 | L2 distance of a candidate, times the multiplier, when the judge did not answer. 0.75 passes for a written record and fails for imported chat (0.702). | measured: 78 hits over 26 questions were 27% relevant with no gate and 53% relevant inside this distance |
| Most records a turn | 3 | Records chosen by one unasked search | tuned |
| Token ceiling | 600 | The summed tokens of the chosen records as pasted. A record costs at most 175, so three cost at most 525. | tuned |
| Turn window | 10 | The chat's turn count now minus its count at the offer | tuned |
| Hour window | 12 hours | Time since the offer. Held at 11 hours and offered again at 13. | tuned |
| Margin | 0.15 | How much surer the judge must be to offer again inside the window. Offered at 0.8, then 0.9 is held and 0.96 comes back. | tuned |
| Chats remembered | 256 | Chats in the re-offer memory | not recorded |
| Judge's share | 800 ms | The relevance call of the unasked search | first guess |
| Candidate text | 8,000 bytes | How much of each body the judge reads | not recorded |
| Message text | 2,000 bytes | How much of the message the judge reads | not recorded |
| Offered body | 700 characters | The length of the passage the relevant block carries | not recorded |
| Passage opening | 120 characters | How much of a record's start leads a passage taken from further in | measured: see [which part of a long record is shown](measurements.md#which-part-of-a-long-record-is-shown) |
| Printed body | 2,000 characters | The length of the passage the `recall` tool prints for one hit | measured: see [what a search prints](measurements.md#what-a-search-prints) |
| Nearly-full length | 6,000 characters | The body length at which `remember` says the record is nearly full. Three quarters of the body limit. | measured: on one real store 63 of 1,646 live records were over 7,000 characters, most of them one record rewritten as a running log |
| Save clock | 2 s | Saving one chat's re-offer row | not recorded |
| Rerank depth | 10 | Fewest hits fetched for the judge on an asked search | measured: 18 of 19 answerable questions had their answer in the top ten and 11 had it first |
| Asked judge clock | 1.6 s | The relevance call of the asked search, twice the judge's share | not recorded |
| Default count | 5, and 8 from the `recall` tool | Hits returned when none is asked for | not recorded |
