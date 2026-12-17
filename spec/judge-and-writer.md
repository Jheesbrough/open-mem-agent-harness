# The judge and the writer

Part of the [harness specification](../SPEC.md#the-judge-and-the-writer).

Two small outside models do the choosing and the filing. The judge answers
named questions about a piece of state with numbers. The writer writes prose.
They are separate roles because they fail differently and are priced
differently, and because the writer is never trusted alone. The judge decides
what goes into memory and the writer only supplies the words for a decision
already made. A generating model that decides what the agent remembers fills a
store with plausible things nobody said.

Both roles have a setting of `none`. Every caller has a branch for a role that
does not answer, so the harness runs without either, with duller results. The
callers are [recall](recall.md), [the conscience](conscience.md),
[instinct](instinct.md), [the consolidator](consolidator.md) and
[the core](message-path.md).

## The judge

### The question contract

A call hands the judge one state and a set of named questions about it. The
state is any value that can be written as JSON. Each question has a key, a
text, and optionally a list of labels. Question texts point at parts of the
state by path, written `state.field`.

| Question | Answer |
|---|---|
| No labels | A probability from 0 to 1 that the answer is yes. 0.5 means the judge cannot tell |
| With labels | A score, which is a position on the labels from 0 for the first to the count less one for the last. The one score question in the harness has four labels, so 0 to 3 |

A score is a fraction, never rounded to a label. The thresholds it is read
against sit between labels, so a judge that returns 1.49 has said something
different from one that returns 1.0. A driver whose model can only pick one
label gives that label's position as a whole number. Every score also has a
probability form, which is the score divided by the highest position.

A call can come back three ways:

| Result | Meaning |
|---|---|
| Answers for some or all keys | Each key present was answered. A key that is absent was not answered |
| No answers, no error | The judge did not answer: no credential, a timeout, an HTTP error, an unreadable reply |
| An error | The request could not be built at all |

A missing answer is never zero. Reading a missing answer as zero once passed
rules that had never been checked. A value that is not a finite number is also
no answer, because it fails every comparison and a caller would take the wrong
branch.

The judge also reports whether asking has any chance, so a caller can skip
work that only feeds a question nobody will answer.

A caller may name what a call is for. Drivers ignore the name. It is recorded
on [the tape](tape.md).

### Reading a model's reply

Two drivers ask a general model for a JSON object and read it the same way:

1. Take the first balanced `{ ... }` in the reply. Code fences and prose
   around it are ignored. Braces inside strings do not count.
2. For a question with labels, the value must be a string equal to one of the
   labels, ignoring case and surrounding space. Its position is the score.
   Anything else is no answer.
3. For a yes/no question, accept a number, a string that holds a number, or a
   boolean, where true is 1 and false is 0. Clamp the result to 0 to 1.
4. A value that is not finite is no answer for that key. The other keys
   stand.
5. If no key was answered, the whole call is "did not answer".

Small models in JSON mode do all three of number, quoted number and boolean.

### Wide judges and packing

Some judges answer many independent questions over one input in a single
pass, at close to the latency of one question. Such a judge declares a width,
which is how many questions one call should carry. A judge with no width
takes one question set to a call. Whatever sits between a caller and the
judge, such as the tape's recording of calls or the roles watch, must not
hide the judge's width from the caller.

A caller with many small question sets, each over its own state, hands them
over as a batch and gets one set of answers back for each.

- For a judge with no width, each set is its own call, and the caller's own
  limit on calls in flight applies.
- For a wide judge, whole sets are grouped into calls of at most the width in
  questions. A set is never split, because half its questions would be judged
  without their state. A set bigger than the width goes alone. The calls run
  at the same time.

Packing a group into one call:

1. The state becomes one object with an `items` member. Each set's state sits
   under its own item id, `i0`, `i1` and so on, numbered across the whole
   batch.
2. Each question's key becomes the item id, a slash, and the original key.
3. Each question's text gets
   [a prefix that points it at its item](exact-text.md#judge-packed-question-prefix),
   and every `state.field` path in it is rewritten to `state.items.<id>.field`.
   A path is the word `state.` followed by a letter or underscore, not
   preceded by a letter, digit, underscore or dot. The words "the state." at
   the end of a sentence are left alone.
4. Answers are handed back to the set and key they came from.

[The conscience](conscience.md) uses this for its claim pairings and subject
questions. On twenty labelled pairings a packed call scored the same as one
call for each (39 of 40 right), and took 234 to 366 ms for forty questions
against 721 ms for twenty single calls at once.

### Drivers

`[memory] judge` picks the driver. `[memory] judge_model`, `[memory] judge_url`,
`[memory] judge_key_file`, `[memory] judge_headers` and `[memory] judge_logprobs`
configure it.

| Driver | Talks to | How it gets a probability | Width |
|---|---|---|---|
| `anthropic` | Anthropic's Messages API | Structured output pinned by a JSON schema | None |
| `openai` | Any OpenAI-compatible chat completions endpoint | JSON mode, or the probabilities of one answer token | None |
| `gemini` | Google's Decisions API | The API returns a number for each typed question | 100 |
| `systemone` | Any endpoint that speaks the systemone protocol | The endpoint returns a number for each typed question | None |
| `none` | Nothing | Never answers | None |

The request and response shapes below are fixed formats that belong to each
provider. They are given as this project sends and reads them.

- `anthropic` and `openai` have public documentation. Check both against it
  before building, because providers change versions, field names and model
  names.
- `gemini` and `systemone` have no public reference a builder can check from
  here. For those two, this specification is the reference. Each is given in
  full below: what is sent, every field that is read, and what is ignored.

The state is written into a request as compact JSON. Key order and spacing
are free. The order of the questions in a prompt or a request is free.

All drivers post JSON with a `Content-Type` of `application/json`, send a
`User-Agent` of `harness (judge)`, read at most 1 MiB of reply, and treat any
status outside the 200s as a failed attempt. Headers from
`[memory] judge_headers` are added last and replace a driver's own header of
the same name. That is for a gateway that wants the credential under another
name, or a routing header.

The credential is read once at start and never logged. `[memory] judge_key_file`
holds it. A file that is named and cannot be read stops the harness from
starting.

#### anthropic

One request answers every question.

- URL: `https://api.anthropic.com/v1/messages`. With `[memory] judge_url` set,
  the URL is that base followed by `/v1/messages`. A bare host, a base that
  already ends in `/v1`, and the full endpoint all give the same URL.
- Headers: `anthropic-version: 2026-10-21` and `x-api-key: <key>`.
- With no key the driver opens and reports itself unavailable.

Request body:

```json
{
  "model": "<[memory] judge_model>",
  "max_tokens": 1024,
  "system": "<the system prompt>",
  "messages": [{"role": "user", "content": "<the user message>"}],
  "thinking": {"type": "disabled"},
  "output_config": {
    "effort": "low",
    "format": {"type": "json_schema", "schema": {"...": "see below"}}
  }
}
```

The system prompt and the layout of the user message are under
[the Anthropic judge prompt](exact-text.md#judge-prompt-for-the-anthropic-driver).
Thinking is off and effort is low because the questions are yes or no and
somebody is waiting.

The schema is an object with one property for each question key. Every key is
required and no other property is allowed. Keys go out as the caller wrote
them, as property names and in the user message. They include record ids such
as `guideline:no-waffle` and the reserved voice key. Whether the API takes
every such name as a property name is not recorded. If it refuses one, send
the keys under plain names and map the answers back, as the `gemini` driver
does.

| Question | Property |
|---|---|
| Yes/no | `{"type": "number", "description": "<question text> Probability that the answer is yes, 0 to 1."}` |
| With labels | `{"type": "string", "enum": [<the labels>], "description": "<question text>"}` |

Numeric bounds are not part of the schema subset the API accepts. The range
is in the description and the answer is clamped when read.

The reply's text is every content block of type `text`, joined. It is read as
in [Reading a model's reply](#reading-a-models-reply). Token counts are
`usage.input_tokens` and `usage.output_tokens`.

#### openai

For local models and anything else behind an OpenAI-compatible endpoint. A
model name is required. The driver always reports itself available, because a
local endpoint is assumed reachable until a call fails.

- URL: `[memory] judge_url` followed by `/v1/chat/completions`, with the same
  three forms accepted as for `anthropic`.
- Headers: `Authorization: Bearer <key>` when there is a key.

In JSON mode, one request answers every question:

```json
{
  "model": "<[memory] judge_model>",
  "messages": [
    {"role": "system", "content": "<the system prompt>"},
    {"role": "user", "content": "<the user message>"}
  ],
  "response_format": {"type": "json_object"},
  "max_tokens": 1024
}
```

The answer is `choices[0].message.content`, read as in
[Reading a model's reply](#reading-a-models-reply). A reply with no choices is
no answer. Token counts are `usage.prompt_tokens` and
`usage.completion_tokens` when the server sends them. The prompts are under
[the OpenAI-compatible judge prompt](exact-text.md#judge-prompt-for-the-openai-compatible-driver).
The system prompt spells out that the object is keyed by the question names,
because JSON mode promises an object and nothing about its keys.

With `[memory] judge_logprobs` on, each yes/no question becomes its own
request for exactly one token:

```json
{
  "model": "<[memory] judge_model>",
  "messages": [
    {"role": "system", "content": "<the one-word system prompt>"},
    {"role": "user", "content": "<the state and the one question>"}
  ],
  "max_tokens": 1,
  "logprobs": true,
  "top_logprobs": 20
}
```

The reply carries the chosen token and its alternatives at
`choices[0].logprobs.content[0]`, as `token` and `logprob` for the chosen one
and a `top_logprobs` list of `{"token", "logprob"}`. The probability is worked
out like this:

1. Take the chosen token and every alternative. Count each spelling once.
2. Reduce each token to a bare word: lowercase, with spaces, tabs, line
   breaks and the characters `. , ! : ; " '` trimmed from both ends.
3. Add up `e^logprob` over the tokens that read `yes`, and separately over
   those that read `no`.
4. The probability is the yes total divided by the sum of the two totals.
5. If neither word is present, or the sum is not a finite number above zero,
   the question is not answered.

Dividing by the two totals is what makes the number calibrated. The share a
model gives to `Yes` against ` yes` or a stray line break is spelling and not
doubt. A small local model asked to write a number writes 0.5 or 0.9 for
everything, while its token probabilities hold the calibrated answer.

The one-token requests go out together. A local server queues what it cannot
run at once, and asking one at a time would spend the whole timeout on the
first few. Questions with labels still go in one JSON-mode request, because a
label is not one token. The prompts are under
[the one-word judge prompt](exact-text.md#judge-one-word-prompt-for-token-probabilities).

#### gemini

A typed decision model. It reads one input and answers every question in a
single pass with a number for each, and generates no text. This section is
the reference for the format.

- Method: `POST`.
- URL: `https://generativelanguage.googleapis.com/v1beta/decisions`, or
  `[memory] judge_url` exactly as given.
- Headers: `x-goog-api-key: <key>`. The key goes nowhere else.
- With no key the driver is unavailable.

Request body:

```json
{
  "model": "<[memory] judge_model>",
  "input": "<the state, serialised to one JSON string>",
  "questions": {
    "q0": {"type": "noul", "instructions": "<question text>"},
    "q1": {"type": "score", "instructions": "<question text>", "criteria": ["<label>", "<label>"]}
  }
}
```

- A yes/no question has type `noul`. A question with labels has type `score`
  with the labels, in order, as its `criteria`.
- The API accepts keys of letters, digits, `_` and `-` only, up to 64
  characters. The harness's keys contain `:` and `/`. So the driver sorts the
  caller's keys, sends them as `q0`, `q1` and so on, and maps the answers
  back. Sorting makes the request the same bytes for the same questions.
- A state that is already a plain string is sent as that string. An empty
  input is sent as `(empty)`, because the API refuses an empty one.

Response body:

```json
{
  "answers": {
    "q0": {"noul": 0.82},
    "q1": {"score": 1.49}
  },
  "usage": {"total_input_tokens": 40, "total_output_tokens": 2}
}
```

What is read from a reply with a status in the 200s:

| Field | Read as |
|---|---|
| `answers` | An object keyed by the keys that were sent. A key that was not sent is ignored |
| `answers.<key>.noul` | For a `noul` question: a number, the probability of yes. The API gives values from 0.01 to 0.99. It is clamped to 0 to 1 |
| `answers.<key>.score` | For a `score` question: a number, a position on the criteria from 0 for the first to the count less one for the last. It may be a fraction. It is clamped to that range |
| `usage.total_input_tokens`, `usage.total_output_tokens` | Whole numbers, reported as the call's tokens. Absent counts as zero |

Every other field is ignored. A key that is missing from `answers`, an entry
without the field for its question's type, and a number that is not finite
are all no answer for that key. If no key was answered, the call did not
answer.

A status outside the 200s is a failed attempt, retried or not as the table
under [Timeouts and retries](#timeouts-and-retries) says. The body of a
failed reply is only logged. If it is JSON with an `error.message`, that
message is what is logged.

The width is 100 questions a call. The API takes more, but 100 covers the
largest batch the conscience has produced twice over and keeps a call's input
small enough that its latency stays near that of one question.

#### systemone

A protocol for a typed-question endpoint: unstructured state in, typed
probabilistic decisions out. Such an endpoint cannot answer in prose and
cannot give a key the wrong type. The protocol has no owner and no published
reference. This section is the whole of it, for a builder of the driver and
for anyone building an endpoint for it to talk to. There is no default URL.
The endpoint and the credential are the operator's, and starting without
`[memory] judge_url` is an error.

- Method: `POST`.
- URL: `[memory] judge_url` exactly as given.
- Headers: `Authorization: Bearer <key>`.
- With no key the driver is unavailable.

Request body:

```json
{
  "state": {"...": "the state, as JSON"},
  "questions": {
    "<key>": {"type": "noul", "instructions": "<question text>"},
    "<key>": {"type": "score", "instructions": "<question text>", "criteria": ["<label>", "<label>"]}
  },
  "model": "<[memory] judge_model, left out when unset>"
}
```

Response body:

```json
{
  "answers": {
    "<key>": {"noul": 0.82},
    "<key>": {"score": 1.49}
  },
  "provider_metadata": {"gateway": {"cost": "0.00002"}}
}
```

In the request:

| Field | Meaning |
|---|---|
| `state` | Any JSON value. The endpoint reads it as the only evidence |
| `questions` | An object. Keys are the caller's own, sent as written, and may contain `:` and `/` |
| `questions.<key>.type` | `noul` for a yes/no question, `score` for a question with labels |
| `questions.<key>.instructions` | The question text |
| `questions.<key>.criteria` | For `score` only: the labels, in order from the lowest position to the highest |
| `model` | Optional. Left out when no model is configured |

What is read from a reply with a status in the 200s:

| Field | Read as |
|---|---|
| `answers` | An object keyed by the keys that were sent |
| `answers.<key>.noul` | For a `noul` question: a number, the calibrated probability that the answer is yes. Clamped to 0 to 1 |
| `answers.<key>.score` | For a `score` question: a number, a position on the criteria from 0 for the first to the count less one for the last. It may be a fraction, such as 1.49 between the second and third of four. Clamped to that range |
| `provider_metadata.gateway.cost` | Optional. A number or a string, logged when present and not null |

Every other field is ignored. A key that is missing from `answers`, an entry
without the field for its question's type, and a number that is not finite
are all no answer for that key. If no key was answered, the call did not
answer. The protocol reports no token counts.

A status outside the 200s is a failed attempt, retried or not as the table
under [Timeouts and retries](#timeouts-and-retries) says. The body of a
failed reply is only logged. If it is JSON with an `error.message`, that
message is what is logged. Nothing else about an error body is defined.

#### none

Never answers and reports itself unavailable. An empty setting means the
same.

### Timeouts and retries

Each attempt has its own timeout, inside the caller's deadline. The caller's
deadline always wins when it is sooner. A timeout shared across attempts
leaves a retry almost no time, and a timeout that only applies when the
caller has no deadline switches itself off on the path of a reply.

| Driver | Timeout for each attempt | Attempts | Retried on |
|---|---|---|---|
| `anthropic` | 2 s | 2 | Status 429, 502, 503, 504, 529 |
| `openai` | 4 s | 1 | Nothing |
| `gemini` | 3 s | 2 | Status 429, 500, 502, 503, 504. An attempt that timed out while the caller still had time |
| `systemone` | 3 s | 2 | Status 429, 502, 503, 504, 529. An attempt that timed out while the caller still had time |

- Before a retry on a status, the driver waits for the reply's `retry-after`
  header, read as seconds or as an HTTP date.
- If the header asks for longer than the longest wait honoured, the driver
  gives up at once. Somebody is waiting, and a header asking for a minute is
  a signal to fall back.
- If the header is missing or does not parse, the driver waits a short fixed
  pause. A malformed header must not turn a retry into a burst.
- A retry after a timeout goes straight away.
- When the caller's deadline is what ended an attempt, there is no retry.
- Any other failure ends the call with no answer. It is logged with the
  provider's reason. The reason never contains the credential, which went as
  a header.

### What a call leaves behind

Every judge call that is actually made leaves a line on the tape, whichever
driver answered. See [the judge line](tape.md#the-judge-line). Drivers know
nothing about the tape. Each one only reports the token counts of every reply
it got, summed over the requests one call made. `systemone` reports none.

The line names the decision a call was for. These are the names used by the
conscience, instinct and the consolidator. Existing tapes hold them.

| Name | Call | Given by |
|---|---|---|
| `breaks_rule` | The conscience's rules and voice call | The caller |
| `claim` | The conscience's claim pairings, packed or not | The caller |
| `same_subject` | The conscience's subject questions, packed or not | The caller |
| `contradicts`, `makes_claims`, `will_answer`, `owed` | The conscience's single questions | The question's key |
| `keep`, `established`, `progress`, `lasting`, `covered`, `waiting` | Instinct's single questions | The question's key |
| `same`, `merge`, `lost`, `belongs`, `still_worth` | The consolidator's single questions | The question's key |

## The writer

`[memory] writer` picks the driver: `anthropic` or `none`. It is configured by
`[memory] writer_model`, `[memory] writer_url` and `[memory] writer_key_file`.

The `anthropic` driver uses the Messages API with the same URL rule, version
header and key header as the judge's driver, a `User-Agent` of
`harness (writer)`, and this body:

```json
{
  "model": "<[memory] writer_model>",
  "max_tokens": 900,
  "system": "<the system prompt for the operation>",
  "messages": [{"role": "user", "content": "<the user message>"}],
  "thinking": {"type": "disabled"}
}
```

`max_tokens` is the operation's output limit. Thinking is off, because the
writer works on text already in front of it.
There is no structured output setting. Up to 4 MiB of reply is read. There
are no retries.

A writer with no credential is an error at start. A harness that cannot write
should look broken and not quiet.

### What a result means

| Result | Meaning | What the caller does |
|---|---|---|
| Words | The model wrote something | Uses it |
| Nothing, no error | The model read the material and found nothing, or answered in the wrong shape | Treats the material as dealt with |
| An error | The call did not complete | Keeps the material and asks again later |

The difference between the last two matters. A caller that reads a failed
call as "nothing to write" marks an exchange as dealt with, and one bad minute
loses that exchange's record for good.

### The four operations

| Operation | Given | Returns | Output limit | Used by |
|---|---|---|---|---|
| Merge | Two records | One body that carries every statement from both | 900 tokens | [The consolidator](consolidator.md) |
| Record from an exchange | A message, the reply to it, who spoke, when it took place, and the topics in use | An id slug, a topic, a title and a body, or nothing | 900 tokens | [Instinct](instinct.md) |
| Wait from an exchange | A message, the reply to it, who spoke, and the time now | What is waited for, on whom, until when, and two flags, or nothing | 300 tokens | [Instinct](instinct.md) |
| Claims | A draft | Up to six claims, each with a topic and a named phrase | 600 tokens | [The conscience](conscience.md) |

The first three share one system prompt,
[the house style](exact-text.md#writer-house-style). It is the same
instruction the agent writes records under, so the store does not read like
two people.

The record and wait prompts both name who spoke. When the operator spoke,
the speaker is `[agent] operator_name`, or "the operator" when that is not
set. Otherwise it is the sender's name, or "someone other than the operator"
when there is no name. In a shared room most messages are not the
operator's. A wait prompt that assumed every message was the operator's once
read another bot's promise as a wait on the agent. A record prompt that
assumed the same would file what somebody else said as the operator's.

#### Merge

The result is the union of the two records, never a summary. The
interesting part of two accounts is often where they differ. Each record is
labelled with its date, or `undated`. The
[merge prompt](exact-text.md#writer-merge-prompt) is emphatic because an
earlier version returned the first record almost unchanged.

#### Record from an exchange

The writer answers with a JSON object. The first
balanced object in the reply is read. An id of null, an empty id or an empty
body means nothing to write. A reply that is not JSON also means nothing.
The id is a short slug taken from the content, so a later correction can
reuse it. The [record prompt](exact-text.md#writer-record-prompt) includes
the topics already in use, so that the next note about one thing lands under
the same name. It
is told when the exchange took place, so it can write a relative time as a
date.

#### Wait from an exchange

The prompt states the time now in the operator's time zone, from
`[agent] timezone`, and asks for the due time as local wall-clock time,
written `YYYY-MM-DDTHH:MM`. Converting to UTC is done by the caller. A model
doing the conversion lands an hour out every time the clocks change. The zone
is named in the prompt by the last part of its name with underscores as
spaces, so `Europe/London` is `London`. A `what` of null or empty, or an
empty due time, means nothing is waiting. See the
[wait prompt](exact-text.md#writer-wait-prompt).

#### Claims

The draft is cut to its first 6000 characters and sent as the
whole user message under [the claims prompt](exact-text.md#writer-claims-prompt).
The reply is read like this:

1. Find the first span that parses as a JSON array, trying each `[` in turn.
   Models put prose with brackets of its own in front of the array.
2. Walk the items. An item that is not an object, or has no claim text, is
   skipped without using up one of the six places.
3. A claim with no topic uses its own text as the topic.
4. An empty array means "nothing to check".
5. No array at all, or an array with items of which none is an object, means
   "not checked". The conscience treats the two differently.

### Pronouns

Several judge questions and writer prompts speak of the operator in the third
person. The words come from `[agent] operator_pronouns`. The operator's name,
from `[agent] operator_name`, is used only where a prompt names the speaker.

| Setting | Subject | Object | Possessive | Possessive pronoun | Reflexive | Verbs |
|---|---|---|---|---|---|---|
| Starts with `she` | she | her | her | hers | herself | is, has, was |
| Starts with `he` | he | him | his | his | himself | is, has, was |
| Starts with `they`, unset, or anything unknown | they | them | their | theirs | themselves | are, have, were |
| Five forms separated by `/` | As given, in the column order here | | | | | are, have, were when the subject is `they`, otherwise is, has, was |

### Timeouts

Each writer call has its own timeout, and also ends when its caller's
deadline does. Whichever comes first governs.

The claims operation is the only one with a caller's deadline in practice.
It runs inside a review, so it ends at its own timeout or when the review's
budget, from `[memory] review_budget`, runs out. Its timeout is shorter than
the others' because a send is waiting. The other three run in the background
with no deadline, so only their own timeout applies.

## The roles watch

A role that stops answering does not stop the agent. It talks on, only worse,
and nobody in the room can tell. Each failure is in the log, and a log is
read after somebody has noticed. So a watch sits around both roles and tells
the operator.

- It counts failures in a row for each role. A judge call fails when it
  returns an error or no answers. A writer call fails when it returns an
  error. A writer reply in the wrong shape is the model answering, so it is
  not a failure.
- A success resets the count.
- A call that started with its time already gone is not counted either way.
- A failure is not counted when the caller's own deadline ended the call.
  That is the caller's budget and says nothing about the role.
- When the count reaches the limit, the operator is told once, with the last
  error and what the agent is doing without the role.
- On the next success after that, the operator is told once that the role is
  answering again.
- A role set to `none`, or a judge with no credential, is not watched. The
  start-up warnings in [the command](command-line.md) cover those.

The roles are opened before any channel is up. Anything the watch has to say
before it has somewhere to say it is held and delivered once
[the core](message-path.md) gives it a way to reach the operator. Telling the
operator never happens on the caller's path, which is inside a send or a
search with a budget.

The wording of the messages is free.

## When something is missing, slow or wrong

| Situation | What happens |
|---|---|
| The judge is `none` or has no credential | It reports itself unavailable. Callers take their fallback without calling |
| The judge times out, gets an HTTP error or an unreadable reply | No answers, no error. The caller takes its fallback |
| The judge answers some keys | The caller gets those. Each caller decides what a missing key means |
| A judge driver is named that does not exist | The harness does not start, and the error lists the drivers that do |
| A credential file is named and missing | The harness does not start |
| `systemone` has no URL, or `openai` has no model | The harness does not start |
| The writer is `none` | Every operation returns nothing. Callers skip the work that would only feed it |
| The writer is `anthropic` with no credential | The harness does not start |
| A writer call fails or times out | An error. The caller keeps what it asked about |
| A writer reply is the wrong shape | Nothing, logged |
| A role fails five calls in a row | The operator is told once |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Anthropic judge timeout | 2 s | Each attempt | measured. The judge answered in about half a second consistently, and two leaves room for a slow one |
| OpenAI-compatible judge timeout | 4 s | The one attempt. Longer because a local model on a CPU is slower | not recorded |
| Gemini judge timeout | 3 s | Each attempt | not recorded, set to match systemone |
| Systemone judge timeout | 3 s | Each attempt | tuned. Calls took 433 to 535 ms. 0.75 s was the first guess and the first live call timed out on it. 2 s timed out thirteen calls in a row during a minute of gateway slowness |
| Attempts | 2 | `anthropic`, `gemini`, `systemone` | tuned. A burst on a shared tier refused about one call in five and one retry rode it out |
| Retry pause | 150 ms | Wait before a retry when the reply named none | not recorded |
| Longest wait honoured | 5 s | A `retry-after` longer than this ends the call | not recorded |
| Judge output limit | 1024 tokens | `anthropic` and `openai` JSON calls | not recorded |
| Alternatives asked for | 20 | `top_logprobs` on the one-token request | the API's limit |
| Gemini width | 100 | Questions in one call. The largest batch seen was 43 pairings of two questions | tuned |
| Reply size, judge | 1 MiB | Most bytes read from a reply | not recorded |
| Reply size, writer | 4 MiB | Most bytes read from a reply | not recorded |
| Writer timeout | 30 s | Merge, record and wait calls | not recorded |
| Claims timeout | 6 s | The claims call | not recorded |
| Writer output limits | 900, 900, 300, 600 tokens | Merge, record, wait, claims | not recorded |
| Claims draft cut | 6000 characters | The draft sent to the claims operation | not recorded |
| Claims kept | 6 | Most claims taken from one reply | not recorded |
| Failures before telling | 5 | Failed calls in a row before the operator is told. One is a blip and five with nothing between them is a role that is not working | not recorded |
| Judge latency | median 362 ms, nine in ten under 620 ms, 99 in 100 under 1.02 s | 49,804 calls over eleven weeks, 97.5% answered | measured |
