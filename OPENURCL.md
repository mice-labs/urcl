# OpenURCL

Status: draft. No tool has been built against this format yet.

## 1. Introduction

This document defines OpenURCL, one format for a Schema. URCL allows any number of others,
and the Specification names none. In this document, a Schema is one in this format.

A Schema describes command lines for one CLI. The Specification ([`SPEC.md`](SPEC.md)) gives
every conforming command line one Parse without any knowledge of the CLI; a Schema adds that
knowledge. It says which Collections, Actions and Flags the CLI has, and so which Segments
of a Path are Collections and which are Ids, and, for each Action, which values of `format`
it offers, what some or all of its exit statuses mean and what data standard output holds on
them. A Schema can be used by a CLI, a CLI gateway included, to refuse command lines it does
not describe, to document a CLI, and to generate code that builds or checks its command
lines. A Schema takes no part in finding the Parse (Specification, section 3.2).

This document defines three things:

- what a Schema document is (sections 2 to 4);
- when a Schema conforms (section 5);
- which command lines a conforming Schema describes, and which of their Segments it says are
  Collections and which Ids (section 6).

It binds no program. A Schema is not bound either: it conforms or it does not, for a given
state of the documents its references identify (section 5). Where this document says a
Schema SHOULD do something, that is advice to its author, not a rule of section 5: a Schema
that does not follow it still conforms (urcl-ezr). Who writes a Schema, how a program
obtains one, and when a program reads or checks one are outside this document. Any CLI may
refuse a command line, so refusing by a Schema needs no rule of its own; the exit statuses
are the Specification's (section 4.2), and section 6 says which of them fits each outcome.

A Schema covers the command line and what an Action prints: the values of `format` it offers
(section 3.5), the meaning of an exit status (section 3.4), and the Shape of the data
standard output holds on an exit status (section 3.8). It says nothing about standard input
or standard error. A Schema does not say what an Action does: no Action is marked as leaving
Resources unchanged, and none is built in, `help` and `version` included.

Capitalised terms are defined in [`GLOSSARY.md`](GLOSSARY.md). In this document a field is
one name and value pair of a JSON object.

## 2. The document

A Schema is a JSON text (RFC 8259) encoded in UTF-8. A Schema can be written in another
notation, such as YAML, and converted; this document defines only the JSON form.

The Schema is a tree of nodes, each a JSON object. There are six kinds of node: a Collection
node, a Member node, an Id node, an Action node, a Flag node and a Status node. The root of
the tree is a Collection node. Section 3 gives the fields each kind can have. A node has no
field that says which kind it is: its position in the tree decides.

A Shape (section 3.8) is not a node, though a Status node holds one.

Where this document compares two strings of a Schema, or calls two field names the same, it
compares them after JSON unescaping, code point by code point.

## 3. The tree

In the tables below, a map is a JSON object whose field names are chosen by the Schema's
author, or for `statuses` by section 3.4, and whose values are nodes of one kind. A field
marked required is present in every node of that kind; any other field can be left out.

### 3.1 The root

The root is a Collection node (section 3.2). It stands for the CLI itself, the outermost
Collection and the Resource an empty Path names. Its `actions` are those taken on the CLI
itself, and its `collections` or `member` say what the first Segment of a Path is. Beside
the fields of a Collection node, the root has these:

| Field | Value | |
|---|---|---|
| `openurcl` | the string `"0.1"`, the version of OpenURCL, not of URCL | required |
| `cli` | a non-empty string, the CLI's name | required |
| `version` | a string, the CLI's own version, in whatever form the CLI uses | |
| `definitions` | a JSON object | |

No other Collection node has these four fields.

`definitions` is a place to keep values that references point to (section 4), Shapes and the
values a Shape's `$ref` points to included. Its contents are not part of the tree. Rule 1 of
section 5 applies to all of them; any other rule applies to a value only where a reference
in the tree brings it in, or where a `$ref` in a Shape reaches it (section 3.8).

### 3.2 A Collection node

| Field | Value |
|---|---|
| `description` | a string |
| `actions` | a map of Action nodes, by Action, for Actions taken on the whole Collection |
| `collections` | a map of Collection nodes, by Collection name, for the Collections directly inside this one |
| `member` | a Member node |

