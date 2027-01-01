---
status: accepted
---

# A Schema describes output per exit status

A Caller that reads a Schema should be able to tell what an Action prints, so that it can
parse the result and generate code for it. So an Action node gains one optional field,
`statuses`, a map of Status nodes, a sixth kind of node, which says what some or all of the
Action's exit statuses mean; each Status node can give a Shape of the data standard output
holds on that exit status, and another of each line under `jsonl` or data row under `csv`. A
Shape is a JSON Schema, draft 2020-12, embedded whole, and not a node. Which values of
`format` the Action offers, the Schema says by listing `format` in the Action's `flags` as
an ordinary `enum` Flag, whose `values` are the values offered; a Flag node gains an
optional `default` for every Flag that takes a value, `format` excepted.

A Shape is given per exit status, not per Format, because `format` chooses only the
serialisation: every Format of an Action carries the same data, so one Shape describes it
whichever Format is given. `jsonl` has a Shape of its own, `line-shape`, because a Caller
reads it a line at a time ([ADR
0011](0011-jsonl-is-the-stream-format-under-the-same-rules.md)), and `csv`, which can be
read whole or a row at a time, is described by either or both ([ADR
0012](0012-csv-is-reserved-with-untyped-cells-and-a-header.md)). Under `json`, `yaml` and
`toon` standard output holds one document whose value matches the Shape; under a value of
the CLI's own the Shape describes the data that Format holds, and the `description` of the
`format` Flag says how the Format carries it; under `text` the Shape describes the data the
text should hold, which has no form to check against it. Meanings of statuses are stated per
Action, as OpenAPI states a description per response, not in one map at the root.

The key `default` in `statuses` describes every exit status the Action does not list, 0
included, as OpenAPI's `default` response covers every response not declared; an Action
with `statuses` SHOULD list 0, so that `default` describes its refusals and failures. The
refusals a CLI gives before it finds an Action, as where the Path names no Resource, the
Resource takes no such Action or the CLI refuses before it looks for one, such as on a rate
limit (exit status 6), get no node of their own. As OpenAPI describes shared errors on every
operation, they are described on the Actions, under their exit status or under `default`,
if at all, and a Schema that describes them SHOULD give the same Shape on every Action that
describes that exit status: a CLI that has found no Action cannot choose one Action's Shape
over another's. A Status node is a node so that a reference can give one on many Actions, as
OpenAPI shares a response by `$ref`, each Action able to word its meaning in the reference's
`description`. A SHOULD on a Schema is advice to its author, not a conformance rule, so a
Schema that does not follow either SHOULD still conforms (urcl-ezr).

`format` chooses only how output is serialised, not what it holds: whichever values of
`format` a CLI offers, it SHOULD write the same fields and values whichever Format is given;
a CLI that wants output with a different set of fields SHOULD offer another Flag for it, not
a value of `format`; and where a Format cannot hold an Action's data, the CLI SHOULD offer a
different Action or another Flag that chooses the fields, not a cut-down view under that
Format (`RESERVED-FLAGS.md`, section 3.1). A Caller picks a Format for the parser it has,
not for the data it wants, so the data should not depend on that choice; a different set of
fields is a different request, which another Flag states. One `shape` per exit status builds
on that SHOULD: a CLI whose Formats carry different data on one exit status cannot be
described exactly by a Schema (urcl-ezr).

A Shape is JSON Schema whole because Callers, code generators and models already read it;
MCP's `outputSchema` is one. Its `$ref` is JSON Schema's own, starting from the document
that holds the Shape, so `#/definitions/...` reaches Shapes shared between Actions and
recursive ones. JSON Schema leaves the base of a schema embedded in a document of another
kind to that kind (2020-12 core, 9.1.1), and does not define a reference into a place it
does not know to hold a schema, so URCL defines both: the base is the holding document, and
the value a fragment finds there is read as a JSON Schema. OpenAPI 3.1 relies on the same
reading for `#/components/schemas/...`, by deferring to RFC 3986, section 5.1 for the base
when no `$id` is given.

