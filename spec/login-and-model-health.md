# Login and model health

Part of the [harness specification](../SPEC.md#login-and-model-health).

A session can be running and still answer nothing. Its login can die, the
model it is on can stop being served, or the account can run out of
allowance. From a chat, each of these looks the same as an agent that is
thinking. This part keeps one login alive, changes model without leaving
the session on a dead one, falls back when an allowance runs out, and shows
the state where people can see it.

It is split between two places. [The session driver](session.md) reads and
writes credential files and types at the CLI's login wizard. The core
decides when to act, talks to the operator and holds the model state.

Two rules apply throughout. Credentials live on disk, readable by the owner
only. A chat carries notices about credentials and never a credential. No
value is ever logged.

## Keeping the credential

The CLI keeps its login in a file of its own, `.claude/.credentials.json`
under the agent's home. That file is the live credential. The driver keeps
a byte-for-byte copy, the filed credential, in the state directory.

The driver reads two fields from the live file and nothing else:

| Field | Meaning |
|---|---|
| `claudeAiOauth.accessToken` | Must be present and not empty. Its value is never used. |
| `claudeAiOauth.expiresAt` | When the token lapses, in milliseconds since 1970. Absent or zero means no expiry is known. |

A file counts as a credential only when it is JSON with a `claudeAiOauth`
object that has a non-empty `accessToken`. An empty object, a null or empty
`claudeAiOauth`, and a file holding only the `oauthAccount` block are what
the CLI leaves after a logout or a failed refresh. None of them is a
credential.

A credential is live when no expiry is known, or when the expiry is later
than now plus the expiry margin. One inside its last minute would expire
during a start. A credential with no expiry is read as live on purpose. The
CLI checks the token itself, and a dead one then shows up as an error turn
or the login screen.

| When | What happens |
|---|---|
| Every so many watcher passes, and when a login lands | If the live file is a credential and differs from the filed copy, the copy is replaced. A live file that is not a credential is never filed over a good copy. |
| At every start | If the live file is missing or is not a credential, and a filed copy exists that is one, the copy is written to the live path. A live credential is left alone even when it has expired, because the CLI refreshes an expired token itself and the copy is no newer. |

Both writes replace the file whole and take turns with each other. Without
that, a slow save could file an older credential over a newer one, and the
older one is what a restore would put back. Each is written beside the file
it replaces, put on disk, and renamed over it, and the directory is then put
on disk too. A power loss just after a refresh must not leave the filed copy
empty, since that copy is all a rebuilt home has to log in with. When the
directory cannot be put on disk the write still counts, and that is logged.

This is what lets a wiped or rebuilt home come back logged in.

## The standby token

`[session] token_file` names a file holding a long-lived token made by the
CLI's `setup-token` command. It lasts a year and can only make model
requests. A full login can do more, so the login is preferred while it
works.

When the session is launched, the launch line starts by exporting the token
only if all of these hold: the setting is present, the file exists and is
not empty, and the live credential is missing, not a credential, or not
live. Otherwise nothing is exported.

The CLI prefers this variable over its credential file. That is how the
token catches the fall, and it is why the token must not be set while the
login works.

The token's value is read by the pane's own shell from the file. It never
passes through the harness, the multiplexer's environment or a log. The
prefix is in [exact text](exact-text.md#launch-line-prefixes).

## Running on a gateway

A session can run against an Anthropic-compatible gateway in place of a
login. `[session] base_url` is the gateway's address and
`[session] auth_token_file` is a file holding its key. The two are set
together, and never with `[session] token_file`. The configuration is
refused at load otherwise.

| Where | What changes on a gateway |
|---|---|
| The launch line | Starts by clearing the CLI's login variables, then sets the gateway's address and reads the key from its file in the pane's shell as the bearer token. The login variables are cleared because the CLI would send a login token or an API key from its environment to the gateway, or prefer it. The standby token is never used. |
| A dead-login sign | No re-login starts, since there is no login to renew. The key is marked refused, which shows in [presence](#presence) exactly as a dead login does. The operator is told which gateway refused the key and which file holds it, at most once in each re-login holdoff. A served turn clears the mark. |
| The operator's login command | Answers that there is no login to renew, naming the gateway and the key file. |
| The command's `login` subcommand | Refuses, with the same explanation. |
| The command's `doctor` subcommand | Checks the key file exists and is not empty. |
| The specialists | Launch the same way, through [the host surface](host.md). |

## Noticing a dead login

There are two signs.

- The watcher looks at the screen every so many passes. If it shows
  [the CLI's login screen](exact-text.md#login-screen-patterns), the driver
  reports a login needed event, at most once in each login holdoff.
- An API error event whose text matches
  [the dead login pattern](exact-text.md#dead-login-pattern). Only text the
  CLI marked as an error is tested. The agent writes about its own failures
  in ordinary turns, and those words must not count.

On either sign the core marks the login dead, which changes
[presence](#presence), and starts a re-login unless one is already running
or one was started within the re-login holdoff. The operator can also ask
for a login by command. That ignores the holdoff, since a person may be
retrying one that went wrong, but it does not start a second login beside
one that is running. The command is acknowledged as started, with an
hourglass where the channel can react, because the login reports for itself
when it lands or fails. See
[operator commands](message-path.md#operator-commands).

A served turn clears the dead mark, and on a gateway the refused-key mark.
A credential fixed by hand on the
machine shows up there first.

## The re-login

The re-login runs the CLI's own login wizard in the session's pane. The two
steps that need a person go through the operator's chat: the authorisation
link goes out as a message, and the approval code comes back through the
channel's private form. The private form is one of a channel's
[optional capabilities](channels.md#optional-capabilities).
The code is typed into the pane and is never logged or shown.

The core's part:

1. With no operator chat set in `[agent] operator_chat`, or with its channel
   not running, log the fault and stop. Likewise when the channel says its
   own settings keep notices out of that chat (the
   [operator chat check](channels.md#optional-capabilities)): the link could
   not be delivered, so the wizard is not started. The fault is logged as an
   error with the chat, the reason and the by-hand instructions. An operator
   who asks for a login by command is told the same where they asked.
2. If that channel has no private form, tell the operator to log in by
   hand and stop. By hand means attaching to the session and running the
   CLI's login, or running the command's `login` subcommand on the machine.
3. Tell the operator a re-login is starting.
4. Run the driver's login, giving it a way to send the link and a way to
   ask for the code. Asking waits as long as the code wait.
5. If it fails, tell the operator why, with the by-hand instructions. If it
   lands, clear the dead mark and tell the operator.

The driver's part is its login operation, which is outside
[the session contract](session.md#the-session-contract) because only a
driver with a terminal has a wizard to run. It is one login at a time. For the whole login, including
the minutes the operator takes, the pane belongs to the login. Pastes and
commands are refused, because the wizard's code prompt takes anything typed
as the code. The watcher does not respawn the process, press dialog keys or
report stalls. Each keystroke the login sends waits its turn behind any
paste already in flight.

Getting the link:

The login is in one of two states. It starts in the first.

| State | Meaning |
|---|---|
| Not yet driven | This login has done nothing to the wizard. Any link on the screen was left by an earlier attempt. |
| Driven | The wizard on the screen is this login's own: it answered one of its menus, typed the login command, or found it already waiting at its code prompt on the very first look. |

```mermaid
stateDiagram-v2
    [*] --> NotYetDriven
    NotYetDriven --> Driven: first look finds the code prompt last on screen
    NotYetDriven --> Driven: a wizard menu is answered
    NotYetDriven --> Driven: the login command is typed
    Driven --> [*]: a fresh link with the code prompt under it
```

The driver looks at the screen at each login poll until the link wait runs
out. Each look does these in order:

1. Fail at once if the pane's process has exited or tmux cannot be reached.
2. On the first look only: if
   [the code prompt](exact-text.md#login-screen-patterns) is the last thing
   on the screen, move to driven. A wizard is already waiting, and its link
   is the one its code goes with.
3. Read the link from the screen as described in
   [exact text](exact-text.md#login-url-patterns). There may be none.
4. While not yet driven: remember any link read as stale. A stale link is
   never sent, on this look or any later one. It sits in the scrollback
   from an earlier attempt, and a code approved against it would be
   rejected by the wizard or typed to the model as a message.
5. While driven: if a link was read, it is not stale, and the code prompt
   is the last thing on the screen, the link is ready and the looking
   ends.
6. Otherwise act on what the screen shows. The first row that matches is
   the only one acted on.

   | The screen shows | Action | State after |
   |---|---|---|
   | One of [the wizard's menus](exact-text.md#login-screen-patterns) | Press Enter. The highlighted default is the right answer. | Driven |
   | The code prompt as the last thing on the screen | Nothing. The link is still drawing above it, and anything typed would go in as the code. | Unchanged |
   | A [known dialog](session.md#known-dialogs) | Press its key | Unchanged |
   | Anything else, and the login command has not been typed yet | Type `/login` and submit it | Driven |
   | Anything else | Nothing | Unchanged |

`/login` is typed once at most. A stale link stays stale after the move to
driven. The wizard draws its code prompt before its own link is whole, so
for a look or two the last link on the screen can still be the old one.

Sending and typing:

1. Send the link to the operator.
2. Ask for the code.
3. Clean the answer and check it is an approval code, as in
   [exact text](exact-text.md#approval-code-pattern). Anything else is the
   operator talking, and is refused.
4. Check again that the process is alive and the code prompt is still the
   last thing on the screen. If not, refuse. Typed at the CLI's ordinary
   prompt, the code would go to the model as a message.
5. Note the live credential's bytes, then type the code and submit it.

Landing:

1. Look at each login poll until the landing wait runs out. Fail at once on
   a dead process or a tmux error.
2. If the screen shows [the success screen](exact-text.md#login-screen-patterns),
   press Enter once to get past it.
3. The login has landed only when the live credential file is a credential,
   is live, and differs from the bytes noted before. The success screen
   alone is not a landing. The file is written a moment after the screen
   draws, and the file is what the next start reads.
4. File the credential. If filing fails, keep looking and try again at the
   next poll. Only running out of time makes it an error.

The error given at the end of the wait says which of three things happened:
the login landed and could not be filed, the screen claimed success with no
credential written, or nothing landed. The screen is never quoted in an
error, because the code is on it.

## The operator's choices

The operator can choose a model and an effort level in chat. The commands
themselves, and how they are acknowledged, are described in
[the message path](message-path.md). The choices are kept in the state
directory and added to every launch line, so they survive a crash or a
restart. The file that holds them is replaced whole and put on disk, as the
CLI's own files are in
[files written before launch](session.md#files-written-before-launch): left
empty by a power loss it would read as no choice at all. See
[the launch line](session.md#the-launch-line).

A model name is accepted when both of these hold:

- It looks like a model name: letters, digits, dot, underscore, dash and
  square brackets, starting with a letter or digit.
- With a trailing `[1m]` removed, it is in the model table or is one of the
  CLI's aliases: `default`, `opus`, `sonnet`, `haiku`.

The model table is `[session] models`. It is also the order a fallback
walks. A name that is not accepted is answered with the closest ids from
the table.

An effort level is one of the CLI's own: `low`, `medium`, `high`, `xhigh`,
`max`.

A model choice is kept only after it has been confirmed, as below. An
effort choice is typed to the CLI as its effort command and kept at once.
When recovery drops a model choice, the effort choice stays.

Only one thing changes the model at a time: an operator's swap, a fallback,
a recovery or a return. A second one that arrives meanwhile does not wait.
An operator's swap is told a change is in progress. The automatic ones are
dropped.

## Changing the model

A swap types the CLI's model command with the target, exactly as the
operator wrote it, alias or `[1m]` suffix included. That alone proves
nothing, so it is then confirmed in two steps. When the session has no
driver that reports the model, there is nothing to confirm against and the
swap is only acknowledged as asked for.

Step one waits for the statusline to name the target. The id it reports
matches the target when any of these holds, after removing a trailing
`[1m]` from both:

- They are the same.
- The target is `default`.
- The target is an alias, meaning it does not start with `claude-`, and it
  equals the family of the reported id.

The family of a model id is its first run of letters after an optional
`claude-`. The family of `claude-opus-5-5` and of `opus[1m]` is `opus`.

If the statusline does not agree within the swap wait, the swap has failed.
The wait is long because the statusline is only redrawn when the CLI does
something.

Step two is the probe. The statusline agreeing only proves the CLI took the
name. The probe makes the session answer once on the new model.

1. Only one probe runs at a time.
2. Wait for the session to be idle, asking at each idle poll, for no longer
   than the idle wait. If it never goes idle, or if busy cannot be told at
   all, give up without pasting. Pasted into a busy session, the check
   would take the running turn's end as its own answer.
3. Paste [the model check line](exact-text.md#model-check-line). A paste
   that fails is a failed probe.
4. From the moment the paste returns, the next turn ended event is a good
   answer and the next API error event is a bad one. Events that arrive
   before the paste returns belong to whatever was running and are handled
   in the ordinary way.
5. With no event within the probe wait, the probe has failed.

While a probe is waiting for its answer, an API error goes to the probe and
to nothing else.

| Outcome | What the operator is told | What is done |
|---|---|---|
| The probe was answered | The session is on the new model and it answers | The choice is kept for later launches, as the word the operator typed. An alias such as `opus` is kept as the alias, so a later launch takes whatever the CLI then means by it. |
| The answer was a usage limit | The target is out of allowance too | Undo, without recovery |
| The probe never ran | The target was accepted and nothing checked it | Undo by statusline only |
| The statusline never agreed, the probe got an error, or nothing came | What happened | Undo, then recovery if the old model fails too |

A swap made by a fallback or a return is confirmed the same way and is
never kept for later launches.

A swap to the model already in use is not special. The statusline agrees at
once, the probe runs, and the choice is kept.

### Undo

Undo types the model command with the model that was in use before, which
is the id the statusline last named before the swap. If the statusline had
named none, nothing is typed and the undo goes straight to its last step:
the session is left where it is, or recovery runs.

- If the probe never ran because the session was busy or could not be
  checked, undo waits for the statusline to agree and stops there. The
  operator is told to try again when the session is idle. A busy session is
  not a fault.
- Otherwise the old model is confirmed in full, statusline and probe.
- If the old model cannot be confirmed either, and the failure was not a
  usage limit and not a probe that never ran, [recovery](#recovery) runs.
  A spent allowance is never a reason for recovery, which cannot add
  allowance.

## Served turns and error turns

Every turn ended event tells this part that the model in use works. The
model in use is remembered as the last model that answered. Any limited
state and any dead-login mark are cleared. A served turn is the only
trusted sign of being served again, whatever a reset time or a percentage
says.

An API error event, when no probe is waiting for it, is tested in this
order:

| Test | What happens |
|---|---|
| It matches [the dead login pattern](exact-text.md#dead-login-pattern) | [Noticing a dead login](#noticing-a-dead-login). Nothing else is said about it. |
| It matches [the unservable model pattern](exact-text.md#unservable-model-pattern) | [Recovery](#recovery) |
| It reads as [a usage limit](exact-text.md#usage-limit-patterns) | [Usage limits](#usage-limits) |
| None of these | Nothing here. The core's general notice about error turns applies. See [the message path](message-path.md). |

Each fault gets one message. An error that matches one of the first three
tests is reported by this part in its own words, at most once in its
holdoff, and the core's general notice about error turns is not sent for
it.

## Recovery

Recovery is for a model the CLI cannot serve at all. Every message gets the
same error and nothing inside the session can fix it.

1. Recovery runs at most once in each recovery holdoff. Inside the holdoff,
   the operator is told once that the fault outlasted a recovery and needs
   a person. Later errors inside the holdoff are only logged.
2. The suspect is the model in use. If the statusline has not named one
   yet, the suspect is the model kept from the operator's choice, since
   that is the only one the launch could have used.
3. If the kept choice is the suspect, drop it, so that a relaunch does not
   come back on the same dead model.
4. If no earlier model is known to answer, or it is the suspect itself,
   tell the operator and stop.
5. Otherwise swap to the last model that answered and confirm it.
6. Tell the operator what failed, what the session is on now, and what a
   restart will come back on.

## Usage limits

### Reading a limit

A limit comes from one of two places.

- An API error turn matching [the usage limit patterns](exact-text.md#usage-limit-patterns).
  The CLI's sentence may name a model family. Words that sit where a family
  would and are not one mean a limit on the whole account.
- A quota event with a window at or over its limit whose reset time is
  unknown or still ahead. This is read as a limit on the family of the
  model in use at that moment.

Windows below their limit end nothing. The reason is under
[only a served turn ends a limited state](knowledge.md#only-a-served-turn-ends-a-limited-state).

A limit is sorted by the first row that matches:

| The limit | What happens |
|---|---|
| 1. It names a family, and that is the family of the model in use | [Fallback](#fallback) |
| 2. It came from a window and names a family, which by row 1 is not the one in use | Dropped. The swap that replaced the model checked the new one itself. |
| 3. It names no family, or it names a family that is not marked spent | [A limit a swap cannot answer](#a-limit-a-swap-cannot-answer) |
| 4. It names a family that is marked spent | Ignored. It is the old model's backlog being answered. |

A limit read from a window while no model is known names no family, so it
falls to row 3.

### Fallback

A fallback swaps to another model for this session only and remembers to
try the original again.

1. If something else is changing the model, drop the limit. No holdoff
   starts for an attempt that never happened.
2. Fallbacks are attempted at most once in each fallback holdoff. A limit
   that arrives inside the holdoff is dropped and changes nothing: no
   notice, no change to presence, no new mark.
3. The spent families are those already recorded plus the one this limit
   names.
4. The target is the first model in the model table that is not the model
   in use, is not in its family, and is not in a spent family.
5. With no target, mark the session limited and tell the operator that
   every fallback is spent.
6. Swap to the target and confirm it, without keeping the choice.
7. If the swap fails, mark the target's family spent as well, unless the
   probe simply never ran. Keep the record of spent families without
   claiming a fallback is in place. Mark the session limited. Tell the
   operator.
8. If it lands, write the fallback record and tell the operator which model
   the session is on and when the original will be tried again.

The fallback record holds the original model, the model fallen back to,
the spent families, when it began and when to try the original again. It is
written whole or not at all and survives a restart. A record with no
fallback model means only the spent families are being kept until the
reset.

The time to try again is the reset of the `seven_day` window when that is
ahead, since that is when a model allowance returns. Failing that it is the
soonest reset ahead. With no reset known it is the retry period from now.

### A limit a swap cannot answer

The session is marked limited every time. The operator is told at most once
in each fallback holdoff that every turn is coming back as a limit and that
changing model will not help.

### Limited

Limited means whatever is sent gets no answer. It lasts until the soonest
reset ahead, or for one fallback holdoff when no reset is known. In the
second case no time is shown to anyone, because it is not a real reset
time. A served turn ends it early.

The soonest reset is used here and the weekly one for the fallback, because
the two answer different questions. See
[the soonest reset is shown, the weekly reset is acted on](knowledge.md#the-soonest-reset-is-shown-the-weekly-reset-is-acted-on).

### Going back

A loop runs on the health tick only while a fallback record exists or the
session is limited. It also starts after a restart when a record was left
by the last run. On each tick it tries to go back, ends a limited state
whose time has passed, and brings presence up to date. It stops when
neither remains.

Going back is tried once the record's time has come.

1. If the model in use already matches the original, someone put it back.
   Remove the record.
2. Otherwise swap to the original and confirm it, without keeping the
   choice.
3. If the probe came back as a limit, leave the fallback in place and set
   the time to the next reset ahead, or the retry period when none is
   known.
4. If the swap failed any other way, it did not land. Try again after one
   fallback holdoff. This case must not be treated as a limit.
5. If it landed, remove the record, end any limited state and tell the
   operator.

## Presence

Where the operator chat's channel can show a presence, this part keeps it
in step with the state. See [channels](channels.md) for the ability.

| State, first match wins | Status | Text shown |
|---|---|---|
| The login is dead, or on a gateway the key was refused | Do not disturb | `no usable account` |
| Limited, with a real reset time | Do not disturb | `out of quota until` and the time |
| Limited, with no reset time known | Do not disturb | `out of quota, waiting for the reset` |
| On a fallback model | Idle | The original model `is spent, on` the fallback model |
| Otherwise | Online | None |

Times are shown in `[agent] timezone` as a weekday and a 24-hour time.
Model ids are shown without their `claude-` prefix.

Presence is set only when it has changed. Calls are made one at a time and
each shows the state as it is when its turn comes, so the last call always
shows the latest state. What was last shown is remembered only after a call
succeeds, so a call that failed is made again the next time the state is
looked at: at every dead-login sign, every served turn and every health
tick. A dead login or a refused key has no served turn and no health tick,
so every one of its signs looks, and not only the first.

## The secret request tool

The agent cannot open a form, and a credential must never pass through the
session. The secret request tool lets the agent ask the operator for a
credential and receive only the path of the file it was written to. Its
description, as the agent reads it, is in
[exact text](exact-text.md#secret-request-tool-description).

It takes a chat id, a name and a one-line reason. All three are required.

1. The name must be a plain file name of lowercase letters, digits, dot,
   dash and underscore, starting with a letter or digit. A name that is or
   contains a path is refused, never cleaned up. A cleaner that quietly
   rewrites a path is how a value ends up somewhere nobody expected.
2. The chat's channel must have a private form. Otherwise the tool fails
   and says to ask in a channel that has one.
3. One request can be open for a name at a time. A second is refused while
   the first waits.
4. A name that already has a secret filed can be asked for only where the
   operator answers. The channel says whether that is so for the chat named
   ([says who answers a secret](channels.md#optional-capabilities)). Where it
   is not, or the channel does not say, the tool fails before anyone is
   asked, and says to ask under another name or to ask the operator.
5. The form is opened with the reason and the name. It stays open for the
   secret wait.
6. The tool answers as soon as the form has been posted, saying where it
   went. A channel may post it somewhere other than the chat named, and the
   answer then says so in plain words, so that the agent does not tell a
   room a form is there when it is not. If nothing is posted within the
   post wait, the answer says the request is not confirmed. If the request
   failed before anything was posted, the tool fails.
7. When the form is answered, the value is written as the channel handed it
   over to a file of that name in `[session] secrets_dir`, readable by the
   owner only. The core trims nothing. The channel has already taken the
   whitespace off the ends of a value somebody typed and left a file's bytes
   alone, by [one rule for every channel](channels.md#the-value-of-a-secret),
   so a pasted token is filed without a stray line end and a key file keeps
   the last line end it needs. A value that is empty or only whitespace is
   refused. Only the name and the size are logged.

Who answers is the channel's rule. On Discord it is always the operator. On
Signal it is whoever the chat is with, who must be on the allowlist and need
not be the operator. See
[who may be asked](signal.md#who-may-be-asked). The tool files what it is
handed and does not know who typed it, so on Signal the agent must ask a
person only for a credential that is theirs to give.

The value is written to a new file in the secrets directory and moved over
the name. A file already there under that name is replaced when the answer is
the operator's, which is how a credential is changed. Anybody else's answer
never replaces one: besides the check before asking, the new file is put
under the name only if the name is still free, so a secret filed while the
request was open is kept and the answer is discarded. A symbolic link
at that name is refused. The agent shares the
home directory and could have planted one. The secrets directory itself may
be a link, which is the operator's choice.

The answers the tool gives are in
[exact text](exact-text.md#secret-request-answers).

## When something is missing, slow or wrong

| What | What happens |
|---|---|
| No operator chat is set | Faults are logged only. A dead login or a refused key is marked and shown nowhere, and no re-login can run. |
| The operator chat's channel has no private form | The operator is told to log in by hand. |
| The operator chat's channel will not write to that chat, such as a Discord direct message under a policy of no direct messages | Notices are refused and each refusal is logged. No re-login starts, and the log says why at error level. The login command fails with the reason where it was typed. `doctor` and the start warn of it beforehand. |
| The operator never sends the code | The login fails when the code wait runs out, and the operator is told. The next sign after the re-login holdoff starts another. |
| The CLI exits during a login | The login fails at once and says so. The watcher respawns the process on its next pass. |
| The live credential is unreadable or half-written | It is not filed and not treated as live. |
| The state directory cannot be written when a login lands | Filing is tried again at each poll until the landing wait runs out. |
| The statusline never names the new model | The swap fails after the swap wait and is undone. |
| The session stays busy | The probe is not pasted. The swap is undone on the statusline alone and nobody is woken. |
| The fallback record cannot be read | A warning is logged and the session starts with no fallback. |
| The fallback record cannot be written | A warning is logged. The state in memory still applies until a restart. |
| Presence cannot be set | Logged. The next change or tick tries again. |
| The session has no driver | Model changes are typed and not confirmed. No login can be run. |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Expiry margin | 1 min | A credential whose expiry is within this of now is not live | not recorded |
| Login holdoff | 10 min | Least time between two login needed events from the driver | not recorded |
| Re-login holdoff | 10 min | Least time between two automatic re-logins, and between two notices of a refused gateway key | not recorded |
| Link wait | 3 min | Time for the wizard to show a link | not recorded |
| Landing wait | 2 min | Time for the login to land after the code is typed | not recorded |
| Login poll | 2 s | Time between looks at the screen during a login | not recorded |
| Code wait | 15 min | Time the operator has to approve and send the code | not recorded |
| Link send limit | 15 s | Time to send the link message | not recorded |
| Swap wait | 90 s | Time for the statusline to name the new model. A swap once sat 26 s behind a long turn, and a 12 s limit called it dead twice. | measured |
| Idle wait | 1 min | Time a probe waits for the session to be idle | not recorded |
| Idle poll | 1 s | Time between busy checks while a probe waits | not recorded |
| Probe wait | 2 min | Time the session has to answer the model check | not recorded |
| Recovery holdoff | 15 min | Least time between two recoveries | not recorded |
| Fallback holdoff | 10 min | Least time between two fallback attempts. Least time between two notices of a limit a swap cannot answer. Length of a limited state with no reset known. Wait before retrying a return that did not land. | not recorded |
| Retry period | 24 h | When to try the original model again with no reset time known | not recorded |
| Health tick | 1 min | Period of the loop that goes back and updates presence | not recorded |
| Reset lookahead | 1 min | After a return that came back limited, the next reset must be at least this far ahead to be used | not recorded |
| Window limit | 100 percent | A rate-limit window's used percentage at or over this is a limit | not recorded |
| Presence call limit | 10 s | One call to set presence | not recorded |
| Closest models | 3 | Ids suggested for a model name that was not accepted | not recorded |
| Model name length | 2 to 64 characters | A word is tested as a model name only inside this length | not recorded |
| Secret name length | 1 to 61 characters | The file name a secret is written under | not recorded |
| Secret wait | 1 h | Time a secret form stays open | not recorded |
| Post wait | 20 s | Time the secret tool waits for the form to be posted before answering "not confirmed". Posting is one or two calls to the chat service. | not recorded |
