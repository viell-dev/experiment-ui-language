# Visual examples

[Back to the report](../README.md)

These captures show screens produced by the prototypes. Select a capture for the full-size
image. The [HTML companion pages](#html-companions) include source listings, additional
screenshots, and diagrams.

## One packing list, four renderings

All four renderings use the same packing-list description. libadwaita puts items in rows with
the names as titles. Qt puts them in a table with a Remove action for the selected row.
egui gives each item a Remove action and keeps the Add item form on the main surface. The HTML
renderer produced static snapshots. [Experiment and test results](../03-experiments.md#4-bench-the-same-description-in-three-native-toolkits).

| GTK 4 with libadwaita | Qt Widgets |
| --- | --- |
| [![Trip packing in GTK, with item rows beneath a progress bar.](img/bench-gtk-initial.webp)](img/bench-gtk-initial.webp) | [![Trip packing in Qt, with a table of items and a separate Remove control.](img/bench-qt-initial.webp)](img/bench-qt-initial.webp) |

| egui | HTML snapshot |
| --- | --- |
| [![Trip packing in egui, with a grid and an inline Add item form.](img/bench-egui-initial.webp)](img/bench-egui-initial.webp) | [![Trip packing in HTML, with item checkboxes and an inline form.](img/bench-html-initial.webp)](img/bench-html-initial.webp) |

| State | GTK | Qt | egui | HTML |
| --- | --- | --- | --- | --- |
| An item already exists | [Add item dialog](img/bench-gtk-refused.webp) | [Add item dialog](img/bench-qt-refused.webp) | [Error in the inline form](img/bench-egui-refused.webp) | [Error snapshot](img/bench-html-refused.webp) |
| Clearing needs confirmation | [Confirmation alert](img/bench-gtk-confirm.webp) | [Confirmation with affected items](img/bench-qt-confirm.webp) | [Confirmation modal](img/bench-egui-confirm.webp) | [Confirmation snapshot](img/bench-html-confirm.webp) |
| The list is empty | [Empty state and toast](img/bench-gtk-cleared.webp) | [Empty state and status bar](img/bench-qt-cleared.webp) | [Empty state and status text](img/bench-egui-cleared.webp) | [Empty state snapshot](img/bench-html-cleared.webp) |

## Screens, requests, and settings

- **Screens.** An XML description and a web renderer sit side by side in the
  [system monitor capture](img/screens-showcase.webp).
- **Ask.** The same deployment approval request appears in a web form, chat, a terminal, and
  a simulated lock-screen notification. [Request capture](img/ask-showcase.webp).
- **Dials.** A single schema gave the settings page, config-file templates, command-line options,
  environment variables, and reference documentation the same types, defaults, and explanations.
  The browser companion includes the schema, the CLI help, and the config diagnostics.
  [Settings experiment](../03-experiments.md#3-dials-one-description-of-settings-every-interface-derived).

## Extensions inside their hosts

| Example | Captures |
| --- | --- |
| Sleep timer | [Qt with a waveform](img/guest-qt-idle.webp), [egui with a progress fallback](img/guest-egui-idle.webp), [Qt countdown](img/guest-qt-counting.webp), [egui countdown](img/guest-egui-counting.webp) |
| Sleep timer fallbacks | [Reduced panel when the host disallows the session](img/guest-qt-fallback.webp), [English strings with German duration formatting](img/guest-qt-german-reader.webp) |
| Member registration | [Avalonia confirmation that distinguishes the host's warning from the extension's text](img/guest-avalonia-confirming.webp) |
| Profile card | [Server-rendered web card](img/guest-web-card.webp), [phone-width egui card](img/guest-phone-card.webp), [web card refused for trying to rename a site action](img/guest-web-hostile.webp) |

[Guest experiment and cases](../03-experiments.md#5-guest-interface-written-by-someone-else).

## HTML companions

Open the [companion index] or choose a page below. To browse a local copy offline, open
`visuals/index.html` in your browser.

- [Architecture] · data flow, ownership, message shapes, and package layout
- [Packing list] · full description and four renderers at four points in the workflow
- [Extension hosts] · the sleep timer, registration form, and profile-card cases
- [First three experiments] · a screen, a request, and a settings schema
- [Syntax] · three notations, the full fault-injection charts, and six grammar examples

[companion index]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/index.html
[architecture]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/architecture.html
[packing list]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/four-toolkits.html
[extension hosts]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/guest-hosts.html
[first three experiments]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/early-experiments.html
[syntax]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/syntax.html
