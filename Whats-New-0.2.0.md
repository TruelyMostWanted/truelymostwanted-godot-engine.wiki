# What's New in Truely 0.2.0

*2026-11-27 · Godot 4.8 beta 5 · commit [`61d68d72e6`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/61d68d72e6)*

![A catalog table in the Localization editor with a missing French translation marked in red.](images/Whats-New/0.2.0/cover-localization-table.png)

Truely 0.2.0 is about data that the game reads in the language and shape the player needs: a localization system built on data files, audio players with fades and track information, and the first manifest and inspector tools for data files. Version string: `4.8.beta5.truely.61d68d72e` (.NET: `4.8.beta5.mono.truely.61d68d72e`). Jump to the [Downloads](#downloads) section.

<!-- toc -->
**Contents**

1\. [Highlights](#highlights)<br>
&emsp;1.1\. [Localization: Catalogs and servers](#localization-catalogs-and-servers)<br>
&emsp;1.2\. [Localization: Locale channels and text insertion](#localization-locale-channels-and-text-insertion)<br>
&emsp;1.3\. [Editor: Localization editor](#editor-localization-editor)<br>
&emsp;1.4\. [Audio: Fades, crossfade and playlists](#audio-fades-crossfade-and-playlists)<br>
&emsp;1.5\. [Audio: Track information](#audio-track-information)<br>
&emsp;1.6\. [Audio: Subtitles](#audio-subtitles)<br>
&emsp;1.7\. [Data: File manifests](#data-file-manifests)<br>
&emsp;1.8\. [Data: Data file inspector](#data-data-file-inspector)<br>
&emsp;1.9\. [Core: System fonts](#core-system-fonts)<br>
&emsp;1.10\. [Core: Typed resource loader virtuals](#core-typed-resource-loader-virtuals)<br>
&emsp;1.11\. [And more!](#and-more)<br>
2\. [Upgrade notes](#upgrade-notes)<br>
3\. [Measurements](#measurements)<br>
4\. [Changelog](#changelog)<br>
5\. [Downloads](#downloads)<br>
6\. [Bug reports](#bug-reports)
<!-- /toc -->

## Highlights

### Localization: Catalogs and servers

Godot keeps translated text in one `Translation` resource per locale, with every string stored on its own. A catalog holds all locales of a file together: text and resource catalogs in text formats and in a binary per-locale format. 64 bytes per text instead of about 380, and 12 locales load in 8 ms instead of 2.5 s. `TextLocalizationServer` answers lookups with one hash and one array read and plugs into `tr()`; `ResourceLocalizationServer` maps resource paths to localized ones and relocalizes in the background. Use `LocalizationCatalog` resources and the `tr()` you already call.

![A localized label in the Inspector.](images/Whats-New/0.2.0/localized-text.png)

Wiki: [Localization-Catalogs](Localization-Catalogs), [Text-Localization](Text-Localization), [Localization](Localization)  
Issue: [#341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/341), [#343](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/343), [#344](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/344)  
PR: [#350](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/350), [#351](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/351), [#355](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/355)

### Localization: Locale channels and text insertion

A game needs separate languages for the interface, the voice and the subtitles, and texts with values inside ("Greetings, {player_name}!"). Locale channels on `TranslationServer` hold one locale per channel; catalogs can be listed in a `FilesManifest`. `TextInsertionServer` fills placeholders from values, `Callable` providers and modifiers, and `LocalizedText` gives controls and code the translated text with inserted values; 1,000 bound labels switch locale in 40 ms. Set the channels in `LanguageSettings`; use `LocalizedText` on a control.

Wiki: [Locale-Channels](Locale-Channels), [Text-Insertion](Text-Insertion), [Localized-Text](Localized-Text)  
Issue: [#357](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/357), [#342](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/342), [#345](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/345)  
PR: [#358](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/358), [#359](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/359), [#349](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/349), [#364](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/364)

### Editor: Localization editor

Catalogs were files without a view. The Inspector shows a catalog with checks, a table dock edits keys and locales, and data formats can be imported, validated and exported to PO. Missing translations are marked in the table. Open a catalog resource in the Inspector.

Wiki: [Localization-Editor](Localization-Editor)  
Issue: [#346](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/346)  
PR: [#369](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/369)

### Audio: Fades, crossfade and playlists

Changing music with `AudioStreamPlayer` meant writing tweens by hand. The player now fades in and out, crossfades to the next stream, and a playlist reports track info and signals through a typed playlist API. The Inspector rows of a playlist show the track title or the file name. Call the fade methods of `AudioStreamPlayer`.

![The Inspector of an AudioStreamPlayer with a Subtitle Path property.](images/Whats-New/0.2.0/audio-player-fades.png)

Wiki: [Audio-Player-Fades-And-Playlists](Audio-Player-Fades-And-Playlists)  
Issue: [#362](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/362)  
PR: [#368](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/368), [#374](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/374)

### Audio: Track information

Music files carry a title, artist and cover, but Godot ignores the tags. Every `AudioStream` now has this information, read from MP3, WAV, Ogg and Opus tags, and the Inspector shows it with the stream format under the waveform. Read the `AudioStream` properties in code.

![The Inspector of a WAV file with track, release, artwork and notes sections.](images/Whats-New/0.2.0/track-information.png)

Wiki: [Audio-Track-Information](Audio-Track-Information)  
Issue: [#363](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/363)  
PR: [#372](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/372), [#377](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/377), [#382](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/382)

### Audio: Subtitles

Subtitles had no place on a stream. `subtitle_path` on streams and players, an import option and sidecar files connect a stream to its subtitle file, and `SubtitlePlayer` follows its audio player. Set `subtitle_path` on an `AudioStreamPlayer`.

![The Inspector of a subtitle file with a table of segments.](images/Whats-New/0.2.0/subtitle-table.png)

Wiki: [Subtitles](Subtitles)  
Issue: [#322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/322)  
PR: [#378](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/378)

### Data: File manifests

A list of files in an `Array` has no defined order and no wildcards. `FilesManifest` loads in a defined order, accepts wildcard folders and has an Inspector with *move up* and *move down* per list. Folder entries are sorted by full path. Create a `FilesManifest` resource.

![The Inspector of a files manifest with move up and down buttons.](images/Whats-New/0.2.0/manifest-order.png)

Wiki: [File-Manifests](File-Manifests)  
Issue: [#354](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/354)  
PR: [#356](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/356)

### Data: Data file inspector

Opening a JSON or CSV file in the Inspector showed nested `Array` editors. The Inspector now previews data files as a table or a tree. Select a data file in the FileSystem.

![A JSON file as text and as a table in the bottom panel.](images/Whats-New/0.2.0/data-file-inspector.png)

Wiki: [Data-File-Inspector](Data-File-Inspector)  
Issue: [#361](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/361)  
PR: [#366](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/366)

### Core: System fonts

Fonts installed on the computer could only be reached through `SystemFont` names. `SystemFont.find()` and `find_first()` look a font up, and `sysfont://` paths work with `ResourceLoader`. Load `sysfont://<name>`.

![The Inspector of a system font.](images/Whats-New/0.2.0/system-font.png)

Wiki: [Font-Files](Font-Files)  
Issue: [#365](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/365)  
PR: [#370](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/370)

### Core: Typed resource loader virtuals

`ResourceFormatLoader` and `ResourceFormatSaver` took plain integers for cache mode and saver flags. The virtuals now use the typed `CacheMode` and `SaverFlags` (with compat; the `int` signatures of `_load` and `_save` stay). Override the virtuals as before.

Wiki: [Resource-Paths](Resource-Paths)  
Issue: [#367](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/367)  
PR: [#371](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/371), [#373](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/373)

### And more!

- Build: Release files are named `..._windows-x86_64[_dotnet].zip` and `..._export-templates[_dotnet].tpz` ([#337](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/337)).
- Build: The release workflow updates an existing release post, publishes from an earlier run and adds macOS later ([#334](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/334)).
- Settings: [Language-Settings](Language-Settings) no longer ignores locales that only exist in localization catalogs ([#352](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/352)).
- Core: GCC range-for fixes in tests; `AudioServer` frees playback nodes at shutdown ([#375](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/375)).
- Core: Godot pull requests carried: Opus audio godotengine/godot#117921 ([#195](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/195)), WebM video (VP9) godotengine/godot#119299 ([#196](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/196)).

## Upgrade notes

- `TranslationServer` text methods (`add_translation`, `translate`, ...) are deprecated in favour of `TextLocalizationServer`; the locale API stays. [Text-Localization](Text-Localization) ([#339](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/339), [#357](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/357))
- `translation_remaps` is superseded by `ResourceLocalizationServer` (still read). [Localization](Localization) ([#344](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/344))
- `FilesManifest`: files of a folder entry are sorted by full path, subfolders mixed in. [File-Manifests](File-Manifests) ([#354](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/354))
- Release files use new names, see [Releases](Releases) ([#337](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/337)).

## Measurements

- Localization: 64 bytes per text instead of ~380; 12 locales load in 8 ms instead of 2.5 s. (#341)
- Localization lookups: one hash and one array read, up to 88× faster than Godot's `tr()`. (#343, #357)
- 1,000 bound labels switch locale in 40 ms. (#345)
- Numbers as stated in the 0.2.1 release post; machine and build type are not recorded there.

## Changelog

**18 issues** were closed with **30 pull requests** for this release. Full list: [truely-v0.1.0-godot4.8-beta5...truely-v0.2.0-godot4.8-beta5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/compare/truely-v0.1.0-godot4.8-beta5...truely-v0.2.0-godot4.8-beta5).

## Downloads

Files are on the [Releases page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases); the file names are explained on the [Releases](Releases) wiki page.

## Bug reports

Please report problems on the [issues page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues).

← [Version 0.1.0](Whats-New-0.1.0) · [Version 0.2.1](Whats-New-0.2.1) →
