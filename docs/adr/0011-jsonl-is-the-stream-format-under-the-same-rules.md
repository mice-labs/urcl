---
status: accepted
---

# `jsonl` is the stream Format, under the same rules as every other

Under `json`, `yaml` and `toon` standard output holds one document, so an Action that
writes results as they come, such as one that follows a log, had no reserved Format a
program can parse. URCL now reserves `jsonl`, one JSON text per line, and defines it in
`RESERVED-FLAGS.md`, section 3.1 (urcl-dxf).

`jsonl` has no rules of its own on failure. As under every Format, standard output is in the
Resolved Format or, on a non-zero exit status, may be empty, and the exit status means what
it always does (`SPEC.md`, section 4.2). A CLI may write errors among its results, in any
position, since an Action can fail on one Member and go on to the next, or leave them to
standard error. URCL defines no form for an error, as before
([ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md)).

`jsonl` carries the data `json` would: an array as one line per element, any other value as
one line. So `retry-after` on exit status 6 needs no exception.

In OpenURCL, a Status node describes `jsonl` with a field apart from `shape`, `line-shape`,
which each line matches. OpenAPI 3.2 makes the same split for formats such as
`application/jsonl`: its `schema` covers the whole content and its `itemSchema` each item.

## Considered options

- **JSON text sequences (RFC 7464).** Rejected because each text starts with a control
  character, the record separator, which line-based tools do not expect.
- **Cite JSON Lines instead of defining the form.** Rejected because that is a convention on
  a website. URCL's own definition is short, and requires the line feed after the last line,
  so that a Caller can tell a whole last line from one cut off.
- **Failure rules for `jsonl` alone**, such as lines that stand as good on exit status 1, or
  no refusal once a line is written. Rejected because the choice of Format would then change
  what an exit status means.
- **An error always as the last line, or with a field that marks it.** Rejected because an
  Action can fail in part and go on, and the form of an error is the CLI's to choose.
- **One `shape` for `jsonl` too, matched against the array of its lines.** Rejected because
  a Caller of an Action that never ends has no whole array to check, and because one line
  can stand for a value or for an array of one.
- **`shape` read as one line under `jsonl`.** Rejected because one field would mean two
  things on an Action that offers both `json` and `jsonl`.

## Consequences

- A Schema for an Action that offers both `json` and `jsonl` describes the data twice, once
  in `shape` and once in `line-shape`. A `$ref` keeps that short, but nothing checks that
  the two agree.
- A `line-shape` cannot say how many lines there are or in which order they come.
- A CLI that offered a value `jsonl` of its own with another meaning no longer conforms.
- Every OpenURCL Schema that conformed still does, and `openurcl` stays `"0.1"`.

## Amendments

- 2026-12-31: `jsonl` is no longer the only reserved Format for results that come over time.
  The SHOULD to write each line as soon as the CLI has it now covers the rows of `csv`, and
  `line-shape` also describes those rows, so the decision text above no longer calls it a
  field of `jsonl`'s own. No rule for `jsonl` changed (urcl-7pr). See
  [ADR 0012](0012-csv-is-reserved-with-untyped-cells-and-a-header.md).
- 2027-01-01: the paragraph above on OpenURCL, `line-shape` and OpenAPI 3.2's `itemSchema`,
  and the first, second and fourth consequences, are now in [ADR 0003 of
  `open-urcl`][open-urcl-adr-0003], with the considered options on `shape`. The paragraph
  stays as it was before the move. The reference to ADR 0005 for the form of an error is
  now to ADR 0004, where the reasons for defining no error document are (urcl-4ob).

[open-urcl-adr-0003]: https://github.com/mice-labs/open-urcl/blob/main/docs/adr/0003-line-shape-describes-jsonl-lines-and-csv-rows.md
