---
status: accepted
---

# URCL reserves Flag names and exit statuses, but no Action

A Caller that knows URCL but not the CLI should be able to ask for output it can parse,
where the Action offers such a format, and to tell from the exit status whether a command
line was carried out. So URCL reserves a Flag name, `format`, and gives every exit status a
meaning, leaving those of 64 to 125 to the CLI. It still reserves no Action: an Action says
what is done to a Resource, and URCL gives no Action a meaning so that no program reads one
as leaving Resources unchanged. `format` and the exit statuses say nothing about what is
done; they are about how the CLI answers the Caller.

A Reserved Flag serves the Caller, not a Decision. A reserved meaning is never a reason to
permit a command line that would be refused without it. That rules out Flags such as
`--dry-run`: a Policy that permitted `--dry-run` because it changes nothing would rely on
every CLI meaning it, and a CLI that did not would change Resources under it.

`format` takes a value, `--format=json`, so that one Flag covers every format, and a CLI may
offer values of its own. Every Action offers at least one value of `format`, and which ones
is the CLI's choice for each Action, but a CLI gives `format` no other meaning. Whichever
values of `format` it offers, a CLI selects the format of standard output by no other Flag,
so that a Caller never meets a second way of choosing it.

A refused `format` is never ignored: the CLI exits with 2, a refusal, so no Resource is
changed. Where the CLI refuses a conforming command line without having found an Action,
because there is none, as where the Path names no Resource, or because it refuses before it
looks for one, `format` is not refused, and the CLI exits with the status the Specification
gives, such as 3, whatever `format` is.

One rule holds for a Caller: standard output is either empty or exactly what it asked for,
the Format `format` names, or the Default Format where `format` is not given. A `format`
that is given never falls back to the Default Format. So on a refused `format` standard
output is empty; where the CLI refuses a conforming command line without having found an
Action, it is empty or in the Format the value of `format` names, a reserved value and a
value of the CLI's own alike, or in `text` where `format` is not given; and where a CLI
refuses a command line that does not conform, it is empty, since there is no Parse in which
to find `format`. One the CLI accepts, such as `--help`, is outside `RESERVED-FLAGS.md`.
The exit status does not say why a command line was refused, so a Caller could not trust
standard output on any refusal if some refusals wrote it in another Format than the one
asked for. What went wrong goes to standard error, in a form URCL does not define. The rules
are stated once, in the Specification, section 4.2, and which command lines have a Resolved
Format in `RESERVED-FLAGS.md`, section 3.3 (urcl-ezr).

A value of `format` means one Format across the CLI, a CLI gateway included: which Formats
an Action offers can differ from Action to Action, but the same value never means two
things. One name with two meanings would confuse a Caller, and a refusal given before an
Action is found can then be written in that Format (urcl-ezr).

`text` is reserved beside `json`, `yaml`, `toon`, `jsonl` and `csv` for text meant for a
person to read. URCL defines no form for it, so a Caller cannot parse it. Where `format` is
not given, the CLI acts exactly as if `--format=text` were given, which makes `text` the
Default Format of `RESERVED-FLAGS.md`, section 3.1: one Format for the whole of URCL and
every Action, whether an Action is found or not. A CLI SHOULD offer `text` on every Action;
an Action with no text output MAY offer values of `format` without `text`, and `format` is
then required there, since leaving it out asks for `text`, which that Action refuses with
exit status 2 like any value it does not offer. With one rule for every Action, a Caller
needs no Schema to know what Format it gets without `format`, and the Default Format is
stated once, in `RESERVED-FLAGS.md`, section 3.1, so a later version of the Specification
can change it in one place (urcl-ezr).

`format` chooses only how the output is serialised, not what it holds. The SHOULDs that
follow rest on that convention. Under every Format a CLI offers for an Action, `text`
included, it SHOULD write the same fields and values; where a Format cannot hold an Action's
data, the CLI SHOULD offer a different Action, or another Flag that chooses the fields,
rather than a cut-down view under that Format. Such a Flag changes the data alike under every
Format (urcl-ezr). A Caller picks a Format for the parser it has, not for the data it wants,
so the data should not depend on that choice; a different set of fields is a different
request, which another Flag states.

