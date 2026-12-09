# What's New in 0.2.1

Only the changes of 0.2.1 since [0.2.0](Whats-New-0.2.0): the move to Godot 4.8 RC 1 and the fixes of a full UI/UX playtest of every editor feature, once by hand and once with scripted editor sessions ([#389](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/389)).

- **Godot base:** Godot 4.8 RC 1 (0.2.0: beta 5), commit [`f5b22b58ed`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/f5b22b58ed).
- **Truely version:** `Engine.get_version_info()["truely_version"]` returns `0.2.1`; the editor shows `Truely v0.2.1 (Godot v4.8.rc1)`, without the build name twice.
- **Versions:** Previous: [0.2.0](Whats-New-0.2.0) · Next: [0.2.2](Whats-New-0.2.2) · all versions in the [Features overview](Features-Overview).
- Symbols: ✨ new · 🔧 improved · 🐛 fixed · ⚠️ breaking · 🧪 experimental · 🛠️ editor · 📦 build/release.

<!-- toc -->
**Contents**

1\. [Upgrade notes](#upgrade-notes)<br>
2\. [What's new](#whats-new)<br>
&emsp;2.1\. [Build](#build)<br>
&emsp;2.2\. [Editor: flow graphs](#editor-flow-graphs)<br>
&emsp;2.3\. [Editor: data files](#editor-data-files)<br>
&emsp;2.4\. [Editor: packs, SQLite, manifests](#editor-packs-sqlite-manifests)<br>
&emsp;2.5\. [Editor: media and 2D](#editor-media-and-2d)<br>
&emsp;2.6\. [Editor: settings and input](#editor-settings-and-input)<br>
3\. [Fixes](#fixes)
<!-- /toc -->

## Upgrade notes

- ⚠️ `streaming://` (and every read-only path prefix) refuses writes through `FileAccess` and the static `DirAccess` methods with `ERR_FILE_NO_PERMISSION`; in the editor the source folder stays writable. [Streaming-Assets](Streaming-Assets) (#88)
- ⚠️ A CSV row wider than its header gets empty header names when saved (`name,hp,,`), so the file always loads again. [CSV](CSV) (#279)
- ⚠️ CSV files without locale columns import as *CSV Dataset* (a `CSV` resource) instead of *CSV Translation*. [CSV](CSV) (#393)
- ⚠️ INI also loads and saves `.cfg` files. [INI](INI) (#392)

## What's new

### Build

- 📦 Godot 4.8 RC 1 as the base, with the carried Opus and WebM pull requests ([Opus-Audio](Opus-Audio), [WebM-Video](WebM-Video)). The editor shows the version without the build name twice. (#265)

### Editor: flow graphs

- 🛠️ [Flow-Graph-Editor](Flow-Graph-Editor): frames update when their title or color changes and fit their nodes; one undo step per node edit; *Detach from Frame*. (#257, #276, #396, #400, #401)
- 🛠️ [Flow-Graph-Debugger](Flow-Graph-Debugger): releases *Follow* after the run, labels playbacks readably and highlights the subgraph node.

### Editor: data files

- 🛠️ [Data-File-Inspector](Data-File-Inspector) and [CSV](CSV): the CSV table no longer freezes, clips pasted blocks to the table and never loses data on a wide paste. (#279, #278, #361)
- 🛠️ Data CSVs import as *CSV Dataset*; `.tsv` and `.cfg` (INI) are recognized; XML, JSON, TOML and YAML save and indent correctly: [Data-Schemas](Data-Schemas). (#387, #392–#395, #402)
- 🛠️ [Localization-Editor](Localization-Editor): catalogs saved as CSV are written in place; marked and converted catalogs work without a restart; the table stays open and shows live issues, plural forms and invalid locales. (#346, #391, #403)

### Editor: packs, SQLite, manifests

- 🛠️ [PCK-Packages](PCK-Packages), [SQLite](SQLite) and [File-Manifests](File-Manifests): build dialogs open at a normal size; SQLite offers `.db` and `.sqlite`; manifest rows and pack sources survive edits and moves; `streaming://` is read-only in exported games. (#85, #88, #388, #390, #409)

### Editor: media and 2D

- 🛠️ [Subtitles](Subtitles), [Audio-Files](Audio-Files) and [Sprite-Sheet](Sprite-Sheet) editors fixed; the sheet fits the dock when it opens. (#410–#413)
- 🛠️ [TileSet-Coordinate-Axes](TileSet-Coordinate-Axes): axes convert in one undo step; performance profiles get pickers.

### Editor: settings and input

- 🛠️ [Settings-Servers](Settings-Servers): settings resources save in their own formats; the defaults setting has a file picker. (#398, #404)
- 🛠️ [Input-Map-Settings](Input-Map-Settings): the `InputAction` inspector adds events and reads them from the InputMap.

## Fixes

- 🐛 Path prefixes with underscores work ([Path-Prefixes](Path-Prefixes)). (#385)
- 🐛 Plural forms of `LocalizedText` ([Localized-Text](Localized-Text)). (#386)
- 🐛 No crash on quit with text-insertion providers ([Text-Insertion](Text-Insertion)). (#388)
- 🐛 No warnings at editor start. (#416)
