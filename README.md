# URCL

Uniform Resource Command Line: an open, REST-inspired convention for CLIs.

A URCL is a CLI's name, a Path that names one of its Resources, one Action, then Flags:

```
snailbox inbox bob message list --state=unread
snailbox inbox bob message 3f2a show
snailbox outbox alice message create --to=bob --subject=hi
```

Because every conforming command line has this shape, a program that knows only the
Specification can say which Resource a command line names and which Action it takes,
whatever the CLI. Deciding who may run a command line is one thing this makes possible, and
is for a layer built on URCL to define, not the Specification. This repo holds only the
convention, not any program that uses it.

- [`SPEC.md`](SPEC.md): the Specification.
- [`AUTHORIZATION.md`](AUTHORIZATION.md): URCL Authorization, an optional layer built on
  URCL that says what must hold for a Decision to be about the right Caller and the right
  command line.
- [`RESERVED-FLAGS.md`](RESERVED-FLAGS.md): the Reserved Flags, which mean the same for
  every CLI.
- [OpenURCL](https://github.com/mice-labs/open-urcl/blob/main/OPENURCL.md): one format for a
  Schema, which describes command lines for one CLI, defined in the `open-urcl` repo. The
  Specification names no format, so others can exist.
- [`GLOSSARY.md`](GLOSSARY.md): the terms these documents use.
- [`docs/adr/`](docs/adr/): why it is the way it is.

Anyone may implement the convention. This repo is licensed under
[Apache-2.0](LICENSE).