A Collection node has `collections` or `member` or neither, and never both. The Segment
after a Collection is therefore a Collection name or an Id, decided by the Schema alone
([ADR 0002](docs/adr/0002-a-collection-holds-collections-or-members.md)).

### 3.3 A Member node and its Id node

A Member node stands for every Member of its Collection alike. A Schema cannot give one
Member an Action or a Collection that another lacks.

| Field | Value | |
|---|---|---|
| `id` | an Id node | required |
| `actions` | a map of Action nodes, by Action, for Actions taken on one Member | |
| `collections` | a map of Collection nodes, by Collection name, for the Collections inside a Member | |

An Id node stands for the Segment that picks the Member out.

| Field | Value | |
|---|---|---|
| `label` | a string, the Label of the Ids at this position, such as `owner` | required |
| `type` | a type (section 3.6) | required |
| `values` | the values of an `enum` (section 3.6) | |
| `description` | a string | |

From the root down to any node, no two Id nodes have the same `label`. The same `label` can
appear on different branches of the tree.

### 3.4 An Action node and its Status nodes

| Field | Value |
|---|---|
| `description` | a string |
| `flags` | a map of Flag nodes, by Flag name |
| `statuses` | a map of Status nodes, by exit status key (section 3.6) or `default` |

`statuses` says what some or, with `default`, all exit statuses of the Action mean. Each of
its fields is named by an exit status key or by `default`, and its value is a Status node.

A Status node stands for one exit status of its Action, or under `default` for each it does
not list.

| Field | Value | |
|---|---|---|
| `description` | a string, what the exit status means for this Action | required |
| `shape` | a Shape (section 3.8), the data standard output holds on this exit status, in any Format but `jsonl` | |
| `line-shape` | a Shape (section 3.8), what each line of standard output holds on this exit status under `jsonl`, or what each data row stands for under `csv` | |

The Status node under `default` describes every exit status the Action does not list, 0
included, as OpenAPI's `default` response covers every response not declared. An Action that
has `statuses` SHOULD list 0, so that `default` describes its refusals and failures
(urcl-ezr). This key is unrelated to the `default` field of a Flag node and to the Default
Format. Where `statuses` has no `default`, a status left out of it is not described:
`statuses` is not a complete list of the statuses the Action exits with. A conforming CLI
never exits with 7 to 63 (Specification, section 4.2), so a Status node under one of them
describes nothing yet.

The values of `format` the Action offers are given by the `format` Flag in its `flags`, and
are `text` alone where its `flags` does not list `format` (section 3.5).

For an exit status, a Schema gives one `shape` for every Format but `jsonl`, and one
`line-shape` for `jsonl`, since there a Caller reads one line at a time (urcl-dxf). `csv`
can be read whole or a row at a time, so both cover it, each where it is given (urcl-7pr).
Nothing checks that the two agree. That one `shape` serves several Formats builds on the
SHOULD that a CLI write the same fields and values whichever Format is given
([`RESERVED-FLAGS.md`](RESERVED-FLAGS.md), section 3.1): a CLI whose Formats carry different
data on one exit status cannot be described exactly by a Schema (urcl-ezr). Nothing ties a
Shape to the `retry-after` field of the Specification, section 4.2.

### 3.5 A Flag node

| Field | Value |
|---|---|
| `type` | a type (section 3.6) |
| `values` | the values of an `enum` (section 3.6) |
| `required` | `true` or `false`; `false` when left out |
| `repeatable` | `true` or `false`; `false` when left out |
| `default` | a string, the value the CLI acts on where the Flag is not given |
| `description` | a string |

A Flag whose node has no `type` is given without a value, as `--urgent`. A Flag whose node
has a `type` is given with a value, as `--state=unread`. No Flag node gives a Flag both
forms.

A Flag node has `default` only where it has a `type` and its `required` is not `true`
(section 5). `default` is a string compared with a token (section 3.6), and it is a value
the node's `type` matches, as a value with the octets of its UTF-8 encoding would be: one of
the `values` of an `enum`, and for `int32` or `int64` an integer spelled as section 3.6
states, written as a JSON string, such as `"50"`. Where a Flag node has no `default`, the
Schema does not say what the CLI acts on where the Flag is not given, except for `format`,
whose node never has one: without `format`, the CLI acts as if `--format=text` were given
(below).

