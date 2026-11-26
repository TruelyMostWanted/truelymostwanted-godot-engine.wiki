# truely-godot-engine

**truely-godot-engine** is a fork of [Godot Engine](https://github.com/godotengine/godot) with additional native features for resources, paths, packs, servers and player settings.
Every feature works from **GDScript**, **C#** and **GDExtension (C++)**, and is designed for all platforms including the **Web** export.
Start with a **guide** for a topic, and look up exact signatures in the **class reference** (alphabetical, in the sidebar).

<!-- toc -->
**Contents**

1\. [Text serialization](#text-serialization)<br>
2\. [Resource loading and saving](#resource-loading-and-saving)<br>
3\. [ResourceLoader/Saver support](#resourceloadersaver-support)<br>
4\. [File I/O](#file-io)<br>
5\. [Databases](#databases)<br>
6\. [Packs and streaming](#packs-and-streaming)<br>
7\. [Settings](#settings)<br>
8\. [Audio](#audio)<br>
9\. [2D](#2d)<br>
10\. [Scene](#scene)<br>
11\. [Display](#display)<br>
12\. [Networking](#networking)<br>
13\. [Random](#random)<br>
14\. [Performance](#performance)<br>
15\. [For contributors](#for-contributors)
<!-- /toc -->

## Text serialization

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Overview and comparison of all six formats; one `serialize()` call for every format | [Text Serialization](Text-Serialization) | [`ResourceTextSerializer`](Class-ResourceTextSerializer), [`SerializerOptions`](Class-SerializerOptions), [`XML`](Class-XML), [`INI`](Class-INI), [`CSV`](Class-CSV), [`JSON`](Class-JSON), [`XMLWriter`](Class-XMLWriter) | done |
| JSON files and plain data | [JSON](JSON) | [`JSON`](Class-JSON) | done |
| INI files and plain data | [INI](INI) | [`INI`](Class-INI) | done |
| CSV tables | [CSV](CSV) | [`CSV`](Class-CSV) | done |
| XML documents and plain data | [XML](XML) | [`XML`](Class-XML), [`XMLWriter`](Class-XMLWriter) | done |
| TOML files and documents | [TOML](TOML) | [`TOML`](Class-TOML) | done |
| YAML files and documents | [YAML](YAML) | [`YAML`](Class-YAML) | done |

## Resource loading and saving

| Feature | Guide | Classes | Status |
|---|---|---|---|
| No limit of 64 resource format loaders and savers | [Resource Format Limits](Resource-Format-Limits) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Fast loader lookup through an index by extension | [Loader Index](Loader-Index) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceFormatLoader`](Class-ResourceFormatLoader) | done |
| Register a file format with one call | [Simple Resource Formats](Simple-Resource-Formats) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Load and save results with error code and message; C# `TryLoad<T>` | [Load Results](Load-Results) | [`ResourceLoadResult`](Class-ResourceLoadResult), [`ResourceSaveResult`](Class-ResourceSaveResult), [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Resource database and preload lists | [Resource Database](Resource-Database) | [`ResourceDatabase`](Class-ResourceDatabase), [`PreloadList`](Class-PreloadList) | done |

## ResourceLoader/Saver support

File formats that `ResourceLoader.load()` and `ResourceSaver.save()` handle at runtime, outside the editor's import.

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Load and save image files at runtime; encoder options | [Image Files](Image-Files) | [`ImageSaveOptions`](Class-ImageSaveOptions), [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Load WAV, Ogg Vorbis, MP3 and Opus files at runtime; save WAV | [Audio Files](Audio-Files) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver), [`AudioStreamWAV`](Class-AudioStreamWAV), [`AudioStreamOggVorbis`](Class-AudioStreamOggVorbis), [`AudioStreamMP3`](Class-AudioStreamMP3), [`AudioStreamOpus`](Class-AudioStreamOpus) | done |
| Load Ogg Theora (`.ogv`) and WebM (`.webm`) videos at runtime | [Video Files](Video-Files) | [`ResourceLoader`](Class-ResourceLoader), [`VideoStreamWebm`](Class-VideoStreamWebm) | done |
| Opus audio (`.opus`): import, `load()` at runtime ([godotengine/godot#117921](https://github.com/godotengine/godot/pull/117921)) | [Opus Audio](Opus-Audio) | [`ResourceLoader`](Class-ResourceLoader), [`AudioStreamOpus`](Class-AudioStreamOpus), [`AudioStreamPlaybackOpus`](Class-AudioStreamPlaybackOpus), [`ResourceImporterOpus`](Class-ResourceImporterOpus) | done |
| WebM video (`.webm`): VP9 and VP8, alpha, seeking, `load()` at runtime; experimental ([godotengine/godot#119299](https://github.com/godotengine/godot/pull/119299)) | [WebM Video](WebM-Video) | [`ResourceLoader`](Class-ResourceLoader), [`VideoStreamWebm`](Class-VideoStreamWebm) | done |
| Load glTF, GLB and FBX scenes at runtime; save glTF and GLB | [Scene Formats](Scene-Formats) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | done |
| Load fonts (TTF, OTF, WOFF, WOFF2, Type 1, BMFont) at runtime; save font files; shader files | [Font Files](Font-Files) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver), [`FontFile`](Class-FontFile) | done |

## File I/O

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Path prefixes (`exec://`, `appdata://`, own prefixes) and safe path resolution | [Path Prefixes](Path-Prefixes) | [`PathPrefixServer`](Class-PathPrefixServer), [`PathPrefix`](Class-PathPrefix), [`PathInfo`](Class-PathInfo) | done |
| List and filter cached resource paths | [Cached Resource Paths](Cached-Resource-Paths) | [`ResourceLoader`](Class-ResourceLoader) | done |
| File manifests: load the files of folders and lists, watch folders | [File Manifests](File-Manifests) | [`FilesManifest`](Class-FilesManifest), [`FilesManifestServer`](Class-FilesManifestServer), [`FilesManifestValidation`](Class-FilesManifestValidation), [`ResourceLoader`](Class-ResourceLoader) | done |
| Recursive file and folder listing | [Recursive Directory Listing](Recursive-Directory-Listing) | [`DirAccess`](Class-DirAccess) | done |
| Process memory usage on all platforms | [Process Memory](Process-Memory) | [`OS`](Class-OS) | done |

## Databases

| Feature | Guide | Classes | Status |
|---|---|---|---|
| SQLite databases in `user://`, `res://` and PCKs: queries, prepared statements, transactions | [SQLite](SQLite) | [`SQLiteDatabase`](Class-SQLiteDatabase), [`SQLiteStatement`](Class-SQLiteStatement) | done |

## Packs and streaming

| Feature | Guide | Classes | Status |
|---|---|---|---|
| PCK packages: read, edit, build, extract, mount and unmount; packs as resources and `.tres` descriptions | [PCK Packages](PCK-Packages) | [`PCKPackageServer`](Class-PCKPackageServer), [`PCKPackage`](Class-PCKPackage), [`PCKPackageEntry`](Class-PCKPackageEntry), [`PCKBuildPlan`](Class-PCKBuildPlan), [`PCKExtractResult`](Class-PCKExtractResult), [`PCKPackageExporter`](Class-PCKPackageExporter) | done (exported-build check open) |
| Ship streaming assets with an export and read them at runtime with `streaming://` | [Streaming Assets](Streaming-Assets) | [`StreamingAssetsServer`](Class-StreamingAssetsServer), [`StreamingAssetsExportPlugin`](Class-StreamingAssetsExportPlugin), [`StreamingAssetsPackBuilder`](Class-StreamingAssetsPackBuilder) | done |

## Settings

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Settings servers: load, save, apply, defaults, startup, file per domain, signals | [Settings Servers](Settings-Servers) | [`SettingsServer`](Class-SettingsServer), [`ListSettingsServer`](Class-ListSettingsServer), [`SettingsServerManager`](Class-SettingsServerManager) | done |
| Audio bus settings: volume, mute, solo | [Audio Bus Settings](Audio-Bus-Settings) | [`AudioBusSettingsServer`](Class-AudioBusSettingsServer), [`AudioBusListSettings`](Class-AudioBusListSettings), [`AudioBusSettings`](Class-AudioBusSettings) | done |
| Audio device settings: output and input device | [Audio Device Settings](Audio-Device-Settings) | [`AudioDeviceSettingsServer`](Class-AudioDeviceSettingsServer), [`AudioDeviceSettings`](Class-AudioDeviceSettings) | done |
| Language settings: locale, pseudolocalization, layout direction | [Language Settings](Language-Settings) | [`LanguageSettingsServer`](Class-LanguageSettingsServer), [`LanguageSettings`](Class-LanguageSettings) | done |
| Input settings: sensitivity, inversion, deadzone, vibration, toggle or hold | [Input Settings](Input-Settings) | [`InputSettingsServer`](Class-InputSettingsServer), [`InputSettings`](Class-InputSettings) | done |
| Input map settings: rebind keys, mouse and gamepad buttons, conflicts, rebind button | [Input Map Settings](Input-Map-Settings) | [`InputMapSettingsServer`](Class-InputMapSettingsServer), [`InputActionRebinder`](Class-InputActionRebinder), [`InputActions`](Class-InputActions), [`InputAction`](Class-InputAction), [`InputMap`](Class-InputMap) | done |
| Input icons: own icon per key, mouse button, gamepad button and stick direction; editor Input Map and in-game prompts | [Input Icons](Input-Icons) | [`InputIconSet`](Class-InputIconSet), [`InputIconServer`](Class-InputIconServer) | done |
| Video window settings: mode, size, screen, V-Sync, content scale, HDR | [Video Window Settings](Video-Window-Settings) | [`VideoWindowSettingsServer`](Class-VideoWindowSettingsServer), [`VideoWindowSettings`](Class-VideoWindowSettings) | done |
| Video quality settings: 3D scaling, anti-aliasing, LOD, VRS, occlusion culling | [Video Quality Settings](Video-Quality-Settings) | [`VideoQualitySettingsServer`](Class-VideoQualitySettingsServer), [`VideoQualitySettings`](Class-VideoQualitySettings) | done |
| Video texture settings: anisotropy, mipmap bias, decal and projector filters, pixel-art filter | [Video Texture Settings](Video-Texture-Settings) | [`VideoTextureSettingsServer`](Class-VideoTextureSettingsServer), [`VideoTextureSettings`](Class-VideoTextureSettings) | done |
| Video texture streaming settings: on or off, VRAM budget, mip levels | [Video Texture Streaming Settings](Video-Texture-Streaming-Settings) | [`VideoTextureStreamingSettingsServer`](Class-VideoTextureStreamingSettingsServer), [`VideoTextureStreamingSettings`](Class-VideoTextureStreamingSettings) | done |
| Video shadow settings: shadow atlases, quadrant subdivisions, soft shadow quality | [Video Shadow Settings](Video-Shadow-Settings) | [`VideoShadowSettingsServer`](Class-VideoShadowSettingsServer), [`VideoShadowSettings`](Class-VideoShadowSettings) | done |
| Video effect settings: effect quality, player switches for glow, SSAO, fog; brightness, contrast, saturation | [Video Effect Settings](Video-Effect-Settings) | [`VideoEffectSettingsServer`](Class-VideoEffectSettingsServer), [`VideoEffectSettings`](Class-VideoEffectSettings) | done |
| Video presets: Low, Medium, High, Ultra and Custom over the four video domains | [Video Presets](Video-Presets) | [`VideoPresetSettingsServer`](Class-VideoPresetSettingsServer), [`VideoPreset`](Class-VideoPreset), [`VideoPresetSettings`](Class-VideoPresetSettings) | done |
| Camera 3D settings: field of view, aspect mode, clip planes, shake and head bob | [Camera 3D Settings](Camera-3D-Settings) | [`Camera3DSettingsServer`](Class-Camera3DSettingsServer), [`Camera3DSettings`](Class-Camera3DSettings) | done |
| Accessibility settings: UI scale, color schemes, font size, focus outline, spoken focus | [Accessibility Settings](Accessibility-Settings) | [`AccessibilitySettingsServer`](Class-AccessibilitySettingsServer), [`AccessibilitySettings`](Class-AccessibilitySettings), [`AccessibilityColorScheme`](Class-AccessibilityColorScheme) | done |
| Engine settings: frame rate limit, time scale, physics rate, audio speed, low-processor mode | [Engine Settings](Engine-Settings) | [`EngineSettingsServer`](Class-EngineSettingsServer), [`EngineSettings`](Class-EngineSettings) | done |
| Text-to-speech persona settings: the player's voices, rate, volume and default persona | [TTS Persona Settings](TTS-Persona-Settings) | [`TTSPersonaSettingsServer`](Class-TTSPersonaSettingsServer), [`TTSPersonaListSettings`](Class-TTSPersonaListSettings), [`TTSPersonaSettings`](Class-TTSPersonaSettings) | done |
| XR settings: foveation, render scale, refresh rate, performance levels, hand tracking | [XR Settings](XR-Settings) | [`XRSettingsServer`](Class-XRSettingsServer), [`XRSettings`](Class-XRSettings) | done |
| Further settings domains | – | – | planned |

## Audio

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Audio mixer: global channels with queues, fades and ducking while speaking | [Audio Mixer](Audio-Mixer) | [`AudioMixerServer`](Class-AudioMixerServer), [`AudioMixerChannel`](Class-AudioMixerChannel), [`AudioMixerLayout`](Class-AudioMixerLayout) | done |
| Audio commands: data-driven control of the audio mixer (soundboards, ambience groups, CSV) | [Audio Commands](Audio-Commands) | [`AudioCommand`](Class-AudioCommand), [`AudioCommandList`](Class-AudioCommandList), [`AudioMixerServer`](Class-AudioMixerServer) | done |
| Text to speech with personas; music ducking | [Text to Speech](Text-to-Speech) | [`TTSServer`](Class-TTSServer), [`TTSPersona`](Class-TTSPersona) | done (manual speech test open) |
| Subtitles and closed captions: SubRip, WebVTT, TTML, ASS and SBV files, a Subtitle resource and a server with signals | [Subtitles](Subtitles) | [`Subtitle`](Class-Subtitle), [`SubtitleSegment`](Class-SubtitleSegment), [`SubtitleServer`](Class-SubtitleServer), [`SubtitleValidation`](Class-SubtitleValidation) | done |

## 2D

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Tile coordinate axes: choose the direction of X and Y for every tile shape and layout | [TileSet Coordinate Axes](TileSet-Coordinate-Axes) | [`TileSet`](Class-TileSet), [`TileMapLayer`](Class-TileMapLayer) | done |
| Sprite sheet: one texture with named regions, editor, auto slice, edit one region in the region editor | [Sprite Sheet](Sprite-Sheet) | [`SpriteSheet`](Class-SpriteSheet) | done |

## Scene

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Children of a type: `find_children()` in GDScript, typed `GetChildren<T>()`/`FindChildren<T>()` in C# | [Children of a Type](Children-of-a-Type) | [`Node`](Class-Node) | done |

## Display

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Screenshots of viewports and screens with a project-wide folder and file name pattern | [Screenshots](Screenshots) | [`ScreenshotServer`](Class-ScreenshotServer) | done |

## Networking

| Feature | Guide | Classes | Status |
|---|---|---|---|
| HTTP requests as resources with placeholders and typed responses | [HTTP Requests](HTTP-Requests) | [`HTTPRequestTarget`](Class-HTTPRequestTarget), [`HTTPResponse`](Class-HTTPResponse), [`HTTPRequest`](Class-HTTPRequest) | done |

## Random

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Seeds and named random streams | [Seeds](Seeds) | [`SeedServer`](Class-SeedServer) | done |

## Performance

| Feature | Guide | Classes | Status |
|---|---|---|---|
| Per-frame performance metrics to a ring buffer and CSV; summary statistics, hitches and performance budgets | [Performance Recorder](Performance-Recorder) | [`PerformanceRecorder`](Class-PerformanceRecorder), [`PerformanceRecordingProfile`](Class-PerformanceRecordingProfile), [`PerformanceSummary`](Class-PerformanceSummary), [`PerformanceBudget`](Class-PerformanceBudget) | done |

## For contributors

- [Design-Decisions](Design-Decisions): results of the concept issues.
- [Template-Guide](Template-Guide) and [Template-Class-Reference](Template-Class-Reference): copy for a new page.
- Rules: [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), workflow: [`truely/FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md), order of work: [tracker #32](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/32).
- Feature checks in GDScript and C#: [godot-custom-build-project](https://github.com/TruelyMostWanted/godot-custom-build-project).
