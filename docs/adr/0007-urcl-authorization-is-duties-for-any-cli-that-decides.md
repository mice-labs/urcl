---
status: accepted
---

# URCL Authorization binds any CLI that makes Decisions, and only by duty

[ADR 0003](0003-authorization-is-a-layer-built-on-urcl.md) took authorization out of the
Specification and left the layer to be written (urcl-qf7). `AUTHORIZATION.md` is that layer,
in the way HTTP has it: the Specification, with exit statuses 4 and 5, is HTTP with 401 and
403; URCL Authorization is HTTP's authentication framework, common to every scheme; an
authorization standard such as Bearer or OAuth is an extension built on it.

- **Duties only.** The document defines no form for a Policy, no way to present or verify an
  identity and no interface to a policy engine. Extensions define those.
- **Any CLI that makes Decisions.** It binds a CLI gateway or not, since a CLI gateway is a
  CLI (ADR 0003). A CLI conforms to URCL Authorization when it meets every MUST in the
  document. That is separate from conforming to URCL: the Specification places no
  requirement through the new document, and a CLI may ignore it.
- **The CLI's choice.** Which Resources need authorization, and how it enforces that. No
  rule says that every command line needs a Decision, or what a CLI does when it has no
  Principal, no matching rule or no reachable policy engine.
- **Three MUSTs**, each only for a command line the CLI makes a Decision on: the CLI does
  not attribute the command line to a Principal only because the command line names one;
  the Decision is about the command line as the Caller gave it, not one the CLI rewrote; and
  nothing else the Caller chose, such as the environment, the working directory or
  configuration, changes which Resource is acted on or what is done to it, unless the
  Decision took it into account. For a CLI that conforms to URCL, containment of what runs
  within the Resource the given Path names, except a Resource whose Id a Flag value gives,
  already follows from the Specification, section 4, items 1 and 2, so it is pointed to and
  not restated; the two conformances are separate, so a CLI that does not conform to URCL
  has no such guarantee from that source.
- **Extensions** are defined in documents of their own, and the three MUSTs still hold for
  a CLI that uses one. URCL keeps no list of extensions and sets aside no Flag names for
  them.
- **Security considerations** are advice with no MUSTs.
- **Refusing early.** The Specification, section 4 gains that a CLI MAY refuse a conforming
  command line with 4, 5 or 6 before it knows whether the Path names a Resource; a command
  line that does not conform is still refused with 2. The rule that the Path is judged
  first then orders 3 against 2 only. The rule that a CLI that hides a Resource exits with 3
  is unchanged. A CLI that identifies the Caller or counts command lines before it looks at
  the Path could not otherwise conform.
- **Terms.** Principal, Request, Decision and Policy stay in `GLOSSARY.md`. Principal and
  Decision are reworded from a CLI gateway to any CLI, Request says that a Decision may take
  more into account than it lists, Policy is as it was, and URCL Authorization and Extension
  join them. There is no term for a CLI that makes Decisions, and none for a proxy. The
  sentence that a CLI that enforces a Decision is what authorization standards call a Policy
  Enforcement Point moved from the CLI gateway entry to `AUTHORIZATION.md`.

## Considered options

- **Bind only a CLI gateway.** The old text did. Rejected because any CLI can make
  Decisions, and a rule that holds only for a CLI gateway leaves a CLI that decides for
  itself without one.
- **Require a Decision for every command line.** Rejected because whether a Resource needs
  authorization is the CLI's choice, as it is for a resource server under OAuth, and a CLI
  that serves public Resources would have to decide on each.
- **The three rules as advice only.** Rejected because an extension, and anyone relying on
  a Decision, needs to know that the Decision is about the command line the Caller gave and
  that nothing else the Caller chose steers it, and advice cannot be conformed to.
- **No document at all.** Rejected because the three rules would then be written nowhere,
  after the Specification dropped them (ADR 0003), and each extension would restate them.
- **A reserved way to present identity.** A reserved Flag or environment variable for a
  credential. Rejected because it would reserve names for extensions to share before any
  exists, and the duty not to trust a Principal the command line names holds without it.

## Consequences

- Both Schema rules of the earlier authorization text are not brought back: what a CLI
  bases a Decision on is its own choice, and `OPENURCL.md` already says that a Schema that
  does not conform describes nothing. Nor is the rule that the whole Request is available
  to the Decision. The earlier rules to parse by the Specification and to refuse what does
  not conform are covered by the Specification, section 4.
- ADR 0003 stays accepted, since authorization is still a layer apart from the
  Specification. It has a dated amendment pointing here.
- ADR 0004 has a dated amendment for the early refusal.
- `RESERVED-FLAGS.md` and `SCHEMA.md`, now `OPENURCL.md`, are unchanged, and the
  Specification stays a draft with no version bump (urcl-ypp).

## Amendments

- 2026-12-28: the permission to refuse early with 4, 5 or 6 became part of a wider rule: the
  Specification sets no order among 2 to 6 for a conforming command line. The statements
  above that the Path is judged first, ordering 3 against 2, and that a CLI that hides a
  Resource always exits with 3 no longer hold; such a CLI answers as if the Resource did not
  exist (urcl-ad1). See [ADR
  0009](0009-no-order-among-refusals-of-a-conforming-command-line.md).
- 2027-01-01: `OPENURCL.md`, which the consequences above name, is now in the `open-urcl`
  repo: [`OPENURCL.md`][open-urcl-spec] (urcl-4ob).
- 2027-01-02: a Request now holds everything a CLI uses to answer a URCL, including standard
  input, environment variables and the working directory, so it no longer says that a Decision
  may take more into account than it lists. A Decision need not take all of it into account.
  The three MUSTs are unchanged. See [ADR 0013](0013-a-urcl-is-a-conforming-command-line.md).

[open-urcl-spec]: https://github.com/mice-labs/open-urcl/blob/main/OPENURCL.md