`format` is an ordinary Flag in the Schema because nothing else on the Action names the
Formats: with Shapes per exit status, listing it in `flags` states the Formats once. Section
6 of `OPENURCL.md` then checks it as any `enum` Flag, and the conformance rules that its
node is an `enum`, not `repeatable` and has no empty value make every refusal of `format` in
`RESERVED-FLAGS.md`, section 3.2 a command line the Schema does not describe. Where `format`
is not given, the CLI acts as if `--format=text` were given, on every Action
(`RESERVED-FLAGS.md`, section 3.1), so the `format` node has no `default`, and its
`required` is `true` exactly where `text` is not among its `values`, which makes `format`
not given there a command line the Schema does not describe too (`OPENURCL.md`, sections 3.5
and 5). Every Action offers at least one value of `format` (`RESERVED-FLAGS.md`, section
3.1), and a Schema reads an Action node whose `flags` does not list `format` as if it listed
one whose `values` are `text` alone, a reading of the Schema's own: section 6 of
`OPENURCL.md` describes `--format=text` on it and no other `format`. The order of `values`
carries no meaning. A `default` is allowed only on a Flag with a `type`, is a value that
`type` matches, and is not given with `required: true`, where it would never apply. It takes
no part in which command lines a Schema describes.

URCL defines no document for a non-zero status beyond one SHOULD: on exit status 6, output
whose Resolved Format can hold named fields gives `retry-after`, a duration in the form
RFC 3339, Appendix A gives, which JSON Schema's `duration` format also cites (`SPEC.md`,
section 4.2). That appendix calls itself informational, so URCL names it as the source of
the form and not as a normative rule. Under `text` the SHOULD is to say how long to wait, in
no form URCL defines. Where `format` is refused (`RESERVED-FLAGS.md`, section 3.2), standard
output is empty (`SPEC.md`, section 4.2), so no Shape applies
([ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md)).
Neither OpenAPI nor HTTP requires an error body to be an object, and RFC 9457's problem
details are opt-in.

An Action carried out only in part gets no exit status of its own; it exits with 1 or with
one of 64 to 125. HTTP's 207 is useful only with the multistatus body WebDAV defines
(RFC 4918), and what a part is differs by Action.

## Considered options

- **Shapes per value of `format`, as OpenAPI keys response content by media type.** This was
  the first form of this decision: an `output` map keyed by the values of `format`, each
  entry holding Shapes by exit status. Dropped once `format` was settled to choose only the
  serialisation (`RESERVED-FLAGS.md`, section 3.1): every Format then carries the same data,
  so the Shapes said the same thing once per value of `format`, with no conformance rule able
  to check that they agreed, since whether two JSON Schemas are equivalent cannot be checked
  in general. It also left output without `format`, then in no value of `format`, with no
  Shape at all (urcl-ezr).
- **`formats`, a map on the Action of the values of `format` it offers, with `format` left
  out of `flags`.** This was the second form of this decision. It was dropped for `format`
  in `flags`: the objection to listing `format` there, that the Formats would be stated twice,
  in `flags` and in the map of Shapes, fell away once Shapes were per exit status, and a
  separate map gave `format` rules of its own that an `enum` Flag already has (urcl-ezr).
- **Output without `format` in a Format with no name, which no Schema can state.** Rejected
  for the reserved value `text`: a Caller could not ask for the text by name (urcl-ezr).
- **`text` without `format` even on an Action that does not offer it.** Rejected: the Caller
  would get output in a Format it cannot ask for; `format` is required there instead
  (urcl-ezr).
- **A Format of each Action's own where `format` is not given, stated by the `default` of its
  `format` node or, without one, by the first of its `values`.** This was the form of this
  decision until 2026-12-14. It let an Action meant for programs write `json` without
  `format`. Withdrawn: a Caller then needed the Schema to know what Format it gets without
  `format`, and the order of `values` had a meaning no other `enum` has (urcl-ezr).
