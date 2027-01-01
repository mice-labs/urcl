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

A CLI chooses which values of a Reserved Flag it offers on each Action. Whatever it offers
has the meaning given here. Some rules bind every CLI whatever it chooses; the Flag's own
section says which.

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
- `jsonl`: zero or more lines, encoded in UTF-8. Each line is one JSON text (RFC 8259) with
  no line feed or carriage return in it, followed by one line feed, the last line included.
  It carries the same data that `json` would: an array as one line for each of its elements,
  in order, and any other value as one line. One line can therefore stand for a value or for
  an array of that one value, and the line does not say which. `jsonl` is reserved for an
  Action that writes its results as they come, which `json` cannot hold until the last one
  (urcl-dxf).
- `csv`: one header row, then zero or more data rows, as RFC 4180 defines them, encoded in
  UTF-8 with no byte order mark. It is reserved for handing rows to programs that read
  tables (urcl-7pr). Section 3.4 says how it carries data.
- `text`: text meant for a person to read. URCL defines no form for it, so any standard
  output, empty included, is in `text`, and a Caller cannot parse it (urcl-ezr).

A CLI MAY offer values of its own, with no prefix and no registry. A value of `format` MUST
mean one Format across the CLI. Which Formats an Action offers can differ from Action to
Action (below), but the same value never means two things: where two Actions both offer
`tsv`, it is the same `tsv` on both. For a reserved value URCL says what the Format is; for
any other value the CLI does. This binds a CLI gateway like any CLI. A refusal given before
an Action is found can then be written in that Format (section 3.3, urcl-ezr).

Where `format` is not given, the CLI acts exactly as if `--format=text` were given: `text`
is the Default Format (urcl-ezr).

Every Action offers at least one value of `format`, and which ones is the CLI's choice for
each Action. A CLI SHOULD offer `text` on every Action. An Action MAY offer values of
`format` without `text` where it has no text output; `format` is then required on that
Action, since leaving it out asks for `text` (section 3.2). None of `json`, `jsonl`,
`csv` and `text` is required of a CLI.

`format` is the only way to choose a format. A CLI MUST NOT select the format of standard
output by any other Flag, such as `--json` or `--output=json`. This binds every CLI,
whichever values of `format` it offers.

Whichever values of `format` a CLI offers, it SHOULD keep to what `format` is for
(urcl-ezr):

- `format` SHOULD choose only how the output is serialised; it is not a way to choose what
  the output holds.
- A CLI SHOULD write the same data whichever Format is given: the same fields and the same
  values under `--format=yaml`, `--format=json`, `--format=toon`, `--format=jsonl`,
  `--format=csv`, `--format=text` and a Format of the CLI's own. Between `json`, `yaml`,
  `toon` and `jsonl` this already holds, since the other three carry what `json` would
  (above); the SHOULD adds `csv`, `text` and the Formats of the CLI's own. That a `csv` cell
  does not show the type of its value (section 3.4) is no departure from it. Under `text`,
  every field and every value the CLI would write for the same command line under another
  value SHOULD appear in the text. Where a Format cannot hold the data an Action writes, the
  CLI SHOULD NOT offer that Format on that Action as a cut-down view; it SHOULD offer a
  different Action, or another Flag that chooses which fields are written (next point).
- A CLI that wants to offer output with different fields SHOULD offer another Flag for
  that, not a value of `format`. Such a Flag changes the data alike under every Format.

### 3.2 When `format` is refused

`format` is never ignored. Every CLI, whichever values of `format` it offers, MUST refuse
each of these, a `format` it does not accept, and with exit status 2 unless it refuses the
command line for another reason that applies too (Specification, section 4.2):

- a value the Action does not offer;
- `--format` with no value;
- `--format=`, with an empty value;
- `format` given more than once.

Leaving `format` out on an Action that does not offer `text` falls under the first case,
since it asks for `text` (section 3.1). Which command lines have a Resolved Format, on these
refusals and where the CLI has found no Action, is set out in section 3.3, and what standard
output then holds in the Specification, section 4.2.

