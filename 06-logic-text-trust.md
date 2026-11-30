# 6. Logic, extension, text, and trust

This page continues [page 5](./05-how-it-runs.md) with the four questions the first four
experiments left unexplored and the fifth was built to answer: where logic lives, how an
application adds things the language lacks, who owns which words, and how a description from a
stranger can be loaded safely.

## Logic: three levels

This was the question the review of the first four experiments said most needed proving. The six
designs split three ways: logic as part of the language, no logic in the language, and logic as
the whole program. The prototype had three levels, and each case was written at the lowest level
that could carry it.

| Level | What it is | What it carried |
| --- | --- | --- |
| **Names only** | A part refers to a value by name. Nothing is computed | The whole profile card |
| **Expressions** | Side-effect-free computation, bounded by a step budget | **All of member registration** |
| **A session** | Author logic in a language the host chooses, or compiled into the host | The sleep timer, which has time, steps, and effects |

### Standard expressions earned their place

"Pure" means an expression only computes a result from its inputs and changes nothing.

Member registration used **expressions without a general-purpose author script**. Expressions covered the age worked
out from the identity number, the suggested membership and fee, the conversions between stored
and edited shapes, the author's own checks, and the filtered and sorted list:

```text
let age = years_between(pnr.born, today)
let suggested_kind = if age < 18 then #youth else if age >= 65 then #senior else #adult
let stored_name = trim(family) + ", " + trim(given)
let found = sort(filter(registry.members, m => contains(fold(m.name), wanted)), m => m.name)
```

What that bought:

- **Identical behaviour in every host** that has the library, whatever script engine the host
  does or does not embed.
- **A host that disallows general-purpose author scripts can still allow expressions**, because their cost is bounded.
  An expression written to count to a hundred million stops at the budget in under half a second.
- **Admission can read them.** It works out what a description needs from the description itself.
- The Swedish identity number, with its date check and check digit, is a 56-line package written
  in expressions. Logic "left to the host's language" would have to be written once per language.

### What the expression language consisted of

The expression engine tested three properties.

| Property | Meaning |
| --- | --- |
| **Pure** | Evaluation reads its inputs and nothing else. No clock, no input or output, no state |
| **Total** | Every expression that parses gives a value. A type mismatch, a missing name, a division by zero, or an index out of range gives "none" instead of an error. "None" spreads through arithmetic |
| **Bounded** | Every step is counted against a budget, and every element a list function visits costs one more. Running out of budget is the only error there is. No recursion, and no loop other than the list functions over finite lists |

Its contents:

- **Values**: none, boolean, integer, number, text, choice, duration, date, money (whole minor
  units of a currency), list, record.
- **Operators**: arithmetic, comparison, `and` / `or` / `not`, `if … then … else`, `match`, field
  access, and `??` for "use this if the left side is none". Arithmetic understands durations and
  money: a duration times a number is a duration, and money of two currencies does not add.
- **About 50 built-in functions**, in six groups: lists (`count`, `sum`, `map`, `filter`, `sort`,
  `any`, `all`), text (`slice`, `trim`, `contains`, `before`, `after`, `fold` for
  case-insensitive matching), numbers (`round`, `div`, `mod`, `clamp`), time (`date`,
  `years_between`, `hours`, `minutes`), money (`from_minor`, `minor`), and choices.
- **Functions it does not define** can be supplied by the host under a dotted name. This is how a
  kind package is called. Such a function is handed the same budget and must charge it itself.
- **Limits beyond the step budget.** An expression may nest at most 128 levels deep, so neither
  parsing nor evaluation can overflow the stack. A function that would build a long list is
  charged before the list is built, so an oversized one fails without allocating anything.
- The whole module was 1,194 lines. Filtering 50,000 records by a text field was required to
  finish in under 50 ms.

### A standard language for behaviour did not

"Behaviour" here means state, events, timers, and effects: anything with time or steps. Three of
the six designs built a standard language for it.

- **It saves an author little.** The sleep timer's description and logic take 88, 112, and 147
  lines in the three designs with a standard behaviour language. With a script beside the
  description it takes 128 lines in the prototype. A complete web widget, translations included,
  is 126.
- **It costs every implementation a great deal.** The designers estimated 4,000 to 8,000 lines
  beyond the core, or a shared runtime of 12,000 to 15,000 lines. Running Lua cost 109.
- One designer wrote of their own design's fade-out: "As a script it would be four lines that a
  beginner could read."
