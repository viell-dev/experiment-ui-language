# 5. How it runs

This page collects what the experiments found about the **machinery**: what crosses between a
description and an application, what can be shared between applications, and what each side has
to keep. Most of it comes from the fifth experiment, which built a shared runtime and four hosts.

[Page 4](./04-what-a-description-says.md) covers vocabulary. [Page 6](./06-logic-text-trust.md)
continues with logic, text, and trust.

## The tree is the language. The notation is replaceable

Six designers wrote six languages that look nothing alike on the page: indented lines, YAML,
braces, flat statements, a program in Python, and screens of fixed shapes. Every one of them has
two layers:

1. Something an author writes.
2. Under it, a **plain tree of meaning** that the host consumes, with a few events going back.

The designers called the second layer the loaded form, validated semantic nodes, a typed data
representation, the live outline, and typed snapshots. None of the differences in the first layer
reach a host.

The prototype was built around the second layer and fed the same tree three ways:

| Fed by | Example |
| --- | --- |
| A description with no logic | The profile card |
| A description with expressions, or with author logic beside it | Member registration; the sleep timer with a Lua script |
| A program that builds the whole tree | The sleep timer again, as a Lua program that sends the tree |

The sleep timer was written the second and third ways, and **one test suite passes for both**.

This is the most direct evidence in the project for treating a parsed language and a programmatic
builder as two front doors to one thing.

## What crosses the boundary

**To the realiser: a tree.** Each part has a stable id, words already in the person's language,
a value, whether it is available, and any problem with it. A field looks like this:

```json
{
  "id": "new_member/fee", "is": "field", "label": "Årsavgift",
  "kind": {"is": "money", "currency": "SEK"},
  "text": "349,50", "value": {"minor": 34950, "currency": "SEK"},
  "problem": null, "required": true, "enabled": true,
  "owner": "person", "suggested": "350 kr"
}
```

The realiser chooses a control from `kind`, shows `problem` at the field, and uses `id` to keep
focus and typed text in place when the tree changes.

**Back from the realiser: four kinds of event.**

| Event | Meaning |
| --- | --- |
| Edit | The person entered this text, or this value |
| Reset | Go back to the suggestion or the starting value |
| Press | The person activated an action |
| Need | Show another window of a long list |

**To the host application: requests.** Perform this action with these arguments; write this
value. The host answers yes, or no with a sentence, or no with a problem for a named argument,
which the runtime then shows at the field that argument came from.

Nothing that crosses names a widget, a position, or a colour.

## The host publishes a contract, and a description is admitted or refused

All six designs, without being told to, had the host publish **a typed contract**: what can be
read, what can be changed, what can be done, what happens, and how far each place in the
application trusts what it loads. Five made it a document of its own. The sixth sends it as the
first message.

```text
offer registry 1

read members : list of Member          -- a value a description can read
cell note : text                       -- a value it can also change
act addMember(name: text, identity: text, kind: MemberKind, fee: integer)
  consequence changes
act follow
  labelled host                        -- the host words this action itself
presenter waveform                     -- something only this host can present

profile admin                          -- one place in the host, and what it allows there
  allows drafts, expressions, kinds, acts
  limit parts 800
```

A description is checked against the contract **before anything is shown**. This step is called
admission, and five of six designs made it all or nothing:

- A description states what it needs in its first lines. The runtime works the needs out itself
  as well, and refuses a description that understates them. So a reviewer can read what a
  description needs from its first lines.
- A description that needs something the host lacks is refused whole, or falls back only where its
  author wrote a fallback.
- **No host guesses.** What a description does when something is missing is decided before it
  runs.

For the sleep timer this gave three behaviours from one package: the full timer where the host
runs Lua, the same timer with logic compiled into the host where it does not, and a reduced panel
that says "The sleep timer cannot run in this player" where no logic can run at all.

## A host is a realiser and a binding. Everything else was shared

| | Lines |
| --- | ---: |
| **The runtime, shared by every host** | **5,606** |
| Core: notation, admission, drafts, the tree | 2,625 |
| Standard expressions | 1,194 |
| Locales, messages, reading and writing typed values | 1,025 |
| The C boundary and a command-line tool | 351 |
| Values and kinds | 302 |
| Running Lua | 109 |

The runtime is one Rust library: 2.7 MB with Lua and 1.8 MB without. It was used from C++, C#,
Python, and Rust. A binding for one language is about 100 lines, written once.