A Schema states no rule that involves two Flags, such as "exactly one of these".

`format`, the Reserved Flag ([`RESERVED-FLAGS.md`](RESERVED-FLAGS.md)), is listed in an
Action node's `flags` like any other Flag. Where it is listed, its node has the `type`
`enum` and is not `repeatable`, and none of its `values` is empty (section 5). Its `values`
are the values of `format` the Action offers. Every Action offers at least one value of
`format` (`RESERVED-FLAGS.md`, section 3.1), and this document reads an Action node whose
`flags` does not list `format` as if it listed
`"format": {"type": "enum", "values": ["text"]}`: that Action offers `text` alone. This
reading is the Schema's own, not a rule of `RESERVED-FLAGS.md` (urcl-ezr). The Schema does
not say what a value means: a reserved value, such as `json` or `text`, means what
`RESERVED-FLAGS.md`, section 3.1 says, and for a value of the CLI's own, the `description`
of the `format` Flag node says what the Format is and how it carries the data a Shape
describes (section 3.8). Where the CLI writes lists or nested objects under `csv`, that
`description` also says how, since URCL leaves it to the CLI (`RESERVED-FLAGS.md`, section
3.4). A value of `format` means one Format across the CLI
(`RESERVED-FLAGS.md`, section 3.1), so these descriptions describe one Format across the
Schema (urcl-ezr).

The `format` Flag node has no `default`: where `format` is not given, the CLI acts as if
`--format=text` were given ([`RESERVED-FLAGS.md`](RESERVED-FLAGS.md), section 3.1), so
standard output is in the Default Format on an Action that offers `text` (urcl-ezr). Its
`required` is `true` exactly where `text` is not among its `values`, since leaving `format`
out on such an Action asks for `text` and is refused with exit status 2 and empty standard
output (section 3.2 there, and Specification, section 4.2). Both are rules of section 5.

### 3.6 Types

A type is one of four strings. It says which values an Id or a Flag value can have, over the
octets of the token as the Parse gives them.

| Type | Matches |
|---|---|
| `string` | any value, an empty one included |
| `int32` | an integer from -2147483648 to 2147483647, spelled as below |
| `int64` | an integer from -9223372036854775808 to 9223372036854775807, spelled as below |
| `enum` | a value equal to one of the strings in `values` |

An integer is spelled in ASCII with no sign but an optional leading `-`, and with no leading
zero. In ABNF (RFC 5234):

```
integer = "0" / ( [ "-" ] %x31-39 *DIGIT )
```

So `20`, `0` and `-5` match, and `007`, `+5`, `-0`, `1.0`, `2e3` and an empty value do not.
Each integer has exactly one spelling.

An exit status key is a string that spells an integer from 0 to 125 (Specification,
section 4) in this way, such as `"0"` or `"6"`; `"06"`, `"-1"` and `"126"` are not exit
status keys.

A string compared with a token holds no unpaired surrogate, which a JSON string can hold but
which has no UTF-8 encoding. A token or a value equals it when its octets equal the UTF-8
encoding of the string, octet for octet, with no normalisation.

A node has `values` when its `type` is `enum`, and only then. `values` is a JSON array of
one or more strings compared with a token, no two of them the same. A value matches when it
equals one of them.

A Segment is never empty and never starts with `-` (Specification, section 3.1), so as the
type of an Id node, an integer type matches no negative number and an `enum` matches no such
string.

### 3.7 Names and Labels

- An Action, a Flag name and a Label each match `name` in the Specification's grammar: a
  lowercase letter, then lowercase letters, digits and `-`.
- A Collection name is any string compared with a token (section 3.6) that is not empty and
  does not start with `-`. A Segment is that Collection when it equals the name.

### 3.8 A Shape

A Shape is the value of `shape` or `line-shape` in a Status node (section 3.4). It is a JSON
Schema, draft 2020-12, embedded whole: a JSON object or a boolean. Nothing in sections 3 to
6 looks inside a Shape except this section and rule 1 of section 5, which covers every
document a Shape's `$ref` identifies. A Shape is not part of the tree, so rule 6 of section
5 does not limit it, and a reference (section 4) cannot stand for one; the Status node that
holds a Shape can still be given by a reference.

