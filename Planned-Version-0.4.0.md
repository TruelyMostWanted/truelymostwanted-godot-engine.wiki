# Planned: Version 0.4.0

![Banner of Truely 0.4.0](images/Whats-New/planned/banner-0.4.0.png)

*Ideas for 0.4.0: new data models, node families and changes that touch many systems. Each idea gets a concept before work starts; plans can change.*

After [Version 0.3.3](Whats-New-0.3.3)

<!-- toc -->
**Contents**

1\. [Core](#core)<br>
&emsp;1.1\. [Add a `TimeSpan` class for durations](#add-a-timespan-class-for-durations)<br>
&emsp;1.2\. [Add a `DateTime` class for dates and times](#add-a-datetime-class-for-dates-and-times)<br>
&emsp;1.3\. [Add a `Stopwatch` class for performance measurement](#add-a-stopwatch-class-for-performance-measurement)<br>
&emsp;1.4\. [Add an event bus for broadcast events](#add-an-event-bus-for-broadcast-events)<br>
&emsp;1.5\. [Add more specific values to the `Error` enum](#add-more-specific-values-to-the-error-enum)<br>
&emsp;1.6\. [Add queue and heap methods to `Array`](#add-queue-and-heap-methods-to-array)<br>
&emsp;1.7\. [Add a node-group tag bitmask next to string groups](#add-a-node-group-tag-bitmask-next-to-string-groups)<br>
&emsp;1.8\. [Add one "app went to background" signal for all platforms](#add-one-app-went-to-background-signal-for-all-platforms)<br>
&emsp;1.9\. [Fix the crash at quit caused by static `Callable`s bound to nodes](#fix-the-crash-at-quit-caused-by-static-callables-bound-to-nodes)<br>
2\. [File formats](#file-formats)<br>
&emsp;2.1\. [Load and save large data files in the background](#load-and-save-large-data-files-in-the-background)<br>
&emsp;2.2\. [Store data field after field, with Apache Parquet as a new format](#store-data-field-after-field-with-apache-parquet-as-a-new-format)<br>
&emsp;2.3\. [Fix silent failures when reading `res://` files missing from the export](#fix-silent-failures-when-reading-res-files-missing-from-the-export)<br>
3\. [Network](#network)<br>
&emsp;3.1\. [Make `HTTPRequest` and `HTTPResponse` usable as resources](#make-httprequest-and-httpresponse-usable-as-resources)<br>
4\. [Audio](#audio)<br>
&emsp;4.1\. [Add an `AudioStreamPlayerServer` to manage all players](#add-an-audiostreamplayerserver-to-manage-all-players)<br>
&emsp;4.2\. [Add `AudioStreamTransition` for changes between streams](#add-audiostreamtransition-for-changes-between-streams)<br>
&emsp;4.3\. [Let one `AudioStreamPlayer` play through many speakers](#let-one-audiostreamplayer-play-through-many-speakers)<br>
&emsp;4.4\. [Add `AudioSpectrumTexture` for live spectrum and waveform textures](#add-audiospectrumtexture-for-live-spectrum-and-waveform-textures)<br>
&emsp;4.5\. [Add a mute button node for games](#add-a-mute-button-node-for-games)<br>
&emsp;4.6\. [Add a `Pad` base class and `AudioStreamPad` for soundboards](#add-a-pad-base-class-and-audiostreampad-for-soundboards)<br>
&emsp;4.7\. [Add a `CallablePad` that calls functions](#add-a-callablepad-that-calls-functions)<br>
&emsp;4.8\. [Add an `EventPad` that sends events](#add-an-eventpad-that-sends-events)<br>
&emsp;4.9\. [Add playback of `.mid` files](#add-playback-of-mid-files)<br>
&emsp;4.10\. [Add MIDI output to devices](#add-midi-output-to-devices)<br>
5\. [Images and video](#images-and-video)<br>
&emsp;5.1\. [Stream a video into a `DrawableTexture2D`](#stream-a-video-into-a-drawabletexture2d)<br>
&emsp;5.2\. [Add support for animated PNG (APNG) and GIF](#add-support-for-animated-png-apng-and-gif)<br>
&emsp;5.3\. [Add recording of GIF and WebM in the editor and at runtime](#add-recording-of-gif-and-webm-in-the-editor-and-at-runtime)<br>
&emsp;5.4\. [Add info overlays to screenshots (version, date, system info)](#add-info-overlays-to-screenshots-version-date-system-info)<br>
&emsp;5.5\. [Add `VideoStreamPlaylist` and `VideoStreamTransition`](#add-videostreamplaylist-and-videostreamtransition)<br>
6\. [2D](#2d)<br>
&emsp;6.1\. [Add a node that draws thousands of Y-sorted sprites](#add-a-node-that-draws-thousands-of-y-sorted-sprites)<br>
7\. [TileMaps](#tilemaps)<br>
&emsp;7.1\. [Share painted tile cells between `TileMapLayer` nodes](#share-painted-tile-cells-between-tilemaplayer-nodes)<br>
&emsp;7.2\. [Add a path graph node for free paths in 2D](#add-a-path-graph-node-for-free-paths-in-2d)<br>
8\. [Navigation](#navigation)<br>
&emsp;8.1\. [Add a data-oriented `Graph` with pathfinding algorithms](#add-a-data-oriented-graph-with-pathfinding-algorithms)<br>
9\. [Physics (2D and 3D)](#physics-2d-and-3d)<br>
&emsp;9.1\. [Merge static 2D colliders into chunks for faster physics](#merge-static-2d-colliders-into-chunks-for-faster-physics)<br>
&emsp;9.2\. [Increase collision layers from 32 to 64](#increase-collision-layers-from-32-to-64)<br>
&emsp;9.3\. [Add `CollisionRegion3D` for merged static colliders](#add-collisionregion3d-for-merged-static-colliders)<br>
10\. [Rendering (2D and 3D)](#rendering-2d-and-3d)<br>
&emsp;10.1\. [Send many draw commands to the GPU as one batch](#send-many-draw-commands-to-the-gpu-as-one-batch)<br>
&emsp;10.2\. [Add `TexturePath2D` and `TexturePath3D` for a texture band along a path](#add-texturepath2d-and-texturepath3d-for-a-texture-band-along-a-path)<br>
11\. [Maps](#maps)<br>
&emsp;11.1\. [Add support for OpenStreetMap data and map nodes](#add-support-for-openstreetmap-data-and-map-nodes)<br>
12\. [GUI](#gui)<br>
&emsp;12.1\. [Add a date and time picker control](#add-a-date-and-time-picker-control)<br>
&emsp;12.2\. [Add a chart control that draws data points as a graph](#add-a-chart-control-that-draws-data-points-as-a-graph)<br>
&emsp;12.3\. [Add named color tokens with light, dark and high-contrast variants](#add-named-color-tokens-with-light-dark-and-high-contrast-variants)<br>
&emsp;12.4\. [Add a container that adapts its layout to the screen size](#add-a-container-that-adapts-its-layout-to-the-screen-size)<br>
&emsp;12.5\. [Use transition screens from tweens](#use-transition-screens-from-tweens)<br>
&emsp;12.6\. [Add toast notifications](#add-toast-notifications)<br>
&emsp;12.7\. [Add a `BitmaskEdit` control for bit flags](#add-a-bitmaskedit-control-for-bit-flags)<br>
&emsp;12.8\. [Add a range slider with two handles](#add-a-range-slider-with-two-handles)<br>
13\. [Editor](#editor)<br>
&emsp;13.1\. [Add a paint tool for `DrawableTexture2D`](#add-a-paint-tool-for-drawabletexture2d)<br>
&emsp;13.2\. [Add a `PianoRoll` control and a read-only MIDI dock](#add-a-pianoroll-control-and-a-read-only-midi-dock)<br>
14\. [Parameters](#parameters)<br>
&emsp;14.1\. [Add a `--user-dir` start parameter to choose the `user://` folder](#add-a---user-dir-start-parameter-to-choose-the-user-folder)<br>
15\. [Tests](#tests)<br>
&emsp;15.1\. [Add unit tests in code with `@test` and `[Test]`](#add-unit-tests-in-code-with-test-and-test)<br>
&emsp;15.2\. [Fix misleading `class_name` errors in headless and check-only runs](#fix-misleading-class_name-errors-in-headless-and-check-only-runs)
<!-- /toc -->

## Core

### Add a `TimeSpan` class for durations

Idea, concept open. One value for a duration, like `TimeSpan` in C#, read as days, hours, minutes, seconds, milliseconds and so on. `DateTime` calculates with it and `Stopwatch` gives it back, so it is built first. The same feature ([#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)) brings `TimeSpanPicker`, a control with which a player sets a duration.

- Issue: [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)

### Add a `DateTime` class for dates and times

Idea, concept open. A `DateTime` class for GDScript, C# and C++ with fields for year, month, day, hour, minute, second and millisecond, plus `now()`, arithmetic, formatting and parsing, saved in resources. It is a class, not a new `Variant` type: a new `Variant` type changes every binding and file format of Godot.

Direction from the comments of [#791](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/791):

- Name: `DateTime`. In C# it is `Godot.DateTime`, next to `System.DateTime`.
- UTC inside (Unix time). Comparing, saving and sending over the network use UTC.
- Display and date parts default to local time, as with `Time`; UTC is one parameter away.
- Time zones: fixed offsets in minutes (e.g. +60) and the system zone from `Time.get_time_zone_from_system()`. No IANA zone database.
- Not based on `ClockCalendar`; it is based on the system time.
- Issue: [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)

### Add a `Stopwatch` class for performance measurement

Idea, concept open. A `Stopwatch` for timing code, the counterpart of C#'s `System.Diagnostics.Stopwatch`, usable from GDScript, C# and C++. Name: `Stopwatch` (decided in [#791](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/791)); the clash with `System.Diagnostics.Stopwatch` is accepted, the namespace resolves it.

- Issue: [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)

### Add an event bus for broadcast events

Godot notifications (`_notification(what)`) are integer messages an object sends to itself or down the scene tree, not a broadcast. An event bus adds the broadcast: `emit(sender, event, payload)`, a signal `event_emitted(sender, event, payload)`, and filters by event name or sender, from GDScript, C# and C++.

- Issue: [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921)

### Add more specific values to the `Error` enum

`Error` gets 35 new values. 31 are general words for every situation, such as `ERR_NOT_READY`, `ERR_CANCELED`, `ERR_BROKEN`, `ERR_NOT_ENOUGH`, `ERR_FULL` or `ERR_FORBIDDEN`, so your own functions find a fitting error without own codes. Four name an exact cause: disk full, path is a folder, folder not empty, port in use. Engine functions return exact causes only if the project setting `application/run/specific_errors` is on. The existing values keep their numbers, so old projects do not break. Guide: [Specific errors](Specific-Errors).

- Issue: [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

### Add queue and heap methods to `Array`

`Array` stays the one type for lists, stacks and queues. `pop_front()` and the new `enqueue()` / `dequeue()` become fast (today every call moves all elements), and `heap_push()`, `heap_pop()` and `heap_peek()` turn any array into a priority queue. `insert_sorted()` keeps an array sorted next to `bsearch()`. Works in GDScript, C# and C++, typed and untyped.

- Issue: [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797), concept [#798](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/798)

### Add a node-group tag bitmask next to string groups

Idea, concept open. Node groups stay strings (global groups exist). An optional extra tag bitmask on `Node` can be used for fast checks, for example in physics or queries, instead of or next to the string groups.

- Issue: [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

### Add one "app went to background" signal for all platforms

One signal for "app goes to background" on all platforms, including the web (`visibilitychange`). [Statistics](Statistics) and [Achievements](Achievements) use it for auto-save.

- Issue: [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944)

### Fix the crash at quit caused by static `Callable`s bound to nodes

A static `Callable` bound to a node corrupts the heap at quit (exit code 134). Test runs turn red although every test passed, and statics have to be cleaned up by hand. Fix: the engine releases such statics safely at quit.

- Issue: [#947](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/947)

## File formats

### Load and save large data files in the background

Large data files load and save block by block in the background, with progress and cancel, so the game does not stall. The Tables dock opens files above its size limit page by page.

- Issue: [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)

### Store data field after field, with Apache Parquet as a new format

Today a [`BinaryLayout`](Class-BinaryLayout) file holds one record after the other. A setting lets it hold one field after the other: all ids, then all names, then all prices. One field then loads alone. Apache Parquet comes as its own format for flat tables: small files that know their columns and types. `BinaryLayout` stays.

- The Tables dock shows Parquet files and changes them with Edit Mode: cells, rows and columns. Save writes the whole file again through a temp file.
- A Parquet file with a column the engine cannot read is view only, with a banner that says why.
- One value of a binary file can be overwritten at its place, without writing the file again.
- The files are for C++, C# and GDScript. Exchange with other programs is no goal.
- [#917](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/917) compared file size and loading time with JSON, CSV and SQLite. JSON with one list per field is not built: it is as large as CSV.
- Issues: [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916), research [#917](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/917)

**Open questions:**

- Is JSON with one list per field worth an option? It may load faster, but it is hard to edit by hand.

### Fix silent failures when reading `res://` files missing from the export

`ConfigFile`, `FileAccess` and `DirAccess`: reads of `res://` files that are not in the export seem to fail silently.

**Open questions:**

- Is this true? To check first, per class and per platform.
- Issue: [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948)

## Network

### Make `HTTPRequest` and `HTTPResponse` usable as resources

Maybe make [`HTTPRequest`](Class-HTTPRequest) and [`HTTPResponse`](Class-HTTPResponse) usable as resources.

**Open questions:**

- Is it worth it? (The idea is tentative.)
- What would the resource hold: only the data, or also the sending?
- Issue: [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925)

## Audio

### Add an `AudioStreamPlayerServer` to manage all players

A singleton to find and control every `AudioStreamPlayer`, `AudioStreamPlayer2D` and `AudioStreamPlayer3D` from one place. It also runs `AudioCommand`s on them. Later it should replace `AudioMixerServer`.

- **Register:** a player registers itself when it enters the tree, and removes itself when it leaves the tree.
- **Key:** inside, the server uses the object ID. It stays the same when a player is renamed or moved.
- **Find:** by name or by `NodePath`. A name can match many players, for example the "Steps" of all enemies, and all of them are returned.
- **Music without a node:** before it can replace `AudioMixerServer`, it also has to play music that goes on when the scene changes, with a queue, crossfades and ducking.
- Issue: [#927](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927)

### Add `AudioStreamTransition` for changes between streams

Idea, concept open. A resource that describes how an `AudioStreamPlayer` changes from one stream to the next: cut, crossfade, or fade out and then fade in, with a duration.

It is an alternative to `AudioStreamInteractive`, which already has the base: clips inside one stream and a table of transitions between them, with fades counted in beats. Its presentation is hard to work with, so the new one should be easier to read and set up.

**Open questions:**

- How are the transitions shown and edited?
- Can it reuse the fade code of `AudioStreamInteractive`?
- Is there also a resource with rules for "from this stream to that stream" and a default?
- Issue: [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

### Let one `AudioStreamPlayer` play through many speakers

An `AudioStreamPlayer` can have N speakers that deliver positional audio in 2D and 3D: 1 decoder, N outputs.

Notes and diagrams: [Audio speakers and video textures](Planned-Version-0.4.0-Speakers-And-Video-Textures)

- Issue: [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)

### Add `AudioSpectrumTexture` for live spectrum and waveform textures

Idea, concept open. Counterpart of `AudioWaveformTexture`: a live data texture 1 px high and N px wide, built on `AudioEffectSpectrumAnalyzer` (reuse first).

- Spectrum mode: each pixel is the loudness 0..1 of one frequency band, low to high, on a log range (e.g. 20 Hz to 16 kHz).
- Waveform (oscilloscope) mode: each pixel is a sample of the current wave.
- Source: an audio bus, or a single `AudioStreamPlayer` (e.g. a radio in the level).
- Settings: band count, frequency range, smoothing on rise and fall.
- Shader templates: bars (fill where `UV.y` is below the loudness) and an electric line (a bright band around 0.5 plus loudness, with glow and noise). Mirror and colour by frequency in the shader.
- Platforms: the web export plays audio as samples by default and bus effects may not run there; the concept checks this first.
- Issue: [#928](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928)

### Add a mute button node for games

The "Mute Game" toggle of the Godot 4.5 editor as a `Control` node for games: one button that mutes and unmutes an audio bus (default: Master) and shows its state, next to the existing audio bus slider.

- Issue: [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953)

### Add a `Pad` base class and `AudioStreamPad` for soundboards

Idea, concept open. A `Pad` is a button that maps a press to something. `AudioStreamPad` (working name `SoundPad`) is a soundboard: it maps names such as `"drum_1"` to `AudioStream`s, and a server plays them by name with `play("drum_1")`. A pad button lists one or more names and has a color, as in music software. Pads can be triggered by keyboard and by MIDI notes.

- Issue: [#929](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/929)

### Add a `CallablePad` that calls functions

Idea, concept open. A `CallablePad` triggers functions when pressed, like a Stream Deck inside the engine. The calls come from a `NamedCalls` file, which exists already.

- Issue: [#955](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/955)

### Add an `EventPad` that sends events

Idea, concept open. An `EventPad` sends one or more events through `EventServer` when pressed. The pad "Dragon" sends `dragon/appears`, and the roar and the spawner listen to it.

- Issue: [#1239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239)

### Add playback of `.mid` files

Idea, concept open. Play `.mid` files. Priority: high. Needs a SoundFont synthesizer.

- Issue: [#930](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/930)

### Add MIDI output to devices

Idea, concept open. Send MIDI to devices. Priority: medium. MIDI input exists as `InputEventMIDI`; output to devices is missing.

- Issue: [#956](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/956)

## Images and video

### Stream a video into a `DrawableTexture2D`

A `VideoStreamPlayer` can stream the current frame of a video into a `DrawableTexture2D`. For every frame it first draws a fully transparent rectangle over the whole texture, then the video on top.

The video frame in the `DrawableTexture2D` can be used on:

- **Control nodes:** the video in the UI.
- **2D nodes:** the video on 2D sprites and more.
- **3D nodes:** the video in the 3D world, in shaders, in materials, on top of mesh surfaces and more.

Notes and diagrams: [Audio speakers and video textures](Planned-Version-0.4.0-Speakers-And-Video-Textures)

- Issue: [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)

### Add support for animated PNG (APNG) and GIF

Import APNG and GIF files and play them on `Control`, 2D and 3D nodes, for example as a streamed texture that advances its frames by itself. The concept decides the form: a `Texture2D` that changes its frame, `SpriteFrames` made by the importer, or a `VideoStream`. It also covers memory (all frames decoded or streamed) and the web export.

- Issue: [#931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931)

### Add recording of GIF and WebM in the editor and at runtime

Idea, concept open. Record the viewport as GIF and as WebM. WebM can use libvpx with the encoder and `modules/webm`, which the fork already has; GIF needs a small MIT encoder.

- Issue: [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958)

### Add info overlays to screenshots (version, date, system info)

Extend the [screenshot server](Screenshots) with "ScreenshotOptions" in the project settings: engine version, date, time, system info, tick, monitoring info and more. A setting decides where it is drawn (corner, anchor preset). This is the base of a "Report a problem" feature.

- Issue: [#959](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959)

### Add `VideoStreamPlaylist` and `VideoStreamTransition`

The same for videos as `AudioStreamPlaylist` and `AudioStreamTransition` for sound: several videos play one after the other, and one changes into the next with a cut, a crossfade, through a color or with your own shader. A list of rules says which change belongs to which two videos. It is planned after the video in a texture ([#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)) and the changes between sounds ([#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)).

- Issue: [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

## 2D

### Add a node that draws thousands of Y-sorted sprites

Thousands of units drawn like tiles: one node that draws many sprites from atlases at free positions (one canvas item, batched), with per-instance Y-sort that interleaves with `TileMapLayer` cells and other Y-sorted nodes. `MultiMeshInstance2D` batches but sorts only as a whole; this closes that gap. Working name: `SpriteLayer`, the counterpart to `TileMapLayer`.

**Rendering quadrants:** like `TileMapLayer`, the node can turn the drawing of single quadrants on and off ([Tile map quadrants](Tile-Map-Quadrants)).

- The sprites have free positions, so a quadrant is measured in pixels, not in cells. I set the first quadrant as a `Rect2`: `Rect2(0, 0, 400, 250)` starts at (0, 0), and every quadrant is 400 x 250 in size.
- All other quadrants follow from it in every direction. One step to the right (+X) raises `x` of the quadrant coordinates by 1, one step down (+Y) raises `y` by 1. The position (450, 100) is in quadrant (1, 0).
- The coordinate system is configurable as for tile maps: swap X and Y, flip X, flip Y ([Tile set coordinate axes](TileSet-Coordinate-Axes)).
- Same calls as on `TileMapLayer`: turn one quadrant or a range of quadrants on or off, get the quadrant at a position and the rectangle of a quadrant.
- A sprite belongs to the quadrant its origin is in. A large sprite may reach over the edge; it is hidden as a whole, never cut off. The visibility check uses its full image size.

**Sprites in a resource:** a new resource, working name `SpriteSet`, lists what the node can draw. Several nodes can share it. It works like a `TileSet`, but without a grid: a person, an elephant and a mouse each keep their own size.

- An entry has a fixed id and a name. It is a single image, a region of a sheet, or animated with the existing `SpriteFrames` (several named animations such as `idle` and `walk`).
- Each entry has its own size, origin, Y-sort point and an optional material. The origin is where the figure stands (its feet), so figures of different sizes stand on the same ground line and sort correctly.
- Images of different sizes can be packed into one shared atlas. Y-sort mixes the textures, and every texture change costs a draw call. The gain has to be measured.

**Drawn sprites in a resource:** the placed sprites are saved in their own resource, not in the node, as planned for the [cells of `TileMapLayer`](#share-tilemaplayer-cells-and-path-graphs-as-resources).

- The `SpriteSet` says what can be drawn; this resource says what stands where. Several `SpriteLayer` nodes can share it.
- It stores only a few values per sprite: position, entry, animation, start time, flip and color.

**Drawing in the editor:** a dock like the one for tile maps shows the entries with a preview, animated ones play.

- I select an entry and place it at any position in the 2D view, with an optional snap to a grid.
- Select, move and delete sprites; a brush scatters several entries at random, for example trees and stones.
- The same works in code while the game runs.
- Issue: [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932)

## TileMaps

### Share painted tile cells between `TileMapLayer` nodes

Painted tile cells live in a resource that several `TileMapLayer` nodes share.

- Issue: [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786), concept [#787](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/787)

### Add a path graph node for free paths in 2D

A node with points and edges edited in the 2D view, its data in a resource, built on `AStar2D`, with the same debug overlay as the [tile path graph](Tile-Map-Pathfinding).

- Issue: [#933](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933)

## Navigation

### Add a data-oriented `Graph` with pathfinding algorithms

One general graph for scripts, stored in packed arrays and saved as a resource: breadth-first and depth-first search, Dijkstra, connected components and topological sort. A tree is a graph where every node has one parent. Your own data sits in a typed array beside it (node id = index). `AStar2D`, `AStar3D` and the tile path graph may build on it later.

`Graph` has nodes and edges without positions, for example for a skill tree, quests or crafting recipes.

**Decided:** there is no `NavigationGraph`. Graphs with positions exist already: `PathGraph2D` and `WaypointGraph2D` ([#933](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933)) in 2D, `AStar2D` and `AStar3D` in code.

**Open question:** does `FlowGraph` already cover skill trees and quests?

- Issue: [#960](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960)

## Physics (2D and 3D)

### Merge static 2D colliders into chunks for faster physics

`TileMapLayer` merges the collision shapes of neighboring cells into chunks since [Godot 4.5](https://godotengine.org/article/dev-snapshot-godot-4-5-dev-1/#chunk-tilemap-physics). The same for free 2D nodes: a `CollisionChunk2D` area bakes the `CollisionPolygon2D`, `CollisionShape2D` and `Polygon2D` outlines of the static bodies inside it into one merged polygon collider (one body, fewer shapes), rebuilt on change in the editor.

- Issue: [#934](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/934)

### Increase collision layers from 32 to 64

**On hold:** 32 layers stay. No game of mine is full, about 72 files would have to follow every Godot update, and C# code with `uint` masks would no longer build. The guide [Collision Layers](Collision-Layers) shows how to get by with 32.

The idea was: collision layers and masks with 64 bits instead of 32, with 64 named physics layers and a 64-button grid in the Inspector. The concept measures the cost first: the layer test is one bitwise AND either way, but the value type changes in the physics servers, in both physics engines, in saved scenes and in the C# and GDExtension bindings. Expected | Measured goes into the concept before any change.

- Issue: [#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945)

### Add `CollisionRegion3D` for merged static colliders

Idea, concept open. A region node that merges the static 3D colliders inside it into one collider. In 2D, [`CollisionChunk2D`](#merge-static-2d-colliders-into-chunks-for-faster-physics) does that.

- Issue: [#961](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/961)

## Rendering (2D and 3D)

### Send many draw commands to the GPU as one batch

Prepare many draw commands (`draw_rect`, `draw_line`, ...) like a database transaction and send them to the GPU as one batch, for more efficient draw calls. This is only a rough concept.

**Open questions:**

- Is it possible? It needs a deep analysis of the code and the rendering options.
- What follows from it for 2D, 3D, `Control` and the other node families?
- Issue: [#935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935)

### Add `TexturePath2D` and `TexturePath3D` for a texture band along a path

Idea, concept open. A band along a `Curve2D` or `Curve3D` (`Path2D` / `Path3D`): U runs 0..1 along the path, V 0..1 across it, with texture, height and material. In 3D: an up vector or facing the camera; reuse the band code of `Trail3D` where possible. This closes the gap that `Line2D` with `texture_mode` Stretch takes only points, not a `Curve`. Also for use outside audio: conveyor belts, energy streams, rails, progress along a way.

- Issue: [#954](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/954)

## Maps

### Add support for OpenStreetMap data and map nodes

Support for OpenStreetMap data ([data usage](https://www.openstreetmap.de/nutzen/daten/), [PBF format](https://wiki.openstreetmap.org/wiki/PBF_Format)). Also nodes (`Control`, 2D, 3D) that render a section of a map, and a way to style it (themes).

**Open questions:**

- Which data to read (PBF, other formats) and how much of it fits in memory, also on the web?
- Which nodes: `Control`, 2D, 3D?
- How is the map styled: theme items, or something else?
- Issue: [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

## GUI

### Add a date and time picker control

A calendar and clock control (and a dialog), like `ColorPicker` and `ColorPickerButton`, for `DateTime` values, also usable in the Inspector.

- Part of the `DateTime` feature: [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)

### Add a chart control that draws data points as a graph

A `Control` that draws data points as a line with a grid, for data in a running game: money over time, damage per second, frame times. Today the Inspector shows a `Curve` this way, but only in the editor. Working name: `Chart`, because `Graph` is the planned [data structure](#add-a-data-oriented-graph-with-pathfinding-algorithms) and `GraphEdit` is the node editor.

- I set the data points in the Inspector or in code, or assign an existing `Curve`.
- The line between two points is selectable: linear, curved, and more kinds such as steps.
- A grid with axes and labels. The value range is fixed or follows the data.
- Optional editing in the game: add, move and delete points like in the `Curve` editor of the Inspector.

**Open questions:**

- Several lines in one chart, with a legend?
- Issue: [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937)

### Add named color tokens with light, dark and high-contrast variants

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
- Issue: [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938)

### Add a container that adapts its layout to the screen size

An idea: a `ResponsiveContainer` with rules by width, aspect ratio and safe area.

**Open questions:**

- Which rules and which actions (layout, visibility, theme)?
- How does it relate to the existing containers and anchors?
- Issue: [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

### Use transition screens from tweens

[Transition screens](Scene-Transitions) are bound to `change_scene_with_transition` today. Extend the concept so they can also be used from a `Tween`.

- Issue: [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963)

### Add toast notifications

A toast queue: a stack of short messages with icon, color, lifetime, deduplication and a maximum count, responsive (between HUD blocks, or below them on mobile). A game built this itself. The suggestion:

- A `ToastServer` and a control that shows the stack: queue, priorities, rate limit. Notifications of the device are another feature ([#1115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115)).
- Accessibility: optionally read out via TTS, compatible with subtitles.
- `AchievementPopup` ([Achievements](Achievements)) uses the same queue, so popups and toasts do not overlap.
- Issue: [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

### Add a `BitmaskEdit` control for bit flags

Idea, concept open. A runtime control to edit bit masks with 8 to 128 bits. Bit names come from the project settings.

- Issue: [#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946)

### Add a range slider with two handles

A slider with a left and a right handle, as shops use it to filter by price. The whole range goes from 0 € to 100,000 €, the handles pick 1,000 € to 25,000 €.

- `HRangeSlider` and `VRangeSlider`, with `lower_value` and `upper_value` for the two handles. `min_value` and `max_value` stay the whole range, as in `Range`.
- Signals when one handle moves, when either moves, and when dragging starts and ends.
- Issue: [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316)

## Editor

### Add a paint tool for `DrawableTexture2D`

A small paint window for `DrawableTexture2D` (Godot 4.7), opened with "Edit" in the Inspector: brushes, texture brushes, shapes, fill, eraser, layers and undo, inspired by common paint programs. The same UI is a set of nodes that a running game can use too, for example for drawing or decals.

- Issue: [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

### Add a `PianoRoll` control and a read-only MIDI dock

Idea, concept open. A `PianoRoll` control and a read-only MIDI dock in the editor. Nice to have.

- Issue: [#957](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/957)

## Parameters

### Add a `--user-dir` start parameter to choose the `user://` folder

A start parameter `--user-dir <path>` sets the `user://` folder. Tests, also headless ones, can then use a custom user path and never write into the real data of a player.

- Issue: [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949)

## Tests

### Add unit tests in code with `@test` and `[Test]`

Unit tests directly in code: a GDScript `@test` annotation and a C# `[Test("Test Name")]` attribute on callables that always return a `bool` (or a Godot `Error`). The debugger gets a "Tests" tab that lists them.

**Open questions:**

- Do the tests run only as `@tool` scripts, or also at runtime?
- Return `bool` or `Error`?
- Issue: [#924](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/924)

### Fix misleading `class_name` errors in headless and check-only runs

The `class_name` cache is not refreshed in `--headless --script` and `--check-only` runs. The parse errors are misleading. Fix: an import step before every such run.

- Issue: [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950)
