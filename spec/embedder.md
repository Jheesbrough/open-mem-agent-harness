# The embedder

Part of the [harness specification](../SPEC.md#the-embedder).

The embedder turns text into a vector, so that [the store](store.md) can find
records by meaning. It is given a list of texts and whether they are
searches or passages, and returns one vector for each, in order. It runs on
the same machine by default, so no memory leaves it to be embedded.

It is required. Recall does not start without one.

## The model

| Property | Value |
|---|---|
| Model | bge-small-en-v1.5, published on Hugging Face as `BAAI/bge-small-en-v1.5` |
| Width | 384 numbers |
| Pooling | The final hidden state of the first token, the classification token. Not the mean over tokens. |
| Normalisation | Scaled to unit length |
| Tokeniser | The standard BERT tokeniser with the model's own `vocab.txt`, lower-casing on. Detail below. |
| Longest input | 512 tokens, counting the start and end tokens. Longer text keeps its first 510 pieces. |
| Revision | Commit `5c38ec7c405ec4b44b94cc5a9bb96e735b38267a` of that repository |

The tokeniser is the one the model was published with. A build that uses the
publisher's own tokeniser for this model needs nothing more. One that writes
its own has to match it step for step, because the token ids decide the
vector:

1. Lower-case the text and strip accents: decompose each character and drop
   the combining marks.
2. Drop control and format characters and the replacement character. Tab,
   line feed and carriage return count as spaces.
3. Split on spaces. Make every Chinese, Japanese or Korean ideograph a piece
   of its own, and every punctuation character a piece of its own.
4. Break each piece into the longest word pieces the vocabulary holds, with
   `##` in front of a continuing piece. A piece of more than 100 characters,
   or one the vocabulary cannot cover, becomes `[UNK]`.
5. Put `[CLS]` first and `[SEP]` last. Stop adding pieces at 510.

The model's files are fetched at the revision above, so a new install
embeds as an old store was embedded whatever the publisher has pushed
since. No checksum is checked. What is checked is the model itself:
[the probe](#the-probe) below.

It was held against twenty other models on 2026-12-10, and kept. Public
benchmark data ranked two models of its size above it, and one of them was
put in its place for a while. Graded searches on two real stores then found
that neither found more than this one, and that larger models found a
little more at three times the cost and over. A model is chosen on the
stores it will search. See
[choosing the model](measurements.md#choosing-the-embedding-model).

## Searches and passages

A search has the [query prefix](exact-text.md#the-query-prefix) put in front
of it before it is embedded. A passage does not. The model was trained that
way, and a passage and a search of the same words must not embed alike.

| Embedded as a search | Embedded as a passage |
|---|---|
| An inbound message, for the unasked search | A record waiting in the embed queue |
| The words of an asked search | A record just written, for the write hint |

The prefix is defined once, for every driver, so that no driver can leave it
out or word it differently.

The text embedded for a record is its title, a blank line and its body, or
the body alone when it has no title.

## What every driver checks

Before a driver returns, every vector must be 384 wide, hold only finite
numbers, and not be all zeros. Any other result is an error. A zero vector
cannot be made unit length. It would sit at a fixed distance from everything
and pass every threshold with nothing to say so.

Every driver scales its vectors to unit length itself, even when the model
or the server claims to have done so.

## The probe

The width cannot tell this model from another, and a dozen published models
are 384 wide. A model directory, a `model.onnx` or an embeddings server set
up for one of them would load without complaint and fill the store with
vectors from the wrong space.

So one sentence has its vector under this model written into the command,
all 384 numbers, at full precision. When `run` or `doctor` starts, the
embedder embeds that sentence as a passage, and its answer must have a
cosine of at least 0.98 with the written one. If not, the command does not
start, and the error names the model it wanted and the cosine it got.

- The sentence is in [exact text](exact-text.md#the-probe-sentence).
- A copy of a model of this shape with 8-bit weights measured 0.998
  against its own full-precision vector. Another model of this shape,
  snowflake-arctic-embed-s, measured −0.12 against this one.
- The same embed is what loads the model before the first message.
- `doctor -skip-model` skips it with the rest of the model's checks.

## The drivers

The driver is chosen by `[memory] embedder`. A name the command was not
built with is an error that lists the names it has.

| Value of `[memory] embedder` | Driver |
|---|---|
| `puregobert` | In-process. The default. The name is the setting's value and means nothing more. |
| `onnx` | ONNX Runtime |
| `http` | An embeddings server |

A rebuild keeps these three values so that an existing configuration file
still works. How each driver is built is free, as long as
[what must stay identical](#what-must-stay-identical) holds.

### In-process (the default)

Runs the full-precision weights inside the command, with no native library
to install beside it.

- The model is six files: `config.json`, `tokenizer_config.json`,
  `vocab.txt`, `modules.json`, `1_Pooling/config.json` and
  `model.safetensors`. About 133 MB, almost all of it the weights.
- They come from
  `https://huggingface.co/BAAI/bge-small-en-v1.5/resolve/`, the revision,
  a slash and the file name. If the environment has `HF_TOKEN`, it is sent
  as a bearer token.
- They are kept in the directory named by `[memory] model_dir`, or else in a
  directory named for the model under `[memory] cache_dir`.
- A file that is absent or empty is fetched. Each file is written under a
  temporary name beside its place and renamed in, so a half download never
  passes for a model. Each download is logged, because 133 MB on a first
  start is something the operator should see happening. A reply other than
  success is an error.
- The model loads on first use, once. A second caller waits for the first.
- The driver can say whether the model is loaded, and answers no at once
  while a load is under way. The [write hint](store.md#the-write-hint)
  depends on that. The other two drivers have nothing to load and always
  count as loaded.
- After loading, a model that is not 384 wide is refused.
- Closing waits for embeds in flight. An embed after closing is an error and
  does not load the model again.
- `[memory] workers` caps the processor threads used for one call.

The command fetches the model and embeds one text when it starts, so the
first message does not pay for the load. See
[the command](command-line.md).

### ONNX Runtime `(optional)`

For a machine where the in-process driver is too slow, such as an older
processor without the instructions its arithmetic leans on. It needs a
native library, so it is built into the command only on request. A command
built without it still knows the name and refuses with a message that says
how to get it.

- `[memory] model_dir` is required. It holds `vocab.txt` and `model.onnx`,
  or `model_optimized.onnx` when the first is absent. Either the
  full-precision export or a quantised one will do.
- The runtime library's path comes from the environment variable
  `ONNXRUNTIME_LIB`.
- Inputs are `input_ids`, `attention_mask` and `token_type_ids`, the last all
  zeros. The output read is `last_hidden_state`.
- One text is run at a time, with no padding.
- The output must be shaped one batch, one row for each token, 384 wide. Any
  other shape is an error that says the file is not this model. The vector
  is the first row, scaled to unit length.
- The thread count is always set. Left alone, the runtime starts a thread
  for every processor it believes exists and pins it, which fails inside an
  unprivileged container.
- The tokeniser is the same one the in-process driver uses, so both produce
  the same token ids.

### HTTP

Talks to any server with an embeddings endpoint in the OpenAI style. The
server has to run this model, or one that shares its space. The driver
checks the width on every call, and [the probe](#the-probe) checks the model
at start.

- The address is `[memory] embed_url`. A bare host, a base ending in `/v1`
  and the full endpoint all reach `/v1/embeddings`. No address is an error
  at start.
- The request is a JSON POST with the model name from `[memory] embed_model`
  and the list of texts, with the query prefix already on each search. The
  key from `[memory] embed_key_file` is sent as a bearer token when there is
  one. The request and reply shapes are under
  [the embeddings endpoint](interfaces.md#the-embeddings-endpoint).
- The reply must hold as many vectors as there were texts. Each carries an
  index. Sorted, the indexes must be exactly 0 to n − 1. A repeat or a gap
  would hand one text another text's vector, and nothing later could tell.
- Each vector is scaled to unit length here, because not every server does.
- A reply other than success is an error carrying the status and the
  server's message.

## What must stay identical

Stored vectors and every distance threshold stay valid only while all of
these hold:

1. The model is bge-small-en-v1.5 at the revision above.
2. Pooling is the classification token.
3. Vectors are unit length.
4. The query prefix is the same text, to the character, and goes on searches
   only.
5. The tokeniser is the model's own, as set out under [The model](#the-model).
6. The text embedded for a record is title, blank line, body.
7. Vectors are stored as 384 little-endian 32-bit floats.
8. The index measures L2 distance.

The precision of the weights may differ. Full precision against a quantised
copy moves distances in the third decimal place, which is below the gap
between any two thresholds.

Change any of the eight and every stored vector has to be computed again and
every threshold tuned again. The store does the first by itself: it records
which model its vectors came from and
[embeds every record again](store.md#when-the-model-changes) when that is not
this one. The thresholds are numbers in the command and change with it.

## When something is wrong

| Situation | What happens |
|---|---|
| The model cannot be downloaded or loaded at start | The command does not start |
| What loads is another model, of the same width or not | The command does not start. See [the probe](#the-probe). |
| An embed fails or runs out of time on the message path | The search goes on with the words alone and says so. See [recall](recall.md#when-something-is-missing-slow-or-wrong). |
| An embed fails in the queue | The records stay waiting and the next tick tries again |
| The server returns the wrong count, wrong indexes, wrong width, or a zero or non-finite vector | An error. Nothing is stored. |
| The model is not loaded when a record is written | No write hint. The write is not delayed. |

## Numbers

| Number | Value | Applies to | Source |
|---|---|---|---|
| Width | 384 | Every vector | The model |
| Probe agreement | 0.98 | Least cosine between the embedder's vector for the probe sentence and the written one | measured: 0.998 for 8-bit weights of a model of this shape, −0.12 for another model of this shape |
| Longest input | 512 tokens | Text given to the model | The model |
| Download size | 133 MB | The six files | measured |
| Download clock | 10 min | Fetching one file | not recorded |
| Agreement with the reference runtime | within 0.0001 on every number, about 0.0000001 seen | The in-process driver against ONNX Runtime on the same text | measured |
| Full precision against quantised | a few thousandths in cosine | Vectors from the two copies of the model | measured |
| Time to embed | about 10 ms, 25 ms on one thread | A 34-token search on a recent laptop processor, in-process | measured |
| ONNX threads | 4 | Threads when `[memory] workers` is not set | not recorded |
| HTTP clock | 30 s | One request to the server | not recorded |
| HTTP reply limit | 64 MiB | Bytes read from one reply | not recorded |
