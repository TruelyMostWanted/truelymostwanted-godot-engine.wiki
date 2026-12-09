# What's New in 0.2.0

Only the changes of 0.2.0 since [0.1.0](Whats-New-0.1.0): the data-oriented localization system, audio player fades and track information, and the first manifest and inspector tools for data files.

- **Godot base:** Godot 4.8 beta 5 (unchanged), commit [`61d68d72e6`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/61d68d72e6).
- **Version string:** `4.8.beta5.truely.61d68d72e` (.NET: `4.8.beta5.mono.truely.61d68d72e`).
- **Versions:** Previous: [0.1.0](Whats-New-0.1.0) · Next: [0.2.1](Whats-New-0.2.1) · all versions in the [Features overview](Features-Overview).
- Symbols: ✨ new · 🔧 improved · 🐛 fixed · ⚠️ breaking · 🧪 experimental · 🛠️ editor · 📦 build/release.

<!-- toc -->
**Contents**

1\. [Upgrade notes](#upgrade-notes)<br>
2\. [What's new](#whats-new)<br>
&emsp;2.1\. [Localization](#localization)<br>
&emsp;2.2\. [Audio](#audio)<br>
&emsp;2.3\. [Files and editor](#files-and-editor)<br>
&emsp;2.4\. [Build and release](#build-and-release)<br>
3\. [Fixes](#fixes)<br>
4\. [Measurements](#measurements)<br>
5\. [Godot pull requests carried](#godot-pull-requests-carried)
<!-- /toc -->

## Upgrade notes

- ⚠️ The text-content methods of `TranslationServer` (`add_translation`, `translate`, ...) are deprecated in favour of `TextLocalizationServer`; the locale API stays. [Text-Localization](Text-Localization) (#339, #357)
- ⚠️ `translation_remaps` is superseded by `ResourceLocalizationServer` (still read). [Localization](Localization) (#344)
- ⚠️ `FilesManifest`: the files of a folder entry are sorted by full path (subfolders mixed in). [File-Manifests](File-Manifests) (#354)
- ⚠️ Release files are named `..._windows-x86_64[_dotnet].zip` and `..._export-templates[_dotnet].tpz` instead of `..._[mono_]win64.zip` and `..._[mono_]export_templates.tpz`; see [Releases](Releases). (#337)

## What's new

### Localization

- ✨ [Localization-Catalogs](Localization-Catalogs): text and resource catalogs, text formats and a binary per-locale format. (#341)
- ✨ [Text-Localization](Text-Localization): `LocalizationServer` base and `TextLocalizationServer` with the `tr()` adapter. (#343)
- ✨ [Localization](Localization): `ResourceLocalizationServer` with localized resource paths and background relocalization. (#344)
- 🔧 [Locale-Channels](Locale-Channels): locale channels on `TranslationServer`, catalogs via `FilesManifest`. (#357)
- ✨ [Text-Insertion](Text-Insertion): `TextInsertionServer` fills placeholders from values, `Callable` providers and modifiers. (#342)
- ✨ [Localized-Text](Localized-Text): translated text with inserted values for controls and code. (#345)
- 🛠️ [Localization-Editor](Localization-Editor): catalogs in the Inspector and a table dock, import of data formats. (#346)

### Audio

- ✨ [Audio-Player-Fades-And-Playlists](Audio-Player-Fades-And-Playlists): `AudioStreamPlayer` fades and crossfade, playlist track info and signals, typed playlist API. (#362)
- ✨ [Audio-Track-Information](Audio-Track-Information): title, artist, cover and more on every `AudioStream`, read from MP3, WAV, Ogg and Opus tags. (#363)
- ✨ [Subtitles](Subtitles): `subtitle_path` on streams and players, an import option and sidecar files. (#322)

### Files and editor

- ✨ [File-Manifests](File-Manifests): defined load order, wildcard folders, Inspector with move up and down per list. (#354)
- 🛠️ [Data-File-Inspector](Data-File-Inspector): table and tree preview of data files instead of nested Array editors. (#361)
- ✨ [Font-Files](Font-Files): `SystemFont.find()` and `sysfont://` paths for `ResourceLoader`. (#365)
- 🔧 [Resource-Paths](Resource-Paths): typed `CacheMode` and `SaverFlags` in `ResourceFormatLoader` and `ResourceFormatSaver` virtuals (with compat). (#367)

### Build and release

- 📦 Naming conventions of builds and release files; "dotnet" instead of "mono". (#337)

## Fixes

- 🐛 [Language-Settings](Language-Settings) no longer ignores locales that only exist in localization catalogs. (#352)
- 🐛 CI: GCC range-for over `const char*` lists in tests; `AudioServer` leaked playback nodes at shutdown. (#375)

## Measurements

- Localization: 64 bytes per text instead of ~380; 12 locales load in 8 ms instead of 2.5 s. (#341)
- Localization lookups: one hash and one array read, up to 88× faster than Godot's `tr()`. (#343, #357)
- 1,000 bound labels switch locale in 40 ms. (#345)
- Numbers as stated in the 0.2.1 release post; machine and build type are not recorded there.

## Godot pull requests carried

- Opus audio files: godotengine/godot#117921 (#195).
- WebM video (VP9), based on 117921: godotengine/godot#119299 (#196).
