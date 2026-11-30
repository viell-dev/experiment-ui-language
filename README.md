# Semantic UI Language

Can an extension describe what someone can read, edit, and do, and let the application decide how
to present it? Five small prototypes explored that question using web, desktop, and text
interfaces.

Consider a packing list. The following excerpt declares a trip length and an action that empties
the list. The application supplies the values and implements the action. The renderer chooses the
controls and asks for confirmation under the application's policy.

```text
screen packing "Trip packing"
  group trip "Trip"
    edit trip.nights integer 1..30 "Nights"
      unit "nights"
  group contents "Packing list"
    do clear "Clear the list" destructive
      about "Removes every item. This cannot be undone."
      requires items.any "The list is already empty."
```

GTK showed packing items as stacked rows. Qt used a table with an action for the selected row.
egui used a grid with actions on each row. The three desktop implementations reached the same
application state in eleven scripted interactions. A fourth renderer produced a static HTML
view. [Compare the four renderings](./visuals/README.md#one-packing-list-four-renderings).

## What the experiments found

- **Small extensions can fit their host's interface.** Grouping, reading order, typed values, and
  actions were enough for the tested settings, forms, panels, and cards. Each renderer could
  choose its own controls and arrangements.
- **A structured model can outlast its notation.** Three text notations produced the same data
  tree. A later prototype fed the same runtime from a text file or from code that built the tree.
  A shared Rust runtime served hosts in C++, C#, Python, and Rust.
- **The host defines what an extension can do.** It publishes the values and actions available
  in each surface, checks descriptions before displaying them, and owns the wording of its own
  actions. In the profile-card prototype, nine of ten policy-violation cases were rejected
  wholesale. One rendered with disallowed links suppressed.
- **The likely value is consistency and control across a host's surfaces.** The two implemented
  semantic versions of a sleep timer took 147 and 190 lines, compared with 126 for a web widget
  and 173 for a native Qt plugin. Each extension depended on an application-specific contract.

The most promising use is a host-defined extension surface for small interfaces. The results
also suggest that an application could reuse descriptions for its own settings and forms across
toolkits. Whole applications, dense expert tools, and interfaces where spatial arrangement carries
meaning remain outside the evidence.

## Read the report

| Chapter | What it covers |
| --- | --- |
| [1. Design direction](./01-direction.md) | Two uses for the approach and a candidate architecture |
| [2. Concepts](./02-concepts.md) | What the author, host, runtime, and renderer each do |
| [3. Five experiments](./03-experiments.md) | What was built, example descriptions, test coverage, and results |
| [4. Description vocabulary](./04-what-a-description-says.md) | Values, actions, grouping, dependencies, and consequences |
| [5. Runtime and host boundary](./05-how-it-runs.md) | The semantic tree, admission checks, interoperability, and measurements |
| [6. Logic, extension, text, and trust](./06-logic-text-trust.md) | Expressions, scripts, localisation, fallbacks, and permission boundaries |
| [7. Cost and usefulness](./07-cost-and-usefulness.md) | Implementation size, authoring comparisons, and limits of portability |
| [8. Syntax](./08-syntax.md) | Three notations under mechanical edits and six proposals for the grammar |
| [9. Prior art](./09-prior-art.md) | Public research, deployed systems, and a survey of 50 extensions and widgets |
| [10. Open questions](./10-open-questions.md) | Untested cases, implementation gaps, and proposals that exist on paper |
| [11. Direction and evidence](./11-direction-and-evidence.md) | Which design choices the results support and which require further work |
| [Visual examples](./visuals/README.md) | Prototype screenshots, architecture diagrams, and side-by-side examples |

## Evidence and authorship

AI agents designed and built the prototypes, ran the automated checks, surveyed existing work,
and authored this report. The separately briefed designs and renderers provide multiple
implementations of a shared brief. The figures and outcomes are observations from those
prototypes. This repository contains the report, examples, and screenshots. Re-running the
checks requires the implementations and test harnesses.

The tests were scripted and headless. Human authoring, interactive usability, and assistive
technology use remain untested. The [experiment methods](./03-experiments.md#what-was-verified)
and [survey limitations](./09-prior-art.md#what-real-third-party-interfaces-need) explain how
to read the results.

The report is available under the [MIT License](./LICENSE).
