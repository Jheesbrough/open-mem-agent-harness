# Measurements

Part of the [harness specification](../SPEC.md#measurements).

These are the results that shaped the design. Each says what it decided.
"Previous store" means eleven weeks of real traffic on the system this
design was ported from, on its own store. Where a part has no section here,
nothing in it was sized from a measurement, and the Numbers table of its part
file says where each number came from.

## The judge

| Measure | Result | What it decided |
|---|---|---|
| Calls, previous store | 49,804 calls, 97.5% answered | The judge is part of the design, and every caller still has a branch for no answer. See [the judge](judge-and-writer.md#the-judge). |
| Latency, previous store | Median 362 ms. Nine in ten under 620 ms. 99 in 100 under 1.02 s | The judge is fast enough to sit on the message path. It runs inside the unasked search's budget, and the typing question is asked beside the paste. |
| Latency through a gateway, typed-question protocol | 433 to 535 ms, for a toy question and for a six-candidate relevance call alike | Time does not grow with the number of candidates, so one call carries every candidate. |
| First timeout tried | 0.75 s. The first live call timed out on it | Replaced. |
| Timeout of 2 s | Thirteen calls in a row timed out during one minute of gateway slowness | 3 s for each attempt on that driver. See [timeouts and retries](judge-and-writer.md#timeouts-and-retries). |
| Rate limits on a shared tier | About one call in five refused during a burst. One retry rode it out | Two attempts. |
| Temporary refusals on one day | 406 of 727 relevance calls got a 503, each answered a moment later | A temporary refusal is retried once after a short pause. |
| First merge prompt | The writer returned the first record almost unchanged. The judge scored 0.16 on "does this keep everything" | Every merge is checked by a judge question after it is written, and the question asks for what is missing. See [landing a merge](consolidator.md#landing-a-merge). |

## Which gate makes an unasked offer worth it

Twenty questions memory should answer and six it has no business answering.
The hybrid search returned 78 hits, of which 21 were relevant.

| Gate | Hits passed | Relevant |
|---|---|---|
| None | 78 | 27% |
| Both searches found it | 66 | 30% |
| Fused score at least 0.025 | 58 | 34% |
| Vector distance at most 0.78 | 15 | 53% |

Distance was the only gate that moved it. It halves the noise and speaks
less often. This set the distance floor that
[the unasked search](recall.md#choosing-what-to-offer) falls back to when the
judge does not answer.

## The judge against the distance floor

Previous store. 3,431 unasked searches that the judge answered read 68,406
candidates and offered 531 records, on 444 of the searches (13%).

Distance alone had 7,002 candidates inside the floor, on 1,139 searches
(33%). At three a turn it would have pasted about 2,715. The judge passed
228 of the 7,002.

So the fallback pastes about five times as much as the judge. At most one
record in twelve of what it pastes is something the judge would have offered.
It misses 303 of the 531 the judge did offer (57%): 250 lay beyond the floor
and 53 were found by words alone.

This decided that the judge is the design and the distance floor is the
fallback, and that a missing judge is
[treated as an outage](knowledge.md#two-small-outside-models-and-none-is-an-outage).

## Weights by kind

495 imported chat lines beside 52 written records buried the records. Over
twenty real questions, weighting by kind took the right record as first hit
from 6 to 9, and into the top three from 12 to 15.

This set the kind weights in [hybrid search](store.md#hybrid-search).

## How deep to rerank

Of 19 questions with an answer in the store, 18 had it in the top ten of the
hybrid search and 11 had it first. So
[the asked search](recall.md#the-asked-search) hands the judge ten.

## What an offer is charged

One real store, three days of its tape, 441 unasked searches, replayed with
[the command](command-line.md#replay) on 2026-12-10. Every record offered
under any row was graded blind, from 0 to 3, by a grader shown only the
message and the record. Relevant is a grade of 2 or 3. The figures for the
build are from the replay run again on 2026-12-17, with the nine records it
offered that the first grading had not seen graded the same way.

| Build | Searches offered something | Records offered | Held for the token ceiling | Relevant |
|---|---|---|---|---|
| A record charged for its whole length, as the tape recorded | 38 (9%) | 43 | 104 | 33 of 43 |
| A record charged for the passage pasted | 74 (17%) | 103 | 0 | 88 of 103 |

The build that made the tape charged a record for its whole length against a
ceiling of 600 tokens and then pasted 700 characters of it. A record over
2,400 characters could not be offered. It held back 104 records the judge
had passed, and on 51 of the searches that left nothing offered at all.

This decided that an offer is charged for what is pasted. The rule was
already written in [recall](recall.md#choosing-what-to-offer). The replay
found that the code did not follow it.

## Where the offer bar sits

The same store, searches and grades. The judge's probabilities are the
tape's. Everything else is the build's: the multipliers, the limit of three
and the re-offer rule.

| Offer threshold | Searches offered something | Records offered | Relevant | Not relevant |
|---|---|---|---|---|
| 0.80 | 74 (17%) | 103 | 88 | 15 |
| 0.75 | 109 (25%) | 162 | 134 | 28 |
| 0.70 | 145 (33%) | 227 | 168 | 59 |
| 0.65 | 176 (40%) | 284 | 197 | 87 |
| 0.60 | 208 (47%) | 362 | 235 | 127 |

From 0.80 down to 0.75 the bar lets in 59 more records, of which 46 are
relevant. From 0.75 down to 0.70 it lets in 65 more, of which 34 are
relevant.

The default stays at 0.8, and the threshold became a setting,
`[memory] offer_above`. One store over three days does not move a number
tuned on eleven weeks of another. The grader was also looser than the judge:
on 1,282 pairs both had scored, it called 298 relevant where the judge
passed 62. What the table does show is where the bar stops paying on this
store, which is between 0.75 and 0.70.

## Which part of a long record is shown

120 pairs of a real search and a record graded relevant for it, the record
over 1,500 characters. Each record was cut to 700 characters three ways. On
19 pairs the cuts came out the same, and the other 101 were graded blind,
each cut on its own, from 0 to 2: 2 when the cut held what the reply needed
and 0 when it was no help.

| The cut | Held what the reply needed | No help | Mean grade |
|---|---|---|---|
| The start of the body | 46% | 8% | 1.38 |
| [The passage](recall.md#the-passage) holding the search's words | 57% | 7% | 1.50 |
| The record's first 120 characters, then the passage | 57% | 4% | 1.53 |

The last against the first is better by 0.16 of a grade, with a 95% interval
of 0.04 to 0.28. It was the better cut on 25 pairs and the worse on 10.

This decided that both searches show the passage, led by the record's
opening.

## What a search prints

One real store, three days: 395 searches the agent ran that returned
anything, 1,722 records in all. The middle record was 1,750 characters and
one in ten was over 7,100. About half of the records returned were graded
relevant.

| Printed for each record | Tokens for one search, middle | One search in ten over | Most | Records cut |
|---|---|---|---|---|
| The whole body | 2,420 | 6,230 | 15,650 | none |
| At most 3,000 characters | 1,770 | 3,650 | 7,500 | 33% |
| At most 2,000 characters | 1,490 | 2,770 | 5,000 | 45% |
| At most 1,000 characters | 950 | 1,700 | 3,180 | 73% |

This set the printed length at 2,000 characters. The middle record still
prints whole, and a search costs about half of what it did. A cut record
says how long it is and how to read the rest.

## What was tried on the ranking and left

Two real stores on 2026-12-10: 140 searches, each candidate graded blind
from 0 to 3. nDCG@5 is the score of the five records a search returns.
Ungraded candidates count as not relevant, which is against every change in
the table.

| Change | Result | What it decided |
|---|---|---|
| A local reranker of 22 million parameters in the judge's place, on the candidates the judge was shown | nDCG@5 0.814 against the judge's 0.805, a change of +0.009 with a 95% interval of −0.044 to +0.061 | The judge stays. It costs one call for every candidate, and a local model reads each pair in turn. |
| A reranker of 149 million parameters | +0.050, interval −0.003 to +0.105 | Left. About 110 ms for each pair on a fast processor, and the gain is not firm. |
| Twenty or forty candidates to the judge on an asked search, with the small reranker standing in for it | −0.018 and −0.007 against ten | [The rerank depth](recall.md#the-asked-search) stays at ten. |
| No boost for any kind, the demotions kept | +0.037 nDCG@10 on the fused order, and +0.001 once the candidates are reordered | [The weights](store.md#hybrid-search) stay. They decide the order only when the judge does not answer. |
| Records over 4,000 characters against records under 800, both relevant | In the search's ten for 68% and 71% | Long records are found as often as short ones. Nothing is split for the search's sake. |

The order of the candidates has room in it. A perfect order of the same ten
would score 0.879 where the fused order scores 0.659. None of the changes
tried takes that room.

## What pins cost the boot

One real store, December 2026, with the default boot budget of 30,000
tokens. The agent had pinned in-flight notes with `meta.boot` at clears
before [the hand-off note](recall.md#the-hand-off-note) had a kind of its own.

| Measure | Result | What it decided |
|---|---|---|
| Pinned `memory` records | 25, using 15,570 tokens of the budget | Pins are part of the boot's cost and have to be watched like it. |
| The boot | 29,595 tokens, with three records cut at every boot, one of them a recent piece of feedback from the operator | A full budget cuts by order, size and age, not by worth. |
| What the pins were | Mostly in-flight notes days old, superseded in practice by about 40 newer records nobody had pinned | Nothing removes a pin, so the agent is told not to pin what is in flight, and the warning names one id for it. |
| After 19 pins were taken off by hand | The boot was 17,334 tokens and 25 records of every kind, with none cut | Records pinned before the change stay pinned until somebody takes them off. See [pins pile up](recall.md#pins-pile-up). |

## The conscience

Previous store unless a row says otherwise.

| Measure | Result | What it decided |
|---|---|---|
| Drafts reviewed and stopped | 3,303 reviewed and 324 stopped. Of the stops, 125 were typography, which needs no model. The other 199 happened only because the judge read the draft | Typography stays a fixed check. The rest of the review needs the judge. |
| Drafts that came back `check` or `unchecked` | 1,632 came back `check`. 197 went `unchecked`, which is 6% | With no judge, every draft that is not a typography stop would be `unchecked`. That is why it is a verdict of its own. |
| Drafts that had claims checked | 900, with 3,047 claims pulled out and 681 contradictions with a record raised | The claim check is worth its cost, and a store objection stays a `check`. |
| Voice score, out of 3 | 0.79 for a page of hedging. 2.84 for an ordinary finding | The voice floor at 1.5, and the score kept as a fraction so that it can fall between labels. |
| Voice score of a one-line bot command | 0.5 out of 3 | Commands are exempt from the review. See [the command exemption](conscience.md#the-command-exemption). |
| Claim gate on ten drafts | 0.14 or under for thanks, plans, questions and opinions. 0.54 or over for anything stating a fact | The claim gate at 0.4. |
| A rule about answering the question, asked without the question | 0.68 on a report and 0.62 on the answer | The judge is told what was asked. |
| A length rule on ordinary replies | About 0.5 on almost anything over two lines | The voice is asked beside the rules and always read. |
| Store objections labelled by hand, one session | 69, of which 28 held a record about something else against a claim | [The subject filter](conscience.md#the-subject-filter). |
| Unrelated repository documents against a line about the agent | 0.68 to 0.76 every time | A fixed rule drops documents from repositories that are not the agent's own. |
| A backed claim with a stray contradiction | 0.94 backed by the right note, 0.84 contradicted by a note about something else | The support question, and a backed claim is not argued with. |
| Claim search depth | A depth of three missed a record that ranked fifth | A depth of five. |
| A plain colon pattern on the rules' own text | 55 matches | The colon rule's conditions. See [shape rules](conscience.md#shape-rules). |

## Packing

One judge call for each pairing of a claim and a record, two questions each,
against one packed call.

| Measure | Result |
|---|---|
| Judge calls for each review before packing | 28 on average, 43 at most, sixteen in flight at once |
| Accuracy, twenty labelled pairings of two questions | 39 of 40 packed, the same as one call for each pairing |
| Largest difference in one probability | 0.18 |
| Effect on unrelated pairings in the same call | Contradiction scores rose to between 0.09 and 0.23, all under the 0.6 threshold |
| Time | 234 to 366 ms for forty questions in one call, against 721 ms for twenty single calls at once |

This decided that question sets are packed for a judge that declares a
width, and that the width is set above the largest batch seen. See
[wide judges and packing](judge-and-writer.md#wide-judges-and-packing).

## Instinct

| Measure | Result | What it decided |
|---|---|---|
| Records filed by instinct, previous store | 334 of 1,739, which is 19% | Filing from conversation is part of the design and needs the writer. |
| Established question | A theory in the middle of a hunt scored 0.20. A measurement scored 0.49. Measured with an earlier wording of the question that asked about work only | The established gate at 0.4, asked as its own question. |
| Topics without reuse | Six notes about one subject went under five names | The writer is handed the topics already in use. |
| An aside in an exchange about something else | Someone asking about something else mentioned a fact about themselves in passing. The writer judged the exchange by its topic and wrote nothing | The gate questions ask about people as much as about work, and the writer is told that facts mentioned in passing count. |

## The consolidator

Distances are L2 between unit vectors.

| Measure | Result | What it decided |
|---|---|---|
| Merges, previous store | 26 of 1,739 records | Counted with the rest of the writer's work when a missing writer was named an outage. |
| Distance between near-duplicates, and between two different records about one project | Under 0.25 for near-duplicates. 0.4 to 0.6 for different records about one project | The supersede distance at 0.25. |
| Distance of a rewrite that adds a page, and between unrelated records | 0.489 for the rewrite. Past 0.7 for unrelated records | The consider distance at 0.55. |
| Pairs within the consider distance on a real store | About a thousand | A sweep puts a bounded number of pairs to the judge. |
| Still-worth threshold at 0.5, first dry run | Kept 82 of 94 due notes, stale ones included | The threshold was raised to 0.8. |

## The roles watch

A review's deadline cut sixteen judge calls at once. They were counted as
sixteen failures while the judge was answering in about 200 ms, and the
operator was told the judge was down. A call ended by the caller's own clock
is no longer counted. See
[the roles watch](judge-and-writer.md#the-roles-watch).

## The embedder

| Measure | Result | What it decided |
|---|---|---|
| In-process driver against the reference runtime, same text | Every number within 0.0001. About 0.0000001 seen | The in-process driver is the default. |
| Full-precision weights against the quantised copy | A few thousandths in cosine. Stored distances move in the third decimal place | Existing vectors and every threshold carry over unchanged. |
| Full-precision weights against a copy with 8-bit weights, the probe sentence, on a model of this shape | Cosine 0.998 | A quantised copy passes [the probe](embedder.md#the-probe). |
| Another model of this shape, snowflake-arctic-embed-s, the probe sentence | Cosine −0.12 with this model's vector | The probe's bar at 0.98 tells two models of one width apart with room on both sides. |
| One 34-token search, in process, recent laptop processor | About 10 ms, 25 ms on one thread | The embed step fits on the message path. |
| One message, in process, on a processor without AVX2 | 250 to 400 ms | On such a machine `[memory] embed_budget` has to be raised, to about 500 ms. The default assumes a faster processor. |
| Model download | About 133 MB, once | The first start needs network access and time, and `doctor` can skip the model for a quick look. |

### Choosing the embedding model

Twenty-one models were compared on 2026-12-10, first on public data and
then on two real stores. The two did not agree, and the real stores decided:
the model stayed.

**On public data.** LoCoMo is ten long conversations between two people:
5,882 turns, 2,541 short written observations about them, and 1,536
questions with the turns that answer each (the adversarial questions left
out). Each question was embedded as a search and ranked against its own
conversation, once over the raw turns, which is like imported chat, and once
over the observations, which is like a written record. The last two columns
are the other use of a vector, one passage against another: STS-B is 1,379
sentence pairs people scored for likeness, and "source turn" is how often an
observation's nearest turn is the one it was written from.

| Model | Parameters | Turns nDCG@10 | Turns found in 10 | Observations nDCG@10 | Observations found in 10 | STS-B | Source turn |
|---|---|---|---|---|---|---|---|
| **bge-small-en-v1.5** | 33M | 0.419 | 65.4% | 0.605 | 84.1% | 0.858 | 52.6% |
| snowflake-arctic-embed-s | 33M | 0.499 | 72.8% | 0.643 | 85.1% | 0.744 | 59.4% |
| e5-small-v2 | 33M | 0.523 | 74.8% | 0.599 | 82.5% | 0.839 | 56.8% |
| mdbr-leaf-ir | 23M | 0.491 | 72.1% | 0.633 | 82.9% | 0.704 | 48.9% |
| snowflake-arctic-embed-xs | 23M | 0.438 | 65.8% | 0.629 | 83.5% | 0.701 | 51.9% |
| gte-small | 33M | 0.418 | 65.0% | 0.602 | 82.5% | 0.855 | 55.5% |
| bge-base-en-v1.5 | 109M | 0.405 | 64.4% | 0.611 | 84.1% | 0.864 | 53.1% |
| snowflake-arctic-embed-m-v1.5 | 109M | 0.505 | 73.2% | 0.629 | 82.8% | 0.694 | 47.2% |
| modernbert-embed-base | 149M | 0.535 | 75.8% | 0.669 | 86.8% | 0.826 | 65.7% |
| embeddinggemma-2 | 270M text | 0.439 | 68.0% | 0.639 | 84.8% | 0.845 | 63.5% |
| mxbai-embed-large-v1 | 335M | 0.481 | 72.3% | 0.597 | 84.1% | 0.892 | 53.0% |
| snowflake-arctic-embed-l-v2.0 | 568M | 0.568 | 80.5% | 0.668 | 87.2% | 0.791 | 62.3% |
| Qwen3-Embedding-0.6B | 596M | 0.497 | 72.6% | 0.594 | 81.2% | 0.846 | 60.7% |

Eight more were run and are not shown. None found more than
snowflake-arctic-embed-s over either the turns or the observations.
embeddinggemma-300m was not run, because its files need a login. On this
table snowflake-arctic-embed-s, which costs what the model costs, looked
like the one to move to, and it was put in.

**On two real stores.** The stores held 1,510 and 1,646 live records. Their
tapes held 970 different searches from four days of use: 517 chat messages
searched unasked, and 453 searches the agent ran itself. A search replayed
under the model in use gave the distance the tape had recorded, to within
0.005 for 92% of 10,545 pairs. The rest were records edited since.

140 of the searches were drawn at random: 90 of the agent's own, and 50 chat
messages of 15 characters or more. For each, every model's five nearest
records and the ten records the store's own search returns with that model
were put in one pool and shuffled. A language model graded each of the 3,634
pairs from 0 to 3, by the test the relevance judge applies, without being
told which model had found which record. A record graded 2 or 3 counts as
relevant, and 133 of the searches had one. The change is against
bge-small-en-v1.5, with a 95% interval from resampling the searches.

| Model | Parameters | Nearest five, nDCG@5 | Change | The store's search, nDCG@10 | Change | Relevant in its ten |
|---|---|---|---|---|---|---|
| **bge-small-en-v1.5** | 33M | 0.593 | | 0.698 | | 3.01 |
| snowflake-arctic-embed-s | 33M | 0.615 | +0.021 (−0.018 to +0.060) | 0.704 | +0.006 (−0.015 to +0.028) | 3.03 |
| e5-small-v2 | 33M | 0.592 | −0.001 (−0.039 to +0.037) | 0.693 | −0.005 (−0.030 to +0.019) | 2.98 |
| snowflake-arctic-embed-m-v1.5 | 109M | 0.653 | +0.060 (+0.025 to +0.095) | 0.720 | +0.023 (+0.003 to +0.043) | 3.16 |
| modernbert-embed-base | 149M | 0.634 | +0.041 (+0.004 to +0.078) | 0.727 | +0.029 (+0.006 to +0.052) | 3.12 |
| gte-modernbert-base | 149M | 0.609 | +0.015 (−0.023 to +0.050) | 0.697 | −0.000 (−0.023 to +0.023) | 3.01 |
| snowflake-arctic-embed-l-v2.0 | 568M | 0.650 | +0.057 (+0.016 to +0.097) | 0.722 | +0.025 (+0.002 to +0.046) | 3.14 |

Counting only grade 3 as relevant, no model differs from bge-small-en-v1.5
through the store's search by more than its interval. The grader was looser than the
relevance judge: of 1,282 pairs both had scored, it called 298 relevant and
the judge 62, with 48 in common.

| What it decided | Why |
|---|---|
| bge-small-en-v1.5 stays | The two models of its size found no more on real searches, whatever the public table said. The store's search is half full text and is weighted by kind, and the judge reads what it returns, so most of what a better vector finds is found already. |
| snowflake-arctic-embed-s was taken out again | No gain to pay for embedding every store again. It also puts short records that differ only in an id or a date closer together than bge-small-en-v1.5 does (0.21 against 0.30), so fewer duplicates could be settled without the judge. |
| Not a larger encoder, for now | Three larger models found a little more through the store's search, 0.02 to 0.03 nDCG@10, and one more relevant record in every seven searches. The smallest of them is three times the size. On a processor without AVX2, where this size already takes 250 to 400 ms a message, that is about a second. The largest did no better than the smallest of the three. |
| A model is chosen on real searches | The public table ranked snowflake-arctic-embed-s and e5-small-v2 well above bge-small-en-v1.5. The real stores did not. |

### Distances do not carry to a new model by arithmetic

While snowflake-arctic-embed-s was in, the five distance thresholds were
carried to it by matching shares: the distance under the new model that
passes the same share of pairs as the old threshold did under the old model.
On public sentences (36,340 nearest pairs of LoCoMo observations and 2,879
STS-B pairs) this said two records sit two thirds as far apart under the new
model. On the real stores' records they sit as far apart as before.

| Threshold | bge-small-en-v1.5 | Carried on public sentences | Carried on the real stores |
|---|---|---|---|
| Unasked search's distance floor | 0.78 | 0.77 | 0.77 to 0.79 |
| Disagreement distance | 0.74 | 0.50 | 0.66 to 0.68, from 547 real drafts |
| Consider distance, and the write hint's | 0.55 | 0.37 | 0.57 |
| Supersede distance | 0.25 | 0.12 | 0.24 to 0.26 by share. 0.18 by what it lets through: the closest two records that are not duplicates sit at 0.21. |
| Identical distance | 0.08 | 0.05 | One pair within it. Too few to say. |

The public numbers were wrong where it mattered. A consider distance of 0.37
passed 43 pairs of live records on the two stores, where 0.55 passes 1,693
under bge-small-en-v1.5. A disagreement distance of 0.50 would have left most drafts
with no record near enough to check against.

What this decided: a threshold is measured on real records under the model
it is for. The numbers in the right-hand column are where
snowflake-arctic-embed-s would start. For snowflake-arctic-embed-m-v1.5 and
modernbert-embed-base the same matching puts every threshold well above the
present one: a consider distance of 0.77 and 0.69, and an unasked floor of
1.06 and 0.96.

## The core

Few of the core's numbers were measured. These observations shaped it.

| What | Figure | What it decided |
|---|---|---|
| Size of a whole boot block | About 12,000 tokens | Too large to trust to one paste, so the boot is split between an inline block and a file. |
| Time in front of a paste, worst case | Before: two round trips in a row, each allowed 2.5 s, so up to 5 s. Now: one embed, a 50 ms wait for the tape and one search deadline, which is about 2.7 s with the default budgets. Derived from the budgets | The message is embedded once and shared, the tape write is beside the path, and the whole unasked search has one deadline. |
| How long one typing show lasts | About 10 s on Discord. Signal's apps drop one after 15 s | The core renews an indicator at an interval the channel gives, and treats a show as something that cannot be withdrawn. |
| A digest judged against earlier chatter | Held three times | The last wake is what a reply answers when no turn is open. |
| API errors with nobody told | About three hours, once | The operator is told on the first error turn and every tenth after it. |
| A content-filtered session looking dead | Once, until a person noticed | The core says so in the room. |
| A specialist cleared again by its own boot | Its boot starts near 36k tokens, reaches about 60k once the boot file is read, and passed its 120k line with two or three pages read for its work. Cleared seven times running, 14 minutes apart | The clear line is measured from [the floor](message-path.md#the-floor), half the setting above it. |
| Where the CLI compacts a window by itself | With the primary's model: at 368,003, 368,416, 369,109 and 367,502 tokens, four times in one day, while the statusline reported a window size of 1,000,000 and measured its used percentage against 400,000. With another model family the percentage was measured against 1,000,000, and no compaction was seen in two days | The reported window size is not where the CLI compacts, and it differs by model. A clear line above the compaction point never fires. See [auto-clear and the CLI's own compaction](message-path.md#auto-clear-and-the-clis-own-compaction). |
| How much the window grows in one turn | On one primary over 250 turns: 457 tokens at the median, 17,038 at the 90th percentile, 60,408 at the 99th and 109,245 at most | How far under a hard limit, such as where the CLI compacts, a clear line has to sit for the turn that crosses it not to cross the limit too: about 60k for 99 turns in 100, and more than 100k for every one. The warning and the agent's answer to it are one turn more before the clear. |

## The session driver and login

| What was seen | Figure | What it decided |
|---|---|---|
| A model swap confirmed late, because the status line is redrawn only when the CLI does something | The swap sat 26 s behind a long turn. A 12 s deadline called it dead twice | The swap wait of 90 s. |
| Usage-limit errors that an early pattern did not recognise | 11 went past | The limit pattern is copied from the CLI's own sentence and allows both verbs. |
| A dead login that the watcher did not recognise | "Not logged in" on every turn for 12 minutes | The dead-login pattern, and the separate look for the login screen. |
| A rate-limit window while turns still came back as limits | 99 percent used | A window under its limit ends nothing. Only a served turn does. |
| A paste's fixed cost | 0.7 s: 300 ms before Enter and 400 ms before the check, with 400 ms more for a second Enter | The paste step's budget on the message path has to be well above this. |

## The channels

Little in the channels was measured. Most of their numbers are platform
limits.

| What was seen | Figure | What it decided |
|---|---|---|
| A Discord socket open and delivering nothing while REST kept answering | Twelve minutes | [The gateway watchdog](discord.md#the-gateway-watchdog). |
| The bot's own message coming back from the gateway on a live socket | Well inside a second of Discord accepting it | The five-second wait before the stand-in opens the follow-up window. |
| A field label on the secret form | 48 characters, three over Discord's limit of 45, and Discord refused the whole form | Every string on the form is held to Discord's limits. |
| A Discord sticker lookup made while handling a message | Held every later message for up to ten seconds, the lookup's time limit | Lookups run off the message path. |
| How the Signal daemon sends a long text | The first 2,000 bytes as the body and the whole text as an attachment. The official apps show one folded message up to 64 KiB and cut it after that | A Signal reply is one message up to 64 KiB by default. |

## The specialists

Nothing in this part was sized from a measurement. One estimate shaped it.
Each specialist is a full session with its own window and its own share of
the login's allowance. Four specialists awake all day cost roughly five
agents' worth of quota on one subscription. The limit on how many run, the
account hold and the idle stop all follow from that.

## What a build should produce

Worked figures a rebuild can compare itself with.

Search and the store:

- Two unit vectors 0.7 radians apart are 0.686 apart in the index. A cosine
  distance would be 0.235.
- Two unit vectors 0.3 radians apart give a write hint with distance 0.2989
  and similarity 0.955.
- A record of kind `memory` ranked first by both halves scores
  (1/61 + 1/61) × 1.20 = 0.0393.
- A `project` record ranked first by both halves (0.6 × 2/61 = 0.0197) loses
  to a `memory` record ranked second by both (1.2 × 2/62 = 0.0387).
- `what's the widget's cost?` becomes the full-text query
  `"what" OR "the" OR "widget" OR "cost"`.
- Forty two-byte characters are 10 tokens.

Boot and recall:

- With a budget of 220 tokens and records of 100, 200, 100 and 10 tokens in
  boot order, the boot holds the first, third and fourth, uses 210 tokens,
  and reports one record of the second's kind left out.
- A record offered at 0.8 is held at 0.9 on the next turn and offered again
  at 0.96.

The session driver:

- The respawn waits over a run of exits are 2, 4, 8, 16, 32, 64 and 64 s.
- A status with windows at 12.5 and 40 percent used shows 12% and 40%.
  Percentages are cut to whole numbers and never rounded up.

The Signal channel:

- An 8,399-character reply goes as one message by default, and as five when
  `[modules.signal] split_at` is 2,000.
