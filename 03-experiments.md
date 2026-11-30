# 3. The five experiments

Five experiments were built between 28 and 29 November 2026. Each described a different kind of
interface under the same rule: say what the interface means, and let whatever presents it decide
how.

This page says what each one was and what it showed. The findings that cut across them are on
pages [4](./04-what-a-description-says.md), [5](./05-how-it-runs.md),
[6](./06-logic-text-trust.md), and [7](./07-cost-and-usefulness.md).

The examples on this page show the descriptions and what the prototypes produced. The
[visual examples](./visuals/README.md) include screenshots and side-by-side comparisons.

## At a glance

| | 1. Screens | 2. Ask | 3. Dials | 4. Bench | 5. Guest |
| --- | --- | --- | --- | --- | --- |
| Describes | Screens bound to live application state | One request a program sends to a person | An application's settings | Screens with records and actions that take inputs | Interface written by someone other than the application |
| Question | Can a small vocabulary describe working screens without widgets or layout? | Can very different presenters each derive their own pacing and safety? | Can every settings interface come from one description? | Can native toolkits build a description in their own idiom? Which notation costs least? | Can this be useful, and not only work? |
| Presented by | HTML, plain text | Web form, chat, terminal, lock-screen notification | Settings page, config files, command line, environment variables, reference docs | GTK 4 with libadwaita, Qt Widgets, egui, static HTML, plain text | Qt Widgets, Avalonia, egui, server-rendered HTML |
| Syntax | XML | Indentation | Braces | All three, giving one tree | Indentation; six paper designs in six grammars |
| Built in | Python and JavaScript | JavaScript | JavaScript | Python, C++, Rust | Rust runtime; hosts in C++, C#, Rust, Python |

