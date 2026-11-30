# 11. The direction, weighed against the evidence

[Chapter 1](./01-direction.md) outlines a possible design. The evidence below shows which parts
the prototypes exercised, which remain open, and where the trade-offs are.

## Summary

| Point of the direction | What the evidence says |
| --- | --- |
| A parser that produces a manageable form | **Supported.** Every experiment produced a tree as plain data, and that tree turned out to be the real language |
| A builder beside the parser | **Supported.** One tree was fed from text and from a program, and one test suite passed for both. One difference remains: a program cannot be inspected before it runs |
| Core in Rust, reached through a C ABI | **Supported and prototyped.** Used from C++, C#, Python, and Rust with microsecond-scale calls in a small benchmark |
| Separate `-ffi` and `-wasm` wrapper crates | **Consistent with the prototype** for the C side. **WebAssembly is untested** |
| Loadable widgets written by others | **Supported, in a narrow band**, and with conditions |
| An application's own interface, one conversion per toolkit | **Least tested.** Nothing the size of an application was described, and two designers warned that with a single toolkit the abstraction only costs |
| Less control over appearance | **Plausible for some extensions.** The survey classified 29 of 50 interfaces as fully suited to the host's style. |
| Scripting undecided | The evidence offers a line: pure computation in the language, behaviour in a real scripting language beside it |
| A single file with script and description | **Unexplored.** Inspecting requirements before execution would still matter. |

## A parser that produces a manageable form

**Supported.** Every experiment compiled its source to a tree of plain data, and other programs
only ever consumed the tree. The fifth experiment found that this tree is what all six
independent designs had in common, whatever their syntax looked like.

Two things follow that are worth deciding early:

- **Define the tree before the syntax.** The tree is what hosts, realisers, bindings, and tests
  depend on. The syntax can change later at low cost; the fourth experiment swapped three
  notations over one tree.
- **There may be two structures, not one.** The fourth experiment's parsers produced a generic
  shape (a keyword, arguments, child nodes) and a separate step checked it and gave it meaning.
  A builder can construct either level, depending on whether callers need raw nodes or typed parts. The checked tree is what a realiser needs: typed parts,
  resolved names, problems reported. A parser crate could expose both.

## A builder beside the parser