URCL defines no document for a non-zero status beyond one SHOULD, on exit status 6: where
the Resolved Format can hold named fields, output gives `retry-after`, a duration in the
form RFC 3339, Appendix A gives, which JSON Schema's `duration` format also cites
(`SPEC.md`, section 4.2). That appendix calls itself informational, so URCL names it as the
source of the form and not as a normative rule. Under `text` the SHOULD is to say how long
to wait, in no form URCL defines. Neither OpenAPI nor HTTP requires an error body to be an
object, and RFC 9457's problem details are opt-in, so URCL defines no error document.

An Action carried out only in part gets no exit status of its own; it exits with 1 or with
one of 64 to 125. HTTP's 207 is useful only with the multistatus body WebDAV defines
(RFC 4918), and what a part is differs by Action.

The exit statuses are split by whether a Resource was changed, not by whose fault the
outcome was. 2 to 6 are refusals: the CLI is sure no Resource was changed. 1 and 64 to 125
are failures and promise nothing about it. What a Caller has to decide next, such as whether
it is safe to try again, depends on whether something changed. Fault, in the manner of
HTTP's 4xx and 5xx, does not tell it that.

3 may stand in for 4 or 5. A CLI that answers 3 for a Path that names no Resource and 5 for
one it may not act on lets a Caller find which Ids exist by trying them. The Specification
makes this a MAY, as HTTP allows 404 for 403, because whether existence is secret depends on
the CLI.

New Reserved Flags, reserved values and exit statuses come only with a new version of the
Specification, and no namespace is set aside for them. The Specification has no version of
its own yet (urcl-ypp).

A CLI gateway is a CLI ([ADR 0003](0003-authorization-is-a-layer-built-on-urcl.md)). One
that passes on a status from 2 to 6 vouches that no Resource was changed, so it relies on
the CLI behind it to conform; in front of a CLI it does not trust to, it maps the statuses
itself or exits with 1.

## Considered options

- **`--json`.** The name many CLIs already use. Rejected because each further format would
  need a Flag of its own, and a CLI could not offer a format URCL does not name.
- **`--accept`, after HTTP's `Accept` header.** Rejected because it names media types and a
  preference order, which a command line does not need, and `format` reads plainly.
- **Make offering `--format=json`, or any Format a program can parse, a MUST.** Rejected:
  some Actions, such as `help`, have only text to give, and no CLI has been built against
  URCL yet to show that a MUST is needed (urcl-dxf).
- **The `sysexits.h` numbers, such as 64 for a usage error.** Rejected because argparse,
  click, clap and Go's flag package already exit 2 on a bad Flag, and the small numbers are
  the ones such CLIs already use. 64 to 125 stay with the CLI, so a CLI that uses
  `sysexits.h` keeps those numbers as failures of its own.
- **Statuses from 126 up.** Rejected because shells give 126 and 127 their own meanings
  (not executable, not found) and report a signal as 128 plus its number, so a Caller cannot
  tell such a status from one the CLI chose.
- **Widen 6 to "refused for now, may be carried out later".** Rejected: rate limiting is the
  case at hand, and a wider meaning can come with a later version.
- **A catch-all status for any other refusal.** Not added; one can be added when a use
  arises.
- **A value of `format` that selects fields, such as `--format=summary`.** Rejected: the
  Format a Caller can parse would then decide which data it gets, and the output of two
  Formats of one Action would be different data. Another Flag selects the fields.
- **Output without `format` in a Format with no name, which no Caller can ask for by
  name.** Rejected for the reserved value `text`: a Caller could not ask for the text by
  name (urcl-ezr).
- **`text` without `format` even on an Action that does not offer it.** Rejected: the
  Caller would get output in a Format it cannot ask for; `format` is required there instead
  (urcl-ezr).
- **A Format of each Action's own where `format` is not given**, stated by the Schema, or by
  the first of the values the Action offers. Withdrawn on 2026-12-14: a Caller then needed
  the Schema to know what Format it gets without `format` (urcl-ezr).
