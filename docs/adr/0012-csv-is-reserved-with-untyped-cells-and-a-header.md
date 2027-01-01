---
status: accepted
---

# `csv` is reserved, with untyped cells and a header always there

Spreadsheets and many data tools read CSV and not `jsonl`. A CLI could already offer a `csv`
of its own, but its separator, quoting and header were then the CLI's choice, so a Caller
that knew only URCL could not parse it. URCL now reserves `csv` and defines it in
`RESERVED-FLAGS.md`, sections 3.1 and 3.4 (urcl-7pr).

`csv` is the first reserved Format a program can parse that does not carry the value `json`
would by itself: every cell is text, and null, a missing member and the empty string look
the same. That loss comes with CSV, and a Shape gives the types back.

The header row is always there, so the order of the columns is never in doubt, even where
there are no data rows.

The only change a CLI makes to a string is the quoting that keeps the output valid CSV. A
spreadsheet can run a cell as a formula, but only the Caller knows whether the output goes
to one, so making it safe is the Caller's to do (`SPEC.md`, section 6.4).

Data under `csv` SHOULD be flat. RFC 4180 says nothing about lists or nested objects, and
what is published on top of it differs: the W3C's tabular data model splits a cell on a
separator, and Data Package's Table Schema has both a delimited list and JSON in a cell. So
URCL names the common ways and leaves the choice to the CLI, which keeps to one way on every
Action.

In OpenURCL, `csv` gets no field of its own. The same output is both a whole table and a
series of rows, so `shape` describes the first and `line-shape` the second, and a Schema
gives either or both.

## Considered options

- **Leave `csv` to each CLI.** Rejected because a Caller then meets a different dialect on
  every CLI.
- **Reserve `tsv` too.** Rejected. The registered `text/tab-separated-values` cannot hold a
  tab or a line break in a cell, so whether an Action could write its output would depend on
  the data, and an escaping rule would be a dialect of URCL's own. A CLI can still offer a
  `tsv` of its own.
- **Forbid lists and nested objects.** Rejected because one list among the fields would then
  keep an Action from offering `csv` at all.
- **Require JSON text in the cell for them.** Rejected because the other ways are common too
  and can suit the data better.
- **CRLF alone, as RFC 4180 has it, or a line feed alone.** Rejected because CSV libraries
  differ in which they write, and accepting both costs a Caller little.
- **Put a character before a cell that looks like a formula.** Rejected because it changes
  the value for every Caller, cannot be undone reliably, and also catches values such as
  `-5`.
- **A second value for `csv` written over time, as `jsonl` is to `json`.** Rejected because
  the output would be the same: CSV is already one row after another.
- **A `row-shape` field in OpenURCL.** Rejected because it would say what `line-shape` does.

## Consequences

- A Caller that knows only URCL can split any `csv` into rows and cells, but cannot tell
  what a cell that stands for a list or a nested object holds.
- A CLI has to know its columns before it writes the first row, or collect every result
  first.
- A single value, or an array of anything but objects, cannot be written as `csv`.
- A CLI that offered a value `csv` of its own with another meaning no longer conforms.
- Every OpenURCL Schema that conformed still does, and `openurcl` stays `"0.1"`. One that
  lists `csv` beside a `line-shape` now has that `line-shape` describe the rows too.

## Amendments

- 2027-01-01: the paragraph above on OpenURCL, the `row-shape` option and the last
  consequence are now in [ADR 0003 of `open-urcl`][open-urcl-adr-0003]. They stay as they
  were when written (urcl-4ob).

[open-urcl-adr-0003]: https://github.com/mice-labs/open-urcl/blob/main/docs/adr/0003-line-shape-describes-jsonl-lines-and-csv-rows.md
