# 8. Syntax

No syntax has been chosen. This page records what was measured and what was compared, so the
choice can be made with evidence when the time comes.

Two words are kept apart here:

- A **notation** is how a given structure is spelled: brackets or indentation, quotes or none.
- A **grammar** is what the structure is: what an author states, what is implied, what refers to
  what.

The fourth experiment compared notations. The fifth compared grammars. The
[syntax companion] shows examples side by side.

## What is already known to be cheap

**The syntax is the cheapest part of the design to change.** In every experiment the tree did not
depend on the syntax. The fourth experiment had three front-ends producing one tree, and a
formatter that wrote any tree back out in any of the three. The fifth fed one tree from a text
description and from a program.

So the choice can stay open without blocking anything else, and more than one syntax can coexist.

## Three notations measured on identical content

The fourth experiment wrote the same two screens in three notations. Each example was authored
once and converted by a formatter, so the three versions hold exactly the same content.

**Indentation**, a keyword first on every line:

```text
group trip "Trip"
  edit trip.nights integer 1..30 "Nights"
    unit "nights"
  edit trip.bag one-of "Bag"
    option carry-on "Carry-on only"
    option checked "Checked bag"
```

**Braces**, with the type in the declaration header:

```text
group trip "Trip" {
  edit trip.nights: integer 1..30 "Nights" { unit "nights" }
  edit trip.bag: one-of "Bag" {
    option carry-on "Carry-on only"
    option checked "Checked bag"
  }
}
```

**XML**, with attributes and child elements:

```xml
<group id="trip" title="Trip">
  <edit path="trip.nights" type="integer" min="1" max="30" label="Nights" unit="nights"/>
  <edit path="trip.bag" type="one-of" label="Bag">
    <option id="carry-on" label="Carry-on only"/>
    <option id="checked" label="Checked bag"/>
  </edit>
</group>
```

All three front-ends parse to the same generic shape: **a keyword, positional arguments, and
child nodes**. One compiler then gives that shape meaning.

### How much each costs to write

Every character of a source file is either content the author chose (names, numbers, text people
read) or notation the syntax demands (keywords, punctuation, quotes, closing tags). Content is
identical across the three, so notation per character of content measures overhead directly.

| Notation | Notation characters per character of content |
| --- | ---: |
| Indentation | 0.50 |
| Braces | 0.54 |
| XML | 1.48 |

XML needs about three times the notation of the other two. Braces cost 9% more notation than
indentation, and 4% more characters in total.

### What happens when the source is damaged

Each source was damaged with one small mistake at a time, at every possible position: 3,857
damaged sources in all. The compiler's reaction was recorded. The outcome to fear is **a silent
change of owner**: the source still compiles, and something now belongs to a different parent.

| Mistake | Indentation | Braces, with errors located by indentation | Braces, plain errors | XML |
| --- | --- | --- | --- | --- |
| Delete one character of notation | 90% reported on the line; never more than 2 lines away | 71% on the line; never more than 2 lines away | 71% on the line; up to 48 lines away | 78% on the line; up to 43 lines away |
| Delete one line | **10% silently change an owner** | None change an owner; reported within 4 lines | None change an owner; 46% reported far away | None change an owner; 26% reported far away |
| Swap two neighbouring lines | 18% silently change an owner | 20% | 20% | 20% |
| Shift one line by one indentation level | **9% silently change an owner** | No effect | No effect | No effect |

What this shows:

- **Indentation reports typos closest to the mistake, and it is the only notation that silently
  moves a declaration to another parent.** Deleting the line that opens a group hands its children
  to the previous group without an error.
- **Plain brace errors are the worst located.** A parser notices an unbalanced brace at the end of
  the file, which can be far from the mistake.
- **Using the indentation as a hint fixes that.** Formatted source repeats its block structure in
  its indentation. When braces do not pair up, the first line where indentation and brace depth
  disagree is almost always where the mistake is. The Rust compiler uses the same technique.
- **Braces with indentation-aware errors were the safest combination tested**, at about 9% more
  notation.
- **No notation protects against a line that crosses a block boundary.** Swapping two lines
  changed an owner about one time in five in all three.

Limits of the measurement: two small examples of one vocabulary; one parser per notation; the
faults are mechanical and evenly spread, which is not how people make mistakes. It says nothing
about which notation is easier to read or learn.

### YAML and other general-purpose formats

YAML was rejected in the second experiment, and again by two of the six designers in the fifth,
who between them also turned down JSON, XML, and KDL as the written form:

- Labels are human text that often contains colons.
- Some YAML parsers read `no`, `on`, and `yes` as booleans, a poor property for a language full of
  decisions.
- Expressions end up as strings inside it.

What a general-purpose format saves is a parser. Two other designers chose YAML.

## Six grammars for the same thing

The fifth experiment's six designers each wrote, from the same brief, how a person chooses a
timer's length and starts it. This chapter shows three. The [syntax companion] shows all six.

**Design A.** A model of state first, then an outline that refers to it. One value of kind
`duration`; the host decides how to ask for hours and minutes.

```text
state length : duration 1 min .. 12 h step 1 min = 30 min

outline
  section timer
    if phase == #idle
      ask length
        label @length
        units hours, minutes
      offer start
```

**Design D.** Flat statements. Words are written in place, in the source language, and the name of
the thing is the translation key.

```text
keep length: duration, finest: minutes, from: 1 min, to: 12 h
  starts: 30 min

ask length: "Stop the music in"
  when: phase = idle
offer start: "Start timer"
  when: phase = idle
```

