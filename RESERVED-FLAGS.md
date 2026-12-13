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

- `json`: a JSON text (RFC 8259) encoded in UTF-8.
- `yaml`: a YAML 1.2 document, read with the YAML 1.2 Core schema and encoded in UTF-8. It
  holds only values JSON can represent: mappings with string keys, sequences, strings,
  numbers, `true`, `false` and `null`. It carries the same value that `json` would.
- `toon`: a TOON document (Token-Oriented Object Notation) as version 4.4 of the TOON
  specification defines it (https://github.com/toon-format/spec, `SPEC.md`, a Working Draft
  dated 2026-10-08), encoded in UTF-8. TOON encodes the JSON data model, and the document
  carries the same value that `json` would. A TOON encoder normalises how a number is
  written, so `1.0` appears as `1` and `-0` as `0`: the value is the same, not its spelling.
  The TOON version is part of the reserved value, so a later version of TOON comes in only
  with a later version of the Specification (section 2). `toon` is reserved as a compact
  Format for a Caller that is a language model and pays per token (urcl-ezr).

A CLI MAY offer values of its own, with no prefix and no registry. For such a value, the CLI
says what the format is.

A CLI chooses, for each Action, which values of `format` it offers, possibly none. `json` is
not required.

`format` is the only way to choose a format. A CLI MUST NOT select the format of standard
output by any other Flag, such as `--json` or `--output=json`. This binds a CLI whether or
not it offers `format`.

Where a CLI offers `format`, it SHOULD keep to what `format` is for (urcl-ezr):

- `format` SHOULD choose only how the output is serialised; it is not a way to choose what
  the output holds.
- A CLI SHOULD write the same data whichever Format is given: the same fields and the same
  values under `--format=yaml`, `--format=json`, `--format=toon` and a Format of the CLI's
  own. Between `json`, `yaml` and `toon` this already holds, since `yaml` and `toon` carry
  the same value that `json` would (above); the SHOULD adds the Formats of the CLI's own.
  Where a Format cannot hold the data an Action writes, the CLI SHOULD NOT offer that Format
  on that Action as a cut-down view; it SHOULD offer a different Action, or another Flag
  that chooses which fields are written (next point). Section 3.3 asks the same data of the
  text written without `format`.
- A CLI that wants to offer output with different fields SHOULD offer another Flag for
  that, not a value of `format`. Such a Flag changes the data alike under every Format and
  in the text written without `format`.

### 3.2 When `format` is refused

`format` is never ignored. Every CLI, including one that offers `format` on no Action, MUST
refuse with exit status 2 a `format` it does not accept, which is each of these:

- a value the Action does not offer, which is every value on an Action that offers none;
- `--format` with no value;
- `--format=`, with an empty value;
- `format` given more than once.

The Path is judged before `format` (Specification, section 4): where the Path names no
Resource, the CLI exits with 3, not 2, whatever `format` is. That is still a refusal.

Where `format` is refused, the CLI has no format to write in, so it falls back to the rule
of section 3.3 that standard output without `format` SHOULD be text meant for a person to
read. It MAY write to standard output, for example what went wrong and what to do next, or
write nothing there; what it writes there SHOULD be text meant for a person to read. This
holds for each of the four cases above alike (urcl-ezr). A Caller therefore cannot parse
standard output of a refused `format` as any Format.

### 3.3 Standard output

Where `format` is given and not refused, the CLI MUST write standard output in that format.
Where `format` is refused, section 3.2 says what the CLI may write to standard output.

- For `json`, `yaml` and `toon`, on exit status 0, standard output MUST be exactly one
  document in that format: the result of the command line. It is never no document. An
  Action with nothing to report still writes one document; which one, such as null, the
  empty object or the Member it acted on, is the CLI's choice, and its Schema's Shape for
  exit status 0 can describe it. URCL fixes none (urcl-ezr). Under `json` and `yaml`, empty
  standard output on exit status 0 does not conform.
- For `json`, `yaml` and `toon`, on any other exit status, standard output MUST be either
  empty or exactly one document in that format. Under `json` and `yaml`, empty standard
  output there means the CLI wrote no document; under `toon` it can also be the empty
  object, as follows.
- For a value of the CLI's own, the CLI says what standard output holds, on exit status 0
  as on any other; it may make empty standard output its result, as an empty `csv` can be.

So with `format` given, under `json`, `yaml` or `toon`, standard output holds one document
on exit status 0, and nothing or one document in that format on any other exit status;
where `format` is refused, it holds nothing or text meant for a person (section 3.2). A
refused `format` is the only case in which what a CLI writes to standard output with
`format` given is not in a Format.

TOON version 4.4 encodes an empty object at the root as an empty document, with no lines (its
section 8), and gives an encoder no other way to write it: an encoder writes no blank line,
comment line or trailing newline (its sections 5.1 and 12). TOON also decodes an empty
document to the empty object (its section 5). On exit status 0 standard output holds exactly
one document, so there empty standard output under `toon` is the TOON document of the empty
object, whether or not a Shape is given. On any other exit status, empty standard output
under `toon` alone does not say whether the CLI wrote no document or wrote the empty object.
Where the CLI's Schema gives a Shape for that Action, `toon` and exit status, standard
output holds exactly one document ([`SCHEMA.md`](SCHEMA.md), section 3.8), so empty standard
output there is the TOON document of the empty object, and it matches or fails the Shape as
the empty object does. Where no Shape is given, a Caller cannot tell the two apart from the
output, and a CLI that offers `toon` SHOULD say which it is. Its Schema can say only that it
is the empty object, by a Shape for that exit status, since an exit status with no Shape
says nothing about standard output beyond this section; that it is no document can be said
only in its documentation. URCL gives the empty object no TOON spelling of its own
(urcl-ezr).

The rule for standard output on exit status 6 is stated with that exit status (Specification,
section 4). A Schema can describe what standard output holds for each Format and exit status
([`SCHEMA.md`](SCHEMA.md), section 3.8).

Without `format`, standard output SHOULD be text meant for a person to read. URCL defines no
form for it, so a Caller cannot parse it as any Format, and a Schema, which describes output
only per Format, describes none of it. That text SHOULD hold the same data as the output
under a Format the Action offers: every field and every value the CLI would write for the
same command line under that Format appears in the text, since section 3.1 has `format`
choose only how the output is serialised (urcl-ezr).

A command line that does not conform has no Parse, so no `format` can be found in it. Where a
CLI refuses such a command line, there is no format asked for, so standard output falls under
the rule without `format` above: what the CLI writes there SHOULD be text meant for a person
to read. One it accepts under section 4, item 5 of the Specification is outside this document.
