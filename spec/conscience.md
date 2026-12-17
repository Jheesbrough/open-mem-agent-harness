# The conscience

Part of the [harness specification](../SPEC.md#the-conscience).

The conscience reads every draft before it leaves and answers with one of four
verdicts. It checks the draft against the agent's own rules, against a
description of how the agent writes, and against what the store already says.
It never sends anything and never changes a record, apart from writing the
starting rules when the harness starts.

It also answers two side questions for [the core](message-path.md): whether
the agent is about to reply to a message, and whether a word is owed.

## The four verdicts

| Verdict | Meaning | What happens to the draft |
|---|---|---|
| `clear` | Nothing to say | Sent |
| `check` | There is an objection worth reading | Sent, with the objection handed back to the agent |
| `stop` | The draft breaks a rule badly enough to hold it | Not sent. The agent rewrites it |
| `unchecked` | Nothing read the draft for meaning | Sent, and the agent is told it was not judged |

There is no "ok" and no way to send a stopped draft unchanged. A review that
could not run must never look like one that found nothing, which is why
`unchecked` is a verdict of its own.

## What a draft carries

The caller hands over the text and the facts a reader of the text cannot see.

| Field | Meaning |
|---|---|
| Text | The words about to be sent |
| Chat | Where they are going, for the tape only |
| Turn | The turn on the tape the review belongs to. None means the current one |
| Silent for | How long since the agent last spoke in this chat. None means unknown |
| Asked | The message this draft answers, or the heartbeat line it answers when no turn is open |
| Unanswered | Set when the agent already spoke this long ago and nobody has replied since. The draft is then a second message |
| Shared room | The draft is going to a room with people other than the operator in it |
| Voice | Whether to score the voice. On, unless the caller turns it off for this review |
| Sources | What the agent says it read or ran to back the draft, and what that showed. Empty when it gave none. Never sent |
| Record | The tool calls the agent's session actually made lately, and what each returned. Only with sources |
| Recorded | Whether the record could be read at all. An empty record from a session that ran nothing is different from a session that keeps no record |

[The core](message-path.md) works these out. The conscience trusts them,
except the sources, which are the agent's own word and are held against the
record. See [sources and the record](#sources-and-the-record).

A caller with no chat gives only the text. The review then has no message
being answered, no silence, no second-message flag and no shared room.
Everything else runs as usual: the command exemption, the shape rules, every
rule, the voice, and both store checks.

The voice score is the one check a caller can turn off for a review. Nothing
else can be left out. [The specialists](specialists.md) turn it off for a
specialist's words, which go to the primary and not to a person. With the
voice off, the voice question is not asked, and the rules and voice check
counts as answered when every rule has an answer. A voice score the judge
gives without being asked is not read. With the voice off and no live rules
there is nothing to ask, so the draft is `unchecked` for having nothing to
check against.

A record is the agent's own session, never another's. A specialist's words
carry no sources, so a review of a specialist's words, its use of the
`conscience` tool included, ignores any sources it is given and reads no
record. Held against the primary's record, a specialist's sources would name
checks that are never in it, and the judge would be told they did not
happen.

## Order of a review

```mermaid
flowchart TD
    A[Draft] --> B{Whole draft is a command?}
    B -- yes --> C[clear]
    B -- no --> D{A shape rule matches?}
    D -- yes --> E[stop]
    D -- no --> F{Empty?}
    F -- yes --> C
    F -- no --> G[Three checks at once, one deadline]
    G --> H[Rules and voice]
    G --> I[Whole-draft disagreement]
    G --> J[Claim check]
    H --> K[Combine]
    I --> K
    J --> K
    K --> L[clear, check, stop or unchecked]
```

1. If the whole draft is a command to another bot, the verdict is `clear` and
   nothing else runs.
2. If any shape rule matches, the verdict is `stop` with one objection for
   each rule that matched, and nothing else runs.
3. If the draft is empty or only whitespace, the verdict is `clear`.
4. The review takes the caller's deadline. The core sets it from
   `[memory] review_budget`. A caller that sets none gets the fallback in
   [Numbers](#numbers).
5. The live rules are read from the cache. When the draft is not for a shared
   room, the rule named by `[memory] shared_room_rule` is left out of this
   review. That rule can only apply in a shared room, so asking about it
   anywhere else can only produce a false stop.
6. Three checks run at the same time under the one deadline: rules and voice,
   whole-draft disagreement, and the claim check.
7. When the deadline passes, a check that has not finished contributes
   nothing. A check that finished exactly as the deadline passed still counts.
8. The results are combined into a verdict.

Every review reports how long it took.

## The command exemption

A draft is a command when the whole of it, after whitespace is trimmed from
both ends, has exactly this shape:

1. `!`
2. One lowercase letter, `a` to `z`.
3. Up to 31 more characters, each a lowercase letter `a` to `z`, a digit, `_`
   or `-`. Steps 2 and 3 are the command's name.
4. Then nothing more, or one space or tab followed by up to 200 further
   characters.
5. No line break anywhere.

The name has to end at the end of the draft or at a space. Nothing else may
follow it directly.

| Draft | Command |
|---|---|
| `!cancel 131` | Yes |
| `!status` | Yes |
| `!important: ship it now` | No. A colon follows the name, so this is prose and is reviewed |
| `!Cancel 131` | No. The name is lowercase only |
| `use !cancel to stop it` | No. The command is not the whole draft |
| `!cancel 131` and then a second line | No |

Commands skip the review because they are not prose. A short command scores
badly against any description of a writing voice and would be stopped.

This is the only way past the conscience. A draft that is a command is not
reviewed at all, shape rules included, so the shape above must not be
loosened.

## Shape rules

Shape rules are literal checks on typography. They need no model and each one
stops a draft on its own. A rule belongs here only if a program can be right
about it every time.

The rules look at the prose of the draft, which is the draft with these parts
replaced by a space, in this order:

1. Fenced code blocks, from three backticks to the next three backticks,
   across lines.
2. An unclosed fence, from three backticks to the end of the draft. A draft
   cut off inside a code block is code to the end.
3. Inline code, from one backtick to the next.
4. Custom emotes written as `<:name:123>` or `<a:name:123>`.
5. Emoji shortcodes written as `:name:`, where the name is letters, digits
   and underscores in either case.
6. Links that start `http://` or `https://`, up to the next whitespace.

Three rules run in this order. Each reports its first match only.

| Rule | Matches | The match that is quoted |
|---|---|---|
| `no-em-dashes` | An em dash (U+2014) anywhere, or an en dash (U+2013) with a space, tab or line break on both sides | The em dash, or the en dash with the whitespace on each side |
| `no-semicolons` | A semicolon anywhere | The semicolon |
| `no-colons` | A colon that hinges a second half off a sentence that had already finished | The colon itself, not the word that carries it |

The colon rule is tested line by line, on each colon in the line from left to
right. A colon is a hinge when all of these hold:

1. The character just before it is a letter or a digit in any script, or an
   underscore. `café:` counts.
2. At least four whitespace-separated words come before the word that carries
   the colon, on the same line. A label such as `Why:` or `Fixed:` at the
   start of a line passes for this reason. Whitespace here and below is any
   Unicode whitespace, so a tab counts as a space does.
3. What follows the colon is one of:
   - the end of the line
   - whitespace and then the end of the line
   - whitespace and then anything other than a quotation mark
   - two or more whitespace characters and then a quotation mark

A colon followed directly by a non-space character, as in `19:11`, is not a
hinge. A colon followed by exactly one whitespace character and then `"`,
`'` or `“` is not a hinge, because a colon before a quotation is an
attribution.

| Draft line | Result |
|---|---|
| `the host has been up five minutes now: all back` | Stopped |
| `I read it again last night too: the parcel is at the door` | Stopped |
| `Why: the host has been up five minutes now: all back` | Stopped, at the second colon. The label passes and the hinge behind it does not |
| `it was logged at 19:11 and again later that night: nothing else` | Stopped, at the second colon |
| `Why: the label is fine` | Passes |
| `it was logged at 19:11 and again at 19:40` | Passes |
| `she said when she saw the number: "that is the one"` | Passes |

Each shape objection names the rule, carries the rule's
[message](exact-text.md#conscience-shape-rule-messages), and quotes the prose
from the start of the match to a little past its end, cut on a character
boundary and trimmed of whitespace at both ends. The quote starts at the
match itself. A window that opened earlier once blamed the wrong colon. For
the first line of the table above, the quote is `: all back`.

## The rules cache

The rules are every live guideline record in [the store](store.md), in id
order. A retired guideline is not a rule.

The conscience keeps the rules in memory. It trusts its copy for a short time
(see [Numbers](#numbers)). After that it asks the store for a cheap version
stamp, and rereads the rules only when the stamp has changed. The stamp must
change whenever a guideline is written, retired or revived, by this process or
another.

When [the store](store.md) cannot answer, the last set read is used. A review
with yesterday's rules is better than no review. Before the first successful
read that set is empty.

When the agent writes a guideline record, the cache is dropped at once,
version stamp included, so a rule corrected in the middle of a conversation
judges the next draft.

Every boot shows the agent this same set, and the voice spec, in the
[boot file](message-path.md#boot-delivery). The review is there to catch
what slips through, not to be the first place the agent meets its own
rules: a rule seen only in an objection costs a rewrite every time it is
learned again, and on the previous store about three drafts in five drew an
objection (see [measurements](measurements.md#the-conscience)). The boot
reads the rules through this cache, so it never shows a set the next review
would not read. A specialist's boot shows the rules its own reviews ask:
the set without the rule named by `[memory] shared_room_rule`, since its
words never go to a shared room, and no voice spec, since its voice is not
scored.

## Rules and voice check

One call to [the judge](judge-and-writer.md) reads the draft against every
rule and against the voice spec.

The call is not made, and counts as unanswered, when the judge is not
available or when there are no rules and no voice spec.

The judge is given a state that holds the draft, a fixed statement of what
breaking a rule means, each rule's id, name and body, and whichever of the
draft's facts are known. The exact keys and the length limits are under
[the rule check state](exact-text.md#conscience-rule-check-state). The facts
matter:

- The message being answered is included when known. Without it, a rule about
  answering the question could not tell a report from an answer.
- The seconds since the agent last spoke are included when known. A rule about
  going quiet cannot be judged from the text alone.
- The shared-room flag is included when set. Whether naming something private
  is a report or a leak depends on where the draft is going.
- The second-message flag and its age are included when set. Each message in
  a run reads fine alone, so nothing in the text shows it is the third in a
  row. The flag's field has one fixed name, which the seeded rule about a
  second message names in its body. The name once followed the operator's
  pronouns, so with any pronouns but they/them the rule pointed at a field
  that was not there. A rule written or corrected in that time may name the
  field by the pronouns. When a live rule's body does, the flag is sent under
  that name as well, so the rule still finds it.

The questions are:

- One yes/no question for each rule, keyed by the rule's record id. See
  [the rule question](exact-text.md#conscience-rule-question).
- One score question for the voice, under a reserved key that cannot collide
  with a rule id, when a voice spec is set. See
  [the voice question and labels](exact-text.md#conscience-voice-question-and-labels).
- One yes/no question under another reserved key, when the draft has sources
  and a record. See [sources and the record](#sources-and-the-record).

The check counts as answered only when every rule that was asked about has an
answer, the voice has one when it was asked, and so has the sources question
when it was asked. A rule the judge skipped would otherwise read as zero and
pass as a rule it cleared. When the answer is incomplete, the scores that did
arrive are still used, because an answered stop must stop.

## Sources and the record

A rule about looking before claiming can only be judged against what was
looked at. The agent gives that beside a draft, as its sources: the
commands, searches and reads it made and what they showed. The sources are
never sent. Before there was a place for them, the only way past such a
rule was to write the proof into the message, where the rules about length
and saying things twice caught it, and the person had to read it either way.

The sources are the agent's own word. So with them the core hands over the
record: the tool calls the agent's own session made lately, read from its
transcript, with what each returned. A draft with no sources costs no
transcript read. Only the primary's drafts carry sources, as
[what a draft carries](#what-a-draft-carries) says.

1. A draft whose sources are empty or only whitespace is reviewed as usual,
   and nothing below applies.
2. The sources, cut to the sources limit, go into the rules and voice call
   as the agent's own note, and the fixed test gains sentences that say what
   the note is. See [the rule check state](exact-text.md#conscience-rule-check-state).
3. With a record that could be read, the record goes into the same call,
   cut to the record limit from its end, so the newest calls are the ones
   kept, and then redacted as [the tape](tape.md#redaction) redacts. An
   empty record is sent as `(no tool calls)`: a session that ran
   nothing is not a session that keeps no record. The test tells the judge
   that a check counts as done when the note points at it and the record
   shows it, and that a check the note claims and the record does not show
   did not happen. One more question is asked:
   [does the record bear the note out](exact-text.md#conscience-sources-question).
   Its answer is the borne-out score.
4. With no record, because the session keeps none or its transcript could
   not be read in time, the note is taken alone. The test tells the judge
   that a note counts only where it shows what was read or printed, and that
   one which only says something was checked shows nothing.
5. Either way the test ends by saying the note excuses nothing else. The
   draft's own words are judged as written.

A borne-out score under the borne-out floor adds
[a sources objection](exact-text.md#conscience-sources-objection). It is never
serious. The rules were told to credit only what the record shows, so a draft
that needed the sources is stopped by the rule it broke, and this objection
says why. A draft that never needed them is only a `check`. With no record
there is no score and no sources objection.

The record the core reads:

- Every tool call of the agent's own session in the lookback, from its
  transcript.
- Without the harness's own reply, edit, react, skip and conscience tools.
  A stopped draft is in the transcript as a reply call, and it is not
  evidence for the next one. How they are named there is under
  [the tool record](message-path.md#the-tool-record).
- With a channel's own speaking tools, but without their words and their
  sources, which are the agent's claim and not a check. That an upload went,
  or was stopped, stays.
- Filled newest first under a size cap, then printed oldest first, one entry
  for each call: the time, the tool, its input and its result. A long input
  or result keeps its start and its end, because a command's verdict is as
  often at the end of its output as at the start. A call with no result yet,
  one that printed nothing and one that failed are marked. The form is under
  [the tool record](exact-text.md#conscience-tool-record).
- Read under a short clock. A transcript that cannot be read in time is no
  record.

The `review` line on [the tape](tape.md#lines) keeps the sources, whether a
record was read and the borne-out score, so a draft passed on its sources can
be held against them later.

## Whole-draft disagreement check

This check looks for a stored record that says something the draft gets
wrong. It can never stop a draft. A record may be the stale side, so the
record is handed to the agent with its date and the agent decides.

1. An empty draft is answered with nothing found.
2. The draft is embedded by [the embedder](embedder.md) as a document. If
   that fails, the check is unanswered.
3. [The store](store.md) is asked for the records nearest the draft in its
   main branch, by vector, nearest first. It is asked for a fixed number (see
   [Numbers](#numbers)) and hidden records among them are left out, so fewer
   may come back. If the search fails, the check is unanswered.
4. Records are walked in that order. A record is skipped when its kind is in
   `[memory] disagree_skip`, or when it is not long term (see below). The
   walk ends at the first record farther away than the disagreement distance,
   or once enough records have been kept.
5. If no record was kept, the check is answered with nothing found. This is
   the usual case and costs no judge call.
6. If the judge is not available, the check is unanswered.
7. Each kept record is put to the judge with the draft, one call for each
   record, all at once. See
   [the whole-draft contradiction question](exact-text.md#conscience-whole-draft-contradiction-question).
   The question is directional on purpose. Asking whether two texts conflict
   invites a yes for any two records about one subject.
8. If no call was answered, the check is unanswered.
9. A record whose answer is at or over the contradiction threshold goes on to
   the subject filter, paired with the sentence of the draft it most likely
   argues with.
10. Each record that survives becomes a store objection and a `disagreement`
    line on [the tape](tape.md) with the record id, the score and the
    distance.

A record is long term unless its kind is `note`. A note is long term only
when its meta gives its horizon as `long`, which is how
[instinct](instinct.md#short-term-notes) marks one. A note with a short
horizon is not long term. Neither is a note with no horizon at all, such as
one written by hand. Both store checks use this rule.

The paired sentence is found without a model:

1. Split the draft into sentences at `.`, `!` or `?` followed by a space,
   tab or line break, and at line breaks. Trim each and drop empty ones.
2. Reduce each sentence, and the record's title and body together, to a set
   of words. Lowercase the text. A word is a run that starts with `a` to `z`
   or a digit and continues with those, `.`, `_` or `-`. Trim `.`, `_` and
   `-` from both ends of each word. Keep words of three or more characters
   that are not in
   [a fixed list of common words](exact-text.md#conscience-sentence-matching-stop-words).
   Any other character, an apostrophe or an accented letter included, ends a
   word.
3. Count, for each sentence, how many of its distinct words are in the
   record's set.
4. Choose the sentence with the highest count. The earliest wins a tie, so
   when no sentence shares a word with the record the first sentence is
   chosen.
5. Cut the chosen sentence to its length limit.

A draft with any text in it always has a paired sentence.

### The subject filter

A contradiction score is often high for a record about something else. The
subject filter asks the judge one more question for each pairing of a
sentence or claim with a record. See
[the same-subject question](exact-text.md#conscience-same-subject-question).

- An objection is dropped only when the judge answered and the answer is
  under the same-subject threshold.
- No answer keeps the objection.
- A pairing with an empty sentence or claim is not asked about and is kept.
  This guards against a writer that returns a blank claim. Asked about an
  empty claim, the judge dropped real objections.

The questions go out as one batch. [The judge](judge-and-writer.md#wide-judges-and-packing)
packs them into one call when it can.

### A store objection

A store objection names the record, the date it was written, and the sentence
or claim it was raised against. It quotes the start of the record's body. It
is never serious, so it can never turn into a stop. The wording is under
[the store objection](exact-text.md#conscience-store-objection).

## Claim check

A single wrong sentence is a small part of a whole draft and often shares no
words with the record that would catch it. So each claim in the draft is
searched for and judged on its own.

The check does not run, and counts as unanswered, when `[memory] no_claims` is
set, when there is no [writer](judge-and-writer.md#the-writer), when the judge
is not available, or when the draft is empty.

1. The judge is asked whether the draft states anything memory
   could show to be wrong. See
   [the makes-claims question](exact-text.md#conscience-makes-claims-question).
   The score goes on the tape as a `prefrontal_gate` line. No answer leaves
   the check unanswered. A score under the gate answers the check with
   nothing found.
2. The writer pulls the checkable claims out of the draft. Each
   claim comes with a topic, which asks after the job the claim is about, and
   a named phrase, which is the answer the draft gave. If the writer fails or
   does not return a list of claims, the check is unanswered. An empty list
   answers the check with nothing found. The writer's call ends at its own
   timeout or at the review's deadline, whichever comes first.
3. The kinds to search are every kind that any record in the store has,
   hidden records and every branch included, except those in
   `[memory] disagree_skip`. If none are left, the check is answered with
   nothing found. An empty kind list would otherwise mean no filter.
4. Each claim is searched for twice, once by its topic and once by its named
   phrase. A search with an empty phrase finds nothing. Each search embeds
   the phrase alone as a question and runs [the store's](store.md) combined
   search. The words searched for are the phrase, a space, and the claim, in
   both searches. The search reads the main branch, is limited to those kinds
   inside the search itself, and is asked for the claim search limit. From
   its results, in order, the long-term records are kept, up to the claim
   depth.
5. The topic search's records come first and then the named search's. A
   record found by both counts once. A claim can therefore have up to twice
   the claim depth in records. A document from somebody else's repository is
   dropped (see below).
6. Each pairing of a claim with a record gets two yes/no
   questions: does the record contradict the claim, and does it back the
   claim. See [the claim questions](exact-text.md#conscience-claim-questions).
   The pairings go out as one batch, packed when the judge can take it. A
   pairing counts only when both answers came back. If there were pairings
   and none was answered, the check is unanswered.
7. A claim whose best backing score is at or over the
   support threshold is dropped. A claim that memory backs is not argued
   with, even when another record seems to contradict it.
8. For each remaining claim, every record at or over the
   contradiction threshold goes through the subject filter, strongest first.
   All of them are asked about. When the strongest is about something else,
   the next may be the record that was right.
9. The strongest contradiction that is on subject becomes one
   store objection for that claim, and a `disagreement` line on the tape.
   Every other claim that was not dropped as backed is unsure. That covers a
   claim with no contradiction on subject, a claim no record was found for,
   and a claim whose pairings all went unanswered while other claims' were
   answered.
10. A `prefrontal` line on the tape records how many claims, pairings,
   answered pairings, contradictions and unsure claims there were. The names
   `prefrontal_gate` and `prefrontal` are kept because existing tapes hold
   them.
11. All unsure claims are reported in one
    [unsure objection](exact-text.md#conscience-unsure-objection). It never
    changes the verdict. Most of what a reply says about work just done is
    not in memory yet.

A record counts as a document from somebody else's repository when its kind
is `doc`, its title has the form `repository/rest`, the repository is not in
`[memory] own_repos`, and the repository's name does not appear in the claim,
its topic or its named phrase. Names are compared after reducing both sides
to lowercase letters and digits. Such documents score just over the threshold
against any line about the agent, so the rule is fixed here and not left to
the judge. It only matters to a store that holds imported repository
documents under that kind and title form. In any other store it does
nothing.

## Combining the checks

Three things come out of the checks: objections from the two store checks,
objections from rules and voice, and whether rules and voice answered at
all.

### Objections from the store checks

These are store objections and the unsure objection. A store objection is a
real one. The unsure objection is not, and never changes a verdict.

### Objections from rules and voice

- A voice score under the voice floor is
  [a voice objection](exact-text.md#conscience-voice-objection). Under the
  voice stop it is serious. The score is read as a fraction, so 1.49 and 0.99
  mean different things.
- Every rule whose score is at or over its own floor is an objection that
  carries the rule's name and whole body. At or over the rule stop it is
  serious. A rule's floor is its own entry in the per-rule floors when it has
  one, and the general rule floor otherwise. No second gate is applied.
- A borne-out score under the borne-out floor is a sources objection. It is
  never serious. See [sources and the record](#sources-and-the-record).

The voice is always consulted. It is not held back until the rules pass.

When rules and voice did not answer, the scores that did arrive are still
turned into objections this way. A partial answer can only make the verdict
stricter.

### The verdict

Work it out in this order and stop at the first line that applies.

| Condition | Verdict |
|---|---|
| Any rule or voice objection is serious, whether or not rules and voice answered in full | `stop` |
| There is a real store objection | `check` |
| Rules and voice did not answer | `unchecked` |
| There is a rule, voice or sources objection | `check` |
| Otherwise | `clear` |

Only the rules and voice check decides `unchecked`. A slow store search or a
slow claim check never makes a draft unchecked. An unchecked draft with a
real store objection is a `check`, because something did read it.

### The unchecked objection

When rules and voice did not answer, the list also carries
[the unchecked objection](exact-text.md#conscience-unchecked-objection). It
says why nothing read the draft, in its own words for each cause. The first
cause that applies is used.

| Cause | When |
|---|---|
| No judge is configured | The judge is `none` or has no credential |
| Nothing to check against | There are no live rules and no voice spec |
| The review ran out of time | The deadline passed before the rules and voice call came back |
| The judge did not answer | The call failed, or came back without an answer for every rule, the voice and the sources question |

### The order of the list

1. Store objections from the whole-draft check, nearest record first.
2. Store objections from the claim check, in the order the writer listed the
   claims. One about a record that the whole-draft check already raised is
   left out.
3. The unsure objection.
4. The unchecked objection, unless the verdict is `stop`.
5. Rule objections, highest score first. Rules with the same score stay in
   id order.
6. The sources objection.
7. The voice objection.
8. The unchecked objection, when the verdict is `stop`.

The order decides how the lines read. It does not decide what the
`unchecked:` note says. That note always gives the unchecked objection's
words, wherever the objection sits, and never the unsure objection's.

## Objections

An objection holds:

| Field | Meaning |
|---|---|
| How | One of `shape`, `judge`, `voice`, `sources`, `store`, `unsure`, `nothing` |
| Guideline | The rule's name, the record's id, or `voice`, `sources`, `unsure`, `unchecked` |
| Says | The words for the agent |
| Matched | The quoted prose, for a shape objection |
| Probability | The judge's score, for a rule or a store objection. A sources objection has none: its borne-out score is in its words, and on the tape line as `borne_out` |
| Score | The voice score out of 3 |
| Serious | Whether this objection alone stops the draft |
| Source | Where the rule came from |
| Record | For a store objection, the record's id, title and written date |
| Claim | The sentence or claim a store objection was raised against |
| Claims | The claims memory was silent on, for an unsure objection |

Each objection also has a one-line form, described under
[the objection line](exact-text.md#conscience-objection-line).

## What the agent is shown

[The core](message-path.md) turns a review into what the agent reads.

| Verdict | The agent sees |
|---|---|
| `stop` | The send fails with [the stop refusal](exact-text.md#core-tool-answers), which lists every objection line |
| `check` | The send succeeds. Its answer carries a `check:` [verdict note](exact-text.md#verdict-note) with the objection lines |
| `unchecked` | The send succeeds. Its answer carries an `unchecked:` note with the unchecked objection's words, which give the cause |
| `clear` with unsure claims | The send succeeds. Its answer carries an `unsure:` note |
| `clear` | The plain answer |

A stopped draft has no override. The agent rewrites the text and sends again,
and the new text is reviewed from the start. A repeat of a call that already
went out is a different thing. [The core](message-path.md) recognises it and
answers with the first run's result and its note without a second review.

An edit to a sent message is reviewed like a reply. A caller can also ask
for a review without sending, through the conscience tool on
[the tool bus](tool-bus.md), which returns the verdict and the objections in
full. The tool runs the review the caller's own words would get. For the
primary that is a reply to the chat it names. For a specialist it is a review
with no chat and no voice score.

When there is no store, or the review fails or runs past its budget, the core
makes an `unchecked` review itself with the reason, and sends.

## The tape

Each review writes one `review` line on [the tape](tape.md) with the draft,
the verdict, the time taken in whole milliseconds, the chat, a short form of
each objection and the silence when known. The short form is the objection's
kind, its guideline and a score. The score is the voice score for a voice
objection, and otherwise the probability when it is above zero. A draft with
sources adds them, whether a record was read, and the borne-out score when
there is one.

A review is not a reply. A stopped draft, a draft checked through the
conscience tool and a send that failed were all reviewed and never went out.
[The core](message-path.md) writes a separate `sent` line after a send
succeeds, and [instinct](instinct.md) and [the pulse](pulse.md) take the
agent's replies from those. See
[which drafts went out](tape.md#which-drafts-went-out).

## Seed rules and the voice spec

### The voice spec

The voice spec is plain text that describes how the agent writes, one
checkable statement to a line. It comes from `[memory] voice_file` when set.
Otherwise the [default voice](exact-text.md#conscience-default-voice) is used,
which is a placeholder for the operator to replace. `[memory] voice_off` turns
the voice score off altogether. Concrete, observable lines work. Vague ones
found nothing when they were tried.

### Seed rules

A seed rule has a name, a mistake and a reason. It is phrased as the mistake,
because a draft never looks like a rule. It looks like the mistake. The
judge reads the reason with the rule, so each default rule's reason is about
that rule and no two share one. Every default rule's body passes the shape
rules itself.

The seed set comes from `[memory] seed_rules_file` when set, and otherwise
from the [default seed rules](exact-text.md#conscience-default-seed-rules).
`[memory] seed_off` seeds nothing. The file format is under
[the seed rules file](interfaces.md#the-seed-rules-file). A file that is
missing or malformed stops the harness from starting.

Each seed rule becomes a guideline record, as described under
[the seed rule record](exact-text.md#conscience-seed-rule-record). The record
is marked as seeded and carries a fingerprint of its body.

Seeding runs at every start, so a rule added to the set reaches a store that
already has rules.

1. Note the time, less one second. Every write in this pass is dated with it.
2. Read every guideline record, live or retired.
3. For each seed rule:
   - If the store has no record with its id, write it.
   - If the record is retired, leave it. Rewording a seed must not bring a
     retired rule back.
   - If the record is no longer what was last seeded, leave it. A correction
     made in the store wins over the file. The record is unchanged when it
     still has the seeded mark and its fingerprint matches its body, or it has
     the mark and no fingerprint.
   - If the body is already the same, leave it.
   - Otherwise write the new wording.

Because each write is dated just before the read, [the store](store.md)
refuses it when a correction landed after the read. The one second is there
because stamps hold whole seconds.

A rule taken out of the seed set stays in the store until somebody retires
it.

## The two side questions

### Will the agent answer

[The core](message-path.md) asks this before it shows a typing indicator,
because an indicator cannot be taken back quickly. The conscience gives the
judge the message, who sent it, the room, whether others can read the room,
whether the message mentions or replies to the agent, and the last few lines
of the chat. See
[the will-answer question](exact-text.md#conscience-will-answer-question).

It returns the probability, or no answer when the message is empty or the
judge did not answer. The core decides what to do with either.

### Is a word owed

[The core](message-path.md) asks this when a turn has been open for a while.
The conscience gives the judge what was asked and a number of seconds. The
core passes how long the turn has been open. The field that carries it is
named for the time since the agent last spoke, and for an open turn the two
are the same thing to the judge: how long the person has waited. See
[the owed question](exact-text.md#conscience-owed-question).

It returns the probability and whether it is at or over the owed threshold.
With no answer it returns "not owed", so a judge that is down never causes a
nudge.

## When something is missing, slow or wrong

| Situation | What the conscience does |
|---|---|
| No judge, or the judge is unavailable | Shape rules still stop. Every other draft is `unchecked`, and says no judge is configured |
| No rules and no voice spec | The rules and voice check is unanswered, so the draft is `unchecked`, and says there is nothing to check against |
| The judge skips a rule or the voice | `unchecked`, saying the judge did not answer, unless a score that did arrive stops the draft |
| The deadline passes | Unfinished checks contribute nothing. If rules and voice is one of them the draft is `unchecked`, and says the review ran out of time |
| The store cannot give the rules | The last set read is used |
| The embedder or the vector search fails | The whole-draft check is unanswered. The verdict is unaffected |
| The subject question is unanswered | The objection is kept |
| No writer, or the writer fails to split the draft | No claim check. Rules and voice are unaffected |
| A claim pairing is unanswered | That pairing is ignored |
| A judge answer is not a finite number | Treated as no answer |

## Numbers

Lengths are in bytes, cut on a character boundary, unless they say otherwise.

| Number | Value | Applies to | Source |
|---|---|---|---|
| Fallback review budget | 3 s | Deadline for a whole review when the caller sets none | not recorded |
| Rule floor | 0.5 | A rule's probability at or over this is an objection, unless the rule has its own floor. A rule scoring 0.49 is silent | tuned |
| Rule stop | 0.8 | A rule's probability at or over this stops the draft | measured, no figures recorded |
| Per-rule floors | 0.65 for `guideline:no-serial-messages`, 0.7 for `guideline:no-answering-without-looking` | Replace the rule floor for records with those two ids, which are built-in rules. The stop stays at 0.8. Every other rule, an operator's own included, uses the rule floor. There is no setting for a rule's floor | tuned, from every firing of those rules on the tape |
| Voice floor | 1.5 out of 3 | A voice score under this is an objection | measured. A page of hedging scored 0.79 and an ordinary finding 2.84 |
| Voice stop | 1.0 out of 3 | A voice score under this stops the draft. Exactly 1.0 does not | tuned |
| Disagreement distance | 0.74 | Largest distance, L2 between unit vectors, from the draft to a record for the whole-draft check. Tighter than the unasked search's floor on purpose | tuned |
| Disagreement depth | 3 | Records kept for the whole-draft check | not recorded |
| Disagreement fetch | 12 | Nearest records the store is asked for, four times the depth. Hidden ones among them are dropped, then the kinds are filtered | not recorded |
| Contradiction threshold | 0.6 | A contradiction answer at or over this raises the record | not recorded |
| Same-subject threshold | 0.3 | A same-subject answer under this drops the objection. Low, because a stray objection costs a read and a lost one lets a wrong reply out | not recorded |
| Claim gate | 0.4 | A makes-claims answer at or over this runs the claim check | measured on ten drafts. Thanks, plans, questions and opinions scored 0.14 or under. Statements of fact scored 0.54 or over |
| Claim depth | 5 | Long-term records kept from each claim search | tuned. Three missed a record that ranked fifth |
| Claim search limit | 10 | Results asked of each claim search, twice the depth | not recorded |
| Support threshold | 0.55 | A backing answer at or over this drops the claim. One claim scored 0.94 backed and 0.84 contradicted by an unrelated note | not recorded |
| Calls at once | 16 | Judge calls in flight at once in the two store checks | not recorded |
| Rules cache trust | 2 s | How long the cached rules are used before the version stamp is checked | not recorded |
| Owed threshold | 0.5 | An owed answer at or over this is reported as owed | not recorded |
| Draft sent for rules | 2000 | Bytes of the draft in the rules and voice call | not recorded |
| Rule body | 800 | Bytes of each rule's body in that call | not recorded |
| Asked | 2000 | Bytes of the message being answered | not recorded |
| Voice spec | 3000 | Bytes of the voice spec in that call | not recorded |
| Sources | 3000 | Bytes of the agent's sources in that call. The same cut as the voice spec, so a pasted log cannot outweigh the draft and rules it is there to support | not recorded |
| Record sent | 8000 | Bytes of the record in that call. The cut keeps the end, because the record is oldest first and the newest calls are the ones a reply cites. The core builds the record to the same size, so this bites only on a caller that did not | not recorded |
| Borne-out floor | 0.5 | A borne-out score under this adds a sources objection | first guess, the judge's midpoint. Every score is on the tape's `review` line so it can be measured |
| Record lookback | 30 min | How far back the core reads the session's tool calls. What a reply checks, such as what is running or how full a disk is, moves on a scale of minutes, and older proof is of a different state | not recorded |
| Record cap | 8000 bytes | The record the core builds, filled from the newest call back. The same figure as the record sent, so nothing the core kept is cut again | not recorded |
| Record entry | 300 and 600 characters | A call's input and its result in the record. Longer ones keep half at each end | not recorded |
| Record clock | 1 s | Reading the record from the transcript | not recorded |
| Draft sent for contradiction | 8000 | Bytes of the draft in the whole-draft question | not recorded |
| Record text | 8000 | Bytes of a record's body shown to the judge | not recorded |
| Claim or sentence | 1000 | Bytes of a claim or paired sentence | not recorded |
| Draft sent for subject | 2000 | Bytes of the draft in the same-subject question | not recorded |
| Draft sent for the gate | 4000 | Bytes of the draft in the makes-claims question | not recorded |
| Record quoted | 600 | Bytes of a record's body in a store objection | not recorded |
| Claim on the tape | 200 | Bytes of the claim on a `disagreement` line | not recorded |
| Chat lines | 500 each | Bytes of each earlier chat line in the will-answer question | not recorded |
| Message | 2000 | Bytes of the message in the will-answer and owed questions | not recorded |
| Matching word length | 3 | Fewest characters for a word to count when pairing a sentence with a record | not recorded |
| Words before a colon | 4 | Words that must come before the word carrying a hinge colon. A plain test for any word followed by a colon fired 55 times on the rules' own text | tuned |
| Shape quote | 20 | Bytes quoted after the end of a shape match | not recorded |
| Command name | 32 | Most characters in a command's name, after the `!` | not recorded |
| Command tail | 200 | Most characters after the name | not recorded |
| Seed fingerprint | 16 | Hexadecimal characters kept from the SHA-256 of the rule body | not recorded |
| Seed backdate | 1 s | Taken off the time of the read to date seed writes | not recorded |
