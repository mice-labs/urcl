# URCL

A convention that gives a command line one shape, so that a program that knows only the
Specification can say which Resource a command line names and which Action it takes,
whatever the CLI. Deciding who may run a command line is one thing this makes possible, and
is for a layer built on URCL to define, not the Specification; what must hold for such a
decision is URCL Authorization.

## Language

**URCL**:
Uniform Resource Command Line: an open convention for how a command line names a Resource
and the Action taken on it. It is not a program, and it is not a form for a Policy. With an
article, "a URCL" is one instance, defined under [The command line](#the-command-line).
_Avoid_: RACLI, RACL, OCLI, Open CLI, Restline, standard, protocol

**Specification**:
The document that defines URCL, `SPEC.md`.
_Avoid_: standard, RFC

**Conforming**:
Of a command line: matching the Specification's grammar, which makes it a URCL. Of a
CLI or a CLI gateway: meeting every MUST the Specification places on it. Of a CLI to URCL
Authorization: meeting every MUST `AUTHORIZATION.md` places on it, which is separate from
conforming to URCL.
_Avoid_: compliant, valid, URCL-shaped

### The command line

**CLI**:
A program that is given a command line and runs it or refuses it.
_Avoid_: tool, command, binary, app

**Refuse**:
Of a CLI or a CLI gateway: to decline a command line without changing any Resource.
_Avoid_: reject, deny, block

**Failed**:
Of a command line a CLI ran: ended with exit status 1, or with one of 64 to 125. A Caller
also treats a status of 126 to 255, or no exit status at all, as 1. Unlike a refused command
line, a failed one promises nothing about whether a Resource changed.
_Avoid_: error, crash

**Command line**:
A program and its Arguments, such as `snailbox inbox bob message list` or `snailbox --help`.
It need not conform; one that does is a URCL.
_Avoid_: command, argv, invocation

**Arguments**:
The tokens of a command line after the one that names the program, such as
`inbox bob message list`. Any tokens will do: the word does not say that they conform.
_Avoid_: argv, args, parameters, command line (for these tokens alone)

**A URCL**:
A conforming command line: a program, a Path, an Action and Flags, such as
`snailbox inbox bob message list`. It holds the Action, which a URI does not; the counterpart
of a URI is a Full Path.
_Avoid_: invocation, call

**Full Path**:
The program and the Path of a URCL, such as `snailbox inbox bob message`. It names a Resource
with the CLI it belongs to. With an empty Path it is the program alone, and names the CLI
itself. Two Full Paths can name one Resource.
_Avoid_: target, URL, absolute path

**Resource**:
A thing an Action can be taken on: a whole Collection or one Member of a Collection.
_Avoid_: object, entity, target

**Collection**:
A set of Resources, such as `inbox` or `message`. A Segment names it, except for the
outermost Collection, which is the CLI itself. A Collection can sit inside a Member of
another Collection, or inside another Collection.
_Avoid_: noun, resource type, group, subcommand

**Member**:
One Resource in a Collection, picked out by an Id.
_Avoid_: item, element, instance, entry

**Id**:
Text that picks one Member out of a Collection, such as `bob` in `inbox bob` or in
`--to=bob`.
_Avoid_: name, key, slug

**Segment**:
One token of a Path: a Collection or an Id.
_Avoid_: component, part, positional

**Path**:
The Segments of a command line, which together name a Resource of the CLI the command line
is given to. An empty Path names the CLI itself.
_Avoid_: route, URL, resource name, arguments

**Action**:
The word in a command line that says what is done to the Resource its Path names, such as
`list`, `show` or `reply`.
_Avoid_: verb, method, operation, subcommand

**Flag**:
A token after the Action that carries what a command line says beyond its Path and Action.
_Avoid_: option, switch, argument, parameter

**Reserved Flag**:
A Flag whose name URCL gives one meaning for every CLI, such as `format`. A CLI chooses
which of its values it offers on each Action; the rules that bind every CLI whatever it
chooses are named in the Flag's own section of `RESERVED-FLAGS.md`.
_Avoid_: standard flag, standardized flag, common flag, global flag, header

**Format**:
A value of the `format` Flag, naming a representation of what a CLI writes to standard
output, such as `json` or `text`.
_Avoid_: media type, content type, encoding

**Default Format**:
The Format of standard output where `format` is not given, the same for every Action.
`RESERVED-FLAGS.md`, section 3.1 says which Format it is.
_Avoid_: the default, plain output

**Resolved Format**:
The Format a CLI writes standard output in for one command line that has one. Which command
lines have one, and how it is resolved, is set out in `RESERVED-FLAGS.md`, section 3.3.
_Avoid_: effective format, negotiated format, output format

**Caller**:
Whoever gives a command line to a CLI or to a CLI gateway.
_Avoid_: user, client, agent

**CLI gateway**:
A CLI that stands between a Caller and another CLI, and runs or refuses each command line
given for it.
_Avoid_: gateway (alone), API gateway, middleware, interpreter, enforcer, wrapper, shim, proxy

**Schema**:
A description of command lines for one CLI, in any format. The Specification defines no
format for one.
_Avoid_: manifest, grammar, API, interface

**OpenURCL**:
The format for a Schema that the `open-urcl` repo defines in
[`OPENURCL.md`](https://github.com/mice-labs/open-urcl/blob/main/OPENURCL.md), which also
describes what Actions print. It is one format among any number. Its own terms, such as
Label, Shape and Status node, are defined there, in that repo's glossary.
_Avoid_: OpenCLI, URCL Schema format, the Schema format

### Deciding who may run one

**URCL Authorization**:
The optional layer built on URCL, defined in `AUTHORIZATION.md`, that says what must hold
for a Decision to be about the right Caller and the right command line. It binds a CLI only
where the CLI makes Decisions, and leaves to the CLI which Resources need authorization and
how it enforces it.
_Avoid_: URCL Auth, the authorization spec

**Extension**:
An authorization standard built on URCL Authorization, defined in a document of its own.
URCL keeps no list of them.
_Avoid_: plugin, profile, scheme

**Principal**:
The verified identity a CLI attributes a command line to.
_Avoid_: user, agent, identity

**Request**:
A URCL and everything else a CLI uses to answer it, such as the Principal, standard input,
environment variables and the working directory. A Decision need not take all of it into
account.
_Avoid_: query, call, context

**Decision**:
The answer, run or refuse, that a CLI acts on for one Request.
_Avoid_: verdict, authorization, result

**Policy**:
The rules a Decision is made by. URCL defines no form for one.
_Avoid_: ACL, permissions, ruleset