A CLI can find an Action without knowing whether the Path names a Resource, as where it
knows that every Member of `inbox` has a `message` that takes `list`, and has not looked up
whether `nobody` is a Member. It can then refuse `inbox nobody message list --format=` with
2.

Where the CLI refuses a conforming command line without having found an Action, because
there is none, as where the Path has an unknown Collection, or because it refuses before it
looks for one, `format` is not refused: the CLI exits with a status the Specification gives
for that refusal (section 4.2 there), never 2 on account of `format` (urcl-ezr).

### 3.3 The Resolved Format

The Resolved Format of a command line is the one the CLI writes standard output in. It is
always the Format asked for: the one the value of `format` names, or `text` where `format`
is not given (section 3.1). Not every command line has one.

A `format` is malformed, whether or not the CLI finds an Action, where it has a form section
3.2 lists, other than a value the Action does not offer; a malformed `format` names no
Format.

A command line has a Resolved Format where it falls under one of these two cases:

1. The CLI finds an Action, and it offers the Format asked for: that Format.
2. The CLI refuses a conforming command line without having found an Action, because there
   is none or because it refuses before it looks for one, as a CLI gateway that rate limits
   first does, and the CLI can write the Format asked for: that Format.

A command line has no Resolved Format where:

- `format` is malformed.
- The CLI finds an Action and it does not offer the Format asked for. This includes bare use
  of an Action that does not offer `text`.
- The CLI has found no Action and cannot write the Format asked for.
- The command line does not conform, since with no Parse the CLI cannot tell whether
  `format` was given.

A command line under case 1 or 2 keeps its Resolved Format on every exit status. That
includes a failure (exit status 1 or 64 to 125) and a refusal for a reason other than
`format`, such as a rate limit (exit status 6).

A `format` that is given never falls back to `text`. What standard output holds, with a
Resolved Format and without one, is set out in the Specification, section 4.2.

### 3.4 How `csv` carries data

`csv` holds the data `json` would where that is an array of objects, as one data row for
each object, in order, or a single object, as one data row. One data row can therefore stand
for an object or for an array of that one object, and the output does not say which. Any
other data, such as a number or an array of strings, gives no column names and cannot be
held in `csv`.

**Rows.** RFC 4180 leaves some choices open, and `csv` settles them:

- The header row is always there, so the output itself always gives the order of the
  columns. An array with no elements is the header row alone.
- There is at least one column. No two columns have the same name, and every data row has a
  cell for every column. There is one header row in the whole output, so an error written
  among the results is a data row with the same columns as the others.
- A row ends with CRLF, as in RFC 4180, or with a line feed alone. Every row of one output
  ends the same way, the last row included.

**Columns and cells.** A column is named after a member of the objects, and there is a
column for every member that any of them has. What a cell holds depends on the member's
value:

- a string is written as it is;
- a number, `true` or `false` is written as JSON writes it;
- null is an empty cell, and so is a member the object does not have. An empty string is
  empty too, so the three look the same.

The only escaping is the quoting RFC 4180 defines, as for a cell that holds a comma, a
double quote or a line break. A CLI MUST NOT change a value in any other way, such as by
putting a character before one that a spreadsheet program would read as a formula. Whether
a value has to be made safe depends on what reads the output, and is for the Caller
(Specification, section 6.4).

A cell does not show the type of its value: the number `5` and the string `5` are written
the same. A Caller that needs the type has to learn it elsewhere, such as from a Schema.

**Lists and nested objects.** Data written as `csv` SHOULD be flat: no member's value is an
array or an object. Where one is, the CLI chooses how to write it, and the rules above on
naming columns and on changing values do not limit that choice. Common ways are:

- as JSON text in the cell;
- as the elements of a list with a separator between them, as in `bob;carol`;
- as a column for each value inside it, named by where the value is, as JSON path notation
  does, such as `from.name` and `to.0`.

A CLI MUST write such values the same way on every Action, since `csv` means one Format
across the CLI (section 3.1), and SHOULD write lists and nested objects in the same one of
these ways. URCL does not say which way a CLI uses, so a Caller that knows only URCL can
split the output into rows and cells but cannot tell what such a cell holds.
