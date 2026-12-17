# Agent harness

- Always keep one voice. Of everything a model writes, only the primary session's words reach a person, and only through the core's speaking tools.
- Always put every word the agent sends to a person through the conscience first, whichever channel it leaves by.
- Never let the harness speak for the agent. Its own lines to people are fixed notices: a fault or a login link told to the operator, the answer to an operator command, and the one word that says an answer was filtered.
- Always run the memory steps in the core: boot from the store, offer what is relevant before a reply is drafted, review the draft, wake the agent when something is owed.
- Never let a channel or module skip, reorder or replace a memory step.
- Always give each step on the message path a time budget, and record what it spent.
- Always let a message through unchanged when a memory step fails or runs out of time.
- Always say so in the session, before anything else, when the store cannot be read at boot.
- Always address a reply by the chat id in the header it answers.
- Never route a reply by who was heard from last.
- Never turn a channel or module on by default. A fresh install talks on the console only.
- Never start quietly without a module the configuration names. Stop at start and say which.
- Never delete a record. Supersede it, or merge it and keep where the merge came from.
- Never let a job on a clock rewrite a record's body, except the fold of a short-term note into the lasting record it belongs to, which keeps the body it replaced.
- Never let a credential leave the machine, pass through the session, or reach a log, a record or a chat.
- Always check every outgoing file against the upload rules, on the open file and not on its path.
- Never put a second thing that reasons in sentences on the message path. Everything around the session is a fixed step or a job on a clock.
- Always keep the judge to typed questions and the writer to filing. Neither speaks to a person or to the session.
- Always treat a missing judge or writer as an outage. Warn about it at start and carry on with the fallback each caller has.
- Always keep the core, the memory and every module in one process, with the store opened in that process.
- Never serve the store over a network interface. The agent reaches it through its tools.
- Never ask the session to report its own state. The core and the session driver watch it.
- Always keep the conversation across a harness restart. Leave the session running where the setup allows, and otherwise continue it from its transcript.
- Never let a specialist reach a person, a channel or the operator.

## Map

The harness is one process around one long-lived session of an agent CLI,
Claude Code.
People talk to the agent through channels. The core turns each message into
one paste for the session and is the only way a word gets back out. Memory
sits on both sides of that path, and three jobs on clocks keep it in order.

```mermaid
flowchart LR
    people([People and other programs])
    cli([The agent CLI])
    models([Outside models])

    subgraph harness [The harness, one process]
        channels[Channels]
        core[The core]
        bus[The tool bus]
        driver[The session driver]
        health[Login and model health]
        specialists[The specialists]
        checks[Host checks]

        subgraph memory [Memory]
            recall[Recall]
            conscience[The conscience]
            store[(The store)]
            embedder[The embedder]
            tape[The tape]
            instinct[Instinct]
            consolidator[The consolidator]
            pulse[The pulse]
        end

        roles[The judge and the writer]
    end

    people <--> channels
    channels -- accepted messages --> core
    core -- sends, edits, reactions, typing --> channels
    core -- pastes and commands --> driver
    driver -- events --> core
    driver <--> cli
    cli -- tool calls --> bus
    bus --> core
    health <--> driver
    health --- core
    core -- boot, unasked search --> recall
    core -- drafts --> conscience
    recall <--> store
    recall --> embedder
    conscience <--> store
    tape --> store
    instinct --> store
    consolidator --> store
    pulse <--> store
    pulse -- wakes --> core
    checks --> pulse
    specialists <-- host surface --> core
    specialists --> driver
    recall --> roles
    conscience --> roles
    instinct --> roles
    consolidator --> roles
    roles <--> models
```

