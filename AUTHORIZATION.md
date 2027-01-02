# URCL Authorization

Status: draft. No CLI has been built against this document yet.

## 1. Introduction

URCL gives a command line one shape, so that a program that knows only
[`SPEC.md`](SPEC.md) can say which Resource a command line names and which Action it takes.
Deciding who may run a command line is one thing that makes possible. URCL Authorization is
an optional layer built on URCL that says what must hold for a Decision to be about the
right Caller and the right command line, as HTTP's authentication framework is common to
every scheme and a standard such as Bearer or OAuth is built on it. The Specification, with
exit statuses 4 and 5, is to this layer what HTTP with 401 and 403 is to that framework.

It leaves to the CLI which Resources need authorization and how it enforces it, as OAuth
leaves to a resource server what to protect. A CLI that enforces a Decision is what
authorization standards call a Policy Enforcement Point. A CLI gateway is a CLI, so this
document binds one that makes Decisions like any other CLI.

This document defines duties only. It defines no form for a Policy, no way to present or
verify an identity and no interface to a policy engine. An extension defines the rest
(section 4).

Capitalised terms are defined in [`GLOSSARY.md`](GLOSSARY.md).

## 2. Requirement words

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as described
in RFC 2119 and RFC 8174 when, and only when, they appear in capitals.

A CLI conforms to URCL Authorization when it meets every MUST in section 3. That is separate
from conforming to URCL: [`SPEC.md`](SPEC.md) places no requirement through this document,
and a CLI may ignore it.

## 3. The CLI that makes Decisions

Whether a Resource needs authorization, and how that is enforced, is for the CLI to say. No
rule here says that every command line needs a Decision, or what a CLI does when it has no
Principal, no matching rule or no reachable policy engine.

Each rule below holds only for a command line the CLI makes a Decision on.

1. **Who.** The CLI MUST NOT attribute the command line to a Principal only because the
   command line names one. A credential in a Flag value, the CLI's own or an extension's,
   is allowed where the CLI verifies it.
2. **What was asked.** The Decision MUST be about the command line as the Caller gave it,
   not one the CLI rewrote. For a CLI that conforms to URCL, that what then runs stays
   within the Resource the given Path names, except a Resource whose Id a Flag value gives
   (as `--to=bob` does), follows already from [`SPEC.md`](SPEC.md), section 4, items 1 and
   2. A CLI that does not conform to URCL has no such guarantee from that source, since the
   two conformances are separate (section 2).
3. **Nothing else steers it.** The CLI MUST NOT let anything else the Caller chose, such as
   an environment variable, the working directory or configuration, change which Resource
   is acted on or what is done to it, unless the Decision took it into account. The
   Arguments and standard input are exempt.

## 4. Extensions

An authorization standard built on this layer is an extension, defined in a document of its
own. The rules of section 3 still hold for a CLI that uses one. URCL keeps no list of
extensions and sets aside no Flag names for them: a CLI that adopts an extension offers its
Flags as its own.

## 5. Security considerations

This section is advice. It places no requirement on a CLI.

- A Decision counts for nothing where the Caller can reach the Resource by another route,
  such as the CLI's database file or its server. A deployment makes the CLI the only route,
  for instance by running what it reaches as an operating-system user the Caller is not.
- A CLI that cannot see inside the data, as a CLI gateway often cannot, has each Id only as
  written. Where the CLI behind it accepts two Ids for one Member, a Policy on one Id misses
  the other ([`SPEC.md`](SPEC.md), section 4, item 7 and its guidance against a second Id).
- Standard input is in the Request but not in the URCL. A Decision made from the Principal
  and the URCL alone can limit whom a message goes to when the recipients are given in Flag
  values, but not what the body read from standard input says.
- A CLI gateway's Decision relies on containment being kept by the CLI behind it, where the
  gateway does not keep it itself ([`SPEC.md`](SPEC.md), section 6.3).
- A credential in a Flag value can show up in process listings and shell history.