- **The Format nested inside the status, as OpenAPI does.** Rejected: with one Shape per
  exit status there is nothing per Format left to nest.
- **One Shape per Action, as Smithy has.** Smithy gives an operation one output shape and
  lists its errors apart, and puts the format in a protocol trait on the service. Rejected:
  what an Action prints differs by exit status, as on a rate limit.
- **A value of `format` that selects fields, such as `--format=summary`.** Rejected: the
  Format a Caller can parse would then decide which data it gets, and the Shapes of two
  Formats of one Action would describe different data. Another Flag selects the fields.
- **A map of statuses at the root.** Rejected: what a status means depends on the Action.
- **A node of its own for the refusals given before an Action is found.** Rejected: OpenAPI
  has none either, and describing them on the Actions puts them where a Caller already reads
  the Action's other statuses (urcl-ezr).
- **Shape nodes of URCL's own, built on the types of `OPENURCL.md`, section 3.6; a named
  subset of JSON Schema; Smithy's shape language.** Rejected for JSON Schema whole, which
  Callers, code generators and models already read. Its cost is the first consequence
  below.
- **A URCL-defined error document, such as RFC 9457 problem details.** Not added; the
  exit 6 SHOULD covers the case at hand.
- **An exit status for a partly carried out Action, after HTTP's 207.** Rejected for the
  reason above.
- **What a status means given in place on each Action, not as a node, so that only its
  Shape can be shared, through the Shape's own `$ref`.** This was the form of this decision
  until 2026-12-15. Dropped: a refusal described on many Actions then repeated its
  description on each, where a reference to one Status node states it once (urcl-ezr).

## Consequences

- Conformance of a Schema now leans on an outside specification, JSON Schema 2020-12, and one
  document holds two `$ref` rules, that of `OPENURCL.md`, section 4 in the tree and JSON
  Schema's inside a Shape, as an OpenAPI 3.1 document does.
- A tool that copies referenced values into one document has to rewrite the `$ref`s of the
  Shapes it moves, since each keeps the base of the file it was written in.
- A Caller without the Schema learns nothing from a status of 64 to 125.
- Without `format`, a Caller gets what `--format=text` gets (`RESERVED-FLAGS.md`, section
  3.1): standard output in `text` on every Action that offers it, or a refusal with exit
  status 2 and empty standard output on one that does not; it needs no Schema to know which
  Format that is.
- A CLI that offered a value `text` of its own with another meaning no longer conforms.
- Decoupling the Schema format from the Specification (urcl-ad1) is left for later.

## Amendments

- 2026-12-10: the decision first said nothing tied the Shapes of two Formats. A CLI that
  offers `format` now SHOULD write the same data whichever Format is given, and SHOULD offer
  another Flag, not a value of `format`, for a different set of fields, so the Shapes of an
  Action's Formats are expected to describe the same data (urcl-ezr).
- 2026-12-10: `toon` became a reserved value of `format`
  ([ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md)). A Shape
  under `toon` is matched against the value the TOON document carries, as one under `yaml`
  is, and the Shapes under `json`, `yaml` and `toon` are expected to give the same reference.
  Under `toon` a Shape means standard output holds exactly one document, as under any
  Format, and TOON writes the empty object at the root as an empty document, so there empty
  standard output is the empty object and the Shape decides whether it is allowed
  (urcl-ezr).
- 2026-12-12: the same-data SHOULD lost its qualifier "as far as that Format can hold them",
  and what a refused `format` writes SHOULD be text meant for a person rather than being
  left unconstrained, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records
  (urcl-ezr).
- 2026-12-12: on exit status 0, standard output under `json`, `yaml` and `toon` is always
  exactly one document
  ([ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md)), so a
  Shape under 0 says only which document, and an exit status 0 with no Shape leaves a
  document undescribed rather than allowing none. A Shape still rules out empty standard
  output under `json` and `yaml` on the other exit statuses (urcl-ezr).
