---
status: accepted
---

# The Schema format of this repo is OpenURCL, not OpenCLI

A Schema can be in any format ([ADR 0008](0008-a-schema-can-be-in-any-format.md)), so the
one this repo defines needs a name of its own, one that does not read as the only format for
URCL. It is to URCL what OpenAPI is to HTTP, which suggests OpenCLI. But OpenCLI is already
the name of other formats that describe a CLI, and those cover any CLI, with its arguments,
aliases and subcommands, where this one describes only URCL command lines. So it is called
OpenURCL: the name keeps the parallel with OpenAPI and says what the format describes
(urcl-ku0).

OpenURCL is defined in `OPENURCL.md`, and the root field `openurcl` of a Schema states its
version, which is a version of OpenURCL and not of URCL. Whether the Specification gets a
version is still open (urcl-ypp).

It stays in this repo for now. It rests on the Specification, `RESERVED-FLAGS.md` and the
glossary, which are all still changing, so a change to one of them often needs a change to
it. It moves to a repo of its own when something calls for that, such as a second format, a
contributor from outside, or releases at another pace than URCL's.

## Considered options

- **OpenCLI anyway.** Rejected because a document said to be in OpenCLI could then be in any
  of several formats that do not agree: that of Spectre.Console (`spectreconsole/open-cli`),
  which its library already writes, that of `bcdxn/opencli`, or this one.
- **OpenCLI by agreement with Spectre.Console.** Rejected because its format describes any
  CLI and this one relies on URCL's Paths and Actions, so one of the two would have to give
  up what it is for.
- **Keep the name URCL Schema format.** Rejected because it reads as the one format for
  URCL, which ADR 0008 says there is not.
- **A repo of its own now.** Rejected because a change to URCL would often be a change in
  two repos, with nothing yet gained from the split.

## Consequences

- Only the name, the file name and the root field change. A Schema that conformed conforms
  again once its field `urcl-schema` is renamed `openurcl`; the version stays `"0.1"`.
- Label, Shape and Status node stay in `GLOSSARY.md`, under a heading for OpenURCL, which
  marks the terms that move with it if it moves.
- A document in one of the OpenCLI formats is not one in OpenURCL. Whether it is a Schema
  depends on whether it describes command lines for one CLI, as for any format.