- **A URCL-defined error document, such as RFC 9457 problem details.** Not added; the exit
  status 6 SHOULD covers the case at hand.
- **An exit status for a partly carried out Action, after HTTP's 207.** Rejected for the
  reason above: the multistatus body it needs is not URCL's, and what a part is differs by
  Action.

## Consequences

- The exit statuses are an implementation duty, not a description of what CLIs already do.
  Python's argparse and click, Rust's clap and Go's flag package exit 2 on a bad Flag, but
  Go's cobra and Node's commander exit 1 unless the author changes them, so an author has to
  tell refused from failed throughout the CLI.
- A CLI's own value of `format` may collide with a value a later version reserves; the
  version bump is where that is handled. `text` is such a value, reserved in the draft: a
  CLI that offers a `text` of its own with another meaning does not conform.
- A Caller that gets 1, a status from 64 to 125, or no status at all knows nothing about
  whether a Resource was changed.
- How a Schema describes output is settled by [ADR 0002 of `open-urcl`][open-urcl-adr-0002].
  Streams of values are settled by
  [ADR 0011](0011-jsonl-is-the-stream-format-under-the-same-rules.md).

## Amendments

- 2026-12-10: the decision first required nothing on standard output where `format` is
  refused, and where a CLI refuses a command line that does not conform (a rule narrowed to
  refusals so as not to forbid `--help` and the other forms a CLI MAY accept under the
  Specification, section 4, item 5). Both requirements were dropped: a CLI should be able to
  tell the Caller what went wrong and the next step, and the Specification's entry for exit
  status 2 asked nothing of standard output. The refusal with exit status 2 stays. The
  amendment of 2026-12-12 below on text for a person as what the Default Format should be
  later asked, as a SHOULD, for text meant for a person on standard output where `format` is
  refused and where a command line that does not conform is refused (urcl-ezr).
- 2026-12-10, revised 2026-12-11, its SHOULD withdrawn 2026-12-13: `toon` is reserved
  beside `json` and `yaml`, as a TOON document of version 4.4 of the TOON specification
  carrying the same value `json` would. It is a compact Format for a Caller that is a
  language model, which pays per token. The Specification has no released version, so the
  reservation comes as a change to its draft. One rule still covers the three reserved
  values: standard output is empty or exactly one document. Under `json` and `yaml` empty
  standard output is no document, but TOON writes the empty object at the root as an empty
  document, so under `toon` empty standard output was taken to be ambiguous. Where the CLI's
  Schema gave a Shape for that Action, value of `format` and exit status, it was the empty
  object; elsewhere a CLI that offered `toon` SHOULD have said which it was. A Schema could
  say only that it was the empty object, by a Shape, so that it was no document was to be
  said in the CLI's documentation. So a CLI could give the empty object as a result under
  `toon`, and URCL still gave it no TOON spelling of its own. The revision of 2026-12-11
  replaced a first rule that empty standard output under `toon` is never the empty object
  (urcl-ezr). The amendment of 2026-12-12 below on exit status 0 kept the
  empty-or-one-document rule and the `toon` ambiguity with its SHOULD for exit statuses
  other than 0 only.
- 2026-12-11, withdrawn 2026-12-12: an amendment had a CLI that writes standard output on a
  refused `format` write it in the format asked for, as a SHOULD, wherever that format was
  defined: `format` given once, with a reserved value or a value of the CLI's own that the
  CLI gives a format on some Action, whether or not the Action offers it. It is dropped:
  where `format` was refused, the CLI does not know what format to write in. A Caller can
  parse what a refusal writes only where `format` was accepted (urcl-ezr).
- 2026-12-12: the SHOULD that output on exit status 6 hold `retry-after` moved from
  `RESERVED-FLAGS.md`, section 3.3 to the entry for exit status 6 in the Specification,
  section 4, unchanged, since it is about that exit status rather than about `format`
  (urcl-ezr).
