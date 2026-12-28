---
status: accepted
---

# URCL sets no order among the refusals of a conforming command line

More than one refusal can apply to one command line. In `inbox nobody message archive`,
there is no Member `nobody` (3), and `message` takes no Action `archive` (2). The
Specification had the Path judged first, so this was 3, while its rule for a CLI that
refuses by a Schema made it 2, since a Schema does not know which Members exist. The two
rules contradicted each other (urcl-ad1).

So the Specification says what each of 2 to 6 means, and not which of them a CLI exits with
where several apply. HTTP does the same: it defines 400, 401, 403, 404, 405 and 429 and
leaves the choice to the server, and a server commonly answers 405 from its routes without
looking the item up. A CLI can then refuse at the first reason it finds.

Two things do not vary:

- A command line that does not conform is always refused with 2, since it has no Parse for
  any other refusal to be about.
- A CLI that hides a Resource answers as it would if the Resource did not exist. The earlier
  rule, always 3, gave the Resource away on a CLI that exits with 2 for an unknown Action on
  a Member that does not exist.

## Considered options

- **The Path is judged first, for every CLI.** Rejected because a CLI gateway then has to
  look a Member up, which it often cannot do, before it refuses an Action it knows does not
  exist.
- **2 before 3.** Rejected because a CLI that looks its Resources up as it walks the Path
  would have to go on past a Member that does not exist to judge the Action.
- **An order for 2 and 3, with 4, 5 and 6 free**, as ADR 0007 had it. Rejected because one
  rule for all of them is simpler, and nothing sets 2 and 3 apart.

## Consequences

- 2 on a conforming command line no longer shows that the Path names a Resource.
- Two conforming CLIs can answer the same command line with different exit statuses. Each
  status is true, and with any of 2 to 6 no Resource was changed.
- A CLI can find an Action without knowing whether the Path names a Resource, so it can
  refuse a `format` with 2 where the Path names none (`RESERVED-FLAGS.md`, section 3.2).
- ADRs 0004 and 0007 stay accepted, each with a dated amendment.
