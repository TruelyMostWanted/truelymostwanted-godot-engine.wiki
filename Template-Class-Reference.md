> Template for a class reference page (#1615). Copy it to a page named `Class-<ClassName>`, replace every `{{...}}`, keep the sections that apply in this order, remove this note.
>
> ClassRef page `Class-<Class>.md`: the form of every class page in the wiki (model: Class-AudioStream), from the plan to the release.
> Version box: 🟡 Planned (written in phase 1, before the code) -> 🔵 Frozen (by APPROVE FEATURE, while being built) -> 🟢 Released in FINISH; it stays, content checked against the class XML.
> Keep the sections that apply, in this order, delete the others and all comments. Members alphabetical. Contents: wiki/toc.py (push.sh runs it).
> Open name: write the proposal into the tables and list it under `## Open Names`; confirmed: it moves to `## Decisions`.
> Everything is on this page, the issue only links it.
> Infobox: CREATED IN = first version of the class (`Godot` for Godot's classes), LAST UPDATED IN = latest RELEASED version
> that changed it (`-` while none), STATUS Released / Frozen / Planned, FEATURES = issues `#N` and PRs `!N` of released work.
> NEW class (no released version yet): a normal page, members in the normal sections with the planned version,
> CREATED IN the planned version, STATUS Planned or Frozen. No Planned Changes section.
> EXISTING class (released by us, or Godot's own, #1615): the sections above Planned Changes show ONLY the released state;
> Version column first (`Godot` or 0.x.y). Everything planned goes into ONE `## Planned Changes`, always the LAST section:
> `### Version 0.4.0` > `#### Properties`, `#### Methods`, `#### Signals`, `#### Enumerations`, `#### Constants` (tables),
> `#### Property Descriptions`, `#### Method Descriptions`, `#### Signal Descriptions` (`##### name` with the box of its
> feature), then `#### <feature>` (box, notes, changes of existing members, decisions). Only the parts with content.
> On release the planned part moves up into the sections above; an empty Planned Changes section is deleted.
> Order of the end (#1615): ... Decisions > Example (optional, one minimal code example) > Guides (MANDATORY: every How-To
> guide page that links this class; `- No guide yet.` while none) > Planned Changes.
> Variant type instead of a class: `**Inherits:** none, Variant type`, with Constructors and Operators.

# {{Class}}

> [!IMPORTANT]
> **CREATED IN:** [{{0.2.0}}](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [{{0.3.0}}](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#{{N}}]({{repo}}/issues/{{N}}) [!{{PR}}]({{repo}}/pull/{{PR}})

**Inherits:** [{{Parent}}]({{link}})

{{One-line brief description.}}



<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Constructors](#constructors)<br>
4\. [Properties](#properties)<br>
5\. [Static Properties](#static-properties)<br>
6\. [Methods](#methods)<br>
7\. [Operators](#operators)<br>
8\. [Signals](#signals)<br>
9\. [Enumerations](#enumerations)<br>
&emsp;9.1\. [enum {{Name}}](#enum-name)<br>
10\. [Constants](#constants)<br>
11\. [Theme Properties](#theme-properties)<br>
12\. [Property Descriptions](#property-descriptions)<br>
&emsp;12.1\. [{{property}}](#property)<br>
13\. [Method Descriptions](#method-descriptions)<br>
&emsp;13.1\. [{{method}}](#method)<br>
14\. [Signal Descriptions](#signal-descriptions)<br>
&emsp;14.1\. [{{signal}}({{param}}: `{{Type}}`)](#signalparam-type)<br>
15\. [Open Names](#open-names)<br>
16\. [Decisions](#decisions)<br>
&emsp;16.1\. [{{Question in plain words?}}](#question-in-plain-words)<br>
17\. [Example](#example)<br>
18\. [Guides](#guides)<br>
19\. [Planned Changes](#planned-changes)<br>
&emsp;19.1\. [Version {{0.4.0}}](#version-040)
<!-- /toc -->

## Responsibility


- **Does:** {{one job, one sentence}}
- **Does not:** {{the job next to it}} (that is [{{OtherClass}}](Class-{{OtherClass}}))
- **Used by:** {{class, dock, the user's script}}
- **Data model:** {{#N, model name}}

## Description


{{When a user takes this class, how it fits the others. Threads, Web.}}

## Constructors


| Signature | Description |
|---|---|
| {{Class}}({{param}}: `{{Type}}`) | {{What it creates. On invalid input: ...}} |

## Properties


| Version | Type | Name |
|---|---|---|
| {{0.2.0}} | `{{Type}}` | [{{property}}](#{{property}}) = `{{default}}` |

## Static Properties


<!-- C++ classes cannot bind static variables: list them as `internal`, users reach them through a static method or a constant. -->
| Version | Type | Name |
|---|---|---|

## Methods


| Version | Return | Signature |
|---|---|---|
| Godot | `{{Type}}` | [{{godot_method}}](#{{godot_method}})() |
| {{0.2.0}} | `{{Type}}` | [{{method}}](#{{method}})({{param}}: `{{Type}}` = {{default}}) const |
| {{0.3.0}} | `{{Type}}` | [{{static_method}}](#{{static_method}})({{param}}: `{{Type}}`) static |

## Operators


| Return | Signature | Description |
|---|---|---|
| `{{Type}}` | operator +(right: `{{Type}}`) | {{What it gives. On invalid input: ...}} |

## Signals

| Version | Signal |
|---|---|
| {{0.2.0}} | [{{signal}}](#{{signal}})({{param}}: `{{Type}}`) |

## Enumerations


### enum {{Name}}

| Version | Constant | Value | Description |
|---|---|---|---|
| {{0.2.0}} | `{{VALUE}}` | 0 | {{meaning}} |

## Constants


| Version | Constant | Value | Description |
|---|---|---|---|
| {{0.2.0}} | `{{NAME}}` | {{value}} | {{meaning}} |

## Theme Properties


| Type | Name | Default | Description |
|---|---|---|---|

## Property Descriptions


### {{property}}
`{{Type}}` **{{property}}** = `{{default}}`
- `void set_{{property}}(value: {{Type}})`
- `{{Type}} get_{{property}}()`

{{Meaning, unit, allowed values, what a wrong value does.}}

## Method Descriptions


### {{method}}

`{{Type}}` **{{method}}**({{param}}: `{{Type}}` = {{default}}) const

{{What it does and returns. On invalid input: ...}}

## Signal Descriptions

### {{signal}}({{param}}: `{{Type}}`)

{{When it is emitted.}}

## Open Names


- {{Proposal on this page, one alternative. Delete the section when all are confirmed.}}

## Decisions


### {{Question in plain words?}}

{{The decision in one or two sentences, why when it is not obvious.}}

```gdscript
{{2 to 5 lines that show it. C# too when it differs.}}
```

## Example

<!-- Optional: one minimal case, GDScript and C#. -->

**GDScript**
```gdscript
{{The main case, as the user writes it.}}
```

**C#**
```csharp
{{The same case, named arguments: cells.SetCell(coords: ...)}}
```

## Guides

- [{{Guide page}}]({{Guide-Page}})

## Planned Changes

### Version {{0.4.0}}

#### Methods

| Version | Return | Signature |
|---|---|---|
| {{0.4.0}} | `{{Type}}` | [{{new_method}}](#{{new_method}})() |

#### Method Descriptions

##### {{new_method}}

> [!IMPORTANT]
> **VERSION:** [{{0.4.0}}](Planned-Version-{{0.4.0}})<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#{{M}}]({{repo}}/issues/{{M}})

`{{Type}}` **{{new_method}}**()

{{What it does and returns. On invalid input: ...}}

#### {{Feature title}}

> [!IMPORTANT]
> **VERSION:** [{{0.4.0}}](Planned-Version-{{0.4.0}})<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#{{M}}]({{repo}}/issues/{{M}})

{{What the feature adds, changes of existing members (`| Member | Before | After |`), decisions.}}
