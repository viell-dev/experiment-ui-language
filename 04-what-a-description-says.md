# 4. What a description should say

This page collects what the experiments found about **vocabulary**: which words belong in a
description and which do not. Pages [5](./05-how-it-runs.md) and [6](./06-logic-text-trust.md)
cover the machinery around it.

Each finding gives the rule, then the evidence. They come from five small experiments and can be
overturned by a sixth.

## The test for every word

One question settled most vocabulary decisions:

> **Can everything that might present this description honour the word?**

A word that only means something in one kind of presenter describes that presenter, not the
interface. `destructive`, `secret`, `one-of`, and a range with a unit meant something to a lock
screen, a config file, a terminal, and four native toolkits. `button`, `checkbox`, `dropdown`,
`primary`, and `placeholder` did not.

## The parts a description is made of

Six designers who never saw each other's work, and never saw the earlier experiments, arrived at
the same set of parts under different names. The fifth experiment's prototype used these eight:

| Part | Meaning |
| --- | --- |
| **Group** | These things belong together |
| **Statement** | Text to read |
| **Fact** | A value to read |
| **Field** | Something a person is asked for |
| **Action** | Something a person can do |
| **Link** | Somewhere to go |
| **List** | Items, each with a stable identity |
| **Host-presented thing** | Something only this host knows how to present, such as a waveform |