A Shape is read as JSON Schema 2020-12 whether or not it says so. JSON Schema allows
`$schema` only in the root of a schema resource, and a Shape with no `$id` is not one, so
`$schema` can appear in a Shape only beside an `$id`. There, any value other than
`https://json-schema.org/draft/2020-12/schema` makes the Schema not conform.

A `$ref` inside a Shape is JSON Schema's own, not a reference of section 4, and is resolved
by JSON Schema's rules. Its starting base URI is the URI of the document that holds the
Shape, as section 4 resolves a reference against the document that holds it. A Shape's
`$ref` and a reference in the tree written in the same file therefore point into the same
document, and `{ "$ref": "#/definitions/message-summary" }` gives Shapes a shared or
recursive part. A fragment in a Shape's `$ref` is a JSON Pointer evaluated from the root of
the document that holds the Shape, not from the Shape, as OpenAPI 3.1 resolves
`#/components/schemas/...` in its own document. That document need not be a JSON Schema,
and JSON Schema does not define a reference into a place it does not know to hold a schema,
so this document defines it: the value the pointer finds is read as a JSON Schema wherever
it sits, `definitions` included.

A Shape that reaches the resolved tree through a reference keeps the base URI of the file it
was written in. A tool that copies referenced values into one document has to rewrite the
`$ref`s of the Shapes it moves.

This document states no rule for what JSON Schema already defines inside a Shape, such as
`$id`, `$anchor`, keywords beside `$ref`, or a Shape that refers to itself: they behave as
JSON Schema says, because a Shape is a JSON Schema whole.

A Shape conforms when it is a valid JSON Schema 2020-12, every `$ref` in it resolves to a
value that is a JSON Schema, and its `$schema`, where it has one, is as stated above.

A Shape describes the data standard output carries on the exit status of its Status node, or
under `default` on each exit status the Action does not list. `line-shape` is for `jsonl`
and `csv`, and `shape` for every Format but `jsonl`. It covers a command line that reaches
this Action and, where the Schema describes them on this Action, the refusals given before
an Action is found (below). What it says depends on the Resolved Format:

- Under `jsonl`, each line standard output holds on that exit status matches the
  `line-shape`, each on its own, so a Caller can check a line before the next one comes.
  Where there are no lines, there is nothing to match. A `line-shape` cannot say how many
  lines there are or in which order they come. Where the CLI writes errors among its
  results (Specification, section 4.2), the `line-shape` allows both, for example with
  `anyOf` (urcl-dxf).
- Under `json`, `yaml` or `toon`, standard output on that exit status holds exactly one
  document, and that document matches the Shape. On exit status 0 the Specification, section
  4.2 already has it hold one, so a Shape for 0 says only which document. A Shape for 0 also
  covers the document an Action with nothing to report writes. On any other exit status,
  under `json` and `yaml` a Shape forbids empty standard output, where that section alone
  allows it; this is intended (urcl-ezr). Under `toon`, empty standard output is the
  document of the empty object, per version 4.4 of the TOON specification.
- Under `csv`, a Shape describes the data the rows stand for, as `json` would carry it, and
  not the cells, which are all text ([`RESERVED-FLAGS.md`](RESERVED-FLAGS.md), section 3.4).
  So a Caller can learn from it what a cell does not show, such as that a value is a number.
  The `shape` describes the whole output: an array of objects, or the one object a single
  data row stands for. The `line-shape` describes the object each data row stands for, each
  on its own, and where there are no data rows it describes nothing. A Schema can give
  either or both, and each holds where it is given; an Action that never ends gives only a
  `line-shape`. On an exit status other than 0, a `shape` forbids empty standard output, as
  under `json`, and a `line-shape` alone does not. Neither says how lists and nested objects
  are written in cells (urcl-7pr).
- Under a value of the CLI's own, such as `tsv`, the Shape describes the data that Format
  holds, and how the Format carries it is for the CLI to say, in the `description` of the
  `format` Flag node (section 3.5). This document defines no reading of such a Format as a
  value.
- Under `text`, the Shape describes the data the text carries. Where the Action offers
  other Formats too, the text SHOULD hold the same data as they do
  ([`RESERVED-FLAGS.md`](RESERVED-FLAGS.md), section 3.1). That text has no defined form, so
  nothing in it can be checked against the Shape.

