# URCL Reserved Flags

Status: draft. No CLI has been built against this list yet.

## 1. Introduction

A Reserved Flag is a Flag whose name URCL gives one meaning for every CLI, so that a Caller
that knows URCL but not the CLI can use it. This document lists the Reserved Flags and the
rules for each. The Specification ([`SPEC.md`](SPEC.md), section 4) makes every requirement
here binding on a conforming CLI, and forbids a CLI to give a Reserved Flag any other
meaning.

The requirement words are those of the Specification, section 2, and as there, each
requirement binds a CLI. Capitalised terms are defined in [`GLOSSARY.md`](GLOSSARY.md).

## 2. What a Reserved Flag is for

A Reserved Flag serves the Caller, not a Decision. A reserved meaning is never a reason to
permit a command line that would be refused without it, so URCL reserves no Flag such as
`--dry-run`, whose meaning would be a reason to permit one.

A CLI need not offer a Reserved Flag. Where it offers one, the Flag has the meaning given
here. Some rules bind a CLI whether or not it offers the Flag; the Flag's own section says
which.

A new Reserved Flag, or a new reserved value of one, comes only with a new version of the
Specification, and no part of the Flag names or values is set aside for later reservations
(urcl-ypp).

## 3. The Reserved Flags

There is one Reserved Flag, `format`. It is given with a value.

### 3.1 What `format` means

`format` chooses the format of what the CLI writes to standard output. It never changes
what the command line reads or changes; how far it may change the output is set out below.

These values are reserved:

- `json`: one JSON text (RFC 8259), which holds a single value, encoded in UTF-8.
- `yaml`: exactly one YAML 1.2 document, read with the YAML 1.2 Core schema and encoded in
  UTF-8. It holds only values JSON can represent: mappings with string keys, sequences,
  strings, numbers, `true`, `false` and `null`. It carries the same value that `json` would.
- `toon`: exactly one TOON document (Token-Oriented Object Notation) as version 4.4 of the
  TOON specification defines it (https://github.com/toon-format/spec, `SPEC.md`, a Working
  Draft dated 2026-10-08), encoded in UTF-8. TOON encodes the JSON data model, and the
  document carries the same value that `json` would. A TOON encoder normalises how a number
  is written, so `1.0` appears as `1` and `-0` as `0`: the value is the same, not its
  spelling.
  The TOON version is part of the reserved value, so a later version of TOON comes in only
  with a later version of the Specification (section 2). `toon` is reserved as a compact
  Format for a Caller that is a language model and pays per token (urcl-ezr).
- `text`: text meant for a person to read. URCL defines no form for it, so any standard
  output, empty included, is in `text`, and a Caller cannot parse it (urcl-ezr).

A CLI MAY offer values of its own, with no prefix and no registry. For such a value, the CLI
says what the format is.

A CLI chooses, for each Action, which values of `format` it offers, possibly none; `text` is
chosen like any other value. Neither `json` nor `text` is required. `--format=text` on an
Action that does not offer `text` is refused like any other value the Action does not offer
(section 3.2).

`format` is the only way to choose a format. A CLI MUST NOT select the format of standard
output by any other Flag, such as `--json` or `--output=json`. This binds a CLI whether or
not it offers `format`.

Where a CLI offers `format`, it SHOULD keep to what `format` is for (urcl-ezr):

- `format` SHOULD choose only how the output is serialised; it is not a way to choose what
  the output holds.
- A CLI SHOULD write the same data whichever Format is given: the same fields and the same
  values under `--format=yaml`, `--format=json`, `--format=toon`, `--format=text` and a
  Format of the CLI's own. Between `json`, `yaml` and `toon` this already holds, since `yaml`
  and `toon` carry the same value that `json` would (above); the SHOULD adds `text` and the
  Formats of the CLI's own. Under `text`, every field and every value the CLI would write
  for the same command line under another value SHOULD appear in the text. This holds whether
  `format` names the Format or it is the Action's Default Format (section 3.3).
  Where a Format cannot hold the data an Action writes, the CLI SHOULD NOT offer that Format
  on that Action as a cut-down view; it SHOULD offer a different Action, or another Flag
  that chooses which fields are written (next point).
