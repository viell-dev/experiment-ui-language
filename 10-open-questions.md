# 10. What is still unknown

Nothing in this project is settled. This page collects what was never tested, the gaps the
experiments exposed, and the choices on which independent designers disagreed.

## Never tested

These are the largest holes in the evidence. Each one could change a conclusion elsewhere in the
report.

| Not tested | Why it matters |
| --- | --- |
| **A person outside the experiments writing a description** | The cost of learning the language is unknown, and the research history says that cost decides adoption |
| **A person using any of the interfaces by hand** | Every run was scripted and headless. Whether the results are pleasant to use, or merely correct, is unknown |
| **A screen reader** | Accessible names were set everywhere and checked through toolkit interfaces where possible. Nothing was run with assistive technology. Accessibility is one of the main arguments for the approach |
| **Actions that finish later** | Every action in every experiment answered at once. Real ones go over a network and finish later, and nothing in the boundary can represent that. Every designer flagged it |
| **Navigation** | One description is one surface. Nothing moves between screens |
| **Composition** | No experiment combines descriptions, includes one in another, or defines a reusable component. Reusable components and imports remain open |
| **A whole application** | The largest description that was built and run, with its logic and translations, is under 200 lines. Paper designs reached 401. Nothing approaches the size of an application's own interface |
| **WebAssembly** | The shared runtime was only ever built as a native library |
| **Arrangement that is itself the meaning** | A timetable, a seating chart, a timeline. The one case where layout words might be semantic |
| **Editor tooling** | No syntax highlighting, completion, or diagnostics in an editor was built |
| **Other browsers** | Only Chromium was used for HTML |

## The best-attested gaps

Two gaps were found independently by different builders, in different experiments. Nothing else in
the project has been confirmed that way.

**A control enforces a range itself, so the shared check is never reached.** A spin box with a
maximum of 30 will not let a person type 31. The shared rule, and its shared wording, is never
seen from that control. The description does not say whether a range is a hard limit the realiser
may enforce, or a rule to be checked and explained.

**Numbers have no stated precision or step.** A spin control for a decimal needs a fixed number
of places, and nothing says how many. Builders chose two.

## Gaps in the vocabulary

What several careful builders each had to guess marks where a description says too little.

| Gap | Where it came from |
| --- | --- |
| **Picking a live object from a catalogue the application owns** | The commonest domain-specific need in real third-party interfaces, in about 20 of 50 surveyed. No experiment has it |
| **A time-series chart** | Half of the real interfaces that need something drawn would be covered by a time-series chart and a meter. The meter exists: a value with known bounds, which realisers drew as a level bar or a progress bar. A chart does not |
| **Consequence as several facts**: what is destroyed, what is affected, whether it can be undone, whether it needs deliberate presence | Three toolkit builders guessing what "Clear the list" affects; a deploy that should not be one tap away; platform guidelines preferring undo to confirmation |
| **When an edit is sent** | Each toolkit realiser chose its own moment: Return, losing focus, an apply button, every step |
| **A control state for "no value"** | Switches, check boxes, and spin controls always show a value. Each realiser improvised |
| **Where the main action applies** | Two toolkits have a default action only inside a dialog, and one has none. Outside a dialog it became a style |
| **Selection** | Qt's convention is that an action on a record acts on the selected row. The description has no notion of selection |
| **Which field of a record is its headline, and how dense a row should be** | Found by two builders in two experiments: every row layout is a guess |
| **Which end of a measurement is good** | A level bar colours as if more were better. True for "Packed", false for "CPU usage" |
| **Several fields that together are one stored value** | An address held as one text and edited as several fields. Two paper designs had a construct for it; the prototype does not |
| **How a label and a record's name combine** | "Remove Passport" was built by joining two strings, and word order differs between languages |
| **Hints meant for one realiser only** | Short command-line flags, access keys. Every existing system keeps some per-target override |
| **Who vouches for a piece of text** | A requester's stated reason is shown with the same authority as the facts around it |
| **Secrets** | One contract sent a secret's current value to the realiser in every update. A secret should be write-only, with the state saying only whether one is set |
| **Old versions and unknown parts** | What a host does with a description written for a newer version of the language. Only partly covered, by declared needs and fallbacks |

## Gaps in the boundary

Found by host builders working from the protocol document alone, and left unfixed:

| Gap | Found in |
| --- | --- |
| The host's own confirmation needs a verb, and the only verb available is the author's label | Qt |
| Nothing says where focus goes when the focused part disappears | Qt |
| A missing translation shows its key to the person | Qt |
| Confirmation is the host's word that it asked. The runtime cannot tell which thing the person agreed to | Avalonia |
| A long list is scrolled in pixels by the toolkit and in item numbers by the runtime, so the host estimates heights | Avalonia |
| On a page with no script, every edit is a full page load, so suggestions arrive a page late | Website |
| Messages for the person are handed over once, which a web request has to work around | Website |
| Long lists are filtered by expressions over every item. With 50,000 members an update took 14 to 106 ms. A query the host runs, which four designers asked for, was not built | Runtime |

Fourteen other findings from the same builders were fixed during the experiment, which is its own
lesson: a protocol document is not finished until someone who did not write it has built against
it.

## Where independent designers disagreed

Each row is a real choice. Six designers were given the same brief, and these are the points on
which they did not converge.