The first three were built in sequence. Their screenshots are in the
[early experiments companion]. The fourth was built to test what they left open.
The fifth followed a critical review of the first four, which is described
[below](#5-guest-interface-written-by-someone-else).

## 1. Screens: a small vocabulary for working interfaces

**What it was.** An XML vocabulary of eighteen elements for one screen: named regions, values to
read, values to edit, actions, and feedback. A compiler checked a description and produced a tree
as JSON. An HTML realiser built live controls from it, and a text realiser printed it.

```xml
<screen version="1" label="Reading list">
  <section label="Saved items">
    <list label="Queue" bind="queue.items"/>
  </section>
  <section label="Now reading" visible-if="queue.has_current">
    <value label="Current item" bind="queue.current"/>
  </section>
  <section label="Browse queue" purpose="navigation">
    <actions>
      <action label="Open next" call="queue.next" priority="primary"
              enabled-if="queue.has_items"/>
      <action label="Clear queue" call="queue.clear" effect="destructive"
              enabled-if="queue.has_items"/>
    </actions>
  </section>
</screen>
```

The description names values such as `queue.has_current`. The host computes them. The contract
between the two was five calls: read a value, write a value, ask whether an action can run, run
it, and subscribe to changes.

**What it showed.**

- **Grouping and order were enough structure.** The same XML was laid out side by side on a wide
  page, stacked in a narrow one, and indented in text. No layout word was needed.
- **Values people read differ by how they are interpreted.** A percentage with known bounds, a
  plain value, and an ordered list each needed their own word, because the difference changes what
  a person understands.
- **A missing value must never look like a real one.** A zero for an unavailable measurement looks
  like an idle processor. Every later experiment kept this rule.
- **A value that changes is not a message to announce.** A meter that updates many times a minute
  and a one-off "sample taken" need different treatment, or a screen reader announces every
  sample.
- **Editing and invoking are different.** Changing a value proposes a new value for one thing.
  Running an action asks the host to do something that may change several.
- **Conditions as values the host computes** gave conditional behaviour with no expression
  language at all.
- **A fallback is worth having even where the capability exists.** A diagram fell back to
  equivalent prose both when images were switched off and when one image could not be resolved.
  Images were symbolic names that the host resolves from a registered set, so a name typed into
  the source cannot become a file path or a network address.

**Limits.** Only HTML was interactive. Two compilers, in Python and JavaScript, had to be kept in
step, which was recorded as a cost and never repeated. Both compilers knew the image vocabulary,
so the fallback test did not cover skipping an extension a compiler has never heard of.
Translation used a key beside every label, which the fifth experiment later found to be the
wrong ownership.

## 2. Ask: one request, four kinds of presenter

**What it was.** A program needs one decision from a person and does not know whether they are at
a terminal, in a chat, on a web page, or looking at a lock screen. An Ask file states the question
once.

```text
request deploy-approval
  title "Deploy {service} {version} to production?"
  from "Release pipeline"
  expires 30m then hold

  ask rollout "How should it roll out?"
    one-of
      option canary "Canary first"
      option all "Everyone at once"
    suggest canary
    for deploy

  decide
    outcome deploy "Deploy"
    outcome hold "Hold" safe
```

Every presenter returned the same response document, which the requesting program checked again
before acting.

**What it showed.**

- **Stating which answers matter for which outcome was enough to derive pacing everywhere.** The
  one line `for deploy` says the rollout question only matters if the person chooses to deploy.
  From it the terminal and chat derived "decide first, then ask the details", the web form derived
  a second stage, the notification derived which outcomes need nothing typed, and the validator
  derived which answers a response may contain. No authored "step" would have produced all of
  those.
- **The weakest presenter is the strictest test.** A notification has room for a title, one line,
  and a few buttons. Everything it shows had to be derivable from stated meaning.
- **"The person did not answer" is three situations**: they declined, they swiped it away for
  later, or nobody was there. A bare `timeout` cannot tell them apart, so expiry must name the
  outcome it takes, and the compiler refuses an expiry that would take a destructive one.
- **Whoever is asking is not neutral.** A coding agent asking permission wants a yes. So the
  language gives the asker no way to mark an answer as primary or recommended. Presenters derive
  emphasis from consequences instead.
- **Collecting a secret is a capability of the presenter.** Chat transcripts are stored and
  shared, so the chat presenter never collects a secret. Because the question that needs the
  secret was tied to one outcome, chat could still complete the other outcomes, and handed off
  to another presenter only when the person chose the one that needs it. Refusing any request
  that contains a secret would have been simpler and much less useful.
- **Error messages are where the language is learned.** Writing `button` or `primary` produced the
  reason the word is absent and what to write instead.

**Limits.** No delivery over a real network. No request answered by several people.

## 3. Dials: one description of settings, every interface derived

**What it was.** A typical tool exposes one setting in five places: a settings page, a config
file, a command-line option, an environment variable, and the documentation. Each is usually
written by hand. A Dials file states each setting once.

```text
group serve "Development server" {
  setting port: integer 1024..65535 = 8080 {
    label "Port"
  }
  setting debounce: duration 0s..10s = 200ms {
    label "Wait before rebuilding"
    advanced
  }
}

group scripts "Build scripts" {
  setting run: boolean = false {
    label "Run build scripts"
    grants "running commands from the project"
  }
}
```

From it came the settings page, a documented config-file template per layer, `--help` and option
parsing, environment variables, reference docs, and an explanation of where each value came from.

**What it showed.**

- **Deriving everything from one source removes a class of inconsistency.** The option, the
  environment variable, the file key, and the docs cannot disagree about a name, a range, or a
  default.
- **Who wrote a value is part of its meaning.** People run tools inside projects they did not
  write. `grants "running commands from the project"` states once that this setting gives
  something away, and from that a project file is refused the key, with the reason, in every
  interface.
- **Units belong to the value.** `debounce = 300` is refused everywhere with the same explanation
  that a bare number is ambiguous.
- **A setting that currently has no effect should stay visible and say why.** Hiding it makes a
  file that sets it look broken.
- **A description can be right while one presenter is not good enough.** The language can say
  `secret`; the demo's settings page still stored one in plain text because it had no better
  store.

**Limits.** A config file is a stretch of the word "interface". The fifth experiment's review
questioned whether this and Ask belong to the same language as screens at all.

## 4. Bench: the same description in three native toolkits

**What it was.** The first three experiments left the central claim untested: only HTML and text
had ever built a screen. Bench went back to screens, added collections of records, and was built
by three toolkits of different kinds. Each toolkit realiser was written by a separate builder who
was told to follow the toolkit's own conventions and not imitate the others.

```text
screen packing "Trip packing"

  group trip "Trip"
    edit trip.nights integer 1..30 "Nights"
      unit "nights"
    edit trip.bag one-of "Bag"
      option carry-on "Carry-on only"
      option checked "Checked bag"

  group contents "Packing list"
    show progress number 0..100 "Packed"
    records items "Items"
      key id
      name what
      empty "Nothing on the list yet."
      show what text "Item"
      edit packed boolean "Packed"
      do remove "Remove"
    do add "Add item" main
      take what text "Item"
    do clear "Clear the list" destructive
      about "Removes every item. This cannot be undone."
      requires items.any "The list is already empty."
```

The [packing-list companion] shows all four renderings.

**What it showed.**

- **The central claim held for these toolkits.** Each realiser builds any valid tree at run time.
  Eleven scripted interactions, performed through each toolkit's real controls, reached the host
  with identical results through all three.
- **The freedom was used.** Records became rows with the name as title in libadwaita, a table with
  a Remove button beside it in Qt, and a grid with a button per row in egui. An action's inputs
  went into a dialog in two toolkits and stayed in place in the third. A description that had said
  "button in each row" or "dialog" would have been wrong for at least one of them.
- **Records need two facts beyond their fields: a key and a name.** The key gives a record an
  identity that survives updates, and every toolkit mapped it onto its own mechanism. The name is
  how people refer to a record: "Remove Passport?".
- **Declaring inputs on the action replaced forms.** A form is the inputs of one action. Declared
  there, the host needs no draft state, and each toolkit puts the inputs where its conventions
  say.
- **A reason attached to every requirement gave each toolkit something to show.** A disabled
  control that does not say why is a dead end.
- **One contract worked as function calls and as messages**, for toolkits that keep widget objects
  alive (retained mode: GTK, Qt) and for one that redraws everything each frame (immediate mode:
  egui).
- **What three careful builders each had to guess marks what is missing.** Whether a range is a
  hard limit, when an edit is sent, how many decimals a number has, what a "no value" control
  looks like, what a destructive action affects. See [page 10](./10-open-questions.md).
- **Three notations were measured on identical content.** See [page 8](./08-syntax.md).

**Limits.** Two example screens. The Qt and egui realisers were only run without a display. The
vocabulary and all three briefs came from one session, so the builders' agreement is three
readings of one document.

## 5. Guest: interface written by someone else

**Why it was run.** A review of the first four experiments found that they tested the easy half
of the idea:

- Every description bound to values and actions the application already offered. None had to
  bridge a difference between what the application holds and what a person works on.
- The three "syntaxes" of the fourth experiment were three notations for one grammar.
- Implementation methods, proper localisation, scripting, and components the application provides
  were not explored.
- Each experiment was built knowing the ones before it, so "four experiments agree" was one line
  of thought checked four times.

The fifth treats the author as a **guest** of the application: a plugin or widget author, or a
person customising something. The question changed from "can it work?" to "can it be useful?".

**What was done.**

| Step | What |
| --- | --- |
| Six paper designs | Written from one neutral brief by separately briefed designers on four different AI models, who saw neither the earlier experiments nor each other. Four were free. Two were each told to argue for a shape the others had rejected: a program that builds the tree, and a fixed set of task-shaped screens |
| Three research surveys | Where this pattern is already deployed; how other systems attach logic and ship runtimes; what 50 popular third-party interfaces consist of |
| A prototype runtime | One shared Rust library, built around what the designs agreed on, to test what they disagreed on |
| Three cases | A sleep timer in a music player that trusts its plugins; member registration with a Swedish identity number in a registry that runs no author code; a profile card on a site that trusts its author little. Plus ten hostile cards |
| Four hosts | Qt Widgets in C++, Avalonia in C#, egui in Rust, server-rendered HTML in Python, each written by a separate builder from the protocol document alone |
| Two baselines | The same sleep timer written directly as a web widget and as a native Qt plugin |

An excerpt of the profile card description follows.

```text
guest 1
for profile 1
language sv
needs links

outline
  say "Hej! Jag tecknar fåglar och skriver ibland om gamla kartor."
  group facts
    fact profile.post_count
      label host@post_count
    fact profile.joined
      label host@joined
  group elsewhere
    label "På andra ställen"
    list l in links key l.to
      link l.to
        label l.label
  action follow
    does profile.follow()
```

The [extension hosts companion] shows the three cases across four hosts.

**What it showed.** Each of these is expanded on pages [5](./05-how-it-runs.md),
[6](./06-logic-text-trust.md), and [7](./07-cost-and-usefulness.md).

1. **The language is what crosses to the host, and the notation is replaceable.** All six designs
   end in the same thing: a tree of meaning, and a few events going back. The prototype fed that
   tree from a description and from a program, and one test suite passed for both.
2. **A host is a realiser and a binding. Everything else was shared.** The runtime is about 5,600
   lines, used from four programming languages. A realiser is 370 to 1,070 lines.
3. **Expressions covered the registration form.** The form ran without a general-purpose
   author script. The sleep timer used separate logic for time, state transitions, and effects.
4. **Extension worked in the three ways tried**: a new kind of value as a package, something only
   the host can present with the author's fallback, and whatever the application publishes.
5. **Text has three owners**: the author's words, the host's words, and content nobody may
   translate.
6. **Trust came from what a description cannot say**, checked before anything is shown. Nine of
   ten hostile cards were refused whole and the tenth had its bad links removed.
7. **The line counts overlapped.** The two implemented semantic forms were 147 and 190 lines.
   The web widget was 126 and the native Qt plugin 173. Six paper designs ranged from 115 to
   260 lines for the timer.

The experiment supports small extensions that conform to one application's contract. The
[implementation comparison](./07-cost-and-usefulness.md#where-it-is-useful-and-where-it-is-not)
shows the trade-offs for hosts and authors.

**Limits.** No person outside the experiment wrote a description. No host was used by hand; every
run was scripted and headless. Actions answer at once, where real ones finish later. There is no
navigation between surfaces.

## What was verified

All checks were automated. None involved a person using an interface.

| Experiment | Automated checks | Not verified |
| --- | --- | --- |
| 1. Screens | 12 compiler tests; 10 browser tests in headless Chromium | Any interactive realiser besides HTML |
| 2. Ask | 23 unit tests; 9 browser tests driving every example through all four presenters | Real delivery over a network |
| 3. Dials | 10 unit tests, including a real program run as a subprocess; 5 browser tests | A real credential store |
| 4. Bench | 25 language tests; 11 scripted runs through each of GTK, Qt, and egui, checked against the application's final state | Qt and egui on a real desktop |
| 5. Guest | 100 runtime tests; 23 scripted runs, each through every host of its case; both baselines | Use by hand; actions that finish later |

No screen reader was run in any experiment. Only Chromium was used for HTML.

## How the experiments were made

AI coding agents worked from written briefs in November 2026. The first three experiments were
sequential. Separately briefed agents implemented the toolkit renderers in the fourth experiment
and the hosts in the fifth. The six designs in the fifth experiment used four AI models. Those
designers had a common brief and worked without seeing the earlier prototypes or each other's
work. The assigned arguments for two of the six designs are described above.

The lead agent reran every test suite and inspected the screenshots. A separate agent checked
selected report claims against the prototypes, correcting eleven errors or overstatements and
five omissions. The review sampled the findings. Agreement among these implementations is
evidence about a shared brief, with possible correlation between models and methods.

[early experiments companion]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/early-experiments.html
[packing-list companion]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/four-toolkits.html
[extension hosts companion]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/guest-hosts.html
