> Template for a planned version page. Copy it to `Planned-Version-<X.Y.Z>`, replace every `{{...}}`, remove this note.
>
> - **Form.** Banner, one intro line, the link to the version before, the state legend, then contents (`wiki/toc.py` fills it), `## Tracker`, `## Features`, `## Feature Descriptions`. Keep this order.
> - **Tracker.** Two bullets: the milestone and the tracker issue of the version.
> - **Features.** One `### <Group>` per area or resource kind. Only groups that have features, in the order of this list (names are fixed, one per area; areas follow Godot's 4.8 changelog topics):
>   1. Core: base types, memory, OS, time, threads (topic core)
>   2. File formats: readers, writers, serializers, packs (topic import)
>   3. Network: sockets, HTTP, protocols (topic network)
>   4. Multiplayer: sync, RPC, peers (topic multiplayer)
>   5. Audio: playback, buses, streams (topic audio)
>   6. Images: image and texture data
>   7. Video: video streams and playback
>   8. Models: meshes, skeletons, 3D model files
>   9. PackedScenes: scene files and instancing
>   10. 2D: 2D nodes and canvas (topic 2d)
>   11. 3D: 3D nodes and space (topic 3d)
>   12. TileMaps: tile sets and maps
>   13. Maps: map data, grids, world maps
>   14. Navigation: pathfinding, avoidance (topic navigation)
>   15. Physics: bodies, shapes, queries (topic physics)
>   16. Animation: players, trees, tweens (topic animation)
>   17. Particles: particle systems (topics particles, vfx)
>   18. Rendering: renderers, materials, viewports (topic rendering)
>   19. Shaders: shader language and shader resources (topic shaders)
>   20. XR (AR/VR): OpenXR, tracking, AR and VR (topic xr)
>   21. GUI: Control nodes, themes (topic gui)
>   22. Input: devices, actions, events (topic input)
>   23. Localization: translations, i18n (topic i18n)
>   24. Editor: docks, inspector, tools (topic editor)
>   25. Plugins: editor plugins, asset library (topics plugin, assetlib)
>   26. Export: export presets, templates (topic export)
>   27. Platforms: per-OS and web specifics (topic platforms)
>   28. Build system: SCons, build options, third party (topics buildsystem, thirdparty)
>   29. Parameters: project settings, arguments, options
>   30. GDScript: language and runtime (topic gdscript)
>   31. C#: .NET bindings (topic dotnet)
>   32. GDExtension: native extension API (topic gdextension)
>   33. Tests: unit tests and test project (topic tests)
>   Each feature is one bullet: `- [#N](issue url) [Title](#anchor)`, the anchor points to its `####` heading below.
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