A `shape` for 6 has the CLI print a document on every rate limit under `json`, `yaml` or
`toon`, and whether that document must hold `retry-after` is for the Shape to say, with
`required`. A Status node with no `line-shape` says nothing about standard output under
`jsonl` beyond the Specification, section 4.2, one with neither `shape` nor `line-shape`
says nothing beyond it under `csv`, and one with no `shape` says nothing beyond it under any
other Format. The same holds under every Format for an exit status that no
Status node covers, its own or `default`.

A Shape for 2 or 3 covers the refusals that reach the Action, such as a missing required
Flag or an Id that picks out no Member. A CLI can also refuse a conforming command line
before it finds an Action, such as with 3 where the Path has an unknown Collection, or with
2 where the Action is unknown (Specification, section 4.2). The refusal of a command line
that does not conform is not among them, and no Shape covers it. The Schema has no node of
its own for these refusals. Where it describes them, it does so on its Actions, under that
exit status or under `default`, as OpenAPI describes shared errors on every operation, and a
Shape there covers them too. Describing them is optional; where a Caller needs them
described, the Schema SHOULD give the same Shape on every Action that describes that exit
status, since a CLI that has found no Action cannot choose one Action's Shape over another's
(urcl-ezr). A reference (section 4) to one Status node, given on each of those Actions, is
one way a Schema does this.

Where `format` is refused ([`RESERVED-FLAGS.md`](RESERVED-FLAGS.md), section 3.2), no
Shape applies: there is no Resolved Format, and standard output is empty (Specification,
section 4.2).

Under `json` the document matched is the JSON value standard output holds, and under `jsonl`
what is matched is the JSON value each line holds. Under `csv` the cells do not give that
value by themselves, as the list above says. Under `yaml` and `toon` it is the value
the YAML or TOON document carries, which is the value `json` would carry
([`RESERVED-FLAGS.md`](RESERVED-FLAGS.md), section 3.1), so a TOON number is matched as the
number it stands for, not as its spelling.

This document binds no program, so what follows is an expectation, not a rule. Where an
Action writes, on some exit status, a document or lines a Caller is meant to parse, its
Schema is expected to give a `shape` or a `line-shape` for that status, whichever covers the
Format. Where none is given for a non-zero exit status, a Caller expects neither and reads
the reason on standard error, where the Specification, section 4.2 has a CLI give it. On
exit status 0, where the Resolved Format is `json`, `yaml` or `toon`, there is a document
all the same (section 4.2 there), which the Schema does not describe where it gives no
`shape` for 0.

## 4. References

Wherever the tree expects a node other than the root, a Schema can give a reference to one
instead. An object at such a position is a
reference when it has a `$ref` field. A reference has these fields and no other:

| Field | Value | |
|---|---|---|
| `$ref` | a string, a URI reference (RFC 3986) | required |
| `description` | a string; absent where the tree expects a Member node | |

`$ref` is resolved against the URI the document holding it was read from. It identifies a
JSON document: the same one, another file, or one at a URL. Its fragment, when it has one,
is percent-decoded as UTF-8 and is then a JSON Pointer in its string form (RFC 6901) to a
value inside that document; with no fragment, `$ref` identifies the whole document.

```
{ "$ref": "#/definitions/message" }
{ "$ref": "./message.json" }
{ "$ref": "shared.json#/flags/state" }
{ "$ref": "https://example.com/urcl/message.json" }
```

A reference resolves when its URI identifies a JSON document and its pointer finds a value
in it. That value is the referenced value. A referenced value can itself be a reference,
which is resolved in turn, against the URI of the document that holds it. A reference does
not resolve when:

- its fragment, once decoded, is not a JSON Pointer;
- its `$ref` is not a same-document reference and the document holding it was not read from
  a URI, so there is nothing to resolve it against;
- following it leads only to further references and never to a value that is not one, as
  with either of these two:

  ```
  "a": { "$ref": "#/definitions/b" },
  "b": { "$ref": "#/definitions/a" }
  ```

The resolved tree is the Schema's tree with every reference replaced by its referenced
value. Where the reference has a `description`, it replaces the `description` of the
referenced value. Nothing else about a referenced value can be changed where it is used.

A reference cannot stand for the root, for a map, or for anything that is not a node. It can
stand for a Status node, so Actions can share one Shape and each word its meaning in the
reference's `description`. A `$ref` inside a Shape is not a reference in this sense
(section 3.8).