| Part | Specified in |
|---|---|
| The core | [Parts](#the-core) and [spec/message-path.md](spec/message-path.md) |
| The tool bus | [Parts](#the-tool-bus) and [spec/tool-bus.md](spec/tool-bus.md) |
| Channels | [Parts](#channels) and [spec/channels.md](spec/channels.md) |
| The session driver | [Parts](#the-session-driver) and [spec/session.md](spec/session.md) |
| Login and model health | [Parts](#login-and-model-health) and [spec/login-and-model-health.md](spec/login-and-model-health.md) |
| The command | [Parts](#the-command) and [spec/command-line.md](spec/command-line.md) |
| The store | [Parts](#the-store) and [spec/store.md](spec/store.md) |
| The embedder | [Parts](#the-embedder) and [spec/embedder.md](spec/embedder.md) |
| Recall | [Parts](#recall) and [spec/recall.md](spec/recall.md) |
| The tape | [Parts](#the-tape) and [spec/tape.md](spec/tape.md) |
| The conscience | [Parts](#the-conscience) and [spec/conscience.md](spec/conscience.md) |
| The judge and the writer | [Parts](#the-judge-and-the-writer) and [spec/judge-and-writer.md](spec/judge-and-writer.md) |
| Instinct | [Parts](#instinct) and [spec/instinct.md](spec/instinct.md) |
| The consolidator | [Parts](#the-consolidator) and [spec/consolidator.md](spec/consolidator.md) |
| The pulse | [Parts](#the-pulse) and [spec/pulse.md](spec/pulse.md) |
| The Discord channel | [Parts](#the-discord-channel-optional) and [spec/discord.md](spec/discord.md) |
| The Signal channel | [Parts](#the-signal-channel-optional) and [spec/signal.md](spec/signal.md) |
| The door | [Parts](#the-door-optional) and [spec/door.md](spec/door.md) |
| The specialists | [Parts](#the-specialists-optional) and [spec/specialists.md](spec/specialists.md) |
| The host surface | [Parts](#the-host-surface) and [spec/host.md](spec/host.md) |
| Host checks | [Parts](#host-checks-optional) and [spec/checks.md](spec/checks.md) |

The cross-cutting sections are files of their own:
[interfaces](spec/interfaces.md), [data](spec/data.md),
[configuration](spec/configuration.md), [knowledge](spec/knowledge.md),
[pitfalls](spec/pitfalls.md), [exact text](spec/exact-text.md) and
[measurements](spec/measurements.md).

## Parts

### The core

| Goal | Turn every message a channel accepts into one paste for the session, and be the only route by which a word reaches a person. |
|---|---|
| Does | Runs the inbound path (operator commands, embed, tape, unasked search, paste) and the outbound path (resend check, conscience, send, closing the turn). Delivers the boot block, wakes, the owed-a-word nudge and auto-clear, decides when a typing indicator shows, and tells the operator about faults. |
| Knows | For each chat: the open turn, the message it was left with, when the agent last spoke, recent sends and recent lines. Also the last wake and the auto-clear state. All of it is in memory only. It must not know a channel's policy or limits, how the store searches or judges, or anything about the session's terminal. |
| Talks to | Channels (messages in, sends, edits, reactions and typing out), the session driver (pastes and commands in, events out), recall, the embedder and the conscience (in process), the pulse (wakes), and the tool bus (it registers the tools and serves their calls). |
| Fails | Open on memory: a slow or failed embed, search or review lets the message or reply through, and a reply nothing read says so. Loud on boot and start-up: an unreadable store is pasted as such, and a session, channel or socket that cannot start stops the run. A paste that fails is tried again, then marked on the message. A wake that fails is retried until it lands. |

Detail in [spec/message-path.md](spec/message-path.md). The nudge firing,
the quiet command, the notices for an exit, a stall and repeated errors,
and the history and proposal tools are (minimally tested).

### The tool bus

| Goal | Give the session one tool server that survives a restart of either side. |
|---|---|
| Does | Holds every tool by name with its scope, lists and calls them over a local socket, and filters both by who is calling. A bridge process the CLI spawns speaks the CLI's tool protocol and forwards to the socket. Prefixes channel tools with the channel's name and wraps the ones that speak. |
| Knows | The tool table and the calls in flight. It must not know what any tool does. The bridge holds nothing but the tool list it read at start. |
| Talks to | The CLI (through the bridge), the core, recall and channels (their handlers), and the specialists (a caller identity on every request). |
| Fails | Refuses to start when another harness serves the socket, and removes a stale socket file. A handler's failure is a tool error, never a protocol error. A call to a tool outside the caller's scope is answered as a missing tool. With the core down, a running bridge fails each call and a new bridge exits. |

Detail in [spec/tool-bus.md](spec/tool-bus.md).

### Channels

| Goal | Connect one place people talk to the core, behind one contract, so a new bridge gets the whole message path by meeting it. |
|---|---|
| Does | Applies its own policy, reports each accepted message with its marks (operator, addressed, shared, edit) and with its stickers and forwards apart from the person's words, sends, edits, reacts, shows or clears typing, lists history, and offers its own tools. All channels share one message splitter and one upload check. The console channel is the one that is always available. |
| Knows | Its platform, its allowlists and its limits. It must not know memory exists, must not write what the session reads, and never decides when typing shows. |
| Talks to | The core only: messages onto one queue, and calls from the core for everything outbound. Optional capabilities let the core ask it for a secret, ask which id a chat is filed under, show presence, land reactions, renew typing and pass on received files. |
| Fails | A module enabled and not built in, or one that cannot start, stops the run. A file that fails the upload check is refused with the reason, and one that changes size mid-send fails the send. Where a reaction cannot land the core answers in words. |

Detail in [spec/channels.md](spec/channels.md). The console channel's
output is (minimally tested).

### The session driver

| Goal | Run the one long-lived agent process and tell the core what it is doing, so that nothing else has to know how the CLI looks or behaves. |
|---|---|
| Does | Launches the CLI in a terminal multiplexer and starts it again when it exits. Pastes text and checks it was submitted, types slash commands, and says whether the session is busy. Watches the CLI's transcript, its statusline hook and its screen, and reports eleven kinds of event. Reads back from the transcript which tools the agent ran, for the review of a reply's sources. Presses the key that declines a dialog it knows, and reports a stall for anything else. |
| Knows | The CLI's screen patterns, its transcript and settings formats, when the last paste, answer and write happened, and the model and rate limits last reported. It must not know about chats, memory or the operator, and it never presses a key at a dialog it does not recognise. |
| Talks to | The core: pastes, commands and busy checks in, events out. The CLI, through the multiplexer and through three of the CLI's own files. The command's statusline subcommand, which writes the session file the driver reads. |
| Fails | A screen it cannot read counts as busy. A paste still in the input box after a second Enter fails, and the core tries again. A process that exits is started again after a wait that grows. A full event stream drops the event with a warning. |

Detail in [spec/session.md](spec/session.md). Paste and verify, launch and
respawn against a live terminal are (minimally tested).

### Login and model health

| Goal | Keep the session able to answer: one login alive, a model that is served, and a way through a spent allowance, with the state visible to people without asking. |
|---|---|
| Does | Files the live credential and restores it into a wiped home. On a dead login, runs the CLI's login wizard with the link sent to the operator and the code returned through a private form. Confirms a model change by the statusline and one answered probe turn before keeping it, and undoes it otherwise. Falls back to another model family on a usage limit and goes back at the reset. Shows the state as presence. Offers the agent a tool that asks the operator for a secret and writes it to a file. |
| Knows | The last model that answered, the operator's kept model and effort, the fallback in place, and whether the login is dead or the account limited. It never holds a credential, a login code or a secret value in a log, a chat or the session. |
| Talks to | The session driver: commands, pastes, busy checks, events, and the login wizard. The operator, by one-line messages and a channel's private form. A channel's presence, where it has one. The state directory. |
| Fails | With no operator chat, faults are logged and no re-login can run. A swap that cannot be confirmed is undone and never kept. A busy session is not treated as a fault. Each automatic action runs at most once in its holdoff and then asks for a person. On a gateway there is no login, so a refused key is reported, shown in presence as a dead login is, and nothing is renewed. |

Detail in [spec/login-and-model-health.md](spec/login-and-model-health.md).

### The command

| Goal | One program for everything: running the harness, checking a configuration before it runs, and the small jobs around it. |
|---|---|
| Does | `run` starts the harness. `doctor` reports what would run and what is missing, and asks the judge and the writer one question each. `status` prints the running harness's status. `import` loads records from a file through the store's ordinary write. `report` prints the pulse's switch-off report and the consolidator's latest results from the store. `replay` holds the build against what a store's tape recorded, on a snapshot of the store. `login` logs the account in on a terminal and files the credential. `statusline` and `mcp` are the two helpers the CLI itself starts. `version` prints the build. |
| Knows | The configuration file's path. `doctor` opens the embedder, the judge and the writer with the same options `run` uses, so the two cannot drift apart. |
| Talks to | The core, which it starts. The running core's tool bus socket, for `status` and `mcp`. The store, for `import` and `report`, and a snapshot of it for `replay`. The CLI, for `login`. |
| Fails | Any fault in the configuration stops `run`, `doctor`, `status`, `import`, `report`, `replay` and `login` before anything is started. `doctor` exits with a failure when any finding would stop `run` or leave a role not answering. `import` keeps every record it wrote before a bad one and counts the rest as refused. |

Detail in [spec/command-line.md](spec/command-line.md).

### The store

| Goal | Keep every record and everything else that has to outlive a restart, and find a record again by meaning or by exact words. |
|---|---|
| Does | Writes records with newer-wins, write-once creation dates, parent checks and supersede. A correction through the agent's tool keeps what it leaves out. Keeps a full-text index and a vector index in step with them. Runs the hybrid search, the embed queue and the write hint. Stores waits, wakes, proposals, the tape and the re-offer memory. Opens files written by the older store and brings them forward, and embeds every record again when the file's vectors came from another model. |
| Knows | The records and their indexes, in one SQLite file whose format is fixed. It never calls a model and knows nothing of chats, channels or the session. |
| Talks to | Recall, which reads and writes through it. The embedder, for the queue and the hint. The conscience, the consolidator, instinct and the pulse, which read and write their own rows. The tape, which appends lines. |
| Fails | Refuses a write it cannot store correctly, with an error that says what to do: too long, an unreadable date, a looping or too-deep parent, a superseded target. An older write is not made and says so. A failed embed leaves records waiting for the next tick. |

Detail in [spec/store.md](spec/store.md).

### The embedder

| Goal | Turn text into a vector, the same way every time, so stored vectors and every distance threshold stay valid. |
|---|---|
| Does | Embeds a list of texts as searches or as passages with one fixed model: 384 numbers, pooled on the first token, unit length, with a fixed prefix on searches. Three drivers: in process (the default), ONNX Runtime (optional), and any embeddings server over HTTP. Downloads and caches the model on first start. |
| Knows | The model files and the query prefix. Nothing of records, branches or thresholds. |
| Talks to | The core, for each message. Recall, for search words, the embed queue and the write hint. The model's download source once, or an embeddings server on every call. |
| Fails | Refuses a vector of the wrong width, a zero vector and one that is not finite. If the model cannot be loaded, or what loads is not the model it expects, the command does not start. A failed or slow embed on a message means a search by words alone. |

Detail in [spec/embedder.md](spec/embedder.md).

### Recall

| Goal | Put the right memory in front of the agent: who it is at boot, what bears on a message before it replies, and an answer when it asks. |
|---|---|
| Does | Reads the boot pack in a fixed order under a token budget and says what did not fit. Before each message, fetches candidates, has the judge score them in one call, and offers at most three, not repeating itself in a chat. Runs the asked search with the judge ordering the top hits. Carries the agent's writes, reads and proposal decisions to the store. |
| Knows | The boot order, the offer thresholds, and what each chat was offered lately. It does not know how a block is pasted or what a channel is. |
| Talks to | The core, which calls it in process for boot, each message and each tool. The store, the embedder and the judge. The tape, where it records every search, write and review. |
| Fails | Open on the message path: no vector means a search by words, no judge means the distance floor or the ranker's order, and a budget that runs out means the message goes without a block. Loud on boot: an unreadable store is an error, and the agent is told it has no memory. |

Detail in [spec/recall.md](spec/recall.md).

### The tape

| Goal | Keep a record of what happened in each exchange, so that exchange can be replayed and the thresholds judged from what was considered and not only what was kept. |
|---|---|
| Does | Numbers turns across every chat and across restarts. Takes lines from the core, recall, the conscience, the pulse and every judge call, redacts credential shapes from them, and writes them in batches off the caller's path. Builds the turn index that instinct reads. Records which reviewed drafts were sent. |
| Knows | The current turn and a queue of lines. It does not interpret the lines. |
| Talks to | The store, where the lines live. The core, which writes a sent line after each send. Instinct and the pulse, which read them. |
| Fails | Never blocks and never fails its caller. A full queue drops the line and counts it. A failed write is logged and lost. |

Detail in [spec/tape.md](spec/tape.md).

### The conscience

| Goal | Check every draft against the agent's own rules, its voice and what the store already says before it leaves, without relying on the agent choosing to obey. |
|---|---|
| Does | Answers each draft with `clear`, `check`, `stop` or `unchecked` and a list of objections. Stops literal typography faults itself, asks the judge about every rule and the voice in one call, with the agent's sources held against its session's record of tool calls, and raises stored records that a draft or one of its claims gets wrong. A caller can turn the voice score off, and nothing else. Seeds the starting rules at every start, and answers two side questions for the core: will the agent reply, and is a word owed. |
| Knows | The live rules, held in memory and reread when they change, the voice spec, and the floor for each rule. It must not send anything, change a record other than seeding rules, or let a store objection stop a draft. |
| Talks to | The store for rules and for records near a draft. The embedder for the draft and each claim. The judge for rules, voice, contradictions and subject. The writer to split a draft into claims. The tape for what it raised. The core calls it and words what the agent sees. |
| Fails | With no judge, or a judge that skips a rule, the draft is `unchecked`, says why, and is still sent. Shape rules always work. A slow or failed store check adds nothing and never changes the verdict. With the store unreadable it uses the last rules it read. |

Detail in [spec/conscience.md](spec/conscience.md).

### The judge and the writer

| Goal | Give the rest of the harness two small outside models: one that answers named questions with numbers, and one that writes prose for decisions already made. |
|---|---|
| Does | The judge answers yes/no questions with a probability and score questions with a position on a list of labels, or does not answer. Drivers exist for four kinds of provider. The writer merges two records, writes a record or a wait from an exchange, and splits a draft into claims. A watch around both tells the operator when a role has stopped answering, and when it is back. |
| Knows | The endpoint, model and credential for each role, read once at start. A driver must not know what a question is for, must not log the credential, and must never turn a missing answer into zero. |
| Talks to | The provider's interface over HTTPS. Recall, the conscience, instinct, the consolidator and the core call the judge. Instinct, the consolidator and the conscience call the writer. Every judge call leaves a line on the tape. The watch reaches the operator through the core. |
| Fails | A judge that times out, is refused or replies unreadably returns no answer and every caller takes its fallback. `none` is a working setting for either role. A writer call that fails returns an error, never "nothing", so the caller asks again later. A writer set up with no credential stops the harness from starting. |

Detail in [spec/judge-and-writer.md](spec/judge-and-writer.md). One
driver's retry and timeout handling is (minimally tested).

### Instinct

| Goal | Write down what a conversation settled without the agent having to stop and file it, and notice what was left waiting on somebody. |
|---|---|
| Does | Reads finished exchanges off the tape in batches. Puts each through a fixed order of judge questions, has the writer word what passed, checks the store does not already say it, and then proposes the record or writes it. On every tick it also looks for a wait with a time and hands it to the pulse. |
| Knows | Two watermarks, kept in the store, for the last turn it dealt with. It must not overwrite a record written by hand, must not show a credential to either model, and never runs on the path of a reply. |
| Talks to | The tape for exchanges. The judge for the gates. The writer for the record and the wait. The store for duplicates, topics, proposals and writes. The embedder to compare with pending proposals. The pulse to add waits. |
| Fails | With no writer it does nothing. With no answer from the judge on the first two gates, or a failed writer call, it stops and asks about the same turn next time. An unanswered later gate fails towards writing the note down, and files it short term. |

Detail in [spec/instinct.md](spec/instinct.md).

### The consolidator

| Goal | Keep the store from filling with duplicates and stale notes, on its own clock, without ever deleting anything. |
|---|---|
| Does | Once a week hides a record that a newer, fuller one plainly replaces, and merges two overlapping records when the judge agrees and the merge loses nothing. Once a day takes short-term notes that have come due and lets each go, or folds it into the lasting record it belongs to. |
| Knows | When each pass last ran and what it did, kept in the store. It must not delete a record, rewrite a body other than the home of a fold, touch a guideline, or apply a decision to a record that changed since it was read. |
| Talks to | The store for records, neighbours and conditional hides. The judge for its questions. The writer for merged bodies. |
| Fails | With no judge it hides near-identical records by distance alone and merges nothing. With no writer nothing merges or folds. Anything that changed during a pass is left for the next. A failed pass waits for its clock and is not retried every minute. |

Detail in [spec/consolidator.md](spec/consolidator.md). The command's
`report` prints the latest sweep and fold results.

### The pulse

| Goal | Wake the agent when nobody has spoken to it and something is due, and keep the evidence for turning off a reason nobody acts on. |
|---|---|
| Does | Holds waits, merging ones that are the same thing unless the caller asks for a wait of its own. Once a minute gathers overdue waits, loose ends and dirty host checks, and writes one wake for each owner under an hourly and a daily cap. Flags night wakes, writes one morning digest, holds everything during quiet, writes a regular wake on request, and marks unanswered wakes ignored. Counts outcomes for each reason. |
| Knows | Waits, wakes, the quiet time and the caps. It uses no model. It must not talk to anybody: a wake is a line for the agent, and chasing a person stays off until it is turned on. |
| Talks to | The store for waits and wakes. The tape for the agent's replies and for its own lines. Host checks, which it runs. Instinct and the specialists give it waits. The core listens for wakes, pastes them and returns the agent's answer. |
| Fails | With the tape unreadable it skips loose ends for that pass. A check that hangs or crashes costs only itself. With no room under a cap nothing is written and the items come up again. Undelivered wakes survive a restart, and go stale after half a day. |

Detail in [spec/pulse.md](spec/pulse.md). The command's `report` prints the
switch-off report. The pulse's timers for checks and the tape
are (minimally tested).

### The Discord channel (optional)

| Goal | Let people talk to the agent on Discord, in the rooms and direct messages the operator allows, through one bot account. |
|---|---|
| Does | Hears messages and edits that pass its allowlist, judges whether each is addressed to the agent, downloads attachments, and sends replies, edits, reactions and files. Adds what a Discord room has: pins, threads, a channel map, a private form for a secret, the operator's slash commands, a status line, and a watchdog for a gateway that has gone deaf. |
| Knows | The bot token, the access rules, the last few thousand message texts, who it was just talking to in each channel, and a day of downloaded files. It must not know about memory, the session or the conscience, and it never shows the allowlist's ids to the session. |
| Talks to | Discord's gateway and REST interface. The core, which takes its inbound messages, calls it to send, and wraps the tools that speak. The tool bus, which offers its tools under the channel's name. |
| Fails | No token or no gateway stops the start. A broken access file keeps the last good rules, or hears only the operator if there never were any. A core that will not take a message loses that message after ten seconds. A gateway that stays open and delivers nothing is reconnected by the watchdog. |

Detail in [spec/discord.md](spec/discord.md).

### The Signal channel (optional)

| Goal | Let people on an allowlist talk to the agent on Signal, by direct message and in groups, through a number of the agent's own. |
|---|---|
| Does | Receives from a separate Signal daemon, drops everything from outside the allowlist, and sends replies, edits, reactions, files and stickers through the daemon. Learns the second id of each allowed person and of itself, checks a group still holds an allowed person before writing to it, and can take a secret from anyone on the allowlist as their next direct message. |
| Knows | The allowlist, the learned ids, the groups it has seen, the last fifty messages of each chat, who wrote the last thousand, and a day of received files. It must not know about memory, the session or the conscience. It holds no Signal keys. Those stay in the daemon. |
| Talks to | The Signal daemon and its wrapper, over a websocket, REST and a line-based socket for sticker calls. The core and the tool bus, as any channel does. |
| Fails | A daemon that is down at start is logged and retried, and messages wait at Signal meanwhile. A dead websocket is found by ping and reopened with a growing wait. A group whose members cannot be listed is not written to. A file that cannot be fetched is passed by link. |

Detail in [spec/signal.md](spec/signal.md). The receive loop and the group,
sticker-send, reaction and typing calls are (minimally tested).

### The door (optional)

| Goal | Let other programs on the same machine put a message in front of the agent without pasting into the session themselves. |
|---|---|
| Does | Serves one loopback HTTP request that takes a source, a sender and a text, cleans them, and hands the result to the core as a message. Posts the agent's reply to the address the configuration gives for that source. Limits how fast messages come in. |
| Knows | One shared token, the reply address for each source, and who sent the last message on each chat. It must not know any phone number, provider or secret of a client, and it trusts nothing in a request. |
| Talks to | Local client programs, over HTTP on loopback in both directions with the same token. The core, as any channel does. It has no tools. |
| Fails | No token, a short token, a reply address that is not on loopback or a taken port stops the start. A core that does not take a message in five seconds gets the client a retry answer. A source with no reply address is one-way, and the agent is told so. |

Detail in [spec/door.md](spec/door.md), which also sketches a text-message
hook as an illustration of a client. The hook is not part of the harness.

### The specialists (optional)

| Goal | Let the primary hand work to expert sessions that keep their own memory, without giving the system a second voice. |
|---|---|
| Does | Keeps a roster of named specialists, each a further session of the CLI booted from a role record in the store. Starts one when it has work and stops it when idle, gives it tasks and lets the primary withdraw them, carries its words to the primary as messages on a channel of its own, wakes it regularly while work is open, and holds every specialist back when the shared login nears its usage limit. |
| Knows | The roster, whether each specialist was running, and each one's tasks, paste queue, holds, history and session state. It must not know rooms, people or other channels, and a specialist must have no tool that sends to a chat. |
| Talks to | The core through the host surface only: it hands the core inbound messages, pastes single lines into the primary, takes owned wakes and wake answers from the core, and asks for boots, reviews, waits and record writes. It tells the core which record is a caller's role record and what a specialist's own status is. The session driver, one session for each running specialist. The tool bus, which carries the seven tools it gives the primary and the two it gives specialists. |
| Fails | A store error is never read as "nothing to do": starts are retried and idle stops wait. A paste that cannot land is rolled back, kept queued or given up with a line to the primary. A specialist whose CLI keeps exiting, whose login is dead or whose boot cannot be pasted is stopped and the primary is told. For a dead login the primary is told to tell the operator. Without a store, specialists run with no memory and cannot be given tasks. |

Detail in [spec/specialists.md](spec/specialists.md).

### The host surface

| Goal | Give a module that runs sessions of its own what only the core has, without moving the core's session state into the module. |
|---|---|
| Does | Hands over the launch facts of the primary, a boot block for a scoped set of records, the unasked search, the conscience with no chat, the pulse's waits and wakes with a way to take wakes by owner, plain writes and reads of records, one line to the operator and one line into the primary. |
| Knows | Nothing of its own. Every capability reads the core at the moment it is used. |
| Talks to | The module that asked for it, today the specialists. Behind it, the store, recall, the conscience, the pulse, the session driver and the operator's chat. |
| Fails | With no store the memory capabilities answer empty or with an error, as each one states. A wake the module refuses is marked delivered with a warning so it does not block the rest. A line to the primary that cannot be pasted returns the error to the module. |

Detail in [spec/host.md](spec/host.md).

### Host checks (optional)

| Goal | Let the agent hear about faults on the machine it runs on: a failed service, a backup that stopped arriving, anything a script of the operator's can test. |
|---|---|
| Does | Builds one check from each configured table: failed service units and timers, the age of the newest file matching a pattern, or the exit code of a program. Each run returns clean or dirty with a reason and a state. The pulse runs them and turns a dirty one into a wake. |
| Knows | Its own settings and nothing about the store, the session or chats. The state it returns is what makes a fault the same fault as last time. |
| Talks to | The pulse, which runs each check under a deadline and files the wake. The machine: the service manager, the filesystem, the operator's programs. |
| Fails | A check that cannot look is dirty with the state `broken`, never clean. A check interrupted by the harness stopping is not dirty. A table that cannot be built stops the start. A hung filesystem or program costs one deadline and never blocks the pulse. |

Detail in [spec/checks.md](spec/checks.md).

## Flows

### Starting up

```mermaid
sequenceDiagram
    participant Cmd as The command
    participant Core as The core
    participant Bus as The tool bus
    participant Drv as The session driver
    participant CLI as The agent CLI
    participant Rec as Recall
    participant Ch as Channels

    Cmd->>Cmd: read the configuration, stop on any fault
    Cmd->>Cmd: build the host checks, then open the embedder, the judge, the writer and the store
    Cmd->>Core: start
    Core->>Bus: bind the socket, stop if another harness answers
    Core->>Drv: start the session
    Drv->>CLI: attach to a running session, or launch and continue the last conversation
    CLI->>Bus: the bridge lists the tools
    Core->>Rec: read the boot pack
    Rec-->>Core: records under the budget, or an error
    Core->>Drv: paste the boot block, or the line that says memory is unreadable
    Core->>Core: start wake delivery, the auto-clear clock and the typing watcher
    Core->>Ch: start every enabled channel
    Core->>Core: start the message loop
```

The clocks (instinct, the consolidator and the pulse) start with the store
and run for as long as the process does. Each step's detail is in
[the core](spec/message-path.md#starting-up),
[the session driver](spec/session.md#start) and
[the command](spec/command-line.md).

### A message in and a reply out

```mermaid
sequenceDiagram
    participant P as Person
    participant Ch as Channel
    participant Core as The core
    participant Rec as Recall
    participant J as The judge
    participant Drv as The session driver
    participant A as The agent
    participant Con as The conscience

    P->>Ch: message
    Ch->>Ch: policy: allowed, addressed, operator
    Ch->>Core: accepted message with its marks
    Core->>Core: operator command? run it and stop
    Core->>Rec: embed, open the tape turn, unasked search
    Rec->>J: which of these candidates bear on the message?
    J-->>Rec: a probability for each, or no answer
    Rec-->>Core: at most three records, or none
    Core->>Drv: paste header, text and relevant block
    Drv->>A: the paste, checked as submitted
    Core->>Core: open the turn, arm the nudge, plan typing
    A->>Core: reply tool, with the chat id from the header
    Core->>Con: review the draft against rules, voice and the store
    Con->>J: rules and voice in one call, claims alongside
    Con-->>Core: clear, check, stop or unchecked
    alt stop
        Core-->>A: refused, with the objections
    else any other verdict
        Core->>Ch: send
        Ch->>P: the reply, split to the platform's limit
        Core->>Core: record the send on the tape, close the turn, typing down
        Core-->>A: sent, with any note from the review
    end
```

Every memory step has a budget. A step that fails or runs out is skipped and
the message or the reply still goes. A reply that nothing read for meaning
says so in the tool's answer. A turn needs no word to close: when the agent
goes idle having said nothing, the open turns close quietly. The steps are in
[the core](spec/message-path.md#an-inbound-message), the search in
[recall](spec/recall.md) and the review in
[the conscience](spec/conscience.md).

### A wake

```mermaid
sequenceDiagram
    participant Src as Waits, loose ends, host checks
    participant Pul as The pulse
    participant Core as The core
    participant Drv as The session driver
    participant A as The agent

    Src->>Pul: something is due
    Pul->>Pul: once a minute: caps, night, quiet, one wake for each owner
    Pul->>Core: a wake
    alt the wake has an owner
        Core->>Core: hand it to the module that owns it, such as the specialists
    else the primary's
        Core->>Drv: paste the heartbeat line, retried until it lands
        Core->>Pul: mark delivered, after the paste
        A->>Core: wake_done, with what it did
        Core->>Pul: record the outcome
    end
```

A wake unanswered after two hours counts as ignored, and the pulse keeps the
count for each reason. See [the pulse](spec/pulse.md) and
[wake delivery](spec/message-path.md#wakes).

### Recovery that crosses parts

| What goes wrong | What happens | Parts |
|---|---|---|
| The agent process exits | The driver starts it again after a growing wait and reports the exit, then a restarted event once the new process is up. The core tells the operator of the exit and pastes the boot block on the restarted event, one boot for each restart. | [The session driver](spec/session.md#exit-and-respawn), [the core](spec/message-path.md#boot-delivery) |
| The harness restarts | The session is still running, or is continued from its transcript. The core pastes a fresh boot block. The line that follows it lists wakes that never arrived, waits now overdue and proposals made meanwhile. | [The core](spec/message-path.md#starting-up), [recall](spec/recall.md) |
| The context window fills | The core warns the agent to write down what is in flight as one hand-off note, waits for an answer and two quiet minutes, clears the window and pastes the boot block again. With auto-clear off, or its line above where the CLI compacts, the CLI compacts the window itself and nothing is pasted. | [The core](spec/message-path.md#auto-clear) |
| The session stops making progress | The driver declines a dialog it knows and reports it. Anything else is reported as a stall and the operator is told. No key is pressed blind. | [The session driver](spec/session.md#the-stall-watchdog) |
| The login dies | The driver reports it. Login and model health runs the CLI's login, sends the operator the link, takes the code through a channel's private form, and files the new credential. The driver refuses pastes while the login runs: a message that arrives then is marked with the cross after its retries, and a wake keeps retrying until the login ends. | [Login and model health](spec/login-and-model-health.md#the-re-login), [channels](spec/channels.md) |
| The model hits a usage limit | Login and model health swaps to the next model family, confirms it with a probe, shows the state as presence, and goes back at the reset. Specialists are held while the account is near its limit. | [Login and model health](spec/login-and-model-health.md#usage-limits), [the specialists](spec/specialists.md) |
| The judge or the writer stops answering | Every caller takes its fallback: the distance floor for recall, `unchecked` for the conscience, nothing filed by instinct. The roles watch tells the operator once, and once more when the role is back. | [The judge and the writer](spec/judge-and-writer.md#the-roles-watch) |
| The store cannot be read at boot | The core pastes a line saying the agent is running with no memory and must say so before answering anything. | [The core](spec/message-path.md#boot-delivery), [recall](spec/recall.md) |
| An answer is blocked by the provider's content filter | The core, not the session, says so in the chat with one word and closes the turn quietly. Nothing is cleared. | [The core](spec/message-path.md#what-the-session-driver-reports) |

## Interfaces

Every way in and out, with each tool's arguments and each format, is in
[spec/interfaces.md](spec/interfaces.md).

| Interface | Who can reach it | How access is checked | Format |
|---|---|---|---|
| [The command's subcommands](spec/interfaces.md#commands) `run`, `doctor`, `status`, `import`, `report`, `replay`, `login` and `version`, and the [environment variables](spec/configuration.md#environment-variables) | Anyone who can run programs as the harness's user | The operating system's permissions on the configuration, the state directory and the secret files | Free |
| [A printout of the pulse's report and the consolidator's results](spec/interfaces.md#report-and-results-printout), the `report` subcommand | The operator, through the command | As the command's other subcommands | Free |
| [The `statusline` and `mcp` subcommands](spec/interfaces.md#subcommands-and-flags) | The CLI, which starts them | None for the first. The tool bus socket's permissions for the second | Fixed, owned by the CLI for the statusline input and by the Model Context Protocol for the bridge |
| [The console and the log](spec/interfaces.md#the-console-and-the-log) | Whoever is at the terminal the command runs on | None. That person is the operator | Free |
| [The tool server `harness`](spec/interfaces.md#tools-the-agent-has) | The agent in a session whose CLI started the bridge | The caller's identity and each tool's scope. The identity is not verified | Fixed, owned by the Model Context Protocol, for the framing. Tool names, arguments and answers are free |
| [The core's tools](spec/interfaces.md#the-cores-tools): `reply`, `skip`, `edit`, `react`, `history`, `conscience`, `status`, `request_secret` | The primary. `conscience` and `status` also every specialist | Tool bus scope | Free |
| [Memory's tools](spec/interfaces.md#memorys-tools): `recall`, `remember`, `open`, `revive`, `wake_done`, and the three proposal tools `proposals`, `accept_proposal` and `drop_proposal` | The primary and every specialist. The proposal tools the primary only. All need a store | Tool bus scope | Free |
| [The Discord channel's tools](spec/interfaces.md#the-discord-channels-tools) | The primary, when the channel is on | Tool bus scope, then the channel's access rules for the chat named | Free |
| [The Signal channel's tools](spec/interfaces.md#the-signal-channels-tools) | The primary, when the channel is on | Tool bus scope, then the allowlist and the group check | Free |
| [The specialists' tools for the primary](spec/interfaces.md#the-specialists-tools-for-the-primary): `specialists_add`, `specialists_task`, `specialists_cancel`, `specialists_retire`, `specialists_list`, `specialists_clear` and `specialists_hold`, and [the `specialists` channel](spec/interfaces.md#the-specialists-channel) | The primary | Tool bus scope. A chat must name a specialist on the roster | Free |
| [The specialists' tools for a specialist](spec/interfaces.md#the-specialists-tools-for-a-specialist): `specialists_tell`, `specialists_wait` | A running specialist | Tool bus scope, then a second check that the caller is on the roster and running | Free |
| [Operator commands in chat](spec/interfaces.md#operator-commands-in-chat), typed or as Discord slash commands | Anyone can type one. Only the operator's are run | The channel's operator mark on the message. A Discord slash command also needs a room on the allowed list | Free for the harness's own. Fixed, owned by the CLI, for slash lines, and by Discord for its interaction format |
| [The tool bus socket](spec/interfaces.md#the-tool-bus-socket) | Any process running as the same user | The socket file's mode, owner only | Free |
| [The door](spec/interfaces.md#the-door), `POST /inject`, and its reply post | Programs on the same machine | A loopback address, the shared token, then a rate limit | Fixed, owned by this project. Client programs are written against it |
| [The CLI](spec/interfaces.md#the-cli): its launch line and environment, its screen, its slash commands, and what is pasted into a session | The session driver, the core and the specialists | The operating system user | Fixed, owned by the CLI. The pasted text is free, with its wording under exact text |
| [The terminal multiplexer](spec/interfaces.md#the-terminal-multiplexer) | The session driver. The operator can attach | The operating system user | Fixed, owned by tmux |
| [Chat services](spec/interfaces.md#chat-services): the Discord gateway and REST API, the Signal daemon, and messages in from both | The channels, outbound. Inbound, anyone who can post where the bot is or who knows the number | The bot token outbound. The channel's access rules or allowlist inbound, for every member of a Discord group direct message | Fixed, owned by Discord, and by `signal-cli-rest-api` and `signal-cli` |
| [Judge and writer providers](spec/interfaces.md#judge-and-writer-providers) | The judge and the writer, outbound | A key or token from a file named in the configuration | Fixed, owned by each provider |
| [The embeddings endpoint](spec/interfaces.md#the-embeddings-endpoint) and [the model download](spec/interfaces.md#the-model-download) | The embedder, outbound | A bearer key or token, when set | Fixed, owned by OpenAI's embeddings API and by Hugging Face |
| [Host check programs](spec/interfaces.md#host-check-programs): `systemctl` and a `command` check's program | The pulse, through a check | The harness's user. Never through a shell | Fixed, owned by systemd, and by this project for the operator's scripts |
| [The configuration file and credential files](spec/interfaces.md#the-configuration-file-and-credential-files) | The operator writes them | File permissions. Never sent as an attachment | Free |
| [The store file and the import file](spec/interfaces.md#the-store-file-and-the-import-file) | Any program that can read the file. Whoever runs `import` | File permissions | Fixed, owned by existing store files and existing exports |
| Files the operator edits: [the Discord access file](spec/interfaces.md#the-discord-access-file), [the seed rules file](spec/interfaces.md#the-seed-rules-file) and [the voice file](spec/interfaces.md#the-voice-file) | The operator | File permissions | Free |
| [The CLI's files](spec/interfaces.md#the-clis-files): two settings files, the transcript, the credential file and the instructions file | The session driver and the CLI | File permissions | Fixed, owned by the CLI |
| [Other files](spec/interfaces.md#files): the state directory, the secrets directory, the boot file, the embedding model's files, received and sent files | The harness and the agent | Owner only. The upload check on every file sent | Free, except the model's files, which are fixed by the model's publisher |
| [Contracts inside the process](spec/interfaces.md#contracts-inside-the-process): channel, session, host surface, check, memory operations, wakes and waits | Parts built into the program | In process | Free |

## Data

Everything stored, and the store file's fixed schema, is in
[spec/data.md](spec/data.md).

| What | Shape | Kept for | Survives a restart |
|---|---|---|---|
| [Records](spec/data.md#in-the-store), with their full-text and vector indexes | One row each in the store file: id, kind, title, body, source, dates, superseded-by, meta, branch, parent. One 384-number vector for each embedded record | For ever. Superseded records stay | Yes |
| [What parts write as records](spec/data.md#record-meta): seeded rules, instinct's notes, merges, folds, role records | Ordinary records with marks in their meta and ids of a fixed form | For ever. Hidden ones until revived | Yes |
| [Proposals](spec/data.md#proposals) | What instinct suggests writing, with its state and decision | For ever, decided or not | Yes |
| [Waits and wakes](spec/data.md#waits-wakes-and-small-facts) | What is waited for, on whom and when. Each reason to wake a session, with its outcome | For ever | Yes |
| [Small facts](spec/data.md#small-facts) | One value for each key: the end of the quiet window, and the marks and last results other parts keep | Until overwritten or cleared | Yes |
| [The tape](spec/data.md#the-tape-and-the-re-offer-memory) | One row for each line: turn, time, writer, kind, fields | For ever. Nothing prunes it | Yes |
| [Re-offer memory](spec/data.md#the-tape-and-the-re-offer-memory) | For each chat, or each caller whose searches name no chat, its count of unasked searches and what it was offered | The 256 most recently touched chats | Yes |
| [The tool bus socket and its lock](spec/data.md#files-in-the-state-directory) | A Unix socket and an empty lock file, owner only | The socket while the core runs. The lock for good | The lock only |
| [The session's kept files](spec/data.md#files-in-the-state-directory): the session file, the operator's kept choices, the filed credential, the fallback record | Small files in the state directory, each replaced whole | Until replaced or no longer true | Yes |
| [Channel files](spec/data.md#files-in-the-state-directory): Discord attachments, Signal received files, the Signal groups file and identity file | Files in each channel's own directory | Discord attachments and Signal received files a day. The rest until changed | Yes |
| [The specialists' files](spec/data.md#files-in-the-state-directory): the saved roster and tasks, a history for each specialist, each session's state | One file for the roster, whether each specialist was running, and the tasks. The last 200 messages for each history | Until changed. A task until it is done, withdrawn or its specialist retired | Yes |
| [The boot file and the operator's secrets](spec/data.md#kept-elsewhere) | The part of the boot that did not fit the paste. One file for each secret | The boot file until the next boot. A secret until replaced | Yes |
| [The embedding model's files](spec/data.md#the-model-cache) | The model's published files in the model cache | Until removed by hand | Yes |
| [The CLI's own data and the running sessions](spec/data.md#kept-elsewhere) | The CLI's settings keys, conversation and credential. The CLI processes themselves | The CLI's own keeping. A session until stopped | Yes. Sessions are left running when the harness stops, where the setup allows. A specialist's with work is adopted at the next start |
| [The core's turns and sends](spec/data.md#the-core) | For each chat: the open turn, the left turn, recent sends and lines, the typing indicator and plan. The last wake and the auto-clear state | Seconds to 7 days, by entry | No |
| [The session driver's clocks and model health](spec/data.md#the-session-driver-and-model-health) | When the session last pasted, answered and wrote. The last model that answered, the login state and every holdoff | The life of the process | No. The model, the rate limits and the context size are read again from the session file |
| [Memory's working state](spec/data.md#memory-the-conscience-instinct-the-consolidator-and-the-pulse) | The tape queue, the rules cache, pass clocks, check results, listeners' queues, the roles watch's counts | Milliseconds to the life of the process | No. Stored clocks and undelivered wakes rebuild it |
| [Channel state in memory](spec/data.md#the-discord-channel): Discord, [Signal](spec/data.md#the-signal-channel) and [the door](spec/data.md#the-door) | Message texts, follow-up windows, open secret requests, chat history, display names, the door's senders | Minutes, or a fixed number of entries | No |
| [The specialists' state in memory](spec/data.md#the-specialists) | Paste and wake queues, open turns, holds, pending and ignored wakes, clocks | Until landed, lifted or stopped | No. The pulse hands undelivered wakes over again |
| [The store's fixed schema](spec/data.md#the-store-file) and [other fixed formats](spec/data.md#other-fixed-formats) | SQLite tables, indexes and triggers, the vector index, time shapes and fixed values, word for word | For as long as existing files must open | Yes |

## Configuration

Every setting, with its default and what it changes, is in
[spec/configuration.md](spec/configuration.md). The configuration is one
file. A setting a part depends on is named in that part by its section and
key.

## Knowledge

The lessons and choices, each with its context, reason and cost, are in
[spec/knowledge.md](spec/knowledge.md).

## Pitfalls

What is likely to go wrong in a rebuild, starting with what this project
hit, is in [spec/pitfalls.md](spec/pitfalls.md).

## Exact text

Every prompt, question, pasted line and matched pattern is in
[spec/exact-text.md](spec/exact-text.md), with the agent's brief in
[spec/agent-brief.md](spec/agent-brief.md) and the specialist's in
[spec/specialist-brief.md](spec/specialist-brief.md).

## Measurements

The results that shaped the design are in
[spec/measurements.md](spec/measurements.md).

## Working setups

Four setups. The first two have run a real agent, the third is planned and
the fourth is for development. Every one needs the same things:

| Need | Why |
|---|---|
| The command, built as one program | It holds the core, the memory and every module |
| A terminal multiplexer (tmux) | [The session driver](spec/session.md) runs the CLI in it |
| The CLI, on the search path of the user the harness runs as | It is the agent |
| A login for the agent's account, a standby token, or a gateway and its key | The CLI needs one of the three |
| A working directory for the agent, holding its instructions file | The file tells the agent what the harness pastes and which tools it has |
| A configuration file, and a file for each secret it names | One file, with secrets by path |
| Network access at first start | The in-process embedder fetches its model once, about 133 MB |
| git, a certificate bundle and a process lister | The CLI and its tools expect them |
| A judge and a writer credential, optional for a first start | The memory needs both to do most of its work |

### A container (Docker Compose)

- One image built in two stages: a slim Debian with the multiplexer, git,
  certificates, a process lister, the CLI and the compiled command. The
  harness runs as an unprivileged user with its own home.
- One service. A second file adds the Signal daemon as a second service,
  with a folder both can read for sticker packs.
- Mounts: the configuration read-only, a directory of the operator's
  secrets read-only, a volume for the CLI's own state, which holds its login
  and transcripts, and a volume for data. The image links three of the
  harness's default directories into the data volume: the state directory,
  the model cache, and the directory `request_secret` writes handed-over
  secrets to. So the operator's kept model choice, the filed credential, the
  fallback record, each module's state, the embedding model and every
  handed-over secret survive a rebuild. The read-only mount cannot take
  what the harness writes, which is why handed-over secrets have a
  directory of their own. A path the configuration sets still wins. A data
  volume made before the image had these links lacks the three directories,
  so the entry script makes them, and only warns when it cannot: `run` is
  what refuses a directory it cannot write.
- Relative paths resolve beside the configuration file, and that mount is
  read-only. An entry script copies the configuration into the data volume
  at every start and runs the harness from the copy.
- Host networking, with the harness binding only loopback addresses. An
  init process, 30 s to stop, and restart unless stopped. A healthcheck runs
  `doctor` every 5 minutes, offline and with the model load skipped.
- Login is one interactive step before the first start. The entry script
  passes every word to the command, so it is the command's own `login`,
  with its `-save` and `-restore` forms, and the credential is filed in the
  data volume as soon as the CLI exits. Stopping the
  container ends the agent process, and the next start continues the
  conversation from the transcripts in the CLI's state volume.

### A system container (Proxmox LXC) with a service unit

- One unprivileged Debian container with nesting turned on, which the CLI's
  sandbox wants. 4 cores and 16 GB of memory were used.
- A secrets directory on the host, mounted into the agent's home. Secret
  files are put there from the host and never typed inside the container.
- Installed inside: the multiplexer, git, certificates, the SQLite command
  line tool, a process lister and a UTF-8 locale. The CLI is installed for
  the harness user, and the command is copied in as a single file.
- One user, with directories for the configuration, the data, the state and
  the agent's working directory. The configuration names each of them, and
  raises `[memory] embed_budget` because the processor has no AVX2.
- A systemd unit runs `run` as that user once `doctor` passes. It restarts
  on failure after 5 s and is given 30 s to stop. Stopping it ends the
  multiplexer session too, and the next start continues the conversation
  from the CLI's transcript.
- The operator attaches to the multiplexer session to see the agent and
  runs `status` to see the core. The console channel has nothing to read
  from under a service unit, so at least one channel module is enabled.

### A plain Debian machine (planned)

The system container's steps without the container: the same packages, user,
configuration and service unit.

### A development machine

- macOS on Apple silicon, or any Linux, with the toolchain that builds the
  command. The in-process embedder embeds a short message in about 10 ms.
- The multiplexer and the CLI are needed only for a real session. With
  `[session] driver` set to `none` the harness runs with no agent and logs
  each paste, which is enough to try a channel. The console channel is the
  way in.

Nothing else in this specification depends on any of these setups.

---

<sub><em>Written to the
[specification as source template](https://github.com/Jheesbrough/specification-as-source-template).</em></sub>
