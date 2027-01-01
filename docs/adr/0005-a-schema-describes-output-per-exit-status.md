---
status: superseded
---

# A Schema describes output per exit status

Superseded on 2027-01-01 by [ADR 0002 of `open-urcl`][open-urcl-adr-0002], which holds the
decision, its considered options and its consequences for OpenURCL, the format this ADR was
about. The full text and its amendments are in the history of this repo, at commit 141e577.

The rules of URCL that this ADR also held are in
[ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md), with their
reasons and considered options: that `format` chooses only how output is serialised, what
output on exit status 6 holds, that no error document is defined, that an Action carried out
in part has no exit status of its own, and that `text` is the Format where `format` is not
given.

[open-urcl-adr-0002]: https://github.com/mice-labs/open-urcl/blob/main/docs/adr/0002-a-schema-describes-output-per-exit-status.md
