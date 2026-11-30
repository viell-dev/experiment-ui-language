# 2. The idea and its vocabulary

This page defines the parts of a semantic interface and records how the experiments changed the
design.

## The idea

A user interface is described by **what it means**: the things a person can read, the things they
can change, the things they can do, and how those depend on each other. The description names no
widgets, positions, sizes, colours, or fonts.

An application reads the description and builds its own native interface from it, in its own
toolkit and its own style. The same description loaded by a Qt application, a GTK application,
and a web page gives three interfaces that each look like the application they are in.

## Who decides what

| Stated in the description | Decided by the application |
| --- | --- |
| What is there: groups, text to read, values to read, values to change, things to do | Which control shows each of them |
| What kind each value is: a whole number from 1 to 30, one of three options, a duration | How that kind is entered and displayed |
| How things depend on each other: this exists only while that is true; this cannot be done now, and why | Whether an unavailable thing is greyed out, annotated, or announced |
| The words people read, and their translations | Arrangement, spacing, colours, fonts |
| What an action is for | How a dangerous action is confirmed, where buttons go, which key activates them |
| | How it all maps to the platform's accessibility interface |

## The pieces

The five experiments used different words for the same things. This report uses one set.

| Term | Meaning | Other names used in the experiments |
| --- | --- | --- |
| **Description** | What an author writes: source text in some syntax, or the calls a program makes to build the same thing | |
| **Author** | Whoever writes a description. Often not one of the application's developers | |
| **Host** | The application that loads descriptions and presents them. It supplies values and carries out actions | Application |
| **Contract** | What a host publishes for descriptions to use: values that can be read, values that can be changed, actions, events, and how far it trusts what it loads | Host contract, offer |
| **Tree** | The checked, structured form of a description. A program can traverse it as plain data. | Model, loaded form, outline |
| **Realiser** | The renderer that turns a tree into controls in one toolkit | Renderer, adapter, target |
| **Surface** | One running interface built by a realiser. It holds some state of its own, such as text that has been typed but not yet submitted | |
| **Runtime** | A shared library that does everything between the description and the realiser: parsing, checking, holding state, computing values, choosing translations | Engine, compiler plus session |
| **Event** | Something a person did, sent back from the surface: an edit, a press | |

## The flow

```text
  author writes                    shared, written once                 per toolkit
 ┌─────────────┐   parse or    ┌──────────────────────────┐  tree   ┌──────────────┐
 │ description │──────────────▶│ runtime: check, hold     │────────▶│ realiser     │──▶ native
 │ (text/code) │    build      │ state, compute, translate│◀────────│ (Qt, GTK, …) │    interface
 └─────────────┘               └────────────▲─────────────┘ events  └──────────────┘
                                            │ values, actions, refusals
                                     ┌──────┴──────┐
                                     │ host        │  publishes a contract
                                     │ application │
                                     └─────────────┘
```

The [architecture companion] shows the flow with example data.

Two properties of this flow matter throughout the report:

- **The tree is the meeting point.** Everything an author writes ends up as a tree, and a
  realiser only ever sees a tree. The syntax an author used does not reach the realiser.
- **The realiser is the only part that knows a toolkit.** Everything to its left can be written
  once and shared between hosts in different programming languages.

## How the experiments changed the design

The prototypes left styling and layout in the application. The description vocabulary evolved
as the experiments exposed different requirements.

| Starting proposal | Outcome | What the experiments showed |
| --- | --- | --- |
| Each application picks the control, the grouping, the emphasis, and the ordering | **Held** | Tested with twenty presentation targets across the five experiments, from a simulated lock-screen notification to four native toolkits. The same group became a libadwaita preferences group, a Qt group box, an egui collapsing header, and an HTML section, with no hint in the source |
| A pipeline with an intermediate structure that other languages consume | **Held** | Every experiment produced a tree as plain data. C++, C#, Python, Rust, and JavaScript programs consumed one |
| Hints such as primary, secondary, destructive, warning, compact, large, required, read-only, disabled | **Changed** | Words that state a consequence or a fact survived: `destructive`, `warn`, `secret`. Words that state rank or size did not: `primary`, `compact`, `large`. "Disabled" became a stated requirement with a reason |
| A layout vocabulary: stack, row, grid, split, spacer, fill, grow, ratios | **Dropped** | No experiment needed a layout word. Grouping and reading order were enough. One case is untested: content whose arrangement is itself the meaning, such as a seating chart |
| Accessibility carried by meaning and mapped by each application | **Held, weakly verified** | Labels, descriptions, problems, and announcements are all in the tree. No screen reader has been run against anything |
| Symbolic references to things the host owns: actions, bindings, schemas, icons | **Changed** | Actions and bindings became the contract. Schemas became kinds the contract declares. Icons were deferred |
| Input semantics: value type, domain meaning, formatting, validation, a preferred editing control | **Changed** | Value kinds with ranges and units proved central. A "preferred control" was never needed: every realiser chose from the kind |
| Reusable components and imports | **Mostly untested** | No experiment combines descriptions. A kind of value can be packaged and reused, which is the one form of reuse that was built |
| HTML first, then other targets to check portability | **Held** | The early prototypes used HTML, text, and simulated terminal, chat, and notification surfaces. Later experiments added GTK, Qt, egui, and Avalonia. |
| Four candidate syntaxes: XML, YAML-like, indentation, braces | **Changed** | Three were built and measured on identical content. See [page 8](./08-syntax.md) |
| No runtime and no behaviour in the description | **Changed** | Held for four experiments, which only bound to what the application already offered. The fifth found that real third-party interfaces need computation, and located a line: see [page 6](./06-logic-text-trust.md#logic-three-levels) |

## Where this sits among other approaches

Research on generating interfaces from models has a standard way to say how abstract a description
is: the Cameleon Reference Framework, which has four levels.

| Level | What is described | This project |
| --- | --- | --- |
| Tasks and concepts | What people are trying to do. No interface yet | Two experiments reached up to here: a request to a person, and an application's settings |
| Abstract interface | Units of interaction that do not depend on a device: enter a value, choose among values, read a value, trigger something | **Where the language sits** |
| Concrete interface | Widgets and arrangement for one kind of device: a dropdown, a two-column form | Deliberately not written at this level. Most existing UI formats are |
| Final interface | Running code in one toolkit | What every realiser produces |

The practical meaning: the language sits one level above where HTML, QML, XAML, and most UI
description formats sit. That is what leaves the choice of widgets to the application, and it is
also why the approach has a ceiling. [Page 9](./09-prior-art.md) covers the history.

[architecture companion]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/architecture.html
