# Knowledge

Part of the [harness specification](../SPEC.md#knowledge).

Each entry is a lesson or a choice, with what it cost. Entries that were
replaced are kept and say what replaced them. "The earlier system" is the
one this design was ported from, which ran on real traffic for months.

## The whole system

### One session reasons in sentences, and one voice reaches a person

| Context | The first rule was one agent: one session that reasons in sentences, with no coordinator and no agents managing agents. Handing work to expert sessions breaks that rule as written. |
|---|---|
| Choice | The session is the only thing that reasons in sentences. Everything around it is a fixed step on the message path or a job on a clock. When [the specialists](specialists.md) were added, the rule became one voice. Every path to a person runs through the primary and its conscience. A specialist is a session the primary delegates to, and it has no tool that reaches a chat. |
| Why | A person should hear one agent. Other products put the sub-agents' coordination in the person's own thread. Here it stays behind the primary, where the primary and the operator can read it in each specialist's history. |
| Cost | With specialists on, the primary is a coordinator as well as a voice. It starts, briefs, watches and retires them, and that work takes room in its window. |

### The memory steps belong to the core

| Context | A channel module is the easiest place to take a shortcut: answer from the bridge, skip the search, send without a review. |
|---|---|
| Choice | Booting from the store, offering what is relevant before a reply is drafted, reviewing the draft and waking the agent when something is owed are steps in [the core](message-path.md). A channel does not know memory exists. It cannot skip, reorder or replace a step. |
| Why | Memory is the point of the system. A step that a module can skip is a step some module will skip. |
| Cost | A channel cannot do anything with memory on its own account, and every channel pays for every step. |

### One process, with the store inside it

| Context | The earlier system ran a chat program and a memory service side by side. Every inbound message and every reply crossed between them over HTTP, each call waiting on the last. |
|---|---|
| Choice | One program holds the core, the memory and every enabled module. [The store](store.md) is opened in that process. The default build needs no native libraries. A second process is used only for something that is truly someone else's program, such as the Signal daemon. |
| Why | It takes a hop out of every message and every reply. It also takes away a service to deploy, watch and keep in step. An install is one file and one configuration. |
| Cost | A fault in any module is a fault in the whole. Nothing restarts on its own except the session, which lives outside the process. See [a harness restart keeps the conversation](#a-harness-restart-keeps-the-conversation). |

### No network interface on the store

| Context | The earlier memory service had an HTTP interface, and scripts outside it used that. |
|---|---|
| Choice | Dropped. The agent reaches the store through [the tool bus](tool-bus.md). Anything outside the process reads the store's file. |
| Why | An interface on a port is one more thing to authenticate and one more way for a record to leave the machine. The agent's tools already cover reading and writing. |
| Cost | Outside tools have to read the file's format directly. Scripts that used the old interface had to be rewritten or dropped. |

### Nothing is on by default

| Context | A published harness is installed by people who use none of the chat platforms it was first run on. |
|---|---|
| Choice | A fresh install has no chat bridge. The core talks to the operator on [the console channel](channels.md#the-console-channel). A channel or module runs only when the configuration names it and turns it on. A module that is named and cannot be started stops the start. |
| Why | A bridge that is on without being asked for is a login waiting for a token and a way in that nobody chose. A named module that quietly did not start is found much later. |
| Cost | A first run does little until the configuration is edited. Under a service manager the console has nothing to read from, so at least one channel has to be enabled there. |

### Fail open on memory, fail loud on boot

| Context | Memory steps sit in front of every message and every reply. Each relies on a model, an index or an outside service that can be slow or down. |
|---|---|
| Choice | A step that cannot answer in its time lets the message through unchanged. Boot is the one exception. When the store cannot be read at boot, the session is told so before anything else. |
| Why | A person waiting for an answer should not wait on memory. An agent with no memory that does not know it is the worst failure the system has, so that one is said out loud. |
| Cost | When a step fails open the reply is duller or unreviewed. Only [the tape](tape.md) and the tool's own answer say so. |

### Every step has a clock

| Context | The slow parts of the earlier system were round trips in front of delivery, each allowed to take as long as it took. |
|---|---|
| Choice | Each step on the message path has a time budget, runs under that deadline and records what it spent. The budgets are settings. Background jobs put a deadline on each batch and each call. See [steps and their clocks](message-path.md#steps-and-their-clocks). |
| Why | A step that is bounded and measured can be tuned. An unbounded one can only be hoped about. |
| Cost | Every callee has to honour the deadline it is given. A budget limits the waiting, and work that ignores cancellation still runs long. |

### Two small outside models, and `none` is an outage

| Context | The store and the embedder only find candidates. Something has to say which of forty nearby records, usually none, is worth the agent's attention. Something has to file what the agent learnt, because the agent does not stop to do it. The first plan called running without either "a working configuration, only a duller one". The first configuration written for a real machine left both off, and nothing said so. |
|---|---|
| Choice | [The judge](judge-and-writer.md) answers typed yes or no and score questions. [The writer](judge-and-writer.md#the-writer) files what the judge let through. Both are chosen by name and both can be `none`. Every caller has a branch for no answer. `none` is described as what an outage looks like and never as a way to run. [The command](command-line.md#doctor) warns for each role that is `none` and names the jobs that turns off, in `doctor` and at every start of `run`. Neither warning is a failure. |
| Why | Counting what the two roles did over eleven weeks changed the wording. See [Measurements](measurements.md#the-judge-against-the-distance-floor). Without the judge nothing reads the candidates before the agent does. A machine nobody ran `doctor` on would otherwise run for weeks with half its memory off. A credential for an outside model is the operator's to give, and the console still works without one. |
| Cost | Two outside services and two credentials for a full install. Two warning lines on a deliberately minimal one. A judge that is down for a minute costs a minute of duller answers. |

### The CLI is driven through a terminal multiplexer

| Context | The agent has to be one long-running conversation on a subscription login, with the CLI's own tools, permissions and context handling. |
|---|---|
| Choice | Run the interactive CLI inside a terminal multiplexer and work it as a person would: paste, press Enter, read the screen. All of that stays behind [the session contract](session.md#the-session-contract), so the core never sees a terminal. |
| Why | It is what was known to work, and the operator can attach to the same terminal and see exactly what the agent sees. The alternative is a driver built on the vendor's agent SDK, with no terminal. It was not built. Whether a harness may drive a subscription login that way is a question for the vendor's terms, to be checked before building one. |
| Cost | The driver depends on the look of someone else's screen. Every pattern it matches can break with a CLI release, and a dialog nobody has seen before parks the session until a person looks. |

### The trust boundary is the operating-system user

| Context | Every session reaches its tools over one local socket. A caller's identity is a header its tool bridge sends, set from the session's environment. Anything running as the same user can open the socket and leave the header out or forge it. |
|---|---|
| Choice | Stated as a limit. Nothing verifies who is calling. [Scopes](tool-bus.md#who-is-calling-and-scopes) keep an honest specialist from reaching a person by mistake. A specialist that must not be able to reach the operator runs as a different user with a home of its own. See [the specialists' trust boundary](specialists.md#the-trust-boundary). |
| Why | Processes of one user are not isolated from each other on a local socket, and the harness cannot add isolation. Everything that can reach the socket already runs as that user and could do anything the harness can. |
| Cost | On the default setup a specialist that set out to could call the primary's tools. Scopes are no defence against a process on the same account. |

### Alternatives are chosen by name

| Context | Channels, the session driver, the embedder, the judge and the writer each have more than one possible implementation. Some implementations cannot be published. |
|---|---|
| Choice | Each is picked by name in the configuration, from a table that a build fills. A build can add entries of its own without changing the core. |
| Why | Whoever holds a part that cannot ship can still run it on the same core. A new judge provider or chat platform is one new entry. |
| Cost | The contracts between the core and these parts have to stay small and steady, because code outside the project depends on them. |

### The specification has no tests and no CI

| Context | The build this was written from has a test suite. A rebuild in another language will have to write its own. |
|---|---|
| Choice | The specification gives behaviour, numbers and where each number came from. It does not describe a test suite, say how to test, or assume continuous integration. A part with little coverage in the build it was written from is marked `(minimally tested)`. |
| Why | Tests are written against code, and code is not what is being handed over. The decisions worth pinning are stated as behaviour in each part and as worked figures under [what a build should produce](measurements.md#what-a-build-should-produce). |
| Cost | A rebuilder has to design their own checks, and nothing here says which behaviours are easiest to break beyond [Pitfalls](pitfalls.md). |

## The core

See [the core](message-path.md).

### Typing is decided by the core, after the agent has read and thought

| Context | The indicator used to go up for every pasted message before the agent had read it. That included messages it would skip and messages meant for someone else. On one platform an indicator cannot be taken back and shows for about ten seconds. |
|---|---|
| Choice | The core watches the session. A message is read when its paste reaches the model. The agent then thinks for a moment. The indicator goes up only for an addressed message that the judge expects an answer to, and only while the session is still working. The agent is never asked and never told. See [typing](message-path.md#typing) and [will the agent answer](conscience.md#will-the-agent-answer). |
| Why | A missing indicator before a reply costs nothing. A false one is the agent pretending to type at someone it is about to ignore. Replaced: showing the indicator as a step on the inbound path. |
| Cost | One judge call for each addressed message. Short replies often arrive with no indicator at all. |

### One typing mechanism for every channel

| Context | Each bridge kept its own indicator loop with its own renewal and cap, and each got different edge cases wrong. One sent a single show that the platform's apps drop after fifteen seconds. |
|---|---|
| Choice | A channel only shows an indicator once or clears one, and may say how often it lapses. The core renews it, caps it, and takes it down on a reply, a skip, a reaction, a message the channel sent itself, and when the session goes idle. |
| Why | A new bridge gets all of it from one on and off call. Replaced: a typing loop in each channel. |
| Cost | The core must check the session's busy state on a clock while any indicator is up. |

### An indicator comes down when the session goes idle

| Context | A round of work can end without a reply or a skip: a reaction, a change of mind, nothing. The indicator then stayed up until the cap. |
|---|---|
| Choice | While any indicator is up the core reads the session's busy state every two seconds. It lowers an indicator after two idle readings in a row that both began after it went up. |
| Why | One reading without a spinner must not drop the indicator in the middle of work, so one idle reading is not enough. A reading that fails counts as busy, since the cap still bounds it. |
| Cost | The indicator outlives the end of work by two to four seconds. |

### Silence is an answer

| Context | The agent had to call a tool to say it was leaving a message alone. When it forgot, the typing indicator stayed up and the nudge fired for a message it had read and chosen to leave. |
|---|---|
| Choice | When the agent stops writing and the session is idle a few seconds later, every message that was open before then is closed quietly. Nothing is sent, the nudge is dropped, and the agent's last-spoke time is untouched. A later reply in that chat is read as answering the message that was left. The skip tool stays, as an optional way to close a turn early. See [silence closes a turn](message-path.md#silence-closes-a-turn). |
| Why | Nothing is owed for a message the agent read and left. A message queued behind the work that just ended keeps the session busy and so stays open. |
| Cost | A message the agent overlooked and a message it chose to leave look the same. |

### The nudge asks before it pokes

| Context | A flat timer interrupted the agent whenever anything took three minutes, owed or not. |
|---|---|
| Choice | After the wait the core asks [the conscience](conscience.md#is-a-word-owed) whether a word is owed, given what was asked. It pastes the nudge only on a clear yes. No answer from the judge means no nudge. See [the owed-a-word nudge](message-path.md#the-owed-a-word-nudge). |
| Why | One judged question costs a fraction of a penny. A watchdog that fires when its judge is down fires at the worst time. Replaced: a timer alone. |
| Cost | With no judge the nudge never fires. |

### The boot is split between the paste and a file

| Context | A whole boot is around 12,000 tokens. The paste path turns anything large into a placeholder. A boot that arrives as a placeholder or cut short leaves the agent without memory and unaware of it. That is the one failure boot exists to prevent. |
|---|---|
| Choice | Identity and standing rules are pasted inline, whole. Goals, open work, people and the index go to a file in the agent's working directory, and the paste tells the agent to read it first. If the inline half had to be cut to fit, the file carries everything. A file that cannot be written is said in the paste. See [boot delivery](message-path.md#boot-delivery). |
| Why | The part that must not depend on anything arrives by the most direct route. The size at which a paste becomes a placeholder is not known well enough to build on, so the protection is that the file holds a full copy of anything cut. Replaced: pasting the whole block. |
| Cost | The agent has to read a file on its first move, and a boot depends on the working directory being writable. |

### Boots take turns

| Context | Start-up, a boot after an exit, auto-clear and the operator's clear can overlap. Two at once each rewrote the boot file and pasted. The file could be read half-written, or hold one boot's records under the other's inline block. |
|---|---|
| Choice | One lock covers the store read, the file write and the paste. The file lands by rename. A boot with nothing for the file removes the last one. |
| Why | The file and the block the session reads must come from the same boot, and a stale file reads as current. |
| Cost | A boot waits for the one before it, up to its read and paste deadlines. |

### Wakes are heard in the same process

| Context | The earlier system found new wakes by polling once a minute, from inside one chat bridge. A wake waited up to a minute, and none arrived while that bridge's connection was down. |
|---|---|
| Choice | [The pulse](pulse.md) writes a wake and the core hears of it at once, in the same process, and pastes it. |
| Why | A wake should not depend on a chat platform being reachable, and a poll is a delay with no purpose once both sides share a process. |
| Cost | None found. |

### A wake is pasted first and marked second

| Context | The pulse hands a wake over once. A wake whose paste failed was consumed and silent until a restart. A wake whose mark failed was pasted again after every restart. |
|---|---|
| Choice | The paste is retried in place until it lands, then the mark is retried until it lands. Later wakes wait behind. The mark comes after the paste. See [wakes](message-path.md#wakes). |
| Why | A crash between the two pastes the wake again, which is the better side to err on. A wake never pasted is a wait nobody hears about. |
| Cost | A session that cannot be pasted into holds every later wake. A crash at the wrong moment shows the agent one wake twice. |

### The last wake is what a reply answers

| Context | A digest was judged against whatever someone had last said in the chat, and was held three times. Separately, the usual answer to a wake is to mark it done with no word to any chat. After that, every later reply was judged against a wake already dealt with. |
|---|---|
| Choice | With no turn open, the conscience is told the most recent wake is what is being answered. Marking the wake done clears it. The wake is recorded before its paste, so an answer that arrives first still finds it. |
| Why | The conscience needs to know what a message is in answer to, and a wake is a question like any other. |
| Cost | Until the wake is marked done, a reply in any chat with no open turn is read as answering it. |

### A message to no chat is reviewed as words alone

| Context | A tool that messages a person names no chat, because the chat exists only after the send. Judged against "no chat", such a message was marked as answering whatever wake was pasted last. |
|---|---|
| Choice | With no chat named, the conscience gets the text and nothing else, and no turn is closed. |
| Why | There is no turn, no silence and no wake the core can honestly say the words answer. |
| Cost | The conversation rules that need context do not apply to such a message. |

### Everything that speaks goes through the conscience and closes the turn

| Context | A picture answered a message and the nudge still fired for it, because only the reply tool closed a turn. Captions on uploads were read by nothing. |
|---|---|
| Choice | A channel marks its tools that put words or media in front of a person and names the argument that holds the words. The core wraps them: review, resend check, close the turn. Edits are reviewed. A reaction closes the turn. See [tools that speak](message-path.md#tools-that-speak). |
| Why | An upload or a sticker is an answer. Every word that leaves is read first, whichever tool carries it. |
| Cost | A channel author has to remember to mark a new tool. An unmarked one bypasses the review. |

### One reply tool, addressed by chat id

| Context | The earlier system had a reply tool for each bridge. One of them sent to whoever had been heard from last, which is how a reply ended up in the wrong room. |
|---|---|
| Choice | There is one reply tool for every channel. It takes the chat id from the header of the message it answers, and the id says which channel and which chat. |
| Why | Where a reply goes is then stated by the agent each time and cannot drift with arrival order. One tool also means one place for the review. |
| Cost | The agent has to copy the id from the header. An id that names no channel fails the call, and nothing is guessed. |

### A chat remembers its last few sends

| Context | A tool call can time out on the way back and be retried, and the same reply went twice. With one remembered send for each chat, a reply followed by an upload and then the reply retried was sent twice, because the upload had pushed the reply out. |
|---|---|
| Choice | Each chat keeps its last eight sends for ten seconds. A call with the same content that would answer the same message is a retry. It is answered with what the first run said, verdict note included. The same words to a newer message are a second message. See [the resend check](message-path.md#the-resend-check). |
| Why | A round of work puts a handful of things in front of a chat at most. Eight is room for that, and a bound for a chat something is spamming. Replaced: one slot for each chat. |
| Cost | The agent cannot deliberately say the same thing twice to the same message within ten seconds. |

### Answering an earlier message leaves the newer one open

| Context | Two messages arrive in a chat before the agent answers. If a reply that names the first closed the chat's turn, the second would lose its nudge and its place in the review. |
|---|---|
| Choice | A chat has one open turn, for its latest message. Something that answers a named earlier message leaves it open. |
| Why | The newer message has not been answered. |
| Cost | The earlier message's own turn is already gone, so the review of a reply to it is told about the newer message. |

### What a person wrote cannot pass for what the core wrote

| Context | Everything the session reads arrives as pasted text. A group named to look like header fields, or a message containing a line shaped like a system line or a memory block, could be read by the agent as coming from the harness. |
|---|---|
| Choice | Every line the core writes opens with `[` or `<`. Names from outside lose the characters that separate fields and are capped in length. A body line that opens with either character is quoted. Markers the channel wrote, such as a sticker, are added after the quoting. See [what the session is pasted](message-path.md#what-the-session-is-pasted). |
| Why | The agent should read a person's words as said, and never as told to it by the harness. |
| Cost | A message that really does start with a bracket reaches the agent with a quote mark in front. |

### Commands are for the operator, and are answered with a reaction

| Context | A room must not be able to type at the harness. A line of text in answer to every command is the harness talking in a conversation it is not part of. An operator editing an old message into a clear command would clear the window from a line nobody saw sent. |
|---|---|
| Choice | Only the operator's commands run. Someone else's harness command is refused and never pasted. A tick or a cross on the command is the answer where reactions land, with the reason in words on a failure. An edit never runs a command. A room that asks for a mention still passes on a line shaped like a command, and the core drops it if it is not one. See [operator commands](message-path.md#operator-commands). |
| Why | A room reads a tick at a glance. The agent never sees a command meant for the harness. |
| Cost | A cross needs a line of text beside it, and channels without reactions get words for everything. |

### An edit is pasted and nothing else

| Context | An edited message used to travel the whole path as a new message does. It replaced the chat's open turn, was searched, could raise the typing indicator and armed a nudge. |
|---|---|
| Choice | An edit is news about a message the agent already has. It is pasted with what the text was and what it is now. It opens no turn, is not searched, starts no typing and arms no nudge. See [an edited message](message-path.md#an-edited-message). |
| Why | A message still waiting for an answer should go on waiting, with its own nudge. A corrected typing mistake is not a new question. |
| Cost | An edit that changes what is being asked gets no search of its own, and the agent has to notice the change. |

### Auto-clear runs on a clock

| Context | The check for clearing the window ran only when the agent finished writing. It needs two quiet minutes, which is never true at that moment, so it never warned and never cleared. |
|---|---|
| Choice | A check every five seconds, as well as after each written entry. One check at a time. The session is warned once, and cleared only after it has answered the warning and gone quiet again. See [auto-clear](message-path.md#auto-clear). |
| Why | A clear loses only what was not written down, so the agent is given the chance to write it down. Replaced: a check at the end of a turn only. |
| Cost | A window can sit over the line for as long as the session stays busy. |

### The clear line is measured from where the boot left the window

| Context | The line was the setting alone. The warning has the agent write down what is in flight, the boot hands it back, and the agent carries on with it in the boot's own turn. A session whose boot is large ends that turn past its setting, and is warned and cleared again each time the holdoff runs out, each lap a boot of tokens and the work cut into pieces. [Measurements](measurements.md#the-core) has the case that showed it. |
|---|---|
| Choice | The window's size at the first quiet after a boot into an emptied window is its floor, and the line is the setting or half the setting above the floor, whichever is higher. A floor at or past the setting is logged as a warning. See [the floor](message-path.md#the-floor). The defaults did not change. |
| Why | Half is what a plain boot leaves under the defaults, so a window that booted small is cleared where it always was, and one that booted large gets the same room to work in. The floor is read after a clear and not at a start for the primary, because the core cannot tell a start that carried a conversation on from one that began it, and a full window read as a floor would put the line out of reach. The specialists know which start was which and read it at a new conversation too. |
| Cost | A window that booted large is cleared later than the setting says, and the setting alone no longer tells where the line is. |

### The primary's window may be left to the CLI

| Context | The CLI compacts a conversation by itself, below the window size it reports. With the auto-clear line set above that point the CLI compacts first, every time, and the harness's clear and its hand-off note never run. [Measurements](measurements.md#the-core) has where it compacted. |
|---|---|
| Choice | `[memory] autoclear_tokens = 0` is a working setting that leaves the window to the CLI's compaction. It is the setting for an operator who would rather have the CLI's summary than a clear and a hand-off note. Specialists can keep their own auto-clear and hand-off note beside it. The defaults did not change. See [auto-clear and the CLI's own compaction](message-path.md#auto-clear-and-the-clis-own-compaction). |
| Why | A clear keeps only what the agent wrote down. A summary keeps what the CLI judged worth keeping of everything. Alternatives: a line below where the CLI compacts, which needs that point known for each model and room for a turn's growth under it; and pasting the boot again after a compaction from outside, which was considered and not built. |
| Cost | After a compaction no boot is pasted, so the identity, standing rules and pinned records are in the window only as the CLI's summary kept them, until the next restart or clear. No hand-off note is written. The harness learns of a compaction only by the window size dropping. |

### The core says an answer was filtered and leaves the window alone

| Context | When the model's output is blocked by the content filter the session cannot say so, because saying so is an output too. From the room it looked dead until a person noticed. |
|---|---|
| Choice | The core sends the waiting chat one word, once in each burst, and takes the typing indicator down. It closes the chat's open turn quietly each time, as a message left alone is closed. It does not clear the window. See [what the session driver reports](message-path.md#what-the-session-driver-reports). |
| Why | The core is not the session, so it can speak. A nudge pasted into a session that cannot answer helps nobody, so the turn is closed. Clearing throws away what the session holds, and that is the operator's call. One word, because the operator knows what it means and a paragraph each time is noise. |
| Cost | The room gets a word it may not understand, and the session stays blocked until someone acts. |

### The tape write is off the path

| Context | Opening the turn on the tape and searching were two calls in a row in front of every paste. |
|---|---|
| Choice | The message is embedded once. The tape write runs beside the path and is never waited for beyond a moment. The search gets the turn id if it arrived in time. |
| Why | A write must never delay a paste. The turn id matters to the search only for not offering the same record twice. |
| Cost | A search can run without the turn id, and the review may get it late or not at all. |

### A fixed set of send locks

| Context | Tool calls run in parallel, and two replies to one chat could both pass review against the same open turn and both send. |
|---|---|
| Choice | Everything that leaves for a chat takes one of 64 locks, chosen by hashing the chat id. See [locks and ordering](message-path.md#locks-and-ordering). |
| Why | One lock for each chat grows without bound over a long run through many rooms. Two chats sharing a lock wait for each other now and then, and nobody sees it. |
| Cost | A slow send in one chat can briefly hold up an unrelated chat. |

### Budgets were tightened and then put back

| Context | The rebuild began with tighter time budgets for the unasked search and the review than the earlier system used, and a different line for auto-clear. |
|---|---|
| Choice | Replaced by the earlier system's values, which are the defaults of `[memory] relevant_budget`, `[memory] review_budget` and `[memory] autoclear_tokens`. |
| Why | The tighter figures were guesses, and nothing measured asked for them. The earlier values had months of real traffic behind them. A review that runs out of time sends the draft unread, so a budget that is too short costs reviews. |
| Cost | The worst case in front of a paste and in front of a send is longer than the first plan promised. |

## The tool bus

See [the tool bus](tool-bus.md).

### The tools sit behind a bridge

| Context | The CLI spawns its tool servers itself, and a server that is part of the core would die with every restart of the session. |
|---|---|
| Choice | The core holds the tools and serves them on a local socket. The CLI spawns a thin bridge that lists and calls over the socket and holds no state. See [the bridge](tool-bus.md#the-bridge). |
| Why | Either side can restart without the other noticing. A second session, such as a specialist, gets its own tools from the same socket by naming itself. Considered: one tool server for each session, which needs a configuration and a socket for each. |
| Cost | The bridge's tool list is fixed when it starts. A bridge spawned while the core is down fails. |

### A tool is the primary's alone unless it says otherwise

| Context | Specialists share the tool socket with the primary and must not see tools that reach a person. |
|---|---|
| Choice | Each call says who is calling. A tool's scope decides who sees it. The default scope is the primary alone. A call from outside the scope is answered as if the tool did not exist. |
| Why | The default keeps every tool that existed before specialists away from them unless it is named. Saying a tool exists and is forbidden tells the caller what to go looking for. |
| Cost | Scopes keep honest sessions apart and nothing more. See [the trust boundary](#the-trust-boundary-is-the-operating-system-user). |

### The socket is bound under a file lock

| Context | Two harnesses starting together could both find nobody answering on the socket. The second then removed the first's freshly bound socket and bound its own. That left two cores, one on a path nothing dials. |
|---|---|
| Choice | The check, the removal of a stale file and the bind run under an exclusive lock on a file beside the socket. The lock file is never removed. On the way out a bus removes only the socket file it created. See [binding](tool-bus.md#binding). |
| Why | Removing the lock file would reopen the same race on the lock. The socket is bound before the session starts, so the bridge cannot attach to another harness. |
| Cost | A lock file is left in the state directory for good. |

## Channels

See [channels](channels.md).

### The upload check hands back the open file

| Context | A path checked and then reopened by name can be swapped in between. A symlink can point into a secrets directory. A hard link gives a credential an innocent name. A log can grow under the reader past any size cap. A reply through one channel could carry another channel's token. |
|---|---|
| Choice | The check resolves the path, opens the file, runs every rule on the open file, and returns that open file with its size. The sender reads from it and never reopens the name. Files with more than one name are refused. Every credential file the configuration names is refused by identity, for all modules. Reads stop at the checked size and fail if the file grew or shrank. See [the upload check](channels.md#the-upload-check). |
| Why | No credential ever leaves in any form. A name refused by mistake can be renamed, and a credential let through cannot be undone, so the rules lean towards refusing. |
| Cost | Legitimate files with unlucky names or hard links are refused until renamed or copied. A new module's credential settings have to follow the naming the check looks for. |

### Stickers and forwards travel apart from the words

| Context | A sticker sent alone was pasted as a quoted bracketed line, as if the person had typed the marker. The same happened to a Discord message that was only a forward. |
|---|---|
| Choice | Every channel reports stickers and forwards apart from the text. The text holds only what the person wrote. The core writes both markers after the text, outside the quoting. See [what it reports with a message](channels.md#what-it-reports-with-a-message). |
| Why | The channel knows what a sticker or a forward is, and the person did not type its marker. One typed by hand must not look the same. |
| Cost | Two more fields on every inbound message. |

### The operator names the rooms that are their own

| Context | The conscience treats a reply in a room other people read as said in company and holds some things back. The earlier system held back a status the operator had asked for in a server of their own. |
|---|---|
| Choice | The operator names the guilds and groups that are theirs. A room there is not shared. Everything else is, and with nothing named every room is. |
| Why | Only the operator knows which rooms are theirs. Shared by default is the safe side. |
| Cost | A new group or guild is treated as company until it is added. |

### Strangers are dropped silently

| Context | People outside the allowlist will write to the agent or near it. |
|---|---|
| Choice | Their messages are dropped with no reply and no reaction. [The Discord channel](discord.md#who-is-heard) logs nothing above debug level. [The Signal channel](signal.md#who-is-heard) counts and logs the drop. |
| Why | A stranger who cannot be answered should not learn that a bot is listening. |
| Cost | Someone who should be on the list gets no hint that they are not. |

### A module's paths resolve beside the configuration file

| Context | Each module keeps files of its own and names others in its settings. |
|---|---|
| Choice | The core gives each module a state directory, by default the core's with the module's name under it, and resolves relative paths in a module's settings against the configuration file's own directory. |
| Why | A configuration and its files can then be moved together, and two modules cannot collide in one directory. |
| Cost | With a read-only configuration directory, a relative path that is meant to be written to lands somewhere that cannot be written. One setup copies the configuration into a writable place for that reason. |

## The session driver

See [the session driver](session.md). Why the CLI is driven in a terminal at
all is under [the whole system](#the-cli-is-driven-through-a-terminal-multiplexer).

### The statusline hook is how the driver sees the CLI

| Context | The driver needs the model in use, the current transcript file and the account's rate limits. All three are on the screen or inside the CLI. |
|---|---|
| Choice | Register the command as the CLI's statusline hook. The CLI hands it those facts as JSON on every redraw, and the hook writes them to a file the driver reads. See [the statusline hook and the session file](session.md#the-statusline-hook-and-the-session-file). |
| Why | It is a supported interface with structured data. Reading the model name off the screen was the alternative and is fragile. |
| Cost | The CLI redraws only when it does something, so the file lags while the session is idle. A model change made in the middle of a turn is confirmed late, which is why the swap wait is long. |

### The state directory travels in the environment

| Context | The statusline hook is set in a settings file, and there is one settings file for each home. The primary and the specialists can share a home, each with a state directory of its own. |
|---|---|
| Choice | Set the state directory as an environment variable on every launch. The hook reads the variable first. A flag in the settings file is only a fallback for a CLI started by hand, and is left out when it would name the default anyway. |
| Why | A directory written into the one settings file could only be right for one of the sessions. |
| Cost | A CLI started by hand in that home writes to the default directory unless the variable is set. |

### Folder trust is answered in the CLI's configuration

| Context | The CLI asks whether to trust a new working directory. Its default answer is "No, exit". |
|---|---|
| Choice | Before every launch, mark the working directory as trusted in the CLI's own configuration, by its real path. See [files written before launch](session.md#files-written-before-launch). |
| Why | An unattended start in a new directory would otherwise end at once. Pressing a key at the prompt was the alternative. The operator chose the directory, so trusting it in configuration is honest and does not depend on which key means yes. |
| Cost | The path must be the real one. A trust written for a path that goes through a symbolic link is not seen. |

### Never press a key at a dialog the driver does not know

| Context | The CLI sometimes stops on a dialog. Pastes then queue behind it and nothing answers. |
|---|---|
| Choice | Keep a short list of dialogs known by their text, each with the one key that declines it. Anything else gets no keystroke, only a stall report to the operator. When a known dialog is cleared the operator is told as well. See [known dialogs](session.md#known-dialogs). |
| Why | Pressing keys at an unknown prompt is how a session agrees to something nobody asked for. The operator hears about a cleared dialog because the next one may be new. |
| Cost | A new dialog in a CLI release parks the session until a person attaches and looks. |

### A paste is checked by reading the input box

| Context | Enter can arrive before the CLI has taken a paste. The text then sits in the input box, and from outside that looks like an answer that never came. |
|---|---|
| Choice | After pressing Enter, read the input box. If it still holds the start of the paste, or the CLI's collapsed-paste placeholder, press Enter once more. If it is still there, fail the paste. See [paste and verify](session.md#paste-and-verify). |
| Why | An empty box cannot be the test, because an idle box shows hint text. |
| Cost | Every paste costs two fixed waits, about 0.7 s. Slash commands cannot be checked this way, because they draw a menu in the same box. |

### The pane is kept after exit and the process respawned in place

| Context | The CLI can crash or exit. |
|---|---|
| Choice | Keep the dead pane so its last lines can be read, report the exit with those lines, wait, and start the process again in the same pane with a freshly built launch line. The wait doubles with each exit in a run and resets after ten minutes up. See [exit and respawn](session.md#exit-and-respawn). |
| Why | The last lines are usually the reason. A CLI that exits at once must not spin. Building the launch line again means a credential or model choice that changed is picked up. |
| Cost | While the driver waits it watches nothing else. |

### A harness restart keeps the conversation

| Context | The harness is restarted for upgrades and configuration changes, and the agent's conversation lives in the session. |
|---|---|
| Choice | The harness never ends the session when it stops. At the next start the driver attaches to the session if it is still running, and the core pastes a fresh boot block. Where the setup ended the session with the harness, the driver launches the CLI so that it continues the last conversation in that directory from its transcript. See [start](session.md#start). |
| Why | The agent's conversation and whatever it was doing carry on. |
| Cost | Every restart adds a boot block to the window. Open turns and other in-memory state are lost while the conversation carries on. A session that was still running keeps the environment and launch line it was created with, so a changed setting that affects the launch takes effect only when the process is next started. A session continued from its transcript has lost whatever it was in the middle of. |

## Login and model health

See [login and model health](login-and-model-health.md).

### A model change is proven by an answered turn before it is kept

| Context | The CLI accepts a model name, and its statusline then shows it, even when every request to that model will be refused. A change was once kept on that evidence, and the restart that followed came back just as dead. |
|---|---|
| Choice | After the statusline agrees, paste one check line and wait for the session to answer it. Keep the choice only then. On any other outcome, put the old model back. See [changing the model](login-and-model-health.md#changing-the-model). |
| Why | Only a served turn proves a model works. |
| Cost | A swap takes a turn of the session's time and a few tokens, and can only be checked when the session is idle. |

### A probe must own its answer

| Context | The probe's verdict is "the next turn to end". If the session is in the middle of a turn, that turn's end is somebody else's. A swap was once confirmed by the end of an unrelated answer. |
|---|---|
| Choice | Wait for the session to be idle first. Give up without pasting if it never is, or if busy cannot be told. Start listening for the answer only at the moment the paste returns. |
| Why | Before the paste returns, any ending belongs to what was already running. After it, every ending is the probe's own. |
| Cost | A swap asked for while the session is busy for more than a minute is undone and has to be asked for again. The operator is told to try again. |

### An unserved model falls back to the last one that answered

| Context | A model the CLI cannot serve at all gives the same error on every message, and nothing inside the session can fix it. Restarting comes back on the same model. |
|---|---|
| Choice | [Recovery](login-and-model-health.md#recovery) swaps to the last model that answered and proves it. If the operator's kept choice is the dead one, the choice is dropped so a relaunch does not return to it. The operator is told what failed and what the session is on now. |
| Why | The last model that served a turn is the only one known to work. Replaced: restarting the session, which changed nothing. |
| Cost | The session runs on a model the operator did not pick until they choose again. With no earlier model known to answer, recovery can only tell the operator. |

### A usage-limit fallback is for the session only

| Context | The model in use runs out of allowance while another family still has some. |
|---|---|
| Choice | Swap to the next family in the model table, remember the families found spent, and try the original again at the weekly reset. Never write the fallback into the choices kept for later launches. See [fallback](login-and-model-health.md#fallback). |
| Why | A restart should come back on what the operator chose. If that is still limited, the same path falls back again. |
| Cost | After a restart on a still-limited model, one turn fails before the fallback happens again. |

### Only a served turn ends a limited state

| Context | The statusline's percentages looked healthy while turns kept coming back as limits, with a window reading 99 percent. |
|---|---|
| Choice | A window at or over its limit can start a limited state. Nothing a window says can end one. Only a turn that is served, or the state's own deadline, does. |
| Why | The percentage is a report, and the served turn is the fact. |
| Cost | Presence can show "out of quota" for a little longer than is true when nobody sends anything. |

### The soonest reset is shown, the weekly reset is acted on

| Context | The account has a short window and a weekly one. |
|---|---|
| Choice | "Out until" on presence uses the soonest reset ahead. "Try the original model again" uses the weekly reset when it is ahead. |
| Why | They answer different questions. Showing the weekly time when the short window turns over in a few hours taught people to stop reading the status. A model allowance comes back with the weekly window. |
| Cost | Two rules for one set of numbers. |

### The standby token is used only while the login is dead

| Context | A long-lived token keeps a session answering when the login expires. It can only make model requests, and the CLI prefers it over the login whenever it is set. |
|---|---|
| Choice | Export the token on the launch line only when the live credential is missing or expired at that moment. See [the standby token](login-and-model-health.md#the-standby-token). |
| Why | Setting it always would hide a working login behind a weaker one. |
| Cost | A login that dies during a run is not caught until the process is next started. Until then the re-login is the way back. |

### Secrets are read by the pane's own shell

| Context | The standby token and a gateway's key have to reach the CLI's environment. |
|---|---|
| Choice | The launch line reads the file with the shell's own command substitution. The harness passes only the path. See [the launch line](session.md#the-launch-line). |
| Why | The value then never exists in the harness's memory, the multiplexer's environment listing or a log line. |
| Cost | The launch line is a shell command and paths must be quoted with care. |

### A gateway has no login

| Context | A session can run against a compatible gateway with a key in place of a subscription login. The signs of a dead login still appear there when the key is refused. |
|---|---|
| Choice | On a gateway no re-login starts. The operator is told which gateway refused the key and which file holds it, once in each holdoff. Presence shows the refused key as it shows a dead login, and a served turn clears it. The login commands answer that there is nothing to renew. The gateway's address and key file are set together and never with the standby token. See [running on a gateway](login-and-model-health.md#running-on-a-gateway). |
| Why | A login wizard cannot renew a key. Half a gateway configuration would start a session that answers nothing, so it is refused at load. |
| Cost | The statusline carries no rate limits on a gateway, so nothing there can hold specialists back before a limit is hit. |

### A login has landed when a new live credential is on disk

| Context | The first version took any change to the credential file, or the success screen, as a landing. A truncated rewrite and a failed refresh were both reported to the operator as "logged in". |
|---|---|
| Choice | Landed means the file parses as a credential, is live, and differs from what was there before the code was typed. The success screen is only pressed past. See [the re-login](login-and-model-health.md#the-re-login). |
| Why | The file is what the next start reads. |
| Cost | A login whose file is written late shows as failed after two minutes even though it worked. |

### A login link is only sent from a wizard this login drove

| Context | A failed attempt leaves its link, and sometimes its code prompt, in the scrollback. Sent to the operator, that link gives a code the new wizard rejects. |
|---|---|
| Choice | Every link seen before this login has driven the wizard is remembered as stale and never sent. A link counts only with the code prompt as the last thing on the screen. |
| Why | The wizard draws its prompt before its own link is whole, so for a moment the last link on screen is still the old one. |
| Cost | A little state, and a login that takes a poll or two longer. |

### The login owns the pane while it runs

| Context | The wizard's code prompt takes anything typed as the code. Two logins once fought over one pane. |
|---|---|
| Choice | One login at a time. While it runs, pastes and commands are refused, the watcher does not respawn or press keys, and the stall watchdog is quiet. The operator's side goes over chat, so nothing the operator does meets the refusal. |
| Why | A paste typed into the wizard fails the login and loses the paste. |
| Cost | Messages that arrive during a login are marked as failed and have to be sent again. |

### A chat carries notices about credentials, never credentials

| Context | A re-login needs a code from the operator, and the agent sometimes needs a key. |
|---|---|
| Choice | Values come back through a channel's private form and go straight to the pane or to a file. The agent is told a path. Logs record names and sizes. See [the secret request tool](login-and-model-health.md#the-secret-request-tool). |
| Why | A room, a log and the session's own context are all read by others later. |
| Cost | A channel with no private form cannot be used for either, and the operator has to log in by hand on the machine. |

### One automatic attempt, then a person

| Context | A model nothing serves, a dead login and a spent account each produce an error on every message. |
|---|---|
| Choice | Each automatic action has a holdoff. Inside it the operator is told once and nothing is retried. |
| Why | A fault the harness cannot fix must not loop, and a message for every failed turn is noise. |
| Cost | A fault that clears itself inside the holdoff is not noticed until a turn is served. |

### Replaced: a 12 second wait for a model swap

| Context | The first deadline for the statusline to name a new model was 12 seconds. |
|---|---|
| Choice | Replaced by 90 seconds. |
| Why | The statusline is redrawn only when the CLI does something. A swap sat 26 seconds behind a long turn and the short deadline called it dead twice. |
| Cost | A swap that truly failed is reported a minute and a half later. |

### Replaced: recognising a limit by the word "hit"

| Context | The first pattern for a usage limit matched "you've hit your limit", which is what someone remembered the CLI saying. |
|---|---|
| Choice | Replaced by a pattern taken from the CLI's real sentence, which says "reached". It allows both verbs and both kinds of apostrophe. |
| Why | Eleven limit errors went past unrecognised. |
| Cost | None. The lesson is to copy the other program's text and never to recall it. |

### Replaced: dead-login wording collected one incident at a time

| Context | Each time the CLI worded a dead login in a new way, the watcher missed it. Once it said the session "could not be refreshed". Once a bad key answered "Not logged in" on every turn for twelve minutes. |
|---|---|
| Choice | One pattern holding every wording seen, tested only against turns the CLI itself marked as errors. See [noticing a dead login](login-and-model-health.md#noticing-a-dead-login). |
| Why | The agent writes about logins and errors in ordinary turns, and those must not count. |
| Cost | The next new wording will be missed until it is added. The check for the login screen on the pane is the second line of defence. |

## The command

See [the command](command-line.md).

### Doctor opens what run opens, and asks each role a question

| Context | A harness ran for a day with a writer that opened cleanly and was refused on every call. Doctor had said all was well. |
|---|---|
| Choice | Doctor builds its options the same way `run` does. Unless told to stay offline, it puts one small question to the judge and one to the writer. No answer is a failure. See [doctor](command-line.md#doctor). |
| Why | Opening a role proves the configuration reads. Only an answer proves the credential, the model and the endpoint work together. |
| Cost | A doctor run costs two small model calls. |

### Unknown configuration keys are errors

| Context | A misspelt key is silently ignored by most configuration readers. |
|---|---|
| Choice | Any key the harness or a module does not know stops the start. A value outside a setting's fixed list of choices is refused in the same way, and the error names the setting and the choices. An `enabled` that is not true or false is refused. Half a gateway is refused. |
| Why | A module that goes quiet over a typing mistake, or a session that starts and answers nothing, is found much later than a refusal at start. |
| Cost | An old configuration with a retired key does not load until the key is removed. |

### A build is held against the store's own tape

| Context | Numbers measured somewhere else were carried here twice and were wrong both times. Distance floors worked out on public sentences for another embedding model would have left the consolidator 43 pairs to look at where it had 1,693. And an offer charged for a record's whole length held back more records than were offered, for as long as nobody read the tape. |
|---|---|
| Choice | [`replay`](command-line.md#replay) runs this build over a snapshot of a store and what its tape recorded. It makes the unasked choice again from the judge's own answers, runs the searches again, and says where the build's distances fall on the store's records. A grader's opinions, when there are any, are read from a file. |
| Why | The tape already holds every candidate and every answer, so the gate can be replayed exactly and without a model. A store's own traffic is the only data that has its records, its kinds and its lengths. |
| Cost | The search is replayed against the store as it is now, and records written or rewritten since a search move its list. Grades are still somebody's opinion, and a model that grades is looser than the judge. The pool holds private text. |

### An import keeps going past a bad record

| Context | An export of many thousand records can hold one bad one, or be cut short. |
|---|---|
| Choice | Read the file as a stream. A record of the wrong shape is one refusal. A file that goes bad part-way keeps everything before that point. Dates that cannot be read refuse the record. See [how the file is read](command-line.md#how-the-file-is-read). |
| Why | One bad record is not a reason to lose the rest. Dating a record as now would make it look newer than later corrections. |
| Cost | A partly imported file has to be read from the output to know what was left out. |

## The store

See [the store](store.md).

### One file for records, words and vectors

| Context | A memory needs its text, a full-text index and a vector index. Kept in separate places, the indexes drift from the records they index. |
|---|---|
| Choice | One SQLite file holds all three. The full-text index is kept in step by triggers. The vector row is written in the same transaction that marks a record embedded. The waits, wakes, proposals, tape and re-offer memory live in the same file. See [the file](store.md#the-file). |
| Why | An index that is wrong by the end of the week fails quietly. Triggers do not rely on anyone remembering to call something. A separate vector service was the alternative. |
| Cost | One writer at a time. The vector index has no link the database enforces, so a delete has to clear it by hand. |

### Two searches fused by rank

| Context | A vector search finds the thing nobody named. Only exact text finds a model number or a code. Either alone misses what the other finds. |
|---|---|
| Choice | Run both, take 40 from each, and fuse by reciprocal rank with a constant of 60. See [hybrid search](store.md#hybrid-search). |
| Why | A distance and a BM25 score cannot be added without inventing a constant that will be wrong on somebody else's corpus. Rank needs no such constant. Taking far more candidates than are returned lets one search rescue what the other ranked twentieth. |
| Cost | A fused score has no absolute meaning. The best of a bad lot ranks exactly like the best of a good one. |

### Distances are L2 between unit vectors

| Context | The vector index measures straight-line distance by default. Earlier notes called the numbers cosine distances. |
|---|---|
| Choice | Every threshold is written in L2 distance between unit vectors, and said to be. Where a similarity is shown to the agent it is converted with cos = 1 − d²/2. |
| Why | The thresholds were tuned in this measure. Renaming them would move them all. |
| Cost | The numbers look odd to anyone expecting cosine. 0.78 is a cosine of about 0.70. |

### A record written on purpose outranks chatter

| Context | A few hundred imported chat lines beside a few dozen written records buried the records. |
|---|---|
| Choice | The fused score is multiplied by a weight for the record's kind, from 0.60 for imported project chat to 1.30 for identity and standing rules. In the unasked search, imported chat and unreviewed notes also need a higher score from the judge. |
| Why | A record somebody sat down and wrote beats a line typed in passing, and a summary beats the thing it summarises. See [weights by kind](measurements.md#weights-by-kind). |
| Cost | The long tail of conversation, which is where some facts only exist, is harder to reach. |

### Rules live in a branch of their own

| Context | The conscience's rules are records too. A rule quoted at the agent as if it were a memory is noise, and a threshold can only make that unlikely. |
|---|---|
| Choice | Records are split into three branches by kind, and the vector index is partitioned along them. The unasked search never reads the rules branch. The asked search does, because a rule is a fair answer when somebody asks. See [kinds and branches](store.md#kinds-and-branches). |
| Why | Never surfacing as an unasked answer is a property no gate can give. A partition can. |
| Cost | A record that changes kind has to move partition and be embedded again. |

### The newer write wins

| Context | A record corrected in the store was imported again from its original source over the top, twice in one morning, and both writes reported success. |
|---|---|
| Choice | A write whose date is older than the stored record's is not made, and the caller is told it was older. A write with no date is dated now. See [writing a record](store.md#writing-a-record). |
| Why | The store is the source and the import is the fallback. An edit made at the source afterwards carries a newer date and still wins. |
| Cost | Dates are compared as text, so every writer has to use one shape, and a time that cannot be read is refused. A record dated in the future blocks corrections until then. |

### The creation date is written once

| Context | A correction under the same id moved the only date a record had. That date is what says whether two close records are one occasion or two. |
|---|---|
| Choice | A record has two dates. A write moves `updated` and never touches `created` once it is set. Where the id is a Discord message id, `created` is read from the id. |
| Why | The consolidator hands the date to the judge when asking whether two records are the same thing. |
| Cost | Files from before the second date have it filled from `updated`, which for a corrected record is only the best that survives. |

### Supersede, never delete

| Context | Records go out of date and get merged. |
|---|---|
| Choice | A replaced record is marked with the id of what replaced it, and is left out of search and boot. Nothing deletes it and nothing rewrites its body. A write cannot clear the mark. Revive is the only way back, and a write to a hidden record is refused with the name of the record that took over. See [supersede and revive](store.md#supersede-and-revive). |
| Why | A correction to a hidden record would be hidden with it. Clearing the mark on a write would undo a supersede nobody meant to undo. The first replacement stands, so a sweep that scanned before another landed does not lose which record took over. |
| Cost | The file only grows. The agent has to learn to correct the replacement or revive first. |

### Refuse, do not truncate

| Context | An oversized record, or a date in a shape the store cannot read. |
|---|---|
| Choice | Both are refused with an error that says what to do. |
| Why | A truncated record looks complete and is missing its ending, where the conclusion usually is. A stray date shape would sort wrongly against every other record for ever. |
| Cost | The agent has to split or summarise, and try again. |

### Embedding is off the write path

| Context | A write happens in the middle of a conversation. A model run does not belong there. |
|---|---|
| Choice | A write only marks the record as waiting. A background worker embeds what is waiting every couple of seconds. A vector is saved only if the record still reads as the text that was embedded. Writing the same words again asks for no new embedding. See [the embed queue](store.md#the-embed-queue). |
| Why | The writer must never wait on a model. A record rewritten while its old words were at the model would otherwise be searched with the old words' geometry. |
| Cost | For a second or two a new record is found only by its words. Each batch needs a deadline, because a hung embedder once held the worker, and shutdown behind it, for ever. |

### The write hint

| Context | The agent writes a second record about something it already has, and the consolidator finds the pair a week later. |
|---|---|
| Choice | After a write under a new id, the answer names the nearest existing record of the same kind when it is close, with its id, so the agent can correct that one. Only when the model is already loaded, and under a short clock. See [the write hint](store.md#the-write-hint). |
| Why | The hint comes after the write and never in place of it, so it can fail without cost. A cold model load would be a write waiting on a model by another name. |
| Cost | No hint while the model is not loaded. The command loads it at start, so this is only met by a caller that opens the store without doing so. |

### Proposals have a table of their own

| Context | [Instinct](instinct.md) proposes records the agent has not agreed to. |
|---|---|
| Choice | A proposal is a row in its own table. It is not a record of a special kind. Accepted and dropped ones are kept. See [proposals](store.md#proposals). |
| Why | A row there is in no index that anything searches, so it cannot be offered, cannot argue with a draft and cannot boot. Keeping the decided ones lets what instinct proposes be counted against what survives. |
| Cost | Accepting has to copy it into a record in one transaction with the state change. |

### Heartbeat state lives in the store

| Context | Waits, wakes and the quiet window could have lived in the process that runs the clock. |
|---|---|
| Choice | They are tables in the store. See [waits and wakes as stored](store.md#waits-and-wakes-as-stored). |
| Why | A heartbeat that forgets on restart forgets on exactly the nights it matters. |
| Cost | The file carries tables the search never reads. |

## The embedder

See [the embedder](embedder.md).

### The model runs in process, and the pooling is the model's own

| Context | Replaced: the embedder ran a quantised export of the model through a native runtime in another language. The rebuild wanted one program with no native libraries. |
|---|---|
| Choice | The default driver runs the full-precision weights with no native code. The native runtime is an optional build. A third driver calls any embeddings server. All three use the same model, pooling, normalisation and prefix. See [what must stay identical](embedder.md#what-must-stay-identical). |
| Why | Paying an outside service to embed would send every memory off the machine. One inference library that was considered pools by the mean, which is a different space from the one every threshold was tuned in, so it was rejected. |
| Cost | Distances against vectors stored by the quantised model move in the third decimal place, which is less than the gap between any two thresholds. On a processor without modern vector instructions the in-process driver is slow, and the native build has to be measured before it is trusted. |

### The model is pinned and proved, and a store of another model is embedded again

| Context | The model was held against twenty others on 2026-12-10. One of its size scored higher on public conversation data and was put in its place, with the thresholds carried across on public sentences. Two real stores then showed that it found no more, and that the carried thresholds were wrong. See [choosing the embedding model](measurements.md#choosing-the-embedding-model). |
|---|---|
| Choice | bge-small-en-v1.5 stays, fetched at a pinned revision. The store keeps the name of the model its vectors came from and [embeds every record again](store.md#when-the-model-changes) when that is not the model the command runs. Every driver is held to [a probe](embedder.md#the-probe) at start. A change of model is decided on real searches, and its thresholds are measured on real records. |
| Why | Many models share this width, so nothing else can tell a store, a model directory or a server of one from another, and vectors from two models mixed in one index fail silently. Public data ranked the models in an order the real stores did not bear out, and put two records at a different scale from the one real records sit at. |
| Cost | Every start embeds one sentence. After a change of model, a store is searched by words alone until its queue drains. The older store does not make the check, so going back to it then means embedding again on that side. |

## Recall

See [recall](recall.md).

### Distance, not rank, decides an unasked offer

| Context | Fusion always returns something if anything matched at all, so rank cannot say whether a hit is any good. An unasked offer interrupts. |
|---|---|
| Choice | When the judge does not answer, a record is offered only if its vector distance is inside a floor. A record found only by its words cannot pass. Those that pass are offered nearest first. See [choosing what to offer](recall.md#choosing-what-to-offer). |
| Why | Of the gates tried, distance was the only one that moved the share of relevant hits. Agreement between the two searches and a floor on the fused score barely moved it. See [which gate makes an unasked offer worth it](measurements.md#which-gate-makes-an-unasked-offer-worth-it). |
| Cost | It speaks less often. It still pastes about five times what the judge would and misses more than half of what the judge offers, which is why the judge is the design and this is the fallback. |

### A long record is shown as its passage

| Context | Records grow. On one real store the middle record a search returned was 1,750 characters and one in ten was over 7,000. The unasked search pasted the first 700 characters, and the asked search printed every record whole. |
|---|---|
| Choice | Both show [the passage](recall.md#the-passage): the sentences that hold the most of the search's words, led by the record's opening, with what is left out marked. The unasked search shows 700 characters and charges for them. The asked search shows 2,000, says how long the record is, and leaves the rest to `open`. The passage is chosen by counting words. No model is asked. |
| Why | Graded blind, the passage held what the reply needed for 57% of long relevant records, and the start for 46%. Whole bodies made one search cost 2,400 tokens in the middle and over 6,200 for one in ten. See [which part of a long record is shown](measurements.md#which-part-of-a-long-record-is-shown) and [what a search prints](measurements.md#what-a-search-prints). |
| Cost | A record cut for a search needs a second call to read whole. Word counting misses a passage that answers in other words, and the start is shown then. |

### The offer threshold is the operator's

| Context | The threshold was tuned on one store and compiled in. On another store, graded blind, 0.75 offered half as many records again as 0.8 and four in five of the extra ones were relevant. See [where the offer bar sits](measurements.md#where-the-offer-bar-sits). |
|---|---|
| Choice | `[memory] offer_above` sets it, and the default is unchanged. A value that is not a probability stops the start. |
| Why | How often an agent should speak from memory unasked depends on the store and on who it talks to. [`replay`](command-line.md#replay) shows what a value would have offered before it is set. |
| Cost | One more number an operator can set wrongly. |

### One judge call for every candidate

| Context | Twenty candidates, one decision each, on the message path. |
|---|---|
| Choice | One call carries all the candidates and one question each. The test is written once in the shared state, and each question only points at it. See [the relevance question](recall.md#the-relevance-question). |
| Why | Twenty round trips would cost twenty times the latency. Writing the test inside every candidate cost thousands of tokens of the same paragraph. |
| Cost | A partial answer has to be handled. A candidate with no answer scores nothing, and an answer for nobody is no answer. |

### The re-offer memory is persisted

| Context | Replaced: the memory of what was offered in each chat was held in the process and lost on a restart. A record offered a minute before a restart was offered again a minute after. |
|---|---|
| Choice | Each chat's row is saved to the store after every unasked search, outside the lock, with numbered saves so a late one cannot overwrite a newer one. See [the re-offer rule](recall.md#the-re-offer-rule). |
| Why | A repeat right after a restart is the kind of noise that gets recall turned off. |
| Cost | A write on every message. Capped at a fixed number of chats. |

### The boot pack is deterministic

| Context | The boot is who the agent is. When it goes wrong it has to be possible to say why. |
|---|---|
| Choice | No embedding, no model and no ranking. Kinds in a fixed reading order, newest first within a kind, filled greedily under a budget, with what did not fit counted by kind and named by id. Three kinds boot only when a record asks to. See [the boot pack](recall.md#the-boot-pack). |
| Why | A boot that varies cannot be reasoned about. Most defining first means a budget that runs out loses a fact and not a self. Booting memories only by invitation keeps the default as searchable. |
| Cost | Greedy fill can leave out a large record high in the order while small ones below it get in. The by-invitation kinds have to be in the order list all the same, or a pinned record can never arrive. That was hit once. |

### One hand-off note, and only the newest boots

| Context | The auto-clear warning said to write what was in flight into memory. An agent that wanted it back wrote a new record at each clear and pinned it to the boot, and nothing takes a pin off. On one store the pins came to half the boot budget and the boot had begun to cut records at every start. A specialist had the same fault with no pin needed, since everything under its role boots. See [what pins cost the boot](measurements.md#what-pins-cost-the-boot). |
|---|---|
| Choice | The note is a kind of its own, `handoff`. The warning names the id to write it under, the primary's or the specialist's own, so each note replaces the last. The boot keeps the newest note of a session and leaves the rest out, which covers a note written under a new id all the same. It comes straight after the standing rules. The warning asks for the note even with nothing in flight. See [the hand-off note](recall.md#the-hand-off-note). |
| Why | A note is about one window. Read at the start of every later window, an old one costs tokens and says what is no longer true. A note is not removed once read, because a restart in the same window needs it again, and the note left otherwise is the last window's. |
| Cost | Records pinned before the change stay pinned: the harness cannot tell an old in-flight note from a `memory` record somebody means to boot, so an install with such pins takes them off by hand. A pin still has no end and nothing counts the pins. Taking one off means sending the record's whole body again. See [pins pile up](recall.md#pins-pile-up). |

## The tape

See [the tape](tape.md).

### The tape is a table and redacts itself

| Context | Replaced: the tape was a file of JSON lines, read by sampling its tail. A sample of the newest lines lost whichever end of a busy turn fell outside it. |
|---|---|
| Choice | A table in the store, read by turn. Opening a turn writes a `message` line, and the turn index is built from that line. Every text is redacted by the tape itself before it is written. See [turns](tape.md#turns) and [redaction](tape.md#redaction). |
| Why | Keyed on the search, two replies were filed under a question from forty-five minutes earlier, because short messages never set a search off. Redacting at the tape means a writer that forgot cannot put a key on disk, and the tape is written before any verdict. |
| Cost | The tape grows without limit. Redaction is by shape only. |

### Every judge call leaves a line

| Context | The earlier tape had a line for each judge call. The rebuild first reduced that to a debug log entry, and the record of what the judge was asked and how long it took was gone. |
|---|---|
| Choice | Every judge call, whichever driver answers, leaves one line with what was decided, how long it took, whether it answered and the tokens the provider counted. A driver never has to know about the tape. See [the judge line](tape.md#the-judge-line). |
| Why | The latency and answer-rate figures in [Measurements](measurements.md#the-judge) come from these lines. A judge billed by the token adds up from the tape. |
| Cost | One more line for each call. A provider that reports no token count leaves the count out, so the total can be short. |

## The conscience

See [the conscience](conscience.md).

### Typography is checked literally

| Context | A judged rule against em dashes came back clear on a message that contained one, and then fired on a message that only discussed them. |
|---|---|
| Choice | Em dashes, semicolons and hinge colons are checked by fixed patterns that stop a draft on their own. Code, links and emotes are blanked first. See [shape rules](conscience.md#shape-rules). |
| Why | Meaning cannot see typography. A thing belongs in this list only if a program can be right about it every time. A larger table of patterns for other faults existed once and was deleted, because patterns cannot judge meaning either. |
| Cost | The colon rule needs careful conditions to leave labels, times and attributions alone, and it still misjudges some lines. |

### Unchecked is a verdict of its own

| Context | A review can fail to run: no judge, a timeout, a judge that skips a question. |
|---|---|
| Choice | Four verdicts. A draft nothing read for meaning is `unchecked`, is still sent, and the agent is told. A rule the judge did not answer is never read as a rule it cleared. A stop that did come back still stops. The objection says why in its own words for each cause: no judge configured, nothing to check against, out of time, or no answer. See [the four verdicts](conscience.md#the-four-verdicts). |
| Why | A review that could not run must not look like one that found nothing. A judge in JSON mode does skip keys, and a skipped key read as zero passes every floor. |
| Cost | With no judge every reply carries an unchecked note. |

### Store objections never stop a draft

| Context | The agent reported one value for a fact and a stored record gave another. The reply was right and the record was stale. |
|---|---|
| Choice | A record that seems to contradict a draft is shown to the agent with its date, as a `check`. It can never be serious. The agent decides which is more recent, and is told to correct the record if the record is the stale side. See [a store objection](conscience.md#a-store-objection). |
| Why | A check with authority would have argued a correct reply back into the wrong answer. |
| Cost | A wrong reply can go out with only a note beside it. |

### The voice is scored beside the rules, as a fraction

| Context | The voice score was first asked only when no rule reached its floor. One rule about length reaches the floor on almost anything over two lines, so the voice was never consulted. Later the score was carried as a whole label position, and the thresholds, which sit between labels, stopped meaning anything. |
|---|---|
| Choice | The voice question rides in the same judge call as the rules and is always read. The score is a fraction from 0 to 3. Under 1.5 is an objection and under 1.0 a stop. See [rules and voice check](conscience.md#rules-and-voice-check). |
| Why | A voice spec asks "does this sound like the agent at all", which no list of rules reaches. The band between the two thresholds is a reply worth reading and worth trimming. |
| Cost | A driver whose model can only pick a label gives whole numbers, so the band is coarser there. |

### Rules are written as the mistake

| Context | Rules written as "never do X" were poor things to compare a draft with. |
|---|---|
| Choice | Each rule describes the mistake itself, with a reason on a separate line. |
| Why | A draft never looks like a rule. It looks like the mistake. |
| Cost | None recorded. |

### The draft's circumstances go to the judge

| Context | Rules about answering the question, going quiet, private matters in shared rooms and sending several messages in a row could not be judged from the text. |
|---|---|
| Choice | The judge is told what was asked, how long the agent has been silent, whether the room is shared, and whether this is a second message with no reply in between. The one rule that can only apply in a shared room is not asked about elsewhere. See [what a draft carries](conscience.md#what-a-draft-carries). |
| Why | Without the question, a rule about answering it scored 0.68 on a report and 0.62 on the answer, which is no separation. A run of messages reads fine one at a time. |
| Cost | The core has to keep these facts for each chat. |

### A subject filter after a contradiction

| Context | Of 69 store objections labelled by hand from one session, 28 held a record about something else against a claim. |
|---|---|
| Choice | One more question for each objection: are the claim and the record about the same specific thing. The objection is dropped only on a clear no. No answer keeps it. See [the subject filter](conscience.md#the-subject-filter). |
| Why | An author who learns to read past wrong flags reads past the right one. The threshold is low because a stray objection costs a read and a lost one lets a wrong reply out. |
| Cost | One more question for each contradiction. |

### Claims are checked one at a time

| Context | A whole-draft search missed single wrong sentences. One sentence is a small part of a draft's embedding and often shares no words with the record that catches it. |
|---|---|
| Choice | A cheap gate decides whether the draft states facts at all. The writer splits it into claims. Each claim is searched for twice, by the job it is about and by the answer it gives. Each pairing is asked two questions, contradicts and supports. A backed claim is not argued with. A claim nothing speaks to is reported as unsure and never changes the verdict. See [claim check](conscience.md#claim-check). |
| Why | Searching by the job finds the record even when it names a different answer. The support question is what makes "unsure" possible, and it stops a note about something else from arguing with a claim another note confirms. Most of what a reply says about work just done is not in memory yet. |
| Cost | The most expensive part of a review: a writer call, two searches for each claim and many judge questions. |

### Seeding respects corrections

| Context | The starting rules are seeded at every start so new ones arrive. A rule corrected by hand, or retired, must not be undone by the next start. |
|---|---|
| Choice | A seeded rule carries a mark and a fingerprint of its body. It is reworded only while it is still exactly what was seeded. A retired rule stays retired. Writes are dated just before the read, so a correction that lands during seeding wins. See [seed rules](conscience.md#seed-rules). |
| Why | The store is where rules are corrected, and it has to win over the file. |
| Cost | A rule removed from the seed set is not removed from the store. |

### The built-in rules and voice are placeholders

| Context | One agent's learned rules would judge another agent against somebody else's history. |
|---|---|
| Choice | The built-in rules and voice are generic and say they are placeholders. The operator supplies files. |
| Why | The mechanism is the design. The content belongs to whoever runs it. |
| Cost | A new install judges against generic rules until the operator writes their own. |

## The judge and the writer

See [the judge and the writer](judge-and-writer.md). Why there are two
outside models at all is under
[the whole system](#two-small-outside-models-and-none-is-an-outage).

### Two roles, and the writer never decides

| Context | Memory needs both judgements and prose. |
|---|---|
| Choice | The judge and the writer are separate roles with separate settings. Every write that comes from the writer is gated by judge questions before it and, for merges, checked by one after it. |
| Why | They fail differently and are priced differently. A generating model that decides what the agent remembers fills the store with plausible things nobody said. The first merge prompt returned one input almost unchanged, and only the question after it showed that. |
| Cost | Two credentials and two sets of settings, and both are needed for filing, merging and the claim check. |

### The protocol is public and the endpoint is the operator's

| Context | The earlier system's judge spoke a typed-question protocol to one hosted endpoint. The rebuild first left that judge out as private. |
|---|---|
| Choice | Brought back as a driver for the protocol with no default address. The address and the credential are the operator's settings. Extra headers can be set for a gateway that wants its credential under another name. See [drivers](judge-and-writer.md#drivers). |
| Why | What was private was one endpoint and its key. The protocol is open to anyone. Bringing it back also showed two things the rebuild had flattened: the voice score had become a whole number, and judge calls had stopped leaving a line on the tape. |
| Cost | A driver that cannot work until the operator supplies an address, and that refuses to start without one. |

### Questions are asked in one direction

| Context | "Are these two in conflict" was answered yes for any two records on one subject. "Does this contain every fact" always found a rewording. One question for "same thing or worth merging" never merged anything. |
|---|---|
| Choice | Contradiction asks whether the record states something the draft gets wrong. Loss asks for the fault: is anything missing. Sameness and worth merging are two questions. Instinct's settledness is a second question and not a clause in the first. |
| Why | Each of the combined or symmetric wordings measured worse. |
| Cost | More judge questions. |

### A missing answer is not zero, and not a number is not an answer

| Context | An earlier version read a missing probability as 0.0, which passed a rule it never checked. Later a non-finite value slipped through gates that refuse on a comparison. |
|---|---|
| Choice | Every driver returns no answer for a key that is missing, of the wrong type, or not a finite number. Callers treat no answer explicitly. See [reading a model's reply](judge-and-writer.md#reading-a-models-reply). |
| Why | A missing zero passes "is it over the floor". A value that is not a number passes "is it over the limit" refusals. |
| Cost | Every caller needs a no-answer branch. |

### Each attempt has its own timeout

| Context | A timeout shared across attempts left a retry after a slow first try almost no time. A timeout applied only when the caller had no deadline switched itself off whenever the caller had one, which on the path of a reply is always. |
|---|---|
| Choice | Every attempt gets the driver's own timeout, inside the caller's deadline. A retry-after longer than five seconds ends the call. See [timeouts and retries](judge-and-writer.md#timeouts-and-retries). |
| Why | Somebody is waiting. A provider asking for a minute is a signal to fall back. |
| Cost | A slow provider gets at most two short tries. |

### One call for many questions, where the judge can

| Context | The claim check asked one judge call for each pairing: 28 calls a review on average and 43 at most, sixteen in flight. A review that ran out of time cut them off. |
|---|---|
| Choice | A judge may declare a width. Question sets are then packed into one call, each set's state under its own item and its questions pointed there. Replaced: one call for each pairing, which remains for judges with no width. See [wide judges and packing](judge-and-writer.md#wide-judges-and-packing). |
| Why | On twenty labelled pairings the packed call scored the same as separate calls and took about a third of the time. See [packing](measurements.md#packing). |
| Cost | Packing slightly raises the scores of unrelated pairings in the same call, by up to 0.23 in the measurement, still under the threshold. |

### A failed writer call is an error

| Context | A writer call that timed out was read as "nothing to write", and the exchange it asked about was marked as dealt with. |
|---|---|
| Choice | The writer returns an error when the call did not complete, and nothing only when the model had nothing. Instinct holds its place on an error. See [what a result means](judge-and-writer.md#what-a-result-means). |
| Why | One bad minute at the provider otherwise loses that exchange's record or wait for good. |
| Cost | A long outage holds instinct's place until the writer returns. |

### Token probabilities for small local models

| Context | A small local model asked to write a probability wrote 0.5 or 0.9 for everything. |
|---|---|
| Choice | Optionally, each yes or no question is asked for one word and the probability is read from the first token's alternatives, as the yes share of yes and no together. |
| Why | The token distribution is the calibrated number the model actually has. Dividing by yes and no together removes the share lost to spelling. |
| Cost | One request for each question, and the endpoint must return token probabilities. |

### Time zones are converted in code

| Context | Waits are said in local time. A model asked for UTC got it wrong when the clocks changed. |
|---|---|
| Choice | The writer is told the local time and place and asked for local wall-clock time. The harness converts. |
| Why | A wait an hour out, twice a year, wakes the agent at the wrong time. |
| Cost | The operator's time zone has to be set. |

### The roles watch does not count the caller's own timeouts

| Context | A review ran out of time and cut sixteen judge calls at once. Each counted as a failure, and the operator was told the judge was down while it was answering in a fifth of a second. |
|---|---|
| Choice | A failure is not counted when the call was made with no time left, or when the caller's own deadline ended it. Five counted failures in a row tell the operator once. See [the roles watch](judge-and-writer.md#the-roles-watch). |
| Why | A caller's budget says nothing about the role. Background jobs have no deadline of their own, so a role that really hangs is still caught on the driver's timeout. |
| Cost | A role that is slow, but not slow enough to fail on its own clock, is never reported. A role that is only ever called under tight budgets could fail for a while before it is noticed. |

## Instinct

See [instinct](instinct.md).

### Instinct's gate is low, and it proposes by default

| Context | The agent does not stop to file what it learnt. |
|---|---|
| Choice | Instinct keeps an exchange at a much lower score than recall needs to offer a record. By default the result is a proposal the agent accepts or drops, held [outside every index](#proposals-have-a-table-of-their-own). Notes are a kind of their own that is searched and not read at boot. There is one set of gate questions, which asks about people as much as about work, and a rebuild must not add others. See [proposals against direct writes](instinct.md#proposals-against-direct-writes). |
| Why | A redundant note costs the consolidator a pass. A decision nobody wrote down is gone. A proposal can do no harm until somebody accepts it. |
| Cost | In propose mode nothing is filed until the agent reviews its proposals. |

### Short-term notes

| Context | Many exchanges establish how things stand today, which is useful this week and wrong next month. |
|---|---|
| Choice | A note the judge does not expect to last gets an expiry three days after its exchange. It is searchable until then and never argues with a draft. When it comes due the fold asks again, strictly, and lets it go or folds it into a lasting record. An unanswered lasting question files the note short term. See [short-term notes](instinct.md#short-term-notes). |
| Why | A note that goes when it should have stayed is cheaper than one that stays when it should go. At a looser threshold a first dry run kept 82 of 94 notes, stale ones included. |
| Cost | A note that is still worth keeping but has no home record stays as a note and is asked about again every day. |

### Prompts name who spoke

| Context | Another bot said something would go to a person at a certain time. The prompt assumed every message was the operator's, read it as a wait on the agent, and the agent was woken for the other bot's job. |
|---|---|
| Choice | The wait prompt and the record prompt both name the speaker, using the operator's name when the operator spoke. The wait prompt also says that whoever promises a thing is who it waits on. See [the waits pass](instinct.md#the-waits-pass). |
| Why | In a shared room most messages are not the operator's. A note about what somebody else said would otherwise be written as if the operator said it. |
| Cost | None recorded. |

### Notes are dated by their exchange

| Context | Instinct files notes in batches, hours after the exchange. An exchange often says "yesterday" or "next week". |
|---|---|
| Choice | The pass gives the writer the time of the turn. The note is dated by its exchange, and a short-term note's three days count from then. No parent is given. |
| Why | A note dated by when it was filed is wrong by the length of the backlog, and a relative time cannot be turned into a date without the exchange's own. |
| Cost | None recorded. |

## The consolidator

See [the consolidator](consolidator.md).

### The consolidator hides and never deletes

| Context | An automatic tidy-up of memory can destroy the only copy of something. |
|---|---|
| Choice | Replacing a record sets one field on the old one, as [the store](#supersede-never-delete) does for any supersede. Merges are new records with the inputs hidden behind them and their sources kept. A fold keeps the body it replaced. Every write is conditional on the records being exactly what the pass read. Guidelines are never touched. See [the never-delete rules](consolidator.md#the-never-delete-rules). |
| Why | The worst outcome is a hidden record, which is one flag to undo. A pass spends minutes with the judge, and a correction made meanwhile must win. |
| Cost | The store only grows. Only one previous body is kept for a folded record. |

### Consolidation runs on its own clock

| Context | Judging an old record's worth at the moment a new one arrives puts model calls on the path of a write and decides without hindsight. |
|---|---|
| Choice | A weekly sweep and a daily fold in the background. A pass that fails waits for its clock. See [the clocks](consolidator.md#the-clocks). |
| Why | Two records written days apart need hindsight to show they say the same thing. Retrying a failed pass every minute would be forty judge questions a minute. |
| Cost | Duplicates live for up to a week. |

### A summary never replaces its source

| Context | Two near-identical records, one shorter. |
|---|---|
| Choice | Geometry alone hides the older record only when the newer one is clearly longer, or the two are the same text. See [step one](consolidator.md#step-one-geometry). |
| Why | A shorter record is a summary, and a summary replacing its source loses the detail. |
| Cost | A corrected, shorter rewrite is not settled by geometry and goes to the judge. |

## The pulse

See [the pulse](pulse.md).

### A cap with no exceptions, and a beat outside it

| Context | Wakes interrupt. |
|---|---|
| Choice | One hourly and one daily cap for each owner, whatever the reason, the digest included. Several things due become one wake. The specialists share a second cap. The regular wake a working session asks for is outside the caps and kept to its own interval by the caller. See [caps](pulse.md#caps) and [the beat](pulse.md#the-beat). |
| Why | A cap with an exception is a suggestion. A cap sized for reasons would either starve the regular wake or be spent by it. |
| Cost | A digest can be squeezed out when the cap is already spent. |

### A wake has an owner

| Context | Waits and wakes were the primary's alone. With specialists, a wait can belong to a session that cannot speak to a person. |
|---|---|
| Choice | Every wait and wake carries an owner. Each owner with something due gets one wake in a pass. A wake for a specialist is never held for the night and never listed in the digest. The operator's quiet command holds every owner's wakes. Two tellings of the same wait are merged only within one owner. See [one pass](pulse.md#one-pass). |
| Why | Night and the digest exist for people, and a specialist has nobody to disturb. Quiet means calm, so it stops work as well as words. Two owners waiting on the same thing are two sessions to wake. |
| Cost | An older store file has to gain the owner fields when it is opened. The specialists' shared cap is fixed and is not a setting. |

### Chasing people is off until turned on

| Context | The pulse can tell when the operator named a time for something that is theirs to do. |
|---|---|
| Choice | By default the agent is not told it may ask. What it would have done is logged. `[memory] chase_allowed` turns it on. Even then it needs the operator's own words naming the time, the job being theirs, and the judge very sure. See [chasing](pulse.md#chasing). |
| Why | A machine that chases people has to earn it. The log shows what it would have done first. |
| Cost | Overdue waits on other people only wake the agent. |

### Loose ends are found by shape

| Context | The agent says "on it" and then nothing follows in that chat. |
|---|---|
| Choice | A reply that opens with one of three starting words and has no later reply in the same chat, between 45 minutes and six hours old, wakes the agent once. No model is used. See [loose ends](pulse.md#loose-ends). |
| Why | The pulse cannot tell a finished job from a progress note and should not try. Anything said later is the follow-up. |
| Cost | A reply that opens "it is all running fine" counts as a start. |

### A wait whose wake is never delivered

| Context | A wait is marked expired when its wake is written, so it cannot wake twice. |
|---|---|
| Choice | If that wake is never delivered, it goes stale after twelve hours and the wait stays expired. See [delivery and outcomes](pulse.md#delivery-and-outcomes). |
| Why | A core that was down all day should not come back to a pile of old wakes. |
| Cost | The agent never hears about that wait. |

## The Discord channel

See [the Discord channel](discord.md).

### Outbound follows inbound

| Context | The agent can be asked, by anyone it hears, to post somewhere else. A room it cannot hear has nobody on its list to see that happen. |
|---|---|
| Choice | The agent may send, upload, pin, fetch or delete only where it would be heard. The same list bounds both directions. A direct message is bound by who is in it, in both directions: a group direct message with one member who is not allowed is neither heard nor written to. The channel map, fetching a file by its link and the typing indicator are bound the same way. The one exception is a forwarded file: its link names the room it was first posted in, so the link is taken while the agent may still act where the forward was shown to it. A channel the agent creates is unusable until the operator lists it. See [the rules](discord.md#the-rules). |
| Why | The allowed channels are the trust boundary of a guild. One rule for both directions cannot drift apart. The alternative, a separate outbound list, is one more thing to keep in step. |
| Cost | The agent cannot announce in a channel it does not listen to, and cannot use a channel it has just made. |

### One direct message rule for both directions

| Context | A rule that keeps a stranger's direct message from the session is worth little if the session can still be talked into opening one to them. |
|---|---|
| Choice | Who may message the agent and who the agent may message are the same question with one answer. It is asked before a direct message is opened, since opening one already puts a new conversation in a stranger's list. |
| Why | Two rules would drift. Checking after the conversation is open is too late. |
| Cost | The agent cannot reach someone new on its own. The operator adds them first. |

### The follow-up window opens when the bot's own message comes back

| Context | A follow-up after an answer carries no @, so the channel treats messages from the person just answered as addressed for five minutes. The first build opened that window at the moment of sending. |
|---|---|
| Choice | The window opens when the bot's own message arrives from the gateway and takes its turn in the event queue. If it has not arrived five seconds after Discord accepted it, a stand-in is queued in its place. This replaced opening at send. See [the follow-up window](discord.md#the-follow-up-window). |
| Why | Opened at send, the window caught a message that had arrived before the reply and read it as a follow-up to that reply. The gateway orders a channel's events, so the echo sits behind everything that came first. The stand-in covers a socket that is dead while REST works, which would otherwise leave the next message from that person looking like a stranger's. |
| Cost | More state: a record of sends awaiting their echo, and care that the window opens exactly once whichever arrives first. |

### After a restart the window covers the whole channel

| Context | Who addressed a channel is kept in memory, so a restart empties it. |
|---|---|
| Choice | When the bot's message lands and nobody is on record for that channel, the window covers anyone there. |
| Why | The person answered thirty seconds ago must not read as a stranger. |
| Cost | A typing indicator, now and then, at someone who was not talking to the agent. |

### A mentions-only room counts only Discord's own signals

| Context | Some rooms are busy and the agent should hear only what is pointed at it. |
|---|---|
| Choice | In such a room only an @ and a reply to the agent get a message through, and they are the whole of "addressed" there. The agent's name in the text and the follow-up window do not count. A line shaped like a command still reaches the core, marked so the core never pastes it. See [whether a message is addressed](discord.md#whether-a-message-is-addressed). |
| Why | A busy room says the agent's name in passing all day, and a follow-up there is the room talking to itself. A command is typed at the harness and not said to the agent, so the operator's commands should work wherever the operator is heard. |
| Cost | A follow-up question in a quiet room needs an @ or a reply. |

### The access file is compared byte for byte

| Context | The operator edits the access file while the harness runs, and expects the change to take effect. |
|---|---|
| Choice | The file is read for every message and compared with the bytes of the last read. Comparing modification times was the alternative. |
| Why | A copy that keeps times, a sync tool and a restore all leave the old time on a new file. The file is a few hundred bytes. |
| Cost | One small file read for each message. |

### A broken access file keeps the last good rules

| Context | A file is sometimes read half-written, or saved with a mistake. |
|---|---|
| Choice | Once the file has read cleanly, its rules stay in force through every later failure until it reads cleanly again. If it has never read cleanly, only the operator is heard, by direct message. See [when the access file cannot be read](discord.md#when-the-access-file-cannot-be-read). |
| Why | Locking everyone out over a half-written file is worse than a few seconds of old rules. The operator is the one person who can fix the file, so they must still get through. |
| Cost | A mistake that removes someone does not take effect until the file is valid again. |

### The gateway watchdog probes with a reaction

| Context | A Discord socket stayed open, answered heartbeats and delivered nothing for twelve minutes, while REST kept working. Nothing noticed and the messages were lost. |
|---|---|
| Choice | After a stretch of silence the channel reacts to one of its own messages and waits for the gateway to report the reaction. Two misses while REST answers force a fresh connection. A probe target that cannot be reacted to proves nothing and causes no reconnect. See [the gateway watchdog](discord.md#the-gateway-watchdog). |
| Why | Silence alone proves nothing in a quiet guild. A reaction on the bot's own message is the one event it can provoke that notifies nobody. Reconnecting uses up a limited allowance, so one retry comes first and reconnects are spaced out. Reconnecting on an unusable target would mean reconnecting on every silence. |
| Cost | A reaction flickers on the bot's last message for a few seconds. With no message of its own to react to, the channel can only record the silence. |

### The channel never tells the session about a reconnect

| Context | After a forced reconnect, messages sent during the silence are gone. |
|---|---|
| Choice | The reconnect is logged and shown in status. Nothing is pasted into the session by the channel. |
| Why | A channel reports what people said. It does not make up messages. |
| Cost | The agent does not know it may have missed something unless it looks at status. |

### The secret prompt always goes to the operator's direct messages

| Context | The agent may ask for a credential from any room. The value is private either way, but the prompt carries the agent's reason for wanting it. |
|---|---|
| Choice | On Discord the prompt and its button go to the operator's direct messages whatever chat asked, and the prompt names the room it was asked for in. The caller is told where it went, and an ask that never went out comes back as an error. On Signal a group is refused outright, because the channel cannot open a private form there. This is the one exception to a no-direct-messages policy. The prompt is still sent, and the operator's answer to it, by the form or by a file, is still taken. See [asking for a secret](discord.md#asking-for-a-secret). |
| Why | Only the operator can press the button, and a shared room would read the reason. Telling the caller where the prompt went stops the agent assuming the form is in the room it named. |
| Cost | Someone waiting in the room sees nothing unless the agent says so. An operator who switched direct messages off still gets one kind of direct message. |

### A secret may come as a file, and the file is always deleted

| Context | A form field holds 4,000 characters. A key file is longer, and pasting one on a phone is not practical. |
|---|---|
| Choice | The operator may reply to the request with the value as a file. It is read into memory, never to disk, and the operator's message is deleted whatever the outcome. The file must be a reply to a request that is still open. |
| Why | An upload sits in Discord's history and on its file servers for as long as the message lives, so the message must not live. Tying it to an open request means where the value goes was decided by the ask. An upload cannot be aimed by a caption. |
| Cost | This route is weaker than the form. In a direct message the bot cannot delete the operator's message and can only ask them to. |

### Open secret requests are kept in memory only

| Context | A request for a secret may be open when the harness restarts. |
|---|---|
| Choice | Open requests are not stored. A button from before a restart says nothing is waiting. |
| Why | Forgetting is the safe direction. |
| Cost | The agent has to ask again. |

### Slash commands become the typed command line

| Context | The operator can type commands at the harness, and Discord also offers slash commands. |
|---|---|
| Choice | A slash command is turned into the line the operator could have typed and delivered to the core as a message from them. It carries no message id. It is accepted only in a room where the typed line would be heard. Anywhere else the operator gets a private refusal and the command does not run. The commands are registered for each guild at every ready. See [slash commands](discord.md#slash-commands). |
| Why | One command handler. A slash command should not be able to do more than the typed line it stands for. An interaction is not a message: given its id, the core tried to react to it on every command and Discord refused. Guild commands appear at once and global ones can take an hour, and that hour is when someone is trying to get their agent back. |
| Cost | Commands do not exist in direct messages, and a guild joined between two readies has none until the next. |

### The model command completes names

| Context | A model name typed from memory was once wrong by one letter. |
|---|---|
| Choice | The `model` command offers the names the core accepts as the value is typed. |
| Why | Picking from what exists removes the typo. |
| Cost | Anyone in a served guild can see the list of names. |

### A reply does not ping its author unless asked

| Context | A thread of replies once notified its author on every line. |
|---|---|
| Choice | A reply quotes the message it answers without notifying its author. The caller can ask for the notification. Mentions written in the text still notify, and `@everyone` never does. See [sending](discord.md#sending). |
| Why | The quote is useful and the repeated ping is not. |
| Cost | Someone who has muted the channel may miss a reply that was meant for them. |

### Sticker descriptions are looked up off the message path

| Context | A sticker-only message says nothing without the sticker's description, and Discord sends only the name. Looking it up while handling the message held every message behind it for up to ten seconds. |
|---|---|
| Choice | The lookup runs on its own. The first message with a new sticker carries the name alone. Listings wait briefly for the lookups they start. A failed lookup is not retried for ten minutes. See [stickers](discord.md#stickers). |
| Why | One worker handles every room in order, so nothing slow may run on it. |
| Cost | The first sighting of a sticker has no description. |

### A chat id that names a person opens their direct messages

| Context | The operator's chat is configured by their user id, because nothing else knows the id of their direct message channel. Every notice to them failed as "channel not found", and only the log said so. |
|---|---|
| Choice | When a Discord chat id matches no channel and is a user the direct message rule allows, the channel opens that user's direct messages and uses them. |
| Why | The operator must be reachable from configuration alone. |
| Cost | One extra call the first time. |

### The gateway is held when the queue is full

| Context | Events are queued for one worker. The queue can fill. |
|---|---|
| Choice | When it is full the gateway's dispatch waits. Nothing is dropped. |
| Why | The gateway does not send a message twice, and a late message is better than a lost one. |
| Cost | Everything from the gateway waits behind a long backlog. |

## The Signal channel

See [the Signal channel](signal.md).

### Signal runs behind a separate daemon, in manual receive

| Context | Signal has no bot interface. |
|---|---|
| Choice | The account lives in `signal-cli` behind `signal-cli-rest-api`, as someone else's process. The wrapper runs its JSON-RPC mode with manual receive. See [what the daemon expects](signal.md#what-the-daemon-expects). |
| Why | The wrapper is maintained and tracks Signal's changes. In manual receive, messages stay at Signal while the harness is not subscribed, so a restart delays a message and does not lose it. The native mode of the wrapper needs a processor feature older machines lack. |
| Cost | A second process to run and keep current. A release more than about three months old can stop working against Signal's servers. |

### Learned ids are kept across restarts

| Context | Signal hides numbers, so the daemon names a person by whichever id it has. The pairing of a person's number and account id was learned from messages and kept in memory. After a restart the first reply into a group was refused, because the member list named the allowed person by the other id. |
|---|---|
| Choice | Learned pairings, and the agent's own account id, are written to a file. A pairing is dropped when its person leaves the allowlist, and when Signal shows the number now belongs to a different account. See [learned ids](signal.md#learned-ids). |
| Why | A restart should not forget who is who. A number that changes hands must not carry its old owner's access. |
| Cost | One more file to keep private and correct. |

### A group is checked before every send

| Context | The earlier bridge wrote to any group on a saved list. A person removed from the allowlist, or no longer in a group, would still be sent the agent's replies there. |
|---|---|
| Choice | By default the daemon's member list must show an allowed person in the group, checked before a send unless it passed in the last five minutes. A message from an allowed person in the group counts as a pass. A check that cannot be made refuses the send. The saved-list behaviour is still available through `[modules.signal] group_check`. This replaced the saved list as the default. See [where a reply may go](signal.md#where-a-reply-may-go). |
| Why | The replies should leave with the person. Refusing when the check cannot be made is the safe side. |
| Cost | A listing call now and then, and no group replies while the daemon cannot list. |

### A long Signal reply is one message

| Context | The earlier default cut a reply at 2,000 characters, which turned one answer into several messages. |
|---|---|
| Choice | A reply goes as one message up to 64 KiB and is split only past that. `[modules.signal] split_at` brings back shorter pieces. This replaced the cut at 2,000. See [sending](signal.md#sending). |
| Why | The daemon sends long text as an attachment that the official apps show as one folded message. 2,000 was only the fold. |
| Cost | A long reply is folded behind "Read more". |

### Group messages are addressed only when spoken to

| Context | The earlier bridge marked every group message the same, and the agent had to work out which were for it. |
|---|---|
| Choice | By default a group message is addressed only on a mention, a quote of the agent, or within ten minutes of the agent speaking there. Others are still delivered, marked as not addressed. `[modules.signal] groups_addressed` can mark them all addressed. This replaced marking all alike. See [whether a message is addressed](signal.md#whether-a-message-is-addressed). |
| Why | The mark drives the typing indicator and tells the agent when to stay out. |
| Cost | In a group the window covers everyone, so a side conversation just after the agent spoke reads as addressed. |

### A Signal secret is the next direct message, with a grace after expiry

| Context | Signal has no private form. A late answer to an expired request would be pasted into the session as an ordinary message. |
|---|---|
| Choice | The prompt is sent as words and the person's next direct message is taken as the answer before the core sees it. After the request expires the person is told, and for ten minutes their next words are discarded unread with a note. See [asking for a secret](signal.md#asking-for-a-secret). |
| Why | An answer typed as the time ran out, or held on a phone that was offline, arrives late and is still the secret. A value pasted into the session cannot be taken back. |
| Cost | One ordinary message sent in that window is discarded and has to be sent again. |

### On Signal anyone on the allowlist may be asked for a secret

| Context | On Discord a secret is always the operator's to give. On Signal the agent may talk one-to-one with other people on the allowlist, and some of what it needs is theirs, not the operator's: a person's own code, for example. |
|---|---|
| Choice | A secret may be asked of anyone on the allowlist in a one-to-one chat, operator or not, and with no operator set. A person not on the allowlist and a group are refused. See [who may be asked](signal.md#who-may-be-asked). |
| Why | Keeping it to the operator would make the operator a go-between for every credential that belongs to someone else. |
| Cost | Whatever that person types is filed under the name the agent chose, beside the agent's own credentials, and replaces a file already there. Nothing in the harness checks that the credential is theirs to give. The agent is told to ask a person only for what is theirs, in the tool's description. |

### Received files are fetched on arrival, with a tool for a second try

| Context | The earlier Signal bridge fetched a file only when the agent asked. |
|---|---|
| Choice | Files are fetched when the message arrives, so the agent can read them at once. A tool fetches again when the first try failed. This replaced fetching on request only. See [received files](signal.md#received-files). |
| Why | A picture is usually the point of the message. The daemon may be restarting, or may not yet hold a sticker's pack. |
| Cost | Every file is downloaded, wanted or not, and kept for a day. |

### One person is one Signal chat

| Context | Signal names a sender by number or by account id, depending on the message. Filing a chat under whichever id arrived gave one person two chats, each with its own history and its own conversation rule, and an edit could miss its original. |
|---|---|
| Choice | A known person's direct messages are always filed under the id the allowlist names them by. |
| Why | A reply, an edit and a quote all need the chat's history, and the agent should see one conversation with one person. |
| Cost | The chat id may be an id the message itself did not carry. A box that filed one person's messages under two ids now has one chat id for them, and what was recorded under the other id stays under it. With both ids on the allowlist the chat changes once more, when Signal first pairs them. See [one chat for each person and group](signal.md#one-chat-for-each-person-and-group). |

### Operator commands are acknowledged by reaction on Signal too

| Context | The core acknowledges an operator's command with a reaction where the channel says reactions land, and in words elsewhere. The Signal channel did not say so, although its reactions do land on the person's message. |
|---|---|
| Choice | The Signal channel says reactions land. Commands there are acknowledged as on Discord. |
| Why | A tick on the command is quieter than a reply, and both channels should behave alike. |
| Cost | In a group the channel has to know who wrote the command for the reaction to find it. A command just received is always known. |

### Who wrote a Signal message is remembered longer than what it said

| Context | A quote or a reaction on Signal names its target's author. The author came from the chat's history of fifty messages. Past that, a direct message took the author to be the other person, so a quote of the agent's own older message named the wrong one, and a group refused. |
|---|---|
| Choice | The channel keeps the author of each chat's last 1,000 messages, apart from the history. For a message it never saw, a direct message still takes the other person and a group still leaves the quote off. See [the author of an older message](signal.md#the-author-of-an-older-message). |
| Why | An id and an author are small where a text is not, so the guess is rarely needed. Keeping the guess for a direct message is right more often than not, and a wrong one costs a quote that does not link. Refusing would lose every quote and reaction after a restart. |
| Cost | After a restart, a quote of or a reaction to the agent's own earlier message in a direct chat names the other person. Signal then shows a quote with no original, or no reaction. Closing that needs the sent ids kept on disk. |

### A sticker the agent sends is kept in Signal's history

| Context | A sticker the agent sent left nothing in the chat's history, so it could not be quoted or reacted to in a group, and the history had a gap where it went. |
|---|---|
| Choice | A sent sticker is kept as a message of the agent's, in the marker form a received sticker is kept in. |
| Why | It is a message like any other, and the agent should be able to see what it sent. |
| Cost | None found. |

### Signal's status gives counts and names nothing

| Context | The channel's status entry showed the agent's number and the daemon's address. The operator's status command posts the whole status into the chat it was typed in, a group included, and the session reads status and may repeat it. Signal hides a number from the people an account talks to unless its holder shares it. |
|---|---|
| Choice | The entry gives the socket's state, counts and two settings. It shows no number, no address and no id. See [status](signal.md#status). |
| Why | The Discord channel's summary of its access rules already gives counts and never ids, for the same reason. The operator has both values in the configuration. |
| Cost | `status` no longer confirms which number or daemon a running harness is using. |

## The door

See [the door](door.md).

### Other programs come through the door

| Context | A webhook or scheduled job wants to tell the agent something. |
|---|---|
| Choice | They post to the door. They never paste into the session. |
| Why | Two writers pasting into one session interleave and garble both. Through the door the message also gets recall, a turn and a reply route like any other. |
| Cost | A token to manage and a port to keep on loopback. |

### Door replies go only where the configuration says

| Context | A client could name the address its reply should go to. |
|---|---|
| Choice | The reply address for each source is set in configuration. A request that names one is refused. This replaced a reply address in the request. See [where replies go](door.md#where-replies-go). |
| Why | An address taken from a request would let anyone holding the token aim the agent's words, and the token with them, at any host the machine can reach. Refusing, where ignoring would also be safe, tells a client that still sends one. |
| Cost | A new source needs a configuration change before it can be answered. |

### Each door sender is a chat of their own

| Context | One record for each source sent a reply to whoever wrote last. |
|---|---|
| Choice | The chat id includes the sender, so a reply names whom it is for, even after a restart. This replaced one chat for each source. |
| Why | Two senders writing close together must not get each other's answers. |
| Cost | Many chats for one source, and a bounded record of them. |

### The door adds the unknown-sender mark itself

| Context | A client may pass on messages from senders it does not know, such as a text from a sender name that is not a number. |
|---|---|
| Choice | The client says the sender is unknown in a field of its own. The door adds the visible mark after cutting the sender to length. See [how a door message becomes an inbound](door.md#how-a-door-message-becomes-an-inbound). |
| Why | A mark written into the name by the client could be pushed off the end by a long name, or spelled by a sender who wants to look known. |
| Cost | None to speak of. |

## The specialists

See [the specialists](specialists.md). How they changed the first rule of
the system is under
[the whole system](#one-session-reasons-in-sentences-and-one-voice-reaches-a-person).

### A channel over a small host surface

| Context | The first plan moved everything tied to a session out of the core into one structure for each session, so the core could run several. |
|---|---|
| Choice | Replaced. The specialists are a channel that runs its own sessions and reaches the core through [the host surface](host.md), a small set of things the core offers. The core's own session state did not move. |
| Why | The core did not need the refactor. A channel already has a place on the message path, a status entry and tools, and the surface keeps this part ignorant of rooms and people. |
| Cost | A few small things exist twice: the header grammar, the heartbeat line, the auto-clear steps and the usage-limit wording are kept in step by hand between the core and this part. |

### A task is a wait

| Context | The primary needs to know when handed-off work is overdue, and the pulse already tells it about overdue waits. |
|---|---|
| Choice | Giving a task opens a wait the primary owns, waiting on the specialist. Done closes it, stuck leaves it open, a withdrawal or a retire expires it. The due only decides when the primary is woken. The task itself lasts until done, withdrawn or retired. The task id is the wait's id. There is no second task table in the store. See [giving a task](specialists.md#giving-a-task). |
| Why | One clock for everything the primary is waiting on. This part never has to decide when to chase. |
| Cost | A task depends on the store. With no store no task can be given. The task's full text lives in this part's own file, since the wait carries only its first line. |

### Settle a task only after the primary has the message

| Context | A done has two effects: the primary hears it, and the wait closes. Either can fail. |
|---|---|
| Choice | The message is handed to the core first. Only then is the wait closed and the task removed. A second tell for the same task is refused while the first is in flight. See [how a result reaches the primary](specialists.md#how-a-result-reaches-the-primary). |
| Why | Settled first, a hand-over that failed would leave the task gone, the retry refused and the done lost. |
| Cost | If the store then refuses the close, the task has to be kept in a closing state and retried each minute, and a restart must know not to hand it back as work. |

### A wait is never left open with no task

| Context | Closing a wait can fail at three moments: on done, on retire, and when rolling back a task whose paste failed. |
|---|---|
| Choice | In each case the task is kept, marked as closing, and the minute clock retries. A closing task is not the specialist's work and survives a restart only to be closed. |
| Why | An open wait with no task would wake the primary about work nobody can name, and a restart would adopt it back as a new task for the specialist. |
| Cost | Two more task states, and a retry on every tick while the store is unwell. |

### A task outlives its due and a restart

| Context | A task was tied to its wait. Once the due passed the wait was no longer open, and a restart of the harness then dropped the task without a word, while a harness that kept running went on treating it as open. |
|---|---|
| Choice | A task stays the specialist's until it answers done, the primary withdraws it, or the specialist is retired. The due decides only when the primary is woken about it. The primary can withdraw one task by its id. See [withdrawing a task](specialists.md#withdrawing-a-task). |
| Why | The same task must not live or die by whether the harness happened to restart. The primary is the one who gave the task, so the primary is the one who ends it early. |
| Cost | A forgotten task keeps a specialist running and woken until someone ends it. The saved task list, not the store, is now the only record of a task past its due. |

### Survivors are adopted at start

| Context | The session driver leaves sessions running when the harness stops. After a restart every specialist was treated as stopped. One with work was booted and given its tasks a second time in a window that still held the first, and one with no work ran on with nothing watching it, outside the limit. |
|---|---|
| Choice | At start a surviving session with work is adopted as it is, with no boot and no second paste of its tasks, except a task, or the withdrawal of one, that had never landed. A survivor with no work is stopped. An unknown is left for the next tick. See [restart and recovery](specialists.md#restart-and-recovery). |
| Why | The window already holds the boot and the tasks. A session nobody watches spends allowance and can never be idle-stopped. |
| Cost | Each saved task has to record whether it landed, so one that was waiting on a hold at the stop is still delivered. Open turns do not come back, so an adopted specialist is not nudged for the tasks it already had. |

### The kind rides at the front of the text

| Context | A specialist's message has a kind and sometimes a task id. The header the primary reads is built by the core for every channel and has no field for either. |
|---|---|
| Choice | This part puts a short prefix on the text: `(ask)`, `(done, task t-17)`, `(stuck, task t-17)`. A report has none. See [reporting back](specialists.md#reporting-back). |
| Why | The header grammar belongs to the core and is the same for every channel. |
| Cost | The kind is words in the text. The primary's instructions have to teach the prefixes. |

### The model is saved for the session, never typed as a command

| Context | A specialist should start on a chosen model. The first build typed the model command once after launch. |
|---|---|
| Choice | Replaced. The model is written into the session's saved settings before every launch, which the session driver applies each time it starts the CLI. |
| Why | A command typed once does not survive the relaunch after an exit. The session would come back on the login's default. |
| Cost | None found. |

### Specialists start on the primary's model

| Context | The first scope had specialists default to a cheaper model than the primary's, to save quota. |
|---|---|
| Choice | Replaced. With no model configured a specialist starts on whatever the primary is on. |
| Why | A specialist should be as able as the agent that briefs it unless the operator says otherwise. |
| Cost | Quota. Each specialist on the primary's model spends the same allowance at the same rate. |

### One limit, taken where a specialist starts

| Context | Three things start a specialist: a task, a wake, and the start check. Checking the limit in each let two of them pass at once. |
|---|---|
| Choice | The limit is checked inside the start itself, together with the change of state. What the start check could not fit is retried every minute. See [the limit on how many run](specialists.md#the-limit-on-how-many-run). |
| Why | One place cannot be raced. |
| Cost | A wake for a specialist that cannot get a slot is given up after a few tries. |

### Specialists give way before the primary does

| Context | Every session on one login shares one usage allowance, and a limit hit by any of them stops all of them. |
|---|---|
| Choice | When the fullest window reaches the hold level, every specialist on the primary's login is held: nothing is pasted, and what arrives queues. They resume a fixed margin under the level. A usage-limit error holds them for a minimum time whatever the windows say. The primary is never held. See [queues and the three holds](specialists.md#queues-and-the-three-holds). |
| Why | The primary must keep headroom to answer people. The margin stops them flapping with every turn the primary takes. The error text is a surer signal than the windows, which lag. |
| Cost | Work stops with no say from the specialist. A hold does not interrupt a turn in progress, so a long turn keeps spending. |

### A hold spans the paste it interrupts

| Context | A paste takes time. A hold raised in the middle of one either let a block land after the hold or recorded a block that never landed. |
|---|---|
| Choice | A hold and a stop both wait for a paste in flight to land, and no paste begins after them. History, the nudge turn and the pending wake are recorded only when the block has landed. While a queue is flowing, new blocks join the back. |
| Why | History has to say what the specialist was given. Order has to be the order things were said. |
| Cost | A hold or stop can wait as long as one paste takes, which is why each queued paste has a bound. |

### The paste queue is not saved

| Context | A held specialist's queue holds tasks, replies, peer messages and wakes. A restart loses memory. |
|---|---|
| Choice | The queue is kept in memory only. It survives a stop and start of the specialist and is lost when the harness restarts. See [restart and recovery](specialists.md#restart-and-recovery). |
| Why | A queued reply or peer word belonged to the session it was meant for. Tasks come back from the saved task list, and a wake not marked delivered is handed over again by the pulse. |
| Cost | A reply queued at a restart is gone, and the primary has to say it again. |

### A store error is never "no goal"

| Context | Whether a specialist has a standing goal decides whether it is started and whether it is stopped when idle. The store can fail to answer. |
|---|---|
| Choice | An error is unknown. A start is retried next tick and an idle stop waits. For a regular wake the opposite default applies to the specialist's own waits: if they cannot be read, the wake goes. |
| Why | Stopping or skipping a specialist on a guess loses work. A wake too many costs one turn. |
| Cost | A broken store keeps specialists up that might have been stopped. |

### A specialist keeps itself going

| Context | A session only acts when something is pasted into it. A specialist that ended a turn to let time pass sat until the task's due woke the primary. |
|---|---|
| Choice | A running specialist with work in hand that has been quiet for its interval is given a regular wake. The wake is outside the pulse's caps. A wait of its own due soon puts the wake off. See [regular wakes](specialists.md#regular-wakes). |
| Why | A task can then be work that runs for days. A cap sized for real reasons would either starve the regular wake or be spent by it, so the interval is its only limit. A specialist that has said when it next needs to look should not be asked every half hour about something that cannot have changed. |
| Cost | Each wake costs a turn and some window. An interval set too short costs more than the work, which is why there is a minimum. |

### Specialists are kept out of the primary's boot

| Context | A specialist's role record is an identity record, and its goals and open work are of the kinds the primary boots. The primary's boot read every identity record. The primary read a specialist's record as its own and introduced itself as that specialist. |
|---|---|
| Choice | The primary's boot leaves out every specialist's role record and everything filed under it, retired ones included. A role is known by its id prefix or by a mark this part puts on it. Standing rules stay in, wherever they are filed, because they are everyone's. A specialist boots from its role record down. See [keeping them out of the primary's boot](specialists.md#keeping-them-out-of-the-primarys-boot) and [the scoped boot](recall.md#the-scoped-boot-for-a-specialist). |
| Why | The primary must boot as itself. Filing by parent already says whose a record is. |
| Cost | The primary does not see a specialist's goals or open work at boot. It learns them by asking or through the unasked search. The walk under every role record runs on each boot. |

### A specialist's records sit with everyone's

| Context | What a specialist learns could go in the shared part of the store or in a separate part read only on purpose. |
|---|---|
| Choice | Shared, filed under the specialist's role record and stamped with its name. The stamp is the core's, taken from the caller, and never the specialist's own claim. See [what a specialist writes](specialists.md#what-a-specialist-writes). |
| Why | The primary's unasked search can then offer what a specialist found. That is what makes a specialist an expert the primary benefits from. The separate part was the safer alternative for the first weeks and was not taken. |
| Cost | Specialist noise can turn up in what the primary is offered. Several writers leave more near-duplicate and superseded records than one, and the consolidator's cadence was set for one. |

### Peers may ask, only the primary assigns

| Context | Specialists could be allowed to hand each other work. |
|---|---|
| Choice | A specialist may ask a peer for a fact or tell it something in passing. It cannot give a peer a task. Peer messages can be turned off altogether. |
| Why | Every task is then a wait the primary holds, and nothing fans out unseen. Letting specialists assign work to each other was the alternative. |
| Cost | Work that two specialists could settle between them goes round through the primary. |

### Known and running are different states

| Context | Every running specialist is a full session with its own window and its own share of the allowance. |
|---|---|
| Choice | A specialist is started when it has work and stopped after an idle time. Before the stop it is told to write down what the next window needs and is given a short time to do it. See [idle stop](specialists.md#idle-stop). |
| Why | A roster of eight experts is affordable when two are working. The stop loses only the window. |
| Cost | Anything the specialist had only in its window is lost: a plan it had not written down, a shell it left running. One that does not answer the line is stopped anyway. |

### A wake that cannot land is given up

| Context | Wakes for a specialist are delivered in order. One that could not be pasted blocked every wake behind it. A wake for a retired specialist could block the primary's wakes too. |
|---|---|
| Choice | A wake whose paste fails for any reason other than a hold is tried three times and then marked delivered, with a line to the primary. A wake for a name that is not on the roster is refused back to the core, which marks it delivered unread with a warning. See [owned wakes](specialists.md#owned-wakes). |
| Why | A wake no one can take must not sit in front of the rest, for the specialist or for the primary. |
| Cost | That wake is lost to the specialist. The primary hears of it and decides. |

### Not booted again after an exit

| Context | The CLI can exit. The session driver relaunches it with its conversation. |
|---|---|
| Choice | Nothing is booted again after an exit. The primary is told each time, and a burst of exits stops the specialist. |
| Why | The window carries on, so the boot is still in it. |
| Cost | If the relaunch came back with no conversation, the specialist would run with no boot until its next clear. |

### Gaps known and left

| Context | Found while scoping and building, and not closed. |
|---|---|
| Choice | Left as they are. There is no priority lane: a tell waits for the recipient's input box, so an ask into a session on a long turn is slow. Two specialists can each ask the other and wait. The primary sees two lines after the report time and breaks it by answering one. A specialist's writes to the store are not rate-limited. The unasked search is not run for a peer's ask. There is no command at the shell or in a room for the roster. |
| Why | Closing the first needs the session driver to interrupt a turn, which it does not do on purpose. The rest wait for use to show they matter. |
| Cost | As listed. |

## Host checks

See [host checks](checks.md).

### A check that cannot look is dirty

| Context | A check's program can be missing, hang or crash. |
|---|---|
| Choice | Any way of not getting an answer is a dirty result with the one state `broken`. A check interrupted by the harness stopping is the exception and is clean. See [the check contract](checks.md#the-check-contract). |
| Why | Not being able to see is not a machine with nothing wrong. One fixed state means it wakes once and not on every wording of the error. A wake filed during shutdown would be about nothing. |
| Cost | A check that is misconfigured wakes the agent once a day until it is fixed. |

### A check's state decides when it wakes again

| Context | The same failed unit every ten minutes would spend the agent's wake allowance on one thing. |
|---|---|
| Choice | Each dirty result carries a state. The same check in the same state wakes once in the repeat period. A changed state wakes at once. See [from a dirty check to a wake](checks.md#from-a-dirty-check-to-a-wake). |
| Why | An unchanged fault is not news. Another unit failing beside it is. |
| Cost | A check author has to choose a state that is stable. A reason with a moving number in it, used as the state, wakes on every change. |

### The backup age limit is 26 hours

| Context | A nightly job starts at a fixed hour and takes a while. |
|---|---|
| Choice | The default of `[[checks]] max_age` for the newest file's age is 26 hours. See [the file age kind](checks.md#the-file-age-kind). |
| Why | Just before the next file lands, the newest is a little over a day old. At 24 hours the check would be dirty every morning. |
| Cost | A missed night is noticed up to two hours later than it could be. |

### Check programs are run directly

| Context | A check runs a program named in the configuration. |
|---|---|
| Choice | Start it from a list of arguments, never through a shell, in its own process group, with a limit ten seconds under the pulse's. See [the command kind](checks.md#the-command-kind). |
| Why | Nothing in the configuration is then parsed as a shell line. Killing the group stops a hung child of a wrapper script. The shorter limit means the check's own timeout fires first and names the program. |
| Cost | Pipes and redirections have to live in a script file. |