| Host | Language and toolkit | Realiser, for any description | The application and its binding |
| --- | --- | ---: | ---: |
| Community website | Python, server-rendered HTML | 371 | 446 |
| Music player and phone app | Rust, egui | 605 | 1,017 for two applications |
| Music player | C++, Qt Widgets | 1,065 | 710 |
| Member registry | C#, Avalonia | 586 | 387 |

In the fourth experiment, where there was no shared runtime, each realiser was 1,300 to 2,000
lines, because each also held what the runtime now holds: drafts, checking, text.

**Identical runs ended in identical state.** Twenty-three scripted runs were each performed
through the real controls of every host of their case. In every one, the admission, the
description loaded, and the application's final state equalled the reference.

**A realiser needs toolkit-specific work.** Four builders implemented one from the protocol
document. Sharing an adapter across applications that use the same toolkit remains an open
option. The checks exercised behaviour in each host. Human usability remains untested.

## What made the boundary small

The boundary between the runtime and a host is **fifteen C functions that exchange JSON text**. A
separate early measurement compared ways of crossing it:

| Method | Host | Lines specific to the boundary | One change plus a snapshot |
| --- | --- | ---: | ---: |
| Same process, no boundary | Rust | 0 | 1.0 µs |
| Shared library, C boundary | C++ | 6 | 2.7 µs |
| Shared library, C boundary | C# | 18 | 3.2 µs |
| Shared library, C boundary | Python | 17 | 11.7 µs |
| Separate process, JSON lines over pipes | Python | 12 | 26 µs |

For scale, one frame at 60 Hz is about 16,700 µs. The measurement sent a small placeholder tree
after every change and excluded rendering costs. It gives a baseline for interface calls.
Application-sized trees and long lists need their own measurements, with techniques such as
windowing or sending changes as candidates.

Four decisions kept it small.

- **The runtime owns no thread and no clock.** The host tells it that time passed. Every toolkit
  has its own timer and its own rule about which thread may touch widgets, so a runtime that
  called back from its own thread would need a different integration per toolkit.
- **Everything crosses as JSON text.** There are no structure definitions to keep in step per
  language.
- **One ownership rule.** A string the runtime returns is freed by the runtime.
- **One thread, and no calling back in.** Every call is made from the thread that owns the
  interface. When the runtime asks the host for something, the host answers and returns before it
  calls the runtime again. Logic compiled into the host that receives a command remembers it and
  acts once the event that caused it has returned.

Lessons learned the hard way:

- **Ship the binding for each language. Do not leave it to each host.** The same mistakes turned
  up in Python and C#: a returned string copied and its pointer lost, a callback object collected
  while the runtime still held it, a boolean with a different default size.
- **A boundary with several implementations on the far side needs a version from its first day.**
  One change to the runtime added empty entries to every part of the tree and broke two finished
  hosts. The hosts' tests showed it at once. The runtime's own tests did not.
- **Not tried: WebAssembly.** The same runtime was never compiled for a browser.

## The surface keeps some state of its own

Some things on a screen belong to neither the description nor the application: what has been
typed but not submitted, the reason given for a refused edit, an action waiting for confirmation,
which row is selected, where focus is.

Every interactive realiser holds this somewhere. Toolkits that keep widget objects alive hold most
of it in the widgets. The toolkit that redraws every frame had to build small tables for it,
because a text field rebuilt from fresh data every frame would erase each keystroke.

The description should say nothing about how this state is kept. It needs one rule, which all six
paper designs included without being asked:

> **What a person is typing is kept apart from the value. Text that cannot be understood never
> becomes a value, and an update never overwrites what is being typed.**

## Check on the receiving side, with one set of rules

A realiser is a client and cannot be trusted to have checked anything. In every experiment after
the first, one implementation of the rules sat between the presenters and the application: an edit
from a Qt spin box, a GTK row, and an egui field met the same checks and the same wording.

This is also why there is **one implementation**. The first experiment kept two compilers, in
Python and JavaScript, in step and recorded that as a cost. Every later experiment kept one, and
other languages consumed its output.

There is a known hole in this. Native controls enforce ranges on their own: a person can never
even propose 31 nights from a spin box whose maximum is 30. So the shared check, and its shared
wording, is never reached from that control. Two builders found this in the fourth experiment and
a third, working separately, found it again in the fifth.
