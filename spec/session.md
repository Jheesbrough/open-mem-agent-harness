# The session driver

Part of the [harness specification](../SPEC.md#the-session-driver).

The session is the one long-running agent process. The session driver is
the part that runs it and watches it. The driver in this design runs the CLI
inside a terminal multiplexer (tmux), pastes text into it as a person would,
and learns what it is doing from three places: the CLI's transcript file,
the CLI's statusline hook and the visible screen.

Everything the driver matches against the CLI's screen or files belongs to
the CLI and can change between CLI releases. Each such format is given
exactly here or in [exact text](exact-text.md). Re-check every one of them
against the CLI version in use before trusting a rebuild.

## The session contract

The core, and a module that runs sessions of its own, see a session through
eight operations, one of which is a stream of events. A different driver
that offers the same contract, for example one built on an agent SDK with
no terminal, can replace this one without the core changing.

| Operation | What it does |
|---|---|
| Start | Attaches to the session if it is still running. Otherwise launches the CLI so that it continues the last conversation in its directory, unless the caller asks for a new conversation. Then begins watching it. |
| Paste | Puts one block of text in front of the agent and submits it. It either lands, checked, or fails with a reason. |
| Command | Types one slash command line for the CLI, such as a clear or a model change. It is not checked. |
| Busy | Says whether the session is working on something now. See [busy and quiet](#busy-and-quiet). |
| Events | A stream of what the driver saw. |
| Running | Says whether a session of this name exists, without starting or watching anything. A module uses it to find sessions that outlived the harness. |
| Detach | Ends the watching and leaves the agent process running. This is what the harness does with the primary when it stops. |
| Stop | Ends the watching and ends the agent process. It also works on a session that this run of the harness did not start. |

| Event | Carries | Meaning |
|---|---|---|
| Turn ended | The context size in tokens | The agent wrote an assistant entry to its transcript. See [what counts as each event](#what-counts-as-each-event). |
| Prompt taken | The text | A paste reached the model. This is later than the paste landing in the input box. |
| API error | The text | The CLI printed an error in place of an answer. |
| Model changed | The model id | The model the CLI reports is different from the last one seen. |
| Stalled | Nothing | A paste has gone unanswered and nothing is being written. |
| Transcript changed | The file's path | A different transcript file is now the current one. |
| Exited | The exit code and the last lines printed | The agent process ended. The driver starts it again. |
| Restarted | Nothing | The process was started again after an exit and is ready for a paste. |
| Quota | The rate-limit windows | The account's rate-limit windows changed. |
| Login needed | A short reason | The screen shows the CLI's login screen. |
| Dialog cleared | The dialog's name, the key pressed, how long the oldest unanswered paste had waited | The driver found a dialog it knows and pressed the key that declines it. |

A rate-limit window is a name, a percentage used and the time it resets.
The reset time can be unknown.

Beyond the contract, this driver offers eight more things. Six are plain
questions: the model id last reported, the rate-limit windows last
reported, the context size after the last turn, whether the session has
been quiet for a given time, [the tools the agent ran](#the-tool-record)
since a given moment, and whether the process now running is
carrying a conversation on. The last is true when the session was attached
to or the launch line had `--continue`. It is false when the conversation
began with this launch, which then holds nothing that was pasted before it.
The specialists ask it after a start that was meant to continue. The
seventh is running the CLI's login wizard, described in
[the re-login](login-and-model-health.md#the-re-login). The eighth is
keeping pastes out of a process that was started again after an exit until
whoever reads the events has put in what must come first, described in
[holding pastes after an exit](#holding-pastes-after-an-exit). A driver
with no terminal would answer the questions its own way and would have no
wizard to run.

The driver knows nothing about channels, memory or the operator. What an
event leads to is decided by the core, in
[the message path](message-path.md) and in
[login and model health](login-and-model-health.md).

## What the driver asks of tmux

| Need | How it is asked |
|---|---|
| Is the session there | `has-session` for the session name |
| Which session has the name | `display-message` printing the format `#{pid}/#{session_id}`: the tmux server's process id and the id the server gave the session, such as `8112/$3`. See [which session it is](#which-session-it-is). |
| Is the session this driver's own | `show-environment` for the session, named by its id once that is known. See [whose session it is](#whose-session-it-is). |
| Create it | `new-session`, detached, with a fixed window size, a working directory, one `-e NAME=value` for each environment variable, and the launch line as its command. `-P` with the format above makes tmux print which session it made. `-e` on `new-session` needs tmux 3.2 or later. Variables set this way are in the first process's environment and in every respawned one. Setting them after creation would miss the first process. |
| Keep a dead pane | The session option `remain-on-exit` set to `on`, straight after the session is created. A process that dies before the option is set takes the session with it, and the driver then finds the session gone. |
| Read the screen | `capture-pane` printing the visible pane as text, with no joining of wrapped lines. Each screen row is one line. The link reading and the input box check both assume this. |
| Press a key | `send-keys` with a key name (`Enter`, `Escape`) |
| Type a line | `send-keys` in literal mode with the text |
| Paste | `set-buffer` into a named buffer, then `paste-buffer` from it as a bracketed paste, deleting the buffer |
| Has the process exited | `display-message` printing the format `#{pid}/#{session_id} #{pane_dead} #{pane_dead_status}`, so the same call says which session it is |
| Start the process again in place | `respawn-pane`, killing whatever is there, with a new launch line |
| End it | `kill-session` for the session's id |

Every call has a time limit. A call that fails returns tmux's own error
text. The driver tells tmux answering no, such as "can't find session",
from a tmux that could not be run or ran past its limit. Only the first
means the session is not there.

`display-message` is the exception: asked about a session that is not
there it does not answer no. It prints the format with nothing in the
session's places, such as `8112/`. The driver reads the server's process id
with no session id after it as "not there". Read as a blank answer about
the pane, it said the process was alive, and a session that went while the
tmux server stayed up was never found gone. One other session on the server
is enough to keep it up.

Every call names the session exactly. tmux takes a bare name as the start
of a longer one when no session has the name itself, so with the primary's
`harness` gone, `harness` would mean a specialist's `harness-ci`. The
driver writes `=name` where tmux wants a session (`has-session`) and
`=name:` where it wants a pane or a window (every other call). The `=` asks
for the exact name, and without the colon tmux reads the whole word as the
name of a pane. Two calls name the session by its id instead, such as `$3`:
`show-environment` and `kill-session`, which are made about a session the
driver has just looked at. By name, the session asked about and the session
ended could be two.

### Which session it is

A name says nothing about which session has it. A session can be ended and
another started under its name in less time than the watcher takes between
two passes. So the driver keeps tmux's own word for the session it holds:
the tmux server's process id and the session's id on that server. A server
gives every session it makes a new id, and the process id tells apart two
servers that both began counting from the start.

- The driver takes this identity from `new-session` when it launches a
  session, and reads it when it attaches to one.
- Every pass of the watcher reads it back, in the call that pass already
  makes about the process.
- It is read again before anything is typed by the name: before a paste, a
  command and a login keystroke, before a dialog's key is pressed after a
  launch, and before the process is started again in place, since the wait
  before that can be a minute.
- It is read again before the session is ended.

A session that has the name and is not the one the driver holds is another
session. What the driver does about it is in
[exit and respawn](#exit-and-respawn). Nothing is typed into it, and it is
not ended as the driver's own.

A tmux that answers without saying which session it is leaves the driver
going by the name, as it did before the identity was kept. Nothing is
disowned on an answer tmux did not give.

### Whose session it is

A session the driver did not create in this run is its own when the
session's environment holds what the driver sets on every session it
creates: `HARNESS_STATE` with this driver's state directory, and each
variable the starting module asked for with its value. For a specialist
that is `HARNESS_AS` with its identity. A session that only has the right
name fails the test.

- The driver never ends a session that fails it. Stop, and the ending of an
  old session before a new conversation, both fail with a reason that names
  the session, the variable and how to end it by hand.
- A driver whose module asked for variables does not attach to a session
  that fails it, and start fails the same way. The tool bridge takes the
  caller identity from the session's environment, so the words of whatever
  runs there would be filed as the specialist's.
- The primary's driver has no such variables and attaches to a session of
  its name as it is.

The driver takes a session as created by itself, and ends it without the
test, only from the launch until it stops watching that session, and only
while it is still [the session the driver holds](#which-session-it-is). A
stop, a detach and the next start each end that. After a stop the name is free for
anyone, and after a detach the session can end and another take its name
with nobody watching. So a driver that is used again (stopped twice, stopped
after a detach, or started again) puts the session it then finds to the test
like any other. A session the driver did make passes it. A watcher that was
told to end and is still finishing a relaunch does not mark the session as
created either. A paste or a command given to a driver whose watcher has
been told to end is refused before anything is typed, every time: the
session under the name may no longer be the driver's. One already being
typed is let finish: a stop waits for it, for as long as its caller allows,
before it ends the session, so its text cannot land in a session started
under the same name straight after. Nothing else is typed while the session
is being ended. A stop whose caller's time runs out first logs it and ends
the session all the same. A start that ends the old session for a new
conversation waits in the same way, and fails, ending nothing, when its
caller's time runs out first.

(minimally tested against a live terminal: the driver's test suite runs
against stand-ins for tmux, and one test that is run only on request
drives a real tmux through a start, a respawn, a session ended by hand, a
session replaced under its name, an attach and a stop. It has passed
against tmux 3.8a, with a stand-in for the CLI.)

## Start

A driver can be started more than once. Each start decides from what is there
now: it first ends the watcher of the start before and waits for it, failing
if the caller's time runs out first, and it carries over neither that start's
claim to have created the session nor its request for a new conversation.

1. Write the two CLI files described in
   [files written before launch](#files-written-before-launch). If either
   cannot be read as JSON, start fails.
2. Create the state directory, readable by the owner only.
3. Put the filed login credential back if the live one is missing. See
   [login and model health](login-and-model-health.md#keeping-the-credential).
   A failure here is logged and start carries on.
4. Ask tmux whether the session exists. If it does not, launch it as in
   [the launch line](#the-launch-line). If it does, attach to it as it is,
   subject to [whose session it is](#whose-session-it-is). A session that
   was still running keeps the process, environment and conversation it
   already has. When the caller asked for a new conversation the driver
   never attaches: a session that is still running is ended first, after
   any paste still being typed into it has finished, and then the CLI is
   launched with no `--continue`. A tmux that cannot say
   whether the session exists is read as no session. The launch then fails
   in tmux's own words if one is there after all.
5. Mark the clocks as fresh: no paste is waiting, and the last answer and
   last write are now.
6. Begin [the watcher](#the-watcher).

A restart of the harness always keeps the conversation. There are two
ways this happens, and the driver handles both at start.

- The session is still running. The harness does not end the session when
  it stops, so where the setup lets the multiplexer outlive the harness,
  the driver attaches to the same process and nothing is lost, including
  whatever the agent was in the middle of.
- The session is gone. Some setups end it with the harness, for example a
  container that is stopped or a service unit that clears up what the
  harness started. The driver then launches the CLI with `--continue`, and
  the CLI carries on the last conversation in that directory from its
  transcript.

Stop is used only for sessions that are meant to end, such as a specialist
that has gone idle or is retired. A caller that stopped a session on purpose
asks the next start for a new conversation, so the old window does not come
back under a fresh boot block.

Detach and Stop both end the watcher and wait for it to return, for as long
as the caller allows. Stop then ends the session, whether or not the watcher
had returned. The order matters: a watcher part-way through bringing a
session back could otherwise create it again after it was ended. Stop needs
no start before it, which is how a session left by an earlier run is ended
by its name.

A launch that has begun is finished. The watcher being told to end does not
cut the call to tmux short, because a call cut short leaves the session
made or not made and nobody able to say which. When the call returns, the
watcher looks at whether Stop was called meanwhile. If it was, the watcher
ends the session that call made, by the id tmux gave for it. This is the
case of a stop whose caller would not wait for the watcher: its own look for
a session to end came before tmux had made one. A detach, or the harness
stopping, leaves such a session running, as it leaves any. A start waits
for the launch in the same way, and then decides from what is there.

A launch tmux refused made nothing. One tmux did not answer within its
limit may have made the session, and the watcher of a stopped driver leaves
it: another driver for the same specialist has the same name, state
directory and identity, and what is under the name by then may be that
driver's new session. Such a session is ended by the next start under the
name.

The working directory is always used by its real path, with symbolic links
resolved. The CLI keys its per-directory state by the real path. On macOS
`/tmp` is really `/private/tmp`, and state written for the other spelling is
not seen.

## Files written before launch

Both files belong to the CLI and sit in the agent's home directory. The
driver merges its keys into what is there and keeps every other key. An
empty file, or one holding the JSON value `null`, is treated as an empty
object. A file is rewritten only when the merge changed something, so an
unchanged file keeps its modification time. A changed file is replaced
whole and is readable by the owner only: the new text is written to a file
beside it, put on disk, and renamed over it, and the directory is then put
on disk too, so a crash or a power loss leaves the old file or the new one.
When the directory cannot be put on disk the new file is still the one in
place, and that is logged and counted as written. When the path is a symbolic link, the file it points to is
the one read and replaced, and the link stays. Merges from several drivers
in one process take turns, since the primary and the specialists can share
a home. Nothing protects the files from a second harness process, so the
deployment is one harness for each home directory.

In `.claude.json` in the home directory:

| Key | Value | Why |
|---|---|---|
| `mcpServers.harness` | `{"type": "stdio", "command": <path of the command>, "args": ["mcp", "-socket", <path of the tool bus socket>]}` | Registers the one tool server at user scope, so the CLI asks for no per-project approval. See [the tool bus](tool-bus.md). |
| `projects.<real path of the working directory>.hasTrustDialogAccepted` | `true` | The CLI's folder-trust prompt defaults to "No, exit". An unattended start in a new directory would end there. |
| `hasCompletedOnboarding` | `true`, written only when the key is absent | A fresh home otherwise starts on the theme picker. |

In `.claude/settings.json` in the home directory:

| Key | Value |
|---|---|
| `statusLine` | `{"type": "command", "command": <the statusline command line>}` |

The statusline command line is the shell-quoted path of the command, a
space, and the word `statusline`. When the state directory is not the
default for that home, ` -state ` and the shell-quoted directory follow. The
state directory normally travels in the environment, because one home has
one settings file and several sessions can share it. The flag is the
fallback for a CLI started by hand.

A specialist's launch leaves an existing statusline entry alone when it
already runs this command. In a home of its own it writes the entry.

## The launch line

The launch line is one shell command, built fresh for every launch and every
respawn. In order:

1. A prefix that sets credentials in the pane's own shell, when one
   applies. See
   [the standby token](login-and-model-health.md#the-standby-token) and
   [running on a gateway](login-and-model-health.md#running-on-a-gateway).
   The exact prefixes are in
   [exact text](exact-text.md#launch-line-prefixes).
2. The CLI's program name, `claude`.
3. `--continue`, which makes the CLI carry on the last conversation in
   this directory. It is given only when the CLI already holds a
   conversation for the directory and the caller has not asked for a new
   one. That is the case when any file matches
   `.claude/projects/<slug>/*.jsonl` under the home, where the slug is the
   real path of the working directory with every character other than an
   ASCII letter or digit replaced by `-`. After a start that asked for a
   new conversation, a respawn counts only files that were not there at
   that start. Until the new conversation has a transcript there is
   nothing of it to carry on, and `--continue` would bring back the old
   one.
4. The arguments in `[session] claude_args`. A `--model` or `--effort`
   argument among them is dropped, with its value, when the operator has
   since chosen a model or effort in chat.
5. `--model` and the operator's chosen model, and `--effort` and the chosen
   effort, when there are any. See
   [the operator's choices](login-and-model-health.md#the-operators-choices).

Every argument is shell-quoted.

The session is created detached, with the working directory from
`[session] dir`, and with these variables set on the session so that they
reach a respawned process too:

| Variable | Value |
|---|---|
| `HOME` | The agent's home, `[session] home` |
| `HARNESS_STATE` | The state directory, read by the statusline hook |
| Any others the starting module asks for | For a specialist, `HARNESS_AS` with its identity, read by the tool bridge |

The extra variables are added in name order, so the same options always
give the same call.

After the session is created the driver turns on `remain-on-exit`, marks the
clocks fresh and runs the dialog sweep: for a few seconds it reads the
screen once a second and presses the key of any
[known dialog](#known-dialogs) it sees. The sweep reports no event.

## Paste and verify

(minimally tested against a live terminal)

A paste is one at a time. Two pastes interleaved would garble each other. A
paste waits its turn behind the one in front, and behind any keystroke the
login is sending.

The caller gives a paste a time budget. The budget starts when the
paste's turn comes, so time spent waiting behind another paste is not
counted against it. A paste whose budget runs out before the text has been
put into the input box fails with nothing typed. Once the text is in the
box the driver carries on to the end, whatever the budget: Enter, the
check, the second Enter if it is needed, and the clearing of the box if the
paste failed. Each call to tmux still has its own limit. A paste therefore
either lands or leaves nothing behind. Text is never left sitting in the
input box, where the next paste would be glued to it or a retry would put
it in front of the agent twice. This is what
[the core needs of a paste](message-path.md#what-the-core-needs-of-a-paste).
A caller choosing a budget should know that a paste takes about 0.7 s when
it lands first time and about 1.1 s with the second Enter, plus the tmux
calls.

1. If a login is driving the screen, refuse at once, without waiting for
   the login to end. See
   [the re-login](login-and-model-health.md#the-re-login). An empty text is
   refused as well, and so is one of spaces and line breaks alone. Neither
   has a start to look for in the input box afterwards. A driver that
   [holds pastes after an exit](#holding-pastes-after-an-exit) refuses at
   once in that time too. When the paste's turn has come, the session under
   the name must still be [the one the driver holds](#which-session-it-is),
   or the paste is refused with nothing typed.
2. Note the time as the last paste. If any later step fails, put the
   previous time back. A paste that never landed must not count as waiting
   for an answer.
3. Load the text into a named buffer and paste it as a bracketed paste.
4. Wait a short settle time.
5. Press Enter, wait a second settle time, and read the input box.
6. If the box still holds the paste, press Enter once more, wait, and read
   it again.
7. If the box still holds it, clear the input box as described below, then
   fail and say it was never submitted.

Step 5 exists because an Enter that arrives before the CLI has taken the
paste leaves the text in the box. From outside, that looks the same as an
answer that never came.

The input box is the lines between the bottom two horizontal rules on the
screen. When fewer than two rules are found, it is the last few lines of the
screen. The box "still holds the paste" when either of these is true:

- With runs of whitespace collapsed to one space in both, the box contains
  the start of the pasted text. The start is counted in characters, meaning
  Unicode code points, so a character is never cut in half.
- The box contains the CLI's collapsed placeholder for a long paste.

Clearing the input box uses the CLI's own line-editing key. Control-U
deletes the whole of the line the cursor is on, and tmux names that key
`C-u`. The driver presses it, waits the settle time and reads the box
again, and repeats while the box still holds the paste, up to the clear
limit. A paste the CLI collapsed to its placeholder is one line and goes
with one press. A paste shown in full can take one press for each line. If
the box still holds the paste after the last press, the failure says the
box could not be cleared, so that the operator is told to look. Control-C
is never used for this, because a second one ends the CLI. Like every key
and pattern here, Control-U must be checked against the CLI version in use.

An empty box is not the test, because an idle box can show hint text. The
rule pattern and the placeholder are in
[exact text](exact-text.md#input-box-rule-and-paste-placeholder).

## Commands

A command is a slash line for the CLI. The driver refuses it while a login
is running, while it
[holds pastes after an exit](#holding-pastes-after-an-exit), and when the
session under the name is not
[the one the driver holds](#which-session-it-is). Otherwise it types the
line literally, waits the settle time and presses Enter.

A command is not verified, because the CLI draws its own menu in the input
box and that cannot be told from a paste that did not go in. A command is
also not noted as a paste. A slash command gets no answer from the model, so
it would read as unanswered for ever.

## Busy and quiet

The session is busy when either of these is true:

- A paste is unanswered. That means a paste has landed and no assistant
  entry has been read from the transcript since. The entry the CLI writes
  when it takes the prompt in does not count, and neither does a slash
  command. This is the "last answer" clock the watcher keeps, compared
  with the time of the last paste.
- Otherwise, the visible screen matches
  [the busy pattern](exact-text.md#busy-pattern): the interrupt hint, or
  the spinner with its elapsed time. The screen is read at the moment of
  asking.

The first test needs no call to tmux. Once the agent has written its first
entry after a paste, busy is decided by the screen alone until the next
paste.

A screen that cannot be read counts as busy, and the error is returned with
it. The rule is: do not type into a screen you cannot see.

The session has been quiet for a time T when every paste has been answered,
nothing has been written to the transcript for T, and the last paste was at
least T ago.

## The watcher

The watcher is a loop that makes one pass at a fixed interval. A pass does
these in order:

1. Check the process is alive. See [exit and respawn](#exit-and-respawn).
2. Do the driver's share of keeping the login alive. See
   [login and model health](login-and-model-health.md#keeping-the-credential).
3. Read [the session file](#the-statusline-hook-and-the-session-file). When
   it names a model:
   - If the model differs from the last one seen, report a model changed
     event. The watcher starts with no model seen, so the first pass after
     Start reports one. A respawn does not forget the model, so it does not
     repeat the event.
   - If the rate-limit windows differ from the last ones seen, report a
     quota event. A session file with a model and no rate limits clears the
     windows, and that is reported too. A reset, a logout or a CLI that
     stopped reporting must not leave old windows standing.
   A missing session file says nothing.
4. Find the current transcript: the path the session file names, if that
   file exists. With none, run the stall watchdog and end the pass.
5. Read what is new in the transcript, as described below.
6. If anything at all was written, note the time as the last write. If any
   assistant entry was read, note the time as the last answer.
7. Report one event for each entry read, in file order.
8. Run [the stall watchdog](#the-stall-watchdog).

The event stream has a fixed capacity. When the core is not reading and the
stream is full, the event is dropped and a warning logged. The restarted
event is the exception, because nothing reports it a second time and without
it the agent is never given its boot: it waits up to 10 s for room, and is
dropped with an error logged only after that.

The watcher ends when the harness is told to stop, or when Detach or Stop
is called. Ending the watcher on its own never ends the agent process. The
loop finishes the pass it is in, including a respawn wait cut short, and
then returns. The core waits for it, for a bounded time, before it closes
the store.

### Reading the transcript

The transcript is the CLI's own file: one JSON object on each line,
appended as the conversation goes.

The watcher remembers which file it is reading and how far it has read.

- Same file as the last pass: read from where it stopped.
- A different file, which is what a clear produces: first read the rest of
  the old file, so its last lines count. Then read the new file from its
  start, keeping only lines whose `timestamp` is at or after a cut-off.
  The cut-off is the moment the watcher took up the previous file. For the
  first file after Start it is the moment the watcher started, however old
  the session file is. Earlier lines are history, including the copy a
  resumed conversation carries. A line with no `timestamp`, or one that
  cannot be read, is history too. It is skipped and does not count as a
  write. Reset the context size to zero and take it only from the new
  file. Report a transcript changed event. The first file after Start is
  the one exception: when the process is carrying a conversation on and no
  new line gave a size, the context size is the one
  [the session file](#the-statusline-hook-and-the-session-file) holds.
- In a file already being followed, every new line is read, with or
  without a `timestamp`.
- Only whole lines are read. A line still being written is left for the
  next pass.
- A file shorter than the point already read was rewritten in place. Start
  again from its beginning.
- A file that cannot be read is logged, and the pass ends there.

After a restart of the harness, history is not re-read. The context size
is the one the session file holds, which is what the CLI gave when it last
redrew its status line, until the agent next writes a turn. It is unknown
when the file holds none, and after a start that asked for a new
conversation, where the file is still the old conversation's. It is also
unknown again once the CLI names a different transcript file. A CLI that
was relaunched to carry a conversation on can do that, and it has not
measured the window until its first turn. A session that was attached to
keeps its file, so this is where the stored size is of most use: an
adopted specialist is pasted nothing and may not take a turn for hours.

The fields the watcher reads from a line:

| Field | Used for |
|---|---|
| `type` | `assistant`, `user` or `attachment` decide what the line is |
| `timestamp` | Telling new lines from history in a file not seen before. An RFC 3339 time in UTC with fractions of a second, such as `2026-11-30T20:00:00.123Z`. Read it as a time and compare it as a time, never as text. Not every kind of line has one. |
| `isMeta` | A user line with this set is not a prompt |
| `isSidechain` | A line from a subagent |
| `isApiErrorMessage` | An assistant line with this set is an API error |
| `message.content` | The text: a string, or a list of parts of which those with `type` `text` are joined by newlines |
| `message.usage.input_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens` | Summed, the context size after this turn |
| `attachment.type`, `attachment.prompt` | A message that was queued mid-turn and has now been handed to the model has type `queued_command` and its text in `prompt` |

### What counts as each event

| Line | Event |
|---|---|
| `type` is `attachment` and `attachment.type` is `queued_command` | Prompt taken, with `attachment.prompt` |
| `type` is `user`, not meta, not a subagent's, and the content has text | Prompt taken, with the text |
| `type` is `user` with no text, such as a tool result | Nothing |
| `type` is `assistant` with `isApiErrorMessage` set | API error, with the text |
| `type` is `assistant` otherwise | Turn ended, with the context size |
| Anything else | Nothing, though it still counts as a write |

The other events do not come from transcript lines. Exited and restarted
are defined under [exit and respawn](#exit-and-respawn), stalled and dialog
cleared under [the stall watchdog](#the-stall-watchdog), and model changed,
quota and transcript changed under [the watcher](#the-watcher).

The context size on a subagent's line is reported as zero, because it says
nothing about how full the main window is. The driver's own record of the
context size, which is what the automatic clear reads, is the last non-zero
value read from the current transcript file. It goes back to zero when a
new transcript file is taken up, and stays zero until the first turn in
that file. A transcript line of any length is read whole.

An assistant line is written for each step the agent takes, so a reply that
uses tools produces several turn ended events. The first one after a paste
is what marks that paste as answered.

### The tool record

The driver can say which tools the agent ran since a given moment, and
what each returned, read from the transcript rather than from anything the
agent said about it. [The core](message-path.md#the-tool-record) holds a
reply's sources against it. A driver need not offer it: one without it
leaves sources as the agent's word.

1. Read the current transcript, the one the session file names. With none,
   or with one that cannot be read, answer with an error, which is not the
   same answer as a session that ran nothing. When the watcher has moved
   on from an earlier file in this run, as a clear makes it do, read the one
   file it read just before the current one first, so a call made just
   before the clear still counts. No file older than that is read.
2. Read only the last 4 MiB of each file. The first line of a cut tail is a
   fragment and is dropped, and so is a last line still being written. An
   earlier file that cannot be read is skipped.
3. From a line whose `type` is `assistant`, take each part of
   `message.content` whose `type` is `tool_use` and whose line `timestamp`
   is at or after the moment asked for: a call, with that time, the part's
   `name`, and its `input` as JSON text.
4. From a line whose `type` is `user`, take each part whose `type` is
   `tool_result` and match it to a call by `tool_use_id`. Its `content` is
   the result: a string, or a list of parts in which a `text` part gives its
   text and any other part gives its type in brackets, such as `[image]`,
   joined by newlines. `is_error` marks the call as failed.
5. A call with no result yet is kept, marked as having none, so it is told
   apart from a call that returned an empty result.
6. List a call once, by the `id` of its `tool_use` part. The current file
   can repeat a call the earlier one held, as the copy a continued
   conversation carries does.
7. When no call was found, the current file was longer than its tail, and
   no line of that tail has a `timestamp` before the moment asked for,
   answer with an error. One output larger than the tail puts the call that
   printed it before the cut, and what is left cannot say the session ran
   nothing. A cut tail with a line from before the moment asked for covers
   the whole stretch, so finding no call in it is a true answer.

A line marked `isSidechain` is read like any other, so a subagent's calls
written in the file count as the session's. Other kinds of line are not read
for this, because some of them repeat a
call the assistant line already holds. A run of large outputs can push older
calls out of the tail, which leaves them out of the record. That is the
price of not reading a file of tens of megabytes on every reply. Only when
none is left at all is the answer an error, under step 7.

## The stall watchdog

The watchdog acts only when all of these hold:

- A paste is unanswered.
- The paste is older than the stall period.
- Nothing has been written to the transcript for the stall period. A
  session that is still writing is still working, however long it takes.
- No login is driving the screen.

Then it reads the screen and does one of two things.

- The screen shows a [known dialog](#known-dialogs), and no dialog key has
  been pressed within the dialog holdoff: press that dialog's key. If the
  key went, report a dialog cleared event with how long the paste had
  waited, and give the waiting paste a fresh stall period. If the key could
  not be sent, report nothing and try again after the holdoff. The operator
  is told "nothing was lost" on this event, which a key that never reached
  the screen cannot promise.
- The screen shows a known dialog inside the dialog holdoff: do nothing.
  The key has just been pressed, or is about to be tried again.
- Otherwise, at most once in each stall holdoff: log the last lines of the
  screen and report a stalled event.

The fresh stall period runs from the moment the key went. The paste is
still unanswered for [busy and quiet](#busy-and-quiet), and the time it is
reported to have waited still counts from the paste.

A dialog's key is pressed once for a waiting paste. If the same dialog is
still on the screen a whole stall period after its key went, the key does
not answer it, and it is treated as a dialog the driver does not know: a
stalled event, and no second press.

When a login ends, a paste that is still unanswered is treated as pasted at
that moment, so it gets a whole stall period of its own. The minutes it
waited were spent on the operator approving the login.

## Known dialogs

A known dialog is a screen the CLI can stop on that the driver recognises
by its text, with the one key that declines or dismisses it. The table of
them is in [exact text](exact-text.md#known-dialogs). They are matched
without regard to case, because the CLI has changed a dialog's capital
letters between releases.

A dialog the driver does not know never gets a keystroke. It becomes a
stalled event for a person to look at. Pressing keys at an unknown prompt is
how a session agrees to something nobody asked for.

The folder-trust prompt is not in the table. It is answered in the CLI's
own configuration before launch.

## Exit and respawn

(minimally tested against a live terminal)

Each pass asks tmux whether the pane's process has exited. Reading the
screen cannot tell, because a dead pane still shows its text. This check is
skipped while a login is driving the screen. The login notices a dead
process itself.

| What is found | What the driver does |
|---|---|
| The process is running | Nothing |
| The process has exited | Reads the last lines of the screen. Reports an exited event with the exit code and those lines. Waits the respawn wait. Reads again which session has the name, and does nothing more this pass if it is no longer the one the driver holds. Builds a new launch line and respawns the process in the same pane. Marks the clocks fresh. Runs the dialog sweep. Reports a restarted event. |
| The session itself is gone | Reports an exited event with code -1 and no lines. Waits the respawn wait. Creates the session again as at first launch, dialog sweep included. Reports a restarted event. |
| The session is gone and another has its name | The same exited event and the same wait. Then the driver does what a start does with a session it finds: see below. |

A session is gone when tmux says so, and also when the session under the
name is not [the one the driver holds](#which-session-it-is). After the
wait the driver looks at what has the name.

- Nothing has it: the session is created again.
- A session has it. The driver attaches to it by the rule a start attaches
  by, in [whose session it is](#whose-session-it-is). The primary's driver
  takes it as it is. A driver whose module asked for variables takes it
  only when it carries them. A session attached to this way is not one the
  driver created, so ending it later takes the test. A restarted event is
  reported, because the process there is another and whoever reads the
  events has to know.
- A session has it and fails the test. It is not the driver's. Nothing is
  typed into it, it is not respawned and it is never ended. No restarted
  event is reported. The next pass begins again with a longer wait, for as
  long as that session has the name, and the driver creates its own again
  once the name is free.
- The session the driver holds is there after all, because tmux would not
  answer about it for a moment. Nothing was restarted and no restarted
  event is reported.

A restarted event is reported when all of these hold: the process was
started again after an exit, the start succeeded, the dialog sweep has
finished, and the process has not exited again in the meantime. From that
moment a paste can land. The exited event comes before the wait and says
only that the process ended. The restarted event is what the core waits
for before it pastes the boot again. See
[boot delivery](message-path.md#boot-delivery). A first launch at harness start
reports neither event. When the start fails, or the process dies during
the sweep, no restarted event is reported, and the next pass finds the
process exited and begins again with a longer wait.

When the driver cannot read whether the process is still there after the
sweep, it reads again, three times in all, a settle apart. If it still
cannot tell, it reports the restarted event. The next pass sends nothing for
a process it finds alive, so an event held back here would be a restart with
no boot, and a boot pasted at a process that has gone fails and is reported
as any failed boot is.

The respawn wait grows with each exit in a run of exits and returns to its
smallest value once a process has stayed up for the healthy period. A CLI
that exits at once therefore does not spin. A missing session uses the same
wait, or a session that cannot be created would be tried and announced on
every pass.

Marking the clocks fresh matters. Without it, a paste the old process never
answered would count as unanswered for ever, block the automatic clear and
fire the stall watchdog at a process that never saw it.

The watcher does nothing else while it waits and sweeps.

### Holding pastes after an exit

A process that comes back from an exit may have an empty window, and what
its reader pastes first, a boot, has to be first. Whoever reads the events
learns of the restart some time after the process is up, and a paste sent in
between went in ahead of the boot.

A driver can be asked, when it is built, to hold pastes after an exit. Only
a reader that answers every restarted event asks for this. The specialists
do, and so does the core for the primary: see
[boot delivery](message-path.md#boot-delivery). A driver that is not asked
takes pastes all through a restart.

1. From the moment the driver sees the exit, every paste and every command
   is refused, with a reason that says the process is being started again.
   Nothing is typed. They are refused and not kept waiting: the callers
   that would wait hold what the reader needs before it can answer. The
   caller keeps what it meant to send, as with any paste that fails.
2. A paste that was already being typed when the exit was seen is waited
   for before the process is started again, so its text cannot go into the
   new process.
3. The reader answers the restarted event by resuming the session. It gives
   the text that has to come first, or none.
   - With a text, the text is pasted through the refusals, as any paste is
     pasted. When it has landed the refusals end, before any other paste
     can take its turn. If it fails they stand.
   - With no text, the refusals end, provided the restarted event has been
     reported for this exit. An answer that arrives before that is for an
     earlier restart, and the process it was about has gone. It does
     nothing.
4. A reader that never answers must not leave a session that refuses for
   good. Once the resume bound has passed since the restarted event, the
   driver lets pastes in again and logs it. The paste that asks then goes
   in, ahead of a boot nobody is going to bring. When the restarted event
   itself was dropped because nobody read it, pastes are let in at once.
5. A start begins with nothing held.

The reader's own paste of what comes first is let through at any time, the
time before the restarted event included. A boot the reader was already
pasting when the process exited lands in the new process if that is up, and
ends the refusals as it lands.

## The statusline hook and the session file

The CLI runs a command of the user's choosing each time it redraws its
status line, passes it a JSON object on standard input, and shows whatever
the command prints. The driver registers the command's `statusline`
subcommand as that hook. This is how the driver learns the model, the
transcript path and the rate limits without reading them off the screen.

The fields the hook reads from the CLI's JSON:

| Field | Meaning |
|---|---|
| `model.id` | The model id in use |
| `model.display_name` | Its display name |
| `transcript_path` | The current transcript file |
| `session_id` | The CLI's conversation id |
| `version` | The CLI's version |
| `rate_limits` | An object with one key for each window, such as `five_hour` and `seven_day`. Each window is an object with `used_percentage`, a number, and `resets_at`, in seconds since 1970. |
| `context_window` | The CLI's own account of the context window |

The hook writes these, with the time, to the session file in the state
directory. The file is replaced whole, so a reader never sees half of it.
Its layout is the rebuilder's choice. The driver reads the model id, the
transcript path and the rate limits from it on every pass, and the context
window once, [when it takes up the first transcript after
Start](#reading-the-transcript). The context size is the sum of
`input_tokens`, `cache_creation_input_tokens` and `cache_read_input_tokens`
in the context window's `current_usage`, the same three a transcript line
gives. It is unknown when `current_usage` is missing or null. (The shape of
the context window is taken from the CLI's description of its statusline
input and has not been checked against a live CLI.)

The context window also carries a window size and a used percentage. The
driver reads neither, and a rebuild should not take either for where the
window ends. On a live run the CLI reported a window size of 1,000,000 for
the primary's model, measured its used percentage against 400,000, and
compacted the conversation on its own at about 368,000 tokens. For another
model family the percentage was measured against 1,000,000. Where the CLI
compacts is its own and differs by model. See
[auto-clear and the CLI's own compaction](message-path.md#auto-clear-and-the-clis-own-compaction).

The display
name, the conversation id, the version and the time are not read by the
driver. They are kept for a person reading the file, who has no other
record of which CLI version and conversation a session is on. A session
file written without any of these still loads.

The hook then prints the line the CLI shows: the display name, and when
rate limits were given, the five-hour and seven-day percentages as whole
numbers. An example is `Opus · 5h 12% · 7d 40%`.

Which state directory the hook writes to is decided in this order: the
`HARNESS_STATE` variable, then the `-state` flag, then the default under the
home directory.

When reading rate limits, a key whose value is not an object with a
`used_percentage` is skipped. The CLI puts other things beside the windows.
Windows are kept in name order so that two readings compare equal when
nothing changed. A `resets_at` of zero or less means the reset time is
unknown.

The CLI redraws the status line only when it does something. The session
file is therefore fresh while a turn runs and can lag while the session is
idle.

## When something is missing, slow or wrong

| What | What the driver does |
|---|---|
| A tmux call fails or runs past its limit | Returns the error to whoever asked. In the watcher, the pass logs it and carries on. |
| The screen cannot be read for Busy | Answers busy, with the error. |
| The screen cannot be read by the stall watchdog | Logs it and treats the screen as empty, so no dialog key is pressed. |
| The paste stays in the input box after two Enters | The driver clears the box and the paste fails. The core tries again and, after its last attempt, marks the message as failed. See [the message path](message-path.md#what-the-core-needs-of-a-paste). |
| The box cannot be cleared after a failed paste | The paste fails and the reason says the box still holds text. |
| The paste's budget runs out before the text is in the box | The paste fails with nothing typed. |
| One of the CLI's two files is not valid JSON | Start fails. The driver does not overwrite a file it cannot read. |
| A session of the name is running and is not the driver's own | It is never ended. Stop fails, and so does a start that asked for a new conversation or that would attach an identity to it. The reason says how to end it by hand. |
| The driver's session was ended and another started under its name | Found on the next pass at the latest, and before anything is typed or ended by the name. See [exit and respawn](#exit-and-respawn). |
| A stop's caller would not wait for the watcher, which was launching a session | The launch is finished and the watcher ends the session it made. |
| tmux does not answer a launch within its limit, on a driver stopped meanwhile | The session, if tmux made it after all, is left. The next start under the name ends it. |
| A paste or command arrives after an exit, at a driver asked to hold | Refused with nothing typed, until the reader of the restarted event has resumed the session or the resume bound has passed. |
| The same known dialog is still up a stall period after its key went | No second press. A stalled event is reported. |
| The filed credential cannot be restored | Logged. Start carries on and the CLI shows its login screen. |
| The transcript cannot be read | Logged. The pass ends and the next pass tries again from the same place. |
| The session file is missing | No model, no quota and no transcript are known. Pastes still work. The stall watchdog still runs. |
| The event stream is full | The event is dropped with a warning. A restarted event waits up to 10 s for room first. |
| The process exits | Respawned with a growing wait. An exited event is reported before the wait and a restarted event once the new process is ready. |
| The session is gone | Created again with the same growing wait, with the same two events. This includes a session that went while the tmux server stayed up. |
| An unknown dialog is on screen | No key is pressed. A stalled event is reported. |
| A login is driving the screen | Pastes and commands are refused. The watcher does not respawn, press keys or report stalls. |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Limit on one tmux call | 10 s | Each call to tmux | not recorded |
| Paste settle | 300 ms | Wait between the paste and Enter, and between typing a command and Enter | not recorded |
| Submit settle | 400 ms | Wait between Enter and reading the input box | not recorded |
| Start of the paste looked for | 24 characters | The first 24 Unicode code points of the pasted text, whitespace collapsed, searched for in the input box | not recorded |
| Input box fallback | 6 lines | Lines from the bottom of the screen used when two rules are not found | not recorded |
| Rule length | 8 characters or more | A line of box-drawing characters and spaces counts as a horizontal rule at this length | not recorded |
| Enter presses | 2 at most | One retry when the paste is still in the box | not recorded |
| Clear limit | 20 presses | Presses of Control-U to empty the input box after a paste that was never submitted | first guess |
| Watcher interval | 1 s | Time between passes | not recorded |
| Stall period | 5 min | Compared with both the age of the unanswered paste and the time since the last transcript write. Both must be at least this. | not recorded |
| Stall holdoff | 30 min | Least time between two stalled events | not recorded |
| Dialog holdoff | 60 s | Least time between two key presses at a known dialog by the watchdog | not recorded |
| Dialog sweep | 5 looks, 1 s apart | After each launch and respawn | not recorded |
| Window size | 220 columns by 50 rows | The session's window | not recorded |
| Event stream capacity | 64 events | Events waiting for the core before new ones are dropped | not recorded |
| Respawn wait | 2 s, doubling with each exit, to 64 s at most | Wait before starting the process again. The sequence is 2, 4, 8, 16, 32, 64, 64 s. | not recorded |
| Healthy period | 10 min | Time a process must stay up after a respawn for the wait to return to 2 s | not recorded |
| Exit tail | 12 lines | Lines of the screen carried by an exited event | not recorded |
| Tool record tail | 4 MiB | How much of the end of each transcript file the tool record reads | not recorded. The calls worth having are the last few minutes', and a long window's file runs to tens of megabytes |
| Resume bound | 2 min | Longest pastes are refused after a restarted event that nobody answered, for a driver asked to hold pastes after an exit. Twice the 60 s the specialists give one boot: one for a clear the restart arrived in the middle of, one for the boot itself. | first guess |
| Stall tail | 24 lines | Lines of the screen logged with a stall | not recorded |
| Login screen scan | every 10 passes | How often the watcher looks at the screen for the login screen | not recorded |
| Credential check | every 30 passes | How often the watcher looks at the live credential, so a refresh is filed within half a minute | not recorded |
