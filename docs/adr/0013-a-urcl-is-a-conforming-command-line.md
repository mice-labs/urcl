---
status: accepted
---

# A URCL is a conforming command line, program included

The CLI itself is a Resource, which an empty Path names, but the tokens after the program do
not say which CLI they are for, so `version` alone looked like an Action taken on nothing.
The glossary also used "command line" for those tokens, where the usual meaning includes the
program, and the README used it in the usual sense.

URCL is framed on the URI, so the terms now follow it. A command line is a program and its
Arguments, conforming or not. A URCL is one that conforms: `program path action *flag`. Its
program is to it what the host is to an HTTP URI, and is the token as given. The program and
the Path are the Full Path, which names the Resource.

## Considered options

- **Put the CLI's own name in a URCL, not the program as given.** One Resource would then have
  fewer Full Paths, which helps a Policy that compares them. Rejected because nothing in the
  token shows the name, so URCL would define a thing it cannot say how to find, and because
  how a Policy tells CLIs apart is for the layer that has Policies. A URI does not settle
  which hosts are the same either.
- **Make the program the first Segment of the Path.** Rejected because what a CLI parses would
  then hold a token that says nothing about its Resources.
- **A token for the root, as HTTP sends `/`.** Rejected because people would type
  `snailbox / version` to show what the Full Path already shows.
- **Leave the Action out of a URCL, as a URI leaves out the method.** Rejected because the
  Action sits between the Path and the Flags on the line, and the name says command line. The
  Full Path is the part that names only the Resource.
- **Keep the term Parse for the Path, Action and Flags together.** Rejected because naming the
  three says the same. The one thing it held besides, how Flags are grouped, is plainer as a
  rule about their order.
- **Keep "command line" for the tokens after the program.** The smaller edit. Rejected because
  readers bring the usual meaning with them.

## Consequences

- The same Arguments conform, and no step of parsing changes.
- One requirement is new. A CLI MUST NOT give a meaning to the order of Flags with different
  names. The Parse kept names in order of first appearance, and the Specification did not say
  whether a CLI could use that order. The order of Flags with one name still counts.
- Two Full Paths can name one Resource, and the Specification does not say when they do. A
  Decision that depends on which CLI a command line is for needs to know it from elsewhere
  than the program.
- A Request is now a URCL and everything else a CLI uses to answer it, such as the Principal,
  standard input, environment variables and the working directory, as an HTTP request is more
  than its method and URI. It was only what a Decision could be made from alone, which left
  out all of those but the Principal.
- ADRs 0001 to 0012 were written with "command line" meaning the Arguments, and some use
  Parse. Their decisions hold as they are.
- OpenURCL, in the `open-urcl` repo, and the parser in `urcl-rs` still use the earlier terms.
  OpenURCL's links are pinned to an earlier commit of this repo until it follows.