**Supported**, and this is the strongest match between the direction and the evidence. The
prototype fed one tree from a text description and from a program that builds it, and the same
tests passed for both
([page 5](./05-how-it-runs.md#the-tree-is-the-language-the-notation-is-replaceable)).

A builder makes dynamic structure natural. A text description lets the host inspect
requirements and find translatable strings before executing general-purpose code.
[Text and builder comparison](./08-syntax.md#a-file-or-a-program-that-builds-the-tree).

A host can read a text description and know what it needs, what it can do, and what its words
are, without running anything. A program that builds a tree has to be run to find out. So the two
forms suit different trust:

| | Text description | Builder |
| --- | --- | --- |
| Suits | Interface loaded from someone the application does not fully trust | Interface built by the application's own code, or by a trusted plugin |
| Because | It can be checked and refused before anything runs | It is ordinary code with ordinary power |

This lines up with the two uses on page 1: text for loadable widgets, a builder for an
application's own interface.

One caution from the size comparison: a program that restates what a description would simply
declare gets long. The program-built form was the largest of six for a form-heavy case (401 lines
against 120 to 218).

## Core in Rust, reached through a C ABI

**Supported and prototyped.** The fifth experiment's runtime was a Rust library with a C
boundary, used from C++, C#, Python, and Rust
([page 5](./05-how-it-runs.md#what-made-the-boundary-small)). The research names the same route
as the established one: tree-sitter and SQLite ship this way, and ICU4X ships a Rust core with
generated bindings
([page 9](./09-prior-art.md#shipping-one-implementation-to-hosts-in-many-languages)).

What the prototype learned that a real core should start with:

- No thread and no clock inside the library. The host says when time has passed.
- One rule for who frees returned memory.
- A version number on the boundary from the first day, and tests that include at least one
  consumer on the far side.
- Ship a binding per language. Do not leave each host to write its own; the same mistakes turned
  up twice.
- The prototype passed everything across as JSON text. That kept bindings to about 100 lines per
  language. It is the simplest choice and not the only one; generated typed bindings (cbindgen,
  Diplomat, UniFFI) are the alternative.

## Separate wrapper crates

**Consistent with what the prototype did.** Its workspace had the core in one crate and the C
boundary in another, alongside separate crates for values, expressions, text, and Lua. Nothing
went wrong with that split.

**WebAssembly is untested.** No experiment built for it. Three of the six designers independently
proposed the same thing the direction does, a shared library with a C interface plus a
WebAssembly build, and two of them named Rust for it. The research found precedent. But nobody
has tried it on this code. A `-wasm` wrapper is the
least-evidenced part of the proposed layout, and a small spike would settle it.

## Loadable widgets written by others

**Supported, in a narrow band.** This is the use the fifth experiment examined most closely, and
its verdict was yes, with conditions
([page 7](./07-cost-and-usefulness.md#where-it-is-useful-and-where-it-is-not)):

- It suits settings, forms over the application's data, small panels, cards, and content from
  people the application does not trust.
- The application gains a way to load other people's interface without running their code, and
  with the limits known before anything loads.
- It is not a reliable saving for authors. The forms that were built took 147 and 190 lines,
  against 126 for a web widget and 173 for a native plugin.
- A description is written for **one application's contract**. It is not portable between
  applications. It is portable between that application's toolkits, platforms, and versions.
- It needs an application that adopts it before it has anyone writing for it.

What this use requires that the direction has not yet mentioned:

- **A contract the application publishes**: what can be read, changed, and done
  ([page 5](./05-how-it-runs.md#the-host-publishes-a-contract-and-a-description-is-admitted-or-refused)).
  All six designers arrived at this without being asked.
- **A decision before anything is shown** about whether a description is accepted.
- **An answer for text**: whose words are whose, and who translates them
  ([page 6](./06-logic-text-trust.md#text-has-three-owners)).

## An application's own interface, one conversion per toolkit

**This is the least tested of the two uses, and two findings are in tension with it.**

What supports it:

- The fourth experiment showed three native toolkits each building any description in their own
  idiom, with identical results reaching the application.
- A realiser that handles any description is 370 to 2,000 lines per toolkit, written once.
- An application can keep a description across renderers if its contract and the description's
  required capabilities remain available.
- The closest deployed evidence is Raycast, which carried its extensions to a new renderer on a
  second operating system because their interface was described by meaning.

What is in tension:

- **Two of the six designers listed one application with one toolkit as a place where the
  approach should not be used.** One wrote: "With nothing to port to, the abstraction only
  costs." The other limited it to the case "with no third-party authors". The other four did not
  address it. On their reading, the value for an internal team appears when there are two or more
  toolkits to convert to, or a real expectation of changing toolkit.
- **A description was not reliably shorter than writing the thing directly.** That is a count of
  lines for one small widget. Human authoring effort and ease of learning remain unmeasured.

What is simply unknown:

- **No experiment described a whole application.** There is no navigation between screens, no
  composition of descriptions, and nothing built that is over 200 lines
  ([page 10](./10-open-questions.md#never-tested)). An application's own interface needs all
  three.
- Dense expert tools and anything where arrangement is the design are outside what the approach
  handles. An application of any size has some of those, so it would need a way to mix described
  parts with hand-built ones.

The results support small parts of an application, such as settings, forms, and panels, across
several toolkits. Application-scale use still needs evidence.

## Less control over looks

Of 50 popular third-party interfaces surveyed, the reviewers judged 29 fully suited to the
host's own style, 14 partly suited, and 7 unsuitable
([page 9](./09-prior-art.md#what-real-third-party-interfaces-need)). The 21 that are not fully
acceptable either sell on their look or need something specially drawn, mostly charts.

Two ways past the limit came out of the work, and both keep looks with the application:

- **A thing only the host can present**, named in the description, with a fallback the author
  writes for hosts that lack it. This was built and tested.
- **A few common drawn things in the vocabulary.** A time-series chart and a meter would cover
  about half of the cases that need drawing. The meter was built: a value with known bounds,
  which each toolkit drew as its own level bar or progress bar. A chart was not.

## Scripting

The direction leaves this open. The evidence does not close it, and it does offer a line:

> **Computation that only works something out from its inputs can be part of the language.
> Anything with time, steps, or effects is better left to a real scripting language.**

The support for each half ([page 6](./06-logic-text-trust.md#logic-three-levels)):

- **Pure expressions in the language** let the registration form run without a general-purpose
  author script. The shared evaluator provided consistent logic in the tested cases and placed
  a budget on expression work.
- **A scripting language beside the description** handled the case with timers. Embedding Lua
  cost 109 lines. Three designers who built a behaviour language into their designs saved authors
  little and estimated thousands of lines of cost for every implementation.
- The research found that expression languages grow into programming languages unless there is a
  planned way out to a real one.

The design leaves three decisions open.

| Question | What the evidence offers |
| --- | --- |
| Which scripting language? | The prototype embedded Lua. QuickJS and Luau expose resource limits. WebAssembly provides a sandboxing model and adds a compilation step. A description could name supported session kinds and let the host choose from those it allows. [Runtime comparison](./09-prior-art.md#embedding-and-containing-author-code) |
| Is the script required? | In the prototype it was not. A host that runs no scripts could still load descriptions that use only names and expressions, and could show a fallback for the rest |
| What may a script do? | Only what the application grants in that place. Acting when nobody has just pressed anything was granted separately |

## A single file with script and description

**Unexplored.** No experiment or design put a script and a description in one file, and no editor
tooling of any kind was built. The nearest thing is the prototype's description naming a script
file beside it.

A host must be able to **decide what a file needs before running any of it**. In the prototype that
was the description's first lines saying it needs a script, and admission refusing or falling back
if the host does not allow one. A single-file format keeps that property as long as the
description part can be read on its own and the script block is something a host can decline.

How Vue's editor tooling handles a file with several languages in it was not researched.

## What the direction does not yet cover

The experiments found these to matter, and page 1 does not mention them. None conflicts with it.

1. **What the tree contains.** Eight kinds of part came out of six independent designs and thirty
   years of research ([page 4](./04-what-a-description-says.md#the-parts-a-description-is-made-of)).
   That is a tested starting vocabulary.
2. **What the application publishes**, and how a description is checked against it.
3. **Who owns which text**, and how translations travel.
4. **Who writes the realisers**: each application, or a shared library per toolkit
   ([page 10](./10-open-questions.md#questions-about-direction)).
5. **What a realiser is obliged to do**: keep what a person is typing, keep reading order, show a
   problem at its field, confirm an irreversible action itself.

## An implementation sequence to test

One possible order, offered as a suggestion. Each step is small and each produces something that
later steps need.

1. **Write down the tree** as data types in the core crate: the parts, the kinds of value, and
   what a realiser receives. No syntax yet.
2. **The builder**, which is nearly free once the tree exists, since it is the tree's
   constructors.
3. **One text syntax and its parser**, producing the same tree. The measurements on
   [page 8](./08-syntax.md) give a starting point.
4. **The C wrapper and one binding**, with a version number, consumed by one real realiser in a
   toolkit that is not Rust.
5. **A WebAssembly spike**, since it is the one part of the proposed layout nobody has tried.

Expressions, scripting, translations, and the application's contract can each be added to that
skeleton afterwards. Each was needed by at least one of the three cases in the fifth experiment
and none by all three: the profile card needed only the contract, and member registration needed
no scripting. So none has to come first.