A document that a reference identifies need not be a Schema. Only the referenced values, and
what they contain, become part of the resolved tree.

## 5. Conformance

A Schema conforms when all of these hold:

1. It is a JSON text encoded in UTF-8, and so is every document that a reference in its
   tree, or a `$ref` in one of its Shapes, identifies. In none of them does an object have
   two fields with the same name.
2. Every reference in its tree, and every reference reached through a referenced value, has
   the form section 4 gives: a `$ref` that is a string, a `description` only where section 4
   allows one and only as a string, and no other field.
3. Every such reference resolves (section 4).
4. In the resolved tree, every node has the fields section 3 requires of its kind, has no
   field section 3 does not list for its kind, and gives each field a value of the form
   section 3 states. The kind is the one its position expects, whether the node was written
   in place or came from a reference.
5. In the resolved tree:
   - every Action, Flag name, Label and Collection name follows section 3.7;
   - no Collection node has both `collections` and `member` (section 3.2);
   - from the root down to any node, no two Id nodes have the same `label` (section 3.3);
   - a node has `values` exactly when its `type` is `enum`, and its `values` are as
     section 3.6 states;
   - a Flag node that has `default` has a `type`, its `required` is not `true`, and its
     `default` is a value that `type` matches (section 3.5);
   - where an Action node's `flags` has the Flag name `format`, that Flag node's `type` is
     `enum`, its `repeatable` is not `true`, none of its `values` is the empty string, it
     has no `default`, and its `required` is `true` exactly where `text` is not among its
     `values` (section 3.5);
   - every field name of `statuses` is an exit status key (section 3.6) or `default`.
6. The resolved tree is finite: no reference is reached again from inside its own referenced
   value. This limits only the tree. Values under `definitions` that the tree does not use
   can refer to each other in a cycle.
7. Every Shape in the resolved tree conforms as section 3.8 states.

A reference, or a `$ref` in a Shape, can point outside the Schema's own document, so whether
a Schema conforms depends on the documents these identify as they are when they are
resolved. A Schema whose references and Shapes all point into its own document depends on
nothing else.

## 6. What a Schema describes

The procedure below, run with a conforming Schema on the Parse of a conforming command line
(Specification, section 3.3), ends in one of three outcomes:

- **described**: the Schema describes the command line;
- **Path not described**: the Schema does not describe the Path;
- **Action or Flags not described**: the Schema describes the Path, but not the Action or
  the Flags on it.

A Schema describes a command line only where the outcome is "described". A Schema that does
not conform describes nothing, and a command line that does not conform is described by no
Schema.

The procedure walks the resolved tree and ends at the first outcome it reaches. Where a step
looks in a node's `actions`, `collections` or `flags` and the node has no such field, it
finds nothing there.

1. Start at the root.
2. Take the Segments of the Path in order. For each:
   - at a Member node, or at a Collection node whose fields include `collections`, look in
     the node's `collections` for a Collection name equal to the Segment and move to that
     Collection node. The Segment is a Collection. Where there is none, the outcome is "Path
     not described";
   - at a Collection node whose fields include `member`, where the Segment matches the
     `type` of the Member node's Id node, move to the Member node. The Segment is an Id, and
     its Label is that Id node's `label`. Where it does not match, the outcome is "Path not
     described";
   - at a Collection node with neither field, the outcome is "Path not described".
3. Look in the `actions` of the node reached for the Action of the Parse. Where it is not
   there, the outcome is "Action or Flags not described".
4. Look in that Action node's `flags` for each Flag name in the Parse, where an Action node
   whose `flags` does not list `format` is read as section 3.5 reads it. The outcome is
   "Action or Flags not described" where, for any of them:
   - the name is not there;
   - the name has more than one occurrence and the Flag node's `repeatable` is not `true`;
   - the Flag node has no `type` and an occurrence has a value;
   - the Flag node has a `type` and an occurrence has no value, or has a value that does not
     match the type.
5. Where the Action node's `flags` has a Flag node whose `required` is `true` and whose Flag
   name is not in the Parse, the outcome is "Action or Flags not described".
6. The outcome is "described".

