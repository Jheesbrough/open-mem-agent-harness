# The specialists (optional)

Part of the [harness specification](../SPEC.md#the-specialists-optional).

Off unless `[modules.specialists] enabled` is set. With it off the harness
behaves as if this part did not exist.

## What a specialist is

A specialist is one more long-lived session of the CLI, run by
[the session driver](session.md), that is the expert on one thing: a topic,
a system, a kind of work. It is a real session whatever the primary is.
With `[session] driver` set to run no session for the primary, specialists
still run, and the lines this part would paste into the primary are logged. The primary hands it tasks. It may
also hold standing goals that it works at between tasks. It boots from a
role record in the store, so what it learns stays across clears and
restarts.

The rule for the whole system is one voice. Only the primary can put a word
in front of a person, and every such word still passes the primary's
conscience. A specialist is a session the primary delegates to. It can talk
to the primary and to other specialists and to nobody else. Its words reach
the primary as messages on a channel named `specialists`, and the primary
answers them with the same `reply` it uses for a person.

This part is built as a channel that also runs sessions. It reaches the rest
of the harness only through [the host surface](host.md), so it knows nothing
about rooms, other channels or how a message is delivered to a person.

Known and running are different things. A specialist on the roster costs
nothing until it has work. It is started when work arrives and stopped when
it has had none for a while. Stopping loses its context window and nothing
else.

```mermaid
stateDiagram-v2
    [*] --> stopped
    stopped --> starting: a task, an owned wake, or the start check
    starting --> running: boot pasted
    starting --> stopped: the start failed, or a stop was asked for
    running --> stopping: idle, exit burst, login needed, failed boot, retire
    stopping --> stopped
```

A running specialist under any hold is shown as held. Held is a condition of
running, so a held specialist still counts as running everywhere below.

## Words used in this part

| Word | Meaning |
|---|---|
| Unfinished task | A task in state open or stuck. See [a task's states](#a-tasks-states). |
| Has work | It has `always`, or an unfinished task, or a live goal record directly under its role record. Decides whether it is started and whether it is adopted. |
| Work in hand | The same, except that a stuck task does not count. Decides whether it gets a regular wake. |
| Nothing to do | No unfinished task, no open turn, no live goal, and not `always`. Decides the idle stop. |
| Put forward | On the list the start check works through. Every specialist is put forward when the harness starts. Later, one added with `always` is put forward, and one stays put forward while it waits for a slot, a backoff or an answer from the store. |
| Open turn | A task or a peer's ask that has landed in a specialist and that it has not followed with a tell. See [Nudges](#nudges). The number of open turns is what the roster and a specialist's `status` call its open asks. |
| Still | The session has answered everything pasted into it and has written nothing for the time given. See [the session driver](session.md#busy-and-quiet). |

## What a specialist holds

| Thing | What it is |
|---|---|
| Name | Two to 32 characters: a lower-case letter, then lower-case letters, digits or hyphens. `primary` is reserved, because it is where a specialist addresses the primary. The name is used for its session, its directories, its default role record and a header field, so it is kept to what all four accept. |
| Caller identity | `specialists:<name>`. The session driver sets it when it launches the session, and every tool call the session makes carries it. See [the tool bus](tool-bus.md). |
| Role record | One record in the store that says what it is expert in, what it is for, how it works and what it may not do. Its id is `identity:specialists/<name>` unless the roster names another. |
| Session | Its own session under the session driver, with its own state directory. Its session name is made from the specialist's name and can never equal the primary's or another specialist's. Two specialists cannot share one because their names differ. The primary's is a setting, so a specialist whose session name would equal it is refused: see [declaring a specialist](#declaring-a-specialist). |
| Working directory | Where the CLI runs and reads its instructions file. Its own unless the roster names one. |
| Instructions file | [The specialist brief](exact-text.md#the-specialist-brief), written into the working directory as `CLAUDE.md` when that directory has none, and kept up to date while it is still the file the harness wrote. A file the operator put there, or one anybody has changed, is never overwritten. See [starting](#starting). |
| Login | The primary's, unless the roster gives it a home directory of its own. |
| Model | Its own from the roster, else `[modules.specialists] model`, else the model the primary is on, so that it is as able as the agent that briefs it. |
| Tasks | The work the primary has given it and it has not finished. |
| Paste queue | Blocks waiting for a hold to lift, in order. |
| History | The last messages exchanged with it, both ways. |
| Records | Whatever it wrote to the store, filed under its role record. |

## What a specialist cannot reach

- It has no tool that sends to a chat. The tools it is shown are the two
  this part adds for it (`specialists_tell`, `specialists_wait`) and the
  shared ones: `recall`, `remember`, `open`, `revive`, `conscience`,
  `wake_done`, `status`. A tool it was not shown answers as if it did not
  exist. See [the tool bus](tool-bus.md).
- `specialists_tell` accepts only `primary` or a specialist's name as the
  recipient. Anything shaped like a chat id is refused.
- It can ask a peer for a fact. It cannot give a peer a task. Only the
  primary assigns work, so every task is something the primary holds a wait
  on and nothing fans out unseen.
- Its `status` shows its own model, window and open asks, and whether the
  primary is busy. It does not show channels, other specialists or the
  primary's open chats. See [the tool bus](tool-bus.md#the-tools-on-the-bus).
- It can search and read the whole store. Memory is shared on purpose.
- The CLI's own tools (shell, files) are whatever its launch arguments
  allow, which are the primary's unless the roster says otherwise. The
  harness does not sandbox a specialist. The brief is the fence.

### The trust boundary

This is a limit of the design. The caller identity is set from the
session's environment, and any process running as the same operating-system
user can open the tool bus and leave the identity out or forge it. Tool
scopes keep an honest specialist from reaching a person by mistake. They do
not stop a hostile one. A specialist that must be unable to reach the
operator has to run as a different user, with its own home directory under
another account.

## Declaring a specialist

There are two ways, and the result is the same.

1. A roster entry in the configuration, one table per name. These are known
   on every start.
2. `specialists_add`, called by the primary while the harness runs. These
   are saved so that a restart knows them.

In both cases the role record is written from the given brief text when the
store has no record under that id. Once the record exists the brief text is
ignored, because the specialist owns the record from then on. Adding a
specialist never starts it.

For a roster entry this happens each time the harness starts, before any
specialist is started. An entry with no record and no brief is not an
error. It is logged, the specialist stays on the roster, and when it starts
it is pasted the line that says its boot could not be read.

`specialists_add` does this, in order:

1. Checks the name, refuses one already on the roster and one whose session
   name would be the primary's, and checks the wake interval if one was
   given.
2. Holds the name, so that a second add of it is refused until this one has
   finished, and ends a session an earlier run of the harness left under it
   (see [Restart and recovery](#restart-and-recovery)). If that session
   cannot be ended the add fails.
3. Creates the working directory.
4. Reads the role record.
   - None: a brief is required. The record is written with kind
     `identity`, a title naming the specialist, the brief as its body, and
     two marks: active, and the specialist's name.
   - Marked retired: it is marked active again and the retirement note is
     removed. The body is replaced only if a brief was given.
   - Any other record: it is marked with the specialist's name if it does
     not carry one. The body is left alone. Nothing checks whose record it
     was. See [taking over a record](#taking-over-a-record).
5. Adds the specialist to the roster and saves it. One added with `always`
   is put forward for the next start check.

The role record is written last of the steps that can fail, so an add that
is refused leaves the store as it was.

With no store attached a specialist can still be added. It will boot with
no memory, and the answer says so.

At harness start the saved roster is read over the configured one. A name
in both is the configuration's. A configured specialist that was retired
while running stays off. A saved name that fails the name rule is skipped.
The saved roster holds only what `specialists_add` can set. A login home or
launch arguments found in it are not read, and are logged.

A specialist's session name is made from its name, and the primary's is
`[session] tmux_session`. If any name on the roster, configured or saved,
would give a session the primary's name, the harness does not start and
says which name and which setting. One session would otherwise be driven
as both. With no session for the primary there is nothing to collide with.

A retired configured name can be added again with `specialists_add`. The
name is taken off the retired list and its role record is marked active.
Until the next harness start the specialist runs with the options the tool
was given. From the next start, if the entry is still in the configuration,
the configuration's entry is the one used.

## Starting

Three things start a stopped specialist: a task, a wake addressed to it,
and the start check. A specialist that was running when the harness
stopped is adopted at the next harness start, which is described under
[Restart and recovery](#restart-and-recovery).

The start check runs once when the harness starts and again on each tick of
[the minute clock](#the-minute-clock) while anything is left over. It looks
at each specialist put forward, in name order, and starts it when it has
`always`, a task that is not finished, or a live goal record directly under
its role record. One with none of those is left stopped until a task
arrives. Starts run one at a time in the background, because a launch takes
seconds and several at once would read and write the same CLI settings
files.

- If the store cannot say whether a goal exists, the specialist stays put
  forward and is looked at again next tick. An error is never read as "no
  goal".
- If the limit on running specialists is reached, that specialist and every
  later one stay put forward. Name order means the same specialists win the
  slots on every start.
- A start that fails for another reason is tried again after a backoff.

A start does this:

1. If the specialist is already running, nothing. If another start is in
   flight, wait for it and report its result. If a stop is in flight, wait
   for it and then start.
2. Take a slot. The count of specialists starting or running, held ones
   included, must be under `[modules.specialists] max`. The count and the
   change of state happen together, so every path that starts a specialist
   shares the one limit.
3. Create the working and state directories. Write the brief if the working
   directory has no instructions file, with the name, the role record id
   and the regular-wake interval that applies filled in. If the file there
   is byte for byte the one this part last wrote, and the brief would now
   read differently (the interval was changed, or a newer harness says
   more), write it again. Whether the file is its own is told by a sum of
   what was written, kept in the state directory. A file with no such sum,
   or one that no longer matches it, is somebody else's and is left alone.
   The brief and its sum are each replaced whole and never written into,
   so a harness that dies part-way leaves the old brief or the new one and
   never half of one, which would match no sum and be left alone for good.
   While a new brief is going in, the sums of both the new and the old are
   kept, and a file that matches either is this part's own, so whichever
   brief such a harness left is still brought up to date later.
   Write the model into the session's own saved settings, which the session
   driver applies on every launch, so a relaunch after an exit keeps the
   model.
4. Launch the session in a new conversation, with the specialist's caller
   identity, on the primary's login or its own. The session lives as long
   as the harness does, not as long as the tool call that caused the start.
5. Paste the boot (see [Memory](#memory)).
6. Mark it running. If the account hold stands and it shares the primary's
   login, it is held at once and pasted the hold notice. Otherwise, if its
   paste queue is not empty, the queue starts to flow.
7. Paste every unfinished task again, oldest first, each under a new
   message id and marked as pasted again. A task already on the paste queue
   is not pasted twice. Each opens a turn for [the nudge](#nudges). A task
   has at most one open turn, so pasting it again where it already has one
   opens no second. One whose paste fails joins the paste queue, and the
   minute clock tries it again.

Giving a task, pasting the unfinished tasks again and withdrawing a task
are each one step for a specialist and never overlap. A task given while a
start or a clear is pasting tasks again waits for that to finish, so it is
not pasted twice.

A task's block is never pasted once the specialist's done for that task
has been taken. A done is taken when it has passed its review, and from
that moment the task is finished, in the saved list too. That is before
the primary has the message, which the core can take minutes over. So a
start, a clear, an adoption or a relaunch that happens while the primary is
still to be told does not paste the task, however long that lasts.

Three things keep this true whatever the order.

- A done that is still being reviewed has been neither taken nor refused.
  Before a task's block is pasted, whether it is being pasted again or is
  coming off the paste queue, such a tell is waited for, up to the settle
  bound, and the task is then looked at again. This only saves pasting a
  block that is about to be taken back. Nothing else rests on the bound.
- The task is looked at once more at the last moment before its block goes
  in, in one step with the paste. A done that is taken waits for a paste of
  the block that is already going in, so the block is then either in the
  window or will never be pasted.
- A done takes any copy of the block off the paste queue, as a withdrawal
  does. When it finds the block already in the window, pasted there after
  the done arrived, the window is told: see
  [a done from an earlier window](#a-done-from-an-earlier-window).

Without this a clear or a start that overlapped a done pasted the finished
task into the new window, and the specialist did the work again and had
its second done refused.

A start always asks the session driver for a new conversation. Every stop
this part makes is on purpose, and a specialist stopped on purpose must not
get its old window back under a fresh boot. The old conversation carries on
in three cases only, and none of them is a start in this sense: the session
driver's own relaunch after an exit, a session adopted when the harness
starts, and a session relaunched when the harness starts because it did not
outlive the harness. The last two are under
[Restart and recovery](#restart-and-recovery).

A stop asked for while a start is running is honoured as soon as the start
reaches its next step. The half-started session is stopped and the start
fails. A session is never left running with nothing watching it.

## Giving a task

`specialists_task` is the only way work is given. A reply is a word in the
conversation and never a task, so every piece of handed-off work has an id
and a wait.

```mermaid
sequenceDiagram
    participant P as Primary
    participant M as Specialists
    participant U as Pulse
    participant S as Specialist
    P->>M: specialists_task(name, text, due)
    M->>S: start if stopped, boot
    M->>U: open a wait owned by the primary
    M->>S: paste the task with its id
    S->>M: specialists_tell(done, task, text)
    M->>P: inbound message "(done, task t-N) ..."
    M->>U: close the wait
```

1. The specialist must be on the roster and the text not empty. The due is
   a time still to come, or a duration from now. With none it is one day.
   A time that has passed is refused.
2. A stopped specialist is started. At the limit the call is refused with a
   message that says how many are running and names the ones with no
   unfinished task, which could be retired.
3. A wait is opened with [the pulse](pulse.md), owned by the primary and
   waiting on the specialist's caller identity. What it says is the first
   line of the task, cut short. Each task has a wait of its own, even when
   two tasks for one specialist fall due close together. The pulse merges
   waits that look alike, so this part asks it for
   [a wait that is never merged](pulse.md#waits).
4. The task id is `t-` and the wait's id. The task is saved with its full
   text, so a specialist started later can be given it again, and with
   whether it has landed in the session yet.
5. The task is pasted into the specialist as
   [a task block](exact-text.md#blocks-pasted-into-a-specialist) and opens
   a turn for the nudge.
6. If the paste had to queue, the answer says so. If the paste failed
   outright, the wait is closed as expired and the task removed, so that a
   retry does not leave two of each.

There is no second task table in the store. The wait is the task as far as
the store is concerned. The pulse tells the primary when the due passes,
and this part never duplicates that.

The due decides one thing: when the primary is woken about the task. When
it passes, the pulse wakes the primary and the wait is no longer open. The
task itself is unchanged. It stays the specialist's until the specialist
answers done, the primary withdraws it, or the specialist is retired. A
restart of the harness and the passing of the due do not end it. Until
then it is work in hand, it is pasted again after a start or a clear, and
it can be answered with done or stuck.

### A task's states

| State | Meaning | Entered by | Left by |
|---|---|---|---|
| Open | The specialist's work. | `specialists_task`. | Done, stuck, a withdrawal, a retire. |
| Stuck | Still the specialist's, and waiting on the primary. Kept, pasted again and answerable like an open task. It is not work in hand. | A stuck tell. | Done, another stuck, a withdrawal, a retire. |
| Done, closing | Finished. Not the specialist's work any more. | A done being taken. | The primary having the message and the store closing the wait as closed. The task is then removed. The minute clock retries both. |
| Ended, closing | Withdrawn, retired with its specialist, or rolled back after a paste that failed. Not the specialist's work any more. | Any of those three when the store would not close the wait. A withdrawal whose block has not yet reached the specialist, whatever became of the wait. | The minute clock closing the wait as expired, once no withdrawal is still owed. The task is then removed. |

A task answered done is in the done, closing state from the moment the
done is taken until the primary has the message and the wait is closed. In
the usual case that is a moment. A withdrawn task is removed straight away
when the store closes its wait at once, and never enters a closing state.
The exceptions are a task whose window is still owed a word: a withdrawn
task whose withdrawal block is still waiting to be pasted, described under
[Withdrawing a task](#withdrawing-a-task), and a finished task whose block
is in a window that has still to be told, described under
[a done from an earlier window](#a-done-from-an-earlier-window). Only open
and stuck tasks are unfinished.

## Withdrawing a task

`specialists_cancel` takes a specialist and a task id and ends that one
task without retiring the specialist.

1. The task must be one of that specialist's unfinished tasks, open or
   stuck. A task that is already finished or already withdrawn is refused.
2. The task's wait is closed as expired, if it is still open. If the store
   refuses the close, the task becomes ended, closing.
3. The task is no longer the specialist's. A later done or stuck that names
   it is refused. The turn it opened for the nudge is closed.
4. The specialist is told. If the task block is still on its paste queue
   and never landed, the block is taken off the queue and nothing is said,
   since the specialist never saw the task. The same goes for a copy
   waiting on the queue to be pasted again after a start or a clear: the
   window it was meant for has not read the task. Otherwise a
   [withdrawal block](exact-text.md#blocks-pasted-into-a-specialist) is
   pasted, with the primary's note when one was given. It queues behind a
   hold like any block and opens no turn. If the paste fails, the block
   joins the paste queue and the minute clock tries it again. A stopped
   specialist is not started for it. The task is simply not among those
   pasted at its next start. The exception is a specialist whose session
   the last run of the harness left and this one has not yet adopted: its
   window still holds the task, so the withdrawal is owed as in the next
   step and pasted when the session is adopted.
5. While the withdrawal block is waiting on the paste queue, the task is
   kept in the saved list as ended, closing, with the words of the
   withdrawal. The paste queue is not saved, so this is what a harness
   start has to go on: a session it adopts still has the task in its
   window, and is pasted the withdrawal then (see
   [Restart and recovery](#restart-and-recovery)). When the block lands
   the task is removed, or left to the minute clock if its wait is still
   to close. If the window that held the task is lost first, to a stop, a
   clear or a start in a new conversation, nothing is owed any longer and
   the minute clock removes the task.

A task the specialist is answering at that moment, with a done or stuck
that has not yet reached the primary, is not withdrawn. The call is refused
and says so. A done or stuck that arrives while a withdrawal is under way
is refused the same way. A task that was answered done, whose message the
primary has still to be handed, is finished and is not withdrawn either:
the refusal gives the words of the answer. A task answered stuck whose
message has not arrived can be withdrawn, and the answer to the withdrawal
gives those words, since the message would otherwise arrive about a task
nobody holds.

## Reporting back

`specialists_tell` is the only way a specialist's words leave it. It takes
a recipient, a text and a kind:

| Kind | Meaning |
|---|---|
| `report` | A word in passing. The default. |
| `ask` | It wants an answer. |
| `done` | A task is finished. Names the task. To the primary only. |
| `stuck` | A task it cannot finish, with why. Names the task. To the primary only. |

The caller must be a specialist on the roster that is running. This is
checked again inside the tool, whatever the tool bus already hides, because
the identity is what the words are filed and routed under.

Every text is first read by
[the conscience](conscience.md#what-a-draft-carries) as words alone, with
the voice score turned off. The voice spec describes how the agent speaks
to people, and a specialist's one-line report to the primary is not that.
Everything else runs as for a reply: the shape rules, every rule, and both
store checks. With no chat there is no message being answered, no silence,
no second message and no shared room. A tell takes no sources, so there are
none to read and no tool record is read for it. A stop verdict refuses the
call with the refusal a reply gets, without its sentence about sources: the
second stop text under [core tool answers](exact-text.md#core-tool-answers).
Nothing is sent.
A check verdict sends and hands the objection back as a second line of the
answer, in the form of [the verdict note](exact-text.md#verdict-note). When
nothing could read the text, it is sent and the second line says it went
unchecked and why, in the words of the unchecked objection as that note
gives them. A specialist's own `conscience` tool runs the same review, with
no chat and no voice score, and sends nothing. It ignores a `chat_id` and
any `sources` it is given.

The wording of every other answer from this part's tools is free. What each
answer has to carry is listed with the tools in
[the interfaces](interfaces.md#the-specialists-tools-for-the-primary).

### To the primary

1. For done and stuck, the task must be one of the caller's unfinished
   tasks. It is claimed for the length of the call, so a second tell for
   the same task is refused while the first is in flight.
2. The text is reviewed.
3. The text is given a prefix that says its kind:
   [the kind prefixes](exact-text.md#a-specialist-message-as-the-primary-reads-it).
4. A done or stuck is taken. The task becomes what the answer makes it,
   done (closing) or stuck, and is saved so, with the words of the message
   beside it as still to be heard. Nothing after this step can refuse the
   answer.
5. It is handed to the core as an inbound message on the `specialists`
   channel. The chat is `specialists:<name>` and the room is the name. The
   author's id is the caller identity, and its handle and display name are
   the name. It is addressed to the agent, is not from the operator, and
   the chat is not shared, so the reply is never judged as said in company.
   It carries the message id and the time, and no reply, mention, edit or
   attachment marks. The call waits until the core has taken it.
6. It is recorded in the specialist's history and closes every turn open in
   that specialist.
7. Only now is the wait closed, for a done, and the task removed. The words
   kept in step 4 are dropped. A stuck leaves the wait open.

The order matters twice. The task is finished at step 4 and not at step 7,
because the hand-over can take minutes when the core is busy, and all that
time a start or a clear would otherwise paste the task again. The wait is
closed at step 7 and not at step 4, so a done the primary never gets is
still something the pulse wakes the primary about when the due passes.

A done or stuck is not lost when the call ends before the core has taken
the message, or the harness stops then. The answer to the call says the
answer is recorded and will be handed over. The words stay with the task
in the saved list, and [the minute clock](#the-minute-clock) hands them to
the primary, oldest first, when the core can take them, in this run of the
harness or the next. A specialist that says its done again meanwhile has it
handed over then, in the words given then. A message can arrive twice when
the harness stops between the hand-over and the save. That is accepted, so
that none is lost.

If the store refuses to close the wait, the task stays done, closing. It
is no longer the specialist's work and is not handed back after a restart.
The minute clock retries the close.

A done for a task that is already finished is refused. While this run of
the harness still knows the task was finished, the refusal says so and says
to drop it. This is what a window learns when it could not be told sooner.
After a restart the task is no longer known, and the refusal says only that
it is not one of the caller's tasks.

### A done from an earlier window

A specialist's call can be answered after its window is gone. The window
was cleared, or the session was stopped and started, or the CLI exited and
came back empty, while the done was being reviewed. The task was unfinished
all that time, so it was pasted again into the new window. The done is then
taken, and the new window holds a task that is finished. Left alone it did
the work a second time and had its done refused.

Which conversation a call came from is told by order. When a done is taken
and the task's block landed in the window after the call arrived, the
conversation reading that block is not the one that called. The window is
then told, with a
[withdrawal block](exact-text.md#blocks-pasted-into-a-specialist) whose
text says the task was answered done from an earlier window, that the
answer was taken, and to stop work on it. The block queues behind a hold
like any other. Until it has landed, the words are saved with the task, as
a withdrawal's are, and a harness start that adopts the session pastes
them. If the window is lost first, nothing is owed.

A stuck needs no such word. The task is still the specialist's, and a
stuck task is pasted again after a clear in any case.

One case cannot be told. A call from the old conversation that reaches this
part only after the task has landed in the new window looks like a call
from the new one. The harness sees one caller identity for both, since a
clear keeps the CLI process and its tool connection. This needs the call to
be held up somewhere for the seconds a clear takes, or the CLI to carry on
with a turn after it was sent a clear by hand in the middle of one. The
done is taken, the new window is not told, and its own done for the task
gets the refusal above, which tells it to drop the task.

### To a peer

Refused when `[modules.specialists] peers` is off, when the kind is done or
stuck, when the recipient is the caller, and when the recipient is not on
the roster or not running. Otherwise the text is reviewed and pasted into
the peer as [a peer block](exact-text.md#blocks-pasted-into-a-specialist).
An ask opens a turn in the peer. There is no broadcast and no group: one
message, one recipient. The primary can read any exchange with `history`.

## How a result reaches the primary

A specialist's message travels [the message path](message-path.md) like any
other inbound message. The primary reads it under
[this header](exact-text.md#a-specialist-message-as-the-primary-reads-it).
The kind and task id sit at the front of the text because the header is
built by the core for every channel and has no field for them. A report
whose text looks like an operator command is still delivered as a report,
because [the core never reads a command](message-path.md#operator-commands)
in a message from a part that runs sessions of its own.

The primary answers with `reply` to the specialist's chat, or leaves the
message alone, or reads the exchange with `history`. What it tells a
person, if anything, is its own decision. Nothing in this part relays to a
person.

A reply to a specialist is pasted as
[a reply block](exact-text.md#blocks-pasted-into-a-specialist). It opens no
turn. Files given with the reply are passed as their paths on lines after
the text, because a specialist runs on the same machine and reads the file
where it is. Nothing is uploaded. A reply to a specialist that is not
running is refused and names `specialists_task`. Editing, reacting and
typing indicators mean nothing in a specialist's session and are accepted
and ignored.

This part also tells the primary things on its own account: an exit, a
stall, a hold, an idle stop. Each is
[one line pasted into the primary](exact-text.md#lines-about-specialists-pasted-into-the-primary),
outside the message path. It opens no turn and runs no search. If the paste
does not land in time the line is logged and dropped.

## What this part gives the core

Everything else in this part is the core serving the specialists through
[the host surface](host.md). Four things go the other way.

| What | When |
|---|---|
| An inbound message | A specialist tells the primary. |
| The role record's id for a caller identity | The core files a specialist's `remember` under its role record. Only this part knows which record that is when the roster names one. For an identity that is not on the roster the core falls back to `identity:specialists/<name>`. |
| A specialist's own status for a caller identity | The core answers a specialist's `status` with its model, its window size and its open asks. |
| An answer to "will you take this wake" | The core hands over an owned wake. A refusal makes the core mark it delivered. |

## Queues and the three holds

A hold stops everything being pasted into a specialist. It does not
interrupt the turn the specialist is on, and it does not stop the
specialist calling tools.

| Hold | Raised by | Lifted by |
|---|---|---|
| Account | The fullest of the primary login's usage windows reaching `[modules.specialists] hold_at`, or a usage-limit error from a specialist on that login. | The fullest window falling a fixed margin under `hold_at`. After a usage-limit error, not before a minimum time has passed, whatever the windows say. |
| Own limit | A usage-limit error from a specialist that has a login of its own. | A fixed time after the error. |
| By hand | `specialists_hold` with on. | Only `specialists_hold` with off. |

The holds are separate and stack. A specialist is held while any one
stands.

The account hold exists because every session on one login shares one
allowance, and the primary must keep headroom to answer people. It covers
every specialist that is starting or running on the primary's login. A
specialist with a login of its own is skipped, because the primary's
windows say nothing about it. Whether a login is its own is decided by
comparing the two home directories after resolving links and tidying the
path, so a different spelling of the same directory is not taken for
another. A usage-limit error is recognised by
[the usage limit patterns](exact-text.md#usage-limit-patterns) that the
primary's health check uses. Either pattern counts.

What a hold does:

1. The first hold on a running specialist pastes
   [one hold notice](exact-text.md#system-lines-pasted-into-a-specialist).
   A second hold on top pastes nothing. One held while it is starting gets
   the notice when its session is up.
2. From then on tasks, replies, peer messages and wakes join the
   specialist's paste queue in arrival order. The caller is told the block
   was queued.
3. The harness's own lines (the nudge, the idle-stop line, the auto-clear
   warning) are not queued. They are not sent while a hold stands.
4. When the last hold lifts, nothing is announced. The queue flows in
   order.
5. The primary is told once when the account hold is raised and once when
   it lifts, with how many specialists were affected.

The queue has these rules:

- A block is recorded (history, last-pasted time, nudge turn, pending wake)
  only when it has landed in the session. History says what the specialist
  was given, never what the harness meant to give it.
- A block leaves the queue only once it has landed, so a stop in the middle
  loses nothing.
- While a queue is flowing, a new block joins the back. It never overtakes.
- A paste that fails ends the flow with that block still at the front. The
  minute clock starts the flow again.
- A hold raised while a paste is in flight waits for that paste to land. No
  paste begins after the hold. A stop waits the same way.
- The queue survives a stop and a later start of the same specialist. It is
  held in memory only and is lost when the harness restarts. A queued reply
  or peer message belonged to the session it was meant for. Tasks come back
  from the saved task list, and a wake not yet marked delivered is handed
  over again by the pulse.

A specialist that starts while the account hold stands comes up held before
anything except its boot is pasted.

## The minute clock

Once a minute, in this order:

1. Check the account hold.
2. For each running specialist: nudges, ignored wakes, idle stop, regular
   wake, auto-clear, lifting an own-limit hold whose time is up, and
   restarting a queue that should be flowing.
3. Hand the primary every done and stuck that was taken and that it has not
   had, oldest first. Each waits for the core for the unheard bound. The
   step ends at the first one the core does not take, so they arrive in the
   order they were given.
4. Retry closing the wait of every task in a closing state whose message
   the primary has.
5. Run the start check if anything is still put forward.

## Nudges

A turn opens in a specialist when a task lands in it (first time or pasted
again) or a peer's ask lands in it. A reply from the primary and a peer's
report open none. Any tell from the specialist, to anyone and of any kind,
closes every turn open in it. A stop clears them.

- A turn that has been open for the nudge time gets
  [the nudge line](exact-text.md#system-lines-pasted-into-a-specialist),
  once the session has been still for the nudge stillness. One line goes however many
  turns are waiting, and it names whoever opened the oldest. Each turn is
  nudged once. If the line cannot be sent, it is tried again next tick.
- A turn that has been open for the report time is reported to the primary,
  once per turn, whether the specialist is busy, quiet or held.

Each turn is looked up again just before a line goes out, because a tell
that arrived in between has closed it.

## Regular wakes

A specialist keeps itself going. While it has work in hand and has gone
quiet, it is woken at an interval to carry on, so a task can be work that
runs for days and the primary does not chase it.

Work in hand is a task that is open, a live goal record directly under its
role record, or `always`. A task marked stuck is waiting on the primary and
is not work in hand, though the wake names it.

The interval is the specialist's own from the roster, else
`[modules.specialists] wake_every`. Zero turns regular wakes off.

On each tick, for a running specialist:

1. Stop if the interval is zero or there is no store.
2. Stop if it is held, has a wake it has not answered, has wakes waiting to
   be pasted, or has anything on its paste queue. It cannot use a wake, or
   already has one.
3. Take the latest of: when it started, the last block pasted into it, its
   last tell, and the end of its last turn. That is when it last did
   anything. Stop if less than one interval has passed since that time, or
   since the last time this check reached step 5.
4. Stop unless the session has been still for the settle time. A session in
   the middle of a turn is working, which is all a wake would ask for.
5. Note that the check got this far. Whatever happens next, the next look
   is one interval away, so a failing store is not asked every minute.
6. Stop if it has no work in hand. If the store cannot say whether a goal
   exists, go by the tasks and `always` alone.
7. Stop if it holds a wait of its own that falls due within the defer
   window, or fell due within the grace time. It has said when it next
   needs to look. If its waits cannot be read, carry on: a wake too many
   costs a turn, and one withheld on a guess leaves work standing.
8. Ask the pulse for one regular wake owned by this specialist, with
   [a reason](exact-text.md#the-regular-wake-reason) that says how long it
   has been quiet and what is open.
9. If the pulse answers that the operator has asked for quiet, forget
   step 5, so the wake follows at the first tick after the quiet ends.

The wake comes back as an owned wake and is pasted with a carry-on
instruction. A regular wake does not count against the pulse's caps. Its
interval is its limit. It is only ever asked for a running specialist.

The grace time covers one case. A wait that has just fallen due is about to
be woken for by the pulse on its own tick, and a regular wake in the gap
would be two heartbeats for one moment. A wait still open after the grace
time is one the pulse could not wake for, and the regular wake goes ahead.

## Owned wakes

A wait or wake carries an owner. The primary's have none. A specialist's
are owned by its caller identity. `specialists_wait` opens a wait owned by
the caller, so a specialist that is waiting on a nightly job is woken when
it is due and never polls. How the pulse turns an overdue wait into a wake,
and the caps on that, are in [the pulse](pulse.md).

The core gives every owned wake to this part and never pastes it into the
primary. This part must take it without blocking.

1. A wake for a name not on the roster, or for a specialist that has been
   retired, is refused. The core then marks it delivered, so a wake nobody
   can take never sits in front of the rest.
2. Otherwise it joins that specialist's own queue of wakes. The queue has
   no limit. Wakes are delivered one at a time in the order they came.
3. Delivery starts the specialist if it is stopped. A wake is work.
4. The wake is pasted as
   [a heartbeat line](exact-text.md#system-lines-pasted-into-a-specialist).
   When it lands it is recorded in history, counted as pending, and marked
   delivered with the pulse. Marking is retried until it succeeds.
5. Into a held specialist it joins the paste queue like a task and is
   marked delivered when it lands.
6. If the paste fails for any other reason (the specialist would not start,
   the limit is reached, the session refused it), it is tried a few times
   and then given up. The primary is told, and the wake is marked delivered
   so the wakes behind it are not stalled.

The specialist answers every wake with `wake_done`. The core tells this
part about every answer and who gave it. An answer from a specialist clears
that wake from its pending list and resets its count of ignored wakes.

A wake still pending after the ignored time is dropped from the list and
counted. At the second in a row the primary is told, once. The count is
held in memory and starts again at a restart. A stop clears the pending
list, because those wakes were pasted into a session that has gone and the
next one never saw them.

A specialist's wake is never flagged as a night wake and never appears in
the morning digest, because it cannot speak to a person and there is
nothing to hold back. The operator's quiet holds a specialist's wakes too.

## Idle stop

A running specialist is stopped when it has had nothing to do for
`[modules.specialists] idle_stop`. Zero turns this off, and it never
applies to one with `always`.

On each tick:

1. If it has any unfinished task or any open turn, forget an earlier
   warning and stop here. A stuck task keeps a specialist up.
2. If it is held, stop here.
3. If it has not been warned: take the latest of when it started, the last
   block pasted into it and its last tell. If less than the idle time has
   passed, stop here. If it has a live goal under its role, or the store
   cannot say, stop here. Otherwise paste
   [the idle-stop line](exact-text.md#system-lines-pasted-into-a-specialist)
   and note the time.
4. If it has been warned: stop the session once it has finished a turn
   since the warning and been still for the grace time, or once the cap has
   passed with no answer. Then tell the primary.

Work arriving after a warning cancels it. The stop that follows must come
from a fresh warning, with the line pasted again.

The stop loses whatever the specialist had only in its window. The brief
tells it to write before it goes quiet, and the line asks for exactly that:
[the hand-off note](recall.md#the-hand-off-note), under the specialist's own
id, the same one its auto-clear warning names. Its own id, because ids are
the whole store's, and a specialist writing under the primary's would
replace the primary's note.
The next task or wake starts it again from its role record, in a new
conversation and not a continuation of the old one.

## Context clearing

A specialist's window is kept bounded the way
[the primary's is](message-path.md#auto-clear), with its own line,
`[modules.specialists] autoclear_tokens`.

The check runs at the end of every turn and on every tick, one at a time
for each specialist.

1. Nothing happens unless the window is at or past the line, the session
   has been still for the idle time, the specialist is not held, and the
   holdoff since the last clear has passed. The line is the setting, or
   half the setting above [the floor](message-path.md#the-floor) when that
   is more.
2. The first time, paste
   [the auto-clear warning](exact-text.md#system-lines-pasted-into-a-specialist)
   and note it. If the window later falls under the line, the warning is
   forgotten.
3. A turn that ends after the warning counts as the answer.
4. Once answered and still again, clear.

The floor is read at the specialist's first stillness after any boot into
an empty window: a start in a new conversation, a clear by either route, and
the boot after its process came back with nothing to carry on. A
conversation carried on from the last run has none. A specialist's boot turn
is where this matters most, since its setting is the lowest and it picks its
work up in that turn: without the floor, one whose boot turn ended past the
setting was cleared every 14 minutes for as long as it had work.

The clear itself, which `specialists_clear` also runs:

1. Send the CLI its clear command.
2. Wait a moment for the CLI's screen to settle.
3. Paste the boot again, with a first line saying why.
4. Paste every unfinished task again, as after a start: oldest first, each
   under a new message id and marked as pasted again after a clear. A task
   still on the paste queue is not pasted twice.

From step 2 the work no longer depends on the call that asked for it. A
tool call that ended between the clear and the boot would otherwise leave
an empty window with no boot. If the boot cannot be pasted, the specialist
is stopped and the primary is told, since a session with an empty window
and no boot would carry on knowing nothing.

A clear by hand goes ahead on a held specialist. The clear command and the
boot are not held back, as a boot is not held back at a start. The tasks
pasted again after it join the paste queue and land when the hold lifts. An
auto-clear never runs under a hold, at the warning or at the clear. Its
look at the holds and its clear command are one step, which a hold being
raised waits for, so a hold cannot land between the two.

The clear command waits for a paste in flight to land, and no paste begins
from then until the boot is in the new window. So a block is either in the
window that was cleared or in the new one behind its boot, never across
the two and never in front of the boot. A reply, a peer's message or a
wake that arrives in between waits and lands after the boot. A hold or a
stop asked for in that time waits too, for the boot bound at most. The
same holds when the boot is pasted again because the CLI came back from an
exit with an empty window, and there it holds from the exit itself. This
part asks the session driver to
[hold pastes after an exit](session.md#holding-pastes-after-an-exit), so
from the moment the driver sees the exit nothing is pasted until the boot
is in. A paste in that time is refused, as a paste into a process that has
exited always was. A reply or a task is refused to the primary with a line
that says the specialist is being started again and to send it again in a
moment. A wake is tried again. A task pasted again, or a withdrawal, joins
the paste queue.

Only one clear runs at a time for a specialist, whoever asked. The tasks
come back with their full text after every clear. Where the specialist had
got to with them comes back only if it wrote that into a record, which the
brief and the warning both tell it to do.

## What the session reports

[The session driver](session.md#the-session-contract) reports events for
each session. This part handles them
for its own.

| Event | What happens |
|---|---|
| A turn ended | The time is noted. An auto-clear warning counts as answered. An auto-clear check runs. |
| The model changed | Remembered for status. |
| The CLI exited | The primary is told. The session driver relaunches it with its conversation. If this is the last of a burst of exits inside the burst window, the specialist is stopped instead and the primary is told that. Exit times are kept across a stop, since a stop is not an exit. |
| The CLI was started again after an exit | The driver has taken no paste since it saw the exit, and this part now answers it. When the relaunch carries on the conversation, the boot and the tasks are still in the window and are not pasted again: the driver is told there is nothing to put first, and takes pastes again. When the driver says there was no conversation to carry on, because the process went before the CLI had kept any of the new one, the window is empty: the boot is given to the driver as what comes first, and every unfinished task is pasted after it, as at a start. A boot that landed after the exit was seen is already in the new window and is not repeated. If the boot cannot be pasted the specialist is stopped and the primary is told. |
| A paste has had no answer for a long time | The primary is told. |
| A usage-limit error | A hold is raised: the account hold for one on the primary's login, its own for one with its own login. Other API errors are ignored. |
| The login is dead | The specialist is stopped. The primary is told to tell the operator, because only the operator can log a session in. |

## Stopping and retiring

Stopping ends the session.

| Cleared by a stop | Kept through a stop |
|---|---|
| Open turns | Tasks, since each is still the primary's to hear about |
| Every hold and its notice | The paste queue, since nothing on it was ever pasted |
| The idle warning | The exit times |
| Pending wakes | History |

A specialist stopped by an exit burst, a dead login or a failed boot stays
stopped, even with tasks unfinished, until the primary gives it a task, a
wake arrives for it, or the harness restarts. The primary was told when it
stopped, and the pulse tells it again when a task's due passes.

`specialists_retire` stops a specialist and takes it off the roster:

1. Stop the session.
2. Close the wait of every task it had. An unfinished task's wait is closed
   as expired. A task whose close the store refuses becomes ended, closing.
   A done or stuck of its that the primary had not been handed yet is given
   in the answer to this call, since the specialist's chat goes with it.
3. Remove it from the roster and from the start check. A specialist from
   the configuration is remembered as retired, so it stays off after a
   restart until the operator removes it from the file.
4. End its wake delivery. Wakes it never saw, on either queue, are marked
   delivered. Both queues are emptied.
5. Mark the role record retired, with the note if one was given, and with
   the specialist's name if it carries none. The body is untouched.

Its records stay. Adding the same name again marks the record active. Its
next start is a new conversation.

When the harness itself stops, the specialists' sessions are left running,
as [the primary's is](session.md#start). What happens to them at the next
start is under [Restart and recovery](#restart-and-recovery).

This part does work in the background: a paste queue flowing, the start
check, the minute clock, an event from a session being handled, a wake
being delivered. When the harness stops, the core
[waits for it](message-path.md#shutting-down). No new piece of that work is
begun. A piece in flight is finished: a block that is going in lands and is
saved as landed, so it is not pasted a second time at the next start. A
paste queue stops flowing after the block that is going in, and what is
left on it is treated as any queue is across a restart.

## Restart and recovery

What comes back after a restart:

- The roster added at run time, the configured names that were retired, and
  every task with its full text, and whether each specialist was running.
  With a task come the words its window or the primary is still owed: a
  withdrawal not yet pasted, a done or stuck not yet handed over.
- Each specialist's history, and a message counter that starts past the
  highest id in any of them, so an id never names two messages.
- Specialists with work, by adoption or through the start check.

Tasks come back from the saved list. A saved task that is open or stuck is
kept whatever has become of its wait, so a task whose due passed before or
during the restart is still the specialist's. The store's open waits are
read for two things only:

1. An open wait owned by the primary that waits on a roster specialist and
   has no saved task becomes a task again. This covers a saved list that
   was lost. Its text is whatever the wait says, which is the first line
   only.
2. A saved task in a closing state whose wait is still open is kept for
   the minute clock to close. It is not handed back as work. One whose wait
   is no longer open is removed.

If the waits cannot be read, the saved tasks stand.

The saved roster records, for each specialist, whether it was running when
this part last changed its state. That is how a harness start tells a
specialist that was working when the harness stopped from one that had
been stopped on purpose. Before the first start check, each specialist
saved as running is dealt with in name order:

1. With work, it is adopted. The session driver is asked to start its
   session carrying on its conversation. If the session outlived the
   harness the driver attaches to it. If it did not, the driver relaunches
   the CLI from its transcript. Either way the specialist takes a slot and
   is marked running. It is not booted and its tasks are not pasted again,
   because both are already in the conversation. The account hold applies
   to it as to any start. If there was no session and no transcript to
   relaunch from, for example after the home directory was rebuilt, the
   driver has begun a new conversation after all. The driver says so, and
   the specialist is then booted and given its tasks again as at any
   start.
2. A task that had not landed in the session before the harness stopped is
   pasted on adoption. The saved task records whether it has landed, so a
   task that was waiting on a hold at the stop is not lost. A withdrawal
   that had not landed is pasted on adoption in the same way, from the
   words saved with the withdrawn task. So is the word owed to a window
   that holds a task its specialist had answered done from
   [an earlier window](#a-done-from-an-earlier-window). Either is pasted
   only into a session that carries its conversation on. One that is
   started afresh, or stopped for having no work, has no window with the
   task in it, and the minute clock removes the task.
3. With no work, its session is stopped if one is still running, and it is
   saved as stopped.
4. If the store cannot say whether it has a goal, it is left as it is and
   looked at again on the next tick. An error is never read as "no work".
5. With work and no slot free, its session is stopped if one is still
   running. It stays put forward for the start check.

A specialist saved as stopped is left to the start check. If it has work it
is started in the ordinary way: a new conversation, a boot, and its tasks
pasted again. If it has none, the start check makes sure no session of its
name is still running, and stops one that is. A harness that died between
saving a specialist as stopped and ending its session leaves such a
session, and so does a saved roster that was lost.

A task or a wake that arrives for a specialist saved as running, before
the steps above have reached it, adopts it in the same way. The task or
wake is itself work.

For this the session driver has to stop a session by its name when this
run of the harness never started it. A start that asks for a new
conversation must never attach to an old session of that name. One still
running is stopped first.

A session is recognised by more than its name. The session driver adopts
or stops a session this run did not start only when it can show the
session is this specialist's own, by the state directory and the caller
identity it set when it created the session. See
[whose session it is](session.md#whose-session-it-is). A session that has
the name and fails the test is left running and is never attached to. The
specialist cannot start while it is there. The primary is told once, to
tell the operator, who has to end it by hand.

The same first pass ends the sessions of specialists that are no longer on
the roster: retired by a harness that died before the stop, or taken out
of the configuration while the harness was down. The names come from the
state directories this part keeps, one for each specialist that has ever
run. A name whose session would be the primary's is passed over, and the
driver's test applies as above. While the session of one such name is
being looked for and ended, `specialists_add` for that name waits, for the
stop bound at most. A specialist added again under the name has the same
session name, state directory and caller identity, so the driver's test
would pass for a session its first task had just launched, and the stop
meant for the old session would end the new one. The pass takes one name at
a time and skips a name that is on the roster or being added, so
`specialists_add` ends a session left under its own name itself, before the
name joins the roster. `specialists_retire`
likewise stops a session that the last run left and this one has not
adopted yet.

"Running" in the saved roster means the session is up and its window
holds a boot. A specialist is saved as running when its boot has been
pasted, and as stopped the moment a stop begins, before the session is
ended. Across a clear it is saved as stopped from the clear command until
the boot has landed in the new window, and its tasks are saved as not
landed until each is pasted again. A harness that stops in that gap
starts the specialist afresh next time. It does not adopt a session whose
window is empty.

What does not come back: paste queues, open turns, holds, pending and
ignored wake counts, idle and auto-clear state, and exit times. Of what was
on a paste queue, a task block and a withdrawal block are made again from
the saved tasks as described above, and a wake is handed over again by the
pulse because it was never marked delivered. A queued reply or peer message
is lost.

The saved roster, the brief and its sum are each written beside the file
they replace, put on disk, and renamed over it, and the directory is then
put on disk too. A crash or a power loss leaves the old file or the new
one. When the directory cannot be put on disk the new file is still the one
in place, and that is logged and counted as written.

Two things are done at least once and can therefore happen twice, on
purpose. A harness that stops between a withdrawal landing and that being
saved pastes the withdrawal again when it adopts the session. A harness
that stops between handing the primary a done and saving that hands it over
again. A repeated word is harmless. A missing one was the fault.

## The limit on how many run

`[modules.specialists] max` is the number of specialists that may be
starting or running at once, held ones included. It does not count the
primary and does not limit the roster. Each running specialist is a full
session with its own window and its own share of the login's allowance,
which is why the limit, the account hold and the idle stop exist.

## Memory

### The role record

An ordinary record of kind `identity`. The specialist owns it and may
correct it as it learns. This part writes it once, from the brief, and
afterwards only changes its marks: active or retired, the retirement note,
and the specialist's name.

### Taking over a record

A role may name a record that already exists. It is then marked with the
specialist's name and its body is left alone. From that moment the
primary's boot leaves it out, with everything filed under it. This is how
an operator turns a record the primary wrote into a specialist's role.

Nothing checks whose record it was. A role that names the primary's own
identity record takes that record out of the primary's boot, and the
primary next boots without it. The record is not changed or lost. Removing
the mark from the record puts it back. A record that already carries
another specialist's name keeps that name, and the two specialists then
share one role record.

### The scoped boot

A specialist boots from part of the store: the standing rules, its role
record, and every record filed under that record at any depth. The reading
order and the way a budget is filled are in
[recall](recall.md#the-scoped-boot-for-a-specialist). What is specific here:

- The root is the specialist's role record and the budget is
  `[modules.specialists] boot_budget`.
- It is pasted at every start and after every clear, behind a first line
  that says why: started, started because a heartbeat is due, cleared by
  the primary, or auto-cleared at a given size.
- The part that does not fit the paste goes to the boot file in the
  specialist's own working directory.
- There is no "while you were away" line. A specialist's own wakes reach it
  as wakes.
- If the store cannot be read, or the role record does not exist, the
  specialist is still started and is pasted the line that says its boot
  could not be read and that it should tell the primary first. A store
  locked for a moment should not keep a specialist from starting.
- The lines around the boot block are worded for a specialist. They tell it
  to tell the primary, where the primary's tell it to tell the room. See
  [boot delivery](message-path.md#boot-delivery) and
  [the boot file lines](exact-text.md#boot-file-lines).
- With no store attached, nothing is pasted.

### What a specialist writes

A record a specialist writes with `remember` is filed under its role record
unless it names another parent, and is stamped with the specialist's name.
The stamp is put there by the core from the caller identity, so a record
cannot claim another's name. This holds whatever id the role record has:
[one role record](recall.md#the-scoped-boot-for-a-specialist) is the root of
the boot, the default parent, the record the goal check looks under, and
what the primary's boot leaves out. The role record itself is never made
its own parent.

A standing aim is a record of kind `goal` under the role record. While one
is live the specialist is kept running and woken regularly. When the aim is
met or dropped the specialist supersedes the record.

A specialist's records sit with everyone else's, so the primary's unasked
search can offer what a specialist learned. That is what makes a specialist
an expert the primary benefits from.

Tasks, replies and peer messages are pasted into a specialist with no
unasked search of their own. Running one for a peer's ask is (planned).
[Recall](recall.md#the-re-offer-rule) keys a search that names no chat by
its caller, so each specialist would have a re-offer window of its own.

### Keeping them out of the primary's boot

The primary's boot leaves out every specialist's role record and everything
filed under one, retired specialists included. Read by the primary, a
specialist's identity reads as its own. Standing rules are everyone's
wherever they are filed and are never left out.

A role record is recognised in one of two ways: its id starts
`identity:specialists/`, or it carries the mark with the specialist's name.
This part puts that mark on a role record with any other id at every
harness start, before each of the specialist's boots, when the specialist
is added, and when it is retired. The mark is always the specialist's name.
Before each boot covers a record that was written under the role's id
after the harness started.

## When something is missing or wrong

| What | What happens |
|---|---|
| No store | Specialists can be added and replied to. They boot with no memory. No task can be given and no wait held, since both are waits. No regular wakes. |
| The primary has no session | Specialists still run. Lines for the primary are logged. |
| A roster entry has no role record and no brief | Logged. The specialist starts with the "boot could not be read" line. |
| The store errors on a goal check | Never read as "no goal". A start is retried, an idle stop waits. A regular wake goes by tasks and `always` alone. |
| The store refuses to close a wait | The task is kept in a closing state and retried each minute. A wait is never left open with no task to say what it was. |
| The saved roster file is missing | Normal on a first start. The configured roster is used. |
| The saved roster file is there and cannot be read | The harness does not start, and says why. |
| A history file is unreadable | That specialist starts with an empty history. |
| A session will not start | A task call fails with the reason. The start check retries after a backoff. A wake is tried a few times and given up. |
| A paste into a specialist fails | A task is rolled back. A queued block stays queued. A wake is retried. A task pasted again, or a withdrawal, joins the paste queue and is tried again by the minute clock. |
| A paste arrives while the specialist's CLI is being started again after an exit | Refused by the session driver until the boot is in. It is handled as any paste that fails, and a reply or a task is refused with a line that says to send it again in a moment. |
| The primary cannot be handed a done or stuck before the call ends | The answer is already taken. Its words are kept with the task and handed over by the minute clock. |
| A done names a task that is already finished | Refused. In the run of the harness that took the first done, the line says the task is finished and to drop it. |
| A specialist's session name would be the primary's | `specialists_add` refuses the name. For a configured or saved specialist the harness does not start, and says why. |
| A session with a specialist's name is running and is not the harness's own | It is never adopted and never stopped. A start of that specialist fails with the reason, and the start check retries after the backoff. The primary is told once to tell the operator. |
| A specialist saved as running has no session and no transcript left | The driver begins a new conversation. The specialist is booted and given its tasks again. |
| The saved roster is from before it recorded who was running | Every specialist in it is taken as stopped. One with work is started in a new conversation, and a session an older harness left under its name is ended first. |
| The saved roster gives a specialist a login home or launch arguments | Not read, and logged. Only the configuration sets them. |
| A setting is written as 0 | `autoclear_tokens` at 0 turns auto-clear off. `max` under 1 and `hold_at` at 10 or under stop the start. `boot_budget` at 0 or under is the default. A setting left out is its default. |
| The primary cannot be pasted a line | The line is logged and dropped. |
| The CLI keeps exiting | The specialist is stopped after a burst and the primary is told. |
| The login is dead | The specialist is stopped. The primary is told to tell the operator, who is the only one who can log it in. |
| A hand-edited wake interval does not parse | The module's own interval is used. |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Tick | 1 minute | How often the minute clock runs. | not recorded |
| Name length | 2 to 32 characters | A specialist's name. Chosen to fit a session name, a directory, a record id and a header field. | not recorded |
| Hold release margin | 10 points | The account hold lifts when the fullest usage window is below `hold_at` minus this. For example, held at 80 percent they resume under 70. Without a margin they would flap with every turn the primary takes. | not recorded |
| Limit hold minimum | 10 minutes | Shortest time a hold raised by a usage-limit error stands, counted from the error. The error text is the surer signal and the windows lag it. | not recorded |
| Nudge time | 3 minutes | Age of an open turn, from when its block landed, at which the specialist is nudged. | not recorded |
| Nudge stillness | 1 minute | The session must have answered everything and written nothing for this long before the nudge line goes. | not recorded |
| Report time | 20 minutes | Age of an open turn at which the primary is told. | first guess |
| Wake settle | 1 minute | Stillness needed before a regular wake is asked for. | not recorded |
| Wake defer window | 24 hours | A specialist's own open wait due within this puts off its regular wake. A wait due tonight says when to look next. One due next month says nothing about today. | not recorded |
| Wait grace | 5 minutes | How long past its due an open wait of its own still puts off the regular wake. | not recorded |
| Start bound | 90 seconds | Longest a task, a wake or the start check waits for one start. A launch and a boot paste take tens of seconds on a loaded machine, never minutes. | not recorded |
| Start backoff | 5 minutes | Wait before the start check retries a start that failed. | not recorded |
| Idle grace | 2 minutes | Stillness after answering the idle-stop line before the stop. | not recorded |
| Idle cap | 10 minutes | Time after the idle-stop line at which the stop happens with no answer. | not recorded |
| Exit burst | 3 exits within 10 minutes | Stops a specialist. Measured from the oldest of the last three exits to the newest. | not recorded |
| Default task due | 24 hours | A task given with no due. The longest the primary should wait before it hears either way. | not recorded |
| Wait text length | 120 characters | How much of a task's first line its wait carries. | not recorded |
| History kept | 200 messages | Each specialist's history, both directions. | not recorded |
| History rewrite | 800 lines | Length of the history file at which it is rewritten down to the kept messages. | not recorded |
| History read-back | 1 MiB | How much of the end of a large history file is read at start. | not recorded |
| Ignored time | 2 hours | A pasted wake unanswered this long counts as ignored. | the pulse's own threshold |
| Ignored run | 2 in a row | Ignored wakes before the primary is told. | not recorded |
| Wake attempts | 3, 30 seconds apart | Tries to paste a wake that fails for a reason other than a hold. Enough to outlast a relaunch. | not recorded |
| Mark retry | 30 seconds | Gap between tries to mark a wake delivered. | not recorded |
| Clear settle | 2 seconds | Pause between the clear command and the boot paste. | not recorded |
| Auto-clear idle | 2 minutes | Stillness needed for an auto-clear step. | the primary's auto-clear |
| Auto-clear holdoff | 10 minutes | Shortest time between two clears of one specialist. | the primary's auto-clear |
| Auto-clear room above the floor | half of `autoclear_tokens` | How far past where its boot left it a window grows before the exchange starts. | the primary's auto-clear |
| Paste bound | 60 seconds | Longest one queued paste, one task pasted again, one withdrawal, the clear command, or the boot after a clear may take. | not recorded |
| Settle bound | 60 seconds | Longest a task's block waits for a done or stuck about that task to be reviewed before it is pasted as the task stands. | not recorded |
| Unheard bound | 5 seconds | Longest the minute clock waits for the core to take one done or stuck that was kept. | the primary line bound |
| Stop bound | 15 seconds | Longest a session stop is waited for. | not recorded |
| Primary line bound | 5 seconds | Longest a line into the primary is waited for. This part sets it on its call, and the core gives the paste the same. | the primary's heartbeat paste |
| Listed task text | 60 characters | How much of a task's first line the roster listing shows. | not recorded |
