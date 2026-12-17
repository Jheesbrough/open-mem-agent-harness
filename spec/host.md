# The host surface

Part of the [harness specification](../SPEC.md#the-host-surface).

Some modules run agent sessions of their own beside the primary.
[The specialists](specialists.md) are the one such module today. A module
like that needs things only the core has: where the tool bus is, how the
primary is launched, the store, the conscience, the pulse and a way to
reach the primary and the operator. The host surface is what the core
offers it for that. The core's own session state stays in the core.

A module that runs sessions is also a channel, so it has everything a
channel has as well: tools of its own on the tool bus and a status of its
own. See [channels](channels.md). Who is calling a tool is the tool bus's
work. See [who is calling, and scopes](tool-bus.md#who-is-calling-and-scopes).

The surface runs both ways. Most of it is what the core gives the module.
Two things are what the module gives the core, under
[what the module supplies](#what-the-module-supplies).

Nothing on this surface reaches a person, other than the one line to the
operator. Words to people stay with the channels and the primary's
conscience.

## How a module gets it

A module says it wants the host surface by offering one operation that
accepts it. The core calls that operation once, after the module is built
and before the core reads the module's tools or starts it. A tool the
module offers can therefore rely on what the host gave it.

The surface is handed over before the session driver and the memory exist.
So every capability reads the core at the moment it is used and never keeps
a copy from the moment it was handed over.

## What it offers

Launch facts, for starting a session the same way the primary is started:

| Capability | What the module gets |
|---|---|
| Tool bus socket | The path a session's tool bridge connects to |
| The command's own path | For the tool bridge and statusline hook a session is given |
| The primary's home | The login a specialist shares unless its own configuration names another |
| The primary's CLI arguments | `[session] claude_args`, the default for a specialist |
| The standby token file | `[session] token_file`, or nothing |
| The gateway | `[session] base_url` and `[session] auth_token_file`, both empty when the session runs on a login |
| The primary's model | The model id in use, or nothing when unknown |
| Account use | The highest used percentage across the account's rate-limit windows as last reported, or zero when nothing has reported. A module holds its sessions back past a threshold so the primary keeps headroom. |
| The operator's name | `[agent] operator_name`, for a line written to a session |
| The primary's session name | The name the session driver knows the primary's session by, `[session] tmux_session`, or nothing when the primary runs no session. A module names its own sessions and must never give one this name. |

Memory, for a session that boots from the store and has a conscience:

| Capability | What it does | With no store |
|---|---|---|
| Has memory | Says whether a store is attached | No |
| Boot block | Renders the boot a session reads for the records under one root record, in the primary's own format, within a token budget. The part that does not fit the paste goes to a boot file in a directory the module names. A reason line can be put in front. When the boot cannot be read, the text returned is the line that tells the session so, and the error comes back with it. See [the message path](message-path.md) for the boot format. | Empty text |
| Relevant | Runs the unasked search for a piece of text and returns the block to paste, under the same time budgets the primary's messages get. It belongs to no chat and opens no turn on the tape. See [recall](recall.md). The specialists do not use it yet. | Empty text |
| Review | Runs [the conscience](conscience.md) over text that leaves a specialist: the shape rules and the rules the judge can read. There is no voice score, because the voice is how the agent speaks to people and this text goes to the primary. There is no chat, no turn, no silence and no wake to judge against. It fails open to unchecked, as the primary's does. | Unchecked, and says so |
| Remember | Writes a whole record, on the module's own account and with no caller stamp. Used for a role record or a retirement. It is not the remember tool's correction: whatever the record leaves out is written empty, so a module that changes one field reads the record, sets the field and writes all of it back. | An error |
| Open | Reads one record by id, without its parents | An error |
| Children | Lists the live records directly under a parent, leaving out superseded ones. A store that cannot list children is an error and never an empty list, because empty would read as "no goal, stop the specialist". | Nothing |

A store that cannot boot a session scoped to one root gives the same "boot
could not be read" line a broken store gives. The specialist is then told
it is running with no memory and to tell the primary before doing anything.

The pulse, for sessions that hold waits and are woken:

| Capability | What it does |
|---|---|
| Waits | The pulse's waits: add one, close one, list the open ones. The operations are under [waits and the beat](interfaces.md#waits-and-the-beat). Nothing when the store has none. |
| Wakes | The pulse's wakes. The operations are under [wakes](interfaces.md#wakes). A module marks a wake delivered here once it has landed. Nothing with no store. |
| Take wakes | The module asks to be handed every wake whose owner starts with a prefix it names. The core then gives those wakes to the module and never pastes them into the primary. One taker for each prefix, and a later request replaces an earlier one. The module's handler must return quickly. If it accepts a wake, the module marks it delivered itself. If it refuses, the core marks the wake delivered with a warning, as it does for a wake nobody asked to take. A wake that no one can take never sits in front of the rest. A module may ask after the core has started. |
| Beat | Asks the pulse for one regular wake for an owner, with a reason. It comes back through the same handler as any other wake. It returns nothing, without an error, when the operator has asked for quiet. With no store it is an error. |
| Hear wakes answered | The module asks to be told each time a session reports a wake as dealt with, with the wake's id and who reported it. The primary reports with no identity. One listener, and a later request replaces an earlier one. |

See [the pulse](pulse.md) for wakes, waits, owners and quiet.

Lines out:

| Capability | What it does |
|---|---|
| Tell the operator | Sends one line to the operator's chat, when one is set. It is for a fault in the module itself that the primary cannot be told about. The specialists do not use it: everything of theirs goes to the primary. |
| Tell the primary | Pastes one line into the primary's session and waits, for a bounded time, for the paste to land. It is an ordinary [paste](session.md#paste-and-verify). Whether the primary is busy is not checked: a line pasted mid-turn queues in the CLI and is read at the next step. With no real session the line is logged. |

And two plain services: the core's log, and the clock.

## What the module supplies

The core knows a caller on the tool bus only by its identity, such as
`specialists:ci`. Two answers about that caller belong to the module
that runs it. The module registers a way to give each, for the identities
that start with its prefix, in the same way it asks to take wakes. One
supplier for each prefix, and a later registration replaces an earlier
one. Both must return quickly.

| Supplied | Asked with | Gives | Used for |
|---|---|---|---|
| A session's part of the status | The caller's identity | That session's own model, its context size and its open asks, or nothing when the module does not know the caller. These three and no others: the answer has no room for anything else of the module's | The `status` tool, when a specialist calls it. The core adds whether the primary is busy and nothing else of its own. See [the tools on the bus](tool-bus.md#the-tools-on-the-bus). |
| A session's role record | The caller's identity | The id of the record that is this specialist's role record, or nothing when the module does not know the caller | Filing a specialist's `remember` under its role record and never making that record its own parent. See [the tools on the bus](tool-bus.md#the-tools-on-the-bus) and [recall](recall.md). The specialist's boot is rooted at the same record, which the module passes to the boot block itself. |

With no supplier for a caller's prefix, or when the supplier gives nothing,
`status` answers with the primary's busy state alone. `remember` then works
the role record's id out from the identity itself, `identity:<prefix>/<name>`
for a caller `<prefix>:<name>`, files the record under that, and still
stamps who wrote it. That is the default id of a specialist's role record,
so a specialist retired while its session was still writing goes on filing
under its own role record, which the primary's boot leaves out, and its
records do not land at the top of the store.

## When something is missing, slow or wrong

| What | What the module sees |
|---|---|
| No store is attached | The memory capabilities answer as in the table above. The wake capabilities answer nothing. The command always attaches a store, and a store that cannot be opened stops the start, so this case arises only in a build that runs the core without one. |
| The store cannot do a scoped boot | The "no memory" boot line, with the error |
| The paste into the primary fails or runs out of time | Telling the primary returns the error. The module decides whether to try again. A busy primary is not a failure. |
| No operator chat is set | Telling the operator does nothing |
| No rate-limit windows have been reported | Account use is zero, which a module reads as no reason to hold back |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Boot budget fallback | 12,000 tokens | The boot block's budget when the module passes none | not recorded |
| Relevant budget | 600 tokens | The size of the block the unasked search may return for a specialist. It is the same as the primary's limit for one turn. | tuned |
| Primary paste limit | 5 s | How long telling the primary waits for the paste. It is the limit a wake's paste gets. | not recorded |