- 2026-12-12: text for a person became what the Default Format SHOULD be. Without `format`,
  standard output SHOULD be text meant for a person, holding the same data as the output
  under a Format, every field and every value. Where `format` is refused, what a CLI writes
  to standard output SHOULD be that text, as without `format`, for each of the four refused
  cases alike, and writing nothing stays allowed. A command line that does not conform falls
  under the same SHOULD. This fallback replaced both the SHOULD of 2026-12-11 to write in the
  format asked for and the wording that followed it, which left standard output on a refused
  `format`, and on the refusal of a command line that does not conform, unconstrained. The
  same-data SHOULD between Formats lost its qualifier "as far as that Format can hold them":
  where a Format cannot hold an Action's data, the CLI SHOULD offer a different Action or
  another Flag that chooses the fields (urcl-ezr).
- 2026-12-12, its `toon` SHOULD withdrawn 2026-12-13: on exit status 0, a `format` of
  `json`, `yaml` or `toon` that is not refused always yields a document: standard output
  MUST be exactly one document in that format, never empty as no document. A Caller that
  asked for a Format it can parse should find a result there on success; output that may be
  absent belongs to the other exit statuses. An Action with nothing to report still writes
  one document, and which one, such as null, the empty object or the Member it acted on, is
  the CLI's choice, which a Shape for exit status 0 can describe. On any other exit status
  the rule stays a MUST that standard output is empty or exactly one document in that
  format. Under `toon`, empty standard output on exit status 0 is therefore the empty
  object, with or without a Shape, and the ambiguity and its SHOULD remained only for other
  exit statuses. A value of the CLI's own is unchanged: the CLI says what standard output
  holds, on exit status 0 too (urcl-ezr).
- 2026-12-12: the term Resolved Format names the representation a CLI writes standard
  output in for one command line: the Format given, where `format` is given and accepted,
  and otherwise the Default Format, in which standard output SHOULD be text meant for a
  person.
  The rules on standard output are stated once over it: on exit status 0 standard output
  MUST be in the Resolved Format, and on any other it MUST be empty or in the Resolved
  Format, where being in a reserved value means being what `RESERVED-FLAGS.md`, section 3.1
  defines it to be. This replaced wording per group of Formats and the "falls back" of a
  refused `format`. A command line that does not conform and that a CLI accepts, such as
  `--help`, was given the Default Format as its Resolved Format too, but no rule of
  `RESERVED-FLAGS.md` on standard output bound it, as none did before; the rule for a command
  line that does not conform stays narrowed to its refusal. No rule and no requirement
  strength changed (urcl-ezr).
- 2026-12-12: what standard output in the Default Format should be is stated once, in
  `RESERVED-FLAGS.md`, section 3.3. The sentences that restated it refer instead to the
  SHOULDs of section 3.3 for the Default Format: in `RESERVED-FLAGS.md`, sections 3.1 and
  3.2, the bullet of section 3.3 on the Resolved Format and its closing paragraph on a
  command line that does not conform; in `SCHEMA.md`, section 3.8; in the `GLOSSARY.md`
  entry Resolved Format; in this decision; and in the decision of ADR 0005. No rule and no
  requirement strength changed (urcl-ezr).
- 2026-12-13: the default became the Default Format, and it is a Format: the term Format
  was widened to any representation of what a CLI writes to standard output, a value of
  `format` naming one and the Default Format being the one with no name. It is still no
  value of `format`, so it cannot be asked for with `--format=`, and a Schema, whose
  `output` was keyed by values of `format`, then described none of it. Every sentence saying
  the default is not a Format went; where one was needed, it now says that URCL defines no
  form for the Default Format, so any standard output, empty included, is in it and a
  Caller cannot parse it. The paragraph of `RESERVED-FLAGS.md`, section 3.3 that defined
  being in the Resolved Format case by case was removed, with its `csv` example: the two
  rules on exit status 0 and the other exit statuses stand on their own, and whether empty
  standard output is in a Format is for that Format to say. The `toon` note on empty
  standard output, and its SHOULD that a CLI offering `toon` say whether empty output on an
  exit status other than 0 is no document or the empty object, were removed, with the
  matching passages of `SCHEMA.md`, as implied by the rules and the TOON specification:
  under `toon`, empty standard output is the TOON document of the empty object. This
  withdraws that SHOULD from the amendments of 2026-12-10 and 2026-12-12 above. No other
  rule and no other requirement strength changed (urcl-ezr).
