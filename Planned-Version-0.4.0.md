# Planned: Version 0.4.0

*Planned for*<br>
*Last updated on 2026-12-26*

![Banner of Truely 0.4.0](images/Whats-New/planned/banner-0.4.0.png)

*What is planned for 0.4.0. Nothing of it can be downloaded yet. The pictures are sketches.*

After [Version 0.3.3](Whats-New-0.3.3)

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
&emsp;2.1\. [Core](#core)<br>
&emsp;2.2\. [File formats](#file-formats)<br>
&emsp;2.3\. [Network](#network)<br>
&emsp;2.4\. [Audio](#audio)<br>
&emsp;2.5\. [Images](#images)<br>
&emsp;2.6\. [Video](#video)<br>
&emsp;2.7\. [2D](#2d)<br>
&emsp;2.8\. [TileMaps](#tilemaps)<br>
&emsp;2.9\. [Maps](#maps)<br>
&emsp;2.10\. [Navigation](#navigation)<br>
&emsp;2.11\. [Physics (2D and 3D)](#physics-2d-and-3d)<br>
&emsp;2.12\. [Rendering (2D and 3D)](#rendering-2d-and-3d)<br>
&emsp;2.13\. [GUI](#gui)<br>
&emsp;2.14\. [Parameters](#parameters)<br>
&emsp;2.15\. [Tests](#tests)<br>
3\. [Feature Descriptions](#feature-descriptions)<br>
&emsp;3.1\. [Core](#core-1)<br>
&emsp;3.2\. [File formats](#file-formats-1)<br>
&emsp;3.3\. [Network](#network-1)<br>
&emsp;3.4\. [Audio](#audio-1)<br>
&emsp;3.5\. [Images](#images-1)<br>
&emsp;3.6\. [Video](#video-1)<br>
&emsp;3.7\. [2D](#2d-1)<br>
&emsp;3.8\. [TileMaps](#tilemaps-1)<br>
&emsp;3.9\. [Maps](#maps-1)<br>
&emsp;3.10\. [Navigation](#navigation-1)<br>
&emsp;3.11\. [Physics (2D and 3D)](#physics-2d-and-3d-1)<br>
&emsp;3.12\. [Rendering (2D and 3D)](#rendering-2d-and-3d-1)<br>
&emsp;3.13\. [GUI](#gui-1)<br>
&emsp;3.14\. [Parameters](#parameters-1)<br>
&emsp;3.15\. [Tests](#tests-1)<br>
4\. [Later ideas](#later-ideas)
<!-- /toc -->

## Tracker

- Milestone: [0.4.0](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/milestone/11)
- Tracker: [#895 Track release 0.4.0](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/895)

## Features

### Core

- [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966) [Add a `TimeSpan` class for durations](#add-a-timespan-class-for-durations)
- [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) [Add a `DateTime` class for dates and times](#add-a-datetime-class-for-dates-and-times)
- [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) [Add a `Stopwatch` class for performance measurement](#add-a-stopwatch-class-for-performance-measurement)
- [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921) [Add an event bus for broadcast events](#add-an-event-bus-for-broadcast-events)
- [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116) [Send notifications to nodes of the scene tree](#send-notifications-to-nodes-of-the-scene-tree)
- [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) [Add more specific values to the `Error` enum](#add-more-specific-values-to-the-error-enum)
- [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) [Add queue and heap methods to `Array`](#add-queue-and-heap-methods-to-array)
- [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922) [Add a node-group tag bitmask next to string groups](#add-a-node-group-tag-bitmask-next-to-string-groups)
- [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) [Add one "app went to background" signal for all platforms](#add-one-app-went-to-background-signal-for-all-platforms)
- [#947](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/947) [Fix the crash at quit caused by static `Callable`s bound to nodes](#fix-the-crash-at-quit-caused-by-static-callables-bound-to-nodes)

### File formats

- [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916) [Store data field after field, with Apache Parquet as a new format](#store-data-field-after-field-with-apache-parquet-as-a-new-format)
- [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919) [Load and save large data files in the background](#load-and-save-large-data-files-in-the-background)
- [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) [Fix silent failures when reading `res://` files missing from the export](#fix-silent-failures-when-reading-res-files-missing-from-the-export)
- [#1616](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1616) [Improve the Create Table window for SQLite](#improve-the-create-table-window-for-sqlite)
- [#1617](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1617) [Keep table rules when the SQLite dock rebuilds a table](#keep-table-rules-when-the-sqlite-dock-rebuilds-a-table)

### Network

- [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925) [Make `HTTPRequest` and `HTTPResponse` usable as resources](#make-httprequest-and-httpresponse-usable-as-resources)

### Audio

- [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927) [Add an `AudioStreamPlayerServer` to manage all players](#add-an-audiostreamplayerserver-to-manage-all-players)
- [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926) [Let one `AudioStreamPlayer` play through many speakers](#let-one-audiostreamplayer-play-through-many-speakers)
- [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952) [Add `AudioStreamTransition` for changes between streams](#add-audiostreamtransition-for-changes-between-streams)
- [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577) [Add next, previous and any track to audio playlists](#add-next-previous-and-any-track-to-audio-playlists)
- [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589) [Run audio commands on a player or a speaker](#run-audio-commands-on-a-player-or-a-speaker)
- [#928](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928) [Add `AudioSpectrumTexture` for live spectrum and waveform textures](#add-audiospectrumtexture-for-live-spectrum-and-waveform-textures)
- [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) [Add a mute button node for games](#add-a-mute-button-node-for-games)
- [#929](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/929) [Add a `Pad` base class and `AudioStreamPad` for soundboards](#add-a-pad-base-class-and-audiostreampad-for-soundboards)
- [#955](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/955) [Add a `CallablePad` that calls functions](#add-a-callablepad-that-calls-functions)
- [#1239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239) [Add an `EventPad` that sends events](#add-an-eventpad-that-sends-events)
- [#3010](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010) [Add `AudioStreamTransitionArea2D` and 3D that change the music of a place](#add-audiostreamtransitionarea2d-and-3d-that-change-the-music-of-a-place)

### Images

- [#931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931) [Add support for animated PNG (APNG) and GIF](#add-support-for-animated-png-apng-and-gif)
- [#959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959) [Add info overlays to screenshots (version, date, system info)](#add-info-overlays-to-screenshots-version-date-system-info)
- [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940) [Add a paint tool for `DrawableTexture2D`](#add-a-paint-tool-for-drawabletexture2d)

### Video

- [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) [Stream a video into a `DrawableTexture2D`](#stream-a-video-into-a-drawabletexture2d)
- [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417) [Add `VideoStreamTransition` for changes between videos](#add-videostreamtransition-for-changes-between-videos)
- [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564) [Add `VideoStreamPlaylist` for videos one after the other](#add-videostreamplaylist-for-videos-one-after-the-other)
- [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602) [Run video commands on a film player](#run-video-commands-on-a-film-player)
- [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958) [Add recording of GIF and WebM in the editor and at runtime](#add-recording-of-gif-and-webm-in-the-editor-and-at-runtime)

### 2D

- [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932) [Add a node that draws thousands of Y-sorted sprites](#add-a-node-that-draws-thousands-of-y-sorted-sprites)

### TileMaps

- [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786) [Share painted tile cells between `TileMapLayer` nodes](#share-painted-tile-cells-between-tilemaplayer-nodes)
- [#2729](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2729) [Add statistics of painted tile cells to the inspector](#add-statistics-of-painted-tile-cells-to-the-inspector)
- [#933](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933) [Add a path graph node for free paths in 2D](#add-a-path-graph-node-for-free-paths-in-2d)

### Maps

- [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936) [Add support for OpenStreetMap data and map nodes](#add-support-for-openstreetmap-data-and-map-nodes)

### Navigation

- [#960](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960) [Add a guide for skill trees, quests, recipes and star maps](#add-a-guide-for-skill-trees-quests-recipes-and-star-maps)

### Physics (2D and 3D)

- [#934](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/934) [Merge static 2D colliders into chunks for faster physics](#merge-static-2d-colliders-into-chunks-for-faster-physics)
- [#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945) [Increase collision layers from 32 to 64](#increase-collision-layers-from-32-to-64)
- [#961](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/961) [Add `CollisionChunk3D` for merged static colliders](#add-collisionchunk3d-for-merged-static-colliders)

### Rendering (2D and 3D)

- [#935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935) [Send many draw commands to the GPU as one batch](#send-many-draw-commands-to-the-gpu-as-one-batch)
- [#954](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/954) [Add `TexturePath2D` and `TexturePath3D` for a texture band along a path](#add-texturepath2d-and-texturepath3d-for-a-texture-band-along-a-path)
- [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011) [Add `EnvironmentTransition` and the areas that change the environment](#add-environmenttransition-and-the-areas-that-change-the-environment)

### GUI

- [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938) [Add named color tokens with light, dark and high-contrast variants](#add-named-color-tokens-with-light-dark-and-high-contrast-variants)
- [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937) [Add a chart control that draws data points as a graph](#add-a-chart-control-that-draws-data-points-as-a-graph)
- [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962) [Add a container that adapts its layout to the screen size](#add-a-container-that-adapts-its-layout-to-the-screen-size)
- [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) [Use transition screens from tweens](#use-transition-screens-from-tweens)
- [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939) [Add toast notifications](#add-toast-notifications)
- [#1115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115) [Send notifications of the device](#send-notifications-of-the-device)
- [#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946) [Add a `BitmaskEdit` control for bit flags](#add-a-bitmaskedit-control-for-bit-flags)
- [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316) [Add a range slider with two handles](#add-a-range-slider-with-two-handles)
- [#3047](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3047) [Add `RefTextureRect` to set a texture by its path](#add-reftexturerect-to-set-a-texture-by-its-path)
- [#3123](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3123) [Add `set_cached` methods for textures, sounds and videos](#add-set_cached-methods-for-textures-sounds-and-videos)

### Parameters

- [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949) [Add a `--user-dir` start parameter to choose the `user://` folder](#add-a---user-dir-start-parameter-to-choose-the-user-folder)
- [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) [Add an `ApplicationParameterServer` to read the start parameters](#add-an-applicationparameterserver-to-read-the-start-parameters)

### Tests

- [#924](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/924) [Add unit tests in code with `@test` and `[Test]`](#add-unit-tests-in-code-with-test-and-test)
- [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) [Fix misleading `class_name` errors in headless and check-only runs](#fix-misleading-class_name-errors-in-headless-and-check-only-runs)

## Feature Descriptions

### Core

#### Add a `TimeSpan` class for durations

**State:** 🟢 Released · **ClassRef:** [`TimeSpan`](Class-TimeSpan), [`TimeSpanDialog`](Class-TimeSpanDialog), [`TimeSpanPicker`](Class-TimeSpanPicker), [`TimeSpanPickerButton`](Class-TimeSpanPickerButton) · **Guide:** [Durations](Durations) · **Issue:** [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966) · **PR:** [!2411](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2411)

<a href="Durations"><img src="images/Durations/time-span-picker-states.png" alt="Drawing of the TimeSpanPicker: filled, empty, disabled, at the upper limit, at the lower limit, and negative" width="100%"></a>

[`TimeSpan`](Class-TimeSpan) is one value for a duration, read as days, hours, minutes, seconds or milliseconds. [`DateTime`](Class-DateTime) calculates with it and [`Stopwatch`](Class-Stopwatch) gives it back, so it is built first. With [`TimeSpanPicker`](Class-TimeSpanPicker) a player sets a duration.

---

#### Add a `DateTime` class for dates and times

**State:** 🟢 Released · **ClassRef:** [`DateTime`](Class-DateTime), [`DateTimeDialog`](Class-DateTimeDialog), [`DateTimePicker`](Class-DateTimePicker), [`DateTimePickerButton`](Class-DateTimePickerButton) · **Guide:** [Dates and Times](Dates-And-Times) · **Issue:** [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) · **PR:** [!2714](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2714)

**Needs:** [Add a `TimeSpan` class for durations](#add-a-timespan-class-for-durations)

<a href="Dates-And-Times"><img src="images/DateTime/script-editor-date.png" alt="Sketch of the script editor: the hour of a date is changed, a warning for a change to a copy, and the error for month 13 in the output" width="100%"></a>

[`DateTime`](Class-DateTime) is one value for a date and a time, for GDScript and C#. C++ extensions [use it through `Variant`](Durations#c-gdextension). You compare it, add days and save it. Inside it is UTC, and a player sees local time.

- In C# it is `Godot.DateTime`, next to `System.DateTime`.
- There is no database of time zone names, only fixed offsets and the zone of the system.

<a href="Dates-And-Times"><img src="images/Dates-And-Times/date-time-picker-states.png" alt="Drawing of the DateTimePicker: filled, empty, disabled, at the earliest limit, at the latest limit and with a Clear button" width="100%"></a>

[`DateTimePicker`](Class-DateTimePicker) is a calendar with a clock for [`DateTime`](Class-DateTime) values. It also comes as a button ([`DateTimePickerButton`](Class-DateTimePickerButton)) and a dialog ([`DateTimeDialog`](Class-DateTimeDialog)), and the inspector uses it.

---

#### Add a `Stopwatch` class for performance measurement

**State:** 🟢 Released · **ClassRef:** [`Stopwatch`](Class-Stopwatch) · **Guide:** [Measuring code](Measuring-Code) · **Issue:** [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) · **PR:** [!2712](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2712)

**Needs:** [Add a `TimeSpan` class for durations](#add-a-timespan-class-for-durations), [Add a `DateTime` class for dates and times](#add-a-datetime-class-for-dates-and-times)

<a href="Measuring-Code"><img src="images/Measuring-Code/script-editor.png" alt="Sketch of the script editor: the list of calls, the tooltip of elapsed, the error for a time set by mistake and for a name already taken" width="100%"></a>

[`Stopwatch`](Class-Stopwatch) measures how long your code takes: start, stop, reset, restart, read. The result is a [`TimeSpan`](Class-TimeSpan), so the unit is always clear.

---

#### Add an event bus for broadcast events

**State:** 🟢 Released · **ClassRef:** [`EventServer`](Class-EventServer) · **Guide:** [Broadcast Events](Broadcast-Events) · **Issue:** [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921) · **PR:** [!2636](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2636)

<a href="Broadcast-Events"><img src="images/Broadcast-Events/game-arena.png" alt="Sketch of the arena before and after two events: score, quest, boss bar and message have changed" width="100%"></a>

[`EventServer`](Class-EventServer) sends an event to everybody who listens. The sender knows none of them. Listeners filter by event name or by sender.

- A list of event names protects against typos, with suggestions in the script editor.
- A tab "Events" in the debugger shows what was sent.

---

#### Send notifications to nodes of the scene tree

**State:** 🟢 Released · **ClassRef:** [`SceneNotificationServer`](Class-SceneNotificationServer) · **Guide:** [Scene Notifications](Scene-Notifications) · **Issue:** [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116) · **PR:** [!2637](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2637)

Night falls, and lamps, shops and animals react in their `_notification(what)`. A `SceneNotificationServer` gives the name `village/night` a number that nobody else has and sends it to all nodes, a subtree, a group or a class. A large sending can be spread over several frames. A tab in the debugger shows which nodes got it.

---

#### Add more specific values to the `Error` enum

**State:** 🟢 Released · **ClassRef:** [`DataTableContainer`](Class-DataTableContainer), [`GlobalScope`](Class-GlobalScope), [`HTTPServer`](Class-HTTPServer), [`HTTPServerResponse`](Class-HTTPServerResponse), [`ResourceSaveResult`](Class-ResourceSaveResult), [`SQLiteSerializer`](Class-SQLiteSerializer), [`SaveRequest`](Class-SaveRequest), [`TransitionScreen`](Class-TransitionScreen) · **Guide:** [Specific errors](Specific-Errors) · **Issue:** [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) · **PR:** [!2633](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2633)

<a href="Specific-Errors"><img src="images/Specific-Errors/game-save-failed.png" alt="Four messages of a save menu, one for each cause" width="100%"></a>

`Error` gets 35 new values. 31 are general words for every situation, such as `ERR_NOT_READY`, `ERR_CANCELED`, `ERR_BROKEN`, `ERR_NOT_ENOUGH`, `ERR_FULL` or `ERR_FORBIDDEN`, so your own functions find a fitting error without own codes. Four name an exact cause: disk full, path is a folder, folder not empty, port in use. Engine functions return exact causes only if the project setting `application/run/specific_errors` is on. The existing values keep their numbers, so old projects do not break.

---

#### Add queue and heap methods to `Array`

**State:** 🟢 Released · **ClassRef:** [`Array`](Class-Array) · **Guide:** [Queues, stacks and priorities with Array](Array-Queues-And-Heaps) · **Issue:** [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) · **PR:** [!2697](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2697)

<a href="Array-Queues-And-Heaps"><img src="images/Array-Queues-And-Heaps/game-battle.png" alt="Battle screen with the next turns, the waiting line at the gate and the best scores" width="100%"></a>

`Array` stays the one type for lists, stacks and queues. `pop_front()` and the new `enqueue()` / `dequeue()` become fast (today every call moves all elements), and `enqueue_by_priority()`, `dequeue_by_priority()` and `peek_by_priority()` turn any array into a priority queue. Both ends also get the names you know from other languages, such as `add_front()`, `remove_back()`, `push()` and `pop()`. `insert_sorted()` keeps an array sorted next to `bsearch()`. Works in GDScript, C# and C++, typed and untyped.

---

#### Add a node-group tag bitmask next to string groups

**State:** 🟢 Released · **ClassRef:** [`Node`](Class-Node), [`SceneTree`](Class-SceneTree) · **Guide:** [Node Tags](Node-Tags) · **Issue:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922) · **PR:** [!2632](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2632)

<a href="Node-Tags"><img src="images/Node-Tags/node-tags-inspector.png" alt="Sketch of the inspector: the Node Tags grid without tags, with tags, with its menu, without names, with all 64 squares, as a field of a script and read-only" width="100%"></a>

Every `Node` can carry up to 64 named tags, next to its string groups. One check answers for several tags at once, and one call lists all nodes that have them. You set the tags in the inspector.

---

#### Add one "app went to background" signal for all platforms

**State:** 🟢 Released · **ClassRef:** [`ApplicationServer`](Class-ApplicationServer), [`DisplayServer`](Class-DisplayServer), [`Window`](Class-Window) · **Guide:** [App in the background](App-In-Background) · **Issue:** [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) · **PR:** [!2669](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2669)

<a href="App-In-Background"><img src="images/App-In-Background/game-phone.png" alt="Phone with the running level, the home screen and the pause menu after the return" width="100%"></a>

[`ApplicationServer`](Class-ApplicationServer) tells your game once that the player left it, the same on all platforms and on the web. [Statistics](Statistics) and [Achievements](Achievements) save at that moment. `Window` also gets signals for minimized, maximized and restored.

---

#### Fix the crash at quit caused by static `Callable`s bound to nodes

**State:** 🟢 Released · **ClassRef:** · **Guide:** · **Issue:** [#947](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/947) · **PR:**

A static `Callable` bound to a node crashed the game while it closed (exit code 134). The research shows that a fix in Godot 4.8 solved it, so release 0.3.1 and later are fine. New is a check in the test project, in GDScript and C#, so it stays solved.

---

### File formats

#### Store data field after field, with Apache Parquet as a new format

**State:** 🟢 Released · **ClassRef:** [`ParquetDeserializer`](Class-ParquetDeserializer), [`ParquetOptions`](Class-ParquetOptions), [`ParquetReader`](Class-ParquetReader), [`ParquetSerializer`](Class-ParquetSerializer), [`ParquetWriter`](Class-ParquetWriter) · **Guide:** [Compact table files](Compact-Table-Files) · **Issue:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916) · **PR:**

<a href="Compact-Table-Files"><img src="images/Compact-Table-Files/tables-dock-parquet.png" alt="Tables dock with a Parquet file" width="100%"></a>

Today a [`BinaryLayout`](Class-BinaryLayout) file holds one record after the other. A setting lets it hold one field after the other: all ids, then all names, then all prices. One field then loads alone. Apache Parquet comes as its own format for flat tables: small files that know their columns and types. `BinaryLayout` stays.

- The Tables dock shows Parquet files and changes them with Edit Mode. Save writes the whole file again.
- A Parquet file with a column the engine cannot read is view only, with a banner that says why.
- One value of a binary file can be overwritten at its place.
- JSON with one list per field is not built: it is as large as CSV ([#917](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/917)).

---

#### Load and save large data files in the background

**State:** 🟢 Released · **ClassRef:** [`DataTableView`](Class-DataTableView), [`EditorSettings`](Class-EditorSettings), [`LoadRequest`](Class-LoadRequest) · **Guide:** [Load and save large data files in the background](Background-Data-Files) · **Issue:** [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919) · **PR:**

<a href="Background-Data-Files"><img src="images/Background-Data-Files/game-loading.png" alt="Loading screen with a progress bar and Cancel, saving sign, message after an error" width="100%"></a>

Data files load and save in the background in every format, with progress and cancel, so the game does not stall. After a failure or a cancel, your data and the old file are as before. The Tables dock opens large CSV, JSON and Parquet files page by page.

---

#### Fix silent failures when reading `res://` files missing from the export

**State:** 🟢 Released · **ClassRef:** · **Guide:** · **Issue:** [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) · **PR:** [!2725](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2725)

In the editor `res://credits.txt` opens, in the exported game the text is empty and the console says nothing. This is true for `FileAccess`, `ConfigFile` and `DirAccess`. New: the exported game prints one warning per missing file, with the reason and the fix.

---

#### Improve the Create Table window for SQLite

**State:** 🟢 Released · **ClassRef:** [`DataMapperOptions`](Class-DataMapperOptions), [`SQLiteDatabase`](Class-SQLiteDatabase), [`SQLiteOptions`](Class-SQLiteOptions), [`SQLiteSerializer`](Class-SQLiteSerializer) · **Guide:** [Create SQLite tables](Create-SQLite-Tables) · **Issue:** [#1616](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1616) · **PR:** [!2929](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2929)

<a href="Create-SQLite-Tables"><img src="images/Create-Table/list-from-class.png" alt="Sketch of the New Table window: columns from a class, a trash button per column, and the tabs Column List and Advanced" width="100%"></a>

The New Table window makes a table from one of your classes, by hand in a list, or from a `CREATE TABLE` statement you paste. Every column has a trash button, Key is a choice in words and References picks a table and column.

- A checkbox leaves out inherited properties.
- The tabs "Column List" and "Advanced" (the SQLite code) show the same table.
- Changing tables that exist is [another feature](#keep-table-rules-when-the-sqlite-dock-rebuilds-a-table).

---

#### Keep table rules when the SQLite dock rebuilds a table

**State:** 🟢 Released · **ClassRef:** · **Guide:** [SQLite Database Dock](SQLite-Database-Dock#change-a-column-and-keep-the-rules) · **Issue:** [#1617](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1617) · **PR:** [!2967](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2967)

**Needs:** [Improve the Create Table window for SQLite](#improve-the-create-table-window-for-sqlite)

<a href="SQLite-Database-Dock#change-a-column-and-keep-the-rules"><img src="images/Table-Rules/all-rules-stay.png" alt="Sketch of the SQLite Database dock: the question before a table is rebuilt says that all rules stay" width="100%"></a>

A change in the Columns tab builds the table again. Today rules such as `UNIQUE`, `CHECK` and `FOREIGN KEY` get lost there. New: they stay, and a rule that cannot stay is named before anything changes.

- **Duplicate** copies the rules too.
- It is built after [#1616](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1616) and [#1687](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1687).

---

### Network

#### Make `HTTPRequest` and `HTTPResponse` usable as resources

**State:** 🟢 Released · **ClassRef:** [`HTTPResponse`](Class-HTTPResponse) · **Guide:** [Saved HTTP responses](Saved-HTTP-Responses) · **Issue:** [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925) · **PR:** [!2663](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2663)

<a href="Saved-HTTP-Responses"><img src="images/Saved-HTTP-Responses/game.png" alt="Sketch of the game: the board online, offline with the saved list, without a file and with a broken file" width="100%"></a>

[`HTTPResponse`](Class-HTTPResponse) becomes a resource that holds only the data. Save the last answer of your server and show it without a network, or write one by hand to test "server is down". The request has been a resource since 0.3.1: [`HTTPRequestTarget`](Class-HTTPRequestTarget). [`HTTPRequest`](Class-HTTPRequest) sends it, as today.

---

### Audio

#### Add an `AudioStreamPlayerServer` to manage all players

**State:** 🟢 Released · **ClassRef:** [`AudioStreamPlayerServer`](Class-AudioStreamPlayerServer) · **Guide:** [Controlling All Audio Players](Controlling-All-Audio-Players) · **Issue:** [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927) · **PR:**

<a href="Controlling-All-Audio-Players"><img src="images/Controlling-All-Audio-Players/game-two-levels.png" alt="Sketch of the game: forest, cutscene without steps, cave and back in the forest, with the same music" width="100%"></a>

One server finds and controls every `AudioStreamPlayer`, `AudioStreamPlayer2D` and `AudioStreamPlayer3D`, by name or by path. A name can match many players, for example the "Steps" of all enemies. It also runs `AudioCommand`s and plays music that goes on when the scene changes.

- A tab "Audio Players" in the debugger lists them.
- `AudioMixerServer` stays, for music with a queue and ducking.

---

#### Let one `AudioStreamPlayer` play through many speakers

**State:** 🟢 Released · **ClassRef:** [`AudioServer`](Class-AudioServer), [`AudioSpeaker`](Class-AudioSpeaker), [`AudioSpeaker2D`](Class-AudioSpeaker2D), [`AudioSpeaker3D`](Class-AudioSpeaker3D) · **Guide:** [Audio Speakers](Audio-Speakers) · **Issue:** [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926) · **PR:** [!2932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2932)

A song plays once on an audio bus and comes out of as many speakers as you place, all exactly together. `AudioSpeaker2D` and `AudioSpeaker3D` have a place, `AudioSpeaker` is equally loud everywhere. While a speaker plays a bus, the bus is heard only through its speakers, and each bus can change that.

Notes and diagrams: [Audio speakers and video textures](Planned-Version-0.4.0-Speakers-And-Video-Textures)

---

#### Add `AudioStreamTransition` for changes between streams

**State:** 🟢 Released · **ClassRef:** [`AudioStreamTransition`](Class-AudioStreamTransition), [`AudioStreamTransitionRule`](Class-AudioStreamTransitionRule), [`AudioStreamTransitions`](Class-AudioStreamTransitions) · **Guide:** [Stream Transitions](Stream-Transitions) · **Issue:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952) · **PR:**

<a href="Stream-Transitions"><img src="images/Stream-Transitions/game-arena.png" alt="Sketch of a game: before the arena the calm music plays, in the arena it fades out while the fight music fades in" width="100%"></a>

The player enters a fight, and the calm music turns into fight music. [`AudioStreamTransition`](Class-AudioStreamTransition) is a file that says how: cut, crossfade, or fade out and then in. One call on a player runs it.

- One [`AudioStreamTransitions`](Class-AudioStreamTransitions) for the whole game holds the rules "from this song to that song".
- Changes on the beat stay the job of `AudioStreamInteractive`.

---

#### Add next, previous and any track to audio playlists

**State:** 🟢 Released · **ClassRef:** [`AudioStreamPlayer`](Class-AudioStreamPlayer), [`AudioStreamPlayer2D`](Class-AudioStreamPlayer2D), [`AudioStreamPlayer3D`](Class-AudioStreamPlayer3D), [`AudioStreamPlayerServer`](Class-AudioStreamPlayerServer), [`AudioStreamPlaylist`](Class-AudioStreamPlaylist) · **Guide:** [Audio Playlist Navigation](Audio-Playlist-Navigation) · **Issue:** [#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577) · **PR:**

**Needs:** [Add `AudioStreamTransition` for changes between streams](#add-audiostreamtransition-for-changes-between-streams)

<a href="Audio-Playlist-Navigation"><img src="images/Audio-Playlist-Navigation/game-radio.png" alt="Sketch of a radio in a game: a song plays, the next one after a press on Next, and a random order" width="100%"></a>

Four buttons as on a music player, `[<] [<<] [>>] [>]`: start the song again, the previous one, the next one, end the song. One more call goes to any song of an [`AudioStreamPlaylist`](Class-AudioStreamPlaylist), and [`AudioStreamPlayerServer`](Class-AudioStreamPlayerServer#next-and-previous-track) has all five for many players. With `loop` of the list, it goes around both ends, and a random order is followed as it was heard. The change sounds as at the end of a song, with the transitions of [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952), which comes first. Films get the same calls in [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564).

---

#### Run audio commands on a player or a speaker

**State:** 🟢 Released · **ClassRef:** [`AudioCommand`](Class-AudioCommand), [`AudioMixerServer`](Class-AudioMixerServer), [`AudioStreamPlayerServer`](Class-AudioStreamPlayerServer) · **Guide:** [Audio Commands On Players](Audio-Commands-On-Players) · **Issue:** [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589) · **PR:**

**Needs:** [Add an `AudioStreamPlayerServer` to manage all players](#add-an-audiostreamplayerserver-to-manage-all-players), [Let one `AudioStreamPlayer` play through many speakers](#let-one-audiostreamplayer-play-through-many-speakers), [Add next, previous and any track to audio playlists](#add-next-previous-and-any-track-to-audio-playlists)

<a href="Audio-Commands-On-Players"><img src="images/Audio-Commands-On-Players/car-radio-chain-v2.png" alt="Sketch of a car radio: outside, the door closes, the settings menu with buses, and the chain of volumes" width="100%"></a>

An [`AudioCommand`](Class-AudioCommand) runs right on an audio player or a speaker with `execute()`. "Next", "Previous", "Set Queue Index" and the new "Restart Track" and "Finish Track" move the playlist of a player ([#1577](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577)). A speaker fades its volume by command; player, bus and speaker volumes add up like a music app, a cable and the knob of a box. The inspector shows only the fields a command uses. Films have their own commands, see [Video Commands](Video-Commands).

---

#### Add `AudioSpectrumTexture` for live spectrum and waveform textures

**State:** 🟢 Released · **ClassRef:** [`AudioSpectrumTexture`](Class-AudioSpectrumTexture) · **Guide:** [Audio Spectrum Texture](Audio-Spectrum-Texture) · **Issue:** [#928](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928) · **PR:**

<a href="Audio-Spectrum-Texture"><img src="images/Audio-Spectrum-Texture/game-radio-and-menu.png" alt="A radio and a menu that move to the sound" width="100%"></a>

[`AudioSpectrumTexture`](Class-AudioSpectrumTexture) is a live texture with the spectrum or the waveform of an audio bus or of one player, for example a radio in the level. The inspector shows it live. Two shaders are ready in the "Create Shader" dialog: bars and an electric line.

---

#### Add a mute button node for games

**State:** 🟢 Released · **ClassRef:** [`AudioBusMuteButton`](Class-AudioBusMuteButton) · **Guide:** [Audio Bus Mute Button](Audio-Bus-Mute-Button) · **Issue:** [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) · **PR:** [!2666](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2666)

<a href="Audio-Bus-Mute-Button"><img src="images/Audio-Bus-Mute-Button/game-audio-menu.png" alt="Sketch of an audio menu with sliders and mute buttons, and of one mute button alone in a game" width="100%"></a>

[`AudioBusMuteButton`](Class-AudioBusMuteButton) mutes and unmutes one audio bus ("Master" by default) and shows its state. It follows sliders and scripts, and it saves the choice like `AudioBusHSlider`.

---

#### Add a `Pad` base class and `AudioStreamPad` for soundboards

**State:** 🟢 Released · **ClassRef:** [`AudioStreamPad`](Class-AudioStreamPad), [`Pad`](Class-Pad), [`PadConfig`](Class-PadConfig), [`SoundBank`](Class-SoundBank) · **Guide:** [Soundboards](Soundboards) · **Issue:** [#929](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/929) · **PR:** [!2918](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2918)

<a href="Soundboards"><img src="images/Soundboards/game-soundboards.png" alt="Sketch of four boards: a drum kit, a board for a game master, a phone with two fingers and a board with two pages" width="100%"></a>

[`Pad`](Class-Pad) is a colored button that reacts to mouse, finger, key, gamepad or MIDI note. [`AudioStreamPad`](Class-AudioStreamPad) plays sounds by name, also as loops. The names and sounds are in a [`SoundBank`](Class-SoundBank). Several pads can share their settings with a [`PadConfig`](Class-PadConfig).

---

#### Add a `CallablePad` that calls functions

**State:** 🟢 Released · **ClassRef:** [`CallablePad`](Class-CallablePad) · **Guide:** [Action Boards](Action-Boards) · **Issue:** [#955](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/955) · **PR:** [!2954](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2954)

**Needs:** [Add a `Pad` base class and `AudioStreamPad` for soundboards](#add-a-pad-base-class-and-audiostreampad-for-soundboards)

<a href="Action-Boards"><img src="images/Action-Boards/game-action-board.png" alt="Sketch of an action board beside an arena: at the start, after the next wave, and with fog and rain on" width="100%"></a>

[`CallablePad`](Class-CallablePad) calls functions by name when it is pressed, like a Stream Deck in your game. It can run other calls when it goes off. The calls come from a [`NamedCalls`](Class-NamedCalls) file, which exists already.

---

#### Add an `EventPad` that sends events

**State:** 🟢 Released · **ClassRef:** [`EventPad`](Class-EventPad), [`NamedEvent`](Class-NamedEvent), [`NamedEvents`](Class-NamedEvents) · **Guide:** [Event Boards](Event-Boards) · **Issue:** [#1239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239) · **PR:**

**Needs:** [Add a `Pad` base class and `AudioStreamPad` for soundboards](#add-a-pad-base-class-and-audiostreampad-for-soundboards), [Add a `CallablePad` that calls functions](#add-a-callablepad-that-calls-functions), [Add an event bus for broadcast events](#add-an-event-bus-for-broadcast-events)

<a href="Event-Boards"><img src="images/Event-Boards/game-event-board.png" alt="Sketch of an event board beside the game: before, after the dragon, and with a storm" width="100%"></a>

[`EventPad`](Class-EventPad) sends one or more events through [`EventServer`](Class-EventServer) when it is pressed. The pad "Dragon" sends `dragon/appears`. The roar and the spawner listen, and the pad knows neither. [`NamedEvents`](Class-NamedEvents) keeps events with their values in a file.

---

#### Add `AudioStreamTransitionArea2D` and 3D that change the music of a place

**State:** 🟢 Released · **ClassRef:** [`AudioStreamTransitionArea2D`](Class-AudioStreamTransitionArea2D), [`AudioStreamTransitionArea3D`](Class-AudioStreamTransitionArea3D) · **Guide:** [Stream Transition Areas](Stream-Transition-Areas) · **Issue:** [#3010](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010) · **PR:**

**Needs:** [Add `AudioStreamTransition` for changes between streams](#add-audiostreamtransition-for-changes-between-streams), [Run audio commands on a player or a speaker](#run-audio-commands-on-a-player-or-a-speaker)

<a href="Stream-Transition-Areas"><img src="images/Stream-Transition-Areas/inspector-filled-v3.png" alt="Sketch of the inspector of a stream transition area over a city: what each audio player does on enter and on exit" width="100%"></a>

The player walks out of the rain into a city: the city music comes in, the rain goes out, and nobody writes a script. An [`AudioStreamTransitionArea2D`](Class-AudioStreamTransitionArea2D) or [`AudioStreamTransitionArea3D`](Class-AudioStreamTransitionArea3D) covers the whole place, and you say per audio player what happens on enter and on exit: change the stream, fade out or run an audio command.

- Particles, weather and a sound that depends on the position inside the area are not part of it.

---

### Images

#### Add support for animated PNG (APNG) and GIF

**State:** 🟢 Released · **ClassRef:** [`AnimatedImage`](Class-AnimatedImage), [`AnimatedImageTexture`](Class-AnimatedImageTexture) · **Guide:** [Animated images](Animated-Images) · **Issue:** [#931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931) · **PR:**

<a href="Animated-Images"><img src="images/Animated-Images/game.png" alt="Chat with emotes" width="100%"></a>

Put a GIF or an animated PNG into your project and it moves: in menus, on sprites and in 3D. [`AnimatedImageTexture`](Class-AnimatedImageTexture) plays it. The same files load while the game runs, for example from a download. `SpriteFrames` can be made from the same file.

---

#### Add info overlays to screenshots (version, date, system info)

**State:** 🟢 Released · **ClassRef:** [`ScreenshotOverlayServer`](Class-ScreenshotOverlayServer) · **Guide:** [Screenshot Overlays](Screenshot-Overlays) · **Issue:** [#959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959) · **PR:**

Screenshots of the [screenshot server](Screenshots) can show where they come from: application title, engine version, CPU, GPU, RAM, date and time. You choose a box or one line and one of the four corners, or use your own scene. This is the base of a "Report a problem" feature.

---

#### Add a paint tool for `DrawableTexture2D`

**State:** 🟢 Released · **ClassRef:** [`DrawableTexture2D`](Class-DrawableTexture2D), [`PaintBrush`](Class-PaintBrush), [`PaintCanvas`](Class-PaintCanvas), [`PaintEditor`](Class-PaintEditor), [`PaintLayer`](Class-PaintLayer), [`PaintLayerPanel`](Class-PaintLayerPanel), [`PaintPicture`](Class-PaintPicture), [`PaintStep`](Class-PaintStep), [`PaintToolbar`](Class-PaintToolbar) · **Guide:** [Paint-On-Textures](Paint-On-Textures) · **Issue:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940) · **PR:**

<a href="Paint-On-Textures"><img src="images/Paint-On-Textures/paint-window.png" alt="Sketch of the paint window with toolbar, canvas and layers, the dialog for a new picture and the message for float colors" width="100%"></a>

"Edit" in the inspector opens a small paint window for a [`DrawableTexture2D`](Class-DrawableTexture2D): brush, shapes, fill, eraser, layers and undo. The same parts are controls for a running game, and a script can paint too. A painted texture is saved with its layers.

---

### Video

#### Stream a video into a `DrawableTexture2D`

**State:** 🟢 Released · **ClassRef:** [`VideoStreamPlayer`](Class-VideoStreamPlayer) · **Guide:** [Video On Many Surfaces](Video-On-Many-Surfaces) · **Issue:** [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) · **PR:** [!2667](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2667)

<a href="Video-On-Many-Surfaces"><img src="images/Video-On-Many-Surfaces/game-club.png" alt="Sketch of a club with the same music video on three TVs, on a billboard and in the menu" width="100%"></a>

[`VideoStreamPlayer`](Class-VideoStreamPlayer) writes its picture into a [`DrawableTexture2D`](Class-DrawableTexture2D). Any number of controls, sprites and materials show it: a menu, a sprite, a screen in the 3D world. You set it up in the inspector, without code. For every picture the texture becomes transparent first, then the video is drawn on top.

First notes and diagrams: [Audio speakers and video textures](Planned-Version-0.4.0-Speakers-And-Video-Textures)

---

#### Add `VideoStreamTransition` for changes between videos

**State:** 🟢 Released · **ClassRef:** [`VideoStreamTransition`](Class-VideoStreamTransition), [`VideoStreamTransitionRule`](Class-VideoStreamTransitionRule), [`VideoStreamTransitions`](Class-VideoStreamTransitions) · **Guide:** [Video Transitions](Video-Transitions) · **Issue:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417) · **PR:**

<a href="Video-Transitions"><img src="images/Video-Transitions/game-films.png" alt="Sketch of two TVs in a room that change the channel together with a wipe" width="100%"></a>

One line of script changes a [`VideoStreamPlayer`](Class-VideoStreamPlayer) from one film to another, without an empty frame. A [`VideoStreamTransition`](Class-VideoStreamTransition) says how: a cut, a crossfade, through a color or with your own shader. A [list of rules](Class-VideoStreamTransitions) says which change belongs to which two films. It is planned after the video in a texture ([#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)) and the changes between sounds ([#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)).

---

#### Add `VideoStreamPlaylist` for videos one after the other

**State:** 🟢 Released · **ClassRef:** [`VideoStreamPlaylist`](Class-VideoStreamPlaylist) · **Guide:** [Video Playlists](Video-Playlists) · **Issue:** [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564) · **PR:**

**Needs:** [Add `VideoStreamTransition` for changes between videos](#add-videostreamtransition-for-changes-between-videos)

<a href="Video-Playlists"><img src="images/Video-Playlists/game-intro.png" alt="Sketch of an intro: the studio film, the change to the next film, and the menu after the last one" width="100%"></a>

A [`VideoStreamPlaylist`](Class-VideoStreamPlaylist) shows several films one after the other in one player, without an empty frame between them. The four buttons of a music player, `[<] [<<] [>>] [>]`, and one call to any film. `loop`, `loop_track` and `shuffle` belong to the list, as for sounds; `loop_track` repeats one film. The films cut, or flow into each other with the transitions of [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417), which comes first.

---

#### Run video commands on a film player

**State:** 🟢 Released · **ClassRef:** [`VideoCommand`](Class-VideoCommand), [`VideoCommands`](Class-VideoCommands) · **Guide:** [Video Commands](Video-Commands) · **Issue:** [#1602](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602) · **PR:** [#2973](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2973)

**Needs:** [Add `VideoStreamTransition` for changes between videos](#add-videostreamtransition-for-changes-between-videos), [Add `VideoStreamPlaylist` for videos one after the other](#add-videostreamplaylist-for-videos-one-after-the-other), [Run audio commands on a player or a speaker](#run-audio-commands-on-a-player-or-a-speaker)

<a href="Video-Commands"><img src="images/Video-Commands/tv-remote.png" alt="Sketch of a TV with a remote: start again, back, next, end" width="100%"></a>

A [`VideoCommand`](Class-VideoCommand) is one film action as data: play, stop, pause, seek, next film, lower the film sound with a fade, change the speed. `execute()` runs it on a [`VideoStreamPlayer`](Class-VideoStreamPlayer), a [`VideoCommands`](Class-VideoCommands) list runs several. The four buttons of a TV remote need no script of their own, and a cutscene can skip to the next film from an `AnimationPlayer` track. It comes after the playlists ([#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564)), the changes between films ([#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)) and the audio commands ([#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589)).

---

#### Add recording of GIF and WebM in the editor and at runtime

**State:** 🟢 Released · **ClassRef:** [`ClipRecorderServer`](Class-ClipRecorderServer), [`ClipRecordingOptions`](Class-ClipRecordingOptions) · **Guide:** [Record Clips](Record-Clips) · **Issue:** [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958) · **PR:**

<a href="Record-Clips"><img src="images/Record-Clips/game.png" alt="Sketch of a jump game with a bar below: ready, recording, saving, saved, failed" width="100%"></a>

One call records the running game as WebM with sound or as GIF, while the player plays on. [`ClipRecorderServer`](Class-ClipRecorderServer) puts the clip next to the screenshots. Movie Maker writes both formats, too. For WebM only the source code of the encoder is in the engine today. It is switched off and not built, so it has to be added to the build. GIF needs a small writer of its own.

---

### 2D

#### Add a node that draws thousands of Y-sorted sprites

**State:** 🟢 Released · **ClassRef:** [`PlacedSprites`](Class-PlacedSprites), [`SpriteLayer`](Class-SpriteLayer), [`SpriteSet`](Class-SpriteSet), [`SpriteSetEntry`](Class-SpriteSetEntry) · **Guide:** [Free Sprites](Free-Sprites) · **Issue:** [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932) · **PR:**

A `SpriteLayer` draws thousands of sprites at free positions, for example a forest with an army. Each one is sorted by its feet with tiles and other nodes, exact to 1 pixel. A `SpriteSet` says what can be drawn, and `PlacedSprites` says what stands where. A dock places and scatters them, each sprite can play its own animation, and parts of the map can be turned off.

---

### TileMaps

#### Share painted tile cells between `TileMapLayer` nodes

**State:** 🟢 Released · **ClassRef:** [`TileMapCells`](Class-TileMapCells) · **Guide:** [Shared Tile Cells](Shared-Tile-Cells) · **Issue:** [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786) · **PR:** [!2889](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2889)

<a href="Shared-Tile-Cells"><img src="images/Shared-Tile-Cells/shared-cells-viewport.png" alt="Walls painted in one layer get their shadow at once, until the layer is made unique" width="100%"></a>

Painted cells and their path data live in a resource, [`TileMapCells`](Class-TileMapCells), that several `TileMapLayer` nodes share. Before you paint, the editor shows that the cells are shared. "Make Unique" gives one layer its own copy.

---

#### Add statistics of painted tile cells to the inspector

**State:** 🟢 Released · **ClassRef:** [`TileMapCells`](Class-TileMapCells), [`TileMapLayer`](Class-TileMapLayer) · **Guide:** [Tile Cell Statistics](Tile-Cell-Statistics) · **Issue:** [#2729](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2729) · **PR:**

**Needs:** [Share painted tile cells between `TileMapLayer` nodes](#share-painted-tile-cells-between-tilemaplayer-nodes)

<a href="Tile-Cell-Statistics"><img src="images/Tile-Cell-Statistics/cell-statistics-inspector.png" alt="Sketch of the section Cell Statistics in the inspector: totals, and one row per tile with its picture, cells and share" width="100%"></a>

Select a `TileMapLayer` or a [`TileMapCells`](Class-TileMapCells) file, and the inspector shows what is painted: the number of cells, the smallest and largest coordinate, and every tile with its picture, its count and its share. A click on a tile selects its cells in the map. Cells whose tile is missing in the TileSet stand on top with a warning. Nothing is saved for it: names and pictures come from the layers that show the cells.

---

#### Add a path graph node for free paths in 2D

**State:** 🟢 Released · **ClassRef:** [`PathGraph2D`](Class-PathGraph2D), [`WaypointGraph2D`](Class-WaypointGraph2D) · **Guide:** [Free Paths in 2D](Free-Paths-In-2D) · **Issue:** [#933](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933) · **PR:**

<a href="Free-Paths-In-2D"><img src="images/Free-Paths-In-2D/editor-2d-view.png" alt="Sketch of the 2D view: a village with roads, the toolbar and a selected point" width="100%"></a>

[`PathGraph2D`](Class-PathGraph2D) is a node with points and connections that you draw in the 2D view. It finds the way between two positions. [`WaypointGraph2D`](Class-WaypointGraph2D) is the resource that holds the points. The overlay is the one of the [tile path graph](Tile-Map-Pathfinding).

---

### Maps

#### Add support for OpenStreetMap data and map nodes

**State:** 🟢 Released · **ClassRef:** [`OSMDeserializer`](Class-OSMDeserializer), [`OSMOptions`](Class-OSMOptions), [`OpenStreetMap`](Class-OpenStreetMap), [`OpenStreetMap2D`](Class-OpenStreetMap2D), [`OpenStreetMapStyle`](Class-OpenStreetMapStyle), [`OpenStreetMapStyleRule`](Class-OpenStreetMapStyleRule), [`ResourceImporterOSM`](Class-ResourceImporterOSM) · **Guide:** [City Maps](City-Maps) · **Issue:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936) · **PR:**

The engine reads `.osm` and `.osm.pbf` files, and `OpenStreetMap2D` shows a part of the map in the game. A car can drive through a real town without a script for the map. The source of the data stands on the map from the start, as its license asks.

- Classes: [OpenStreetMap](Class-OpenStreetMap), [OpenStreetMap2D](Class-OpenStreetMap2D), [OpenStreetMapStyle](Class-OpenStreetMapStyle), [OpenStreetMapStyleRule](Class-OpenStreetMapStyleRule)
- Colors of roads, buildings, grass and lakes are set at the node, like theme overrides. A style changes everything else.
- Latitude and longitude become positions in the game, and back.
- Not part of it: 3D (later), a control to move and zoom, maps from the internet.

---

### Navigation

#### Add a guide for skill trees, quests, recipes and star maps

**State:** 🟢 Released · **ClassRef:** · **Guide:** [Skill trees, quests and recipes](Skill-Trees-Quests-And-Recipes) · **Issue:** [#960](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960) · **PR:**

The guide [Skill trees, quests and recipes](Skill-Trees-Quests-And-Recipes) shows with short scripts in GDScript and C# how skills need other skills, how a quest waits for two others, what raw materials a sword takes, and how to find the cheapest way on a map without positions. It uses [`FlowGraph`](Class-FlowGraph), `AStar2D` and data files as they are.

**Decided:** there is no `Graph` class and no `NavigationGraph`. If a class is wanted after all, it is a small saved graph without positions, see [#960](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960).

---

### Physics (2D and 3D)

#### Merge static 2D colliders into chunks for faster physics

**State:** 🟢 Released · **ClassRef:** [`CollisionChunk2D`](Class-CollisionChunk2D) · **Guide:** [Collision Chunks](Collision-Chunks) · **Issue:** [#934](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/934) · **PR:** [!2935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2935)

<a href="Collision-Chunks"><img src="images/Collision-Chunks/viewport-states.png" alt="Sketch of the 2D view: walls without a chunk, merged, with a door that stays single, an empty area and a chunk that is switched off" width="100%"></a>

[`CollisionChunk2D`](Class-CollisionChunk2D) is a node with an area. It merges the static walls inside into one collider, as `TileMapLayer` does with its cells since [Godot 4.5](https://godotengine.org/article/dev-snapshot-godot-4-5-dev-1/#chunk-tilemap-physics). The editor shows a preview. Walls that move or break leave the chunk by themselves. A list of groups, such as wood and stone, gives each group its own collider, and a hit tells the group.

---

#### Increase collision layers from 32 to 64

**State:** ⏸️ On hold · **ClassRef:** · **Guide:** [Collision Layers](Collision-Layers) · **Issue:** [#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945) · **PR:**

32 layers stay. No game of mine is full, about 72 files would have to follow every Godot update, and C# code with `uint` masks would no longer build. The guide [Collision Layers](Collision-Layers) shows how to get by with 32.

---

#### Add `CollisionChunk3D` for merged static colliders

**State:** 🟢 Released · **ClassRef:** [`CollisionChunk3D`](Class-CollisionChunk3D) · **Guide:** [Collision Chunks 3D](Collision-Chunks-3D) · **Issue:** [#961](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/961) · **PR:**

**Needs:** [Merge static 2D colliders into chunks for faster physics](#merge-static-2d-colliders-into-chunks-for-faster-physics)

[`CollisionChunk3D`](Class-CollisionChunk3D) is a node with an area. It joins the boxes of the static bodies inside into larger boxes, other shapes stay single. That pays off on floors and walls made of many boxes, and balls bump less at the seams. A list of groups gives each group its own collider, as in 2D. In 2D, [`CollisionChunk2D`](#merge-static-2d-colliders-into-chunks-for-faster-physics) does the same job.

---

### Rendering (2D and 3D)

#### Send many draw commands to the GPU as one batch

**State:** 🟢 Released · **ClassRef:** [`CanvasItem`](Class-CanvasItem) · **Guide:** [Draw Batches](Draw-Batches) · **Issue:** [#935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935) · **PR:**

<a href="Draw-Batches"><img src="images/Draw-Batches/game-star-map.png" alt="Sketch of a star map without and with a batch, and of text between the shapes" width="100%"></a>

Put your shapes between `draw_batch_start()` and `draw_batch_end()`, and they go to the GPU together. The picture and the order stay the same. It works for 2D nodes, `Control` and drawing with `RenderingServer`.

- It helps with circles, outlines, style boxes and mixed shapes. Filled rectangles alone, lines alone and text gain nothing.
- 3D is not part of it: `ImmediateMesh` and `MultiMesh` do this already.

---

#### Add `TexturePath2D` and `TexturePath3D` for a texture band along a path

**State:** 🟢 Released · **ClassRef:** [`TexturePath2D`](Class-TexturePath2D), [`TexturePath3D`](Class-TexturePath3D) · **Guide:** [Texture Paths](Texture-Paths) · **Issue:** [#954](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/954) · **PR:**

A texture lies as a band along a path: an audio line, a conveyor belt or rails. The band is a child of `Path2D` or `Path3D` and follows every change of it. The texture lies there once or repeats, closed paths have no seam, and it can move at the speed of the boxes on the belt. In 3D the band lies flat with the tilt of the path, or it faces the camera.

---

---

#### Add `EnvironmentTransition` and the areas that change the environment

**State:** 🟢 Released · **ClassRef:** [`EnvironmentTransition`](Class-EnvironmentTransition), [`EnvironmentTransitionArea2D`](Class-EnvironmentTransitionArea2D), [`EnvironmentTransitionArea3D`](Class-EnvironmentTransitionArea3D), [`WorldEnvironment`](Class-WorldEnvironment) · **Guide:** [Environment Transition Areas](Environment-Transition-Areas) · **Issue:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011) · **PR:**

<a href="Environment-Transition-Areas"><img src="images/Environment-Transition-Areas/look-before-half-after-v2.png" alt="Sketch of the game: the look of a place before, half way and after the change" width="100%"></a>

The player walks from a dark, foggy field into a city: the fog gets thin, the light warm and the sky blue, softly and without a script. An [`EnvironmentTransition`](Class-EnvironmentTransition) says how long and with which curve one `Environment` changes into another. [`EnvironmentTransitionArea2D`](Class-EnvironmentTransitionArea2D) and [`EnvironmentTransitionArea3D`](Class-EnvironmentTransitionArea3D) start it when somebody walks in or out, and `transition_to()` of [`WorldEnvironment`](Class-WorldEnvironment) does it by script.

- In 2D an `Environment` only works with the background mode `Canvas`.
- Particles, weather and a time of day are not part of it.


### GUI

#### Add named color tokens with light, dark and high-contrast variants

**State:** 🟢 Released · **ClassRef:** [`ColorTokenServer`](Class-ColorTokenServer), [`ColorTokenTheme`](Class-ColorTokenTheme), [`ColorTokens`](Class-ColorTokens) · **Guide:** [Color-Tokens](Color-Tokens) · **Issue:** [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938) · **PR:**

<a href="Color-Tokens"><img src="images/Color-Tokens/game-looks.png" alt="Sketch of the game in three looks: map, trees, river and menu change together" width="100%"></a>

Give a color a name such as `ink`, with one color for light, one for dark and one for high contrast. Themes, `_draw()`, MultiMesh and shaders use the same names and change while the game runs.

- [`ColorTokens`](Class-ColorTokens) holds the colors, [`ColorTokenServer`](Class-ColorTokenServer) gives them to your game, [`ColorTokenTheme`](Class-ColorTokenTheme) brings them into a theme.
- The player's choice, the system and the [accessibility settings](Accessibility-Settings) decide the look.
- The `Colors` class stays.

---

#### Add a chart control that draws data points as a graph

**State:** 🟢 Released · **ClassRef:** [`AxisChart`](Class-AxisChart), [`BarChart`](Class-BarChart), [`Chart`](Class-Chart), [`ChartAxis`](Class-ChartAxis), [`ChartLegend`](Class-ChartLegend), [`ChartSeries`](Class-ChartSeries), [`LineChart`](Class-LineChart), [`LineChartEdit`](Class-LineChartEdit), [`PieChart`](Class-PieChart), [`RadarChart`](Class-RadarChart), [`ScatterChart`](Class-ScatterChart) · **Guide:** [Charts](Charts) · **Issue:** [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937) · **PR:**

<a href="Charts"><img src="images/Charts/game-more-charts.png" alt="Sketch of four charts: damage and healing as areas, weapons as points, income as a ring with the sum in the middle, two heroes as a radar chart" width="100%"></a>

Charts for data in a running game, for example money over time: lines and filled areas, bars, single points, pies, rings and radar charts. The data comes from the inspector, from code or from a `Curve`.

- [`LineChart`](Class-LineChart), [`BarChart`](Class-BarChart), [`ScatterChart`](Class-ScatterChart), [`PieChart`](Class-PieChart) and [`RadarChart`](Class-RadarChart) share one [`ChartLegend`](Class-ChartLegend).
- In a [`LineChartEdit`](Class-LineChartEdit) a player moves the points.

---

#### Add a container that adapts its layout to the screen size

**State:** 🟢 Released · **ClassRef:** [`ResponsiveContainer`](Class-ResponsiveContainer), [`ResponsiveRule`](Class-ResponsiveRule), [`SafeAreaContainer`](Class-SafeAreaContainer) · **Guide:** [Responsive Layouts](Responsive-Layouts) · **Issue:** [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962) · **PR:**

<a href="Responsive-Layouts"><img src="images/Responsive-Layouts/menu-desktop-tablet-phone.png" alt="Sketch of the menu on a desktop, a tablet and a phone" width="100%"></a>

[`ResponsiveContainer`](Class-ResponsiveContainer) puts the same children in a row, a column or several lines. Each [`ResponsiveRule`](Class-ResponsiveRule) says from which width or aspect ratio a layout counts. [`SafeAreaContainer`](Class-SafeAreaContainer) keeps its content away from the notch of a phone. The editor shows a preview of all layouts.

---

#### Use transition screens from tweens

**State:** 🟢 Released · **ClassRef:** [`TransitionScreenTweener`](Class-TransitionScreenTweener), [`Tween`](Class-Tween) · **Guide:** [Tween Transitions](Tween-Transitions) · **Issue:** [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) · **PR:** [!2699](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2699)

<a href="Tween-Transitions"><img src="images/Tween-Transitions/game-leave-house.png" alt="Sketch of the player leaving the house: wipe to black, loading, the garden appears, and the steps of the tween below" width="100%"></a>

`tween_transition_screen()` is one step of a `Tween`: it covers the picture, changes the scene and shows the picture again. The next step waits. It also works without a new scene, for example when a player takes the stairs. Today [transition screens](Scene-Transitions) only work with `change_scene_with_transition`.

---

#### Add toast notifications

**State:** 🟢 Released · **ClassRef:** [`ToastMessage`](Class-ToastMessage), [`ToastServer`](Class-ToastServer), [`ToastView`](Class-ToastView) · **Guide:** [Toasts](Toasts) · **Issue:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939) · **PR:**

<a href="Toasts"><img src="images/Toasts/game-farm.png" alt="Sketch of the farm game: toasts between the blocks of the HUD on the desktop and below the HUD on a phone" width="100%"></a>

Short messages in your game with icon, color, lifetime and priority. Equal messages count up. [`ToastServer`](Class-ToastServer) keeps the queue, [`ToastMessage`](Class-ToastMessage) is one message, [`ToastView`](Class-ToastView) shows the stack, on the desktop and on a phone.

- [Achievements](Achievements) can use the same queue.
- Messages are read aloud, if the player wants it.
- Notifications of the device are [another feature](#send-notifications-of-the-device).

---

#### Send notifications of the device

**State:** 🟢 Released · **ClassRef:** [`DeviceNotificationServer`](Class-DeviceNotificationServer) · **Guide:** [Device Notifications](Device-Notifications) · **Issue:** [#1115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115) · **PR:**

<a href="Device-Notifications"><img src="images/Device-Notifications/phone-flow.png" alt="Sketch of a farm game on a phone: the game asks, a message comes while it is closed, a tap opens the field" width="100%"></a>

The carrots are ripe in four hours, and the player has closed the game. [`DeviceNotificationServer`](Class-DeviceNotificationServer) shows a message of the phone, now or later. A tap tells the game which one it was. Windows shows messages only while the game runs. Messages inside the running game are [toasts](#add-toast-notifications).

---

#### Add a `BitmaskEdit` control for bit flags

**State:** 🟢 Released · **ClassRef:** [`BitmaskEdit`](Class-BitmaskEdit) · **Guide:** [Bit-Flags](Bit-Flags) · **Issue:** [#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946) · **PR:**

<a href="Bit-Flags"><img src="images/Bit-Flags/game-tower-targets.png" alt="Sketch of the tower menu: one tower with Walkers and Swimmers on, and three towers where Walkers is mixed" width="100%"></a>

[`BitmaskEdit`](Class-BitmaskEdit) is a control in which a player switches 8 to 128 bits, for example the targets of a tower. The names come from the project settings or from a script. It shows number cells or readable names.

---

#### Add a range slider with two handles

**State:** 🟢 Released · **ClassRef:** [`Interval`](Class-Interval), [`RangeSlider`](Class-RangeSlider) · **Guide:** [Range-Sliders](Range-Sliders) · **Issue:** [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316) · **PR:** [!2715](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2715)

<a href="Range-Sliders"><img src="images/Range-Sliders/price-filter.png" alt="Sketch of a shop with a price filter: a slider with two handles, two number fields and six goods" width="100%"></a>

A slider with two handles, as shops use it to filter by price: the range goes from 0 € to 100,000 €, the handles pick 1,000 € to 25,000 €. [`HRangeSlider`](Class-HRangeSlider) lies, [`VRangeSlider`](Class-VRangeSlider) stands. `lower_value` and `upper_value` are the two handles, `min_value` and `max_value` stay the whole range. [`Interval`](Class-Interval) is the base for your own controls.

---

#### Add `RefTextureRect` to set a texture by its path

**State:** 🟢 Released · **ClassRef:** [`RefTextureRect`](Class-RefTextureRect) · **Guide:** [Images by path](Images-By-Path) · **Issue:** [#3047](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3047) · **PR:**

<a href="Images-By-Path"><img src="images/RefTextureRect/inspector-filled.png" alt="Sketch of the inspector: Texture Path holds the path of a sword, Texture and the 2D view show it" width="100%"></a>

An inventory slot has to show an item, and the save file only knows the path of its image. [`RefTextureRect`](Class-RefTextureRect) is a `TextureRect` with one more property, `texture_path`: set it and the image is there at once, read it to know which file is shown.

- It does not load in the background or from the internet.

---

#### Add `set_cached` methods for textures, sounds and videos

**State:** 🟢 Released · **ClassRef:** [`TextureRect`](Class-TextureRect#set_cached_texture), [`AudioStreamPlayer`](Class-AudioStreamPlayer#set_cached_audio_stream), [`AudioStreamPlayer2D`](Class-AudioStreamPlayer2D#set_cached_audio_stream), [`AudioStreamPlayer3D`](Class-AudioStreamPlayer3D#set_cached_audio_stream), [`VideoStreamPlayer`](Class-VideoStreamPlayer#set_cached_video_stream) · **Guide:** [Cached resource paths](Cached-Resource-Paths) · **Issue:** [#3123](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3123) · **PR:** [!3153](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/3153)

A script often has only the path of an image, a sound or a film, and `load()` stops the game until the file is read. With one method each, [`TextureRect`](Class-TextureRect), [`AudioStreamPlayer`](Class-AudioStreamPlayer), [`AudioStreamPlayer2D`](Class-AudioStreamPlayer2D), [`AudioStreamPlayer3D`](Class-AudioStreamPlayer3D) and [`VideoStreamPlayer`](Class-VideoStreamPlayer) set the resource of a path only when it is loaded already. The method answers `true` when it was set, else nothing changes: an inventory shows the icons in memory at once and a placeholder in every other slot.

- It starts no load and keeps nothing in memory.
- A film file is still opened when it is set.

---

### Parameters

#### Add a `--user-dir` start parameter to choose the `user://` folder

**State:** 🟢 Released · **ClassRef:** [`OS`](Class-OS) · **Guide:** [User Data Folder](User-Data-Folder) · **Issue:** [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949) · **PR:** [!2664](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2664)

A start parameter `--user-dir <path>` sets the `user://` folder. Tests, also headless ones, can then use a custom user path and never write into the real data of a player.

---

#### Add an `ApplicationParameterServer` to read the start parameters

**State:** 🟢 Released · **ClassRef:** [`ApplicationParameter`](Class-ApplicationParameter), [`ApplicationParameterServer`](Class-ApplicationParameterServer) · **Guide:** [Application Parameters](Application-Parameters) · **Issue:** [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) · **PR:** [!2716](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2716)

The engine forgets the start parameters it used itself, such as `--headless`. The server keeps all of them. A script asks with `has_parameter("headless")` or `get_value("level", 1)`, filters them, and formats them for a new start. The window "Run Instances" shows which parameters each game will get.

- Classes: [ApplicationParameterServer](Class-ApplicationParameterServer), [ApplicationParameter](Class-ApplicationParameter)
- Read only. `OS.get_cmdline_args()` and `OS.get_cmdline_user_args()` stay as they are.

---

### Tests

#### Add unit tests in code with `@test` and `[Test]`

**State:** 🟢 Released · **ClassRef:** [`TestAttribute`](Class-TestAttribute) · **Guide:** [Unit-Tests](Unit-Tests) · **Issue:** [#924](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/924) · **PR:**

<a href="Unit-Tests"><img src="images/Unit-Tests/tests-tab.png" alt="Sketch of the Tests tab: three scripts with six tests, one of them failed with its message and line" width="100%"></a>

Mark a function as a test: `@test` in GDScript, `[Test("Test Name")]` in C#. It returns a `bool` or an `Error`. A tab "Tests" in the debugger lists, runs and opens the tests of both languages. They run in a process of their own beside the editor, no `@tool` needed. The same run works from the command line.

---

#### Fix misleading `class_name` errors in headless and check-only runs

**State:** 🟢 Released · **ClassRef:** [`ProjectSettings`](Class-ProjectSettings) · **Guide:** [Command-Line Runs](Command-Line-Runs) · **Issue:** [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) · **PR:** [!2726](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2726)

Without the editor, nobody refreshes the list of `class_name` classes. A `--headless --script` run then reports misleading errors, and `--check-only` can miss a real one. Fix: every start without the editor reads the class names from all scripts first. An import is not needed for that.

## Later ideas

- Nodes `AudioPlayer` and `VideoPlayer`: an idea for 0.4.1 or 0.5.0. Nothing is planned.
OK
