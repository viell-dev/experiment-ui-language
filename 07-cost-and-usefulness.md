# 7. What it costs and where it is useful

The fifth experiment measured the implementation cost of one shared runtime and compared
four implemented versions of a sleep-timer extension.

## What it costs an application to adopt

| Piece | Written | Size in the fifth experiment |
| --- | --- | --- |
| The runtime | Once, shared by every host | 5,606 lines; a library of 1.8 MB, or 2.7 MB with Lua |
| A binding | Once per programming language | About 100 lines |
| A realiser | Once per toolkit | 371 to 1,065 lines. Without a shared runtime, as in the fourth experiment, 1,300 to 2,000 |
| The contract and the code behind it | Once per application | 387 to 1,017 lines in the examples |

The designers' own estimates for writing a host from nothing, with no shared code, were 3,500 to
6,000 lines: "a few weeks for one developer".

The shared runtime is written once. Each realiser needs toolkit-specific work, with a direct
effect on the result people use. [Runtime breakdown](./05-how-it-runs.md#a-host-is-a-realiser-and-a-binding-everything-else-was-shared).

## A description is not reliably shorter than writing the thing directly

| The same sleep timer | Lines an author writes |
| --- | ---: |
| Paper design D, the most compact | 115 |
| **As a web widget: markup, style, script, two languages** | **126** |
| As a program that sends the tree, with translations | 147 |
| Paper design A | 149 |
| **As a native Qt plugin** | **173** |
| As a description with a Lua session, a fallback, and translations | 190 |
| Paper designs B, C, E, F | 202 to 260 |

Whatever this is good for, it is not a reliable saving in lines. The two forms that were built
and run, at 147 and 190 lines, are both longer than the web widget, and one is longer than the
native plugin. Only one paper design is shorter than both. Lines are also a poor measure of
effort: nothing here measured how hard each was to write.

What differs is what the author did not have to write, and what the result can do:

| | Web widget | Qt plugin | Description |
| --- | --- | --- | --- |
| Runs in | A host with a web view | That one application | Every host of that application's contract, in any toolkit |
| Looks like the host | Only if the author imitates it, and keeps up | Yes | Yes, by construction |
| Accessible names | The author's work | The author's work | From the labels a description must have |
| Translations | Written and selected by the author's code | The toolkit's machinery, per plugin | Files, selected and formatted by the runtime |
| What it may do | Whatever the frame's sandbox allows | Anything | What the host grants in that place, known before it loads |
| Can be refused before it runs | No | No | Yes |

## Where it is useful, and where it is not

This is the fifth experiment's answer to its own question.

**Not as a universal interface language.** A description is written for one application's
contract. The sleep timer ran in two players because both implemented the same contract, and
would not run in a third with different names for the same things. Designers said so
independently, and the research found no counter-example.

What is portable is the description across **the toolkits, platforms, and future versions of one
application**, and the runtime, the notation, and an author's knowledge across all applications.

**Not as a reliable saving for authors.** See the table above.

**As something an application adopts so that other people can add to it: yes, in a narrow band.**
The band is settings, forms over an application's data, small panels, cards, and content from
people the application does not trust. Inside it, four things held:

1. An application can load strangers' interface **without running their code**, with the limits
   known before anything loads.
2. The host can enforce presentation conventions, supply accessible names, and keep extension
   text available for translation. The quality depends on what the author and renderer supply.
3. Several hosts can share parsing, checking, expression evaluation, and localisation.
   [Runtime prototype](./05-how-it-runs.md#a-host-is-a-realiser-and-a-binding-everything-else-was-shared).
4. The host can reuse a description across different toolkits or platforms when the contract
   and required capabilities remain available.

**The conditions under which that is worth anything:**

- **It needs hosts before it has authors.** The value has to be visible to an application
  developer first: an extension system they do not have to design.
- **The realiser affects the quality.** The experiments built a separate one for each toolkit.
- **Twenty-one of the 50 interfaces surveyed were judged only partly suitable or unsuitable
  in the host's style.** When standard parts are insufficient, a specialised host renderer or
  a web view can give an extension more room.

Each designer was asked where their design should not be used.

- **All six** named interfaces whose look or direct manipulation is the product: games, drawing
  and design tools, waveform editors, branded pages.
- **Several** named dense expert tools, where the arrangement is the design: a mixer, a timeline,
  an IDE.
- **Two** named one application with one toolkit. "A single host and a single toolkit. With
  nothing to port to, the abstraction only costs." And: "One host and one toolkit with no
  third-party authors: the indirection buys nothing."

The last point bears directly on using the language for an application's own interface; see
[page 11](./11-direction-and-evidence.md). The other four did not
address that case.
