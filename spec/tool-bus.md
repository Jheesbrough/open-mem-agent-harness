# The tool bus

Part of the [harness specification](../SPEC.md#the-tool-bus).

The session sees one tool server, named `harness`. Every tool the agent can
call is on it: the core's own, the memory's, and each enabled channel's
extras. The tools live in the core. The CLI reaches them through a small
bridge process, so the session can restart without the core noticing and the
core can restart without the session losing its tools for longer than a call.

```mermaid
flowchart LR
    A[The agent in the CLI] -- MCP over stdio --> B[The bridge]
    B -- list and call over a local socket --> C[The tool bus in the core]
    C --> D[Core tools]
    C --> E[Memory tools]
    C --> F[Channel tools]
```

## The table of tools

The bus holds a table of tools by name. Each tool has a name, a description
the agent reads, a schema for its arguments, a scope, and the work it does
when called.

- Tool names are unique. Two tools with one name is a fault in the build, and
  it must stop the start. It must not wait for the first call.
- A tool given no schema takes an object with no properties.
- A call answers with text the agent reads, or fails with a reason. A failure
  becomes a tool error with the reason as its text. It is never a protocol
  error.
- The table is complete before the bus starts serving: each channel's tools,
  the core's tools, and the memory's tools. Nothing is added afterwards.

## Who is calling, and scopes

Each call carries a caller identity. The empty identity is the primary. Any
other identity is a specialist that a module launched, such as
`specialists:ci`. See [the specialists](specialists.md).

Each tool has one of three scopes:

| Scope | Who may see and call it |
|---|---|
| Primary | The primary only. This is the default, so a tool that says nothing never leaks to a specialist. |
| Everyone | The primary and every specialist. |
| Specialists | Specialists only. The primary does not see it. |

Listing returns only the tools the caller may see. Calling a tool outside the
caller's scope is answered exactly as a call to a tool that does not exist. A
specialist is not told what the primary has.

A tool may read the caller to shape what it does, such as stamping who
wrote a record. It never uses the caller to decide whether it may run. The
bus has already decided that.

The identity is whatever the caller says it is. Nothing verifies it. The
socket is readable only by the Unix user the harness runs as, and that user is
the trust boundary. A process running as that user can call any tool as any
caller.

## The tools on the bus

Arguments and results are in [the core's tools](interfaces.md#the-cores-tools)
and [memory's tools](interfaces.md#memorys-tools). The descriptions the agent
reads are in
[core tool descriptions](exact-text.md#core-tool-descriptions) and
[memory tool descriptions](exact-text.md#memory-tool-descriptions).

| Tool | Scope | What it does | Behaviour specified in |
|---|---|---|---|
| `reply` | Primary | Sends a message to a chat | [The core](message-path.md#the-reply-tool) |
| `skip` | Primary | Closes a chat's turn without a word | [The core](message-path.md#edit-react-skip-and-the-conscience-check) |
| `edit` | Primary | Changes a message the agent sent | [The core](message-path.md#edit-react-skip-and-the-conscience-check) |
| `react` | Primary | Puts a reaction on a message | [The core](message-path.md#edit-react-skip-and-the-conscience-check) |
| `history` | Primary | Lists recent messages in a chat | [Channels](channels.md#what-a-channel-provides) |
| `conscience` | Everyone | Reviews a draft without sending it | [The conscience](conscience.md) |
| `status` | Everyone | Reports the health of the harness, scoped to the caller | Below |
| `request_secret` | Primary | Asks the operator for a credential, or on Signal a person on the allowlist for one of their own, filed where the agent never sees the value | [Login and model health](login-and-model-health.md) |
| `recall` | Everyone | The asked search | [Recall](recall.md) |
| `remember` | Everyone | Writes a record | [The store](store.md) |
| `open` | Everyone | Reads a record and its parents | [The store](store.md) |
| `revive` | Everyone | Puts a superseded record back | [The store](store.md) |
| `wake_done` | Everyone | Answers a wake | [The pulse](pulse.md) and [the core](message-path.md#wakes) |
| `proposals`, `accept_proposal`, `drop_proposal` | Primary | Lists, accepts or drops what instinct proposes | [Instinct](instinct.md) |
| `<channel>_<tool>` | The channel's choice | A channel's own extras | That channel's file |

The memory tools exist only when a store is attached, which the command
always does. See [the core](message-path.md#starting-up) for what "no store"
means.

`status` returns the agent's name and the session driver's name. With a
session it adds the model in use, the window size in tokens and whether the
session is busy. It always adds each channel's own status, the model-health
state, the chats with an open turn and the chats with a typing indicator up.
The operator's status command and the command's `status` mode show the same
text.

A specialist that calls `status` gets a scoped answer: its own model, its own
window size and its open asks, and whether the primary is busy. The core has
none of the first three. It asks the module that runs that specialist, found
by the caller identity's prefix as a wake's owner is, and adds the primary's
busy state. It never gets the primary's model or window, the
channels, the other specialists, or the chats with an open turn or an
indicator up. See [the specialists](specialists.md#what-a-specialist-cannot-reach).

Two things the bus does for the memory tools on the way through:

- `remember` from a specialist that writes a new id is filed under the
  specialist's own role record unless it names a parent. A correction of a
  record already stored keeps the parent it has, so a specialist correcting
  one of the primary's records does not move it under its role. Every write
  is stamped with the specialist's name. The
  stamp comes from the caller identity, so a record cannot claim another's
  name. Which record is the role record is the module's to say, since a
  specialist may be configured with a role id of its own. An identity that is
  not two plain names joined by a colon gets neither.
- `recall` embeds the query itself. If the embedder does not answer, the store
  searches the words alone and the answer carries that caveat.

## Channel tools

A channel hands the core its own tools when it is built. The core:

1. Prefixes each name with the channel's name and an underscore, so a Discord
   upload tool appears as `discord_upload_file`.
2. Wraps any tool the channel marked as speaking, so its words go through the
   conscience, a retry is not run twice, and the chat's turn closes after it.
   See [tools that speak](message-path.md#tools-that-speak).
3. Registers it with the scope the channel gave it.

## The bridge

The CLI is configured to spawn the bridge as a stdio MCP server
([the session driver](session.md) sets that up, and
[the command](command-line.md#mcp) has the mode). The bridge is the server
side of the [Model Context Protocol](https://modelcontextprotocol.io/specification),
over standard input and output, at whatever revision the CLI asks for when it
connects. It offers the tools capability and nothing else: no resources, no
prompts, no notices that the tool list changed. It must answer the
protocol's opening handshake, the request that lists tools and the request
that calls one. A call's result is one item of text. A tool error is that
same result with the protocol's error flag set, never a protocol-level
error. The bridge:

1. Reads its caller identity from an environment variable that the launcher of
   the session set. It is unset for the primary.
2. Lists the tools from the socket once, as that caller. If the core is not
   answering, it exits with an error that names the socket.
3. Serves each listed tool over MCP under the server name `harness`, with the
   description and schema the bus gave.
4. Forwards every call to the socket. A transport failure comes back to the
   agent as a tool error with the failure's text.

The bridge holds no state. Its tool list is the one it read at start, so a
session keeps that list until the CLI spawns the bridge again.

## The socket

The bus listens on a Unix socket in the state directory, readable and
writable by its owner only. It offers two requests: list the tools, and call
one tool with a name and arguments. Both carry the caller identity. The wire
format is the rebuild's choice, since both ends belong to the harness. The
current one is in [the tool bus socket](interfaces.md#the-tool-bus-socket).

Limits on a request, whatever the format:

- The start of a request, enough to know what is asked and by whom, must
  arrive within 5 s of the connection.
- The whole request, arguments included, must arrive within 30 s. A client
  that opens a call and then trickles its arguments would otherwise hold it
  open for as long as it liked.
- At most 8 MiB of a call's name and arguments is read.
- There is no limit on how long a call's work may take. A review or a send
  has its own clock.

A call's work is cancelled when the client goes away or the core stops.

### Binding

Two harnesses must never serve one socket, and a second must never steal the
first's clients.

1. Take an exclusive lock on a lock file beside the socket, waiting for any
   holder. Any locking the platform offers will do, as long as only one
   process holds it at a time and the system releases it if the holder dies.
2. Dial the socket. If something answers within 1 s, another harness is
   serving it. Stop with an error.
3. Remove a socket file nobody answers on. It is stale.
4. Bind, set the file's mode, and remember the identity of the file created.
5. Release the lock.

The lock file is never removed. Removing it would reopen the same race on the
lock. Without the lock, two harnesses starting together could both find nobody
answering. The second would then remove the first's freshly bound socket and
bind its own, leaving two cores, one of them on a path nothing dials.

The core binds the socket before it starts the session, so the bridge can
never attach to another harness.

### Stopping

1. Stop accepting, and give requests 2 s to finish. Then cut the connections
   that are left. A call stuck reading its body ends only when its connection
   does.
2. Wait up to 10 s for calls still running.
3. Remove the socket file only if it is still the file this bus created. A
   successor's file at the same path is left alone.

## When something is missing, slow or wrong

| Situation | What happens |
|---|---|
| Another harness answers on the socket | Binding fails and the core does not start. |
| A stale socket file is in the way | It is removed and binding goes on. |
| The core is down when the CLI spawns the bridge | The bridge exits with an error. The session has no harness tools until the CLI spawns it again. |
| The core goes down while a bridge is running | Each call fails as a tool error until the core is back. The tool list is kept. |
| A call names a tool that is missing or out of scope | A tool error saying there is no such tool. |
| A call's body is not valid | The request is refused. |
| A tool's work fails | A tool error with the reason. |
| A call ignores cancellation at shutdown | The bus stops waiting after 10 s. |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Header read | 5 s | Time for a request's headers to arrive | not recorded |
| Request read | 30 s | Time for a whole request, body included, to arrive | not recorded |
| Call body | 8 MiB | The most of a call's body that is read | not recorded |
| Liveness dial | 1 s | Deciding whether a socket file is served | not recorded |
| Graceful stop | 2 s | Before open connections are cut | not recorded |
| Call drain | 10 s | Wait for running calls at shutdown. Matches the core's own wait | not recorded |
| Caller name | 2 to 32 characters | Each half of a specialist's identity: a lower-case letter, then lower-case letters, digits or hyphens | the specialists' naming rule |