The same basic interactions recur in model-based UI research. That makes them a starting point
for a vocabulary. The open questions concern the details needed for different toolkits to use
them. [Prior art](./09-prior-art.md#model-based-ui-research-tried-this-repeatedly).

## Name kinds of value and consequences, never widgets or rank

**Kinds of value.** A description says what a value _is_, and the realiser picks the control:

| Written | Not written | Why |
| --- | --- | --- |
| A boolean | `checkbox`, `toggle`, `switch` | A switch row, a check box, and a `--no-flag` option all show the same value |
| One of several options | `dropdown`, `radio`, `select` | The realiser chooses from the number of options and the room it has |
| A number with a range | `slider`, `spinner` | The range is the meaning |
| A duration, a size, an amount of money | A number with a unit in its label | Units are part of the value. A bare `300` for a delay is ambiguous and was refused everywhere |
| Text that is secret | `password` | Secrecy changes where a value may travel, not only how it is drawn |

A kind can carry how a person works on a value. Two of the six paper designs let a single
`duration` value be asked for in hours and minutes by the host. The other four had the author
declare two integers and add them up. One of the two, design D, was the shortest design in every
case. It also let the host's contract supply fields and labels, so richer kinds are only part of
the reason. The other was not the shortest.

**Consequences.** A description, or the host's contract, says what happens when something is
done. It does not say how to draw attention to it.

| Written | Not written | Why |
| --- | --- | --- |
| `destructive`, irreversible | `danger`, red, `confirm` | "Danger" is a style. How to confirm is each toolkit's own convention: an alert, a second press, typing a name |
| `safe` (nothing changes) | `cancel` | "Cancel" names a gesture |
| `warn` (content that must not be missed) | `color`, `bold` | Colour means nothing in a transcript, a file, or speech |

**Rank is the suspicious case.** `primary` and `recommended` say which choice should look
preferred. Three things were learned about rank:

- When the asker benefits from one answer, rank is a lever for manipulation. The request language
  removed it entirely.
- One rank word survived in the fourth experiment: `main`, defined as "the action this group
  exists to perform", never allowed on a destructive action. Even so, two of three toolkits had no
  native meaning for it outside a dialog, and it ended up as a style.
- Adaptive Cards and Slack Block Kit give authors choices about action emphasis. The request
  prototype explored leaving emphasis with the presenter. [Wire formats](./09-prior-art.md#interfaces-described-over-a-wire-mostly-as-widgets).

## No layout words were needed

In all five experiments, **grouping and reading order** were enough for every realiser to arrange
things sensibly. No description contains a row, column, grid, tab, page, or dialog, and three of
the compilers reject those words with an explanation.

A group says its contents belong together. Tabs, pages, cards, and collapsing sections are ways a
realiser may show a group.

Two limits on this finding:

- **Arrangement that is itself the meaning is untested.** A timetable, a seating chart, a
  timeline. This is the one place layout words might be semantic.
- **It only holds inside a band of interfaces.** A survey of 50 popular third-party interfaces
  found 21 that sell on their look or need something specially drawn
  ([page 9](./09-prior-art.md#what-real-third-party-interfaces-need)).

## State dependencies, not steps or visibility rules

A description says how one thing depends on another. Each realiser derives its own behaviour from
that.

Two kinds of dependency turned out to be different facts and need different words:

| Dependency | Meaning | Example |
| --- | --- | --- |
| **Presence** | While the condition is false, the thing is not part of the interface | A "Now reading" group that exists only while something is being read |
| **Applicability** | The thing stays where it is, cannot be used or has no effect, and **says why** | "Clear the list" stays visible with the reason "The list is already empty." |

The reason is required, not optional. A disabled control that does not say why is a dead end, and
every toolkit tested had somewhere to put the sentence: a subtitle, a line beneath, text beside
the control.

Stating dependencies does more than authored steps could. In the request experiment, one line
saying which answers matter for which outcome gave four presenters four different pacings, and
gave the validator its rules.

## Lists need a key and a name

A collection of records needs two facts beyond its fields:

- A **key** that gives each record an identity that survives updates. Every toolkit has its own
  identity mechanism and all mapped onto it: Qt reconciles table rows by key so selection
  survives, and egui builds its widget ids from the key so that removing one record does not move
  another record's typed text onto its neighbour.
- A **name** that says how people refer to a record. Realisers used it for row titles, for
  confirmations ("Remove Passport?"), and for the accessible names of per-record controls.

Making the name required was right. No realiser had to guess which field identifies a record to a
person.

## A form is the inputs of one action

The first experiment needed a form region, draft values held by the host, an action, a status
value, and id references to attach help and errors. The fourth declared the inputs on the action
itself, and all of that disappeared:

- The surface holds what has been typed.
- The host answers with problems keyed by input name, and each realiser shows the problem at that
  input.
- Each toolkit puts the inputs where its conventions put them: a dialog, in place, or as prompts.

The fifth experiment kept the idea in another form. An action's arguments come from **drafts**
(values that exist only while the interface is open), and the description says which draft a
refusal about each argument belongs to.

## A missing value is shown as missing

Every experiment kept this rule from the first. A zero for an unavailable measurement looks like
an idle processor. An empty string for a value that failed to load looks like an answer.

The rule exposed a gap in native controls: check boxes, spin boxes, and sliders have no state for
"no value", and every toolkit realiser had to improvise one.

## A value can follow a suggestion until the person decides

Five of the six paper designs independently included this: a field shows a suggested value that
keeps updating, until the person changes it, after which it is theirs. The person can return to
the suggestion.

In the member registration case, the membership kind is suggested from the person's age and the
fee from the membership kind. A person who types a different fee keeps it, even when the
suggestion changes underneath.

## Consequence is several facts, and it belongs to the host

Two findings arrived from different directions.

**It is more than one scale.** "Destructive" alone was not enough:

- All three toolkit builders in the fourth experiment had to guess what "Clear the list" affects,
  wrote the same guess, and proposed the same fix: state what is affected.
- GNOME's convention for a reversible removal is to act at once and offer an undo. The description
  could not say that an action is reversible.
- A production deploy destroys nothing, yet should not be one tap away on a lock screen. Apple and
  Android both model "needs the person deliberately present" as a flag separate from
  "destructive".

So consequence is at least: does it destroy something, can it be undone, does it need deliberate
presence, and what does it affect.

**It belongs to the host's declaration of its own action.** Five of the six designers put the
consequence in the host's contract, not in the description. The host knows what its actions do.
An author who is trusted little must not be the one to say "this is harmless". In the prototype,
the host confirms an irreversible action itself, in its own words, and the author can add an
explanation but cannot remove the confirmation.

## Words that were left out, and why that list matters

Three of the compilers kept a table of words that were considered and rejected, between 43 and 67
each. Writing one produced the reason and the replacement as the error message:

```text
mistakes.ask:26:5 error: `button` was considered and rejected. A button is one way to present
a choice. Chat shows quick replies, a terminal numbers the choices, voice reads them out. The
author states the possible outcomes; the target decides how they are offered.
Use: outcome <id> "Label" under decide.
```

The words people reach for first come from UI toolkits, so the error message is the best place to
teach the language. Two details mattered:

- The message must say what to write instead.
- After reporting it, the compiler must still read the rejected word as the thing it stands for.
  Otherwise one familiar word hides every declaration inside it, and the first error the author
  sees is an unrelated one somewhere else.

The tables were written separately and agree. A condensed view:

| Left out | Written instead | Reason |
| --- | --- | --- |
| `button`, `submit` | An action or an outcome | A button is one presentation |
| `checkbox`, `dropdown`, `slider`, `input` | The kind of value | See above |
| `table` | Records with a key and a name | A table is one presentation of records |
| `form`, `dialog`, `modal`, `popup` | Inputs declared on an action | Where inputs appear is the realiser's decision |
| `row`, `column`, `grid`, `tab`, `page` | A group, or nothing | Arrangement belongs to the realiser |
| `step`, `wizard` | Dependencies | Steps fix the pacing for one kind of presenter |
| `hidden`, `show-if`, `disabled`, `readonly` | Presence, or applicability with a reason | See above |
| `primary`, `recommended` | Nothing, or a suggestion on a subordinate question | Rank is a lever |
| `color`, `style`, `bold` | `warn`, `destructive` | State why something needs attention |
| `placeholder`, `tooltip` | Supporting text | Disappears when typing starts; hovering is one interaction in one kind of presenter |
| `default` | Separate words for a starting value and for what happens when nobody answers | One word meant two things with different safety rules |
| `required` | `optional` | Needing the answer is the normal case, so the exception gets the word |
| `pattern`, `regex` | Ranges, kinds, or a check by the host | Dialects differ, and a failed pattern explains nothing to a person |
| `markdown`, `html` | Kinds of content: prose, a warning, facts, a list, a link | Free markup hides meaning behind formatting |
| `on-click`, `on-change` | Named actions | No callbacks in a description |

## Narrower kinds of interface let more be derived

The settings experiment derived five interfaces from one description, and the request experiment
derived pacing and safety rules for four presenters. A general screen yields controls and grouping
and little more.

The reason: "setting" already means a named, typed, persistent value set in layers, and "request"
already means a decision with outcomes. Knowing the kind of interface supplies meaning a general
screen does not have. The research history agrees from the other side: fully general
abstract-interface languages stalled, and narrow ones are the ones in use.

These findings point to two possible designs. Narrow domains could share a core and define
their own profiles. A minimal interface core could also support reusable extensions and
host-specific contracts. The fifth experiment tested the latter with several kinds of surface.
Whether configuration and requests should share a language with screens remains open.

The observation itself still stands and is worth keeping in mind: the more a description can
assume about what kind of thing it describes, the less its author has to say.
