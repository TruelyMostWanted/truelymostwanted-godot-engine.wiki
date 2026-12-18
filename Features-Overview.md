# Features overview

Every feature of truely-godot-engine in one list, grouped by topic. Each line names one feature and links to its guide; the guide has the tasks and the code in GDScript, C# and C++. Features that are new in 0.3.1 or 0.3.3 are marked **(0.3.1)** or **(0.3.3)**. The release posts link to this page instead of repeating the list.

Symbols: ✨ new feature · 🔧 improvement of Godot · 🛠️ editor · 🧪 experimental.

What changed in which version: [0.3.3](Whats-New-0.3.3), [0.3.2](Whats-New-0.3.2), [0.3.1](Whats-New-0.3.1), [0.3.0](Whats-New-0.3.0), [0.2.2](Whats-New-0.2.2), [0.2.1](Whats-New-0.2.1), [0.2.0](Whats-New-0.2.0), [0.1.0](Whats-New-0.1.0).

<!-- toc -->
**Contents**

1\. [Paths and files](#paths-and-files)<br>
2\. [Resource loading and saving](#resource-loading-and-saving)<br>
3\. [Arrays and C#](#arrays-and-c)<br>
4\. [Text serialization](#text-serialization)<br>
5\. [Data tables](#data-tables)<br>
6\. [Runtime file loaders](#runtime-file-loaders)<br>
7\. [Packs and streaming](#packs-and-streaming)<br>
8\. [Databases](#databases)<br>
9\. [Networking](#networking)<br>
10\. [Audio](#audio)<br>
11\. [Localization](#localization)<br>
12\. [Settings](#settings)<br>
13\. [2D](#2d)<br>
14\. [Physics](#physics)<br>
15\. [GUI](#gui)<br>
16\. [Flow graphs](#flow-graphs)<br>
17\. [Game flow](#game-flow)<br>
18\. [Display and performance](#display-and-performance)<br>
19\. [Editor](#editor)<br>
20\. [Building and releases](#building-and-releases)
<!-- /toc -->

## Paths and files

- ✨ [Path prefixes](Path-Prefixes): `exec://`, `appdata://` and your own prefixes, set per platform; `PathInfo` resolves untrusted paths safely.
- ✨ [Recursive directory listing](Recursive-Directory-Listing): `DirAccess` lists files and folders recursively, filtered by extension.
- ✨ [File manifests](File-Manifests): one resource describes the files of folders and lists; load them together, validate them and watch folders.
- ✨ [Cached resource paths](Cached-Resource-Paths): list and count the cached resources, filtered by class, extension, directory and kind.
- ✨ [Text files](Text-Files): `.txt`, `.log` and the data formats as `TextFile` resources with `load()` and `save()`.
- ✨ [User values](User-Values) **(0.3.1)**: small values a game keeps between runs (tutorial seen, last save slot, high score) in one file in `user://`, with a Debugger tab.
- ✨ [Process memory](Process-Memory): memory usage of the process on all platforms.

## Resource loading and saving

- 🔧 [No format limit](Resource-Format-Limits): the limit of 64 resource format loaders and savers is gone.
- 🔧 [Loader index](Loader-Index): loaders are found by extension instead of asking each in turn.
- ✨ [Simple resource formats](Simple-Resource-Formats): register a file format with one call, without a loader class.
- ✨ [Load results](Load-Results): `load_result()` and `save_result()` return the error code and a message; C# `TryLoad<T>()`.
- ✨ [Load requests](Load-Requests): one progress for resources, manifests, preloads, scenes and spawns in slices, and custom steps.
- ✨ [Threaded saving](Threaded-Saving): save a resource on a thread through a `SaveRequest`.
- 🔧 [Resource paths and cache modes](Resource-Paths): which instance `load()` returns, how paths are taken over, saver flags.
- ✨ [Resource database](Resource-Database): `Preloads` fill a queryable in-memory store of resources.
- ✨🛠️ [Startup preloads](Startup-Preloads) **(0.3.1)**: Preloads files and named manifests of the project, set in the Preloads tab of the Project Settings.

## Arrays and C#

- ✨ [Array capacity](Array-Capacity): `get_capacity()`, `reserve()` and `trim_excess()` on `Array`, typed arrays and packed arrays; `Array.with_capacity()`.
- ✨ [Packed array views](Packed-Array-Views): C# reads packed arrays, `Image` data and the MultiMesh buffer without a copy per call.
- ✨ [Children of a type](Children-of-a-Type): `find_children()` in GDScript, typed `GetChildren<T>()` and `FindChildren<T>()` in C#.

## Text serialization

- ✨🔧 [Text serialization](Text-Serialization) **(0.3.3)**: one module per format with the same calls; write objects, arrays and dictionaries to a file and read them back by type.
- ✨ [Data mapper](Data-Mapper) **(0.3.3)**: the rules that turn objects into plain values and back, the same for every format.
- ✨ [Data layout](Data-Layout) **(0.3.3)**: names and types of one record, for formats that hold no types.
- ✨ [Binary layout](Binary-Layout) **(0.3.3)**: records of a fixed size; any record is read directly.
- ✨ [Property filter](Property-Filter): choose which properties become columns or keys by plain names, with `reward.gold` for a nested field.
- ✨ [JSON](JSON), [INI](INI), [CSV](CSV), [XML](XML), [TOML](TOML), [YAML](YAML): one guide per format.
- 🔧 [Comments stay when editing](Keep-Comments-YAML): an edit changes only the edited line of a YAML, TOML or INI file.
- ✨ [Markdown files](Markdown-Files): read sections, check links and headings, show as BBCode.
- 🛠️ [Data files in the Inspector](Data-File-Inspector): a compact read-only view of a data file.
- ✨ [Record readers and writers](Text-Serialization): read and write big text tables one record at a time.
- ✨ [Files, formats and loading](Files-Formats-And-Loading): the layers from file access to entry points, and which call to use.

## Data tables

- ✨ [Data tables](Data-Tables): a typed `DataTable` for every data format, with absent cells, find, sort and validation; tables from arrays of resources and back.
- ✨ [Binary table format](Binary-Table-Format): `.gdtable` files with a row, column or raw layout.
- ✨ [Large data tables](Large-Data-Tables): a table too big for memory opens one page at a time.
- ✨ [Rows into your own classes](Load-Rows-Into-Your-Own-Classes): load table files straight into GDScript, C# and C++ classes.
- ✨ [Node records](Node-Records) **(0.3.3)**: one record per node of a scene branch, and back.
- ✨ [Data table grid](Data-Table-Grid): a fast table control with sorting, selection, cell editing and own editors.
- ✨ [Data tree model](Data-Formats-Tree-Model): JSON, YAML, TOML, INI and XML as one tree of nodes with a round trip.
- 🛠️ [Data docks](Data-Docks) **(0.3.3)**: the Tables and Tree docks edit JSON, CSV, INI, XML, YAML and TOML files; the Truely editor style.
- 🛠️ [View Mode and Edit Mode](Data-Files-View-And-Edit-Mode) **(0.3.3)**: a file is edited as text or in a dock, with one undo history.
- 🛠️ [Serialize As and Deserialize From](Serialize-As-And-Deserialize-From) **(0.3.3)**: write arrays, dictionaries, resources and nodes to a file from the context menu, and read them back.

## Runtime file loaders

- ✨ [Image files](Image-Files): load and save image files at runtime, with encoder options.
- ✨ [Audio files](Audio-Files): load WAV, Ogg Vorbis, MP3 and Opus at runtime; save WAV.
- ✨ [Opus audio](Opus-Audio): `.opus` files, imported or loaded at runtime.
- ✨ [Video files](Video-Files): load Ogg Theora and WebM videos at runtime.
- ✨🧪 [WebM video](WebM-Video): VP9 and VP8 with alpha and seeking.
- ✨ [Font files](Font-Files): load fonts at runtime, save font files, system fonts by name.
- ✨ [Scene formats](Scene-Formats): load glTF, GLB and FBX scenes at runtime; save glTF and GLB.

## Packs and streaming

- ✨🛠️ [PCK packages](PCK-Packages): read, edit, build, extract, mount and unmount packs; the PCK Package dock edits a pack description as a folder tree and a file table **(0.3.1)**.
- ✨ [Streaming assets](Streaming-Assets): ship files with an export and read them with `streaming://`.

## Databases

- ✨🛠️ [SQLite](SQLite): databases in `user://`, `res://` and PCKs with queries, prepared statements and transactions; tables are created and edited in the [SQLite Database dock](SQLite-Database-Dock) **(0.3.3)**.

## Networking

- ✨ [HTTP requests](HTTP-Requests): a request as an editable `HTTPRequestTarget` resource with placeholders, answered by a typed `HTTPResponse`.
- ✨ [HTTP server](HTTP-Server): answer HTTP and HTTPS requests from the game or the editor, with routes, limits and file serving.

## Audio

- ✨ [Audio mixer](Audio-Mixer): global channels with queues, fades and ducking.
- ✨ [Audio commands](Audio-Commands): data-driven control of the mixer (soundboards, ambience groups).
- ✨ [Player fades and playlists](Audio-Player-Fades-And-Playlists): fade in and out, crossfade, track signals, typed playlists.
- ✨ [Track information](Audio-Track-Information): title, artist, album and cover of every stream, read from the file tags; the Import dock shows the tags as placeholders **(0.3.1)**.
- ✨ [Audio waveform](Audio-Waveform) **(0.3.1)**: draw the waveform of a stream or a player as a control or a texture, with playhead and click to seek.
- ✨ [Audio bus slider](Audio-Bus-Slider) **(0.3.1)**: a slider that sets the volume of one audio bus without a script.
- ✨ [Text to speech](Text-to-Speech): personas, queues and music ducking.
- ✨ [Subtitles](Subtitles): SubRip, WebVTT, TTML, ASS and SBV files as `Subtitle` resources.
- ✨ [Subtitle player](Subtitle-Player): a node that follows a stream or video player and reports the current segment.
- ✨ [Subtitle display](Subtitle-Display): a label that shows the lines of a subtitle player with speaker colors.
- 🛠️ [Subtitles dock](Subtitles-Dock): time subtitles as a table and on a timeline with the waveform.

## Localization

- ✨ [Localization](Localization): the overview of catalogs, text localization and text insertion, and the migration from `TranslationServer`.
- ✨ [Localization catalogs](Localization-Catalogs): one table per key and locale for texts and localized files.
- 🛠️ [Localization editor](Localization-Editor): edit catalogs as tables in the Tables dock, with missing keys, notes and POT export.
- ✨ [Text localization](Text-Localization): texts of the current locale with fallback, contexts, plurals and placeholders.
- ✨ [Locale channels](Locale-Channels): one locale per part of the game (interface, audio, subtitles).
- ✨ [Locale picker](Locale-Picker): language and country lists with filter and a dialog for games.
- ✨ [Localized text](Localized-Text): a resource that binds a translated text to a Label or Button.
- ✨ [Text insertion](Text-Insertion): fill `{name}` placeholders from arguments, providers and resources.

## Settings

- ✨ [Settings servers](Settings-Servers): load, save, apply and reset player settings, one file per domain; all domains extend `Settings` **(0.3.1)**.
- 🛠️ [Project settings of Truely](Project-Settings-Of-Truely) **(0.3.1)**: every setting the fork adds, in Godot's sections; the Localization and Preloads tabs; old names move by themselves.
- ✨ Audio: [audio bus settings](Audio-Bus-Settings), [audio device settings](Audio-Device-Settings), [TTS persona settings](TTS-Persona-Settings).
- ✨ Input: [input settings](Input-Settings), [input map settings](Input-Map-Settings), [input icons](Input-Icons).
- ✨ Display and graphics: [window settings](Window-Settings), [render quality settings](Render-Quality-Settings), [texture settings](Texture-Settings), [texture streaming settings](Texture-Streaming-Settings), [shadow settings](Shadow-Settings), [render effect settings](Render-Effect-Settings), [graphics presets](Graphics-Presets).
- ✨ Game: [language settings](Language-Settings), [engine settings](Engine-Settings), [camera 3D settings](Camera-3D-Settings), [accessibility settings](Accessibility-Settings), [XR settings](XR-Settings).
- ✨ [Device option buttons](Device-Option-Buttons) **(0.3.1)**: ready-made menus for input device, screen, resolution, GPU, window, input action and voice.
- ✨ [Audio device option button](Audio-Device-Option-Button) and [locale option button](Locale-Option-Button): ready-made menus for the audio device and the language.

## 2D

- ✨🛠️ [Sprite sheet](Sprite-Sheet): one texture with named regions, with an editor and auto slice.
- ✨ [TileSet coordinate axes](TileSet-Coordinate-Axes): choose the direction of X and Y for every tile shape and layout.
- ✨🛠️ [Tile map pathfinding](Tile-Map-Pathfinding): grid and hexagon maps, walls, costs and one-way exits from custom data.
- 🛠️ [Tile map path graph debug](Tile-Map-Path-Graph-Debug): the path graph as an overlay in the TileMap editor and at runtime; exits are painted in the editor.
- ✨ [Tile map quadrants](Tile-Map-Quadrants): turn single rendering and physics quadrants off.
- ✨ [Mask2D](Mask2D): a `CanvasGroup` that masks its children with a texture.
- 🔧 [2D rendering performance](2D-Rendering-Performance): off-screen items and draw commands are skipped, culling runs before Y-sorting.
- ✨ [World-space progress bars](World-Space-Progress-Bars): a server for hundreds of unit bars.

## Physics

- ✨ [Batched ray queries](Physics-Intersect-Rays): cast many rays in one call in 2D and 3D, with results in reusable arrays.

## GUI

- ✨ [Flex container](Flex-Container): wrap, justify, grow and shrink children like CSS flexbox.
- ✨ [Container separation](Container-Separation): `separation` and `margin_*` as properties on the containers.
- ✨ [Callable server](Callable-Server) **(0.3.1)**: register functions by name and call them from a `CallableButton` without a script.

## Flow graphs

- ✨ [Flow graphs](Flow-Graphs): nodes with typed ports, flow and data connections, variables and validation.
- ✨ [Flow graph playback](Flow-Graph-Playback): step through nodes, choices, waits and subgraphs; save and restore.
- 🛠️ [Flow graph editor](Flow-Graph-Editor): a bottom dock with frames, undo and custom node types.
- 🛠️ [Flow graph debugger](Flow-Graph-Debugger): highlights the active node of a running playback.
- ✨ [Flow graph formats](Flow-Graph-Formats): Mermaid import and export, JSON, YAML and TOML.
- ✨ [Dialogue graphs](Dialogue-Graphs): line and choice nodes with options, conditions and translation; a line can be spoken from a subtitle file **(0.3.1)**.
- ✨ [Dialogue speakers](Dialogue-Speakers): the speakers of a game (name, color, portrait, voice) in one resource.
- ✨ [Dialogue and cutscenes](Dialogue-And-Cutscenes): voiced lines and scene, loaded-scene and video cutscenes with skipping.

## Game flow

- ✨ [Timers](Timers): countdowns, stopwatches, ticks and alerts from one server; idle timers cost nothing per frame.
- ✨ [Time](Time): named clocks (real, session, play, simulation) in TimeServer, with clock labels, alarms, schedules and cycles.
- ✨ [Scene transitions](Scene-Transitions): change scenes behind a fading, loading or splash screen; ready-made splash and loading scenes from the editor **(0.3.1)**.
- ✨ [Commands](Commands): console commands, a chat line, a console and cheat codes.
- ✨ [Statistics](Statistics): counters with limits and packs, change signals, controls and store sync.
- ✨ [Achievements](Achievements): conditions on statistics, unlock and progress, controls and store sync.
- ✨ [Seeds](Seeds): seeds and named random streams.

## Display and performance

- ✨ [Viewport registry](Viewport-Registry): list every `Viewport` and `Window` and find the node by `RID` or window ID.
- ✨ [Screenshots](Screenshots): screenshots of viewports and screens with a project-wide folder and file name pattern.
- ✨ [Performance recorder](Performance-Recorder): per-frame metrics to a ring buffer and CSV, summaries and performance budgets.

## Editor

- 🛠️ [Folder colors](Folder-Colors): custom folder colors in the FileSystem dock.
- 🛠️ Inspector and docks **(0.3.1)**: the Inspector shows read-only previews; editing happens in the [Data docks](Data-Docks), the [PCK Package dock](PCK-Packages) and the [Subtitles dock](Subtitles-Dock).

## Building and releases

- [Building](Building): build the editor and the export templates yourself.
- [Releases](Releases): release names, the Truely version number and where to download.
- [How to develop a feature](How-To-Develop-A-Feature): change the engine yourself, step by step.