- 2026-12-12: the decision no longer restates what a refused `format` should write; it
  points to the SHOULDs for the Default Format in `RESERVED-FLAGS.md`, section 3.3, where
  that is stated once, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records. No
  rule changed (urcl-ezr).
- 2026-12-13: the default became the Default Format, a Format with no name, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records. It
  is no value of `format`, so `output`, keyed by values of `format`, still had no field for
  it and a Schema then described none of it; `SCHEMA.md` then said `output` is keyed by the
  value of `format` that names each Format. The `SCHEMA.md` passages on empty standard
  output under `toon` were removed, leaving one clause that under `toon` it is the document
  of the empty object, per the TOON specification. No rule changed (urcl-ezr).
- 2026-12-13: a Shape is given per exit status, not per Format. The `output` map and the
  `shapes` of its entries were replaced by `formats`, a map keyed by the values of `format`
  the Action offers, each value an object with an optional `description`, and by an
  optional `shape` in each entry of `statuses`. The decision text above was rewritten in
  place to this form, and its title and file name changed to match; the amendments above
  that speak of `output` or of the Shapes under each value of `format` describe the first
  form. A Shape now also describes the data of the Default Format, though not its form
  (urcl-ezr).
- 2026-12-13: `format` is an ordinary `enum` Flag listed in an Action's `flags`, and
  `formats` was removed with the rule that a Schema listing `format` in `flags` does not
  conform; a value of the CLI's own is explained in the `format` Flag's `description`. A Flag
  node gained an optional `default`, which for `format` states the Action's Default Format.
  `text` became a reserved value, and the Default Format of an Action that offers `format`
  is always one of the values it offers, the CLI's choice, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records; a
  `format` node with no `default` has the first of its `values` as the Default Format. The
  decision text above was rewritten in place again to this form; the amendments above that
  speak of `formats`, of `output` or of a Default Format with no name describe earlier forms.
  `urcl-schema` stays `"0.1"` (urcl-ezr).
- 2026-12-13: `statuses` gained the key `default`, and `SCHEMA.md` lost its sentence that a
  Schema has no catch-all key. The refusals given before an Action is found are described
  on the Actions, with the SHOULD of the same Shape on every Action that describes their exit
  status, as the decision above gives. `urcl-schema` stays `"0.1"` (urcl-ezr).
- 2026-12-14: the per-Action Default Format was withdrawn, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records:
  where `format` is not given or is refused, standard output is in the Default Format, kept
  as one Format for the whole of URCL, `text`, on every Action. The `format` Flag node lost
  its `default`, and with it the rule that the first of its `values` is the Default Format
  and the meaning that rule gave to the order of `values`. The node's `required` is now
  `true` exactly where the Default Format is not among its `values`. The reason: a Caller
  then needs no Schema to know what Format it gets without `format`. The decision text
  above was rewritten in place to this form; the amendments above that speak of an Action's
  Default Format describe earlier forms. `urcl-schema` stays `"0.1"` (urcl-ezr).
- 2026-12-14: a given `format` never falls back to the Default Format, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records: on a
  refused `format` standard output is empty, and where no Action is found and `format` is
  given it is empty or in the Format the value of `format` names. The decision text above
  no longer says a refused `format` resolves to the Default Format, and the amendments above
  that say so describe earlier forms. The SHOULD of one Shape on every Action for a refusal
  given before an Action is found now matters more, since such a refusal can now be in a
  Format of the CLI's own as well as a reserved one. `urcl-schema` stays `"0.1"` (urcl-ezr).
- 2026-12-14: leaving `format` out is exactly the same as `--format=text`, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records. An
  Action node whose `flags` does not list `format` is now read as if it listed
  `"format": {"type": "enum", "values": ["text"]}`, so it offers `text` alone, where before
  it offered no value of `format` and every `format` on it failed section 6 of `SCHEMA.md`.
  That section now passes `--format=text` on such an Action and fails every other `format`
  there, and its example shows `outbox alice message create --to=bob --format=text` as
  described. The rules that a `format` node has no `default` and has `required: true`
  exactly where `text` is not among its `values` are unchanged. The decision text above was
  reworded to match. `urcl-schema` stays `"0.1"` and no exit status is added (urcl-ezr).