`format` is checked as any `enum` Flag is. The Formats an Action offers are the `values` of
its `format` (section 3.5), and with the rules of section 5 for that node, a command line
that reaches step 4 gets past steps 4 and 5 on account of `format` exactly where
[`RESERVED-FLAGS.md`](RESERVED-FLAGS.md), section 3.2 does not have it refused.

For a CLI that refuses by a Schema, "Path not described" means that the Path names no
Resource through that CLI, which is exit status 3, and "Action or Flags not described" means
that the CLI does not recognise the command line as a valid one, which is exit status 2
(Specification, section 4.2). A Schema does not know which Members exist, so no outcome
shows that the Path names a Resource.

The Schema describes everything it lists, together with the `text` that section 3.5 reads
into an Action node whose `flags` does not list `format`, and nothing else: a Collection, an
Action, a Flag or a value of an `enum` Flag, `format` included, that the Schema neither
lists nor implies that way is not described, whatever the CLI itself accepts.

Step 2 is also what the Schema says each Segment of a described command line is: a
Collection, or an Id with its Label, and never both. A `description`, wherever it is, the
`default` of a Flag node and `statuses` take no part in the procedure, so two conforming
Schemas that differ only in these describe the same command lines.

## 7. Example

```json
{
  "openurcl": "0.1",
  "cli": "snailbox",
  "description": "Sends and lists mail.",
  "actions": { "help": {}, "version": {} },
  "collections": {
    "inbox": {
      "actions": { "help": {} },
      "member": {
        "id": { "label": "owner", "type": "string", "description": "Whose inbox." },
        "collections": {
          "message": {
            "$ref": "#/definitions/message",
            "description": "The messages delivered to this inbox."
          }
        }
      }
    },
    "outbox": {
      "member": {
        "id": { "label": "sender", "type": "string" },
        "collections": {
          "message": {
            "actions": {
              "create": {
                "flags": {
                  "to": {
                    "type": "string",
                    "required": true,
                    "repeatable": true,
                    "description": "The Id of a recipient's inbox."
                  },
                  "subject": { "type": "string" },
                  "urgent": {}
                }
              }
            }
          }
        }
      }
    }
  },
  "definitions": {
    "message": {
      "actions": {
        "list": {
          "flags": {
            "state": { "type": "enum", "values": ["unread", "read"] },
            "limit": { "type": "int32", "default": "50" },
            "format": {
              "type": "enum",
              "values": ["text", "json", "jsonl", "csv", "tsv"],
              "description": "tsv: as csv, quoting included, with a tab between cells."
            }
          },
          "statuses": {
            "0": {
              "description": "The messages were listed.",
              "shape": {
                "type": "array",
                "items": { "$ref": "#/definitions/message-summary" }
              },
              "line-shape": { "$ref": "#/definitions/message-summary" }
            },
            "6": {
              "$ref": "#/definitions/rate-limited",
              "description": "Too many lists in the last minute."
            },
            "default": { "description": "Refused or failed; the reason is on standard error." }
          }
        }
      },
      "member": {
        "id": { "label": "message-id", "type": "string" },
        "actions": {
          "show": {
            "flags": {
              "format": { "type": "enum", "values": ["yaml", "json"], "required": true }
            },
            "statuses": {
              "0": {
                "description": "The message was shown.",
                "shape": { "$ref": "#/definitions/message-summary" }
              },
              "6": { "$ref": "#/definitions/rate-limited" }
            }
          }
        }
      }
    },
    "rate-limited": {
      "description": "Too many requests in the last minute.",
      "shape": { "$ref": "#/definitions/retry" },
      "line-shape": { "$ref": "#/definitions/retry" }
    },
    "retry": {
      "type": "object",
      "properties": {
        "retry-after": { "type": "string", "format": "duration" }
      },
      "required": ["retry-after"]
    },
    "message-summary": {
      "type": "object",
      "properties": {
        "id": { "type": "string" },
        "from": { "type": "string" },
        "subject": { "type": "string" }
      },
      "required": ["id", "from"]
    }
  }
}
```