| Choice | Positions taken |
| --- | --- |
| **Does the language contain logic?** | Standard and always present. Standard, in optional levels. Standard, as optional modules. None, logic is a script beside the description. None, logic is the whole program |
| **Who can supply a new kind of value?** | Anyone, bundled with the description. Only the host. The author, as a library in their own programming language |
| **Timers and continuous change** | Declared in the language. A service with clean-up. Ordinary code |
| **Long lists** | Filtered by expressions over the whole list. The host runs the query. The program supplies rows on request |
| **Whose conventions write a number inside an author's sentence?** | The reader's. The sentence's language. The sentence's language with the reader's region |
| **What happens when something is missing?** | One rule: whatever depends on something missing is missing too. Ordered variants of the whole description. Refuse, with explicit optional parts. Adapt at run time |
| **How much say over appearance?** | None. A shared set of named choices the host may ignore. An importance hint |
| **Words in place or in a separate file?** | A key into a separate file (five designs). Written in place in the source language, with the thing's name as the key (one design, and the most compact) |

The prototype took one position on most of these, recorded on
[page 6](./06-logic-text-trust.md). It did not show the others to be wrong.

## Worked-out answers that exist only on paper

Each of the six designers answered seven hard questions about their own design. Almost none of
these answers was built. They are kept here because they are worked-out starting points for
problems the experiments left open. Letters name the designs, as on [page 8](./08-syntax.md).

**A description needs a kind of value the host does not have.**

- If the kind travels with the description as a package, nothing is lost (A, D). Otherwise the
  description is refused before anything is shown (B, C, F).
- D adds a softer path: the field falls back to plain text under the host's own label, and
  everything computed from it goes missing with it. An author who finds unchecked entry
  unacceptable marks the field as needed, and the host declines instead.
- "The registry still refuses a wrong number. It was always the real check." (D)

**The host runs no author logic.**

- No design shows a half-working timer. The description is refused whole, or a reduced variant
  the author declared is loaded.
- A host that refuses author _code_ can still run a standard rules engine, since rules are data
  the engine interprets (D).
- The host could build the feature itself and publish it as actions and values that a static
  description binds to (E).

**The reader's language is one the author did not ship.**

- All six: the author's words fall back to the nearest shipped language, then the author's
  default. Plural rules follow that language. Numbers and dates follow the reader. Content is
  untouched.
- Each message is written wholly in the language it resolved to, so a sentence stays consistent
  inside itself (D, E).
- A message missing from one shipped language falls back on its own, and tooling warns about the
  gap when the description is loaded (A).
- Nobody translates on the author's behalf. A host may offer machine translation, labelled as its
  own (D).

**Published data changes while a person is typing.**

- All six: what is being typed is never overwritten, values that are only read refresh at once,
  and a suggestion follows its source only while the person has not touched the field.
- Mark the field "changed elsewhere" and let the realiser show or offer the new value (A, D).
- A write is made against the revision it was based on. On a conflict the edit is kept and the
  host offers to reload or reapply (C).
- When an action answers late: success resets only a draft that has not changed since, and an
  error names the revision that was submitted (C).
- If the thing a confirmation is about changes, the confirmation is void and is asked again (F).
- Number every edit, and ignore problems computed before the latest one (E).
- If the focused item of a list disappears, focus moves to its neighbour and the change is
  announced (A).

**A list has 50,000 entries.**

- All six: the realiser asks only for the rows it is showing, and rows have stable keys.
- Recognise filter and sort expressions of a known shape and hand them to the host as a query
  (A). Or make narrowing and ordering declarations that name a field, which a host's own store
  can run, instead of a predicate it would have to call 50,000 times (D).
- Replies to a query that has since changed are discarded (C, F).
- If the host cannot run the query a description needs, refuse the description. Do not quietly
  download the whole list (C).

**The host is a watch, or speaks and listens.**

- All six: nothing in a description is visual, so no description has to change. Groups become
  pages or spoken topics, fields become questions, actions become commands, and a confirmation
  is spoken with what it affects.
- A mark of importance decides what a small screen shows first (A, D, E).
- A countdown is spoken on request or at milestones, not continuously (D, E).
- A host that cannot convey a required input or a consequence safely on that surface must make
  the action unavailable there (F).
- The honest limit, from C: the design "promises meaning, not equal convenience across
  modalities". A long form is still long when spoken.

**The description was written for a newer version of the language.**

- All six: a different major version is always refused, in the host's own words, before anything
  runs.
- Within a major version: later versions only add, every construct is tagged with the version
  that introduced it, and an unknown construct is handled like any other missing extension (A).
- The designs disagree on an unknown property. A ignores it if it is optional. D never does,
  "because it might change meaning", and allows only advisory wishes to be ignored, so future
  advisory features must arrive as wishes.
- The meaning of an existing construct never changes; a changed meaning gets a new name. An older
  host is then "never wrong about what it shows, only incomplete" (D).

## Questions about direction

These are choices about what the project is, which the evidence informs but does not decide.

**Who writes a realiser?** Either each application writes its own, or a toolkit gets one shared
realiser library that applications customise. The experiments built generic realisers of 370 to
2,000 lines that handle any description. The second option makes adoption far cheaper, and it
needs an answer to "how does an application adjust a realiser it did not write?".

**How much does the host's contract standardise?** A description is written for one application's
contract and runs nowhere else. Common contracts for common kinds of application (a music player,
say) would make descriptions portable between applications, and nothing like that was explored.

**What is the way past the ceiling?** The research history says generated interfaces have a low
ceiling and that practitioners rejected tools with no way past it. The prototype's answer is a
presenter the host writes, with the author's fallback. Some deployed systems provide a web view for cases the host's components cannot cover. Others
keep the vocabulary closed.

**Which interfaces is it for?** The fifth experiment named a band: settings, forms over an
application's data, small panels, cards, and content from people the application does not trust.
Whether the project accepts that band or pushes against it changes most other choices.
