> Template for a planned version page. Copy it to `Planned-Version-<X.Y.Z>`, replace every `{{...}}`, remove this note.
>
> - **Form.** Banner, one intro line, the link to the version before, the state legend, then contents (`wiki/toc.py` fills it), `## Tracker`, `## Features`, `## Feature Descriptions`. Keep this order.
> - **Tracker.** Two bullets: the milestone and the tracker issue of the version.
> - **Features.** One `### <Group>` per area or resource kind (Core, File formats, Audio, Images, Video, Models, PackedScenes, 2D, 3D, GUI, Editor, ...). Only groups that have features. Each feature is one bullet: `- [#N](issue url) [Title](#anchor)`, the anchor points to its `####` heading below.
> - **Red thread.** Inside a group, top to bottom: what other features build on comes first.
> - **Feature Descriptions.** Same groups, same order. Per feature: `#### <Title>`, then `**State:** ... · **Guide:** ... · **Issue:** ...`, then `**Needs:** [Title](#anchor), ...` only if it builds on other features of this version, then a short humanized description (what it is, why it comes in this place, who uses it).
> - **Separators.** `---` between features inside a group and between groups. None before the first feature of a group.
> - **States.** Use only the four of the legend table. English, no private paths or repository names.

# Planned: Version {{0.4.0}}

![Banner of Truely {{0.4.0}}](images/Whats-New/planned/banner-{{0.4.0}}.png)

*What is planned for {{0.4.0}}. Nothing of it can be downloaded yet. The pictures are sketches.*

After [Version {{0.3.3}}](Whats-New-{{0.3.3}})

| State | Meaning |
|---|---|
| 🔵 Frozen | The plan is approved, names and guide are fixed |
| 🟡 In review | The plan is written and waits for approval |
| ⚪ Idea | Only an idea so far, the plan comes later |
| ⏸️ On hold | Not planned for now |

<!-- toc -->
**Contents**

1\. [Tracker](#tracker)<br>
2\. [Features](#features)<br>
&emsp;2.1\. [{{Core}}](#core)<br>
&emsp;2.2\. [{{Audio}}](#audio)<br>
3\. [Feature Descriptions](#feature-descriptions)<br>
&emsp;3.1\. [{{Core}}](#core-1)<br>
&emsp;3.2\. [{{Audio}}](#audio-1)
<!-- /toc -->

## Tracker

- Milestone: [{{0.4.0}}]({{repo}}/milestone/{{M}})
- Tracker: [#{{N}} {{Track release 0.4.0}}]({{repo}}/issues/{{N}})

## Features

### {{Core}}

- [#{{N1}}]({{repo}}/issues/{{N1}}) [{{Add a `TimeSpan` class for durations}}](#{{anchor-of-feature-1}})
- [#{{N2}}]({{repo}}/issues/{{N2}}) [{{Add a `DateTime` class for dates and times}}](#{{anchor-of-feature-2}})

### {{Audio}}

- [#{{N3}}]({{repo}}/issues/{{N3}}) [{{Feature title 3}}](#{{anchor-of-feature-3}})
- [#{{N4}}]({{repo}}/issues/{{N4}}) [{{Feature title 4}}](#{{anchor-of-feature-4}})

## Feature Descriptions

### {{Core}}

#### {{Add a `TimeSpan` class for durations}}

**State:** {{🔵 Frozen}} · **Guide:** [{{Durations}}]({{Guide-Page}}) · **Issue:** [#{{N1}}]({{repo}}/issues/{{N1}})

{{Short humanized description: what it is, why it is built first, who uses it. Class names link to their `Class-*` page.}}

---

#### {{Add a `DateTime` class for dates and times}}

**State:** {{🔵 Frozen}} · **Guide:** [{{Dates and Times}}]({{Guide-Page}}) · **Issue:** [#{{N2}}]({{repo}}/issues/{{N2}})

**Needs:** [{{Add a `TimeSpan` class for durations}}](#{{anchor-of-feature-1}})

{{Short humanized description.}}

---

### {{Audio}}

#### {{Feature title 3}}

**State:** {{🟡 In review}} · **Guide:** [{{Guide}}]({{Guide-Page}}) · **Issue:** [#{{N3}}]({{repo}}/issues/{{N3}})

{{Short humanized description.}}

---

#### {{Feature title 4}}

**State:** {{⚪ Idea}} · **Guide:** {{none yet}} · **Issue:** [#{{N4}}]({{repo}}/issues/{{N4}})

**Needs:** [{{Feature title 3}}](#{{anchor-of-feature-3}})

{{Short humanized description.}}
