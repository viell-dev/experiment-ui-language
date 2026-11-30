# 1. Design direction

An application could accept a description of part of its interface and render that description
in its own toolkit and style. A description states what people can read, enter, and do. The
application supplies the data and operations, and its renderer chooses the controls and layout.
This is a design explored by prototypes. [Chapter 11](./11-direction-and-evidence.md) weighs
each proposal against the results.

## Two uses for a shared interface model

| Use | What it would give the application |
| --- | --- |
| **Loadable interfaces** | Extension or widget authors can add a panel, form, or card using the host's published capabilities and UI conventions. |
| **Parts of the application's own interface** | The application could describe settings or forms once and render them through several toolkits or across a toolkit migration. |

In both uses the description author trades control over appearance and arrangement for
consistency in the host. The extension case also gives the host a place to set permissions.
The experiments cover small surfaces. They leave navigation, composition, and application-scale
authoring open.

## One model with a parser and a builder

The shared interface model is a **semantic tree**, a hierarchy of typed nodes such as groups,
fields, and actions. A text parser and a programmatic builder can both produce that tree.
The parser can expose a raw syntax tree for tooling and a checked model for rendering. A builder
can use ordinary control flow to assemble a description from data at run time.

The following pseudocode shows two ways to create the same group. The notation is illustrative.

```js
const parsed = describe`
  group preferences "Preferences"
    field notifications boolean "Show notifications"
`;

const built = group("preferences", "Preferences", [
  field("notifications", "boolean", "Show notifications"),
]);
```

A text description can be inspected before any general-purpose author code runs. A builder runs
as code, so it fits an application's own implementation or a plugin with permission to execute.
It can also emit a static tree for a less trusted host to validate.

## A portable core

One candidate is a Rust library for parsing, validation, expression evaluation, and localised
values, with separate wrappers for two kinds of consumer.

| Package | Role |
| --- | --- |
| Core library | Rust data types, parser, builder, and runtime |
| C interface | A C application binary interface (ABI), the calling convention used by many languages to call compiled libraries |
| WebAssembly interface | A build for browsers or applications that embed a WebAssembly runtime |

A single Rust crate could also build several library forms, for example with
`crate-type = ["rlib", "cdylib", "staticlib"]`. Separate wrappers let the Rust API and
the external interfaces evolve as distinct packages. The experiments tested the C route with
hosts in four programming languages. WebAssembly remains a proposal.

## Optional behaviour

An application can expose state and actions for a static description to reference. Pure
expressions extend that model with calculations such as a suggested fee. An optional script or
host implementation can handle state transitions, timers, and other effects. The experiments
ran one timer with Lua and with equivalent Rust logic inside a host. Hosts without either could
show an explicit reduced panel.

Text and script might live in separate files or in separate blocks of one file. A single-file
format would need a section the host can inspect by itself so it can check requirements before
running anything. Neither a single-file format nor its editor tooling was prototyped.

The [architecture companion] shows the data flow and proposed
package boundaries in more detail.

[architecture companion]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/architecture.html