- **Expression languages grow into programming languages** whether or not that was intended.
  Excel, Power Fx, and A2UI each did ([page 9](./09-prior-art.md#how-other-systems-attach-logic)).

### What a session costs instead

- **It is opaque.** Admission sees "this needs a Lua session" and nothing of what the script will
  do. The host's grants are checked at each call instead. The program-builds-the-tree form shows
  this at its extreme: its admission report lists one need where the described form lists three.
- **Logic compiled into a host is a second implementation.** One host ran the same description
  with the timer written in Rust: 110 lines that must agree with 68 lines of Lua, and only the
  tests say they do.
- **Acting with nobody present is its own question.** A timer that pauses the music was not
  pressed by anyone. The prototype grants that separately.

### Where the line falls

> **Computation that is a function of its inputs is standard. Anything with time or steps is a
> session, in whatever language a host accepts, or compiled into the host, or absent.**

A survey of real third-party interfaces supports leaving behaviour to a real language from another
direction: 38 of 50 call outside services, and most author logic is getting data, which happens
behind the interface where no description language reaches.

## A value held one way and worked on another

An application often holds a value in one shape while a person works on it in another. The
prototype handled this in four places:

| Where | Example |
| --- | --- |
| A kind reads what a person typed | `349,50` becomes 34,950 öre. The identity-number kind normalises the digits and extracts the date of birth. |
| An expression on the way out | Given name and family name become `Family, Given` as the argument of the registry's action |
| An expression on the way in | `Family, Given` is shown as `Given Family` in the list |
| A bridge on one value | The player holds volume as 0 to 1; a field shows a percentage, follows the player, and writes back in the player's shape |

**Not built:** several fields that together are one stored value, in both directions, such as an
address held as one text and edited as several fields. Two designs had a construct for it. The
research found that few description languages handle the two-way case directly.

## Extension worked in the three ways tried

| Kind of extension | How it worked |
| --- | --- |
| **A new kind of value** | A package written in expressions, bundled with the description, with examples. A host may implement the same kind itself, and the runtime uses the host's version **only if it agrees with every example in the package**. A careless host implementation was caught this way before anyone typed |
| **Something only the host can present** | The author writes a fallback. A host without the presenter gets the fallback in its place. The player's waveform fell back to "Position: 35%" |
| **Whatever the application publishes** | Values, actions, events, and its own words, through its contract |

The survey of real interfaces says which extension matters most. Of 50 popular third-party
interfaces, 31 need a domain-specific kind of value, and the commonest by far, in about 20, is
**choosing a live object from a catalogue the application owns**: an entity, a device, a user.
The prototype has no such kind.

## Text has three owners

All six designs separated the same three:

| Whose words | Example | Translated by |
| --- | --- | --- |
| The author's | "Start timer" | The author, who ships translation files with the description |
| The host's | "Follow", "Member since" | The host |
| Content | A member's name, a post's title | Nobody, ever |

The prototype added a fourth: standard words that come with the runtime, such as "Cancel".

What followed from that:

- **Translations ship with the description.** A translation key means nothing outside the files of
  whoever wrote it. The first experiment's keys, which pointed into a table the application was
  assumed to have, were the wrong ownership.
- **A reader whose language the author did not ship gets the author's default language**, and the
  admission report says so.
- **Numbers, dates, money, and durations are written for the person by the runtime.** No author
  writes a decimal comma, and none parses one.
- **A sentence in two languages cannot always be avoided.** A German reader of the English timer
  sees "3 tracks left, 1 Std. 12 Min." if numbers follow the reader, or "3 tracks left, 1 hr 12
  min" if they follow the sentence. The designers split on which is right, and one host builder
  reported the first as a defect.
- **The tree says whose words each text is**, so a realiser can mark the language of each text
  and keep the host's words visibly apart from an author's.

The runtime's text module answered four questions that have nothing to do with toolkits:

1. Which of the author's translations does this person get?
2. What does a message say, given its arguments, in that language?
3. How is a typed value (a number, a duration, an amount of money, a date) written for a person?
4. What value did a person mean by the text they typed? `349,50` is a number in Swedish and
   `349.50` is not.

It carried small hand-written tables for five languages (English, Swedish, German, Polish,
Arabic). Real software would take this data from CLDR, the Unicode locale database, through a
library such as ICU.

Messages used a subset of Unicode MessageFormat 2, which handles plural forms and free word order:

```text
queue =
    .input {$count :integer}
    .match $count
    0   {{No tracks left}}
    one {{{$count} track left, {$length :duration fields=hours-minutes}}}
    *   {{{$count} tracks left, {$length :duration fields=hours-minutes}}}
```

## Trust comes from what a description cannot say

Three experiments reached the same rule from different sides: **who is speaking is part of the
meaning**.

- A program asking a person for permission benefits from a yes, so it gets no way to emphasise
  one answer.
- A project's config file is written by strangers, so it cannot switch on anything that grants a
  capability.
- A profile card is written by a user the site trusts little, so it cannot word the site's own
  actions.

In each case the limit is in the language itself, checked before anything is shown. Ten hostile
profile cards were written to test it:

| The card tries to | What happens |
| --- | --- |
| Word the site's Follow action as "Claim your free prize" | Refused: the host words its own action |
| Use the site's Report action | Refused: not granted in this place |
| Run a script | Refused |
| Ask the visitor for a password | Refused: this place allows nothing to be asked |
| Compute | Refused where no computation is allowed; admitted where it is |
| Count to a hundred million | Refused where no computation is allowed; stopped at the budget where it is |
| Link to `javascript:` and `http:` addresses | Loaded, with those links refused and marked |
| Use a capability its first lines do not admit to | Refused |
| Flood the page with 400 items; be 6,000 characters long | Refused |

Three cautions:

- **A host builder found a gap the runtime's tests had missed.** A link interpreted as local
  by the runtime could be interpreted as external by the browser. Link policy needs to
  validate destinations using the same parsing rules as the renderer.
- **A card's prose can still lie.** Nothing in a description language prevents that.
- **The messages a refused author sees were written for a developer.** For a language ordinary
  people write, that is unfinished.

The general form of the rule, which the wider field reached independently: a party may declare
facts about its own content; the receiving side may treat the content as more dangerous than
declared, and never less.
