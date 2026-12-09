# What's New in Truely 0.1.0

*2026-11-26 · Godot 4.8 beta 5 · commit [`995b042db8`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/995b042db8)*

![The flow graph editor showing a dialogue with a choice node.](images/Whats-New/0.1.0/cover.png)

Truely 0.1.0 is the first numbered release of the fork. It brings native features for paths, resources, data files, audio, settings, 2D and flow graphs, usable from GDScript, C# and GDExtension. Every feature below is a highlight. Jump to the [Downloads](#downloads) section.

- `Engine.get_version_info()["truely_version"]` returns `0.1.0`; `--truely-version` prints it on the command line.
- Version string: `4.8.beta5.truely.995b042db` (.NET: `4.8.beta5.mono.truely.995b042db`).

<!-- toc -->
**Contents**

1\. [Highlights](#highlights)<br>
&emsp;1.1\. [Core: Path prefixes](#core-path-prefixes)<br>
&emsp;1.2\. [Core: Recursive directory listing](#core-recursive-directory-listing)<br>
&emsp;1.3\. [Core: File manifests](#core-file-manifests)<br>
&emsp;1.4\. [Core: Cached resource paths](#core-cached-resource-paths)<br>
&emsp;1.5\. [Core: No format limit](#core-no-format-limit)<br>
&emsp;1.6\. [Core: Loader index](#core-loader-index)<br>
&emsp;1.7\. [Core: Simple resource formats](#core-simple-resource-formats)<br>
&emsp;1.8\. [Core: Load results](#core-load-results)<br>
&emsp;1.9\. [Core: Resource database](#core-resource-database)<br>
&emsp;1.10\. [Data: Text formats as resources](#data-text-formats-as-resources)<br>
&emsp;1.11\. [Data: JSON](#data-json)<br>
&emsp;1.12\. [Data: YAML and TOML modules](#data-yaml-and-toml-modules)<br>
&emsp;1.13\. [Data: Data schemas](#data-data-schemas)<br>
&emsp;1.14\. [Editor: Data files in the script editor](#editor-data-files-in-the-script-editor)<br>
&emsp;1.15\. [Editor: CSV Table dock](#editor-csv-table-dock)<br>
&emsp;1.16\. [Core: Image files](#core-image-files)<br>
&emsp;1.17\. [Audio: Audio files](#audio-audio-files)<br>
&emsp;1.18\. [Audio: Opus audio](#audio-opus-audio)<br>
&emsp;1.19\. [Core: Video files](#core-video-files)<br>
&emsp;1.20\. [Core: WebM video](#core-webm-video)<br>
&emsp;1.21\. [Core: Font files](#core-font-files)<br>
&emsp;1.22\. [Core: Scene formats](#core-scene-formats)<br>
&emsp;1.23\. [Build: PCK packages](#build-pck-packages)<br>
&emsp;1.24\. [Build: Streaming assets](#build-streaming-assets)<br>
&emsp;1.25\. [Data: SQLite](#data-sqlite)<br>
&emsp;1.26\. [Audio: Text to speech](#audio-text-to-speech)<br>
&emsp;1.27\. [Audio: Audio mixer](#audio-audio-mixer)<br>
&emsp;1.28\. [Audio: Audio commands](#audio-audio-commands)<br>
&emsp;1.29\. [Audio: Subtitles](#audio-subtitles)<br>
&emsp;1.30\. [Audio: Subtitle player](#audio-subtitle-player)<br>
&emsp;1.31\. [Settings: Settings servers](#settings-settings-servers)<br>
&emsp;1.32\. [Settings: Audio bus settings](#settings-audio-bus-settings)<br>
&emsp;1.33\. [Settings: Audio device settings](#settings-audio-device-settings)<br>
&emsp;1.34\. [Settings: Language settings](#settings-language-settings)<br>
&emsp;1.35\. [Settings: Engine settings](#settings-engine-settings)<br>
&emsp;1.36\. [Settings: Input settings](#settings-input-settings)<br>
&emsp;1.37\. [Settings: Input map settings](#settings-input-map-settings)<br>
&emsp;1.38\. [Settings: Input icons](#settings-input-icons)<br>
&emsp;1.39\. [Settings: Window settings](#settings-window-settings)<br>
&emsp;1.40\. [Settings: Render quality settings](#settings-render-quality-settings)<br>
&emsp;1.41\. [Settings: Texture and texture streaming settings](#settings-texture-and-texture-streaming-settings)<br>
&emsp;1.42\. [Settings: Shadow settings](#settings-shadow-settings)<br>
&emsp;1.43\. [Settings: Render effect settings](#settings-render-effect-settings)<br>
&emsp;1.44\. [Settings: Graphics presets](#settings-graphics-presets)<br>
&emsp;1.45\. [Settings: Camera 3D settings](#settings-camera-3d-settings)<br>
&emsp;1.46\. [Settings: Accessibility settings](#settings-accessibility-settings)<br>
&emsp;1.47\. [Settings: TTS persona settings](#settings-tts-persona-settings)<br>
&emsp;1.48\. [Settings: XR settings](#settings-xr-settings)<br>
&emsp;1.49\. [2D: Sprite sheet](#2d-sprite-sheet)<br>
&emsp;1.50\. [2D: TileSet coordinate axes](#2d-tileset-coordinate-axes)<br>
&emsp;1.51\. [2D: Tile map pathfinding](#2d-tile-map-pathfinding)<br>
&emsp;1.52\. [GUI: World-space progress bars](#gui-world-space-progress-bars)<br>
&emsp;1.53\. [Flow graphs: Flow graph resources](#flow-graphs-flow-graph-resources)<br>
&emsp;1.54\. [Editor: Flow graph editor](#editor-flow-graph-editor)<br>
&emsp;1.55\. [Flow graphs: Flow graph playback](#flow-graphs-flow-graph-playback)<br>
&emsp;1.56\. [Flow graphs: Dialogue graphs](#flow-graphs-dialogue-graphs)<br>
&emsp;1.57\. [Flow graphs: Flow graph formats](#flow-graphs-flow-graph-formats)<br>
&emsp;1.58\. [Editor: Flow graph debugger](#editor-flow-graph-debugger)<br>
&emsp;1.59\. [Core: Children of a type](#core-children-of-a-type)<br>
&emsp;1.60\. [Core: Viewport registry](#core-viewport-registry)<br>
&emsp;1.61\. [Core: Screenshots](#core-screenshots)<br>
&emsp;1.62\. [Networking: HTTP requests](#networking-http-requests)<br>
&emsp;1.63\. [Core: Seeds](#core-seeds)<br>
&emsp;1.64\. [Core: Process memory](#core-process-memory)<br>
&emsp;1.65\. [Core: Performance recorder](#core-performance-recorder)<br>
&emsp;1.66\. [Editor: Folder colors](#editor-folder-colors)<br>
&emsp;1.67\. [And more!](#and-more)<br>
2\. [Upgrade notes](#upgrade-notes)<br>
3\. [Measurements](#measurements)<br>
4\. [Changelog](#changelog)<br>
5\. [Downloads](#downloads)<br>
6\. [Bug reports](#bug-reports)
<!-- /toc -->

## Highlights

### Core: Path prefixes

Godot knows `res://` and `user://`, but a game also needs the folder of the executable, the platform's app data and its own shortcuts. Path prefixes add `exec://`, `appdata://` and custom prefixes that map to a folder, set per platform. Prefixes that point into `res://` or `user://` also work in exports, and `PathInfo` resolves any path into all its forms and handles untrusted paths safely. Use `PathPrefixServer` and `PathInfo`.

Wiki: [Path prefixes](Path-Prefixes)  
Issue: [#3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3), [#60](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/60), [#87](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/87), [#33](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/33)  
PR: [#43](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/43), [#61](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/61), [#106](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/106)

### Core: Recursive directory listing

Listing all files below a folder meant writing the recursion by hand. `DirAccess` now returns file and folder paths recursively, filtered by extension.

Wiki: [Recursive directory listing](Recursive-Directory-Listing)  
Issue: [#39](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/39)  
PR: [#44](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/44)

### Core: File manifests

Games often need to know which files a folder or list contains, and to load them together. A `FilesManifest` resource describes the files of folders and lists; `FilesManifestServer` loads them together, validates them and watches folders for changes.

Wiki: [File manifests](File-Manifests)  
Issue: [#7](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/7), [#8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/8)  
PR: [#55](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/55), [#59](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/59)

### Core: Cached resource paths

There was no way to ask which resources are loaded. `ResourceLoader.get_cached_paths()` lists and counts the cached resources, filtered by class, extension, directory and kind.

Wiki: [Cached resource paths](Cached-Resource-Paths)  
Issue: [#1](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1), [#37](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/37), [#235](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/235)  
PR: [#41](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/41), [#52](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/52), [#236](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/236), [#247](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/247), [#249](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/249)

### Core: No format limit

The engine accepted at most 64 resource format loaders and savers. The limit is gone, so plugins and modules can register as many formats as they need.

Wiki: [No format limit](Resource-Format-Limits)  
Issue: [#2](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2)  
PR: [#42](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/42)

### Core: Loader index

`ResourceLoader` asked every loader in turn whether it could open a file. Loaders are now found through an index by extension, covering script, C#, GDExtension and binary loaders too; `rebuild_extension_index()` refreshes it.

Wiki: [Loader index](Loader-Index)  
Issue: [#6](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/6), [#34](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/34), [#53](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/53)  
PR: [#54](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/54), [#81](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/81)

### Core: Simple resource formats

A new file format needed a loader class. `register_extension_loader()` and `register_extension_saver()` register a format with one call.

Wiki: [Simple resource formats](Simple-Resource-Formats)  
Issue: [#35](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/35)  
PR: [#67](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/67)

### Core: Load results

`load()` returns `null` on failure and the reason is only in the log. `ResourceLoader.load_result()` and `ResourceSaver.save_result()` return the error code and message; C# gets `TryLoad<T>()`.

Wiki: [Load results](Load-Results)  
Issue: [#70](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/70)  
PR: [#108](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/108)

### Core: Resource database

`PreloadList` resources fill a queryable in-memory store of resources through `ResourceDatabase`, so a game can preload its data once and look it up by name or type.

Wiki: [Resource database](Resource-Database)  
Issue: [#9](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/9)  
PR: [#62](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/62)

### Data: Text formats as resources

JSON was the only text format that was a resource. INI, CSV, XML, TOML and YAML are resources too, and `ResourceTextSerializer` saves and loads any resource in six formats. Each format has a `ConfigFile`-style API and typed `SerializerOptions`.

![Text formats as resources: insp data.](images/Whats-New/0.1.0/text-formats-as-resources-insp-data.png)

![Text formats as resources: insp serializer options.](images/Whats-New/0.1.0/text-formats-as-resources-insp-serializer-options.png)

Wiki: [Text formats as resources](Text-Serialization)  
Issue: [#4](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/4), [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5), [#68](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/68), [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73), [#93](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/93), [#241](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/241), [#268](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/268)  
PR: [#57](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/57), [#58](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/58), [#92](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/92), [#129](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/129), [#154](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/154), [#302](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/302), [#311](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/311)

### Data: JSON

`JSON.serialize()` and `JSON.deserialize()` handle whole resources. Parse errors show live in the editor.

![JSON: text editor error.](images/Whats-New/0.1.0/json-text-editor-error.png)

Wiki: [JSON](JSON)  
Issue: [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73)  
PR: [#154](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/154)

### Data: YAML and TOML modules

Two new modules read and write data and any resource as YAML or TOML. A YAML file can hold several documents, which are edited by index.

Wiki: [YAML](YAML), [TOML](TOML)  
Issue: [#36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/36), [#155](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/155), [#268](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/268)  
PR: [#64](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/64), [#162](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/162), [#302](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/302), [#311](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/311)

### Data: Data schemas

Data files had no way to state what they must contain. A `DataSchema` describes fields once, with types, ranges, enums and patterns, and validates CSV, INI, JSON, TOML, YAML or XML, in code or in the editor.

![Data schemas: insp schema.](images/Whats-New/0.1.0/data-schemas-insp-schema.png)

Wiki: [Data schemas](Data-Schemas)  
Issue: [#270](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/270), [#277](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/277)  
PR: [#319](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/319)

### Editor: Data files in the script editor

CSV, XML, TOML and YAML files get syntax highlighting in the script editor, with live parse and schema errors. YAML keeps space indentation.

![Data files in the script editor: data file schema errors.](images/Whats-New/0.1.0/data-files-in-the-script-editor-data-file-schema-errors.png)

Wiki: [Data files in the script editor](Data-Schemas#live-errors-and-the-csv-table-dock)  
Issue: [#278](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/278), [#332](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/332)  
PR: [#320](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/320), [#329](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/329), [#331](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/331), [#333](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/333)

### Editor: CSV Table dock

Editing CSV as text is error-prone. The CSV Table dock edits a CSV as a typed table with paste from spreadsheets and undo/redo, and checks translation CSVs. Data CSVs no longer log "Invalid locale format" on import.

![CSV Table dock: csv table dock.](images/Whats-New/0.1.0/csv-table-dock-csv-table-dock.png)

Wiki: [CSV Table dock](CSV#in-the-editor)  
Issue: [#279](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/279), [#280](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/280), [#281](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/281)  
PR: [#297](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/297), [#321](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/321), [#330](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/330)

### Core: Image files

`ResourceLoader.load()` and `ResourceSaver.save()` handle PNG, JPG, WebP, BMP, TGA, SVG, EXR, HDR, KTX and DDS at runtime, with encoder options when saving.

Wiki: [Image files](Image-Files)  
Issue: [#101](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/101)  
PR: [#115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/115), [#128](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/128)

### Audio: Audio files

WAV, Ogg Vorbis, MP3 and Opus load at runtime through `ResourceLoader`; WAV can be saved.

Wiki: [Audio files](Audio-Files)  
Issue: [#102](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/102), [#103](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/103), [#104](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/104), [#199](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/199)  
PR: [#116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/116), [#117](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/117), [#118](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/118), [#203](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/203)

### Audio: Opus audio

`.opus` files can be imported and loaded at runtime as `AudioStreamOpus`. The feature is also proposed to Godot ([godotengine/godot#117921](https://github.com/godotengine/godot/pull/117921)).

Wiki: [Opus audio](Opus-Audio)  
Issue: [#195](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/195), [#199](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/199)  
PR: [#203](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/203)

### Core: Video files

Ogg Theora (`.ogv`) videos load at runtime, with the same import rule as the other loaders.

Wiki: [Video files](Video-Files)  
Issue: [#105](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/105), [#202](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/202)  
PR: [#119](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/119), [#210](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/210)

### Core: WebM video

Experimental `.webm` support with VP9, alpha, seeking and runtime `load()`. VP8 decoding is a build option, on by default. Also proposed to Godot ([godotengine/godot#119299](https://github.com/godotengine/godot/pull/119299)).

Wiki: [WebM video](WebM-Video)  
Issue: [#196](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/196), [#200](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/200), [#201](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/201)  
PR: [#204](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/204), [#205](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/205)

### Core: Font files

TTF, OTF, WOFF, WOFF2, Type 1 and BMFont fonts load and save at runtime.

Wiki: [Font files](Font-Files)  
Issue: [#96](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/96)  
PR: [#123](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/123)

### Core: Scene formats

glTF, GLB and FBX load as `PackedScene` at runtime; glTF and GLB can be saved.

Wiki: [Scene formats](Scene-Formats)  
Issue: [#95](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/95)  
PR: [#120](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/120)

### Build: PCK packages

Packs could only be written by the exporter. `PCKPackageServer` reads, edits, builds, extracts, mounts and unmounts packs; a pack is a resource edited in the Inspector, built through the export pipeline and unpacked with "Extract Pack".

![The PCK Package dock lists the files of a pack and offers Create Description and Extract Pack.](images/Whats-New/0.1.0/pck-package-dock.png)

Wiki: [PCK packages](PCK-Packages)  
Issue: [#10](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/10), [#65](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/65), [#83](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/83), [#84](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/84), [#85](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/85), [#86](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/86)  
PR: [#63](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/63), [#109](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/109), [#126](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/126), [#156](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/156), [#158](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/158), [#163](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/163), [#190](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/190)

### Build: Streaming assets

Large files do not belong in the pack. Streaming assets ship a project folder next to the export and read it through `streaming://`, as raw files, embedded, as `.app`/`.ipa` bundle resources or as a second pack.

![Streaming assets: ps filesystem streaming assets.](images/Whats-New/0.1.0/streaming-assets-ps-filesystem-streaming-assets.png)

Wiki: [Streaming assets](Streaming-Assets)  
Issue: [#66](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/66), [#88](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/88), [#89](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/89), [#90](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/90), [#91](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/91)  
PR: [#110](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/110), [#125](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/125), [#127](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/127), [#149](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/149), [#150](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/150), [#152](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/152), [#164](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/164), [#165](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/165)

### Data: SQLite

A new module opens SQLite databases in `user://`, `res://` and PCKs through `FileAccess`. It offers queries, prepared statements, transactions and a schema API, a table overview in the Inspector and an editor window for rows. Use `SQLiteDatabase` and `SQLiteStatement`.

![SQLite: sqlite inspector.](images/Whats-New/0.1.0/sqlite-sqlite-inspector.png)

![SQLite: sqlite table editor.](images/Whats-New/0.1.0/sqlite-sqlite-table-editor.png)

Wiki: [SQLite](SQLite)  
Issue: [#229](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/229), [#252](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/252), [#292](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/292), [#293](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/293)  
PR: [#275](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/275), [#304](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/304), [#305](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/305)

### Audio: Text to speech

Speech goes through personas (voice, rate, volume) stored as resources, spoken by `TTSServer`.

Wiki: [Text to speech](Text-to-Speech)  
Issue: [#12](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/12)  
PR: [#56](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/56)

### Audio: Audio mixer

`AudioMixerServer` adds global audio channels with queues and fades, and ducks channels while text to speech is speaking.

![Audio mixer: ps audio mixer.](images/Whats-New/0.1.0/audio-mixer-ps-audio-mixer.png)

Wiki: [Audio mixer](Audio-Mixer)  
Issue: [#13](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/13), [#74](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/74), [#76](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/76)  
PR: [#97](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/97), [#171](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/171)

### Audio: Audio commands

`AudioCommandList` controls the mixer from data: soundboards, ambience and CSV command lists.

Wiki: [Audio commands](Audio-Commands)  
Issue: [#75](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/75)  
PR: [#130](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/130)

### Audio: Subtitles

`Subtitle` resources load from SubRip, WebVTT, TTML/DFXP, SubStation Alpha and SBV. The Inspector shows a table of segments, and `SubtitleServer` emits signals while they play.

![Subtitles: insp subtitle table.](images/Whats-New/0.1.0/subtitles-insp-subtitle-table.png)

![Subtitles: insp webvtt interview.](images/Whats-New/0.1.0/subtitles-insp-webvtt-interview.png)

Wiki: [Subtitles](Subtitles)  
Issue: [#227](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/227), [#233](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/233)  
PR: [#231](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/231), [#234](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/234)

### Audio: Subtitle player

`SubtitlePlayer` is a node that follows an audio, video or animation player and plays the subtitles in sync.

![Subtitle player: insp subtitle player synced.](images/Whats-New/0.1.0/subtitle-player-insp-subtitle-player-synced.png)

Wiki: [Subtitle player](Subtitle-Player)  
Issue: [#260](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/260)  
PR: [#301](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/301), [#327](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/327)

### Settings: Settings servers

Each settings domain is an engine singleton with a settings resource. Values load at startup, save to one file per domain (format and file name set in Project Settings) and apply to the engine. The shared base offers load, save, apply, defaults and reset, a confirmation step, values that need a restart, typed signals per domain and script-defined domains.

Wiki: [Settings servers](Settings-Servers)  
Issue: [#14](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/14), [#15](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/15), [#71](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/71), [#173](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/173), [#184](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/184), [#189](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/189)  
PR: [#72](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/72), [#161](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/161), [#174](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/174), [#178](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/178), [#186](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/186), [#192](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/192)

### Settings: Audio bus settings

Volume, mute and solo per audio bus are stored from the bus layout and shown as a mixer in the Inspector.

![Audio bus settings: insp audio bus list mixer.](images/Whats-New/0.1.0/audio-bus-settings-insp-audio-bus-list-mixer.png)

Wiki: [Audio bus settings](Audio-Bus-Settings)  
Issue: [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16), [#122](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/122), [#185](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/185)  
PR: [#94](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/94), [#157](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/157), [#187](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/187), [#188](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/188)

### Settings: Audio device settings

Output and input device as a settings domain.

Wiki: [Audio device settings](Audio-Device-Settings)  
Issue: [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16)  
PR: [#94](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/94)

### Settings: Language settings

Locale, pseudolocalization and layout direction as a settings domain.

Wiki: [Language settings](Language-Settings)  
Issue: [#17](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/17)  
PR: [#107](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/107)

### Settings: Engine settings

Frame rate limit, time scale, physics rate and low-processor mode as a settings domain.

Wiki: [Engine settings](Engine-Settings)  
Issue: [#26](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/26)  
PR: [#151](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/151), [#153](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/153)

### Settings: Input settings

Sensitivity, inversion, deadzone, vibration and toggle or hold behavior as a settings domain.

Wiki: [Input settings](Input-Settings)  
Issue: [#19](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/19)  
PR: [#124](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/124)

### Settings: Input map settings

Players can rebind keys and buttons with conflict checks, save and reset. `InputActionRebinder` captures and filters a new binding, and built-in and custom actions are separate layers with faster event lookup.

![Input map settings: ps settings input map.](images/Whats-New/0.1.0/input-map-settings-ps-settings-input-map.png)

Wiki: [Input map settings](Input-Map-Settings)  
Issue: [#18](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/18), [#172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/172), [#191](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/191), [#193](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/193)  
PR: [#131](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/131), [#175](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/175), [#179](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/179), [#183](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/183), [#206](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/206)

### Settings: Input icons

An `InputIconTheme` assigns own icons per input, served by `InputIconServer`; they show in the Input Map and in in-game prompts.

![An `InputIconTheme` in the Inspector, grouped by input kind.](images/Whats-New/0.1.0/input-icon-set.png)

Wiki: [Input icons](Input-Icons)  
Issue: [#198](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/198)  
PR: [#209](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/209)

### Settings: Window settings

Window mode, size, screen, V-Sync, content scale and HDR as a settings domain.

![Window settings: ps settings window.](images/Whats-New/0.1.0/window-settings-ps-settings-window.png)

Wiki: [Window settings](Window-Settings)  
Issue: [#20](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/20), [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)  
PR: [#142](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/142), [#286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286), [#287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287), [#288](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/288), [#289](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/289), [#290](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/290), [#291](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/291)

### Settings: Render quality settings

3D scaling, anti-aliasing, LOD, VRS and occlusion culling as a settings domain.

Wiki: [Render quality settings](Render-Quality-Settings)  
Issue: [#21](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/21), [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)  
PR: [#159](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/159), [#286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286), [#287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287), [#288](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/288), [#289](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/289), [#290](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/290), [#291](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/291)

### Settings: Texture and texture streaming settings

Anisotropy, mipmap bias, decal, projector and pixel-art filters, plus texture streaming on or off, VRAM budget and mip levels.

Wiki: [Texture settings](Texture-Settings), [Texture streaming settings](Texture-Streaming-Settings)  
Issue: [#22](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/22), [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)  
PR: [#166](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/166), [#286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286), [#287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287), [#288](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/288), [#289](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/289), [#290](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/290), [#291](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/291)

### Settings: Shadow settings

Shadow atlases, quadrant subdivisions and soft shadow quality as a settings domain.

Wiki: [Shadow settings](Shadow-Settings)  
Issue: [#23](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/23), [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)  
PR: [#168](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/168), [#286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286), [#287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287), [#288](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/288), [#289](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/289), [#290](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/290), [#291](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/291)

### Settings: Render effect settings

Effect quality and switches for glow, SSAO, fog and more, plus brightness, contrast and saturation.

Wiki: [Render effect settings](Render-Effect-Settings)  
Issue: [#24](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/24), [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)  
PR: [#169](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/169), [#286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286), [#287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287), [#288](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/288), [#289](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/289), [#290](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/290), [#291](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/291)

### Settings: Graphics presets

Low, Medium, High, Ultra and Custom presets set values across the graphics domains in one step.

![Graphics presets: ps settings graphics preset.](images/Whats-New/0.1.0/graphics-presets-ps-settings-graphics-preset.png)

Wiki: [Graphics presets](Graphics-Presets)  
Issue: [#25](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/25), [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)  
PR: [#177](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/177), [#286](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/286), [#287](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/287), [#288](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/288), [#289](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/289), [#290](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/290), [#291](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/291)

### Settings: Camera 3D settings

Field of view, aspect mode, clip planes, shake and head bob as a settings domain.

Wiki: [Camera 3D settings](Camera-3D-Settings)  
Issue: [#28](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/28)  
PR: [#167](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/167), [#180](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/180)

### Settings: Accessibility settings

UI scale, color schemes, font size, focus outline and spoken focus as a settings domain.

Wiki: [Accessibility settings](Accessibility-Settings)  
Issue: [#27](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/27)  
PR: [#170](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/170)

### Settings: TTS persona settings

The player's voices, rate, volume and default persona as a settings domain.

Wiki: [TTS persona settings](TTS-Persona-Settings)  
Issue: [#29](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/29)  
PR: [#176](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/176)

### Settings: XR settings

Foveation, render scale, refresh rate, performance levels and hand tracking as a settings domain.

Wiki: [XR settings](XR-Settings)  
Issue: [#30](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/30)  
PR: [#182](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/182)

### 2D: Sprite sheet

Sprite regions were scattered over separate textures. A `SpriteSheet` is one texture with named regions, imported and exported as JSON, CSV, INI or TexturePacker. An editor marks, auto-slices and names regions, and each region opens in Godot's region editor.

![Sprite sheet: sprite sheet dock.](images/Whats-New/0.1.0/sprite-sheet-sprite-sheet-dock.png)

![Sprite sheet: sprite sheet edit region dialog.](images/Whats-New/0.1.0/sprite-sheet-sprite-sheet-edit-region-dialog.png)

Wiki: [Sprite sheet](Sprite-Sheet)  
Issue: [#50](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/50), [#51](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/51), [#211](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/211)  
PR: [#69](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/69), [#112](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/112), [#113](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/113), [#213](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/213)

### 2D: TileSet coordinate axes

The direction of X and Y is chosen for every tile shape, for example Y up, with `swap_x_and_y_axis`, `flip_x` and `flip_y` on `TileSet`.

![TileSet coordinate axes: editor isometric swap axes.](images/Whats-New/0.1.0/tileset-coordinate-axes-editor-isometric-swap-axes.png)

Wiki: [TileSet coordinate axes](TileSet-Coordinate-Axes)  
Issue: [#228](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/228), [#261](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/261)  
PR: [#232](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/232), [#246](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/246), [#294](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/294)

### 2D: Tile map pathfinding

`TileMapPathGraph` builds a pathfinding graph from a `TileMapLayer`, with walls and costs from custom data. A debug overlay shows it in the TileMap editor and at runtime.

![Tile map pathfinding: tilemap path graph overlay.](images/Whats-New/0.1.0/tile-map-pathfinding-tilemap-path-graph-overlay.png)

Wiki: [Tile map pathfinding](Tile-Map-Pathfinding), [Debug overlay](Tile-Map-Path-Graph-Debug)  
Issue: [#262](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/262), [#282](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/282), [#283](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/283)  
PR: [#309](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/309), [#310](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/310), [#326](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/326)

### GUI: World-space progress bars

Health bars above many units are costly as nodes. The guide shows recipes for the stock `ProgressBar`, and `ProgressBarServer` with `ProgressBarStyle` draws hundreds of unit bars in batches.

![World-space progress bars: insp progress bar style.](images/Whats-New/0.1.0/world-space-progress-bars-insp-progress-bar-style.png)

Wiki: [World-space progress bars](World-Space-Progress-Bars)  
Issue: [#263](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/263), [#284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/284), [#285](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/285)  
PR: [#308](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/308)

### Flow graphs: Flow graph resources

A `FlowGraph` resource holds nodes with typed ports, flow and data connections, variables and frames, and validates itself.

![Flow graph resources: insp flow graph.](images/Whats-New/0.1.0/flow-graph-resources-insp-flow-graph.png)

Wiki: [Flow graph resources](Flow-Graphs)  
Issue: [#253](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/253), [#254](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/254), [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)  
PR: [#303](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/303), [#313](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/313)

### Editor: Flow graph editor

A bottom dock edits flow graphs with frames, undo and custom node types.

![Flow graph editor: flow graph dock.](images/Whats-New/0.1.0/flow-graph-editor-flow-graph-dock.png)

Wiki: [Flow graph editor](Flow-Graph-Editor)  
Issue: [#257](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/257)  
PR: [#315](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/315), [#328](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/328)

### Flow graphs: Flow graph playback

`FlowGraphPlayback` and the `FlowGraphPlayer` node walk a graph like a state machine: step, choose, wait, travel and enter subgraphs, with a savable state.

Wiki: [Flow graph playback](Flow-Graph-Playback)  
Issue: [#256](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/256)  
PR: [#314](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/314)

### Flow graphs: Dialogue graphs

Line and choice nodes on top of `FlowGraph` build dialogues with options, conditions and translation.

![Dialogue graphs: flow graph dock shop.](images/Whats-New/0.1.0/dialogue-graphs-flow-graph-dock-shop.png)

Wiki: [Dialogue graphs](Dialogue-Graphs)  
Issue: [#259](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/259)  
PR: [#317](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/317)

### Flow graphs: Flow graph formats

Flow graphs import and export Mermaid (`.mmd`) and save as JSON, YAML or TOML.

Wiki: [Flow graph formats](Flow-Graph-Formats)  
Issue: [#258](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/258)  
PR: [#318](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/318)

### Editor: Flow graph debugger

The active node of a running game is highlighted in the flow graph dock.

![Flow graph debugger: running.](images/Whats-New/0.1.0/flow-graph-debugger-running.png)

Wiki: [Flow graph debugger](Flow-Graph-Debugger)  
Issue: [#276](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/276)  
PR: [#316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/316)

### Core: Children of a type

C# gets typed `GetChildren<T>()` and `FindChildren<T>()` on `Node`.

Wiki: [Children of a type](Children-of-a-Type)  
Issue: [#239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/239)  
PR: [#240](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/240)

### Core: Viewport registry

`ViewportServer` lists every `Viewport` and `Window` and finds them by `RID` or window ID. The graphics settings servers can apply to all viewports.

Wiki: [Viewport registry](Viewport-Registry)  
Issue: [#242](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/242), [#251](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/251)  
PR: [#269](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/269), [#271](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/271), [#307](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/307)

### Core: Screenshots

`ScreenshotServer` saves screenshots of viewports and screens, with a project-wide folder and name pattern.

![Screenshots: ps display screenshots.](images/Whats-New/0.1.0/screenshots-ps-display-screenshots.png)

Wiki: [Screenshots](Screenshots)  
Issue: [#237](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/237)  
PR: [#238](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/238), [#248](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/248), [#250](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/250)

### Networking: HTTP requests

`HTTPRequestTarget` and `HTTPResponse` describe requests as resources with placeholders and typed responses.

Wiki: [HTTP requests](HTTP-Requests)  
Issue: [#100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/100)  
PR: [#114](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/114)

### Core: Seeds

`SeedServer` holds a global seed and named random streams that are saved and restored.

Wiki: [Seeds](Seeds)  
Issue: [#11](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/11)  
PR: [#45](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/45)

### Core: Process memory

The memory usage of the process is available on all platforms.

Wiki: [Process memory](Process-Memory)  
Issue: [#77](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/77)  
PR: [#82](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/82)

### Core: Performance recorder

`PerformanceRecorder` writes per-frame metrics to a ring buffer and CSV, with summary statistics, hitches and budget checks. .NET runtime metrics (GC, allocations, thread pool) are included.

![Performance recorder: ps debug performance recording.](images/Whats-New/0.1.0/performance-recorder-ps-debug-performance-recording.png)

Wiki: [Performance recorder](Performance-Recorder)  
Issue: [#31](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/31), [#78](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/78), [#79](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/79), [#80](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/80)  
PR: [#111](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/111), [#160](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/160), [#181](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/181)

### Editor: Folder colors

"Set Folder Color..." gets a color picker and recent colors.

![Folder colors: folder colors menu.](images/Whats-New/0.1.0/folder-colors-folder-colors-menu.png)

![Folder colors: folder colors dock.](images/Whats-New/0.1.0/folder-colors-folder-colors-dock.png)

Wiki: [Folder colors](Folder-Colors)  
Issue: [#272](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/272)  
PR: [#298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/298)

### And more!

Smaller changes and the build and release setup:

- Editor: Editor icons for the fork's classes ([#306](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/306)).
- Core: API review: descriptive names, enums and typed options instead of strings and dictionaries ([#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)).
- GUI: Popups open at their requested size and centered again, instead of full screen height ([#264](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/264)).
- Build: Own Truely version number in the engine, the editor (About, title bar, project manager), the startup line and release names ([#265](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/265)).
- Build: [BUILDING.md](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/BUILDING.md) explains how to build the editor and export templates (standard and .NET) on Windows, Linux and macOS ([#266](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/266), [#267](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/267)).
- Build: GLOSSARY.md lists terms and a file index by feature ([#266](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/266), [#267](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/267)).
- Build: Release workflow builds editors and export templates for Windows, Linux, macOS and the Web, with checks such as no foreign-platform executables, from the release branch `truely-godot-engine-releases` ([#217](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/217), [#244](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/244), [#273](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/273)).
- Build: Late platforms can be added to an existing release ([#334](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/334)).
- Build: CI and build fixes: godot-cpp path length, class reference check, SCU test folders, Web/MinGW/sanitizer fixes ([#38](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/38), [#46](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/46), [#48](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/48), [#207](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/207), [#214](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/214), [#223](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/223)).

## Upgrade notes

Compared with the pre-release `3bd081f` (earlier builds of the branch):

- **Video settings renamed** ([#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)): `VideoWindowSettings` → `WindowSettings`, `VideoQualitySettings` → `RenderQualitySettings`, `VideoEffectSettings` → `RenderEffectSettings`, `VideoShadowSettings` → `ShadowSettings`, `VideoTextureSettings` → `TextureSettings`, `VideoTextureStreamingSettings` → `TextureStreamingSettings`, `VideoPreset` → `GraphicsPreset`, each with its `…SettingsServer`.
- Settings files saved under the old names (`video_window`, `video_quality`, …) are still read.
- **INI, CSV, XML, TOML and YAML are resources** ([#268](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/268)): they now extend `TextDataFormat` (a `Resource`) instead of `RefCounted`.
- `get_data()` is replaced by the `data` property; text is written with the instance method `encode_to_text()` (the static `stringify()` stays).
- `SerializerOptions.ini_plain_values` (bool) → `ini_value_style` (`IniValueStyle` enum).
- Project setting `filesystem/resources/text_formats/ini_plain_values` → `ini_value_style` (the old bool is still read).

New since the pre-release, renamed before this release (only relevant for builds from the branch):

- `TileSet.coordinate_axes` → `swap_x_and_y_axis`, `flip_x`, `flip_y` ([#261](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/261))
- `SQLiteDatabase.get_path()` → `get_database_path()` ([#292](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/292))
- `FlowPort.type` accessors → `get_port_type()`/`set_port_type()`, `FlowVariable.type` → `get_variable_type()`/`set_variable_type()` ([#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255))

## Measurements

No measurements were taken for this release.

## Changelog

**125 issues** were closed with **180 pull requests** for this release.

Full list of changes: [`3bd081f...truely-v0.1.0-godot4.8-beta5`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/compare/3bd081f...truely-v0.1.0-godot4.8-beta5)

## Downloads

Files are on the [Releases page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases); the file names are explained in [Releases](Releases).

## Bug reports

Report problems on the [issues page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues).

[Version 0.2.0](Whats-New-0.2.0) →
