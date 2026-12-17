# Pitfalls

Part of the [harness specification](../SPEC.md#pitfalls).

What is likely to go wrong in a rebuild, and how to avoid it. "Yes" in the
last column marks a pitfall the project ran into. Those come first in each
group. The reasons behind many of them are in [Knowledge](knowledge.md).

## The whole system

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| Another program's text is written from memory. A pattern for the CLI's usage-limit sentence was remembered with the wrong verb, and eleven limit errors went past. | Copy the text from the program itself. This holds for the CLI's screens and errors, a chat platform's limits and a provider's field names. | Yes |
| "Could not look" is read as "nothing wrong". A missing judge answer read as zero passed a rule it never checked. | Give every caller an explicit branch for no answer. A review nothing read is `unchecked`. A check that cannot run is dirty. A missing score is never a number. | Yes |
| The judge or the writer is left at `none` and nobody is told. Half the memory is off for weeks. | Warn at every start, for each role, and name the jobs that are off. | Yes |
| Bytes are counted where characters are meant. A split tears a multi-byte character, and a record of Chinese text is refused at a third of the limit. | Count characters for limits and for token estimates. Where a length is in bytes, cut on a character boundary. | |
| In a container, anything outside a volume is lost when the container is rebuilt. The state directory holds the operator's model choice, the filed credential and the fallback record. | Put the state directory on a volume. | |
| Under a service manager the console channel has nothing to read from, and nobody can reach the agent. | Enable a channel module there. | |
| A live store is copied as a plain file and the copy is torn. | Copy it with the database's own backup. | |
| Two harnesses run in one home. They share the CLI's configuration files, and nothing protects those files between processes. | One harness for each home. | |
| A channel's token is in use on two machines at once while an install is being moved. | Keep each channel's token on one machine at a time. | |

## The core

See [the core](message-path.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A group title containing field separators and a chat id redirects a reply or claims to be the operator. A message containing a line shaped like a system line is read as one. | Clean every outside name. Quote body lines that open like a core line. | Yes |
| A sticker or a forward sent alone is pasted as if somebody had typed the marker. | Channels report stickers and forwards apart from the text. The core writes their markers after the quoting, not through it. | Yes |
| Two parallel replies both pass review against the same open turn and both send. | Review and send under the chat's lock. | Yes |
| A reply, then an upload, then the reply retried goes out twice. | Remember several sends for each chat, not one. | Yes |
| A picture answers a message and the nudge fires anyway. | Anything that puts something in front of a person closes the turn and has its words reviewed. | Yes |
| A message to a person, with no chat, is judged as answering the last wake. | Review it as words alone. | Yes |
| A reply to a wake is judged against whatever someone last said in the chat. A digest was held three times that way. | With no turn open, the last wake is what a reply answers. | Yes |
| A clear, a reaction or a notice is sent under the tool call's own deadline, which ends as the call returns. The request is cancelled on its way out and an indicator stays up. | Detach such calls and give them their own bound. | Yes |
| The indicator goes up at paste time, for messages the agent will skip. On one platform it cannot be withdrawn. | Read, think, type. | Yes |
| A clear lands after the next show and wipes it. | One loop makes every typing call for an indicator, and the next loop in the chat waits for the last. | Yes |
| The indicator stays up to the cap after work that ended with no reply. | Lower it when the session goes idle. | Yes |
| The whole boot is pasted, becomes a placeholder, and the agent starts with no memory and does not know. | Paste identity and standing rules inline. Put the rest in a file. | Yes |
| The paste points at a boot file that is stale, missing or half-written. | Write by rename. Remove the old file when there is nothing new for it. Say in the paste when the file could not be written. | Yes |
| Two boots run at once and the file and the paste come from different boots. | Take turns across the read, the file and the paste. | Yes |
| A wake is consumed and never pasted, or pasted again after every restart. | The pulse hands a wake over once. Retry the paste, then retry the mark. | Yes |
| The agent's answer to a wake arrives before the wake is recorded and clears nothing. | Record the last wake before pasting it. | Yes |
| Auto-clear is checked only when the agent finishes writing, when the quiet condition is never true. | Check on a clock as well. | Yes |
| The nudge is a flat timer and pokes the agent about work that owes nobody a word. | Ask the judge whether a word is owed, and stay silent on no answer. | Yes |
| The model's answer is filtered and the session cannot say so. The room looks dead. | The core says one word in the waiting chat, once in each burst. | Yes |
| Error turns go on for hours with nobody told, or the operator gets a message for every one. | Tell the operator on the first error turn and every tenth after it. Where there is an automatic action, use a holdoff and say when a person is needed. | Yes |
| One fault gets two messages to the operator: its own, and the general notice about error turns. | When a fault is recognised and gets its own message, send nothing more for that error. The count still runs. | |
| The boot after an exit is pasted on a fixed delay. The wait before a relaunch grows, so in a run of exits the boot is pasted while nothing is running. | Paste the boot once the process is running again. | |
| Session reports are handled on the message loop, so a slow search or paste delays hearing that the session crashed or stalled. | One loop for messages, in order, and a separate one for reports. | |
| The paste waits for the tape write. | Run the write beside the path. Let it finish after a cancel, and make shutdown wait for it so the store is not closed under it. | |
| A step's budget is taken for a hard cut-off. If the work ignores cancellation the step runs long. | Every callee on the path has to honour the deadline it is given. | |
| A header with a field left out when false looks the same as a header cut short. | Always write the addressed field, as yes or no. | |
| An old message edited into a command runs it. | An edit is pasted as an edit and never read as a command. | |
| Another bot's command prefix in a shared room is refused as if it were the harness's. | Refuse only the harness's own command words from other people. Any other `!word` is text. | |
| A line end in a command's argument is typed into the CLI as a second command. | Keep one word, or one line, with control characters removed. | |
| "The agent wrote an entry" is read as "the agent finished". The session driver reports every entry, many in one round of work. | Handlers for it must be safe to run that often. The silence check must read the busy state before closing anything. | |
| The same file named relative, absolute or through a symlink is taken for different files by the retry check. | Key on the resolved path. | |
| A reply to an earlier message closes the turn of a newer one. | Close the turn only when the open message is the one answered. | |
| A reply nothing read looks like a clean one. | When the review fails open, say so in the tool's answer with the reason. | |
| Each new message extends the indicator and a busy room holds it past the cap. | Raising one that is already up does nothing. | |
| One screen frame without a spinner drops the indicator in the middle of work. | Lower only after two idle readings in a row. | |
| "The paste landed" is read as "the agent read it". A paste queued behind long work sits unread. | Read means the prompt reached the model. | |
| A process that dies on every start gets one boot paste for each attempt. | Boot on the restarted event only. An exit followed by another before the process is ready reports none. | |
| An entry written while the auto-clear warning was being pasted is taken for the answer to it. | Stamp the warning after its paste lands. | |
| The agent carries on with its handed-back work in the boot's own turn and ends it past the clear line. The window is warned and cleared again as soon as the holdoff allows, a boot of tokens each lap. | Measure the line from [the floor](message-path.md#the-floor), the window's size at the first quiet after the boot. Read the floor once the boot has landed, not at the clear, when the driver still reports the old window. | Yes |
| The auto-clear line is set above where the CLI compacts on its own. The CLI compacts first, every time, and the harness's warning, hand-off note and clear never run. Nothing says so: the window just drops. | Set the line below where the CLI compacts for the model in use, with a turn's growth to spare, or set it to 0 and leave the window to the CLI knowingly. Do not take the window size the CLI reports for where it compacts. See [auto-clear and the CLI's own compaction](message-path.md#auto-clear-and-the-clis-own-compaction). | Yes |
| After the CLI compacts a window on its own, nothing pastes the boot again. The identity, the standing rules and the pinned records live on only in the CLI's summary until the next restart or clear. | Know it when choosing to leave the window to the CLI. A restart of the harness continues the session and pastes the boot. | Yes |

## The tool bus

See [the tool bus](tool-bus.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| Two starters each remove the other's socket file. | Check, remove and bind under a lock on a file beside the socket. | Yes |
| The session starts before the socket is bound and its bridge attaches to another harness. | Bind first. | |
| The lock file is tidied away, or the socket file is removed on exit without checking it is this run's. | Never remove the lock file. Remove only the socket file this run created. | |
| A caller is told a tool exists and is forbidden. | Answer as if it were missing. | |
| A handler's failure comes back as a protocol error. | Return it as a tool error the agent can read. | |
| A running session is expected to see new tools. | The bridge lists once, at start. | |

## Channels

See [channels](channels.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| Only the home directory's secret folders are denied, and a reply through one channel carries another's token. | Refuse every credential file the configuration names by identity, for every module. | Yes |
| The whole state directory is closed and the agent cannot pass on a picture it was sent. | Open only the channels' received directories, and keep the name rules inside them. | Yes |
| A channel keeps typing state the core also keeps, and the two disagree. | Typing is the core's. Policy is the channel's. | Yes |
| A path is checked and then opened by name, and is swapped in between. | Open first, check the open file, send from it. | |
| A symlink or a hard link gives a credential an innocent name. | Resolve symlinks. Refuse a file with a second name. | |
| Opening a named pipe to look at it blocks, or wakes a writer. | Refuse it before opening, and open without waiting. | |
| A file that is growing is read past every cap checked on its size. | Stop at the checked size and fail on a change. | |
| A new module names its credential setting in a way the upload check does not recognise, and the file can be sent. | Keep to the naming the check looks for, in every module. | |
| A code fence left open across a cut makes the rest of the message render as code. | Close it and reopen it with the same tag, and keep room for both. | |
| A new tool that puts words in front of a person is not marked as speaking, and its words skip the review. | Mark every such tool and name the argument that holds the words. | |

## The session driver

See [the session driver](session.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A session file that has not changed is read as a session that has not changed. The CLI redraws its status line only when it does something. A model swap sat 26 seconds behind a long turn and was called dead. | Allow for the lag wherever the session file is waited on. | Yes |
| The CLI's screen, transcript and settings formats change between releases, including the capital letters in a dialog. | Check every pattern and field name against the CLI version in use. Match dialog wording without regard to case. | |
| A keystroke is sent to a prompt the driver does not recognise, and the session agrees to something. | Report it and wait for a person. | |
| A slash command is counted as a paste waiting for an answer. It gets no model turn, so the stall watchdog fires after every clear or model change. | Do not count commands. | |
| A paste that failed is counted as waiting. | Put the clock back when a paste fails. | |
| After the process is started again, a paste the old process owed still counts. The automatic clear is blocked and the stall watchdog fires at a process that never saw the paste. | Forget it on respawn. | |
| "Still writing" is read as "stalled". A long tool run is a session at work. | Compare the stall period with the time since the last transcript write as well as the age of the paste. | |
| An empty input box is used as the test for a submitted paste. An idle box shows hint text. | Look for the paste's own text or the collapsed-paste placeholder. | |
| A dead pane still shows its text and is read as alive. | Ask the multiplexer whether the process has exited. | |
| The folder trust or the transcript directory is worked out from a path that goes through a link. On macOS the temporary directory is one. | Resolve the working directory to its real path first. | |
| The CLI's settings files are rewritten when nothing changed, or keys the driver did not write are dropped. Other tools and the CLI itself keep state there. | Merge, and write only on a change. | |
| Two sessions that share a home write the CLI's settings files at once. | Take turns when merging, and pass facts that differ by session in the launch environment. | |
| A transcript file that is new to the watcher is mostly history, and every old turn is reported again after a clear or a resume. | Use the line timestamps to skip it. | |
| The event stream fills when the core is slow. | Decide what happens. The project drops the event and logs it. | |
| tmux takes a bare session name as the start of a longer one when no session has the name itself. With the primary's `harness` gone and a specialist's `harness-ci` still running, the primary attaches to the specialist's session and types into it, and a kill by name ends the wrong one. | Name the session exactly in every call: `=name` where tmux wants a session, `=name:` where it wants a pane. | Yes |
| A session is taken for the harness's own because it has the right name. It is ended, or a specialist's identity is attached to it. | Recognise a session by what the driver sets in its environment at creation, the state directory and the identity. End nothing that fails the test. | |
| A dialog is cleared and the next pass reports a stall for the same wait, so the operator reads "nothing was lost" and "not getting to the input box" back to back. | Give the waiting paste a fresh stall period when the key has gone, and report no stall for a known dialog inside its holdoff. | Yes |
| A dialog's key does not clear it. Pressed again every period, the operator is told "nothing was lost" for as long as the session sits there. | Press once for a waiting paste. The same dialog still up a period later is a stall. | |
| A text of spaces alone is pasted. It has no start to look for in the input box, so it reads as still there after every Enter and the box is "cleared" twenty times. | Refuse a paste with nothing in it before typing. | Yes |
| A settings file written over in place is cut short by a crash, and the next start refuses it. | Write beside it and rename. Follow a symbolic link first, or the rename replaces the link. | Yes |

## Login and model health

See [login and model health](login-and-model-health.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A credential file left by a logout still parses and can still hold an account block. Each such shape passed as a live login once. | Require the token itself before calling it a credential. | Yes |
| Any change to the credential file, or the success screen, is read as a login landing. A truncated rewrite and a failed refresh were both reported as "logged in". | Landed means a credential that parses, is live and differs from before. | Yes |
| The wizard's code prompt takes anything typed as the code. An operator once had "hello?" typed in as the code, and two logins once fought over one pane. | One login at a time. Refuse pastes and commands for the whole login. Check the prompt is still the last thing on the screen before typing the code. | Yes |
| A link is wrapped over several lines and the prompt's first word sits against its end. Every link sent had that word stuck to it until this was fixed. | Join the lines, stop where the link stops, and cut the prompt off. | Yes |
| The statusline names a model and the model is taken to work. A dead model was kept on that evidence. | Prove a model with an answered turn. | Yes |
| A probe is pasted into a busy session and reads someone else's answer as its own. | Wait for idle, and listen only from the moment the paste returns. | Yes |
| A swap that did not land and a swap that landed on a spent model get the same retry. A session stayed on a fallback model for days. | Treat them differently. | Yes |
| The fallback record is cut short by a crash, reads as "no fallback", and nothing goes back. | Write it whole and under the same lock that reads it. | Yes |
| A rate-limit window under its limit ends a limited state while turns still come back as limits. One read 99 percent. | Only a served turn or the state's own deadline ends it. | Yes |
| The CLI words a dead login in a new way and the watcher misses it. "Not logged in" came back on every turn for twelve minutes. | Keep every wording seen in one pattern, test it only against turns the CLI marked as errors, and look for the login screen as well. | Yes |
| The filed credential is restored over a live one that has merely expired. The CLI refreshes it, and the copy is no newer. | Restore only when the live file is missing or is not a credential. | |
| A live login is copied between machines. Two machines refreshing one login log each other out. | Move secret files and never a live login. A standby token works from any number of machines. | |
| The standby token is always set. It outranks the login in the CLI and hides a working one. | Set it only when the login is dead at launch. | |
| The CLI is pointed at a gateway with its login variables still set, and sends a login token to the gateway. | Clear them first. | |
| A login error quotes the screen. The code is on it. | Never quote the screen. | |
| A link in the scrollback from an earlier attempt looks exactly like a fresh one. | Send a link only from a wizard this attempt drove. | |
| A usage limit read from a rate-limit window is applied after the model has changed. | It belongs to the model in use when it was read. Drop it otherwise. | |
| Recovery is run for a spent model. It cannot add allowance, and it returns to the same spent model at every holdoff. | Do not run it for a limit. | |
| A secret is written through a path the agent could have planted a link at. | Write a new file and move it into place. Refuse a link at the name. | |

## The command

See [the command](command-line.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| The health check opens a role and calls it well. A writer opened cleanly and was refused on every call for a day. | Ask each role one small question. No answer is a failure. | Yes |
| Flags written after the subcommand are ignored, and a configuration flag that is ignored starts the harness on the default file. | Read flags in either position. | |
| The embedding model is loaded inside the first message's time budget, and that message misses recall. | Load it at start. | |
| A healthcheck that runs doctor runs everything doctor does, every few minutes. | Skip the model load in it and run it offline, or it asks the judge and the writer a paid question each time. | |
| A misspelt key is silently ignored, and a module goes quiet over a typing mistake. | Refuse any key the harness or a module does not know. | |
| A mistyped time zone falls back to UTC and shifts every night and every date. | Stop the start when the time zone does not load. | |
| An import dates a record it cannot read a date for as now, and it then outranks later corrections. | Refuse the record. | |

## The store

See [the store](store.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A hung embedder holds the queue worker, and shutdown behind it. | Give every batch a deadline. | Yes |
| Anything that renumbers rows detaches every vector and every full-text row. Both indexes key on the row number of a table whose primary key is text. | Do not vacuum the file. Update by id in place so the row number is kept. | |
| Three time shapes are compared as text. Record dates have no zone suffix, wait and wake times end in Z, and a few columns are Unix seconds. A writer that stores another shape breaks ordering without an error. | Normalise on the way in and refuse what cannot be read. | |
| A correction that leaves a field out empties it. A goal corrected without its kind becomes a memory and stops booting. | A correction through the `remember` tool keeps the kind, title, source, parent and extra fields it leaves out. Do the fill inside the write's transaction, before the branch and the embedding are decided. Only an import replaces the whole record. | |
| Filters run after the candidates are fetched. A search narrowed to a few kinds returns fewer hits than asked for when more exist. Superseded records take candidate places too. | Expect it, or filter inside the search where it matters. | |
| The vector index, asked for the 40 nearest across two branches, gives 40 for each. | Do not assume exactly 40. Fusion uses rank only, so either is fine. | |
| A question is passed straight to the full-text engine. It reads an apostrophe, a hyphen and the words `OR` and `NOT` as syntax and errors. | Split on anything that is not a letter or a digit and quote each piece. | |
| After an edit that keeps the branch, the old vector answers until the worker saves the new one. A changed kind that left the old vector behind would keep a guideline being offered unasked. | Remove the vector at once on a change of branch. | |
| A vector is saved for a record that was rewritten while its old words were at the model. | Save a vector only if the record still reads as the text that was embedded. | |
| An embedder returns fewer vectors than it was given texts. The rest stay waiting and the drain asks for ever. | Check the count and stop. | |
| An empty path opens a temporary database that vanishes with the process. | Refuse it. | |
| Two processes open an old file together and both add a column or both rebuild the vector index. | Run every check and change in one write transaction. | |
| Giving a parent to a record that already has records under it leaves those more than four deep. Depth is checked upward only. | Bound every walk on its own. | |
| Shutdown waits for the calls in flight, and a call in flight then waits on shutdown. This happens when one memory operation starts another while shutdown is waiting, such as a write that goes on to work out its hint. | However calls in flight are counted, count each call once, where it enters. Steps inside it must not register again. | Yes |

## The embedder

See [the embedder](embedder.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A different pooling, a quantised model or a missing normalisation puts vectors in another space. Every threshold is then quietly wrong. | Keep the model, pooling, normalisation and prefix identical across drivers, and measure a new driver against the reference before trusting it. | |
| A record is embedded with the query prefix, or a search without it. Every distance shifts. | The prefix goes on searches only. | |
| Another model of the same width loads from a leftover model directory or server, or a store holds vectors from one. Nothing fails and every distance is noise. | Hold every driver to the probe at start, and keep the model's name in the store. | |
| A server does not return unit vectors. A zero vector passes every floor. | Normalise whatever the server says, and refuse a zero vector. | |
| A server's answer has a repeated or missing index, and one text gets another text's vector. | Check the indexes before using them. | |

## Recall

See [recall](recall.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A kind the boot order does not list can never boot, however a record is marked. | The by-invitation kinds have to be in the boot order. | Yes |
| What was offered in each chat is forgotten at a restart, and a record offered a minute before is offered again a minute after. | Save the re-offer memory in the store. | Yes |
| A threshold is copied in as a cosine distance. Distances are L2, and it is wrong by a wide margin. | For unit vectors d² = 2 − 2·cos. | |
| The judge returns a reply that names no candidate, everything scores zero, and nothing is ever offered. | An answer for nobody is no answer. Use the fallback. | |
| The limit is applied before the repeat and already-given checks. Three records offered last turn leave this turn with nothing when others passed. | Run those checks before the limit. | |
| Two searches for one chat at once both offer the same record. | Hold the chat's lock from opening the turn to recording the picks. Save the row after the lock is let go, and number the saves. | |
| A text-only search is treated as a failure because it comes with a note, and the hits are thrown away. | It is an answer. The hits come back beside the note. | |
| The unasked search charges a record's full size against its token limit though it pastes only a cut. A record over about 2,400 characters is then never offered. On one store that held back 104 records the judge had passed in three days, against 43 offered. | Charge what is pasted. | Yes |
| The cut of a long record is its start, and the sentence that made it relevant is further in. The agent is offered a record that does not say why. | Show [the passage](recall.md#the-passage) that holds the message's words, led by the record's opening. | Yes |
| The asked search prints every hit whole. Ten records of 8,000 characters are 20,000 tokens for one question. | Print the passage and say how to read the rest. | Yes |
| One record is rewritten as a running log until it reaches the body limit, and the next write is refused. | Say so on the write while there is still room, and point at a child record. | Yes |
| A threshold or a model is chosen from public data or from another store. Distance floors carried to another embedding model on public sentences left the consolidator 43 pairs where it had 1,693. | Hold the change against this store's own tape with [replay](command-line.md#replay) before it runs. | Yes |
| Pinned records pile up. The agent pins a new record at every clear to carry what is in flight, and nothing takes a pin off. On one store 25 pins took half the boot budget and three records were cut at every boot, one of them the operator's recent feedback. | Give the in-flight note a kind of its own, one id to write it under and only the newest in the boot, and tell the agent not to pin one. Pins made before that stay, and are taken off by hand. See [pins pile up](recall.md#pins-pile-up). | Yes |
| A correction cannot leave the body out. Taking a pin off a long record means sending the whole body again, and a body sent back shortened cuts the record. | Open the record first and send its body back unchanged with the meta change. There is no write that changes the meta alone. | Yes |

## The tape

See [the tape](tape.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| The tape is read by sampling its newest lines. The start of a busy turn falls outside the sample and the turn reads as an empty exchange. | Read turns whole. | Yes |
| A turn is opened only when a search runs. Short messages never set one off, and two replies were filed under a question from forty-five minutes earlier. | Open a turn for every message, with a line of its own. | Yes |
| A tape write blocks or fails its caller. | Never. Drop the line and count it. | |
| The tape redacts the writer's own text while the writer is still reading it. | Redact a copy. | |
| The turn number starts again after a restart, or goes backwards when the tape is stopped and started in one process. | Carry it across both. | |

## The conscience

See [the conscience](conscience.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A skipped question is read as a pass. A judge can answer some keys and not others. | A missing rule makes the review unchecked. Do not default a missing score to zero anywhere. | Yes |
| A retired rule is still asked about. One was, on every reply. | Only live guideline records are rules. Read the rules with the superseded ones left out. | Yes |
| A model is asked about typography. A judged rule against em dashes came back clear on a message that contained one. | Check typography with fixed patterns. | Yes |
| A store objection stops a draft. A stale record argued with a correct reply. | It stays a `check` whatever its score. | Yes |
| The voice is asked only when no rule fired. A rule about length fires on almost anything, so the voice was never consulted. | Ask it in the same call and always read it. | Yes |
| The voice score is rounded to a label. The thresholds sit between labels. | Keep it as a fraction. | Yes |
| A rule that depends on what was asked is judged from the draft alone. It scored 0.68 on a report and 0.62 on the answer. | Tell the judge what was asked, how long the agent has been silent, whether the room is shared and whether this is a second message. | Yes |
| The colon rule is too simple. A test for any word followed by a colon fired 55 times on the rules' own text. | Keep the four-words condition, the exemption for times and the exemption for a quotation. | Yes |
| Record kinds are filtered after the claim search. The record that mattered was lost when a long thread filled the result list. | Filter inside the search. Never pass an empty kind list, because it means no filter. | Yes |
| The claim search is too shallow. The record that caught one wrong claim ranked fifth. | Search to the depth in [the Numbers table](conscience.md#numbers). | Yes |
| A document from an unrelated repository scores just over the contradiction threshold against any line about the agent. | Keep the fixed rule that drops it. | Yes |
| A claim that memory backs is argued with, because a note about something else also scores as a contradiction. | Ask the support question and drop backed claims before raising contradictions. | Yes |
| A one-line bot command is reviewed as prose, scores badly on voice and is stopped. | Exempt commands. | Yes |
| The rules cache is stale after a correction. A correction can leave a count-and-time stamp unchanged. | Drop the cache, stamp included, when the agent writes a guideline. Add a counter of writes made by this process to the stamp. | |
| "Unsure" is turned into a `check`. | Memory being silent is not a reason to hold a reply. | |
| A second floor is applied on top of a rule's own. | A rule with its own floor is shown at that floor, above or below the general one. | |
| Shape rules fire on code, links or emotes. A semicolon is syntax in most languages and every link has a colon. | Blank fenced code, unclosed fences, inline code, emote markup, emoji shortcodes and links before testing. | |
| The quoted prose in a shape objection starts in the wrong place. | Start it at the match itself. | |
| The subject question is asked about an empty sentence, and the judge drops a real objection. | Keep the objection without asking. | |
| Seeding overwrites a correction or brings back a retired rule. | Check the seeded mark and the fingerprint, skip retired rules, and date the write before the read. | |
| A state field name is built from the operator's pronouns. A rule's text names the field, so a rule written for one operator points at nothing for another. | Give the second-message field one fixed name. | |

## The judge and the writer

See [the judge and the writer](judge-and-writer.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A timeout applies only when the caller has no deadline. On the path of a reply the caller always has one, so it never applies. | Give every attempt its own timeout inside the caller's deadline. | Yes |
| One timeout is shared by both attempts, and the retry has almost no time. | A timeout for each attempt. | Yes |
| The timeout is sized from a guess. The first live call timed out at 0.75 s, and thirteen in a row timed out at 2 s during a minute of slowness. | Measure the provider's latency and leave room for a slow call. | Yes |
| JSON mode is trusted for keys. It promises an object and nothing about its keys. | Spell the keys out in the prompt and treat a missing key as no answer. | Yes |
| The caller's own timeouts are counted against a role, and a healthy judge is reported as down. | Do not count a failure the caller's deadline caused. | Yes |
| A failed writer call is read as nothing to write. The caller marks the exchange as done and it is lost. | A call that did not complete is an error. | Yes |
| A small local model asked to write a probability writes 0.5 or 0.9 for everything. | Read the probability from the first token's alternatives. | Yes |
| A question is asked symmetrically or two questions are folded into one. "Are these in conflict" was yes for any two records on one subject. | Ask in one direction, one thing at a time. | Yes |
| The writer is asked for a time in UTC and gets it wrong when the clocks change. | Ask for local wall-clock time and convert in the harness. | Yes |
| The driver sleeps on a long retry-after. | Give up past five seconds. Treat a header that does not parse as none, and still pause briefly. | |
| The typed-question driver is given a default address. | It has none on purpose. | |
| The provider refuses the question keys. One API accepts only letters, digits, `_` and `-`, and the harness's keys contain `:` and `/`. | Rename on the way out and map back. | |
| A question set is split across packed calls. | Keep each set whole and rewrite only real `state.` paths. | |
| The claims reply is parsed at the first bracket. Models put prose with brackets in front of the array. | Try each bracket in turn. An item with no claim must not use up a place. | |
| "Not a list of claims" is treated as "nothing to check". | The first means the draft was not checked. | |
| A provider's formats drift: the version header, the structured output field, the model names. | Check them against the provider's documentation when building. | |
| The roles watch tells the operator on the caller's path, inside a send or a search that has a budget. | Tell the operator off that path. | |

## Instinct

See [instinct](instinct.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| The wait prompt assumes every message is the operator's. Another bot's promise was read as a wait on the agent. | Name the speaker, and say that whoever promises a thing is who it waits on. | Yes |
| Notes about one thing are filed under different topics. Six notes about one subject went under five names. | Hand the writer the topics already in use. | Yes |
| The watermark is held for ever by a turn that can never succeed: too short, no writer, a record the store refuses. | Use such a turn up. Only a missing answer or a failed call holds the watermark. | |
| The watermark moves past an unanswered turn, and one refused call loses the exchange. | Hold it. | |
| The same turns are written twice after a failed write. | Move the watermark over what landed before stopping. | |
| A long backlog is read newest first. | Read the oldest first, a pass at a time, by widening the window until it reaches the watermark. | |
| Two different exchanges produce the same slug. | Check a live record, a retired record and a pending proposal under the id before using it. | |
| The same decision is proposed three times. | Check pending proposals as well as stored records. | |
| A credential is shown to a model. | Redact the exchange before the judge and the writer see it, and redact the writer's output before storing it. | |
| Old waits are read on the first run. | Start the waits watermark at the newest turn. | |
| A turn is read before its reply has come. | Wait for a newer turn or for the settle time. | |
| A due time falls before the exchange. | It is a misreading. Do not make a wait. | |
| A reviewed draft is treated as a reply. A draft that was stopped, or only checked without sending, never went out. | Take replies from the tape's `sent` lines. | |
| A note is dated by when it was filed. The pass runs hours after the exchange. | Give the writer the turn's own time and date the note by it. | |

## The consolidator

See [the consolidator](consolidator.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A merge the writer wrote is trusted. The first merge prompt returned one input almost unchanged. | Ask the judge what the merge lost, and refuse it over the threshold. | Yes |
| The still-worth threshold is loose. At 0.5 a first dry run kept 82 of 94 due notes, stale ones included. | Ask strictly. | Yes |
| A pass acts on a stale snapshot. It spends minutes with the judge. | Make every hide conditional on the body and update time it read. | |
| A merge is left beside an input that changed. | Withdraw it. Revive first, then hide the merge. | |
| The note is hidden before the folded record is written. A crash in between leaves the note hidden behind a record that does not say it. | Write first. | |
| A merge overwrites somebody else's record. A write under an existing id replaces it. | Find a free id first. | |
| Update times are compared as text. A time with an offset and the same time without one are the same moment and sort differently. | Compare them as times. | |
| A failed pass is retried every tick. | Note the start time in the process before the pass. | |
| A not-a-number answer passes a refusal. | Treat it as no answer. | |
| One overlong merge ends the pass. | List it for a person and carry on, so the hides still land. | |
| The sweep touches guidelines, or pairs records across branches. A note and a rule can sit close together. | Leave guidelines alone and stay inside a branch. | |

## The pulse

See [the pulse](pulse.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A starting word is matched inside another word. `starting` is inside `restarting`. | Match whole words, and only at the front of the reply. | |
| Loose ends are read from an old copy of the tape, which is missing the follow-up. | Read the live tape. | |
| Loose ends are read from review lines. A review is not a send, and a draft checked with the conscience tool closes a loose end. | Use the `sent` lines. | |
| Every old "on it" wakes the agent at first start. | Keep the lookback. | |
| Two passes run at once. They both see the same open wait and wake twice. | One pass at a time. | |
| Two tellings of one wait arrive at once. The look-up and the insert are two steps in the store. | Make them one in the process. | |
| A retelling makes a wait worse. | It may add the right to chase and move the due time earlier, never the reverse. | |
| The regular wake is counted against the caps. It starves the real reasons, or is starved by them. | Keep it outside the caps, on its own interval. | |
| A specialist's wake is flagged as night, or listed in the digest. A specialist cannot speak to a person, so there is nothing to hold for the morning. | Night and the digest are for the primary only. | |
| A wake is marked delivered before it is pasted. A crash then loses it. | Paste, then mark. | |
| Wakes are dropped for a slow listener. | Queue them. | |
| UTC hours are compared with the operator's hours. Stored times are UTC. | Nights and the digest are on the operator's clock. | |
| A dirty check repeats on every run. | Key it by its state and wake for the same state at most once a day. | |
| A check takes the pulse down. | Give each its own timeout and catch a crash. | |

## The Discord channel

See [the Discord channel](discord.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A socket stays open, answers heartbeats and delivers nothing. One did for twelve minutes while REST kept working. | Probe with a reaction after a silence, and reconnect on two misses. | Yes |
| No presence is sent when identifying. The bot showed as offline in the member list while connected and answering. | Send one. | Yes |
| A REST call is made while handling a gateway event in line. One slow call holds every event behind it. A sticker lookup held messages for up to ten seconds. | Queue events for a worker. Run command registration, sticker lookups and interaction replies off that queue. | Yes |
| A Discord library drops fields. One had no place for a file's alt text on a received message, for the "more" flag on a pin listing, or for alt text on a file being sent. | Check what your library keeps, and use the raw request or response where it drops something. | Yes |
| The follow-up window is opened from the sending code. It caught a message that arrived before the reply. | Open it when the bot's own message comes back, in queue order, exactly once. | Yes |
| One string over a form limit fails the whole form. A field label of 48 characters did, and the operator saw only "This interaction failed". | Hold every string of the form to Discord's limits. | Yes |
| A press on the secret form that went nowhere cannot be told in the log from one that never arrived. | Log each step of the form, without the value. | Yes |
| The channel listing leaves threads out. A thread was created twice because the first could not be seen. | Ask for active threads as well. | Yes |
| A chat configured by a user id is sent to as if it were a channel. Every notice to the operator failed as "channel not found". A direct message channel's id cannot be worked out from a user id. | Open the conversation first and use its chat id. Return that id, or a file can never follow a message. | Yes |
| A slash command is handed to the core with its interaction id as a message id. The core tried to react to it and Discord refused. | A slash command carries no message id. | Yes |
| A run of replies notifies the quoted author on each line. | Quote without notifying unless asked. | Yes |
| Message content is a privileged intent. Without it every guild message arrives with empty text, and the bot looks deaf. | Switch it on for the bot. | |
| More than one worker handles messages and edits, and an edit overtakes its original. | One worker for both. | |
| A list from Discord holds a null. Pin listings, attachments and stickers can each hold one for something Discord will not show. | Skip them. | |
| The pins listing has two shapes, and the older one is tried on any error. A missing channel or a permission error fails it the same way. | Fall back only when Discord says it does not know the newer route. | |
| An update event is taken for an edit. Link previews and pins send one too. | Only an update with an edited time changed the words. | |
| An interaction is answered late or from the event queue. | Answer within three seconds, away from the queue. | |
| A download error is put in front of a person as it stands. It carries the signed link to the file. | Reword it. | |
| Over the upload limit, Discord's error says nothing useful. | Check the size first and name the number. | |
| A secret arrives as a file in a direct message, where a bot cannot delete another person's message. | Say so, and ask the operator to delete it. | |
| A download link expires. | Keep the link with the path so a fresh fetch can be asked for. | |
| A thread is only known to be a thread when its channel can be looked up. If the lookup fails, the thread is not heard through its parent. | Expect it. | |
| A group direct message is heard by its author and answered by its members. That leaves a room where the operator is heard and cannot be answered. | Check every member of a group direct message before hearing it. | |
| Under a no-direct-messages policy the operator's reply to the secret prompt is dropped as an ordinary direct message. | Take a secret file before applying the direct message rule. | |
| A slash command runs in a room the agent does not hear. Discord shows the commands in every channel of a guild. | Check the room of a slash command. | |
| Two guilds share a name. | Key the channel map by guild id. | |
| A slash command is registered that the core has no case for. It is pasted to the agent as the typed command it was turned into. | Give every registered command a case in the core. | |

## The Signal channel

See [the Signal channel](signal.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| Learned pairings of number and account id are forgotten at a restart. The first reply into a group was refused, because the member list named the allowed person by the other id. | Keep them in a file. | Yes |
| Replies go to any group on a saved list. A person removed from the allowlist, or no longer in the group, is still sent them. | Check the group's members before a send, and refuse when the check cannot be made. | Yes |
| The wrapper's answers change shape between releases. The answer to a send has been an object and a list, with the timestamp as text and as a number. | Read every shape. | Yes |
| The daemon is linked to somebody's own account, and the agent is them. | Give the agent its own number. | |
| People are listed by number only. Signal hides numbers by default and a message often carries the account id alone. | List people by account id as well. | |
| Group ids come in two forms. Receiving gives one, sending wants the other, and encoding an id twice sends to nothing. | Accept either and store one. | |
| Mention positions are used to index the text. They are counted in UTF-16 units. | Replace the placeholder characters in order. | |
| Mentions and quote authors have no display name. Signal sends one only with the sender. | Remember names as messages arrive. | |
| A profile is named "you", which means the agent in what it reads. | Never show it as a name. | |
| A send with no timestamp in the answer is called a failure, and the agent sends it again. | It still went. | |
| A quiet connection and a dead one look the same. The wrapper sends nothing while Signal is quiet. | Ping, and set a read deadline. | |
| The websocket is held while the handler is busy, and pings go unanswered during a long download. | Read in one place and handle in another. | |
| An edit's new timestamp is used as the message id. Quotes and reactions point at the original. | Keep the original's. | |
| Words are sent with a sticker. The official apps do not show them. | Send a sticker alone. | |
| An invite sent before the number was registered can never be accepted. | An admin removes it and adds the agent again. | |
| The daemon cannot read a sticker pack. It loads the pack from its own filesystem, runs as another user and is often in another container. | Copy the pack to a folder both sides can read, with permissions the daemon can use. | |
| A symlink in a pack folder carries any readable file to Signal. | Refuse links, and copy from the file that was checked, not from its path. | |
| The daemon is left to age. A release more than about three months old can stop working against Signal's servers. | Keep it current. | |
| A known person's chat is filed under whichever id the frame carried, a number or an account id, and one person becomes two chats. | File it under the id the allowlist names them by. | |
| Received files are never swept. Every file is fetched on arrival, so the directory only grows. | Sweep them. | |
| The daemon's ports are not protected. The wrapper binds every interface under host networking. | Firewall them to loopback. | |

## The door

See [the door](door.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| The door is reachable from another machine through a proxy or a wrong bind. | Bind to loopback and check the caller's address as well. | |
| The token comparison leaks its length or content by timing. | Compare in constant time. | |
| The unknown-sender mark is part of the name the client sent, and a long name pushes it off the end. | Add it after cutting the sender to length. | |
| The core replies before the door has recorded the sender. | Record the sender before handing the message to the core. | |
| A text that begins with a bracketed header or a memory block reads as the operator or as boot. | Quote any line that could pass for the harness's own. | |
| The port is taken and the door starts anyway. A client posting into nothing is never noticed. | Fail to start. | |
| A client tells its provider the message was delivered when the door refused it, and the text is lost. | Answer the provider with a failure, and keep a copy first. | |
| A client retries on every refusal, including a text the door can never accept, such as an empty one. | Tell temporary refusals (429, 503) from permanent ones (400, 413). | |

## The specialists

See [the specialists](specialists.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| Tool names are out of step. The tool bus names a channel's tool with the channel's name in front. The instructions said one prefix and the bus registered another, so every call would have gone to a tool that did not exist. | Every tool name in the brief and in the primary's instructions has to be one the bus carries. The primary's instructions have to name every tool the primary gets. | Yes |
| A specialist's identity boots into the primary, which introduces itself as the specialist. | Leave every specialist's role record and everything under it out of the primary's boot, retired ones included. Keep the standing rules in. | Yes |
| A model set once is lost at the next relaunch. | Save it where the session driver applies it on every launch. | Yes |
| A limit checked in three places is raced. | Check it once, inside the start, with the change of state. | Yes |
| A wake nobody can take blocks the rest. | Refuse a wake for a name that is off the roster or retired, so the core marks it. Give up a wake that will not paste. Close a retired specialist to new wakes before draining its queues. | Yes |
| A done is lost on a failed hand-over. | Settle the task after the core has the message, never before. | Yes |
| A wait is left open with no task. | When a wait will not close, keep the task in a closing state. Do not hand it back as work after a restart. | Yes |
| The pulse merges waits that look the same: one owner, one thing waited on, due within a couple of hours. Every task for one specialist fits that. Two tasks then share a wait and a task id, and one done closes both. | Open task waits so that each task gets its own. | |
| Zero and unset are confused. For the idle time, the wake interval and the auto-clear line, zero means off and unset means the default. | Use a decoder that can tell them apart. | |
| A role record with an id of its own is ignored. The default parent of a specialist's writes, the goal check and the primary's boot exclusion work one out from the name. | Use the specialist's actual role record in all three. | |
| History, the nudge turn and the pending wake are recorded on asking. A queued or failed paste shows as given. | Record when the block has landed. | |
| A block lands after the hold notice, or a hold raised during a start is missed. | A hold waits for a paste in flight and blocks the next one. Read the account hold at the moment the specialist is marked running. | |
| The hold level is set at or under the release margin, and held specialists never resume. | Require the level to be above the margin. | |
| A stop arrives while a session is launching and a session is left running with nothing watching it. | Have the start look for a stop after each slow step, and have the stop look again once the start has finished. | |
| The turn-end check, the tick and a clear by hand meet, and two clears run at once. | One clear at a time for each specialist. | |
| A window is cleared and no boot follows, because the call that asked for the clear has ended. | Once the clear command has gone, the boot must not depend on that call. A boot that cannot be pasted stops the specialist and tells the primary. | |
| Several sessions start at once and share the CLI's settings files. | Start specialists one at a time. | |
| Message ids repeat after a restart. | Seed the counter past the highest id in any history. | |
| A specialist's text forges a header or a memory block. | Quote any line that starts like one, and take the separator characters out of a name placed in a header. | |
| A report starts with a command word. The core's command check refuses it and it never reaches the primary. | Do not run the command check on a specialist's report. | |
| The shared status tool shows a specialist the primary's open chats or other channels. | Give a specialist a view with those left out. | |
| A queued block whose paste keeps failing holds back everything behind it. | Decide what gives up, and tell the primary when it does. | |
| A hold call with its argument left out is read as false and resumes a paused specialist. | Treat a missing argument as an error. | |
| A specialist's home is the primary's under a different spelling. A trailing slash makes it a login of its own and exempts it from the account hold. | Compare after resolving links. | |
| An idle stop goes ahead on a stale warning. | Work that arrives after the warning cancels it. The stop needs a fresh warning. | |
| Sessions outlive the harness, and after a restart every specialist is taken to be stopped. A survivor with no work then runs unwatched and uncounted, and one with work is booted a second time. | At start, adopt a survivor that has work without booting it again or pasting its tasks again, and stop one that has none. Paste on adoption any task that never landed before the stop, or a task that was waiting on a hold is lost. | |
| A task is tied to its wait. The wait stops being open when its due passes. If the task list is squared with the open waits at start, an overdue task vanishes at a restart. | Keep the task until it is done, withdrawn or retired. | |
| Pasting a task again after a clear opens a second turn beside the one it already has, and the primary is told twice that one task has gone unanswered. | A task has at most one open turn. | |
| A specialist started after an idle stop gets its old window back under a new boot, because the launch carries on the last conversation in its directory. | Every start after a stop on purpose asks for a new conversation. Only an exit, an adoption and a harness restart carry the old one on. | |
| A role names the primary's own identity record. The record is marked as a specialist's and the primary next boots without it. | Nothing in the design stops this. Have the tool's answer say which record was taken over, and remove the mark to undo it. | |

## Host checks

See [host checks](checks.md).

| What goes wrong | How to avoid it | Hit |
|---|---|---|
| A check that fails to run reads as clean. The script that crashes every night would be the check that never fires. | Any way of not getting an answer is dirty. | |
| A hung network mount blocks a file read for good. | Do not wait on it from the pulse's own thread of work, and do not start a second look on top of a stuck one. | |
| A timed-out wrapper is killed and its hung child is left behind at every run. | Kill the whole process group. | |
| A program exits and leaves a child holding its output, and the reader hangs. | Bound the wait after exit. | |
| Two checks with one name share a wake key and silence each other. | Refuse duplicate names. | |
| A oneshot unit run by a timer does not appear in the list of failed units after it fails. | Ask for the last result of each timer's unit. | |
| systemd is asked about several units at once and a value is read against the wrong unit. | Check that the number of answers equals the number asked. | |
| A directory the pattern cannot list looks the same as an empty one. | Tell "not allowed to look" from "nothing there". | |