- 2026-12-13: `RESERVED-FLAGS.md`, section 3.3 speaks plainly of a conforming command line
  and a command line that does not conform. It says once that the rules after the Resolved
  Format's definition are for a conforming command line, in place of a clause on which
  command lines its rules reach. Its last paragraph says that a command line that does not
  conform has no Parse; where the CLI refuses it, its Resolved Format is the Default Format
  and the SHOULDs of section 3.3 for the Default Format hold for what the CLI writes, as
  before; where the CLI accepts it, such as `--help`, it is outside that document, rather
  than having the Default Format as its Resolved Format, since that document binds only the
  refusal of such a command line so as to constrain none of the forms a CLI may accept. The
  decision text above and the `GLOSSARY.md` entries Default Format and Resolved Format are
  reworded to match. No rule and no requirement strength changed (urcl-ezr).
- 2026-12-13: a Schema gives a Shape per exit status, not per value of `format`, and lists
  the values of `format` an Action offers in `formats`, as
  [ADR 0005](0005-a-schema-describes-output-per-exit-status.md) recorded. The amendments
  above that speak of a Shape for a value of `format`, or of `output` keyed by values of
  `format`, describe the earlier form. For the Default Format a Schema now describes the
  data, though still not the form; `RESERVED-FLAGS.md`, section 3.3 says so. No rule and no
  requirement strength of this decision changed (urcl-ezr).
- 2026-12-13: `text` is reserved as a fourth value of `format`, text meant for a person to
  read, with no form URCL defines, offered per Action like any other value; `--format=text`
  on an Action that does not offer it is refused like any value it does not offer. The
  Default Format is per Action: for an Action that offers `format`, one of the values it
  offers, by the CLI's choice; `text` for an Action that offers no value of `format`, and
  where no Action is found, as on the refusal of a command line that does not conform. A
  Schema that lists `format` without a `default` gives the first of its `values` as the
  Default Format. A refused `format` resolves to the Action's Default Format. Every sentence
  saying the Default Format has no name or cannot be asked for went, and the SHOULDs that
  standard output in the Default Format be text for a person holding the same data folded
  into the definition of `text` and the same-data SHOULD of `RESERVED-FLAGS.md`, section
  3.1, which now names `text`. A Schema states an Action's Default Format as the `default`
  of its `format` Flag, as [ADR 0005](0005-a-schema-describes-output-per-exit-status.md)
  recorded. The amendments above that speak of the Default Format as the Format with no
  name, or of `formats`, describe the earlier form (urcl-ezr).
- 2026-12-13: where no Action is found on a conforming command line, the Resolved Format was
  `text` whatever `format` was. A `format` given once with a reserved value that at least one
  Action of the CLI offers now SHOULD be the Format of standard output there, as the decision
  above gives, and where the CLI writes in it, it is the Resolved Format. The Default Format
  there stays `text`, the exit status is unchanged, a command line that does not conform
  still resolves to `text`, and the two rules of `RESERVED-FLAGS.md`, section 3.3 on exit
  status 0 and the other exit statuses now reach this case unchanged. This brings back, for
  reserved values where no Action is found, the SHOULD of 2026-12-11 to write in the format
  asked for, withdrawn on 2026-12-12 because a CLI that refuses `format` does not know what
  format to write in; here `format` is not what is refused, and `RESERVED-FLAGS.md`,
  section 3.2 now says `format` is judged only once an Action is found. A refused `format`
  resolves to the Action's Default Format, and that section no longer has its own SHOULD
  that what a CLI writes there be in it, since the MUST of section 3.3 for a non-zero exit
  status already holds it there (urcl-ezr).