- A CLI that wants to offer output with different fields SHOULD offer another Flag for
  that, not a value of `format`. Such a Flag changes the data alike under every Format.

### 3.2 When `format` is refused

`format` is never ignored. Every CLI, including one that offers `format` on no Action, MUST
refuse with exit status 2 a `format` it does not accept, which is each of these:

- a value the Action does not offer, which is every value on an Action that offers none;
- `--format` with no value;
- `--format=`, with an empty value;
- `format` given more than once.

The Path is judged before `format` (Specification, section 4): where the Path names no
Resource, the CLI exits with 3, not 2, whatever `format` is. That is still a refusal.

Where an Action is found, a refused `format` resolves to the Action's Default Format
(section 3.3), which need not be `text`. The CLI MAY write to standard output, for example
what went wrong and what to do next, or write nothing there; section 3.3 has what it writes
there be in that Default Format. This holds for each of the four cases above alike
(urcl-ezr). Where no Action is found, as where the Path names no Resource, there is no
Action's Default Format, and section 3.3 says which Format standard output is in.

### 3.3 Standard output

The Resolved Format of a command line is the Format the CLI writes its standard output in:

- where an Action is found and the CLI accepts the `format` given, the Format its value
  names;
- where an Action is found and `format` is not given or is refused (section 3.2), the
  Action's Default Format, which is given below;
- where no Action is found on a conforming command line, `text`, except that where `format`
  is given once with a reserved value (section 3.1) that at least one Action of the CLI
  offers, the CLI SHOULD write standard output in that Format, and where it does, that
  Format is the Resolved Format (urcl-ezr). It MAY still write nothing there. The exit
  status is still the one the Specification gives for the refusal, never 2 on account of
  `format` (section 3.2);
- where the CLI refuses a command line that does not conform, `text`.

The rules that follow are for a conforming command line. The last paragraph of this section
says which of them hold for a command line that does not conform. The first two are these:

- On exit status 0, standard output MUST be in the Resolved Format.
- On any other exit status, standard output MUST be either empty or in the Resolved Format.

Whether empty standard output is in a Format is for that Format to say; it is not in `json`
or `yaml`, where section 3.1 defines one text or one document.

Where an Action has nothing to report on exit status 0, its standard output is still in the
Resolved Format. Under `json`, `yaml` or `toon`, which document it writes, such as null, the
empty object or the Member it acted on, is the CLI's choice, and its Schema's Shape for exit
status 0 can describe it. URCL fixes none (urcl-ezr).

The rule for standard output on exit status 6 is stated with that exit status (Specification,
section 4). A Schema can list the values of `format` an Action offers, state its Default
Format and describe the data standard output holds on each exit status
([`SCHEMA.md`](SCHEMA.md), sections 3.4, 3.5 and 3.8).

The Default Format of an Action is the Format its standard output is in where `format` is
not given. An Action that offers `format` MUST have as its Default Format one of the values
of `format` it offers, and which one is the CLI's choice, such as `json` for an Action whose
output is meant for programs; it need not be `text`, and an Action that does not offer
`text` cannot have it (urcl-ezr). An Action that offers no value of `format` has the
Default Format `text`, and every `format` is refused there (section 3.2). Where no
Action is found, as on a command line that does not conform and is refused, or where the Path
names no Resource, the Default Format is `text` (urcl-ezr). The Default Format can differ from
Action to Action, and a Caller without the CLI's Schema cannot know it, so a Caller that
needs a particular Format gives `format`; this is advice to a Caller, not a requirement on
it.

A command line that does not conform has no Parse. So no `format` can be found in it. Where
the CLI refuses it, its Resolved Format is `text`. Where the CLI accepts it (Specification,
section 4, item 5), such as `--help`, it is outside this document. This document binds only
the refusal of such a command line, so that it constrains none of the forms the
Specification lets a CLI accept.