**Design E.** No description file. A program in the author's language builds the tree.

```python
n.field("hours", label=msg("hours"), type="int", min=0, max=23, value=s.hours),
n.field("minutes", label=msg("minutes"), type="int", min=0, max=59, value=s.minutes),
n.action("start", label=msg("start"), effect="none", rank="primary", enabled=not too_short)
```

These differ in grammar, not only in punctuation:

| Question | Answers found |
| --- | --- |
| Is the model separate from what is presented? | Separate and declared first (A, D). Declared in a module block (B, C). Held by the program (E). Per screen (F) |
| What does a part refer to? | A declared name (A, D). A port named by a string (B). A path (C). Nothing, the program passes values (E). A slot of the screen (F) |
| Where do the words live? | A key into a separate file (A, B, C, E, F). In place, in the source language (D) |
| How is "only while idle" said? | A block around the parts (A, C). A property of each part (B, D). Ordinary control flow (E). Separate screens (F) |
| One duration or two numbers? | One value whose kind lets the host ask in hours and minutes (A, D). Two integers the author adds up (B, C, E, F) |
| What is implied? | D implies the most: under an action of the host's, every argument the author does not mention is asked for in the host's default way, with the host's label |

**The design that implied the most was the smallest in every case.** Lines an author writes:

| Design | Sleep timer | Member registration | Profile card |
| --- | ---: | ---: | ---: |
| A (indented, logic in the language) | 149 | 218 | 61 |
| B (YAML, logic in a script) | 202 | 179 | 58 |
| C (braces, optional modules) | 213 | 152 | 79 |
| D (flat statements, most implied) | 115 | 120 | 54 |
| E (a program builds the tree) | 218 | 401 | 113 |
| F (YAML, fixed screen shapes) | 260 | 157 | 79 |

The program-built form (E) was the largest for member registration, because a general-purpose
program restates what a description declares.

## A file, or a program that builds the tree?

The designers were asked to consider other overall shapes. Four of them, unprompted, considered
"a program builds the tree" and rejected it as the main form. A fifth designer was then told to
argue for it. Their reasons on both sides:

| | A description file | A program that builds the tree |
| --- | --- | --- |
| Can be inspected before anything runs | Yes: its needs, its texts for translators, its outline | No: it must be run to discover its structure |
| Can be loaded by a host that runs no author code | Yes | Only as a saved, static tree |
| Logic | Limited to what the language has, plus a script beside it | A real language with libraries, debuggers, and tests |
| Dynamic structure | Awkward | Natural |
| Long lists | Filtered by expressions over every item, or by a query the host runs | Natural: the program supplies rows on request |
| Authors who are not programmers | Possible | Only for a static tree |
| Cost | A parser, and pressure to grow the language | An SDK per author language to be pleasant to use |

The designer who argued for the program form built in one concession from the start: a **still**,
a single tree with no program behind it, saved as data, "because some hosts run no author code".
That is a description file by another name.

The prototype then showed the two are not rivals: the same tree was fed both ways and one test
suite passed for both. The practical difference that remains is **inspectability**. A host can
read a file and know what it needs before loading it. A program is opaque until it runs.

## What the wider field suggests

- **The generic tree shape has a name.** "A keyword, positional arguments, child nodes" is almost
  exactly the data model of [KDL](https://kdl.dev/spec/), which has a
  brace syntax. HCL has a block type followed by a fixed number of labels, which is a typed
  declaration header with prior art.
- **Every XML-based UI format found has grown a terser surface.** GNOME's Blueprint compiles a
  brace syntax to GTK's builder XML and adds no features. That is a low-risk route: one tree, a
  terse surface for people, XML or JSON for tools.
- **Never infer a value's type from how it is spelled.** YAML 1.1 reads an unquoted `NO` as false,
  so a list of country codes loses Norway. The alternative the experiments followed: the
  vocabulary types every value, and text that people read is always quoted.
- **Diagnostics are part of the design.** Elm treats compiler errors as teaching. The Rust
  compiler has dedicated messages for syntax borrowed from other languages. The rejected-word
  tables
  ([page 4](./04-what-a-description-says.md#words-that-were-left-out-and-why-that-list-matters))
  are the same idea.
- **A vocabulary for comparing notations exists**: the Cognitive Dimensions of Notations
  framework, with properties such as diffuseness (verbosity), viscosity (resistance to change),
  and error-proneness. In those terms XML is the most diffuse, and indentation is the most
  error-prone under shifts.
- No controlled study comparing indentation with braces for markup was found.

## Where this leaves the choice

- The measurements favour **braces with typed headers and indentation-aware error messages** as a
  written form, with indentation a close second that is slightly terser and riskier under edits.
- XML costs three times the notation and is best kept, if at all, as an interchange form.
- The designs split on YAML. Reusing a parser carries trade-offs around text, implicit types,
  and expressions embedded in strings.
- **How much the grammar implies matters more than the notation.** The largest difference in
  author effort came from richer kinds of value and from letting the host's contract supply
  defaults, not from punctuation.
- A text form and a program-built form can share one tree. Neither needs to be chosen over the
  other.

Not examined by any experiment: a syntax embedded in another language's source (such as a tagged
template), a single file that holds a script block and a description block, and editor tooling of
any kind.

[syntax companion]: https://htmlpreview.github.io/?https://github.com/viell-dev/experiment-ui-language/blob/main/visuals/syntax.html
