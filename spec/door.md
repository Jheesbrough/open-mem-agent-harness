# The door (optional)

Part of the [harness specification](../SPEC.md#the-door-optional).

The door lets other programs on the same machine put a message in front of the
agent: a webhook for inbound texts, a scheduled job, a script. Those programs
must not paste into the session themselves. Two writers pasting into one
session interleave and garble each other. The door gives them one small HTTP
endpoint, and the message then travels [the message path](message-path.md#an-inbound-message)
like any other.

Whatever comes through the door was written by someone outside, so none of it
is trusted. The token is the only key. The body is capped. No line of the text
may pass for a header or a memory block of the harness's own.

The door holds no phone numbers and knows no provider. Those belong to the
client. It implements the contract in [channels](channels.md), with no extra
tools.

The request, its answer and the reply post are the project's own format.
Client programs are written against them, so they are fixed and given exactly
here.

## Who can reach it

The door listens on the IPv4 loopback address, `127.0.0.1`, on
`[modules.door] port`, and on nothing else. A port that is already taken stops
the start. A client posting into nothing would never be noticed.

It serves one request: `POST /inject`. Any other method or path is refused.
How is the HTTP server's choice.

Replies go out to loopback as well. Each address in `[modules.door.replies]`
must be an HTTP or HTTPS address whose host is a loopback IP address written
out (`127.0.0.1` or any other address in `127.0.0.0/8`, or `::1`) or the word
`localhost`. Any other host stops the start. The door sends its token with
every reply, and the token must not leave the machine. A client that has to
reach the network does so itself.

The host is judged as written. No name is looked up, so
`127.0.0.1.example.net` is refused, and so are a short or numeric form of an
address (`127.1`, `2130706433`) and an address with a zone.

The same holds when a reply is posted:

- A redirect is never followed. The token would go with it to whatever host
  it named. A redirect is a failed reply.
- A connection is opened only to a loopback address. `localhost` is a name,
  and if the machine resolves it to anything else the reply fails before the
  token is sent.
- No proxy is used, whatever the environment says.

## How access is checked

Each request goes through these checks in order, and stops at the first that
fails. A refusal is counted, logged with the caller's address, and answered
with the status shown.

| Order | Check | Status when it fails |
|---|---|---|
| 1 | The caller's address is a loopback address. The listener is bound to loopback already, so this catches a proxy or a wrong bind | 403 |
| 2 | The `X-Inject-Token` header equals the token, compared in constant time | 401 |
| 3 | The rate limit has a token left | 429, with the header `Retry-After: 1` |
| 4 | The body is at most 65,536 bytes | 413 |
| 5 | The body is one JSON object whose fields have the types below | 400 |
| 6 | `reply_url` is absent, null or empty | 400 |
| 7 | The text is not empty after cleaning | 400 |
| 8 | The core takes the message within five seconds | 503 |

Checks 1 to 3 are made before any of the body is read. The size limit is
judged on the bytes read, not on a declared length. The request's
`Content-Type` is not checked.

The token is read once at start from `[modules.door] token_file` and trimmed.
The path follows [the rules for every path](configuration.md#rules-for-the-whole-file)
in the configuration file: a relative one is read from the directory that
file is in, not from the directory the harness was started in.
The door refuses to start without a token file, or with a token shorter than
16 characters.

A non-empty `reply_url` is refused, where ignoring it would be as safe, so a
client still sending one finds out that replies go only where the
configuration says.

## The rate limit

The door has one token bucket for all callers and all senders. It holds 20
tokens and refills at one a second. Every request that passes the token check
spends one, whether or not it is then accepted. A number that receives texts
can be flooded. The session must not be.

## The request and the answer

### Request

`POST /inject` with the header `X-Inject-Token` and a body that is one JSON
object in UTF-8. Clients should send `Content-Type: application/json`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `source` | text | No. Absent, null or empty means `local` | A short word for where the message came from, such as `sms` |
| `from` | text | No. Absent, null or empty means no sender | Who sent it |
| `text` | text | Yes | The words |
| `unlisted` | true or false | No. Absent or null means false | True when the client does not know the sender |
| `reply_url` | text | Must be absent, null or empty | Refused. See above |

A field of the wrong type, such as a number for `source`, fails check 5. A
field not in the table is ignored.

```json
{"source": "sms", "from": "+447700900002", "text": "Running ten minutes late", "unlisted": false}
```

How each field is cleaned:

| Field | Cleaning, in order |
|---|---|
| `source` | Trim. Lower-case. Remove every character except `a` to `z`, `0` to `9`, `_` and `-`. Cut to 32 characters. If nothing is left, use `local` |
| `from` | Remove every character except the ASCII letters, the digits, `+`, space, `.`, `_` and `-`. Trim. Cut to 32 characters. Trim again. May be empty |
| `text` | Turn every CR LF and every lone CR into LF. Cut to 4,000 Unicode code points. Put `> ` in front of every line whose first character after any leading whitespace is `[` or `<`. Trim the whole |

Quoting the lines that begin with `[` or `<` keeps a text from passing itself
off as a message from another channel or as a block the core writes.

### Answer

When the message is accepted: status 200, `Content-Type: application/json`,
and one JSON object.

| Field | Type | Value |
|---|---|---|
| `accepted` | true or false | Always true |
| `chat_id` | text | The chat the message was filed under |
| `message_id` | text | The message's id, a whole number written as text |

```json
{"accepted": true, "chat_id": "door:sms:+447700900002", "message_id": "1"}
```

A refusal has the status from the table above and a plain-text body: the
reason, one line. The reasons are in
[door refusals and errors](exact-text.md#door-refusals-and-errors). A client
should treat 429 and 503 as "try again" and 400, 401, 403 and 413 as final.

## How a door message becomes an inbound

- The chat is `door:` and the source, and when there is a sender, a colon and
  the sender with its spaces removed. Each sender is a chat of their own, so a
  reply names whom it is for. One chat for each source would send a reply to
  whoever wrote last.
- The room is the source.
- The author's id is the sender as cleaned, spaces kept. The handle and
  display name are the same, or `?` when the request named nobody.
- When the request said `unlisted`, the handle and display name are the sender
  followed by the word `unlisted`. The door adds the mark itself, after the
  cut on the sender's length, so a long or crafted sender can neither push it
  off nor spell it. The mark is not part of the id or of the chat id. The
  [header rule](message-path.md#what-the-session-is-pasted) leaves the id out
  when the handle already contains it, so the agent reads the sender followed
  by `unlisted` and nothing repeated.
- The message is always addressed. Nobody posts through the door by accident.
- The room is never shared, and the sender is never the operator.
- The message id is a counter that starts at one each time the harness starts.
  Replies draw their ids from the same counter.

Before the message is handed to the core, the door records the cleaned sender,
spaces kept, against the chat. The core can take the message and reply before
the request handler runs again.

A door sender is never the operator, so a text shaped like a harness command
is refused by the core. The door has no reactions, so the refusal is said in
words and goes back to the sender through the reply address. See
[operator commands](message-path.md#operator-commands).

## Where replies go

A reply goes to the address configured for the source under
`[modules.door.replies]`, and nowhere else. An address taken from a request
would let anyone holding the token aim the agent's words, and the token with
them, at any address the door can reach.

1. The chat id must be a door chat.
2. A reply must have words and no files. The door carries text only. A reply
   with a file, or with no text, is refused with an error that says so, and
   nothing is posted.
3. If the source has no configured address, the send fails with an error
   saying the door is one-way for that source. The agent can then tell the
   person some other way.
4. The recipient is the sender recorded for the chat. If the door has not
   heard from that chat since it started, the recipient is the sender part of
   the chat id. A reply after a restart still reaches its sender. A chat with
   no sender, such as `door:cron`, has an empty recipient.
5. The door posts to the address and waits up to thirty seconds. It follows
   no redirect and connects only to loopback, as in
   [who can reach it](#who-can-reach-it).
6. Any status from 200 to 299 is success, and the answer's body is ignored.
   Anything else, a redirect included, or no answer in time, is an error that
   carries the status and the first 300 bytes of the answer's body. The agent
   sees it.

### The reply post

`POST` to the configured address, with `Content-Type: application/json`, the
header `X-Inject-Token` holding the door's own token, and a body that is one
JSON object. The client gave that token to get in, so it can check the same
token on the way back. All four fields are always present and are text.

| Field | Holds |
|---|---|
| `source` | The source part of the chat id |
| `to` | The recipient, from step 4. Empty for a chat with no sender |
| `text` | The whole reply. It is not split and may hold line breaks |
| `reply_to` | The id of the message being answered, when the agent gave one. It is an id the door issued in an earlier answer. Empty otherwise |

```json
{"source": "sms", "to": "+447700900002", "text": "No rush, see you then", "reply_to": "1"}
```

The other operations of a channel are small. An edit is refused, since a
message through the door cannot be changed once sent. A reaction and a typing
indicator have nowhere to go and succeed without doing anything. History is
empty.

## What it keeps

Everything is in memory and is lost at a restart: the sender recorded for each
chat (at most 256, the one heard from longest ago dropped first), counts of
accepted and refused requests, and the time of the last inbound. Status shows
these, the listening address, and for each chat whether a reply is possible.

## When something is missing, slow or wrong

| What | What the door does |
|---|---|
| No token file, an unreadable one, or a short token | Refuses to start |
| A reply address that is not a loopback HTTP or HTTPS address | Refuses to start and names the source |
| The client answers a reply with a redirect | The send fails with the redirect's status. Nothing is posted anywhere else |
| `localhost` resolves to an address that is not loopback | The send fails before anything is sent |
| The port is taken | Refuses to start |
| The core does not take a message in five seconds | Answers 503. The sender is already recorded, and the request is not counted as accepted |
| The client goes away while waiting | The request is abandoned |
| The reply address is down, slow or refuses | The send fails with the reason, which the agent sees |
| A source with no reply address | The send fails as one-way |

## An example client: a text-message hook

This section is an illustration. The hook is not part of the harness, and
nothing in the harness depends on it. A build writes its own client for
whatever it wants to connect.

A text-message provider that delivers inbound texts by webhook can be joined
to the door by a small program beside the harness:

```mermaid
flowchart LR
  P[Provider] -->|webhook| H[Hook]
  H -->|POST /inject| D[Door]
  D --> S[Session]
  D -->|reply post| H
  H -->|send call| P
```

- Inbound, the hook takes the provider's call, keeps its own copy of the
  text, and posts it to the door with source `sms`, the sender's number, and
  `unlisted` true when the sender is not on its own list of known senders.
  It tells the provider the text was received only when the door answered
  200. On 429 or 503, or when the door gives no answer or a status it does
  not define, it answers the provider with a failure that asks for the text
  again. On 400, 401, 403 or 413 it answers with a failure that does not:
  the door would refuse the same text again, and a hook that asked for it
  again would have it delivered without end. The hook's own copy is what is
  left of such a text, and the hook logs where it is.
- Outbound, the hook listens on loopback for the door's reply post, checks
  the token, and sends `text` to the sender in `to` through the provider.
  The sender may be a number in any form or a sender name. Whether it can
  be sent to is the provider's answer, which the hook passes back and the
  agent sees. The token is the check. The reply address needs no secret of
  its own, so none goes in the harness's configuration. A hook that cannot
  send, because it has no provider settings or cannot read its send
  password, answers the reply post with a failure and a line saying which,
  and never with no answer.
- The hook keeps the token on the machine as the door does. It posts only to
  a door address that is a loopback IP, follows no redirect, and answers a
  reply post only from a caller on loopback.
- Unknown senders are passed on, marked. A sender that is not a number, such
  as a short sender name, must still get through. The mark keeps a stranger's
  text from reading as a known sender's.

The agent sees a message on `door:sms:+447700900002`, and a reply to that
chat id goes back out as a text to that number.

The hook faces the provider on the network. The door never does.

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Request body | 65,536 bytes | The JSON body of one request | not recorded |
| Text | 4,000 characters | What the session is asked to read from one message | not recorded |
| Sender | 32 characters | The cleaned sender | not recorded |
| Source | 32 characters | The cleaned source | not recorded |
| Burst | 20 requests | The rate limit's bucket | not recorded |
| Refill | 1 a second | The rate limit | not recorded |
| Core handoff wait | 5 seconds | How long a request waits for the core | not recorded |
| Reply wait | 30 seconds | One reply post to a client | not recorded |
| Shortest token | 16 characters | The token file | not recorded |
| Sender records | 256 | Chats remembered, oldest dropped first | not recorded |
| Header read wait | 5 seconds | Reading a request's headers | not recorded |
| Request read wait | 30 seconds | Reading a whole request | not recorded |
| Error body kept | 300 bytes | How much of a client's refusal is shown | not recorded |
