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
says what the format is. A value of the CLI's own MUST name the same Format on every Action
of the CLI that offers it: the fields can differ from Action to Action, since Actions carry
different data, but how the data is laid out does not. This binds a CLI gateway like any
CLI. A refusal given before an Action is found can then be written in that Format (section
3.3, urcl-ezr).

A CLI chooses, for each Action, which values of `format` it offers, possibly none. It SHOULD
offer `text` on every Action. An Action MAY offer values of `format` without `text` where it
has no text output; as it then does not offer the Default Format (section 3.3), `format` is
required on that Action (section 3.2). Neither `json` nor `text` is required of a CLI.
`--format=text` on an Action that does not offer `text` is refused like any other value the
Action does not offer (section 3.2).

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
  `format` names `text` or is not given (section 3.3).
  Where a Format cannot hold the data an Action writes, the CLI SHOULD NOT offer that Format
  on that Action as a cut-down view; it SHOULD offer a different Action, or another Flag
  that chooses which fields are written (next point).
- A CLI that wants to offer output with different fields SHOULD offer another Flag for
  that, not a value of `format`. Such a Flag changes the data alike under every Format.

### 3.2 When `format` is refused

`format` is never ignored. Every CLI, including one that offers `format` on no Action, MUST
refuse with exit status 2 each of these, a `format` it does not accept or no `format` where
the Action requires one:

- a value the Action does not offer, which is every value on an Action that offers none;
- `--format` with no value;
- `--format=`, with an empty value;
- `format` given more than once;
- no `format` at all, on an Action that offers values of `format` but not `text`. Leaving
  `format` out asks for the Default Format (section 3.3), which is `text`, and that Action
  cannot write it, so `format` is required there.

Where no Action is found on a conforming command line, as where the Path names no Resource,
`format` is not refused: the CLI exits with the status the Specification gives for that
refusal (section 4 there), never 2 on account of `format` (urcl-ezr). Section 3.3 says what
standard output holds on each refusal.

### 3.3 Standard output

The Default Format is `text` (urcl-ezr).

Standard output is either empty or exactly what the Caller asked for: the Format `format`
names, or the Default Format where `format` is not given. A `format` that is given never
falls back to the Default Format (urcl-ezr). By case:

1. An Action is found and `format` is accepted: standard output is in the Format the value
   of `format` names.
2. `format` is not given on a conforming command line, whether an Action is found or not:
   standard output is in the Default Format. This includes the refusal of an Action that
   requires `format` (section 3.2).
3. An Action is found and a `format` that was given is refused (section 3.2): standard
   output MUST be empty.
4. No Action is found on a conforming command line and `format` is given: the exit status
   is as section 3.2 gives, and standard output MUST be empty or in the Format the value of
   `format` names, a reserved value and a value of the CLI's own alike. A CLI that offers
   that value on no Action or cannot write it, or that finds `--format` with no value,
   `--format=` or `format` given more than once, MUST write nothing there.
5. The CLI refuses a command line that does not conform: standard output MUST be empty,
   since with no Parse the CLI cannot tell whether `format` was given.

The Resolved Format of a command line is the Format its case names: in case 1 the Format
the value of `format` names, in case 4 the same where `format` is given once with a value
that names one, and in case 2 the Default Format. Every other command line has none, cases 3
and 5 included. The rules on standard output are these:

- On exit status 0, standard output MUST be in the Resolved Format.
- On any other exit status, standard output MUST be either empty or in the Resolved Format.
- Where a command line has no Resolved Format, standard output MUST be empty.

What went wrong can go to standard error, where the Specification, section 4 has a CLI give
the reason for a non-zero exit status, in a form URCL does not define (urcl-ezr).

Whether empty standard output is in a Format is for that Format to say; it is not in `json`
or `yaml`, where section 3.1 defines one text or one document.

Where an Action has nothing to report on exit status 0, its standard output is still in the
Resolved Format. Under `json`, `yaml` or `toon`, which document it writes, such as null, the
empty object or the Member it acted on, is the CLI's choice, and its Schema's Shape for exit
status 0 can describe it. URCL fixes none (urcl-ezr).

The rule for standard output on exit status 6 is stated with that exit status (Specification,
section 4). A Schema can list the values of `format` an Action offers and describe the data
standard output holds on each exit status ([`SCHEMA.md`](SCHEMA.md), sections 3.4, 3.5 and
3.8).

Without `format`, a Caller gets standard output in the Default Format or, on an Action that
does not offer it, a refusal with exit status 2 (section 3.2), whichever Action it reaches
(urcl-ezr).

A command line that does not conform has no Parse. So no `format` can be found in it. Where
the CLI refuses it, it has no Resolved Format (case 5). Where the CLI accepts it
(Specification, section 4, item 5), such as `--help`, it is outside this document. This
document binds only the refusal of such a command line, so that it constrains none of the
forms the Specification lets a CLI accept.
