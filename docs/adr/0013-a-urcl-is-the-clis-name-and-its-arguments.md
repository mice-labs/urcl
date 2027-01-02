---
status: accepted
---

# A URCL is the CLI's name and its Arguments, and only the Arguments are parsed

The CLI itself is a Resource, which an empty Path names, but a Parse does not say which CLI
it is for, so `version` alone looked like an Action taken on nothing. The glossary also used
"command line" for the tokens after the program, where the usual meaning includes the
program, and the README used it in the usual sense.

So a command line is now the program and its Arguments, and the Arguments are what the
grammar describes and the Parse is found from. Two terms say which CLI as well: a URCL is the
CLI's name and conforming Arguments, and a Full Path is the CLI's name and the Path. The Full
Path identifies a Resource, as the target URI does in HTTP, where the request line of `GET /`
needs the host beside it to say whose root it means.

The name in a URCL is the CLI's own, not the token that was typed. That token can be
`./snailbox`, an absolute path or a symlink, and the Caller often chooses it, so one Resource
would have many Full Paths and a Policy written on one could be missed through another.

## Considered options

- **Make the program the first Segment of the Path.** No Path would be empty. Rejected
  because the token is not a dependable name, as above, and a CLI would have to find its own
  name in what it parses.
- **A token for the root, as HTTP sends `/`.** Rejected because people would type
  `snailbox / version` to show what the Full Path already shows.
- **Keep "command line" for the tokens after the program.** The smaller edit. Rejected because
  readers bring the usual meaning with them.
- **Call the whole an Invocation.** Rejected because "a URCL" is at hand and gives the name of
  the convention something to refer to, as "a URI" does. The cost is two senses of one word,
  which the article usually tells apart.

## Consequences

- No requirement on a CLI changes: the same Arguments conform, with the same Parse.
- A URCL is text and a Parse is not. The Parse groups Flags by name, so two URCLs can have one
  Parse. A Request therefore holds the CLI's name and the Parse, not the URCL as written.
- Tokens alone do not show whether they are a URCL or only Arguments, so whoever passes them
  on has to say which.
- URCL keeps no registry of CLI names. A Full Path is only as distinct as the names are where
  it is used.
- A command line given to a CLI gateway and the one the gateway runs have different Full
  Paths, even where both reach the same thing.
- ADRs 0001 to 0012 were written with "command line" meaning the Arguments. Their decisions
  hold as they are.
- OpenURCL, in the `open-urcl` repo, still uses the earlier meaning, and lets its `cli` field
  be any non-empty string, which is wider than the name in a URCL. Its links are pinned to an
  earlier commit of this repo until it follows.
