# What's New in Truely 0.2.1

*2026-11-28 · Godot 4.8 RC 1 · commit [`f5b22b58ed`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/f5b22b58ed)*

![A flow graph in the Flow Graph editor with a frame around two custom nodes.](images/Whats-New/0.2.1/cover-flow-graph.png)

Truely 0.2.1 moves to Godot 4.8 RC 1 and fixes what a full UI/UX playtest of every editor feature found, once by hand and once with scripted editor sessions ([#389](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/389)). `Engine.get_version_info()["truely_version"]` returns `0.2.1`. Jump to the [Downloads](#downloads) section.

<!-- toc -->
**Contents**

1\. [Highlights](#highlights)<br>
&emsp;1.1\. [Build: Godot 4.8 RC 1](#build-godot-48-rc-1)<br>
&emsp;1.2\. [Editor: Flow graphs](#editor-flow-graphs)<br>
&emsp;1.3\. [Editor: Data files](#editor-data-files)<br>
&emsp;1.4\. [Editor: Packs, SQLite and manifests](#editor-packs-sqlite-and-manifests)<br>
&emsp;1.5\. [Editor: Media, 2D, settings and input](#editor-media-2d-settings-and-input)<br>
&emsp;1.6\. [And more!](#and-more)<br>
2\. [Upgrade notes](#upgrade-notes)<br>
3\. [Changelog](#changelog)<br>
4\. [Downloads](#downloads)<br>
5\. [Bug reports](#bug-reports)
<!-- /toc -->

## Highlights

### Build: Godot 4.8 RC 1

The 0.2.0 release was built on Godot 4.8 beta 5. The base is now RC 1, with the carried Opus and WebM pull requests. The editor shows `Truely v0.2.1 (Godot v4.8.rc1)`, without the build name twice. Read the version with `Engine.get_version_info()`.

Wiki: [Opus-Audio](Opus-Audio), [WebM-Video](WebM-Video)  
Issue: [#265](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/265)

### Editor: Flow graphs

Frames in the Flow Graph editor kept an old title or color and did not fit their nodes, and every property of a node was its own undo step. Frames now update when title or color change and fit their nodes, a node edit is one undo step, and *Detach from Frame* removes a node from a frame. The debugger releases *Follow* after the run, labels playbacks readably and highlights the subgraph node. Open a `FlowGraph` in the bottom panel.

![The Flow Graph debugger following a playback; the waiting node is highlighted.](images/Whats-New/0.2.1/flow-graph-debugger.png)

Wiki: [Flow-Graph-Editor](Flow-Graph-Editor), [Flow-Graph-Debugger](Flow-Graph-Debugger)  
Issue: [#257](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/257), [#276](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/276), [#396](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/396), [#400](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/400), [#401](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/401)  
PR: [#417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/417), [#418](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/418)

### Editor: Data files

The CSV table froze on large files and a wide paste could lose data. The table now clips pasted blocks to the table and keeps all data. Data CSVs import as *CSV Dataset*; `.tsv` and `.cfg` (INI) files are recognized; XML, JSON, TOML and YAML save and indent correctly. In the Localization editor, catalogs saved as CSV are written in place, marked and converted catalogs work without a restart, and the table stays open and shows live issues, plural forms and invalid locales. Open a CSV file in the FileSystem.

![A CSV table with a schema and a row with invalid values marked in red.](images/Whats-New/0.2.1/csv-table.png)

![A catalog table with a missing translation marked in red.](images/Whats-New/0.2.1/localization-table.png)

Wiki: [Data-File-Inspector](Data-File-Inspector), [CSV](CSV), [Data-Schemas](Data-Schemas), [Localization-Editor](Localization-Editor)  
Issue: [#278](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/278), [#279](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/279), [#346](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/346), [#361](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/361), [#387](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/387), [#391](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/391), [#392](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/392), [#393](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/393), [#394](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/394), [#395](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/395), [#402](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/402), [#403](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/403)  
PR: [#417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/417), [#418](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/418)

### Editor: Packs, SQLite and manifests

Build dialogs of pack and SQLite tools opened too small. They open at a normal size, SQLite offers `.db` and `.sqlite`, manifest rows and pack sources survive edits and moves, and `streaming://` is read-only in exported games. Open the pack or SQLite dialog as before.

Wiki: [PCK-Packages](PCK-Packages), [SQLite](SQLite), [File-Manifests](File-Manifests)  
Issue: [#85](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/85), [#88](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/88), [#388](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/388), [#390](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/390), [#409](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/409)  
PR: [#417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/417), [#418](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/418)

### Editor: Media, 2D, settings and input

The Subtitles, Audio and Sprite Sheet editors are fixed, and the sheet fits the dock when it opens. TileSet coordinate axes convert in one undo step and performance profiles get pickers. Settings resources save in their own formats and the defaults setting has a file picker. The `InputAction` Inspector adds events and reads them from the InputMap. Open the editors as before.

Wiki: [Subtitles](Subtitles), [Audio-Files](Audio-Files), [Sprite-Sheet](Sprite-Sheet), [TileSet-Coordinate-Axes](TileSet-Coordinate-Axes), [Settings-Servers](Settings-Servers), [Input-Map-Settings](Input-Map-Settings)  
Issue: [#398](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/398), [#404](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/404), [#410](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/410), [#411](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/411), [#412](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/412), [#413](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/413)  
PR: [#417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/417), [#418](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/418)

### And more!

- Core: Path prefixes with underscores work, see [Path-Prefixes](Path-Prefixes) ([#385](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/385)).
- Localization: plural forms of `LocalizedText` work, see [Localized-Text](Localized-Text) ([#386](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/386)).
- Localization: no crash on quit with text-insertion providers, see [Text-Insertion](Text-Insertion) ([#388](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/388)).
- Editor: no warnings at editor start ([#416](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/416)).
- Docs: test project folders per wiki guide with Example and Test ([#384](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/384)).

## Upgrade notes

- `streaming://` (and every read-only path prefix) refuses writes through `FileAccess` and the static `DirAccess` methods with `ERR_FILE_NO_PERMISSION`; in the editor the source folder stays writable. [Streaming-Assets](Streaming-Assets) ([#88](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/88))
- A CSV row wider than its header gets empty header names when saved (`name,hp,,`), so the file always loads again. [CSV](CSV) ([#279](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/279))
- CSV files without locale columns import as *CSV Dataset* (a `CSV` resource) instead of *CSV Translation*. [CSV](CSV) ([#393](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/393))
- INI also loads and saves `.cfg` files. [INI](INI) ([#392](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/392))

## Changelog

**32 issues** were closed with **3 pull requests** (plus 58 direct commits) for this release. Full list: [truely-v0.2.0-godot4.8-beta5...f5b22b58ed](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/compare/truely-v0.2.0-godot4.8-beta5...f5b22b58ed).

## Downloads

Files are on the [Releases page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases); the file names are explained on the [Releases](Releases) wiki page.

## Bug reports

Please report problems on the [issues page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues).

← [Version 0.2.0](Whats-New-0.2.0) · [Version 0.2.2](Whats-New-0.2.2) →