- 2026-12-14: the per-Action Default Format was withdrawn, with the `default` on a Schema's
  `format` Flag node and the rule that its first value is the Default Format. One rule now
  holds for every Action: where `format` is not given or is refused, standard output is in
  the Default Format, kept as one Format for the whole of URCL, `text`, stated once in
  `RESERVED-FLAGS.md`, section 3.3. A CLI SHOULD offer `text` on every Action; an Action
  with no text output MAY offer values of `format` without it, and `format` not given there
  is refused with exit status 2, a fifth refused case in `RESERVED-FLAGS.md`, section 3.2.
  No value of `format` names the Default Format. The reason: a Caller then needs no Schema
  to know what Format it gets without `format`. The rule where no Action is found and the
  two rules of section 3.3 on exit statuses are unchanged. The amendments above that speak
  of an Action's Default Format describe the earlier form (urcl-ezr).
- 2026-12-14: standard output is either empty or exactly what the Caller asked for, the
  Format `format` names or the Default Format where `format` is not given, and a `format`
  that is given never falls back to the Default Format. On a refused `format` standard
  output MUST be empty; this restores the requirement the 2026-12-10 amendment dropped, and
  withdraws the 2026-12-12 rule, kept since as "a CLI may, but need not, write standard
  output on a refusal of `format`", that let a CLI write what went wrong there in the
  Default Format. The exit status does not say why a command line was refused, so a Caller
  could not otherwise trust standard output on any refusal. Where no
  Action is found and `format` is given, standard output MUST be empty or in the Format the
  value names, a reserved value and a value of the CLI's own alike: the 2026-12-13 SHOULD
  limited to reserved values that at least one Action offers, and `text` in every other such
  case, were withdrawn. A refused command line that does not conform has empty standard
  output, not `text`. `RESERVED-FLAGS.md`, section 3.3 lists the cases, a command line with
  no Resolved Format has empty standard output, and section 3.2 no longer says `format` is
  judged only once an Action is found. A value of the CLI's own MUST name the same Format on
  every Action that offers it (section 3.1 there). What went wrong goes to standard error.
  The Default Format, `default` in a Schema's `statuses`, the SHOULD of one Shape per exit
  status for refusals given before an Action is found, and the two rules of section 3.3 on
  exit statuses are unchanged; `urcl-schema` stays `"0.1"` and no exit status is added. The
  amendments above that have a refused `format` or a refusal resolve to the Default Format
  or `text` describe earlier forms (urcl-ezr).
- 2026-12-14: leaving `format` out is now exactly the same as `--format=text`, stated once in
  `RESERVED-FLAGS.md`, section 3.1, the one place that says the Default Format is `text`. An
  Action for which the CLI chooses no value of `format` offers `text` alone, so
  `--format=text` is accepted there; the rule that such an Action offers no value and refuses
  every one, `--format=text` included, was withdrawn. Section 3.2 is back to four refused
  cases: leaving `format` out on an Action that does not offer `text` falls under the first,
  a value the Action does not offer, and the fifth refused case of the amendment above that
  withdrew the per-Action Default Format went. Section 3.3 has no case of its own for
  `format` not given; such a command line falls under the case of the `format` given, read as
  `text`, so bare use of an Action that does not offer `text` has empty standard output,
  where before it was in the Default Format. `SCHEMA.md` reads an Action node that lists no
  `format` as offering `text` alone, as
  [ADR 0002 of `open-urcl`][open-urcl-adr-0002] records. The rules of section
  3.3 on standard output are unchanged; `urcl-schema` stays `"0.1"` and no exit status is
  added. The amendments above that speak of an Action that offers no value of `format`, or
  of a fifth refused case, describe earlier forms (urcl-ezr).
- 2026-12-14: the wording of an Action for which the CLI chooses no value of `format` went:
  every Action offers at least one value of `format`, and which ones is the CLI's choice for
  each Action (`RESERVED-FLAGS.md`, section 3.1). Reading an Action node that lists no
  `format` Flag as offering `text` alone is now the Schema's own, stated only in `SCHEMA.md`,
  section 3.5. No rule changed; the amendment above that speaks of an Action for which the
  CLI chooses no value of `format` uses the earlier wording (urcl-ezr).
