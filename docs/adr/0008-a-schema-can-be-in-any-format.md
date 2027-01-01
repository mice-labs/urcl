---
status: accepted
---

# A Schema can be in any format, and the Specification names none

The Specification named one Schema format: it tied exit statuses 2 and 3 to the numbered
steps of `SCHEMA.md`, section 6, and cited that document in its guidance. But a CLI should
be describable in more than one format, as OpenAPI and Smithy both describe APIs over HTTP,
and HTTP defines 400 and 404 without mentioning either (urcl-ad1).

So a Schema is a description of command lines for one CLI in any format. The Specification
says that one can exist, defines no format and places no requirement through one. Its exit
statuses are defined without a Schema: 2 is a command line the CLI does not recognise as a
valid one, 3 is a Path that names no Resource. `SCHEMA.md` defines one format, the URCL
Schema format, and says itself which of its outcomes fits which exit status. Another format
does the same for its own.

## Considered options

- **Keep "Schema" for the format of `SCHEMA.md` alone**, with plain words for the general
  idea. Rejected because that format is to become a standard with a name of its own, beside
  others such as one based on Smithy, and "Schema" is the word for what they have in common.
- **A rule in the Specification for a CLI that refuses by a Schema, worded for any format.**
  Rejected because it says nothing the meanings of 2 and 3 do not. A CLI gateway is a CLI,
  so a Path its Schema leaves out names no Resource through it, and that is 3.

## Consequences

- `SCHEMA.md` can be renamed, or moved to a repo of its own, without a change to the
  Specification. Until then its name is the URCL Schema format (urcl-ku0).
- Label, Shape and Status node are terms of the URCL Schema format, not of every Schema.
- ADRs 0002 and 0005 are about the URCL Schema format. Both stay accepted, each with a dated
  amendment, as does ADR 0004.

## Amendments

- 2026-12-29: the URCL Schema format is now OpenURCL, and `SCHEMA.md` is now `OPENURCL.md`.
  It stays in this repo for now. The decision above stands (urcl-ku0). See
  [ADR 0010](0010-the-schema-format-here-is-openurcl-not-opencli.md).
- 2027-01-01: OpenURCL moved to the `open-urcl` repo, where `OPENURCL.md` now is
  ([`OPENURCL.md`][open-urcl-spec]), and it no longer stays in this repo. Label, Shape and
  Status node are defined in that repo's glossary, and ADRs 0002 and 0005 are about OpenURCL
  as before: ADR 0005 is now a stub that points to [ADR 0002 of
  `open-urcl`][open-urcl-adr-0002]. So the consequence above that both ADRs stay accepted
  no longer holds for ADR 0005, which is superseded; ADR 0002 and ADR 0004 stay accepted.
  The decision above stands (urcl-4ob).

[open-urcl-spec]: https://github.com/mice-labs/open-urcl/blob/main/OPENURCL.md
[open-urcl-adr-0002]: https://github.com/mice-labs/open-urcl/blob/main/docs/adr/0002-a-schema-describes-output-per-exit-status.md
