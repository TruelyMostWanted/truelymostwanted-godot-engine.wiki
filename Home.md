# truely-godot-engine

Documentation of the features of **truely-godot-engine**, a fork of [Godot Engine](https://github.com/godotengine/godot)
with additional native features for resources, paths, packs, servers and player settings.
Every feature can be used from **GDScript**, **C#** and **GDExtension (C++)**, and is designed for all platforms including the **Web** export.

The pages follow the structure of the official [Godot documentation](https://docs.godotengine.org/en/stable/):
**guides** explain how to use a feature, **class references** list its API.

<!-- toc -->
**Contents**

1\. [Features](#features)<br>
2\. [For contributors](#for-contributors)
<!-- /toc -->

## Features

| Feature | Guide | Classes | Issue | Status |
|---|---|---|---|---|
| List the paths of cached resources | [Guide](01-feature-resource-paths-retrieval) | [`ResourceLoader`](Class-ResourceLoader) | [#1](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1) | done |
| ResourceLoader/ResourceSaver without the limit of 64 formats | [Guide](02-refactoring-resource-format-limits) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | [#2](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2) | done |
| Path prefixes (`exec://`, `appdata://`, …) and safe path resolution | [Guide](03-feature-path-prefix-server) | [`PathPrefixServer`](Class-PathPrefixServer), [`PathPrefix`](Class-PathPrefix), [`PathInfo`](Class-PathInfo) | [#3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3) | done |
| Find resource loaders through an index by extension | [Guide](34-feature-loader-extension-index) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceFormatLoader`](Class-ResourceFormatLoader) | [#34](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/34) | done |
| Index script, C#, GDExtension and binary loaders | [Guide](53-feature-loader-index-scripts) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceFormatLoader`](Class-ResourceFormatLoader) | [#53](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/53) | done |
| Register a simple resource format with one call | [Guide](35-feature-simple-resource-format) | [`ResourceLoader`](Class-ResourceLoader), [`ResourceSaver`](Class-ResourceSaver) | [#35](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/35) | done |
| Filter cached resource paths by type, extension and directory | [Guide](37-feature-cached-paths-filters) | [`ResourceLoader`](Class-ResourceLoader) | [#37](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/37) | done |
| List file and folder paths recursively, filter by extension | [Guide](39-feature-dir-access-recursive-paths) | [`DirAccess`](Class-DirAccess) | [#39](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/39) | done |
| Text formats for resources (JSON, INI, CSV) and XMLWriter | [Guide](05-feature-resource-text-formats) | [`ResourceTextSerializer`](Class-ResourceTextSerializer), [`XMLWriter`](Class-XMLWriter) | [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5) | done |
| TOML module: read and write any Resource as TOML | [Guide](36-feature-toml-module) | [`TOML`](Class-TOML) | [#36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/36) | done |
| XML for any Resource, one serialize()/deserialize() for all text formats | [Guide](68-feature-xml-and-unified-serializer) | [`ResourceTextSerializer`](Class-ResourceTextSerializer), [`TOML`](Class-TOML) | [#68](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/68) | done |
| File manifests: load the files of folders and lists | [Guide](07-feature-files-manifest), [Guide](08-feature-files-manifest-server) | [`FilesManifest`](Class-FilesManifest), [`ResourceLoader`](Class-ResourceLoader), [`FilesManifestServer`](Class-FilesManifestServer) | [#7](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/7), [#8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/8) | done |
| Resource database and preload lists | [Guide](09-feature-resource-database) | [`ResourceDatabase`](Class-ResourceDatabase), [`PreloadList`](Class-PreloadList) | [#9](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/9) | done |
| PCK packages: read, edit, build, mount and unmount | [Guide](10-feature-pck-package-server) | [`PckPackageServer`](Class-PckPackageServer), [`PckPackage`](Class-PckPackage) | [#10](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/10) | done (exported-build check open) |
| Process memory usage on all platforms | [Guide](77-feature-os-process-memory) | [`OS`](Class-OS) | [#77](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/77) | done |
| AudioMixerServer: global audio channels with queues and fades | [Guide](74-feature-audio-mixer-server) | [`AudioMixerChannel`](Class-AudioMixerChannel), [`AudioMixerLayout`](Class-AudioMixerLayout), [`AudioMixerServer`](Class-AudioMixerServer) | [#74](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/74) | done |
| Seeds and random streams | [Guide](11-feature-seed-server) | [`SeedServer`](Class-SeedServer) | [#11](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/11) | done |
| Text to speech with personas | [Guide](12-feature-tts-server) | [`TtsServer`](Class-TtsServer), [`TtsPersona`](Class-TtsPersona) | [#12](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/12) | done (manual speech test open) |
| TextureAtlas: one sprite sheet with named regions | [Guide](50-feature-texture-atlas) | [`TextureAtlas`](Class-TextureAtlas) | [#50](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/50) | done (inspector in #51) |
| Settings servers: base (load, save, apply, defaults, startup) | [Guide](15-feature-settings-server) | [`ListSettingsServer`](Class-ListSettingsServer), [`SettingsServer`](Class-SettingsServer), [`SettingsServerManager`](Class-SettingsServerManager) | [#15](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/15) | done |
| Audio settings: bus volumes and devices | [Guide](16-feature-audio-settings) | [`AudioBusListSettings`](Class-AudioBusListSettings), [`AudioBusSettings`](Class-AudioBusSettings), [`AudioBusSettingsServer`](Class-AudioBusSettingsServer), [`AudioSettings`](Class-AudioSettings), [`AudioSettingsServer`](Class-AudioSettingsServer) | [#16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/16) | done |
| Settings domains (audio, language, input, video, …) | – | – | [#17](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/17)–[#30](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/30) | planned |

Decisions of the concept issues: [Design decisions](Design-Decisions). Order and dependencies: [tracker #32](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/32).

## For contributors

- [Template-Guide](Template-Guide) and [Template-Class-Reference](Template-Class-Reference): copy for a new page.
- Rules: [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md),
  workflow: [`truely/FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md).
- Feature checks in GDScript and C#: [godot-custom-build-project](https://github.com/TruelyMostWanted/godot-custom-build-project).
