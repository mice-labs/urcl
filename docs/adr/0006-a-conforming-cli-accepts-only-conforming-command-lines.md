---
status: accepted
---

# A conforming CLI accepts only conforming command lines

The Specification, section 4, item 5 let a conforming CLI also accept command lines that do
not conform, such as `--help`. Other documents then carried carve-outs for a command line
that is accepted without conforming: `RESERVED-FLAGS.md` put it outside its rules, and the
refusal rules of ADR 0004 were narrowed to the refusal of such a command line. Each
carve-out asked a reader to know whether the CLI accepts a form the Specification does not
describe, which the command line itself does not show (urcl-1gj).

So there is one tier of conformance. A CLI MUST refuse every command line that does not
conform, with exit status 2, and a CLI that accepts anything that does not conform is not a
conforming CLI. A CLI that wants to offer help offers it as an Action (`snailbox help`).

- The empty command line has no tokens and so no Action. It does not conform and is refused
  with exit status 2 like the rest. A CLI is an interface, which is different from a script
  or a command that does something when run bare.
- `--help` as a Flag after an Action (`inbox list --help`) conforms. The Specification says
  nothing about it: a CLI may offer it.
- The Specification, section 4, item 4 (Reach) stays a MUST. Its reason is no longer other
  command-line forms but other channels: a prompt on standard input, the environment,
  configuration.
- A conforming CLI gateway can still stand in front of a CLI that does not conform: it
  refuses the non-conforming forms itself.

## Considered options

- **Keep item 5 as a MAY.** Rejected because every document that touches a refusal then has
  to say what happens to a command line a CLI accepts without conforming, and a program that
  knows only the Specification cannot tell whether a CLI accepts such forms.
- **A second tier, a "partly conforming" CLI that accepts such forms** (proposed
  2026-12-13). Rejected on 2026-12-28 because it adds a category of CLI and a term to the
  glossary for a convenience that an Action (`help`) already gives (urcl-1gj).

## Consequences

- The Specification, section 4, item 5 is the refusal rule above; item 6 is unchanged.
- `RESERVED-FLAGS.md`, section 3.3 has no paragraph on an accepted command line that does
  not conform, and a command line that does not conform has no Resolved Format.
- `OPENURCL.md`, section 7 lists `--help` as a command line the CLI refuses because it does
  not conform.
- ADRs 0001, 0003 and 0004 stay accepted: each has a consequence or a sentence contradicted
  here, and a dated amendment points to this ADR. Their main decisions stand.
- The Specification stays a draft with no version bump (urcl-ypp).

## Amendments

- 2027-01-01: `OPENURCL.md`, which the consequence above names, is now in the `open-urcl`
  repo: [`OPENURCL.md`][open-urcl-spec]. It still lists `--help` in section 7 (urcl-4ob).

[open-urcl-spec]: https://github.com/mice-labs/open-urcl/blob/main/OPENURCL.md
