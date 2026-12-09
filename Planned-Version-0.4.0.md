# Planned: Version 0.4.0

![Banner of Truely 0.4.0](images/Whats-New/planned/banner-0.4.0.png)

*Ideas for 0.4.0: new data models, node families and changes that touch many systems. Each idea gets a concept before work starts; plans can change.*

After [Version 0.3.2](Planned-Version-0.3.2)

<!-- toc -->
**Contents**

1\. [Physics: bake static 2D colliders into chunks](#physics-bake-static-2d-colliders-into-chunks)<br>
2\. [Data: shared tile cells and graphs as resources](#data-shared-tile-cells-and-graphs-as-resources)<br>
3\. [Rendering: many sprites with Y-sort](#rendering-many-sprites-with-y-sort)<br>
4\. [Core: date and time type](#core-date-and-time-type)<br>
5\. [GUI: `DateTimePicker`](#gui-datetimepicker)<br>
6\. [Core: event bus](#core-event-bus)<br>
7\. [Core: `--user-dir` start parameter](#core---user-dir-start-parameter)<br>
8\. [Core: fix class_name cache in `--headless --script` and `--check-only`](#core-fix-class_name-cache-in---headless---script-and---check-only)<br>
9\. [Core: fix static Callable bound to a node at quit](#core-fix-static-callable-bound-to-a-node-at-quit)<br>
10\. [GUI: color tokens](#gui-color-tokens)<br>
11\. [Platform: one "app in background" signal](#platform-one-app-in-background-signal)<br>
12\. [Tests: tests in code](#tests-tests-in-code)<br>
13\. [Core: extend the `Error` enum](#core-extend-the-error-enum)<br>
14\. [GUI: transition screens with tweens](#gui-transition-screens-with-tweens)<br>
15\. [Core: screenshot options](#core-screenshot-options)<br>
16\. [Rendering: batched draw commands](#rendering-batched-draw-commands)<br>
17\. [Network: `HTTPRequest` and `HTTPResponse` as resources](#network-httprequest-and-httpresponse-as-resources)<br>
18\. [IO: fix silent reads of res:// files missing from the export](#io-fix-silent-reads-of-res-files-missing-from-the-export)<br>
19\. [GUI: notifications](#gui-notifications)<br>
20\. [GUI: `ResponsiveContainer`](#gui-responsivecontainer)<br>
21\. [Maps: OpenStreetMap data](#maps-openstreetmap-data)<br>
22\. [Rendering: animated PNG and GIF](#rendering-animated-png-and-gif)<br>
23\. [Physics: 64 collision layers](#physics-64-collision-layers)<br>
24\. [Audio: mute button node](#audio-mute-button-node)<br>
25\. [Editor: paint tool for `DrawableTexture2D`](#editor-paint-tool-for-drawabletexture2d)
<!-- /toc -->

## Physics: bake static 2D colliders into chunks

`TileMapLayer` merges the collision shapes of neighboring cells into chunks since [Godot 4.5](https://godotengine.org/article/dev-snapshot-godot-4-5-dev-1/#chunk-tilemap-physics). The same for free 2D nodes: a `CollisionChunk2D` area bakes the `CollisionPolygon2D`, `CollisionShape2D` and `Polygon2D` outlines of the static bodies inside it into one merged polygon collider (one body, fewer shapes), rebuilt on change in the editor.

## Data: shared tile cells and graphs as resources

Split data from the node that renders it:

- Painted tile cells in a resource that several `TileMapLayer` nodes share ([#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786), concept [#787](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/787)).
- A free path graph: a node with points and edges edited in the 2D view, its data in a resource, built on `AStar2D`, with the same debug overlay as the [tile path graph](Tile-Map-Pathfinding).

## Rendering: many sprites with Y-sort

Thousands of units drawn like tiles: one node that draws many sprites from atlases at free positions (one canvas item, batched), with per-instance Y-sort that interleaves with `TileMapLayer` cells and other Y-sorted nodes. `MultiMeshInstance2D` batches but sorts only as a whole; this closes that gap.

## Core: date and time type

A `DateTime` class for GDScript, C# and C++ with `now()`, arithmetic, formatting and parsing, saved in resources. It is a class, not a new `Variant` type: a new `Variant` type changes every binding and file format of Godot. C# maps it to `System.DateTime`.

## GUI: `DateTimePicker`

A calendar and clock control (and a dialog), like `ColorPicker` and `ColorPickerButton`, for `DateTime` values, also usable in the Inspector.

## Core: event bus

Godot notifications (`_notification(what)`) are integer messages an object sends to itself or down the scene tree, not a broadcast. An event bus adds the broadcast: `emit(sender, event, payload)`, a signal `event_emitted(sender, event, payload)`, and filters by event name or sender, from GDScript, C# and C++.

## Core: `--user-dir` start parameter

A start parameter `--user-dir <path>` sets the `user://` folder. Tests, also headless ones, can then use a custom user path and never write into the real data of a player.

## Core: fix class_name cache in `--headless --script` and `--check-only`

The `class_name` cache is not refreshed in `--headless --script` and `--check-only` runs. The parse errors are misleading. Fix: an import step before every such run.

## Core: fix static Callable bound to a node at quit

A static `Callable` bound to a node corrupts the heap at quit (exit code 134). Test runs turn red although every test passed, and statics have to be cleaned up by hand. Fix: the engine releases such statics safely at quit.

## GUI: color tokens

Today all `Colors.<Name>` values are statics that exist only in code. Instead:

- A `ColorTokens` resource. In Project Settings > Colors, the button "Create Resource with Defaults" creates it in the project.
- A `ColorTokenServer` singleton holds the resource. `get_color(name)` returns a color by name. Color names can also be added from the project.
- GDScript compatibility stays: colors remain editable in the Inspector (color strings and `Color` values with the `ColorPicker`).
- The old `Colors` class stays, so addons and core do not break.

Variants and live switching, for games that draw a lot themselves (dark mode is mandatory there). Godot themes cover only `Control` styles, not custom `_draw` colors, multimesh colors or shaders. A game built this itself: a palette class with static semantic tokens (paper, card, ink, accent, ...), a `set_dark()` and a manual theme rebuild across all UI nodes. Pitfall: tokens must never go into `const`. The suggestion:

- Named colors per variant (Light, Dark, High contrast).
- A `tokens_changed` signal.
- Usable from `Theme`, from `_draw` (`get_token(&"ink")`) and from shaders (global shader parameters).
- Coupled to [Accessibility settings](Accessibility-Settings) (high contrast, color-blind palettes) and to the system theme (`DisplayServer.is_dark_mode()`).

## Platform: one "app in background" signal

One signal for "app goes to background" on all platforms, including the web (`visibilitychange`). [Statistics](Statistics) and [Achievements](Achievements) use it for auto-save.

## Tests: tests in code

Unit tests directly in code: a GDScript `@test` annotation and a C# `[Test("Test Name")]` attribute on callables that always return a `bool` (or a Godot `Error`). The debugger gets a "Tests" tab that lists them.

**Open questions:**

- Do the tests run only as `@tool` scripts, or also at runtime?
- Return `bool` or `Error`?

## Core: extend the `Error` enum

The `Error` enum looks as if it could hold many more, more specific states. The existing values keep their numbers so old projects do not break.

## GUI: transition screens with tweens

[Transition screens](Scene-Transitions) are bound to `change_scene_with_transition` today. Extend the concept so they can also be used from a `Tween`.

## Core: screenshot options

Extend the [screenshot server](Screenshots) with "ScreenshotOptions" in the project settings: engine version, date, time, system info, tick, monitoring info and more. A setting decides where it is drawn (corner, anchor preset). This is the base of a "Report a problem" feature.

## Rendering: batched draw commands

Prepare many draw commands (`draw_rect`, `draw_line`, ...) like a database transaction and send them to the GPU as one batch, for more efficient draw calls. This is only a rough concept.

**Open questions:**

- Is it possible? It needs a deep analysis of the code and the rendering options.
- What follows from it for 2D, 3D, `Control` and the other node families?

## Network: `HTTPRequest` and `HTTPResponse` as resources

Maybe make [`HTTPRequest`](Class-HTTPRequest) and [`HTTPResponse`](Class-HTTPResponse) usable as resources.

**Open questions:**

- Is it worth it? (The idea is tentative.)
- What would the resource hold: only the data, or also the sending?

## IO: fix silent reads of res:// files missing from the export

`ConfigFile`, `FileAccess` and `DirAccess`: reads of `res://` files that are not in the export seem to fail silently.

**Open questions:**

- Is this true? To check first, per class and per platform.

## GUI: notifications

A toast queue: a stack of short messages with icon, color, lifetime, deduplication and a maximum count, responsive (between HUD blocks, or below them on mobile). A game built this itself. The suggestion:

- A `NotificationServer` and a `NotificationStack` control: queue, priorities, rate limit.
- Accessibility: optionally read out via TTS, compatible with subtitles.
- `AchievementPopup` ([Achievements](Achievements)) uses the same queue, so popups and toasts do not overlap.

## GUI: `ResponsiveContainer`

An idea: a `ResponsiveContainer` with rules by width, aspect ratio and safe area.

**Open questions:**

- Which rules and which actions (layout, visibility, theme)?
- How does it relate to the existing containers and anchors?

## Maps: OpenStreetMap data

Support for OpenStreetMap data ([data usage](https://www.openstreetmap.de/nutzen/daten/), [PBF format](https://wiki.openstreetmap.org/wiki/PBF_Format)). Also nodes (`Control`, 2D, 3D) that render a section of a map, and a way to style it (themes).

**Open questions:**

- Which data to read (PBF, other formats) and how much of it fits in memory, also on the web?
- Which nodes: `Control`, 2D, 3D?
- How is the map styled: theme items, or something else?

## Rendering: animated PNG and GIF

Import APNG and GIF files and play them on `Control`, 2D and 3D nodes, for example as a streamed texture that advances its frames by itself. The concept decides the form: a `Texture2D` that changes its frame, `SpriteFrames` made by the importer, or a `VideoStream`. It also covers memory (all frames decoded or streamed) and the web export.

## Physics: 64 collision layers

Collision layers and masks with 64 bits instead of 32, with 64 named physics layers and a 64-button grid in the Inspector. The concept measures the cost first: the layer test is one bitwise AND either way, but the value type changes in the physics servers, in both physics engines, in saved scenes and in the C# and GDExtension bindings. Expected | Measured goes into the concept before any change.

## Audio: mute button node

The "Mute Game" toggle of the Godot 4.5 editor as a `Control` node for games: one button that mutes and unmutes an audio bus (default: Master) and shows its state, next to the existing audio bus slider.

## Editor: paint tool for `DrawableTexture2D`

A small paint window for `DrawableTexture2D` (Godot 4.7), opened with "Edit" in the Inspector: brushes, texture brushes, shapes, fill, eraser, layers and undo, inspired by common paint programs. The same UI is a set of nodes that a running game can use too, for example for drawing or decals.
