> [!NOTE]
> This is AI-written text, intended to be read by a language model agent.

# Agent harness

One Claude Code session, long-lived, with a memory that is the point: a
branched vector store it boots from, that offers what is relevant before a
reply is drafted, that checks the draft against the agent's own rules, and
that wakes the agent when something is owed. Bridges to Discord, Signal and
other programs on the machine are modules you enable. Nothing is on by
default: a fresh install talks to you on the console.

This repository is the specification, not a codebase. It is written to the
[specification as source template](https://github.com/Jheesbrough/specification-as-source-template):
point your coding agent at [SPEC.md](SPEC.md) and have it build the harness
in your language, for your machine. The template's README says how an agent
builds from a spec.

## What is here

- [SPEC.md](SPEC.md): the rules, the map of the parts, and the setups it has
  run on. Start here.
- [spec/](spec): one file for each part, linked from the map.
- [spec/knowledge.md](spec/knowledge.md): the decisions, with what each one
  cost.
- [spec/pitfalls.md](spec/pitfalls.md): what is likely to go wrong in a
  rebuild. Check a design against it before writing code.
- [spec/measurements.md](spec/measurements.md): the results that shaped the
  design.
- [spec/exact-text.md](spec/exact-text.md): the text where rewording would
  change behaviour, to be kept as given.

It was written from a working build. There is no code here and no tests, and
the specification does not describe any: test your build the way you test
the rest of your work.

MIT.