- 2026-12-14: the decision text above no longer gives "such an Action offers `text` alone"
  as the reason for reading an Action node that lists no `format` Flag as offering `text`
  alone: every Action offers at least one value of `format`, and that reading is the
  Schema's own, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records. No
  rule changed (urcl-ezr).
- 2026-12-15: the decision text above no longer reads as listing every refusal given before
  an Action is found as one where the Path names no Resource or the Resource takes no such
  Action; a refusal the CLI gives before it looks for an Action, such as on a rate limit
  (exit status 6), is one too, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records. No
  rule changed (urcl-ezr).
- 2026-12-15: a status entry became a Status node, a sixth kind of node with a required
  `description` and an optional `shape`, and `statuses` became a map of them. The reason is
  sharing by reference: a reference (`SCHEMA.md`, section 4) can now give one Status node on
  many Actions, as OpenAPI shares a response by `$ref`, its `description` replaced where an
  Action words the meaning for itself, so a Schema can follow the SHOULD of the same Shape
  on every Action for a refusal given before an Action is found by stating it once. A Shape
  is still not a node. The rule of `SCHEMA.md`, section 5 for status entries was folded into
  its rules for nodes, and the rule after it renumbered. The decision text above was
  reworded to match, and the option of a reference node for a status entry, rejected
  before, became the decision; the considered options now record the earlier form.
  `urcl-schema` stays `"0.1"` (urcl-ezr).
- 2026-12-28: the decision text above gained the clause that under `text` the exit 6
  SHOULD is to say how long to wait, in no form URCL defines, as
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md) records, and
  the considered option on a URCL-defined error document now names the exit 6 SHOULD, not
  the `retry-after` SHOULD alone. The `retry-after` rule for a Resolved Format that can
  hold named fields is unchanged, and `urcl-schema` stays `"0.1"` (urcl-kdf).
- 2026-12-28: a Schema can now be in any format, and this decision is about one in the URCL
  Schema format, which `SCHEMA.md` defines. The consequence above that decoupling that
  format from the Specification is left for later no longer holds (urcl-ad1). See [ADR
  0008](0008-a-schema-can-be-in-any-format.md). Section 6 of `SCHEMA.md` now ends in named
  outcomes, and the decision text above was reworded to match; which command lines a Schema
  describes is unchanged, and `urcl-schema` stays `"0.1"` (urcl-bxz).
- 2026-12-29: the format this decision is about is now OpenURCL, defined in `OPENURCL.md`,
  and the text above the amendments names that file. The root field `urcl-schema` became
  `openurcl`, still `"0.1"`. The amendments above use the earlier names. No rule changed
  otherwise (urcl-ku0). See
  [ADR 0010](0010-the-schema-format-here-is-openurcl-not-opencli.md).
- 2026-12-29: the rules on standard output are now in the Specification, section 4.2, and
  the decision text above cites them there. No rule changed (urcl-bql). See
  [ADR 0004](0004-urcl-reserves-flag-names-and-exit-statuses-but-no-action.md).
- 2026-12-31: a Status node gained an optional `line-shape`, a Shape that each line of
  standard output matches under `jsonl`, and `shape` now describes output in every other
  Format. The consequence above that left streams of values for later was removed.
  `openurcl` stays `"0.1"` (urcl-dxf). See
  [ADR 0011](0011-jsonl-is-the-stream-format-under-the-same-rules.md).
- 2026-12-31: `line-shape` now also describes the object each data row of `csv` stands for,
  beside `shape`, which describes the whole output. The consequence above that left `csv`
  and `tsv` for later was removed: `csv` is reserved and `tsv` is not. `openurcl` stays
  `"0.1"` (urcl-7pr). See
  [ADR 0012](0012-csv-is-reserved-with-untyped-cells-and-a-header.md).
