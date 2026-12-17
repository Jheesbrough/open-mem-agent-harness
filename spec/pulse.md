# The pulse

Part of the [harness specification](../SPEC.md#the-pulse).

The pulse is the heartbeat. It wakes the agent when nobody has spoken to it.
There are three reasons to wake, and none of them needs a model:

- a wait that has gone overdue
- a loose end, which is a reply that announced work was starting and was
  followed by silence in that chat
- a host check that came back dirty

Beside these is the beat, a regular wake that [the specialists](specialists.md)
ask for on behalf of a session that has work in hand and has gone quiet.

A wake is a line in the agent's own session that says where to look. The
pulse never talks to anybody. Every wake is answered `acted` or `nothing`, or
becomes `ignored`, and a report counts the answers for each reason so that a
reason nobody acts on can be turned off.

Waits, wakes and the pulse's small facts live in [the store](store.md). A
heartbeat that forgot on restart would forget on exactly the nights it
matters.

## Waits

A wait is something left waiting on somebody, with a time.

| Field | Meaning |
|---|---|
| Owner | Whose wait it is. Empty is the primary. A specialist's is its caller identity, such as `specialists:ci` |
| What | The thing waited for |
| Waiting on | Who it is waiting on. May be empty |
| Due | When, in UTC |
| Turn | The turn on the tape it came from, when it came from one |
| State | `open`, `expired`, `done` or `closed` |
| May chase | Whether the agent may be told it can ask the person |

Waits arrive from [instinct](instinct.md#the-waits-pass), which finds them in
conversation, and from [the specialists](specialists.md), which hold them on
purpose.

The pulse takes a wait whose due time has already passed, and it wakes on
the next pass. Instinct reads an exchange minutes or hours after it took
place, so "back at six" can be past six when it arrives, and that is a wait
worth a wake. The callers that are told a due time as it is given refuse one
that is not still to come: the specialists' tools do, see
[the tools](interfaces.md#specialists_task), and instinct drops a due time
earlier than its exchange.

A wait that is told twice is one wait. When a new wait arrives, the pulse
looks through the same owner's open waits for a match:

1. If the new wait names a person, a match has the same person, ignoring
   case. If it names nobody, a match has the same text, ignoring case.
2. The two due times must be less than the same-wait window apart.

With a match no new wait is written. The existing one may be improved: it may
be chased if either telling allows it, and its due time moves to the earlier
of the two. It is never made worse and never moves later.

Two owners waiting on the same thing are two waits, because each wakes a
different session. The look-up and the write happen as one step, so two
sessions telling the same wait at the same moment still make one.

A caller can instead ask for a wait of its own. That wait is written as a
new wait without looking for a match, whoever it names and whenever it is
due. [The specialists](specialists.md) ask for this when the primary gives a
task: every task waits on the same specialist and many fall due together,
and each must have its own wait, because the task takes its id from the
wait. Waits that instinct finds, and waits a specialist holds for itself,
are matched as above.

## What is due

On a pass, these are the things that can wake somebody.

| Reason | Due when | Wakes | Repeats |
|---|---|---|---|
| Wait | It is open and its due time has passed | The wait's owner | Once. The wait is marked `expired` when its wake is written |
| Loose end | See below | The primary | Once ever for that reply, however long ago the wake was |
| Dirty check | A host check reported dirty | The primary | Once for each state, and again only when no wake has carried that state within the check repeat time |

Each thing has a key that says what it is: the wait's id, the chat, turn and
time of a loose end, or a check's name and state. The exact keys are under
[wake items](data.md#wake-items). "Already woken for" means a wake carried an
item with that key. For a loose end any wake ever counts. For a check only
wakes within the check repeat time count. A wait does not rely on its key:
it stops being open when its wake is written.

A wait's line says who is waited on, what for, when it was due in the
operator's time zone and how many minutes ago. See
[the wake reasons](exact-text.md#pulse-wake-reasons).

### Chasing

A wait that may be chased is one where the operator named the time and the
job is theirs. With `[memory] chase_allowed` on, the wait's line ends with a
sentence telling the agent it may ask that person once. With it off, that
sentence is left out and the rest of the line is the same, the person's name
included. The wake's item then records who a chase would have gone to, and a
`would_chase` line goes on [the tape](tape.md). Chasing a person stays off
until somebody turns it on.

## Loose ends

The pulse reads the agent's recent replies from the `sent` lines on
[the tape](tape.md#which-drafts-went-out). A reply is a draft that went out to
a chat. A stopped draft, a draft that was only checked and a send that failed
never reached anybody and do not count. Replies made before the tape had
`sent` lines are read the old way, as the tape describes.

A reply is a loose end when all of these hold:

1. It is older than the loose-end age and younger than the lookback. Without
   the lookback, the first start would wake the agent for every "on it" ever
   said.
2. Its opening, lowercased, contains one of
   [the started words](exact-text.md#pulse-started-words) as whole words. A
   word is whole when the characters on each side of it are not `a` to `z`
   or a digit. `starting` does not match inside `restarting`. The words are looked for
   only at the front. `running` anywhere in a reply is too common to mean
   anything, and at the front it is usually a promise.
3. The agent has sent no later reply to the same chat. Anything the agent
   said later in that chat is the follow-up, whatever it says. The pulse
   cannot tell a finished job from a progress note and does not try. Only
   the agent's own replies close a loose end. A later message from a person
   in that chat does not.

This is a rule about shape and it has a known cost. "It is all running fine
and has been for days" counts as a start.

The tape is read whole for this, so it is read every few minutes and not on
every pass. On a pass where the tape was not freshly read, loose ends are
skipped. An old copy would be missing the follow-up and would call a finished
job loose.

## Host checks

[Host checks](checks.md) are registered when the harness starts. None is on
by default. The pulse runs them all on its check clock and keeps the latest
results between runs.

Each check returns its name, whether it is dirty, a reason and a state. The
state is what makes a fault the same fault as last time. An empty state means
the reason is the state.

Each check runs under its own timeout. A check that crashes is turned into a
dirty result of its own that says the check itself failed. One check that
hangs or crashes costs only itself.

## One pass

Passes run once a minute, one at a time. Two passes reading the same open
wait would wake twice.

1. Expire old wakes. A wake that was delivered and has had no answer for the
   ignored time becomes `ignored`. A wake that was never delivered and is
   older than the stale time becomes `stale` and is dropped, so a core that
   was down all day does not come back to a pile of them.
2. If the morning digest is due, try to write it as a wake of its
   own for the primary.
3. If the operator has asked for quiet and the time has not
   passed, stop here.
4. Gather everything due and group it by owner. The primary
   goes first and the other owners follow in name order.
5. Each owner with something due gets one wake that carries all of
   that owner's items, provided there is room under the caps. Three things
   due cost one wake.

When there is no room, nothing is written and nothing is marked. The same
things are due again on the next pass.

A wake holds its owner, its kind, its text, its items, when it was made,
whether it was made at night, when it was delivered, and its outcome and
note. The kind is the reason when every item shares one, and `batch`
otherwise. The text is the one item's line, or a count followed by every
line.

After a pass, each new wake is handed to whoever is listening, and one `wake`
line with the new ids goes on [the tape](tape.md).

### Quiet

The operator asks for quiet with a command to [the core](message-path.md),
which gives the pulse a time. Until that time no wake is written except the
morning digest. Quiet holds the specialists' wakes and the beat as well. It
is the operator asking for calm, and silence in the rooms is only part of
that. The time is kept in the store, so quiet survives a restart.

## Caps

Before a wake is written for an owner, the pulse counts that owner's wakes
made in the last hour and in the last 24 hours. If either count has reached
its cap, the wake is not written.

What is counted:

- Only wakes with exactly that owner. The primary's count is the wakes with
  no owner. It does not include any specialist's.
- Every such wake made in the window, whatever became of it: answered,
  ignored, stale or still waiting, and the digest too.
- Not beats.

For a specialist there is a second pair of caps on the wakes of all
specialists together, counted the same way over every wake that has an
owner. A specialist's wake needs room under both its own caps and the shared
ones. The shared caps are twice the primary's, so four specialists cannot
wake sixteen times an hour between them while the primary gets four. The
primary's own room is not affected by what the specialists use.

Nothing bypasses the cap, the morning digest included. A cap with an
exception is a suggestion. The beat is the one kind that is neither counted
nor capped, because it has its own rate.

## Nights and the digest

Night is a fixed span of hours on the operator's clock, from `[agent]
timezone`.

A wake written at night for the primary is flagged as a night wake. It still
fires. The flag changes what the agent is told: work silently and hold
anything for the morning.

A specialist's wake is never flagged, even at night. A specialist cannot
speak to a person, so there is nothing to hold.

The morning digest is one wake that lists the night's wakes, so the agent
sends one summary and not a message for each thing. It is due when all of
these hold:

1. The operator's clock has reached the digest hour and it is not night.
2. No digest has been written for today's date on the operator's clock.
3. At least one night wake of the primary's was written since night began
   yesterday evening.

The digest lists each of those wakes with its id, its text, its outcome or
`unanswered`, and its note. See
[the digest text](exact-text.md#pulse-digest-text). A digest is never itself
a night wake and never lists a specialist's wake. After a quiet night there
is no digest. If the cap leaves no room, the digest is tried again on each
pass until night falls, and is then not sent for that day.

## The beat

A module can ask the pulse for a regular wake for an owner, with its own
text. [The specialists](specialists.md) use this for a session that has work
in hand and has gone quiet.

- The wake is written and handed over at once.
- The caller keeps the interval. That is the beat's whole rate limit. A beat
  does not count towards the caps and is not held back by them. A cap sized
  for reasons would either starve the beat or be used up by it.
- Quiet holds it. Nothing is written, and the caller is told there was no
  wake, without an error.

## Delivery and outcomes

The pulse hands wakes to listeners inside the process. A listener first gets
the backlog, which is every wake that has neither been delivered nor
answered, oldest first. It then gets each new wake in order. A wake that was
in the backlog is not handed over a second time. A listener that falls behind
still hears every wake, in order. Nothing is dropped.

[The core](message-path.md) is the listener.

- A wake for the primary is pasted into the session as
  [the heartbeat line](exact-text.md#heartbeat-line). The line ends with an
  instruction that depends on the wake: the digest asks for one summary to
  the operator, a night wake asks for silent work, and any other wake asks
  the agent to look and act if needed.
- The paste is tried again until it lands. The wake is marked delivered only
  after the paste. A crash between the two pastes the wake again after the
  restart, which is the better side to err on.
- A wake for another owner goes to [the specialists](specialists.md). If
  nobody takes it, it is marked delivered unread, so it cannot sit in front
  of the primary's own wakes.

The agent answers each wake through a tool on [the tool bus](tool-bus.md)
with the wake's id, an outcome and an optional one-line note.

| Outcome | Given by | Effect |
|---|---|---|
| `acted` | The agent | Every wait in the wake that is `expired` or still `open` is marked `done` |
| `nothing` | The agent | The waits stay `expired`, which is the honest record of a wait whose time came and went |
| `ignored` | The pulse | Delivered and not answered within the ignored time |
| `stale` | The pulse | Never delivered within the stale time |

Any other outcome is refused. An answer that arrives after a wake was marked
`ignored` still lands. Late is better than `ignored` standing in the report
for a wake that was dealt with. Each answer writes a `wake_done` line on the
tape.

A wait whose wake goes `stale` stays `expired`. Nobody is told about it.

Every change of a wait's state moves it from a named state and from no
other.

| Change | From | To |
|---|---|---|
| Its wake is written | `open` | `expired` |
| Its holder closes it | `open` | `closed` or `expired` |
| Its wake is answered `acted` | `expired`, or `open` when the mark at the wake did not land | `done` |

So an end somebody gave a wait is never written over. A wait its holder
closed while its wake was being written is among the wake's items, and
`acted` leaves it `closed`.

## The switch-off report

The report exists for one rule, agreed before any of this was built. See
[the switch-off rule](exact-text.md#switch-off-rule). It gives the evidence
and switches nothing off itself.

[The command's `report`](command-line.md#report) prints it. The report is
worked out from the wakes in the store each time it is asked for, and
nothing in the running harness shows it.

Wakes are counted for each reason, not for each wake. A wake that batches
three items of two reasons counts once under each reason, with the wake's
outcome. A wake with no items counts under its kind.

The report holds:

- for each reason and each ISO week, the number of wakes and how many were
  `acted`, `nothing` and `ignored`
- for each reason over the last 14 days, the same counts, the acted rate, and
  whether the rate is below one in four

The acted rate is the `acted` count divided by the sum of `acted`, `nothing`
and `ignored`, to two decimal places. A reason is below one in four when at
least one wake was answered and four times the `acted` count is less than
that sum. Exactly one in four is not below. `stale` wakes and wakes still
waiting for an answer are in the number of wakes and not in the rate.

## When something is missing, slow or wrong

| Situation | What the pulse does |
|---|---|
| The tape cannot be read | Logged. Loose ends are skipped on that pass |
| A check hangs or crashes | It is cut off at its timeout, or reported as a dirty check of its own |
| There is no room under a cap | No wake is written. The items are due again next pass |
| The backlog cannot be read for a new listener | Logged. The listener gets new wakes only |
| The store fails during a pass | The pass ends and is logged. The next pass starts from the store again |
| The session cannot take a paste | The core keeps trying. Later wakes queue behind it in order |
| A wait's due time cannot be read | The wait's line shows the stored text as it is |
| The harness restarts | Checks run and the tape is read on the first pass. Undelivered wakes are in the backlog |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Hourly cap | 4 | One owner's wakes, beats left out, made in the last hour. A fifth is not written | tuned |
| Daily cap | 30 | One owner's wakes, beats left out, made in the last 24 hours | tuned |
| Specialists' hourly cap | 8 | All specialists' wakes together in the last hour | not recorded, set at twice the primary's |
| Specialists' daily cap | 60 | All specialists' wakes together in the last 24 hours | not recorded, set at twice the primary's |
| Loose-end age | 45 min | A reply must be older than this to be a loose end | not recorded |
| Lookback | 6 h | A reply must be younger than this | not recorded |
| Opening | 200 bytes | How far into a reply the started words are looked for | not recorded |
| Ignored time | 2 h | From delivery with no answer to `ignored` | tuned |
| Stale time | 12 h | From creation with no delivery to `stale` | not recorded |
| Night | 23:00 to 07:00 | The operator's local clock. 23:00 is night and 07:00 is day | a default |
| Digest hour | 08:00 | The operator's local clock | a default |
| Pass | 1 min | Between passes | not recorded |
| Check clock | 10 min | Between runs of the host checks | not recorded |
| Tape clock | 5 min | Between reads of the tape for loose ends | not recorded |
| Tape read | 4000 lines | Newest tape lines read for loose ends | not recorded |
| Check repeat | 24 h | A dirty check in the same state wakes again after this. The same failed unit every ten minutes would spend the cap on one thing | not recorded |
| Check timeout | 30 s | One check's run | not recorded |
| Same-wait window | 2 h | Two due times closer than this, for the same person, are one wait | not recorded |
| Quoted reply | 80 bytes | Of the reply quoted in a loose end's line | not recorded |
| Digest entry | 160 and 120 bytes | Of each wake's text and note in the digest | not recorded |
| Digest length | 1500 bytes | Of the whole digest text | not recorded |
| Answer note | 500 bytes | Of the note on an answered wake | not recorded |
| Report window | 14 days | The rolling window for the switch-off rule | the rule agreed before the pulse was built |
| Switch-off rate | 1 in 4 | Compared with the acted rate over the window | the rule agreed before the pulse was built |
