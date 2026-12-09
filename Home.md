# truely-godot-engine

**truely-godot-engine** is a fork of [Godot Engine](https://github.com/godotengine/godot) with additional native features for resources, paths, packs, servers and player settings.
Every feature works from **GDScript**, **C#** and **GDExtension (C++)**, and is designed for all platforms including the **Web** export.
The wiki has three parts:

1. **[Guide: How To Develop Godot](#guide-how-to-develop-godot)**: build the engine and change it yourself, step by step.
2. **[Guide: New Features](#guide-new-features)**: what this fork adds, one guide per topic.
3. **[ClassRef (Class Reference)](#classref-class-reference)**: the new and changed classes and their API.

<!-- toc -->
**Contents**

1\. [Guide: How To Develop Godot](#guide-how-to-develop-godot)<br>
&emsp;1.1\. [Getting the engine](#getting-the-engine)<br>
&emsp;1.2\. [Change the engine](#change-the-engine)<br>
&emsp;1.3\. [Contributing](#contributing)<br>
2\. [Guide: New Features](#guide-new-features)<br>
&emsp;2.1\. [Text serialization](#text-serialization)<br>
&emsp;2.2\. [Resource loading and saving](#resource-loading-and-saving)<br>
&emsp;2.3\. [ResourceLoader/Saver support](#resourceloadersaver-support)<br>
&emsp;2.4\. [File I/O](#file-io)<br>
&emsp;2.5\. [Databases](#databases)<br>
&emsp;2.6\. [Packs and streaming](#packs-and-streaming)<br>
&emsp;2.7\. [Settings](#settings)<br>
&emsp;2.8\. [Localization](#localization)<br>
&emsp;2.9\. [Audio](#audio)<br>
&emsp;2.10\. [2D](#2d)<br>
&emsp;2.11\. [Flow graphs](#flow-graphs)<br>
&emsp;2.12\. [Scene](#scene)<br>
&emsp;2.13\. [Display](#display)<br>
&emsp;2.14\. [Networking](#networking)<br>
&emsp;2.15\. [Random](#random)<br>
&emsp;2.16\. [Performance](#performance)<br>
&emsp;2.17\. [Editor](#editor)<br>
&emsp;2.18\. [Scripting and UI](#scripting-and-ui)<br>
3\. [ClassRef (Class Reference)](#classref-class-reference)
<!-- /toc -->

## Guide: How To Develop Godot

Build the engine, change it, and contribute. The how-tos go step by step with real code of this fork: where the files go, how they are named, what to watch out for, and whether the same works from GDScript, C# and GDExtension.

### Getting the engine

| Topic | Guide | Status |
|---|---|---|
| Build the editor and export templates yourself (Windows, Linux, macOS; standard and .NET; Web and Android templates) | [Building](Building), also as [`BUILDING.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/BUILDING.md) in the repository | done |
| Download a release; release names and the Truely version number | [Releases](Releases) | done |
| Terms used in this engine and its docs | [`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md) | done |

### Change the engine

New here? [Go fork yourself](Go-Fork-Yourself), [build locally](How-To-Build-Locally), then follow [Develop a feature from A to Z](How-To-Develop-A-Feature): it links every other how-to in the order you need them.

| Area | How-to | Covers |
|---|---|---|
| Start here | [Go Fork Yourself!](Go-Fork-Yourself) | your own fork of Godot (or a copy if you already have one), pull updates from upstream |
|  | [Build locally](How-To-Build-Locally) | editor with C#, glue and packages, export templates, test it |
|  | [Develop a feature from A to Z](How-To-Develop-A-Feature) | issue → branch → code → tests → docs → merge |
| Classes and code | [Choose a class kind](How-To-Nodes-And-Resources) | Node, Resource, RefCounted, Object or internal data; steps every class needs |
|  | [Add a Resource](How-To-Add-A-Resource) | data you edit, save and share: properties, hints, `changed`, collections |
|  | [Add a Node](How-To-Add-A-Node) | a thin link to the scene: notifications, NodePaths, signals, warnings |
|  | [Add a RefCounted](How-To-Add-A-RefCounted) | playback state, typed results, handles; data model under the hood |
|  | [Understand Variant](How-To-Understand-Variant) | the value type of the engine, its types, and how to extend it |
|  | [Add a server (singleton)](How-To-Add-A-Server) | shared state, registration, RIDs, threads, C# types |
|  | [Add a module](How-To-Add-A-Module) | `modules/<name>/`, config.py, init levels, optional builds |
|  | [Add a file format (loader and saver)](How-To-Add-A-File-Format) | ResourceFormatLoader/Saver, text format registry |
|  | [Add a GUI Control](How-To-Add-A-GUI-Control) | drawing, theme items, input, accessibility |
|  | [Change or deprecate an API](How-To-Change-And-Deprecate-API) | rename without breaking games, compat, C# glue |
| Editor | [Add a dock](How-To-Add-A-Dock) | `EditorDock`, its plugin, undo/redo, files that move |
|  | [Add a main screen tab](How-To-Add-A-Main-Screen-Tab) | next to 2D, 3D, Script and Game |
|  | [Change the Inspector of a Resource](How-To-Customize-The-Inspector) | hints, previews, own property fields |
|  | [Add an importer or a context menu entry](How-To-Add-An-Importer-And-Context-Menu) | import options, `.import` files, FileSystem menu |
|  | [Add icons and theme items](How-To-Add-Icons-And-Theme) | editor icons, light/dark colors, theme items |
| Settings | [Add a Project Setting](How-To-Add-Project-Settings) | bool, int, float, String and enum (drop-down) |
|  | [Add an Editor Setting or shortcut](How-To-Add-Editor-Settings) | `EDITOR_DEF`, shortcuts, per-project editor state |
| Check, document, ship | [Test and check before a merge](How-To-Test-And-Check) | unit tests, doctool, pre-commit, C# glue, test project, playtest |
|  | [Update the documentation](How-To-Update-Documentation) | class reference XML, wiki pages, embeds, GLOSSARY |
|  | [Sync with Godot](How-To-Sync-With-Godot) | upstream, merge chain, conflicts, `// Fork:` markers |
|  | [Create a release](How-To-Create-A-Release) | releases branch, full CI, scripts, release notes |

### Contributing

- Rules: [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), architecture: [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md), CI rules: [`truely/PIPELINE-CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/PIPELINE-CONVENTIONS.md), workflow per issue: [`truely/FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md), order of work: [tracker #32](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/32).
- [Issue-Symbols](Issue-Symbols): what TRACKER ⏱️, FEATURE 📦, CONCEPT 💡, CODE 💻, BUGFIX 🔨, ERROR ❌ and the other issue title prefixes mean.
- [Design-Decisions](Design-Decisions): results of the concept issues.
- [Template-Guide](Template-Guide) and [Template-Class-Reference](Template-Class-Reference): copy for a new page.
- Feature checks in GDScript and C#: [godot-custom-build-project](https://github.com/TruelyMostWanted/godot-custom-build-project).

## Guide: New Features

One guide per topic: what the feature is for, how it works, and tasks with code in GDScript, C# and C++.

### Text serialization

Plain `.ini`, `.csv`, `.xml`, `.toml`, `.yaml` and `.json` files load as resources, open in the script editor with highlighting and live errors, and show their data in the Inspector; your own resources save in any of these formats.

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Overview: data files as resources, comparison of the formats, one `serialize()` call for every format, options | [Text Serialization](Text-Serialization) | [`TextDataFile`](Class-TextDataFile), [`ResourceTextSerializer`](Class-ResourceTextSerializer), [`SerializerOptions`](Class-SerializerOptions) | done |
| Choose which properties become columns or keys (`p:`, `c:`, `t:`), nested resources as objects, flattened columns or paths | [Property Filter](Property-Filter) | [`SerializerOptions`](Class-SerializerOptions), [`DataTable`](Class-DataTable) | done |
| JSON files and plain data; live errors in the editor | [JSON](JSON) | [`JSON`](Class-JSON) | done |
| INI files with the `ConfigFile` API; plain or Godot value style | [INI](INI) | [`INI`](Class-INI) | done |
| CSV tables: typed rows, data and translation CSVs, large files read row by row | [CSV](CSV) | [`CSV`](Class-CSV), [`CSVReader`](Class-CSVReader) | done |
| Record readers and writers: read and write big text tables one record at a time, one reader and writer per format | [Record Readers And Writers](Record-Readers-And-Writers) | [`RecordReader`](Class-RecordReader), [`RecordWriter`](Class-RecordWriter) | done |
| File I/O: layers from file access to entry points, which load and save call to use | [Files, Formats And Loading](Files-Formats-And-Loading) | [`DataTable`](Class-DataTable), [`DataTableReader`](Class-DataTableReader) | done |
| XML documents and element trees | [XML](XML) | [`XML`](Class-XML), [`XMLElement`](Class-XMLElement), [`XMLWriter`](Class-XMLWriter) | done |
| TOML files and tables | [TOML](TOML) | [`TOML`](Class-TOML) | done |
| YAML files, paths and several documents | [YAML](YAML) | [`YAML`](Class-YAML) | done |
| Data File Inspector: select a data file and see a compact view of its data, schema issues and a preview, even for big files | [Data File Inspector](Data-File-Inspector) | – | done |
| Data docks: Data Table (CSV, JSON, YAML, TOML, XML, INI, translation CSVs, catalogs and SQLite databases as tables, with a side bar, search, typed cells, a schema and a history per file) and Data Tree (containers of a document as tables) | [Data Docks](Data-Docks) | [`SQLiteDatabase`](Class-SQLiteDatabase) | done |
| INI dock: edit an INI file as a table of sections and typed keys, in sync with the text editor | [INI Dock](INI-Dock) | – | done |
| Schemas for data files: fields, ranges, enums, patterns; live schema errors in the editor and the CSV Table dock | [Data Schemas](Data-Schemas) | [`DataTableSchema`](Class-DataTableSchema), [`DataTableColumn`](Class-DataTableColumn), [`DataTableValidation`](Class-DataTableValidation), [`DataTableValidationOptions`](Class-DataTableValidationOptions) | done |
| Binary table format: `.gdtable` files with rows, columns or raw layout; read row by row with a reader | [Binary Table Format](Binary-Table-Format) | [`DataTable`](Class-DataTable), [`DataTableReader`](Class-DataTableReader), [`SerializerOptions`](Class-SerializerOptions) | done |
| Data tables: typed rows and columns with absent cells, signals, find, sort, validate, records and CSV, custom storage | [Data Tables](Data-Tables) | [`DataTable`](Class-DataTable), [`DataOperation`](Class-DataOperation) | done |
| Large data tables: a CSV, JSON or binary table too big for memory opens one page at a time; sort, filter, edit and save the whole file | [Large Data Tables](Large-Data-Tables) | [`DataTableView`](Class-DataTableView), [`DataTableContainer`](Class-DataTableContainer) | done |
| Rows into your own classes: load table files straight into GDScript, C# and C++ classes (`DataTableRows<T>` in C#) | [Load Rows Into Your Own Classes](Load-Rows-Into-Your-Own-Classes) | [`DataTable`](Class-DataTable) | done |
| Array capacity: reserve memory up front, read the capacity and trim it, for `Array`, typed arrays and packed arrays | [Array Capacity](Array-Capacity) | [`Array`](https://docs.godotengine.org/en/latest/classes/class_array.html), [`PackedByteArray`](https://docs.godotengine.org/en/latest/classes/class_packedbytearray.html) | done |
| Packed array views: read a packed array from C# without a copy, through `Variant.AsPackedArray<T>()` | [Packed Array Views](Packed-Array-Views) | [`DataTable`](Class-DataTable) | done |
| Data grid: show a data table as a fast table control with sorting, selection, cell editing and own editors | [Data Grid](Data-Table-Grid) | [`DataTableGrid`](Class-DataTableGrid) | done |
| Data edit: a text control that checks JSON, CSV, INI, XML, YAML and TOML while typing, with error marks and colors | [Data Edit](Data-Edit) | [`DataEdit`](Class-DataEdit) | done |
| Markdown files: read sections, check links and headings, show as BBCode, edit in the script editor and the Data Tree dock | [Markdown Files](Markdown-Files) | [`Markdown`](Class-Markdown), [`MarkdownSection`](Class-MarkdownSection), [`MarkdownEdit`](Class-MarkdownEdit) | done |
| Keep comments in YAML: edits in the Data Tree dock and its tables change only the edited line; other edits show a notice and undo restores the text | [Keep Comments in YAML](Keep-Comments-YAML) | [`YAML`](Class-YAML) | done |
| Tree model of text data formats: JSON, YAML, TOML, INI, XML as one tree of nodes with a round trip | [Data Formats Tree Model](Data-Formats-Tree-Model) | – | done |

### Resource loading and saving

| Feature | Guide | Classes | Status |
|---|---|---|---|
| No limit of 64 resource format loaders and savers | [Resource Format Limits](Resource-Format-Limits) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Fast loader lookup through an index by extension | [Loader Index](Loader-Index) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceFormatLoader`](Class-ResourceFormatLoader) | done |
| Register a file format with one call | [Simple Resource Formats](Simple-Resource-Formats) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Load and save results with error code and message; C# `TryLoad<T>` | [Load Results](Load-Results) | [`ResourceLoadResult`](Class-ResourceLoadResult), [`ResourceSaveResult`](Class-ResourceSaveResult), [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Save a resource on a thread: the file is written and replaced off the frame, with progress and a result; `ResourceSaver.save_threaded_request()` | [Threaded Saving](Threaded-Saving) | [`SaveRequest`](Class-SaveRequest), [`ResourceSaver`](Class-ResourceSaver) | done |
| Load requests: one progress for resources, manifests, preloads, scenes and spawns in slices, custom steps; observers for bars, labels and corner indicators; boot, level change, streaming and Web examples | [Load Requests](Load-Requests) | [`LoadRequest`](Class-LoadRequest), [`LoadRequestObserver`](Class-LoadRequestObserver) | done |
| Resource paths and cache modes: which instance `load()` returns, `take_over_path()`, saver flags; loader and saver virtuals | [Resource Paths](Resource-Paths) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver), [`ResourceFormatLoader`](Class-ResourceFormatLoader), [`ResourceFormatSaver`](Class-ResourceFormatSaver) | done |
| Resource database and preload lists | [Resource Database](Resource-Database) | [`ResourceDatabase`](Class-ResourceDatabase), [`Preloads`](Class-Preloads) | done |

### ResourceLoader/Saver support

File formats that `ResourceLoader.load()` and `ResourceSaver.save()` handle at runtime, outside the editor's import.

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Load and save image files at runtime; encoder options | [Image Files](Image-Files) | [`ImageSaveOptions`](Class-ImageSaveOptions), [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Load WAV, Ogg Vorbis, MP3 and Opus files at runtime; save WAV | [Audio Files](Audio-Files) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver), [`AudioStreamWAV`](Class-AudioStreamWAV), [`AudioStreamOggVorbis`](Class-AudioStreamOggVorbis), [`AudioStreamMP3`](Class-AudioStreamMP3), [`AudioStreamOpus`](Class-AudioStreamOpus) | done |
| Load Ogg Theora (`.ogv`) and WebM (`.webm`) videos at runtime | [Video Files](Video-Files) | [`ResourceLoader`](Class-ResourceLoader), [`VideoStreamWebm`](Class-VideoStreamWebm) | done |
| Opus audio (`.opus`): import, `load()` at runtime ([godotengine/godot#117921](https://github.com/godotengine/godot/pull/117921)) | [Opus Audio](Opus-Audio) | [`ResourceLoader`](Class-ResourceLoader), [`AudioStreamOpus`](Class-AudioStreamOpus), [`AudioStreamPlaybackOpus`](Class-AudioStreamPlaybackOpus), [`ResourceImporterOpus`](Class-ResourceImporterOpus) | done |
| WebM video (`.webm`): VP9 and VP8, alpha, seeking, `load()` at runtime; experimental ([godotengine/godot#119299](https://github.com/godotengine/godot/pull/119299)) | [WebM Video](WebM-Video) | [`ResourceLoader`](Class-ResourceLoader), [`VideoStreamWebm`](Class-VideoStreamWebm) | done |
| Load glTF, GLB and FBX scenes at runtime; save glTF and GLB | [Scene Formats](Scene-Formats) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Load fonts (TTF, OTF, WOFF, WOFF2, Type 1, BMFont) at runtime; save font files; system fonts by name or `sysfont://` path; shader files | [Font Files](Font-Files) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver), [`FontFile`](Class-FontFile), [`SystemFont`](Class-SystemFont) | done |

### File I/O

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Path prefixes (`exec://`, `appdata://`, own prefixes) and safe path resolution | [Path Prefixes](Path-Prefixes) | [`PathPrefixServer`](Class-PathPrefixServer), [`PathPrefix`](Class-PathPrefix), [`PathInfo`](Class-PathInfo) | done |
| List and filter cached resource paths | [Cached Resource Paths](Cached-Resource-Paths) | [`ResourceLoader`](Class-ResourceLoader) | done |
| File manifests: load the files of folders and lists, watch folders | [File Manifests](File-Manifests) | [`FilesManifest`](Class-FilesManifest), [`FilesManifestServer`](Class-FilesManifestServer), [`FilesManifestValidation`](Class-FilesManifestValidation), [`ResourceLoader`](Class-ResourceLoader) | done |
| Recursive file and folder listing | [Recursive Directory Listing](Recursive-Directory-Listing) | [`DirAccess`](Class-DirAccess) | done |
| Process memory usage on all platforms | [Process Memory](Process-Memory) | [`OS`](Class-OS) | done |

### Databases

| Feature | Guide | Classes | Status |
|---|---|---|---|
| SQLite databases in `user://`, `res://` and PCKs: queries, prepared statements, transactions, schema API, table overview in the Inspector, editing in the Database dock | [SQLite](SQLite) | [`SQLiteDatabase`](Class-SQLiteDatabase), [`SQLiteStatement`](Class-SQLiteStatement), [`SQLiteColumn`](Class-SQLiteColumn) | done |

### Packs and streaming

| Feature | Guide | Classes | Status |
|---|---|---|---|
| PCK packages: read, edit, build, extract, mount and unmount; packs as resources and `.tres` descriptions | [PCK Packages](PCK-Packages) | [`PCKPackageServer`](Class-PCKPackageServer), [`PCKPackage`](Class-PCKPackage), [`PCKPackageEntry`](Class-PCKPackageEntry), [`PCKBuildPlan`](Class-PCKBuildPlan), [`PCKExtractResult`](Class-PCKExtractResult), [`PCKPackageExporter`](Class-PCKPackageExporter) | done (exported-build check open) |
| Ship streaming assets with an export and read them at runtime with `streaming://` | [Streaming Assets](Streaming-Assets) | [`StreamingAssetsServer`](Class-StreamingAssetsServer), [`StreamingAssetsExportPlugin`](Class-StreamingAssetsExportPlugin), [`StreamingAssetsPackBuilder`](Class-StreamingAssetsPackBuilder) | done |

### Settings

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Settings servers: load, save, apply, defaults, startup, file per domain, signals | [Settings Servers](Settings-Servers) | [`SettingsServer`](Class-SettingsServer), [`RecordSettingsServer`](Class-RecordSettingsServer), [`SettingsServerManager`](Class-SettingsServerManager) | done |
| Audio bus settings: volume, mute, solo | [Audio Bus Settings](Audio-Bus-Settings) | [`AudioBusSettingsServer`](Class-AudioBusSettingsServer), [`AudioBusSettings`](Class-AudioBusSettings), [`AudioBusSetting`](Class-AudioBusSetting) | done |
| Audio device settings: output and input device | [Audio Device Settings](Audio-Device-Settings) | [`AudioDeviceSettingsServer`](Class-AudioDeviceSettingsServer), [`AudioDeviceSettings`](Class-AudioDeviceSettings) | done |
| Audio device picker: output or input device in a menu | [Audio Device Option Button](Audio-Device-Option-Button) | [`AudioDeviceOptionButton`](Class-AudioDeviceOptionButton) | done |
| Device pickers: input device, screen, resolution, GPU, window, input action and voice in a menu | [Device Option Buttons](Device-Option-Buttons) | [`InputDeviceOptionButton`](Class-InputDeviceOptionButton), [`ScreenOptionButton`](Class-ScreenOptionButton), [`ResolutionOptionButton`](Class-ResolutionOptionButton), [`GPUOptionButton`](Class-GPUOptionButton), [`WindowOptionButton`](Class-WindowOptionButton), [`InputActionOptionButton`](Class-InputActionOptionButton), [`TTSVoiceOptionButton`](Class-TTSVoiceOptionButton) | done |
| Language settings: locale, pseudolocalization, layout direction | [Language Settings](Language-Settings) | [`LanguageSettingsServer`](Class-LanguageSettingsServer), [`LanguageSettings`](Class-LanguageSettings) | done |
| Locale option button: a ready-made language menu that lists the project's locales by their own names | [Locale Option Button](Locale-Option-Button) | [`LocaleOptionButton`](Class-LocaleOptionButton) | done |
| Input settings: sensitivity, inversion, deadzone, vibration, toggle or hold | [Input Settings](Input-Settings) | [`InputSettingsServer`](Class-InputSettingsServer), [`InputSettings`](Class-InputSettings) | done |
| Input map settings: rebind keys, mouse and gamepad buttons, conflicts, rebind button | [Input Map Settings](Input-Map-Settings) | [`InputMapSettingsServer`](Class-InputMapSettingsServer), [`InputActionRebinder`](Class-InputActionRebinder), [`InputActions`](Class-InputActions), [`InputAction`](Class-InputAction), [`InputMap`](Class-InputMap) | done |
| Input icons: own icon per key, mouse button, gamepad button and stick direction; editor Input Map and in-game prompts | [Input Icons](Input-Icons) | [`InputIconTheme`](Class-InputIconTheme), [`InputIconServer`](Class-InputIconServer) | done |
| Window settings: mode, size, screen, V-Sync, content scale, HDR | [Window Settings](Window-Settings) | [`WindowSettingsServer`](Class-WindowSettingsServer), [`WindowSettings`](Class-WindowSettings) | done |
| Render quality settings: 3D scaling, anti-aliasing, LOD, VRS, occlusion culling | [Render Quality Settings](Render-Quality-Settings) | [`RenderQualitySettingsServer`](Class-RenderQualitySettingsServer), [`RenderQualitySettings`](Class-RenderQualitySettings) | done |
| Texture settings: anisotropy, mipmap bias, decal and projector filters, pixel-art filter | [Texture Settings](Texture-Settings) | [`TextureSettingsServer`](Class-TextureSettingsServer), [`TextureSettings`](Class-TextureSettings) | done |
| Texture streaming settings: on or off, VRAM budget, mip levels | [Texture Streaming Settings](Texture-Streaming-Settings) | [`TextureStreamingSettingsServer`](Class-TextureStreamingSettingsServer), [`TextureStreamingSettings`](Class-TextureStreamingSettings) | done |
| Shadow settings: shadow atlases, quadrant subdivisions, soft shadow quality | [Shadow Settings](Shadow-Settings) | [`ShadowSettingsServer`](Class-ShadowSettingsServer), [`ShadowSettings`](Class-ShadowSettings) | done |
| Render effect settings: effect quality, player switches for glow, SSAO, fog; brightness, contrast, saturation | [Render Effect Settings](Render-Effect-Settings) | [`RenderEffectSettingsServer`](Class-RenderEffectSettingsServer), [`RenderEffectSettings`](Class-RenderEffectSettings) | done |
| Graphics presets: Low, Medium, High, Ultra and Custom over the four graphics domains | [Graphics Presets](Graphics-Presets) | [`GraphicsPresetSettingsServer`](Class-GraphicsPresetSettingsServer), [`GraphicsPreset`](Class-GraphicsPreset), [`GraphicsPresetSettings`](Class-GraphicsPresetSettings) | done |
| Camera 3D settings: field of view, aspect mode, clip planes, shake and head bob | [Camera 3D Settings](Camera-3D-Settings) | [`Camera3DSettingsServer`](Class-Camera3DSettingsServer), [`Camera3DSettings`](Class-Camera3DSettings) | done |
| Accessibility settings: UI scale, color schemes, font size, focus outline, spoken focus | [Accessibility Settings](Accessibility-Settings) | [`AccessibilitySettingsServer`](Class-AccessibilitySettingsServer), [`AccessibilitySettings`](Class-AccessibilitySettings), [`AccessibilityColorScheme`](Class-AccessibilityColorScheme) | done |
| Engine settings: frame rate limit, time scale, physics rate, audio speed, low-processor mode | [Engine Settings](Engine-Settings) | [`EngineSettingsServer`](Class-EngineSettingsServer), [`EngineSettings`](Class-EngineSettings) | done |
| Text-to-speech persona settings: the player's voices, rate, volume and default persona | [TTS Persona Settings](TTS-Persona-Settings) | [`TTSPersonaSettingsServer`](Class-TTSPersonaSettingsServer), [`TTSPersonaSettings`](Class-TTSPersonaSettings), [`TTSPersonaSetting`](Class-TTSPersonaSetting) | done |
| XR settings: foveation, render scale, refresh rate, performance levels, hand tracking | [XR Settings](XR-Settings) | [`XRSettingsServer`](Class-XRSettingsServer), [`XRSettings`](Class-XRSettings) | done |
| Further settings domains | – | – | planned |

### Localization

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Overview: catalogs, text localization and text insertion, how they fit, migration from `TranslationServer`, CSV and `.translation` files | [Localization](Localization) | – | done |
| Localization catalogs: one table per key and locale for texts and localized files, CSV, JSON, YAML, TOML, INI, XML and a lazy binary `.lcat` | [Localization Catalogs](Localization-Catalogs) | [`LocalizationCatalog`](Class-LocalizationCatalog), [`TextLocalizationCatalog`](Class-TextLocalizationCatalog), [`ResourceLocalizationCatalog`](Class-ResourceLocalizationCatalog) | done |
| Localization editor: edit catalogs as a table in the CSV Table dock, missing keys in the Inspector, validation, translator notes, POT/PO export | [Localization Editor](Localization-Editor) | [`LocalizationCatalog`](Class-LocalizationCatalog), [`TextLocalizationCatalog`](Class-TextLocalizationCatalog) | done |
| Text localization: texts of the current locale with fallback, contexts, plurals and placeholders; mod and DLC catalogs by priority; `tr()` keeps working | [Text Localization](Text-Localization) | [`TextLocalizationServer`](Class-TextLocalizationServer), [`LocalizationServer`](Class-LocalizationServer) | done |
| Locale channels: one locale per part of the game (interface, audio, subtitles, your own) next to the general locale, chosen by the player | [Locale Channels](Locale-Channels) | [`TranslationServer`](Class-TranslationServer), [`LanguageSettings`](Class-LanguageSettings) | done |
| Localized text: a resource that binds a translated text with plurals and `{values}` to a Label, Button or tooltip and keeps it up to date | [Localized Text](Localized-Text) | [`LocalizedText`](Class-LocalizedText), [`TextInsertionServer`](Class-TextInsertionServer) | done |
| Text insertion: fill `{name}` placeholders from arguments, providers, values and resources, with modifiers and change signals | [Text Insertion](Text-Insertion) | [`TextInsertionServer`](Class-TextInsertionServer), [`TextInsertionValues`](Class-TextInsertionValues), [`TextInsertionTemplate`](Class-TextInsertionTemplate) | done |

### Audio

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Audio mixer: global channels with queues, fades and ducking while speaking | [Audio Mixer](Audio-Mixer) | [`AudioMixerServer`](Class-AudioMixerServer), [`AudioMixerChannel`](Class-AudioMixerChannel), [`AudioMixerLayout`](Class-AudioMixerLayout) | done |
| Audio commands: data-driven control of the audio mixer (soundboards, ambience groups, CSV) | [Audio Commands](Audio-Commands) | [`AudioCommand`](Class-AudioCommand), [`AudioCommands`](Class-AudioCommands), [`AudioMixerServer`](Class-AudioMixerServer) | done |
| Audio player fades and playlists: fade in and out, crossfade, track signals, a typed playlist list with time helpers | [Audio Player Fades And Playlists](Audio-Player-Fades-And-Playlists) | [`AudioStreamPlayer`](Class-AudioStreamPlayer), [`AudioStreamPlayer2D`](Class-AudioStreamPlayer2D), [`AudioStreamPlayer3D`](Class-AudioStreamPlayer3D), [`AudioStreamPlaylist`](Class-AudioStreamPlaylist), [`AudioStreamPlaybackPlaylist`](Class-AudioStreamPlaybackPlaylist) | done |
| Audio track information: title, artist, album, cover and format of every audio stream, from MP3, WAV, Ogg and Opus tags | [Audio Track Information](Audio-Track-Information) | [`AudioStream`](Class-AudioStream) | done |
| Audio waveform: draw the waveform of a stream or a player, playhead, click to seek, peaks for scripts, waveform textures | [Audio Waveform](Audio-Waveform) | [`AudioWaveform`](Class-AudioWaveform), [`AudioWaveformData`](Class-AudioWaveformData), [`AudioWaveformTexture`](Class-AudioWaveformTexture) | done |
| Text to speech with personas; music ducking | [Text to Speech](Text-to-Speech) | [`TTSServer`](Class-TTSServer), [`TTSPersona`](Class-TTSPersona) | done (manual speech test open) |
| Subtitles and closed captions: SubRip, WebVTT, TTML, ASS and SBV files, a Subtitle resource and a server with signals | [Subtitles](Subtitles) | [`Subtitle`](Class-Subtitle), [`SubtitleSegment`](Class-SubtitleSegment), [`SubtitleServer`](Class-SubtitleServer), [`SubtitleValidation`](Class-SubtitleValidation) | done |
| Subtitle player: subtitle paths on streams and players, an Add SubtitlePlayer button, and a node that follows an audio, video or animation player and emits the current subtitle segment | [Subtitle Player](Subtitle-Player) | [`SubtitlePlayer`](Class-SubtitlePlayer), [`SubtitlePlayback`](Class-SubtitlePlayback), [`AudioStreamPlayer`](Class-AudioStreamPlayer), [`VideoStreamPlayer`](Class-VideoStreamPlayer) | done |
| Subtitle display: one node that shows the lines of a subtitle player with speaker colors from the dialogue speakers and the accessibility settings | [Subtitle Display](Subtitle-Display) | [`SubtitleLabel`](Class-SubtitleLabel) | done |
| Dialogue speakers: the speakers of a game (id, name, color, portrait, voice) in one resource, set in the project settings and used by subtitles and dialogue | [Dialogue Speakers](Dialogue-Speakers) | [`DialogueSpeaker`](Class-DialogueSpeaker), [`DialogueSpeakers`](Class-DialogueSpeakers), [`SubtitleServer`](Class-SubtitleServer) | done |
| Subtitles dock: edit subtitles as a table and on a timeline with the waveform, spot segments with the keyboard | [Subtitles Dock](Subtitles-Dock) | [`Subtitle`](Class-Subtitle) | done |

### 2D

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Tile coordinate axes: choose the direction of X and Y for every tile shape and layout | [TileSet Coordinate Axes](TileSet-Coordinate-Axes) | [`TileSet`](Class-TileSet), [`TileMapLayer`](Class-TileMapLayer) | done |
| Pathfinding on a `TileMapLayer`: grid and hexagon maps, walls and costs from custom data | [Tile Map Pathfinding](Tile-Map-Pathfinding) | [`TileMapPathGraph`](Class-TileMapPathGraph), [`TileMapPathGraphOptions`](Class-TileMapPathGraphOptions) | done |
| Turn single rendering and physics quadrants of a `TileMapLayer` off, with Inspector lists and an editor tint | [Tile Map Quadrants](Tile-Map-Quadrants) | [`TileMapLayer`](Class-TileMapLayer) | done |
| Skip off-screen 2D items and draw commands, cull before Y-sorting | [2D Rendering Performance](2D-Rendering-Performance) | | done |
| Debug overlay for the path graph: blocked and expensive cells in the TileMap editor and at runtime, path preview | [Tile Map Path Graph Debug](Tile-Map-Path-Graph-Debug) | [`TileMapPathGraph`](Class-TileMapPathGraph) | done |
| World-space progress bars: stock `ProgressBar` recipes and a server for hundreds of unit bars | [World-Space Progress Bars](World-Space-Progress-Bars) | [`ProgressBarServer`](Class-ProgressBarServer), [`ProgressBarStyle`](Class-ProgressBarStyle) | done |
| Sprite sheet: one texture with named regions, editor, auto slice, edit one region in the region editor | [Sprite Sheet](Sprite-Sheet) | [`SpriteSheet`](Class-SpriteSheet) | done |

### Flow graphs

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Flow graph resources: nodes with typed ports, flow and data connections, variables, validation, save and load | [Flow Graphs](Flow-Graphs) | [`FlowGraph`](Class-FlowGraph), [`FlowNode`](Class-FlowNode), [`FlowPort`](Class-FlowPort), [`FlowConnection`](Class-FlowConnection), [`FlowFrame`](Class-FlowFrame), [`FlowVariable`](Class-FlowVariable), [`FlowBlackboard`](Class-FlowBlackboard), [`FlowGraphValidation`](Class-FlowGraphValidation), [`FlowStartNode`](Class-FlowStartNode), [`FlowEndNode`](Class-FlowEndNode), [`FlowBranchNode`](Class-FlowBranchNode), [`FlowExpressionNode`](Class-FlowExpressionNode), [`FlowGetVariableNode`](Class-FlowGetVariableNode), [`FlowSetVariableNode`](Class-FlowSetVariableNode), [`FlowEmitEventNode`](Class-FlowEmitEventNode), [`FlowSubgraphNode`](Class-FlowSubgraphNode), [`FlowWaitNode`](Class-FlowWaitNode) | done |
| Run flow graphs: step through nodes, choices, waiting, travel, subgraphs, save and restore, `FlowGraphPlayer` node | [Flow Graph Playback](Flow-Graph-Playback) | [`FlowGraphPlayback`](Class-FlowGraphPlayback), [`FlowGraphPlayer`](Class-FlowGraphPlayer), [`FlowGraphState`](Class-FlowGraphState), [`FlowExit`](Class-FlowExit) | done |
| Flow graph editor: bottom dock on GraphEdit with frames, undo and custom node types | [Flow Graph Editor](Flow-Graph-Editor) | [`FlowGraph`](Class-FlowGraph) | done |
| Flow graph debugger: highlight the active node of a running playback | [Flow Graph Debugger](Flow-Graph-Debugger) | [`FlowGraphPlayback`](Class-FlowGraphPlayback) | done |
| Flow graph formats: Mermaid import and export, JSON/YAML/TOML | [Flow Graph Formats](Flow-Graph-Formats) | [`FlowGraphMermaid`](Class-FlowGraphMermaid), [`FlowGraphMermaidOptions`](Class-FlowGraphMermaidOptions) | done |
| Dialogue graphs: line and choice nodes with options, conditions and translation | [Dialogue Graphs](Dialogue-Graphs) | [`DialogueLineNode`](Class-DialogueLineNode), [`DialogueChoiceNode`](Class-DialogueChoiceNode), [`DialogueOption`](Class-DialogueOption) | done |
| Dialogue and cutscenes: voiced lines, scene, loaded-scene and video cutscenes with skipping (press, hold, while loading) and subtitles, flow graph nodes that wait for them | [Dialogue and Cutscenes](Dialogue-And-Cutscenes) | [`Cutscene`](Class-Cutscene), [`CutscenePlayer`](Class-CutscenePlayer), [`FlowCutsceneNode`](Class-FlowCutsceneNode), [`FlowAnimationNode`](Class-FlowAnimationNode) | done |

### Scene

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Children of a type: `find_children()` in GDScript, typed `GetChildren<T>()`/`FindChildren<T>()` in C# | [Children of a Type](Children-of-a-Type) | [`Node`](Class-Node) | done |
| Flex container: wrap, justify, grow and shrink children like CSS flexbox | [Flex Container](Flex-Container) | [`FlexContainer`](Class-FlexContainer) | done |
| Timers: countdowns, stopwatches, ticks and alerts from one server; the `Timer` node on the server | [Timers](Timers) | [`TimerServer`](Class-TimerServer), [`TimerInfo`](Class-TimerInfo), [`TimerInstance`](Class-TimerInstance), [`Timer`](Class-Timer) | done |
| Scene transitions: change scenes behind a fading, animated, loading or boot splash screen, with load progress and ready-made templates | [Scene Transitions](Scene-Transitions) | [`TransitionScreen`](Class-TransitionScreen), [`LoadingScreen`](Class-LoadingScreen), [`SplashScreen`](Class-SplashScreen), [`LoadRequest`](Class-LoadRequest), [`LoadRequestObserver`](Class-LoadRequestObserver), [`SceneTree`](Class-SceneTree) | done |

### Display

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Screenshots of viewports and screens with a project-wide folder and file name pattern | [Screenshots](Screenshots) | [`ScreenshotServer`](Class-ScreenshotServer) | done |
| Viewport registry: list every `Viewport` and `Window`, find the node by `RID` or window ID, and apply graphics settings to all viewports | [Viewport Registry](Viewport-Registry) | [`ViewportServer`](Class-ViewportServer), [`RenderQualitySettingsServer`](Class-RenderQualitySettingsServer), [`ShadowSettingsServer`](Class-ShadowSettingsServer), [`TextureSettingsServer`](Class-TextureSettingsServer) | done |

### Networking

| Feature | Guide | Classes | Status |
|---|---|---|---|
| HTTP requests as resources with placeholders and typed responses | [HTTP Requests](HTTP-Requests) | [`HTTPRequestTarget`](Class-HTTPRequestTarget), [`HTTPResponse`](Class-HTTPResponse), [`HTTPRequest`](Class-HTTPRequest) | done |
| HTTP server: answer plain HTTP requests from the game or the editor, polled by the engine, with routes, limits and a Host check | [HTTP Server](HTTP-Server) | [`HTTPServer`](Class-HTTPServer), [`HTTPServerRequest`](Class-HTTPServerRequest), [`HTTPServerResponse`](Class-HTTPServerResponse) | done |

### Random

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Seeds and named random streams | [Seeds](Seeds) | [`SeedServer`](Class-SeedServer) | done |

### Performance

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Batched ray queries: cast many rays in one call in 3D and 2D, results in reusable arrays (`intersect_rays_into()`) | [Physics Intersect Rays](Physics-Intersect-Rays) | [`PhysicsIntersectRaysResult3D`](Class-PhysicsIntersectRaysResult3D), [`PhysicsIntersectRaysResult2D`](Class-PhysicsIntersectRaysResult2D), [`PhysicsDirectSpaceState3D`](Class-PhysicsDirectSpaceState3D), [`PhysicsDirectSpaceState2D`](Class-PhysicsDirectSpaceState2D), [`PhysicsRayQueryParameters3D`](Class-PhysicsRayQueryParameters3D), [`PhysicsRayQueryParameters2D`](Class-PhysicsRayQueryParameters2D) | done |
| Per-frame performance metrics to a ring buffer and CSV; summary statistics, hitches and performance budgets | [Performance Recorder](Performance-Recorder) | [`PerformanceRecorder`](Class-PerformanceRecorder), [`PerformanceRecordingProfile`](Class-PerformanceRecordingProfile), [`PerformanceSummary`](Class-PerformanceSummary), [`PerformanceBudget`](Class-PerformanceBudget) | done |

### Editor

| Feature | Guide | Status |
|---|---|---|
| Custom folder colors in the FileSystem dock | [Folder Colors](Folder-Colors) | done |
| Data files in the script editor: highlighting for CSV, XML, TOML and YAML, live parse and schema errors | [Data Schemas](Data-Schemas#live-errors-and-the-csv-table-dock), [Text Serialization](Text-Serialization#in-the-editor) | done |
| CSV Table dock: edit a CSV as a table, typed by a schema, with translation checks | [CSV](CSV#in-the-editor) | done |

### Scripting and UI

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Callable Server: register callables by name from GDScript, C# and C++, call them from a CallableButton or a NamedCalls resource without a script | [Callable Server](Callable-Server) | [`CallableServer`](Class-CallableServer), [`NamedCall`](Class-NamedCall), [`NamedCalls`](Class-NamedCalls), [`CallableButton`](Class-CallableButton) | done |
| Container separation: `separation`, `h_separation`, `v_separation` and `margin_*` as properties on the containers (Inspector revert arrow, GDScript, C#, C++) | [Container Separation](Container-Separation) | [Container separation properties](Class-Container-Separation-Properties) | done |

## ClassRef (Class Reference)

One page per new or changed class: properties, methods, signals and enums, as in the Godot class reference. The same list is in the sidebar.

[AccessibilityColorScheme](Class-AccessibilityColorScheme) · [AccessibilitySettings](Class-AccessibilitySettings) · [AccessibilitySettingsServer](Class-AccessibilitySettingsServer) · [AudioBusSettings](Class-AudioBusSettings) · [AudioBusSetting](Class-AudioBusSetting) · [AudioBusSettingsServer](Class-AudioBusSettingsServer) · [AudioCommand](Class-AudioCommand) · [AudioCommands](Class-AudioCommands) · [AudioDeviceOptionButton](Class-AudioDeviceOptionButton) · [AudioDeviceSettings](Class-AudioDeviceSettings) · [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer) · [AudioMixerChannel](Class-AudioMixerChannel) · [AudioMixerLayout](Class-AudioMixerLayout) · [AudioMixerServer](Class-AudioMixerServer) · [AudioStream](Class-AudioStream) · [AudioStreamMP3](Class-AudioStreamMP3) · [AudioStreamOggVorbis](Class-AudioStreamOggVorbis) · [AudioStreamOpus](Class-AudioStreamOpus) · [AudioStreamPlaybackOpus](Class-AudioStreamPlaybackOpus) · [AudioStreamPlaybackPlaylist](Class-AudioStreamPlaybackPlaylist) · [AudioStreamPlayer](Class-AudioStreamPlayer) · [AudioStreamPlayer2D](Class-AudioStreamPlayer2D) · [AudioStreamPlayer3D](Class-AudioStreamPlayer3D) · [AudioStreamPlaylist](Class-AudioStreamPlaylist) · [AudioStreamWAV](Class-AudioStreamWAV) · [AudioWaveform](Class-AudioWaveform) · [AudioWaveformData](Class-AudioWaveformData) · [AudioWaveformTexture](Class-AudioWaveformTexture) · [CallableButton](Class-CallableButton) · [CallableServer](Class-CallableServer) · [Container separation properties](Class-Container-Separation-Properties) · [Camera3DSettings](Class-Camera3DSettings) · [Camera3DSettingsServer](Class-Camera3DSettingsServer) · [CSV](Class-CSV) · [CSVReader](Class-CSVReader) · [CSVWriter](Class-CSVWriter) · [Cutscene](Class-Cutscene) · [CutscenePlayer](Class-CutscenePlayer) · [DataEdit](Class-DataEdit) · [DataOperation](Class-DataOperation) · [DataTableArrayIndex](Class-DataTableArrayIndex) · [DataTableColumn](Class-DataTableColumn) · [DataTableContainer](Class-DataTableContainer) · [DataTableGrid](Class-DataTableGrid) · [DataTableReader](Class-DataTableReader) · [DataTableSchema](Class-DataTableSchema) · [DataTableValidation](Class-DataTableValidation) · [DataTableValidationOptions](Class-DataTableValidationOptions) · [DataTableView](Class-DataTableView) · [DialogueChoiceNode](Class-DialogueChoiceNode) · [DialogueLineNode](Class-DialogueLineNode) · [DialogueOption](Class-DialogueOption) · [DialogueSpeaker](Class-DialogueSpeaker) · [DialogueSpeakers](Class-DialogueSpeakers) · [DirAccess](Class-DirAccess) · [Engine](Class-Engine) · [EngineSettings](Class-EngineSettings) · [EngineSettingsServer](Class-EngineSettingsServer) · [FilesManifest](Class-FilesManifest) · [FilesManifestServer](Class-FilesManifestServer) · [FilesManifestValidation](Class-FilesManifestValidation) · [FlexContainer](Class-FlexContainer) · [FlowAnimationNode](Class-FlowAnimationNode) · [FlowBlackboard](Class-FlowBlackboard) · [FlowBranchNode](Class-FlowBranchNode) · [FlowConnection](Class-FlowConnection) · [FlowCutsceneNode](Class-FlowCutsceneNode) · [FlowEmitEventNode](Class-FlowEmitEventNode) · [FlowEndNode](Class-FlowEndNode) · [FlowExit](Class-FlowExit) · [FlowExpressionNode](Class-FlowExpressionNode) · [FlowFrame](Class-FlowFrame) · [FlowGetVariableNode](Class-FlowGetVariableNode) · [FlowGraph](Class-FlowGraph) · [FlowGraphMermaid](Class-FlowGraphMermaid) · [FlowGraphMermaidOptions](Class-FlowGraphMermaidOptions) · [FlowGraphPlayback](Class-FlowGraphPlayback) · [FlowGraphPlayer](Class-FlowGraphPlayer) · [FlowGraphState](Class-FlowGraphState) · [FlowGraphValidation](Class-FlowGraphValidation) · [FlowNode](Class-FlowNode) · [FlowPort](Class-FlowPort) · [FlowSetVariableNode](Class-FlowSetVariableNode) · [FlowStartNode](Class-FlowStartNode) · [FlowSubgraphNode](Class-FlowSubgraphNode) · [FlowVariable](Class-FlowVariable) · [FlowWaitNode](Class-FlowWaitNode) · [FontFile](Class-FontFile) · [GraphicsPreset](Class-GraphicsPreset) · [GraphicsPresetSettings](Class-GraphicsPresetSettings) · [GraphicsPresetSettingsServer](Class-GraphicsPresetSettingsServer) · [HTTPRequest](Class-HTTPRequest) · [HTTPRequestTarget](Class-HTTPRequestTarget) · [HTTPResponse](Class-HTTPResponse) · [ImageSaveOptions](Class-ImageSaveOptions) · [INI](Class-INI) · [INIReader](Class-INIReader) · [INIWriter](Class-INIWriter) · [InputAction](Class-InputAction) · [InputActionRebinder](Class-InputActionRebinder) · [InputActions](Class-InputActions) · [InputIconServer](Class-InputIconServer) · [InputIconTheme](Class-InputIconTheme) · [InputMap](Class-InputMap) · [InputMapSettingsAction](Class-InputMapSettingsAction) · [InputMapSettingsActions](Class-InputMapSettingsActions) · [InputMapSettingsEvent](Class-InputMapSettingsEvent) · [InputMapSettingEvent](Class-InputMapSettingEvent) · [InputMapSettingEvents](Class-InputMapSettingEvents) · [InputMapSetting](Class-InputMapSetting) · [InputMapSettings](Class-InputMapSettings) · [InputMapSettingsServer](Class-InputMapSettingsServer) · [InputSettings](Class-InputSettings) · [InputSettingsServer](Class-InputSettingsServer) · [JSON](Class-JSON) · [JSONReader](Class-JSONReader) · [JSONWriter](Class-JSONWriter) · [LanguageSettings](Class-LanguageSettings) · [LanguageSettingsServer](Class-LanguageSettingsServer) · [RecordSettingsServer](Class-RecordSettingsServer) · [LoadingScreen](Class-LoadingScreen) · [LoadRequest](Class-LoadRequest) · [LoadRequestObserver](Class-LoadRequestObserver) · [LocaleOptionButton](Class-LocaleOptionButton) · [LocalizationCatalog](Class-LocalizationCatalog) · [LocalizationServer](Class-LocalizationServer) · [LocalizedText](Class-LocalizedText) · [Markdown](Class-Markdown) · [MarkdownEdit](Class-MarkdownEdit) · [MarkdownSection](Class-MarkdownSection) · [NamedCall](Class-NamedCall) · [NamedCalls](Class-NamedCalls) · [Node](Class-Node) · [OS](Class-OS) · [PathInfo](Class-PathInfo) · [PathPrefix](Class-PathPrefix) · [PathPrefixServer](Class-PathPrefixServer) · [PCKBuildPlan](Class-PCKBuildPlan) · [PCKExtractResult](Class-PCKExtractResult) · [PCKPackage](Class-PCKPackage) · [PCKPackageEntry](Class-PCKPackageEntry) · [PCKPackageExporter](Class-PCKPackageExporter) · [PCKPackageServer](Class-PCKPackageServer) · [PerformanceBudget](Class-PerformanceBudget) · [PerformanceBudgetFailure](Class-PerformanceBudgetFailure) · [PerformanceBudgetResult](Class-PerformanceBudgetResult) · [PerformanceBudgetRule](Class-PerformanceBudgetRule) · [PerformanceColumnSummary](Class-PerformanceColumnSummary) · [PerformanceRecorder](Class-PerformanceRecorder) · [PerformanceRecordingProfile](Class-PerformanceRecordingProfile) · [PerformanceSummary](Class-PerformanceSummary) · [Preloads](Class-Preloads) · [ProgressBarServer](Class-ProgressBarServer) · [ProgressBarStyle](Class-ProgressBarStyle) · [RecordReader](Class-RecordReader) · [RecordWriter](Class-RecordWriter) · [RenderEffectSettings](Class-RenderEffectSettings) · [RenderEffectSettingsServer](Class-RenderEffectSettingsServer) · [RenderQualitySettings](Class-RenderQualitySettings) · [RenderQualitySettingsServer](Class-RenderQualitySettingsServer) · [ResourceDatabase](Class-ResourceDatabase) · [ResourceFormatLoader](Class-ResourceFormatLoader) · [ResourceFormatSaver](Class-ResourceFormatSaver) · [ResourceImporterOpus](Class-ResourceImporterOpus) · [ResourceLoader](Class-ResourceLoader) · [ResourceLoadResult](Class-ResourceLoadResult) · [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog) · [ResourceLocalizationServer](Class-ResourceLocalizationServer) · [ResourceSaver](Class-ResourceSaver) · [ResourceSaveResult](Class-ResourceSaveResult) · [ResourceTextSerializer](Class-ResourceTextSerializer) · [SceneTree](Class-SceneTree) · [ScreenshotServer](Class-ScreenshotServer) · [SeedServer](Class-SeedServer) · [SerializerOptions](Class-SerializerOptions) · [SettingsServer](Class-SettingsServer) · [SettingsServerManager](Class-SettingsServerManager) · [ShadowSettings](Class-ShadowSettings) · [ShadowSettingsServer](Class-ShadowSettingsServer) · [SplashScreen](Class-SplashScreen) · [SpriteSheet](Class-SpriteSheet) · [SQLiteColumn](Class-SQLiteColumn) · [SQLiteDatabase](Class-SQLiteDatabase) · [SQLiteStatement](Class-SQLiteStatement) · [StreamingAssetsExportPlugin](Class-StreamingAssetsExportPlugin) · [StreamingAssetsPackBuilder](Class-StreamingAssetsPackBuilder) · [StreamingAssetsServer](Class-StreamingAssetsServer) · [Subtitle](Class-Subtitle) · [SubtitleLabel](Class-SubtitleLabel) · [SubtitlePlayback](Class-SubtitlePlayback) · [SubtitlePlayer](Class-SubtitlePlayer) · [SubtitleSegment](Class-SubtitleSegment) · [SubtitleServer](Class-SubtitleServer) · [SubtitleValidation](Class-SubtitleValidation) · [SystemFont](Class-SystemFont) · [TextDataFile](Class-TextDataFile) · [TextInsertionServer](Class-TextInsertionServer) · [TextInsertionTemplate](Class-TextInsertionTemplate) · [TextInsertionValues](Class-TextInsertionValues) · [TextLocalizationCatalog](Class-TextLocalizationCatalog) · [TextLocalizationServer](Class-TextLocalizationServer) · [TextureSettings](Class-TextureSettings) · [TextureSettingsServer](Class-TextureSettingsServer) · [TextureStreamingSettings](Class-TextureStreamingSettings) · [TextureStreamingSettingsServer](Class-TextureStreamingSettingsServer) · [TileMapLayer](Class-TileMapLayer) · [TileMapPathGraph](Class-TileMapPathGraph) · [TileMapPathGraphOptions](Class-TileMapPathGraphOptions) · [TileSet](Class-TileSet) · [Timer](Class-Timer) · [TimerInfo](Class-TimerInfo) · [TimerInstance](Class-TimerInstance) · [TimerServer](Class-TimerServer) · [TOML](Class-TOML) · [TOMLReader](Class-TOMLReader) · [TOMLWriter](Class-TOMLWriter) · [TransitionScreen](Class-TransitionScreen) · [TranslationServer](Class-TranslationServer) · [TTSPersona](Class-TTSPersona) · [TTSPersonaSettings](Class-TTSPersonaSettings) · [TTSPersonaSetting](Class-TTSPersonaSetting) · [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) · [TTSServer](Class-TTSServer) · [VideoStream](Class-VideoStream) · [VideoStreamPlayer](Class-VideoStreamPlayer) · [VideoStreamWebm](Class-VideoStreamWebm) · [ViewportServer](Class-ViewportServer) · [WindowSettings](Class-WindowSettings) · [WindowSettingsServer](Class-WindowSettingsServer) · [XML](Class-XML) · [XMLElement](Class-XMLElement) · [XMLReader](Class-XMLReader) · [XMLWriter](Class-XMLWriter) · [XRSettings](Class-XRSettings) · [XRSettingsServer](Class-XRSettingsServer) · [YAML](Class-YAML) · [YAMLReader](Class-YAMLReader) · [YAMLWriter](Class-YAMLWriter)
[AccessibilityColorScheme](Class-AccessibilityColorScheme) · [AccessibilitySettings](Class-AccessibilitySettings) · [AccessibilitySettingsServer](Class-AccessibilitySettingsServer) · [AudioBusSettings](Class-AudioBusSettings) · [AudioBusSetting](Class-AudioBusSetting) · [AudioBusSettingsServer](Class-AudioBusSettingsServer) · [AudioCommand](Class-AudioCommand) · [AudioCommands](Class-AudioCommands) · [AudioDeviceOptionButton](Class-AudioDeviceOptionButton) · [AudioDeviceSettings](Class-AudioDeviceSettings) · [AudioDeviceSettingsServer](Class-AudioDeviceSettingsServer) · [AudioMixerChannel](Class-AudioMixerChannel) · [AudioMixerLayout](Class-AudioMixerLayout) · [AudioMixerServer](Class-AudioMixerServer) · [AudioStream](Class-AudioStream) · [AudioStreamMP3](Class-AudioStreamMP3) · [AudioStreamOggVorbis](Class-AudioStreamOggVorbis) · [AudioStreamOpus](Class-AudioStreamOpus) · [AudioStreamPlaybackOpus](Class-AudioStreamPlaybackOpus) · [AudioStreamPlaybackPlaylist](Class-AudioStreamPlaybackPlaylist) · [AudioStreamPlayer](Class-AudioStreamPlayer) · [AudioStreamPlayer2D](Class-AudioStreamPlayer2D) · [AudioStreamPlayer3D](Class-AudioStreamPlayer3D) · [AudioStreamPlaylist](Class-AudioStreamPlaylist) · [AudioStreamWAV](Class-AudioStreamWAV) · [CallableButton](Class-CallableButton) · [CallableServer](Class-CallableServer) · [Container separation properties](Class-Container-Separation-Properties) · [Camera3DSettings](Class-Camera3DSettings) · [Camera3DSettingsServer](Class-Camera3DSettingsServer) · [CSV](Class-CSV) · [CSVReader](Class-CSVReader) · [CSVWriter](Class-CSVWriter) · [Cutscene](Class-Cutscene) · [CutscenePlayer](Class-CutscenePlayer) · [DataEdit](Class-DataEdit) · [DataOperation](Class-DataOperation) · [DataTableArrayIndex](Class-DataTableArrayIndex) · [DataTableColumn](Class-DataTableColumn) · [DataTableContainer](Class-DataTableContainer) · [DataTableGrid](Class-DataTableGrid) · [DataTableReader](Class-DataTableReader) · [DataTableSchema](Class-DataTableSchema) · [DataTableValidation](Class-DataTableValidation) · [DataTableValidationOptions](Class-DataTableValidationOptions) · [DataTableView](Class-DataTableView) · [DialogueChoiceNode](Class-DialogueChoiceNode) · [DialogueLineNode](Class-DialogueLineNode) · [DialogueOption](Class-DialogueOption) · [DialogueSpeaker](Class-DialogueSpeaker) · [DialogueSpeakers](Class-DialogueSpeakers) · [DirAccess](Class-DirAccess) · [Engine](Class-Engine) · [EngineSettings](Class-EngineSettings) · [EngineSettingsServer](Class-EngineSettingsServer) · [FilesManifest](Class-FilesManifest) · [FilesManifestServer](Class-FilesManifestServer) · [FilesManifestValidation](Class-FilesManifestValidation) · [FlexContainer](Class-FlexContainer) · [FlowAnimationNode](Class-FlowAnimationNode) · [FlowBlackboard](Class-FlowBlackboard) · [FlowBranchNode](Class-FlowBranchNode) · [FlowConnection](Class-FlowConnection) · [FlowCutsceneNode](Class-FlowCutsceneNode) · [FlowEmitEventNode](Class-FlowEmitEventNode) · [FlowEndNode](Class-FlowEndNode) · [FlowExit](Class-FlowExit) · [FlowExpressionNode](Class-FlowExpressionNode) · [FlowFrame](Class-FlowFrame) · [FlowGetVariableNode](Class-FlowGetVariableNode) · [FlowGraph](Class-FlowGraph) · [FlowGraphMermaid](Class-FlowGraphMermaid) · [FlowGraphMermaidOptions](Class-FlowGraphMermaidOptions) · [FlowGraphPlayback](Class-FlowGraphPlayback) · [FlowGraphPlayer](Class-FlowGraphPlayer) · [FlowGraphState](Class-FlowGraphState) · [FlowGraphValidation](Class-FlowGraphValidation) · [FlowNode](Class-FlowNode) · [FlowPort](Class-FlowPort) · [FlowSetVariableNode](Class-FlowSetVariableNode) · [FlowStartNode](Class-FlowStartNode) · [FlowSubgraphNode](Class-FlowSubgraphNode) · [FlowVariable](Class-FlowVariable) · [FlowWaitNode](Class-FlowWaitNode) · [FontFile](Class-FontFile) · [GPUOptionButton](Class-GPUOptionButton) · [GraphicsPreset](Class-GraphicsPreset) · [GraphicsPresetSettings](Class-GraphicsPresetSettings) · [GraphicsPresetSettingsServer](Class-GraphicsPresetSettingsServer) · [HTTPRequest](Class-HTTPRequest) · [HTTPRequestTarget](Class-HTTPRequestTarget) · [HTTPResponse](Class-HTTPResponse) · [ImageSaveOptions](Class-ImageSaveOptions) · [INI](Class-INI) · [INIReader](Class-INIReader) · [INIWriter](Class-INIWriter) · [InputAction](Class-InputAction) · [InputDeviceOptionButton](Class-InputDeviceOptionButton) · [InputActionRebinder](Class-InputActionRebinder) · [InputActionOptionButton](Class-InputActionOptionButton) · [InputActions](Class-InputActions) · [InputIconServer](Class-InputIconServer) · [InputIconTheme](Class-InputIconTheme) · [InputMap](Class-InputMap) · [InputMapSettingsAction](Class-InputMapSettingsAction) · [InputMapSettingsActions](Class-InputMapSettingsActions) · [InputMapSettingsEvent](Class-InputMapSettingsEvent) · [InputMapSettingEvent](Class-InputMapSettingEvent) · [InputMapSettingEvents](Class-InputMapSettingEvents) · [InputMapSetting](Class-InputMapSetting) · [InputMapSettings](Class-InputMapSettings) · [InputMapSettingsServer](Class-InputMapSettingsServer) · [InputSettings](Class-InputSettings) · [InputSettingsServer](Class-InputSettingsServer) · [JSON](Class-JSON) · [JSONReader](Class-JSONReader) · [JSONWriter](Class-JSONWriter) · [LanguageSettings](Class-LanguageSettings) · [LanguageSettingsServer](Class-LanguageSettingsServer) · [RecordSettingsServer](Class-RecordSettingsServer) · [LoadingScreen](Class-LoadingScreen) · [LoadRequest](Class-LoadRequest) · [LoadRequestObserver](Class-LoadRequestObserver) · [LocaleOptionButton](Class-LocaleOptionButton) · [LocalizationCatalog](Class-LocalizationCatalog) · [LocalizationServer](Class-LocalizationServer) · [LocalizedText](Class-LocalizedText) · [Markdown](Class-Markdown) · [MarkdownEdit](Class-MarkdownEdit) · [MarkdownSection](Class-MarkdownSection) · [NamedCall](Class-NamedCall) · [NamedCalls](Class-NamedCalls) · [Node](Class-Node) · [OS](Class-OS) · [PathInfo](Class-PathInfo) · [PathPrefix](Class-PathPrefix) · [PathPrefixServer](Class-PathPrefixServer) · [PCKBuildPlan](Class-PCKBuildPlan) · [PCKExtractResult](Class-PCKExtractResult) · [PCKPackage](Class-PCKPackage) · [PCKPackageEntry](Class-PCKPackageEntry) · [PCKPackageExporter](Class-PCKPackageExporter) · [PCKPackageServer](Class-PCKPackageServer) · [PerformanceBudget](Class-PerformanceBudget) · [PerformanceBudgetFailure](Class-PerformanceBudgetFailure) · [PerformanceBudgetResult](Class-PerformanceBudgetResult) · [PerformanceBudgetRule](Class-PerformanceBudgetRule) · [PerformanceColumnSummary](Class-PerformanceColumnSummary) · [PerformanceRecorder](Class-PerformanceRecorder) · [PerformanceRecordingProfile](Class-PerformanceRecordingProfile) · [PerformanceSummary](Class-PerformanceSummary) · [Preloads](Class-Preloads) · [ProgressBarServer](Class-ProgressBarServer) · [ProgressBarStyle](Class-ProgressBarStyle) · [RecordReader](Class-RecordReader) · [RecordWriter](Class-RecordWriter) · [RenderEffectSettings](Class-RenderEffectSettings) · [RenderEffectSettingsServer](Class-RenderEffectSettingsServer) · [RenderQualitySettings](Class-RenderQualitySettings) · [RenderQualitySettingsServer](Class-RenderQualitySettingsServer) · [ResolutionOptionButton](Class-ResolutionOptionButton) · [ResourceDatabase](Class-ResourceDatabase) · [ResourceFormatLoader](Class-ResourceFormatLoader) · [ResourceFormatSaver](Class-ResourceFormatSaver) · [ResourceImporterOpus](Class-ResourceImporterOpus) · [ResourceLoader](Class-ResourceLoader) · [ResourceLoadResult](Class-ResourceLoadResult) · [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog) · [ResourceLocalizationServer](Class-ResourceLocalizationServer) · [ResourceSaver](Class-ResourceSaver) · [ResourceSaveResult](Class-ResourceSaveResult) · [ResourceTextSerializer](Class-ResourceTextSerializer) · [SceneTree](Class-SceneTree) · [ScreenOptionButton](Class-ScreenOptionButton) · [ScreenshotServer](Class-ScreenshotServer) · [SeedServer](Class-SeedServer) · [SerializerOptions](Class-SerializerOptions) · [SettingsServer](Class-SettingsServer) · [SettingsServerManager](Class-SettingsServerManager) · [ShadowSettings](Class-ShadowSettings) · [ShadowSettingsServer](Class-ShadowSettingsServer) · [SplashScreen](Class-SplashScreen) · [SpriteSheet](Class-SpriteSheet) · [SQLiteColumn](Class-SQLiteColumn) · [SQLiteDatabase](Class-SQLiteDatabase) · [SQLiteStatement](Class-SQLiteStatement) · [StreamingAssetsExportPlugin](Class-StreamingAssetsExportPlugin) · [StreamingAssetsPackBuilder](Class-StreamingAssetsPackBuilder) · [StreamingAssetsServer](Class-StreamingAssetsServer) · [Subtitle](Class-Subtitle) · [SubtitleLabel](Class-SubtitleLabel) · [SubtitlePlayback](Class-SubtitlePlayback) · [SubtitlePlayer](Class-SubtitlePlayer) · [SubtitleSegment](Class-SubtitleSegment) · [SubtitleServer](Class-SubtitleServer) · [SubtitleValidation](Class-SubtitleValidation) · [SystemFont](Class-SystemFont) · [TextDataFile](Class-TextDataFile) · [TextInsertionServer](Class-TextInsertionServer) · [TextInsertionTemplate](Class-TextInsertionTemplate) · [TextInsertionValues](Class-TextInsertionValues) · [TextLocalizationCatalog](Class-TextLocalizationCatalog) · [TextLocalizationServer](Class-TextLocalizationServer) · [TextureSettings](Class-TextureSettings) · [TextureSettingsServer](Class-TextureSettingsServer) · [TextureStreamingSettings](Class-TextureStreamingSettings) · [TextureStreamingSettingsServer](Class-TextureStreamingSettingsServer) · [TileMapLayer](Class-TileMapLayer) · [TileMapPathGraph](Class-TileMapPathGraph) · [TileMapPathGraphOptions](Class-TileMapPathGraphOptions) · [TileSet](Class-TileSet) · [Timer](Class-Timer) · [TimerInfo](Class-TimerInfo) · [TimerInstance](Class-TimerInstance) · [TimerServer](Class-TimerServer) · [TOML](Class-TOML) · [TOMLReader](Class-TOMLReader) · [TOMLWriter](Class-TOMLWriter) · [TransitionScreen](Class-TransitionScreen) · [TranslationServer](Class-TranslationServer) · [TTSPersona](Class-TTSPersona) · [TTSPersonaSettings](Class-TTSPersonaSettings) · [TTSPersonaSetting](Class-TTSPersonaSetting) · [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer) · [TTSVoiceOptionButton](Class-TTSVoiceOptionButton) · [TTSServer](Class-TTSServer) · [VideoStream](Class-VideoStream) · [VideoStreamPlayer](Class-VideoStreamPlayer) · [VideoStreamWebm](Class-VideoStreamWebm) · [ViewportServer](Class-ViewportServer) · [WindowOptionButton](Class-WindowOptionButton) · [WindowSettings](Class-WindowSettings) · [WindowSettingsServer](Class-WindowSettingsServer) · [XML](Class-XML) · [XMLElement](Class-XMLElement) · [XMLReader](Class-XMLReader) · [XMLWriter](Class-XMLWriter) · [XRSettings](Class-XRSettings) · [XRSettingsServer](Class-XRSettingsServer) · [YAML](Class-YAML) · [YAMLReader](Class-YAMLReader) · [YAMLWriter](Class-YAMLWriter)
