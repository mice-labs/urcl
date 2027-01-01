---
status: accepted
---

# In a Schema, a Collection holds Collections or Members, never both

A Schema says of each Segment in a described command line whether it is a Collection or an
Id, so that a Policy can be written against "the Member of `user`" and not against a token
position. That has to come from the Schema alone, and be the same for every reader: a Segment
with two possible readings is one a Caller can pick the convenient reading of. So in
OpenURCL a Collection node has nested Collections or a Member node, and a Schema that
gives one both does not conform. After `user`, the next Segment is then always a Collection
name or always an Id.

This is stricter than the Specification, which only says a CLI SHOULD accept either
Collections or Ids at one position (section 4).

## Considered options

- **Allow both, and a Collection name wins.** `user admin show` would always be the Collection
  `admin`. A Schema could then describe both readings a CLI has at one position. Rejected
  because the CLI would have to read the Segment the same way for the Schema to be right, a
  Member whose Id equals a Collection name would be unreachable, and the simpler reading is at
  hand: `admin` is an Id of a `user` like any other.
- **Allow both, and accept either reading.** Describes the most command lines. Rejected
  because what the Segment is would then be ambiguous, which is the gap ADR 0001 closes for
  the Parse.

## Consequences

- For a conforming CLI that accepts both a Collection and an Id at one position, no
  conforming Schema describes both readings. Its Schema reads that position one way, and the
  command lines that need the other reading are not described.
- The rule holds for the root, which is a Collection node: the first Segment of every Path a
  Schema describes is a Collection name, or the first Segment of every one is an Id.
- All Members of a Collection are described alike. Something offered for one Member only,
  such as the administrators among users, is its own Collection or its own Action.
- Loosening this later would bring the ambiguity back, so it would need one of the rejected
  options' rules with it.

## Amendments

- 2026-12-28: a Schema can now be in any format, and this decision is about one in the URCL
  Schema format, which `SCHEMA.md` defines. Another format decides for itself whether a
  Collection can hold both (urcl-ad1). See
  [ADR 0008](0008-a-schema-can-be-in-any-format.md).
- 2026-12-29: that format is now OpenURCL, defined in `OPENURCL.md`, and the decision text
  above names it so. The rule is unchanged (urcl-ku0). See
  [ADR 0010](0010-the-schema-format-here-is-openurcl-not-opencli.md).
- 2027-01-01: OpenURCL moved to the `open-urcl` repo, so `OPENURCL.md` is now
  [there][open-urcl-spec]. The rule is unchanged (urcl-4ob).

[open-urcl-spec]: https://github.com/mice-labs/open-urcl/blob/main/OPENURCL.md