- 2026-12-15: where no Action is found on a conforming command line, the Format asked for
  is the Resolved Format wherever the CLI can write it; the condition that the CLI offer
  that Format on at least one Action was dropped from `RESERVED-FLAGS.md`, section 3.3,
  case 2. A CLI, such as one a framework generates, may be able to write `json` for its own
  refusals although no Action offers `json`, and may then do so; the Caller still gets
  exactly what it asked for or nothing. Whether the CLI can write a Format there is the
  CLI's own matter, and a CLI that cannot writes nothing. The decision text above is
  unchanged, since it never carried that condition and `RESERVED-FLAGS.md` now matches it;
  the exit status is unchanged (urcl-ezr).
- 2026-12-15: "no Action is found" read as "no such Action exists", which left unclear a
  CLI gateway that refuses, as with a rate limit (exit status 6), before it looks the Action
  up. `RESERVED-FLAGS.md`, section 3.3 now words its cases by what the CLI has done: case 1
  is where the CLI finds an Action that offers the Format asked for, and case 2 is where the
  CLI refuses a conforming command line without having found an Action, because there is
  none or because it refuses before it looks for one, and can write the Format asked for.
  Such a refusal falls under case 2 whether or not an Action exists, so where `format`
  names a Format the Action does not offer and the CLI refuses for another reason before
  finding the Action and can write that Format, the refusal may be in that Format. The
  second and third bullets of the situations with no Resolved Format, the paragraph of
  section 3.2 on a refusal without an Action, whose exit status is still the Specification's
  for that refusal and never 2 on account of `format`, and the decision text above use the
  same wording. No other rule and no requirement strength changed (urcl-ezr).
- 2026-12-28: the SHOULD on exit status 6 now reaches `text`. Where a CLI writes standard
  output and knows how long the Caller has to wait, the `retry-after` rule for a Resolved
  Format that can hold named fields is unchanged, and under `text` the output SHOULD say how
  long to wait, in a form URCL does not define, since `text` has no form a Caller can parse
  and the Caller may be a person using the CLI. Before, the exit 6 SHOULD did not itself
  apply under `text`, though the same-data SHOULD of `RESERVED-FLAGS.md`, section 3.1
  already carried the wait into `text` where another offered Format held it. The entry for
  exit status 6 in `SPEC.md`, section 4 says so; the amendment of 2026-12-12 above on where
  that SHOULD lives speaks of the field alone. No exit status is added and `urcl-schema`
  stays `"0.1"` (urcl-kdf).
- 2026-12-28: `RESERVED-FLAGS.md` no longer refers to the Schema. Its pointer to
  `SCHEMA.md` went, and the clause that a Shape for exit status 0 can describe the
  document an Action with nothing to report writes went from `RESERVED-FLAGS.md`, section
  3.3. Under `json`, `yaml` or `toon`, `SCHEMA.md`, section 3.8 now states that a Shape for
  exit status 0 covers that document. This lets a reader take the Reserved Flags apart
  from the Schema format (urcl-ad1). The Specification, section 4, still ties exit statuses
  2 and 3 to that format, and `RESERVED-FLAGS.md` still defers to it for exit status 6, so
  the independence is from the Schema format alone. The change is design item 45
  (urcl-ezr), and this entry records it in the ADR history (urcl-7dh). No rule and no
  requirement strength changed.
- 2026-12-28: a command line that does not conform is never accepted by a conforming CLI, so
  the statement of the decision that one a CLI accepts, such as `--help`, is outside
  `RESERVED-FLAGS.md` no longer holds, and nor does the 2026-12-10 reference to forms a CLI
  MAY accept under the Specification, section 4, item 5. The amendments of 2026-12-12 and
  2026-12-13 that speak of such an accepted command line describe the earlier form
  (urcl-1gj). See
  [ADR 0006](0006-a-conforming-cli-accepts-only-conforming-command-lines.md).
