# Configuration

Part of the [harness specification](../SPEC.md#configuration).

Every setting, once, with its default, its valid values and what it changes.
There is one configuration file. Its sections are `[agent]`, `[session]`,
`[memory]`, `[log]`, one `[modules.<name>]` for each module, and one
`[[checks]]` table for each host check.

## Rules for the whole file

- The file is TOML. Secrets are never in it. A setting that needs a secret
  names a file that holds it.
- A path that is absolute is used as it is. A path that is `~` or starts
  with `~/` is under the home directory of the user running the harness.
  A path that starts with `~name` is under the home directory of the user
  `name`, as a shell reads it, and never under the running user's own. Any
  other path is relative to the directory the configuration file is in,
  whatever directory the harness was started from. Every path in the file
  follows these rules, `[session] home` and each module's paths included.
- A `~name` for a user the machine does not know is refused when the file
  is read, in every path of `[session]` and `[memory]` and every module key
  ending `_file` or `_files`. In any other module path it is read as an
  ordinary relative path.
- A duration is text such as `150ms`, `8s`, `2.5s` or `26h`. A negative
  duration is refused when the file is read. A step given a clock below zero
  would run with none. For the durations in `[memory]`, `[[checks]]` and
  `[modules.discord]`, zero means the default. The specialists' two
  durations say what zero means in their own rows. A `[memory]` budget
  written as zero is the same number everywhere it is used: on the message
  path, in the store and on `doctor`'s line.
- A key the harness does not know is refused, with every unknown key
  listed. This holds for the top-level sections and, when a module reads its
  own section, for that section too. A typing mistake must never become a
  silent misrun.
- A retired setting is not an unknown key. It is a key the harness once read
  and no longer does, listed under [retired settings](#retired-settings). A
  file that still carries one is read, the key changes nothing whatever its
  value, and `run` logs a warning and `doctor` reports one, each naming the
  key and saying what to do. Removing a setting must not stop an install
  that set it at its next restart.
- A value outside a setting's fixed list of choices is refused in the same
  way. The error names the setting, the value and the choices. The choices
  are matched exactly as written in this file's tables, in lower case. For
  `[log] level`, `[log] format` and `[memory] instinct_mode` the file is
  refused as it is read. A module's own choices are refused when the module
  reads its section, and a driver name this build does not have when the
  driver is opened.
- A missing file, a syntax error or a refused key or value stops every
  subcommand that reads the configuration.
- An unset setting takes its default.
- Nothing is on unless its section says so. A module with no section is
  off.

## `[agent]`

| Setting | Default | What it changes |
|---|---|---|
| `[agent] name` | `harness` | The agent's name: in the status report, on its own lines in a chat's recent lines, in the typing question to the judge, and in what the writer is told. |
| `[agent] timezone` | `UTC` | The operator's clock. It decides the pulse's nights and digest hour, the due times in a wake and in the away line, the time named in the writer's wait prompt, and the time the quiet command answers with. It must be a zone name the system knows. `run` and `import` refuse to start otherwise, and `doctor` fails. |
| `[agent] operator_chat` | empty | The chat id where the core reports faults a room cannot see and where a re-login is carried out, for example `discord:111111111111111111`. Empty means the notices are not sent and no re-login can run. |
| `[agent] operator_name` | empty | The operator's name where the writer's record and wait prompts say who spoke. Empty, they say "the operator". It is also offered to a module that runs sessions, for a line written to a session. Nothing else uses it. |
| `[agent] operator_pronouns` | empty, read as `they/them` | The pronoun forms used for the operator in judge questions, in the `{they}_asked` and `{they}_said` state fields, in writer prompts and in the digest wake's instruction. `she/her`, `he/him` and `they/them` are read by their first word. Five forms separated by `/` are taken as given. See [pronouns](judge-and-writer.md#pronouns). |

## `[session]`

| Setting | Default | What it changes |
|---|---|---|
| `[session] driver` | `tmux` | Which session driver runs. `tmux` runs the CLI in a terminal multiplexer. `none` runs no agent and logs each paste, for trying a channel without a session. Anything else is refused. |
| `[session] tmux_session` | `harness` | The multiplexer session's name. It is given in the stall notice so the operator can attach. |
| `[session] claude_args` | none | Arguments added to the CLI's launch line. A `--model` or `--effort` here gives way to a choice the operator has since made in chat. The example configuration allows the harness's own tools without a prompt. Whether to run the CLI in an automatic permission mode is the operator's decision. |
| `[session] home` | the home of the user running the harness | The agent's home directory: where the CLI keeps its login, settings and transcripts. It is the base of the default state and secrets directories and of the directories no upload may come from. |
| `[session] dir` | the agent's home | The directory the CLI runs in and reads its own instructions file from. The boot file is written there, and a relative attachment path is read from there. |
| `[session] state_dir` | `.local/state/harness` under the agent's home | Where the tool bus socket and its lock, the session file, the operator's kept choices, the filed credential, the fallback record and each module's state live. Nothing in it may be sent as an attachment, except files a channel received. |
| `[session] models` | `claude-fable-5-2`, `claude-fable-5-1`, `claude-fable-5`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-haiku-5-5`, `claude-haiku-4-5` | The model table, in order of preference. It is what the operator's model command accepts, what a channel is told to offer as a name is typed, and the order a usage-limit fallback walks. |
| `[session] token_file` | empty | A file holding a long-lived token from the CLI's `setup-token`. Used only while the login is missing or expired. Not allowed together with `[session] base_url`. |
| `[session] base_url` | empty | The address of an Anthropic-compatible gateway to run the session on in place of a login. It must start with `http://` or `https://`, and must be set together with `[session] auth_token_file`. |
| `[session] auth_token_file` | empty | A file holding the gateway's key. It must be set together with `[session] base_url`. |
| `[session] secrets_dir` | `.secrets` under the agent's home | Where the secret request tool writes what the operator hands over. Nothing in it may be sent as an attachment. |

## `[memory]`

The rows run in this order: the store and the embedder, the judge, the
writer, the budgets, the conscience, the pulse, instinct.

| Setting | Default | What it changes |
|---|---|---|
| `[memory] store` | `data/recall.db` | The store's file. Created empty when missing. An empty path is refused. |
| `[memory] embedder` | `puregobert` | Which embedder driver runs: `puregobert` (in process, downloads its model once), `onnx` (only in a build made with that option) or `http` (an embeddings endpoint). A name this build does not have stops the start. |
| `[memory] cache_dir` | `harness/models` under `XDG_CACHE_HOME`, or under `.cache` in the home directory | Where the in-process driver downloads its model. The files go in a directory named `bge-small-en-v1.5` under it. |
| `[memory] model_dir` | empty | A directory that already holds the model. The in-process driver uses it in place of the cache and fetches into it any file that is missing. The ONNX driver requires it. |
| `[memory] workers` | 0 | Processor threads for one embedding call. Zero is the library's own choice for the in-process driver and 4 for the ONNX driver. |
| `[memory] embed_url` | empty | The embeddings server for the `http` driver, which requires it. |
| `[memory] embed_key_file` | empty | A file holding the bearer key for that server. |
| `[memory] embed_model` | `BAAI/bge-small-en-v1.5` | The model name sent to that server. The server has to run that model whatever name it gives it, and the start-up probe refuses one that does not. |
| `[memory] judge` | `none` | Which judge driver runs: `none`, `anthropic`, `openai`, `systemone` or `gemini`. An unknown name stops the start. `none` is the outage case and is warned about at every start. |
| `[memory] judge_model` | `claude-haiku-5-5` for `anthropic`, `gemini-decision-1` for `gemini`, none for the others | The model the judge asks for. Required for `openai`. |
| `[memory] judge_url` | Anthropic's API for `anthropic`, `http://127.0.0.1:11434/v1` for `openai`, Google's endpoint for `gemini`, none for `systemone` | The judge's endpoint or base. Required for `systemone`. For `anthropic` and `openai` a bare host, a base ending in `/v1` and the full endpoint are all accepted. For `gemini` and `systemone` it is used exactly as given. |
| `[memory] judge_key_file` | empty | A file holding the judge's API key. |
| `[memory] judge_headers` | none | Extra headers sent on every judge request, as a table of names to values. A header's letter case is kept. They replace a driver's own header of the same name. |
| `[memory] judge_logprobs` | false | For the `openai` judge only: read each yes or no from one token's log probabilities in place of a number in JSON. |
| `[memory] writer` | `none` | Which writer driver runs: `none` or `anthropic`. An unknown name stops the start. `none` is the outage case and is warned about at every start. |
| `[memory] writer_model` | `claude-haiku-5-5` | The model the writer asks for. |
| `[memory] writer_url` | Anthropic's API | The writer's base, when it is not the provider's own, in the same three forms as the judge's. |
| `[memory] writer_key_file` | empty | A file holding the writer's API key. With the `anthropic` writer and no key file, the harness does not start. |
| `[memory] embed_budget` | `150ms` | The longest one embedding of an incoming message may take. Past it the unasked search runs on the words alone. |
| `[memory] relevant_budget` | `2500ms` | The longest the whole unasked search may take. Past it the message is pasted without a block. |
| `[memory] review_budget` | `8s` | The longest the conscience may take in front of a reply. Past it the reply goes out `unchecked`. |
| `[memory] offer_above` | 0.8 | How sure the judge must be before the unasked search offers a record. See [choosing what to offer](recall.md#choosing-what-to-offer). Zero or unset means the default. A value under 0 or over 1 stops the start. |
| `[memory] boot_budget` | 30000 | Tokens allowed for the boot pack. Zero or less means the default. |
| `[memory] autoclear_tokens` | 150000 | The context size past which auto-clear warns the agent and then clears the window. 0 turns auto-clear off and leaves the window to the CLI's own compaction. A window whose boot left it near or past this is cleared half this figure above [where the boot left it](message-path.md#the-floor). A line above where the CLI compacts for the model in use never fires. See [auto-clear and the CLI's own compaction](message-path.md#auto-clear-and-the-clis-own-compaction). |
| `[memory] voice_file` | empty, meaning the built-in placeholder voice | A file holding the voice the conscience scores a reply against. A file that is named and cannot be read stops the start, and `doctor` fails. |
| `[memory] voice_off` | false | True means no voice score at all. |
| `[memory] seed_rules_file` | empty, meaning the ten built-in placeholder rules | A file of starting rules for the conscience, in [the seed rules file](interfaces.md#the-seed-rules-file) layout. A file that is missing or malformed stops the start, and `doctor` fails. |
| `[memory] seed_off` | false | True means no starting rules are seeded. |
| `[memory] shared_room_rule` | empty | The id of the one guideline that is asked about only when a reply goes to a shared room. |
| `[memory] disagree_skip` | `project`, `journal` | The kinds of record the conscience's two store checks never argue from. These kinds are accounts of a moment. |
| `[memory] own_repos` | none | Repository names whose documents describe this agent, so the claim check may hold them against a claim that does not name them. |
| `[memory] no_claims` | false | True turns the check of claims against the store off. |
| `[memory] chase_allowed` | false | True lets a wake say the agent may ask somebody about an overdue wait. When false, a chase is only logged. |
| `[memory] instinct_mode` | `propose` | `propose`: the agent accepts or drops what instinct suggests. `write`: instinct files it directly. Any other value is refused. |

The three time budgets and the auto-clear line are tuned. They are the
numbers the system this was ported from ran on.

Every other threshold, clock, cap and length limit in memory is a fixed
number and is in the Numbers table of its part.

### Retired settings

These keys are read and ignored, with a warning, as the rules above say.

| Key | What it was | What holds now |
|---|---|---|
| `[memory] instinct_gates` | `work` or `general`: which of two sets of gate questions [instinct](instinct.md) asked, and which wording the writer's record prompt used | There is one set of gate questions and one wording, the ones `general` chose. A file that left the key out ran on `work`, so it now keeps what it is told about people as well as decisions |

## `[log]`

| Setting | Default | What it changes |
|---|---|---|
| `[log] level` | `info` | The least severe line that is logged: `debug`, `info`, `warn` or `error`. Any other value is refused. |
| `[log] format` | `text` | `text` gives plain lines. `json` gives one JSON object for each line. Any other value is refused. |

Log lines go to standard error.

## `[modules.<name>]`

The keys every module shares.

| Setting | Default | What it changes |
|---|---|---|
| `[modules.<name>] enabled` | false | Turns the module on. It must be true or false. Any other value is refused, never read as off. A module that is enabled and is not part of this build stops the start. |
| Any key ending `_file` or `_files`, at any depth under `[modules]` | none | Read by the module that owns it. The core also treats every such value as a credential file, whether or not the module is enabled, and refuses to send it as an attachment. A new module's settings for secrets must follow this naming to be covered. |

Each enabled module is given a state directory of its own, named after the
module, under `[session] state_dir`, and the same path rules as the rest of
the file. A key in a module's section that the module does not know is
refused when the module reads it.

The files named by `[session] token_file`, `[session] auth_token_file` and
the key files in `[memory]` are refused as attachments in the same
way, and so is the configuration file itself.

## `[modules.console]`

| Setting | Default | What it changes |
|---|---|---|
| `[modules.console] enabled` | false | Turns [the console channel](channels.md#the-console-channel) on. The example configuration turns it on. |
| `[modules.console] name` | `operator` | How the person at the keyboard is named to the agent in the header. |

## `[modules.discord]`

See [the Discord channel](discord.md).

| Setting | Default | What it changes |
|---|---|---|
| `[modules.discord] enabled` | false | Turns the channel on. |
| `[modules.discord] token_file` | none | The file holding the bot token. |
| `[modules.discord] token_env` | `DISCORD_TOKEN`, when no file is set | The environment variable holding the token. |
| `[modules.discord] operator` | none | The operator's user id. It wins over the access file's. Either this or `[modules.discord] access_file` must be set. |
| `[modules.discord] access_file` | none | [The access file](#the-discord-access-file). |
| `[modules.discord] guilds` | none, meaning every guild | The guilds served. Joined with the access file's list. |
| `[modules.discord] home_guilds` | none | The operator's own guilds, where a reply is not said in company. Joined with the access file's list. |
| `[modules.discord] dm_policy` | `allowlist` | Who the agent exchanges direct messages with: `allowlist`, `operator` or `none`. Any other value stops the start. The secret prompt to the operator, and the operator's answer to it, are the one exception under `none`. |
| `[modules.discord] names` | none | Extra names the agent answers to, besides the bot's username and global name. |
| `[modules.discord] state_dir` | the module's own state directory | Where attachments are kept. |
| `[modules.discord] attachment_cap_mb` | 25 | The largest file downloaded on arrival, in MiB. Zero or less means the default. |
| `[modules.discord] watchdog_silence` | `5m` | How long the gateway may be silent before the watchdog probes. Zero means the default. |
| `[modules.discord] probe_message` | none, meaning the last message sent | A message of the bot's own for the watchdog to react to, written as the channel id, a slash and the message id. |

### The Discord access file

The file named by `[modules.discord] access_file` is a JSON object that the
operator edits. It is read again for every message, so a change takes effect
with no restart. Every id is a string. What each key allows, and what happens
when the file cannot be read, are in [who is heard](discord.md#who-is-heard).

| Setting | Default | What it changes |
|---|---|---|
| `operator` | none | The operator's user id, when `[modules.discord] operator` is not given. |
| `guilds` | none | Guilds served. |
| `home_guilds` | none | The operator's own guilds. |
| `guild` | none | One guild, for older files: a home guild, the default for creating a channel, and served once any list limits the guilds. |
| `allowed_channels` | none, meaning no rooms | Guild channels heard and acted in. |
| `allowed_users` | none | Who may exchange direct messages besides the operator. |
| `room_users` | absent, meaning everyone in an allowed channel | Who is heard in allowed channels besides the operator. An empty list means the operator alone. |
| `mentions_only` | none | Guilds, channels or thread parents heard only on a mention or a reply. |
| `always_on` | none | Channels heard in full inside a mentions-only guild or channel. |

## `[modules.signal]`

See [the Signal channel](signal.md).

| Setting | Default | What it changes |
|---|---|---|
| `[modules.signal] enabled` | false | Turns the channel on. |
| `[modules.signal] number` | required | The agent's own number, in international form starting with `+`, such as `+447700900000`. |
| `[modules.signal] daemon` | `http://127.0.0.1:8090` | The wrapper's address. It must be an HTTP or HTTPS address with a host. The default is this project's choice of port, not the wrapper's own. Set it to wherever the wrapper is run. |
| `[modules.signal] rpc` | `127.0.0.1:6001` | The daemon's JSON-RPC socket, as a host and port. Set it to wherever the daemon listens. |
| `[modules.signal] allow` | required, at least one | Numbers or account ids that are heard. |
| `[modules.signal] operator` | none | The operator. It must be an entry of `[modules.signal] allow`. |
| `[modules.signal] state_dir` | the module's own state directory | Where received files, the groups file and the identity file are kept. |
| `[modules.signal] share_dir` | none | A folder both the harness and the daemon can read, needed to upload a sticker pack. |
| `[modules.signal] share_dir_daemon` | the same as `[modules.signal] share_dir` | That folder as the daemon sees it. It is not resolved as a local path. |
| `[modules.signal] groups_addressed` | `when_spoken_to` | When a group message counts as addressed. `always` marks every one. Any other value stops the start. |
| `[modules.signal] home_groups` | none | Group ids that are the operator's own, where a reply is not said in company. Either form of a group id is accepted. |
| `[modules.signal] group_check` | `live` | What a send into a group needs. `live` asks the daemon who is in the group. `saved` trusts a group already on file. Any other value stops the start. |
| `[modules.signal] split_at` | 0, meaning send whole | Cut replies into messages of at most this many characters, from 1 to 16,384. |

## `[modules.door]`

See [the door](door.md).

| Setting | Default | What it changes |
|---|---|---|
| `[modules.door] enabled` | false | Turns the door on. |
| `[modules.door] port` | 8781 | The loopback port. |
| `[modules.door] token_file` | required | The file holding the shared token, at least 16 characters. |
| `[modules.door.replies]` | none | A table of sources to addresses. Replies for a source are posted to its address. A source with none is one-way. Each must be an HTTP or HTTPS address on loopback: a loopback IP address written out (`127.0.0.1`, `::1`) or `localhost`. No name is looked up, and any other host stops the start. The address holds no secret, because the door's token is what a client checks. |

A client of the door has settings of its own, outside this file. See
[an example client](door.md#an-example-client-a-text-message-hook).

## `[modules.specialists]`

See [the specialists](specialists.md).

| Setting | Default | What it changes |
|---|---|---|
| `[modules.specialists] enabled` | false | Turns the specialists on. Off, nothing below is read and none of their tools exist. |
| `[modules.specialists] max` | 4 | How many specialists may be starting or running at once, held ones included. The primary is not counted. A whole number of at least 1. |
| `[modules.specialists] model` | none | The model a specialist starts on when its roster entry names none. With none here either, it starts on the model the primary is on at that moment. The name is passed to the CLI as written. |
| `[modules.specialists] idle_stop` | `2h` | How long a running specialist may have nothing to do before the idle-stop exchange. `0s` means never. |
| `[modules.specialists] wake_every` | `30m` | How long a specialist with work in hand may sit quiet before a regular wake. `0s` means no regular wakes. Any other value must be at least 5 minutes, since under that the wakes would cost more window than the work. |
| `[modules.specialists] hold_at` | 80 | The percentage of the primary login's fullest usage window at which every specialist on that login is held. It must be above 10 and at most 100. They resume 10 points under it, so at 10 or less they never would. |
| `[modules.specialists] peers` | true | Whether a specialist may tell another specialist. When false, everything goes through the primary. |
| `[modules.specialists] boot_budget` | 12000 | The token budget for a specialist's boot. Zero or less means the default. |
| `[modules.specialists] autoclear_tokens` | 120000 | The window size at which a specialist's auto-clear exchange begins. 0 turns auto-clear off. Measured from [the floor](message-path.md#the-floor), as the primary's is. |

One table for each configured specialist,
`[modules.specialists.roster.<name>]`. The table's name is the specialist's
name and must pass [the name rule](specialists.md#declaring-a-specialist).

| Setting | Default | What it changes |
|---|---|---|
| `role` | `identity:specialists/<name>` | The id of the role record. |
| `brief` | none | The text the role record is written from when the store has no record under that id. Looked at each time the harness starts. Ignored once the record exists. With no record and no brief the specialist still runs, with no memory of its role. |
| `dir` | a `work` directory inside the specialist's state directory | Where the CLI runs and reads its instructions file. |
| `home` | the primary's home directory | A different login for this specialist. One with its own login is outside the account hold and is held only by its own usage-limit error or by hand. |
| `claude_args` | `[session] claude_args` | The CLI's launch arguments for this specialist. This is where a read-only permission mode would be set. |
| `model` | `[modules.specialists] model` | This specialist's starting model. |
| `always` | false | Start it with the harness, never idle-stop it, and wake it regularly even with no task or goal open. For a specialist that watches something. |
| `wake_every` | `[modules.specialists] wake_every` | This specialist's own interval, with the same limits. |

The `specialists_add` tool can set `role`, `brief`, `model`, `dir`, `always`
and `wake_every` for a specialist added at run time. A login of its own and
launch arguments can only be set in the configuration.

## `[[checks]]`

One table for each [host check](checks.md). With no `[[checks]]` table there
are no host checks. A kind reads only its own keys, and a key it does not
know is refused.

| Setting | Default | What it changes |
|---|---|---|
| `[[checks]] name` | required | The check's name. It goes into the wake key. Lowercase letters, digits, dash and underscore, starting with a letter or digit, 40 characters at most, and used by one table only. |
| `[[checks]] kind` | required | `systemd`, `file_age` or `command`, or a kind a separate build adds. |
| `[[checks]] ignore` (for `systemd`) | none | Whole unit names that are never reported. Each must contain a dot. |
| `[[checks]] user` (for `systemd`) | false | True asks the user's service manager. |
| `[[checks]] glob` (for `file_age`) | required | The pattern whose newest match is looked at. |
| `[[checks]] max_age` (for `file_age`) | `26h` | How old the newest match may be. |
| `[[checks]] argv` (for `command`) | required | The program and its arguments, as a list. |
| `[[checks]] timeout` (for `command`) | `20s` | How long the program may run. `30s` at most, which is what the pulse gives one check. |

## Environment variables

| Setting | Default | What it changes |
|---|---|---|
| `HARNESS_CONFIG` | unset | The configuration file's path when `-config` is not given. |
| `HARNESS_STATE` | set by the session driver on every launch | The state directory the statusline hook writes the session file to. |
| `HARNESS_AS` | unset for the primary | The identity of a specialist's session, read by the tool bridge. |
| `XDG_CACHE_HOME` | unset | The base of the default model cache. |
| `HF_TOKEN` | unset | Sent as a bearer token when the embedding model is downloaded. |
| `ONNXRUNTIME_LIB` | unset | The path of the ONNX Runtime library, for the ONNX driver. |
| The variable named by `[modules.discord] token_env` | unset | The Discord bot token, when no token file is set. |
