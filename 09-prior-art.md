# 9. Prior art

Researchers and platform designers have long described interfaces at a level above individual
widgets. This chapter compares that work with the five prototypes and reports a small survey of
third-party interfaces. AI agents conducted seven exploratory surveys in November 2026. The
public papers, specifications, and documentation linked here let readers check the individual
comparisons. The examples establish that an approach exists. The surveys provide limited evidence
about how widespread it is.

## Model-based UI research tried this repeatedly

| System | What it describes | Public source |
| --- | --- | --- |
| UIML | An interchange structure with a vocabulary defined for a target toolkit or another application domain. | [OASIS committee specification](https://docs.oasis-open.org/uiml/v4.0/uiml-4.0.html) |
| Cameleon and the W3C Model-Based UI Working Group | Distinct models for tasks, abstract interaction, concrete interaction, and the final interface. W3C published the abstract model as a Working Group Note. | [Abstract User Interface Models](https://www.w3.org/TR/abstract-ui/) |
| MARIA | A model with abstract interaction types and separate refinements for desktop and voice. | [W3C working group submission](https://www.w3.org/wiki/images/3/36/MARIA.pdf) |
| XForms | Controls for selection, entry, output, ranges, secrets, and actions, with rules such as relevance and validity on the data. | [XForms 1.1](https://www.w3.org/TR/xforms11/) |
| Personal Universal Controller | Appliances described through typed state, commands, groups, and dependencies. | [Appliance Specification Language](https://www.cs.cmu.edu/~jeffreyn/controller/specification.html) |
| SUPPLE | Device constraints and an optimisation problem that chooses a rendering for an abstract interface. | [Gajos and Weld, 2004](https://kgajos.seas.harvard.edu/papers/supple-iui04.pdf) |
| Naked Objects and Apache Causeway | An interface derived from a domain model, with a customisable viewer in Causeway. | [Apache Causeway background and theory](https://causeway.apache.org/userguide/3.1.0/background-context-and-theory.html) |

Entering, selecting, reading, and triggering recur across these designs. XForms also shows how
one statement of relevance can guide the renderer and the form's data model. The prototypes
adopted similar units and used dependencies to derive pacing in the request case.
[XForms 1.1](https://www.w3.org/TR/xforms11/),
[Description vocabulary](./04-what-a-description-says.md#state-dependencies-not-steps-or-visibility-rules).

Myers, Hudson, and Pausch identified learning cost, predictable output, and limits on what a
tool can express as recurring concerns in UI tooling. The prototypes suggest testing rendering
with a real consumer early and including an escape hatch for parts that need hand design.
[Past, Present and Future of User Interface Software Tools](https://www.cs.cmu.edu/~amulet/papers/futureofhci.pdf).

Naked Objects illustrates the cost of deriving a whole interface from application data.
Pawson's thesis flags the loss of room for hand design. Apache Causeway combines a generated
interface with a customisable viewer. A small semantic surface could take the same approach
by allowing the host to render specialised parts itself.
[Naked Objects thesis](https://causeway.apache.org/docs/2.0.0/_attachments/Pawson-Naked-Objects-thesis.pdf),
[Apache Causeway background](https://causeway.apache.org/userguide/3.1.0/background-context-and-theory.html).

## Interfaces described over a wire, mostly as widgets

| Format | What a sender describes | Public source |
| --- | --- | --- |
| Server-driven UI | Layout and components that an application already knows how to display. | [DivKit documentation](https://divkit.tech/docs/en/) |
| Adaptive Cards | Card content and actions. Authors can supply action styling or move actions into a secondary menu in supported clients. | [Adaptive Card action options in Teams](https://learn.microsoft.com/en-us/microsoftteams/platform/task-modules-and-cards/cards/cards-format) |
| Slack Block Kit | Blocks, elements, and buttons with optional primary or danger styling and confirmation. | [Block Kit button](https://docs.slack.dev/reference/block-kit/block-elements/button-element/) |
| A2UI | A tree of components selected from a catalogue supported by the receiving client. | [A2UI documentation](https://a2ui.org/) |
| MCP form elicitation | A schema for a small set of typed values that the client presents and returns. | [MCP elicitation, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation) |

A component catalogue gives a host a place to restrict what can render. A language can further
restrict how a sender influences a decision. The request prototype leaves the choice of emphasis
to the presenter. This matters because presentation affects outcomes. In a controlled study of
consent banners, moving rejection off the first page increased consent by 22–23 percentage
points. The result concerns consent banners and motivates testing decision surfaces directly.
[Nouwens et al., 2020](https://arxiv.org/abs/2001.02479).

A source can describe the purpose of an action. A client still needs its own trust decision when
it relies on that information. MCP treats tool annotations as untrusted when the server itself is
untrusted. The guest prototype used a similar principle by taking the consequence of a host
action from the host's contract.
[MCP tool annotations](https://modelcontextprotocol.io/specification/2025-11-25/server/tools).

## Deployed systems where a host presents third-party interface in its own style

| System | What the platform provides | Public source |
| --- | --- | --- |
| Raycast | Extensions use host-provided forms, lists, detail views, and actions. The extension platform works on macOS and Windows. | [Raycast extension API architecture](https://www.raycast.com/blog/how-raycast-api-extensions-work), [Raycast for Windows](https://www.raycast.com/blog/raycast-for-windows) |
| VS Code | Extensions can contribute tree items, settings, and other workbench surfaces. Webviews support custom interfaces. | [Extending the workbench](https://code.visualstudio.com/api/extension-capabilities/extending-workbench), [Webview API](https://code.visualstudio.com/api/extension-guides/webview) |
| Shopify checkout | Checkout extensions use a platform component library and a worker-based execution model. Shopify has migrated the component bridge while retaining these host-controlled surfaces. | [Checkout UI extensions](https://shopify.dev/docs/api/checkout-ui-extensions/latest), [Migration to Remote DOM](https://shopify.engineering/upgrading-checkout-blocks-app-to-polaris-web-components) |
| Atlassian Forge | UI Kit components follow Atlassian's design system. Custom UI uses an iframe where the extension point supports it. | [UI Kit](https://developer.atlassian.com/platform/forge/ui-kit/), [Custom UI](https://developer.atlassian.com/platform/forge/extend-ui-with-custom-options/) |
| Stripe Apps | Extensions compose Stripe's UI components for surfaces inside its dashboard. | [Stripe UI components](https://docs.stripe.com/stripe-apps/components) |
| CarPlay and Android for Cars | Apps provide data and behaviour for platform templates aimed at tasks such as navigating or choosing items from a list. | [Apple CarPlay](https://developer.apple.com/documentation/carplay), [Android for Cars App Library](https://developer.android.com/training/cars/apps/library) |
| Home Assistant | Selectors let a configuration specify inputs such as entities, areas, durations, and locations. | [Home Assistant selectors](https://www.home-assistant.io/docs/blueprint/selectors/) |
| Argos for GNOME Shell | A script describes menu entries with text output and the shell displays them. | [Argos output format](https://github.com/p-e-w/argos) |

Raycast is evidence that a single platform can carry many extensions across operating systems
while keeping its component contract. Shopify's component migration shows how a change in that
contract or its encoding can still impose work on extension authors.
[Raycast for Windows](https://www.raycast.com/blog/raycast-for-windows),
[Shopify's Remote DOM migration](https://shopify.engineering/upgrading-checkout-blocks-app-to-polaris-web-components).

Independent hosts have shared narrower protocols with a defined answer, such as a file path
from the desktop file chooser or values from an MCP elicitation. MCP Apps also specifies a
different route for richer interfaces, rendering an HTML application inside a sandboxed frame.
The survey found recurring use of host-owned component sets and narrowly scoped cross-host
tasks. It found no clear case of broad adoption of a general meaning-level UI language across
independently governed applications.
[XDG Desktop Portal File Chooser](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.FileChooser.html),
[MCP elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation),
[MCP Apps specification](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx).

Android Slices is an example of a framework for surfacing app content outside the app that
was deprecated. A format needs a receiver with a reason to maintain the integration.
[Android SliceProvider reference](https://developer.android.com/reference/android/app/slice/SliceProvider).

## How other systems attach logic

| System | Logic mechanism | Where a host or general-purpose language enters |
| --- | --- | --- |
| QML | JavaScript expressions and property bindings. | The expression language is JavaScript. [QML property binding](https://doc.qt.io/qt-6/qtqml-syntax-propertybinding.html) |
| Slint | Typed expressions, reactive bindings, and pure functions. | Callbacks can connect to host code. [Slint language reference](https://docs.slint.dev/latest/docs/slint/) |
| XAML | Data bindings with paths and converters. | .NET converters, commands, and validation. [WPF data binding](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/) |
| XForms | XPath expressions and declarative actions. | The host can provide extension functions. [XForms 1.1](https://www.w3.org/TR/xforms11/) |
| Adaptive Cards | Data binding, repetition, and conditional display in templates. | Card actions go back to the client. [Template language](https://learn.microsoft.com/en-us/adaptive-cards/templating/language), [Renderer requirements](https://learn.microsoft.com/en-us/adaptive-cards/rendering-cards/implement-a-renderer) |
| CEL | Expressions for predicates and transforms. | The embedder supplies types, functions, and resource limits. [CEL in Kubernetes](https://kubernetes.io/docs/reference/using-api/cel/) |
| Power Fx | Spreadsheet-style formulas and event-driven behaviour formulas. | A host exposes operations the formulas can call. [Power Fx overview](https://learn.microsoft.com/en-us/power-platform/power-fx/overview) |
| A2UI | Data binding and function calls defined by the client. | The client owns the functions it supports. [A2UI documentation](https://a2ui.org/) |

The survey found a recurring set of needs: typed local state, derived values, validation with
messages, conversion between stored and edited values, event handlers, and timers. Re-evaluation
is easier to reason about when expressions have no side effects. An expression can still be
expensive. Kubernetes applies cost limits to CEL instances both before and during evaluation.
[CEL cost limits](https://kubernetes.io/docs/reference/using-api/cel/).

## Embedding and containing author code

| Runtime | What the host can control |
| --- | --- |
| Lua | Libraries made available to the script, instruction hooks, and allocation through a host-provided allocator. [Lua 5.5 manual](https://www.lua.org/manual/5.5/manual.html) |
| Luau | A restricted standard library, execution interrupts, and memory allocation through the embedding API. [Luau sandboxing](https://luau.org/sandbox/) |
| QuickJS | Memory use and interruption through runtime limits and callbacks. [QuickJS manual](https://bellard.org/quickjs/quickjs.html) |
| WebAssembly | Imports, linear memory, and runtime controls. Component interfaces can generate typed bindings, and scripts need a compiled form. [Wasmtime security](https://docs.wasmtime.dev/security.html), [Component Model](https://component-model.bytecodealliance.org/) |
| Extism | A WebAssembly plugin system with host SDKs in several languages. [Extism overview](https://extism.org/docs/overview/) |

The exposed host API and enabled libraries determine what a script can do. Resource limits
address how much work it can do. Figma's account of changing its plugin sandbox to a JavaScript
engine compiled to WebAssembly illustrates the engineering involved in that boundary.
[Figma plugin sandbox design](https://www.figma.com/blog/how-we-built-the-figma-plugin-system/).

## Shipping one implementation to hosts in many languages

| Approach | What it shares | Main cost |
| --- | --- | --- |
| C ABI | A library that languages can call in-process. [Tree-sitter](https://tree-sitter.github.io/tree-sitter/), [SQLite C interface](https://www.sqlite.org/c3ref/intro.html) | Language bindings and ownership rules |
| Generated bindings | A Rust core with interfaces generated from annotated APIs or definitions. [Diplomat](https://github.com/rust-diplomat/diplomat), [UniFFI](https://mozilla.github.io/uniffi-rs/), [cbindgen](https://github.com/mozilla/cbindgen) | Generator coverage and API design |
| Adapters for a shared tree | A neutral data representation translated by platform adapters. [AccessKit](https://github.com/AccessKit/accesskit) | Mapping each toolkit or platform |
| Separate process | A protocol that any participating language can implement. [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) | Lifecycle, asynchrony, and communication overhead |
| WebAssembly | A compiled module that runs inside compatible hosts. [WebAssembly Component Model](https://component-model.bytecodealliance.org/) | Toolchains, runtime size, and crossing the host boundary |

AccessKit is a structural analogue. It accepts an accessibility tree and maps it to platform
accessibility APIs. The experiment sent a semantic description to a renderer that builds an
interface. A C ABI can share the data-processing core in-process. The isolation of untrusted
author logic is a separate design decision. [AccessKit](https://github.com/AccessKit/accesskit),
[Runtime boundary measurements](./05-how-it-runs.md#what-made-the-boundary-small).

## Translations that authors ship

| Format | Relevant capability |
| --- | --- |
| Unicode MessageFormat 2 | Allows selection on multiple arguments and lets each locale organise a message around its grammar. [Unicode MessageFormat](https://unicode.org/reports/tr35/tr35-messageFormat.html) |
| Fluent | Allows localised messages to have different structures and choice rules. [Project Fluent](https://projectfluent.org/) |
| GNU gettext | Supports message catalogues and language-specific plural forms. [ngettext manual](https://man.archlinux.org/man/core/gettext/ngettext.1.en) |

The prototype follows a common division of responsibility. Extensions ship their own text and
translations. The runtime selects a translation and formats typed values. RFC 4647 defines a
lookup algorithm for progressively trying less-specific language tags. A remaining design
question is whether values formatted inside a fallback sentence should follow the reader's
locale or the sentence's locale.
[RFC 4647](https://www.rfc-editor.org/info/rfc4647/),
[Prototype text handling](./06-logic-text-trust.md#text-has-three-owners).

## What real third-party interfaces need


A survey of **50 popular third-party interfaces** from six ecosystems (Raycast, VS Code, KDE
Plasma and GNOME Shell, Home Assistant, browser extensions, desktop widgets), selected using each store's popularity measure.
The counts describe the selected sample, and categories may overlap.

**What they are made of:**

| | Of 50 |
| --- | ---: |
| Generic parts only | 12 |
| Need a domain-specific kind of value | 31 |
| Need something specially drawn | 11 |
| The look itself is the point | 14 |
| **Would be acceptable in the host's own style** | **29** |
| Partly acceptable | 14 |
| Not acceptable | 7 |

**The domain-specific kinds, by how often they appear:**

1. **Picking a live object from a catalogue the application owns** (about 20): an entity, an
   assignee, a channel, an interpreter, a sensor, a display. Often with search and favourites.
2. Colours (9).
3. Files and paths (about 6).
4. Dates, times, durations, and schedules (about 5).

**What needs drawing:** charts dominate. A time-series chart and a meter would cover about half
of the items that need something drawn.

**The logic they carry:**

| | Of 50 |
| --- | ---: |
| Calls outside services: network, files, processes | 38 |
| Reacts to events or timers | 28 |
| Derived values and formatting | 19 |
| Input checking | 5 |
| Heavy computation, never inside the interface | 5 |
| No author logic at all | 2 |

Most author logic is getting data, behind the interface. Setting that aside, roughly 20 of 50 need
any author code at the interface itself, and that code is mostly formatting and templates.

**Where authors have full freedom, do they use it?** In desktop customisation, yes: the look is
the product. In browser extension popups, mostly no: six of eight use the freedom only for
branding around ordinary switches, counts, and lists.

**Where hosts restrict authors, what do they work around?** One VS Code extension ships a whole
webview for a configuration form. The example suggests that a missing form surface can
drive authors toward a custom renderer.

**Limits of this survey.** Some classifications relied on the agents' familiarity with the
items. The survey did not inspect screenshots. Popularity measures varied across stores, and
popular listings provide little information about the rest of each ecosystem. The counts are
exploratory tallies from a selected sample. An item-by-item dataset is unavailable here.

## Consequence has more than one axis, and platforms already model that

Apple's notification actions distinguish destructive actions, actions that require
authentication, and actions that open the app. Android distinguishes semantic action types from
authentication requirements. GNOME's design guidelines discuss reversibility and suggest undo
when it provides a better experience than a confirmation. These precedents support describing
the action's effect, whether it can be undone, and whether the person must be deliberately
present.
[Apple notification action options](https://developer.apple.com/documentation/usernotifications/unnotificationactionoptions),
[Android notification actions](https://developer.android.com/reference/android/app/Notification.Action.Builder),
[GNOME dialog guidelines](https://developer.gnome.org/hig/patterns/feedback/dialogs.html).

## Toolkits already act on a few roles, and accessibility interfaces point the other way

A toolkit can act on a role it already understands. Qt's dialog button box arranges buttons
using roles and platform conventions. Similarly, SwiftUI adapts a form's presentation across
platforms. The experiments explored using this kind of variation throughout a small surface.
[Qt QDialogButtonBox](https://doc.qt.io/qt-6/qdialogbuttonbox.html),
[SwiftUI Form](https://developer.apple.com/documentation/swiftui/form).

Accessibility APIs provide names for interaction meaning. ARIA defines roles and states that
user agents map to platform accessibility APIs. Windows UI Automation describes components by
patterns such as invocation, selection, and ranged values. These standards describe the
semantics of an interface for assistive software. A semantic description could supply some of
the same information before rendering, while the rendering still needs accessibility testing.
[WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/),
[Core Accessibility API Mappings](https://www.w3.org/TR/core-aam-1.2/),
[Windows UI Automation control patterns](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-controlpatternsoverview).

## Settings

| Idea | Related practice |
| --- | --- |
| A typed schema drives a settings editor. | VS Code configuration contributions declare types, defaults, and descriptions. [VS Code configuration contributions](https://code.visualstudio.com/api/references/contribution-points#contributes.configuration) |
| Options, environment variables, and help come from one declaration. | The clap derive API defines command-line options and help, with an environment-variable option. [clap derive](https://docs.rs/clap/latest/clap/_derive/) |
| The interface explains where a setting came from. | Git can show a value's origin and scope. [git config](https://git-scm.com/docs/git-config) |
| A project file's authority is limited. | Git has protected configuration scopes. VS Code restricts some settings in workspaces with limited trust. [Git protected configuration](https://git-scm.com/docs/git-config#SCOPES), [VS Code Workspace Trust](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust) |
| Applications avoid secret values in command-line arguments. | Other processes on a system can sometimes read arguments or environment variables. [CWE-214](https://cwe.mitre.org/data/definitions/214) |

Dials combined these ideas. The setting's type governs every input surface, and the source of
a value helps determine whether it may change a capability. The demonstration also exposed a
missing piece: it needed a real credential store to handle secret settings appropriately.
[Settings experiment](./03-experiments.md#3-dials-one-description-of-settings-every-interface-derived).

## Contributions explored in the prototypes

The underlying techniques have precedents in typed abstract controls, declarative
dependencies, data trees sent to adapters, host-owned styling, and typed settings schemas.
The prototypes explored how to combine those techniques with four more specific choices.

- Let the requester state consequence while the receiving application decides visual emphasis.
- Tie questions to outcomes so each presenter can derive when to ask them.
- Derive which configuration layers can set a value from what capability it grants.
- Compare notations by injecting mechanical faults into equivalent source files.

These are findings about the explored designs and starting points for comparison with earlier
work. The surveys were exploratory and did not establish novelty.
