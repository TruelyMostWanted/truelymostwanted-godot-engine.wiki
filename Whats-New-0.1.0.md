# What's New in 0.1.0

The first numbered release: a compact topic list of everything it shipped. Later versions list only their own changes: [0.2.0](Whats-New-0.2.0).

- **Godot base:** Godot 4.8 beta 5, commit [`995b042db8`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/995b042db8).
- **Truely version:** `Engine.get_version_info()["truely_version"]` returns `0.1.0`; `--truely-version` prints it on the command line.
- **Version string:** `4.8.beta5.truely.995b042db` (.NET: `4.8.beta5.mono.truely.995b042db`).
- **Versions:** Previous: none (first release) · Next: [0.2.0](Whats-New-0.2.0) · all versions in the [Features overview](Features-Overview).
- Symbols: ✨ new · 🔧 improved · 🐛 fixed · ⚠️ breaking · 🧪 experimental · 🛠️ editor · 📦 build/release.

<!-- toc -->
**Contents**

1\. [What's new](#whats-new)<br>
2\. [Paths and files](#paths-and-files)<br>
&emsp;2.1\. [✨ Path prefixes](#-path-prefixes)<br>
&emsp;2.2\. [✨ Recursive directory listing](#-recursive-directory-listing)<br>
&emsp;2.3\. [✨ File manifests](#-file-manifests)<br>
&emsp;2.4\. [✨ Cached resource paths](#-cached-resource-paths)<br>
3\. [Resource loading and saving](#resource-loading-and-saving)<br>
&emsp;3.1\. [🔧 No format limit](#-no-format-limit)<br>
&emsp;3.2\. [🔧 Loader index](#-loader-index)<br>
&emsp;3.3\. [✨ Simple resource formats](#-simple-resource-formats)<br>
&emsp;3.4\. [✨ Load results](#-load-results)<br>
&emsp;3.5\. [✨ Resource database](#-resource-database)<br>
4\. [Text serialization](#text-serialization)<br>
&emsp;4.1\. [✨🔧 Text formats as resources](#-text-formats-as-resources)<br>
&emsp;4.2\. [✨ JSON](#-json)<br>
&emsp;4.3\. [✨ YAML and TOML modules](#-yaml-and-toml-modules)<br>
&emsp;4.4\. [✨ Data schemas](#-data-schemas)<br>
&emsp;4.5\. [🛠️ Data files in the script editor](#-data-files-in-the-script-editor)<br>
&emsp;4.6\. [🛠️ CSV Table dock](#-csv-table-dock)<br>
5\. [Runtime file loaders](#runtime-file-loaders)<br>
&emsp;5.1\. [✨ Image files](#-image-files)<br>
&emsp;5.2\. [✨ Audio files](#-audio-files)<br>
&emsp;5.3\. [✨ Opus audio](#-opus-audio)<br>
&emsp;5.4\. [✨ Video files](#-video-files)<br>
&emsp;5.5\. [✨🧪 WebM video](#-webm-video)<br>
&emsp;5.6\. [✨ Font files](#-font-files)<br>
&emsp;5.7\. [✨ Scene formats](#-scene-formats)<br>
6\. [Packs and streaming](#packs-and-streaming)<br>
&emsp;6.1\. [✨🛠️ PCK packages](#-pck-packages)<br>
&emsp;6.2\. [✨ Streaming assets](#-streaming-assets)<br>
7\. [Databases](#databases)<br>
&emsp;7.1\. [✨🛠️ SQLite](#-sqlite)<br>
8\. [Audio](#audio)<br>
&emsp;8.1\. [✨ Text to speech](#-text-to-speech)<br>
&emsp;8.2\. [✨ Audio mixer](#-audio-mixer)<br>
&emsp;8.3\. [✨ Audio commands](#-audio-commands)<br>
&emsp;8.4\. [✨ Subtitles](#-subtitles)<br>
&emsp;8.5\. [✨ Subtitle player](#-subtitle-player)<br>
9\. [Settings](#settings)<br>
&emsp;9.1\. [✨ Settings servers](#-settings-servers)<br>
&emsp;9.2\. [✨🛠️ Audio bus settings](#-audio-bus-settings)<br>
&emsp;9.3\. [✨ Audio device settings](#-audio-device-settings)<br>
&emsp;9.4\. [✨ Language settings](#-language-settings)<br>
&emsp;9.5\. [✨ Engine settings](#-engine-settings)<br>
&emsp;9.6\. [✨ Input settings](#-input-settings)<br>
&emsp;9.7\. [✨ Input map settings](#-input-map-settings)<br>
&emsp;9.8\. [✨🛠️ Input icons](#-input-icons)<br>
&emsp;9.9\. [✨ Window settings](#-window-settings)<br>
&emsp;9.10\. [✨ Render quality settings](#-render-quality-settings)<br>
&emsp;9.11\. [✨ Texture and texture streaming settings](#-texture-and-texture-streaming-settings)<br>
&emsp;9.12\. [✨ Shadow settings](#-shadow-settings)<br>
&emsp;9.13\. [✨ Render effect settings](#-render-effect-settings)<br>
&emsp;9.14\. [✨ Graphics presets](#-graphics-presets)<br>
&emsp;9.15\. [✨ Camera 3D settings](#-camera-3d-settings)<br>
&emsp;9.16\. [✨ Accessibility settings](#-accessibility-settings)<br>
&emsp;9.17\. [✨ TTS persona settings](#-tts-persona-settings)<br>
&emsp;9.18\. [✨ XR settings](#-xr-settings)<br>
10\. [2D](#2d)<br>
&emsp;10.1\. [✨🛠️ Sprite sheet](#-sprite-sheet)<br>
&emsp;10.2\. [✨ TileSet coordinate axes](#-tileset-coordinate-axes)<br>
&emsp;10.3\. [✨🛠️ Tile map pathfinding](#-tile-map-pathfinding)<br>
&emsp;10.4\. [✨ World-space progress bars](#-world-space-progress-bars)<br>
11\. [Flow graphs](#flow-graphs)<br>
&emsp;11.1\. [✨ Flow graph resources](#-flow-graph-resources)<br>
&emsp;11.2\. [🛠️ Flow graph editor](#-flow-graph-editor)<br>
&emsp;11.3\. [✨ Flow graph playback](#-flow-graph-playback)<br>
&emsp;11.4\. [✨ Dialogue graphs](#-dialogue-graphs)<br>
&emsp;11.5\. [✨ Flow graph formats](#-flow-graph-formats)<br>
&emsp;11.6\. [🛠️ Flow graph debugger](#-flow-graph-debugger)<br>
12\. [Scene, display, networking, random, performance](#scene-display-networking-random-performance)<br>
&emsp;12.1\. [✨ Children of a type](#-children-of-a-type)<br>
&emsp;12.2\. [✨ Viewport registry](#-viewport-registry)<br>
&emsp;12.3\. [✨ Screenshots](#-screenshots)<br>
&emsp;12.4\. [✨ HTTP requests](#-http-requests)<br>
&emsp;12.5\. [✨ Seeds](#-seeds)<br>
&emsp;12.6\. [✨ Process memory](#-process-memory)<br>
&emsp;12.7\. [✨ Performance recorder](#-performance-recorder)<br>
13\. [Editor](#editor)<br>
&emsp;13.1\. [🛠️ Folder colors](#-folder-colors)<br>
&emsp;13.2\. [🛠️ Editor icons](#-editor-icons)<br>
&emsp;13.3\. [🔧 API review](#-api-review)<br>
14\. [Building and releases](#building-and-releases)<br>
15\. [Fixes](#fixes)<br>
16\. [Upgrade notes](#upgrade-notes)
<!-- /toc -->

## What's new

## Paths and files

### ✨ Path prefixes
- Guide: [Path prefixes](Path-Prefixes)
- `exec://`, `appdata://` and your own prefixes, set per platform. (#3, #60)
- Prefixes into `res://` or `user://` work in exports via `FileAccess`/`DirAccess`. (#87)
- `PathInfo` resolves paths into all forms, untrusted paths safely. (#33)

### ✨ Recursive directory listing
- Guide: [Recursive directory listing](Recursive-Directory-Listing)
- `DirAccess` lists file and folder paths recursively, filtered by extension. (#39)

### ✨ File manifests
- Guide: [File manifests](File-Manifests)
- One resource describes the files of folders and lists. (#7)
- Load them together, validate and watch folders. (#8)

### ✨ Cached resource paths
- Guide: [Cached resource paths](Cached-Resource-Paths)
- `ResourceLoader.get_cached_paths()` lists and counts cached resources. (#1)
- Filter by class, extension, directory and kind. (#37, #235)

## Resource loading and saving

### 🔧 No format limit
- Guide: [No format limit](Resource-Format-Limits)
- The limit of 64 resource format loaders and savers is gone. (#2)

### 🔧 Loader index
- Guide: [Loader index](Loader-Index)
- Loaders are found by extension instead of asking each in turn. (#6, #34)
- Covers script, C#, GDExtension and binary loaders. (#53)

### ✨ Simple resource formats
- Guide: [Simple resource formats](Simple-Resource-Formats)
- Register a file format with one call, no loader class needed. (#35)

### ✨ Load results
- Guide: [Load results](Load-Results)
- `load_result()`/`save_result()` return error code and message. (#70)
- C# gets `TryLoad<T>()`.

### ✨ Resource database
- Guide: [Resource database](Resource-Database)
- Preload lists fill a queryable in-memory store of resources. (#9)

## Text serialization

### ✨🔧 Text formats as resources
- Guide: [Text formats as resources](Text-Serialization)
- INI, CSV, XML, TOML and YAML are resources like `JSON`. (#4, #241, #268)
- `ResourceTextSerializer` saves and loads any resource in six formats. (#5, #68, #73)
- `ConfigFile`-style API per format, typed `SerializerOptions`. (#93)

### ✨ JSON
- Guide: [JSON](JSON)
- `JSON.serialize()`/`deserialize()` handle whole resources. (#73)
- Errors show live in the editor.

### ✨ YAML and TOML modules
- Guide: [YAML](YAML), [TOML](TOML)
- Read and write data and any resource. (#36, #155)
- YAML files hold several documents, edited by index. (#268)

### ✨ Data schemas
- Guide: [Data schemas](Data-Schemas)
- Describe fields once: types, ranges, enums, patterns. (#270)
- Validate CSV, INI, JSON, TOML, YAML or XML, in code or editor. (#277)

### 🛠️ Data files in the script editor
- Guide: [Data files in the script editor](Data-Schemas#live-errors-and-the-csv-table-dock)
- Highlighting for CSV, XML, TOML and YAML; live parse and schema errors. (#278)
- YAML keeps space indentation. (#332)

### 🛠️ CSV Table dock
- Guide: [CSV Table dock](CSV#in-the-editor)
- Edit a CSV as a typed table; paste from spreadsheets, undo/redo. (#279)
- Translation CSV checks. (#280)
- Data CSVs no longer log "Invalid locale format" on import. (#281)

## Runtime file loaders

Formats that `ResourceLoader.load()` and `ResourceSaver.save()` handle at runtime, outside the editor's import.

### ✨ Image files
- Guide: [Image files](Image-Files)
- Load PNG, JPG, WebP, BMP, TGA, SVG, EXR, HDR, KTX and DDS. (#101)
- Save with encoder options.

### ✨ Audio files
- Guide: [Audio files](Audio-Files)
- Load WAV, Ogg Vorbis, MP3 and Opus; save WAV. (#102, #103, #104, #199)

### ✨ Opus audio
- Guide: [Opus audio](Opus-Audio)
- `.opus` files with import and runtime `load()`. (#195, #199)
- Also proposed to Godot ([godotengine/godot#117921](https://github.com/godotengine/godot/pull/117921)).

### ✨ Video files
- Guide: [Video files](Video-Files)
- Ogg Theora (`.ogv`) at runtime. (#105)
- Same import rule as the other loaders. (#202)

### ✨🧪 WebM video
- Guide: [WebM video](WebM-Video)
- Experimental `.webm` with VP9, alpha, seeking and runtime `load()`. (#196, #200)
- VP8 is a build option, on by default. (#201)
- Also proposed to Godot ([godotengine/godot#119299](https://github.com/godotengine/godot/pull/119299)).

### ✨ Font files
- Guide: [Font files](Font-Files)
- Load and save TTF, OTF, WOFF, WOFF2, Type 1 and BMFont. (#96)

### ✨ Scene formats
- Guide: [Scene formats](Scene-Formats)
- Load glTF, GLB and FBX as `PackedScene`; save glTF and GLB. (#95)

## Packs and streaming

### ✨🛠️ PCK packages
- Guide: [PCK packages](PCK-Packages)
- Read, edit, build, extract, mount and unmount packs from one server. (#10, #65)
- Packs are resources, edited in the Inspector. (#83, #85)
- Build through the export pipeline; extract with "Extract Pack". (#84, #86)

### ✨ Streaming assets
- Guide: [Streaming assets](Streaming-Assets)
- Ship a project folder with the export, read via `streaming://`. (#66, #88)
- Raw, embedded, as `.app`/`.ipa` bundle resources or a second pack. (#89, #90, #91)

## Databases

### ✨🛠️ SQLite
- Guide: [SQLite](SQLite)
- Databases in `user://`, `res://` and PCKs through `FileAccess`. (#229, #252)
- Queries, prepared statements, transactions and a schema API. (#292)
- Inspector table overview and a table editor for rows. (#293)

## Audio

### ✨ Text to speech
- Guide: [Text to speech](Text-to-Speech)
- Speech through personas (voice, rate, volume) as resources. (#12)

### ✨ Audio mixer
- Guide: [Audio mixer](Audio-Mixer)
- Global audio channels with queues and fades. (#13, #74)
- Ducking while text to speech is speaking. (#76)

### ✨ Audio commands
- Guide: [Audio commands](Audio-Commands)
- Control the mixer from data: soundboards, ambience, CSV command lists. (#75)

### ✨ Subtitles
- Guide: [Subtitles](Subtitles)
- SubRip as a `Subtitle` resource, Inspector table, server with signals. (#227)
- WebVTT, TTML/DFXP, SubStation Alpha and SBV. (#233)

### ✨ Subtitle player
- Guide: [Subtitle player](Subtitle-Player)
- A node that follows an audio, video or animation player. (#260)

## Settings

Each domain is an engine singleton with a settings resource. Values load at startup, save to one file per domain (format and file name set in Project Settings) and apply to the engine directly.

### ✨ Settings servers
- Guide: [Settings servers](Settings-Servers)
- Shared base: load, save, apply, defaults, reset. (#14, #15, #184, #189)
- Confirmation during apply and values that need a restart. (#71)
- Typed signals per domain and script-defined domains. (#173)

### ✨🛠️ Audio bus settings
- Guide: [Audio bus settings](Audio-Bus-Settings)
- Volume, mute and solo per bus, from the bus layout. (#16, #122)
- A mixer in the Inspector. (#185)

### ✨ Audio device settings
- Guide: [Audio device settings](Audio-Device-Settings)
- Output and input device. (#16)

### ✨ Language settings
- Guide: [Language settings](Language-Settings)
- Locale, pseudolocalization, layout direction. (#17)

### ✨ Engine settings
- Guide: [Engine settings](Engine-Settings)
- Frame rate limit, time scale, physics rate, low-processor mode. (#26)

### ✨ Input settings
- Guide: [Input settings](Input-Settings)
- Sensitivity, inversion, deadzone, vibration, toggle or hold. (#19)

### ✨ Input map settings
- Guide: [Input map settings](Input-Map-Settings)
- Rebind keys and buttons with conflict checks, save and reset. (#18, #193)
- `InputActionRebinder` captures and filters a new binding. (#191)
- Built-in and custom actions with faster event lookup. (#172)

### ✨🛠️ Input icons
- Guide: [Input icons](Input-Icons)
- Own icons per input, in the Input Map and in-game prompts. (#198)

### ✨ Window settings
- Guide: [Window settings](Window-Settings)
- Mode, size, screen, V-Sync, content scale, HDR. (#20, #243)

### ✨ Render quality settings
- Guide: [Render quality settings](Render-Quality-Settings)
- 3D scaling, anti-aliasing, LOD, VRS, occlusion culling. (#21, #243)

### ✨ Texture and texture streaming settings
- Guide: [Texture](Texture-Settings), [texture streaming settings](Texture-Streaming-Settings)
- Anisotropy, mipmap bias, decal, projector and pixel-art filters. (#22, #243)
- Streaming on or off, VRAM budget, mip levels.

### ✨ Shadow settings
- Guide: [Shadow settings](Shadow-Settings)
- Shadow atlases, quadrant subdivisions, soft shadow quality. (#23, #243)

### ✨ Render effect settings
- Guide: [Render effect settings](Render-Effect-Settings)
- Effect quality and switches for glow, SSAO, fog and more. (#24, #243)
- Brightness, contrast, saturation.

### ✨ Graphics presets
- Guide: [Graphics presets](Graphics-Presets)
- Low, Medium, High, Ultra and Custom across the graphics domains. (#25, #243)

### ✨ Camera 3D settings
- Guide: [Camera 3D settings](Camera-3D-Settings)
- Field of view, aspect mode, clip planes, shake and head bob. (#28)

### ✨ Accessibility settings
- Guide: [Accessibility settings](Accessibility-Settings)
- UI scale, color schemes, font size, focus outline, spoken focus. (#27)

### ✨ TTS persona settings
- Guide: [TTS persona settings](TTS-Persona-Settings)
- The player's voices, rate, volume and default persona. (#29)

### ✨ XR settings
- Guide: [XR settings](XR-Settings)
- Foveation, render scale, refresh rate, performance levels, hand tracking. (#30)

## 2D

### ✨🛠️ Sprite sheet
- Guide: [Sprite sheet](Sprite-Sheet)
- One texture with named regions; JSON, CSV, INI, TexturePacker import/export. (#50)
- An editor to mark, auto-slice and name regions. (#51)
- Each region opens in Godot's region editor. (#211)

### ✨ TileSet coordinate axes
- Guide: [TileSet coordinate axes](TileSet-Coordinate-Axes)
- Choose the X and Y direction for every tile shape, e.g. Y up. (#228, #261)

### ✨🛠️ Tile map pathfinding
- Guide: [Tile map pathfinding](Tile-Map-Pathfinding)
- Pathfinding graph from a `TileMapLayer`; walls and costs from custom data. (#262, #282)
- [Debug overlay](Tile-Map-Path-Graph-Debug) in the TileMap editor and at runtime. (#283)

### ✨ World-space progress bars
- Guide: [World-space progress bars](World-Space-Progress-Bars)
- Recipes for the stock `ProgressBar`. (#263, #284)
- A server draws hundreds of unit bars in batches. (#285)

## Flow graphs

### ✨ Flow graph resources
- Guide: [Flow graph resources](Flow-Graphs)
- Nodes with typed ports, flow and data connections. (#253, #254)
- Variables, frames and validation, saved as resources. (#255)

### 🛠️ Flow graph editor
- Guide: [Flow graph editor](Flow-Graph-Editor)
- A bottom dock with frames, undo and custom node types. (#257)

### ✨ Flow graph playback
- Guide: [Flow graph playback](Flow-Graph-Playback)
- Step, choose, wait, travel and enter subgraphs; save the state. (#256)
- `FlowGraphPlayer` node.

### ✨ Dialogue graphs
- Guide: [Dialogue graphs](Dialogue-Graphs)
- Line and choice nodes with options, conditions and translation. (#259)

### ✨ Flow graph formats
- Guide: [Flow graph formats](Flow-Graph-Formats)
- Mermaid (`.mmd`) import and export; save as JSON, YAML or TOML. (#258)

### 🛠️ Flow graph debugger
- Guide: [Flow graph debugger](Flow-Graph-Debugger)
- The active node of a running game is highlighted. (#276)

## Scene, display, networking, random, performance

### ✨ Children of a type
- Guide: [Children of a type](Children-of-a-Type)
- Typed `GetChildren<T>()` and `FindChildren<T>()` in C#. (#239)

### ✨ Viewport registry
- Guide: [Viewport registry](Viewport-Registry)
- List every `Viewport` and `Window`; find them by `RID` or window ID. (#242)
- The graphics settings servers can apply to all viewports. (#251)

### ✨ Screenshots
- Guide: [Screenshots](Screenshots)
- Screenshots of viewports and screens, project-wide folder and name pattern. (#237)

### ✨ HTTP requests
- Guide: [HTTP requests](HTTP-Requests)
- Requests as resources with placeholders, typed responses. (#100)

### ✨ Seeds
- Guide: [Seeds](Seeds)
- A global seed and named random streams, saved and restored. (#11)

### ✨ Process memory
- Guide: [Process memory](Process-Memory)
- Memory usage of the process on all platforms. (#77)

### ✨ Performance recorder
- Guide: [Performance recorder](Performance-Recorder)
- Per-frame metrics to a ring buffer and CSV. (#31, #78)
- Summary statistics, hitches and budget checks. (#80)
- .NET runtime metrics: GC, allocations, thread pool. (#79)

## Editor

### 🛠️ Folder colors
- Guide: [Folder colors](Folder-Colors)
- "Set Folder Color..." gets a color picker and recent colors. (#272)

### 🛠️ Editor icons
- Editor icons for the fork's classes. (#306)

### 🔧 API review
- Descriptive names, enums and typed options instead of strings and dictionaries. (#99)

## Building and releases

- 📦 **Truely version:** own version number in the engine, the editor (About, title bar, project manager), the startup line and release names. (#265)
- 📦 **[BUILDING.md](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/BUILDING.md):** build the editor and export templates (standard and .NET) on Windows, Linux and macOS. (#266, #267)
- 📦 **GLOSSARY.md:** terms and a file index by feature. (#266, #267)
- 📦 **Release workflow:** editors and export templates for Windows, Linux, macOS and the Web, built and checked (e.g. no foreign-platform executables) from the release branch `truely-godot-engine-releases`. (#217, #244, #273, #334)
- 📦 **Late platforms:** can be added to an existing release. (#334)
- 📦 **CI and build fixes:** godot-cpp path length, class reference check, SCU test folders, Web/MinGW/sanitizer fixes. (#38, #46, #48, #207, #214, #223)

## Fixes

- 🐛 Popups open at their requested size and centered again, instead of full screen height. (#264)

## Upgrade notes

Compared with the pre-release `3bd081f` (earlier builds of the branch):

- ⚠️ **Video settings renamed** (#243): `VideoWindowSettings` → `WindowSettings`, `VideoQualitySettings` → `RenderQualitySettings`, `VideoEffectSettings` → `RenderEffectSettings`, `VideoShadowSettings` → `ShadowSettings`, `VideoTextureSettings` → `TextureSettings`, `VideoTextureStreamingSettings` → `TextureStreamingSettings`, `VideoPreset` → `GraphicsPreset`, each with its `…SettingsServer`.
- ⚠️ Settings files saved under the old names (`video_window`, `video_quality`, …) are still read.
- ⚠️ **INI, CSV, XML, TOML and YAML are resources** (#268): they now extend `TextDataFormat` (a `Resource`) instead of `RefCounted`.
- ⚠️ `get_data()` is replaced by the `data` property; text is written with the instance method `encode_to_text()` (the static `stringify()` stays).
- ⚠️ `SerializerOptions.ini_plain_values` (bool) → `ini_value_style` (`IniValueStyle` enum).
- ⚠️ Project setting `filesystem/resources/text_formats/ini_plain_values` → `ini_value_style` (the old bool is still read).

New since the pre-release, renamed before this release (only relevant for builds from the branch):

- ⚠️ `TileSet.coordinate_axes` → `swap_x_and_y_axis`, `flip_x`, `flip_y` (#261)
- ⚠️ `SQLiteDatabase.get_path()` → `get_database_path()` (#292)
- ⚠️ `FlowPort.type` accessors → `get_port_type()`/`set_port_type()`, `FlowVariable.type` → `get_variable_type()`/`set_variable_type()` (#255)