The Action `list` offers the values `text`, `json`, `jsonl`, `csv` and `tsv` of `format`,
and writes in the Default Format where `format` is not given; the `description` of its
`format` says how `tsv`, a value of the CLI's own, carries the data. `show` offers `yaml`
and `json`, not `text`, so its `format` is `required`; like every `format` Flag node, it has
no `default`. For exit status 0, both give the Shape kept under `definitions` as
`message-summary`, `list` once for each message: as the `items` of an array in its `shape`,
and alone in its `line-shape`. For exit status 6, both give by reference the Status node
kept under `definitions` as `rate-limited`, `list` with a `description` of its own that
replaces the node's: the data each writes is an object with `retry-after`, as the
Specification, section 4.2 advises, under `json`, as one line under `jsonl`, and as a header
row and one data row under `csv`; under `text` it says how long to wait, in no form URCL
defines. Every other exit status of `list` falls under its `default` Status node, which
gives no Shape. Where `limit` is not given, `list` acts on `50`, written as a JSON string.
`outbox alice message create` lists no `format`, so it offers `text` alone (section 3.5).

Described:

| Command line | What the Segments are |
|---|---|
| `help` | (empty Path) |
| `inbox help` | Collection |
| `inbox bob message list --state=unread --limit=5` | Collection, Id `owner`, Collection |
| `inbox bob message list --state=unread --format=json` | Collection, Id `owner`, Collection |
| `inbox bob message list --format=csv` | Collection, Id `owner`, Collection |
| `inbox bob message 3f2a show --format=json` | Collection, Id `owner`, Collection, Id `message-id` |
| `outbox alice message create --to=bob --to=carol --subject=hi --urgent` | Collection, Id `sender`, Collection |
| `outbox alice message create --to=bob --format=text` | Collection, Id `sender`, Collection |

Not described:

| Command line | Why |
|---|---|
| `inbox bob help` | the Member node of `inbox` lists no Action `help` |
| `inbox bob message list --state=archived` | `archived` is not one of the `values` of `state` |
| `outbox alice message create --to=bob --urgent=yes` | `urgent` has no `type`, so it takes no value |
| `inbox bob message list --limit` | `limit` has a `type`, so it takes a value |
| `inbox bob message list --limit=007` | `007` is not the spelling of an integer |
| `inbox bob message list --verbose` | `list` lists no Flag `verbose` |
| `inbox bob message list --format=yaml` | `yaml` is not one of the `values` of `format` on `list` |
| `inbox bob message list --format=json --format=csv` | `format` is not repeatable |
| `inbox bob message 3f2a show --format=text` | `text` is not one of the `values` of `format` on `show` |
| `inbox bob message 3f2a show` | `format` is required on `show`, which does not offer `text` |
| `outbox alice message create --to=bob --format=json` | `create` lists no Flag `format`, so it offers only `text` |
| `outbox alice message create --subject=hi` | `to` is required |
| `outbox alice message create --to=bob --subject=a --subject=b` | `subject` is not repeatable |
| `cloud aws sqs MyQueue describe` | the root lists no Collection `cloud` |
| `--help` | the command line does not conform, so a conforming CLI refuses it |

## 8. Security considerations

This section gives advice and adds no rule.

### 8.1 Resolving a reference reads a file or a URL

A reference can name a file or a URL (section 4). Whatever program resolves it reads that
file or fetches that URL with its own rights, which the author of the Schema may lack: a
Schema can point a reference at a file only the program can read, or at an address only the
program can reach. And whoever controls a document that a Schema refers to controls that
part of the Schema.

A program avoids both by resolving a Schema's references ahead of time, from locations its
operator chose, and not while it handles command lines: for a CLI gateway, when it is built
or configured.

A `$ref` inside a Shape reads a file or fetches a URL just as a reference does, and the same
advice applies to it (section 3.8). A tool checks a Shape in place, with the whole document
that holds it loaded as the resource: a JSON Schema validator handed the Shape alone cannot
resolve a `$ref` that points into the rest of that document.

### 8.2 A Schema is not checked against its CLI

Whether a Schema conforms depends on its own document and the documents its references
identify (section 5), and not on the CLI. Nothing in them shows whether the CLI reads a
command line the way the Schema does. What a Schema says a Segment is holds only
where the CLI reads that Segment the same way, as section 6.3 of the Specification says of
the CLI's other duties.

The same holds for what a Schema says an Action prints. A Caller cannot rely on a Shape or
on the `description` of a Status node more than on the rest of the Schema. A CLI gateway may
check what the CLI behind it prints against a Shape, but nothing requires it to.