- 2026-12-28: a CLI MAY refuse a conforming command line with 4, 5 or 6 before it knows
  whether the Path names a Resource, as the Specification, section 4 now says; a command
  line that does not conform is still refused with 2. The rule that the Path is judged first
  then orders 3 against 2 only, and the rule for a CLI that hides a Resource with 3 is
  unchanged: a refusal that would give a hidden Resource away is not an early one. The
  decision that 3 may stand in for 4 or 5 stands. No exit status is added (urcl-qf7). See
  [ADR 0007](0007-urcl-authorization-is-duties-for-any-cli-that-decides.md).
- 2026-12-28: the Specification, section 4 no longer ties exit statuses 2 and 3 to the
  Schema format, so the sentence of the 2026-12-28 amendment above that it still does no
  longer holds (urcl-ad1). See [ADR 0008](0008-a-schema-can-be-in-any-format.md).
- 2026-12-28: where more than one of 2 to 6 applies to a conforming command line, the
  Specification no longer says which the CLI exits with. This withdraws the rule that the
  Path is judged first, which the amendment above left ordering 3 against 2. A CLI can find
  an Action without knowing whether the Path names a Resource, so it can refuse `format`
  with 2 where the Path names none; the decision text above gives such a Path as a case
  where no Action is found, which now holds only where the CLI has found none. A refused
  `format` can also get another status where another refusal applies too. A CLI that hides a
  Resource answers as if it did not exist, not always with 3 (urcl-ad1). See [ADR
  0009](0009-no-order-among-refusals-of-a-conforming-command-line.md).
- 2026-12-29: `SCHEMA.md` and `urcl-schema`, which the amendments above name, are now
  `OPENURCL.md` and `openurcl`. No rule changed (urcl-ku0). See
  [ADR 0001 of `open-urcl`][open-urcl-adr-0001].
- 2026-12-29: how a CLI answers is stated in one place, the Specification, section 4.2: the
  exit statuses, what standard output holds and what goes to standard error. The rules on
  standard output moved there from `RESERVED-FLAGS.md`, section 3.3, which keeps what the
  Resolved Format of a command line is. They bind every CLI and are not about one Flag. No
  rule changed (urcl-bql).
- 2026-12-31: `jsonl` is reserved for an Action that writes its results as they come, under
  the same rules on standard output as every other Format. Streams were the reason above
  for not making `json` a MUST. Offering it stays optional for the reasons now given there
  (urcl-dxf). See [ADR 0011](0011-jsonl-is-the-stream-format-under-the-same-rules.md).
- 2026-12-31: `csv` is reserved, for handing rows to programs that read tables, under the
  same rules on standard output as every other Format. It is the first reserved Format a
  program can parse that does not carry the types of its values (urcl-7pr). See
  [ADR 0012](0012-csv-is-reserved-with-untyped-cells-and-a-header.md).
- 2027-01-01: OpenURCL moved to the `open-urcl` repo, and ADR 0005 became a stub pointing
  to [its ADR 0002][open-urcl-adr-0002]. `OPENURCL.md`, which the amendments above name, is
  in that repo. The URCL rules that only ADR 0005 gave reasons for are now stated in the
  decision text above, with their considered options: the reason `format` chooses only the
  serialisation, the exit status 6 SHOULD and its source in RFC 3339, Appendix A, no error
  document (RFC 9457), no exit status for an Action carried out in part (HTTP's 207), and
  the rejected forms of the Default Format. The 2026-12-14 amendment and the consequence
  above that cited ADR 0005 for a Schema matter now cite open-urcl's ADR 0002, and those
  that cited ADR 0010 its ADR 0001. The two 2026-12-13 amendments on earlier forms cite
  the local ADR 0005 stub, which names the commit that holds them. No rule changed
  (urcl-4ob).

[open-urcl-adr-0001]: https://github.com/mice-labs/open-urcl/blob/main/docs/adr/0001-the-schema-format-here-is-openurcl-not-opencli.md
[open-urcl-adr-0002]: https://github.com/mice-labs/open-urcl/blob/main/docs/adr/0002-a-schema-describes-output-per-exit-status.md
