# What's New in Truely 0.3.0

*2026-12-08 · Godot 4.8 RC 2 · commit [`6a583e7118`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/6a583e7118) · [Release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-v0.3.0-godot4.8-rc2)*

![Data Tables dock with a localization catalog open in the editor.](images/Whats-New/0.3.0/cover.png)

Truely 0.3.0 adds an HTTP server, threaded saving, data tables with new docks, cutscenes and console commands, and removes copies from arrays and packed data. It is based on Godot 4.8 RC 2. `Engine.get_version_info()["truely_version"]` returns `0.3.0`.

Jump to the [Downloads](#downloads) section.

<!-- toc -->
**Contents**

1\. [Highlights](#highlights)<br>
&emsp;1.1\. [Networking: HTTP server](#networking-http-server)<br>
&emsp;1.2\. [Core: Threaded saving](#core-threaded-saving)<br>
&emsp;1.3\. [Core: Packed array views (C#)](#core-packed-array-views-c)<br>
&emsp;1.4\. [Core: Array capacity](#core-array-capacity)<br>
&emsp;1.5\. [Core: Batched ray queries](#core-batched-ray-queries)<br>
&emsp;1.6\. [2D: Rendering performance](#2d-rendering-performance)<br>
&emsp;1.7\. [Data: Data tables](#data-data-tables)<br>
&emsp;1.8\. [Editor: Data docks](#editor-data-docks)<br>
&emsp;1.9\. [Game: Cutscenes and dialogue speakers](#game-cutscenes-and-dialogue-speakers)<br>
&emsp;1.10\. [Game: Load requests](#game-load-requests)<br>
&emsp;1.11\. [Game: Console commands](#game-console-commands)<br>
&emsp;1.12\. [Game: Statistics and achievements](#game-statistics-and-achievements)<br>
&emsp;1.13\. [GUI: Mask2D](#gui-mask2d)<br>
&emsp;1.14\. [GUI: FlexContainer](#gui-flexcontainer)<br>
&emsp;1.15\. [Audio: AudioDeviceOptionButton](#audio-audiodeviceoptionbutton)<br>
&emsp;1.16\. [Core: CallableServer](#core-callableserver)<br>
&emsp;1.17\. [And more!](#and-more)<br>
2\. [Upgrade notes](#upgrade-notes)<br>
3\. [Measurements](#measurements)<br>
4\. [Changelog](#changelog)<br>
5\. [Downloads](#downloads)<br>
6\. [Bug reports](#bug-reports)
<!-- /toc -->

## Highlights

### Networking: HTTP server

Games and tools had no way to answer HTTP requests from inside the engine. `HTTPServer`, `HTTPServerRequest` and `HTTPServerResponse` now serve requests with HTTPS, keep-alive, connection limits per address and file serving. The longest frame while sending 8 MiB is 17 ms (expected below 100 ms). Create an `HTTPServer` node and connect its request signal.

Wiki: [HTTP server](HTTP-Server)  
Issue: [#671](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/671)  
PR: [#698](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/698), [#726](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/726)

### Core: Threaded saving

Saving a large resource blocked the main thread. A `SaveRequest` now saves in a thread; `FileAccess` can also write to a growable memory buffer, and a file replace keeps the old file when it fails.

Wiki: [Threaded saving](Threaded-Saving)  
Issue: [#668](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/668), [#691](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/691)  
PR: [#701](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/701), [#700](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/700)

### Core: Packed array views (C#)

Reading a packed array from C# copied it on every call. Read-only views now expose packed arrays, `Image` data and the MultiMesh buffer without a copy per call.

Wiki: [Packed array views](Packed-Array-Views)  
Issue: [#670](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/670)  
PR: [#693](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/693), [#703](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/703), [#705](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/705)

### Core: Array capacity

Growing an array in a loop reallocates repeatedly. Array, typed Array and the Packed arrays now have `get_capacity()`, `reserve()` and `trim_excess()`, and `Array.with_capacity()` creates an array with space reserved.

Wiki: [Array capacity](Array-Capacity)  
Issue: [#661](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/661), [#662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/662)  
PR: [#663](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/663), [#725](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/725)

### Core: Batched ray queries

One physics ray per call is slow for many rays. `intersect_rays_into()` runs a batch in 2D and 3D and writes the results into a buffer you provide.

Wiki: [Batched ray queries](Physics-Intersect-Rays)  
Issue: [#669](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/669)  
PR: [#697](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/697), [#707](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/707)

### 2D: Rendering performance

Off-screen canvas commands were still recorded and items were culled only after Y-sort. Both are now skipped early; tiles with Y-sort drop from 9.03 to 4.55 ms render CPU (Forward+, Ryzen 9 9900X, RTX 3080). No setting is needed.

Wiki: [2D rendering](2D-Rendering-Performance)  
Issue: [#620](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/620)  
PR: [#625](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/625)

### Data: Data tables

Each data format had its own way to read rows. `DataTable` v2 works for every data format, adds the `.gdtable` file, `DataTableView` for large tables, C# `DataTableRows<T>` and tables of nodes. Data files load up to 10× faster.

![A large table opened read-write in the Data Tables dock.](images/Whats-New/0.3.0/large-table.png)

Wiki: [Data tables](Data-Tables)  
Issue: [#478](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/478), [#480](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/480), [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537), [#553](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/553), [#591](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/591), [#614](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/614)  
PR: [#606](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/606)

### Editor: Data docks

Data files could only be edited as text. The Data Tables, Database, Dataset and Data Tree docks are built on [`DataGrid`](Data-Grid); the Data Tree dock replaces the INI dock. Open a data file in the editor to use them.

![The Data Tables dock showing a JSON file with two tables.](images/Whats-New/0.3.0/data-dock.png)
![The Data Tree dock.](images/Whats-New/0.3.0/data-tree.png)
![The Dataset dock.](images/Whats-New/0.3.0/dataset.png)

Wiki: [Data docks](Data-Docks)  
Issue: [#437](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/437), [#436](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/436)  
PR: [#518](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/518)

### Game: Cutscenes and dialogue speakers

`Cutscene` and `CutscenePlayer` play flow nodes for cutscenes and animations. Speakers carry names, portraits, colors and TTS personas.

![A flow graph in the dock for a shop dialogue.](images/Whats-New/0.3.0/cutscene.png)

Wiki: [Cutscenes and dialogue speakers](Dialogue-And-Cutscenes)  
Issue: [#486](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/486), [#483](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/483)

### Game: Load requests

Loading resources, manifests, preloads and custom steps each reported progress separately. A load request combines them into one progress, and `TransitionScreen` uses it.

![A loading screen driven by a load request.](images/Whats-New/0.3.0/loading-screen.png)

Wiki: [Load requests](Load-Requests)  
Issue: [#488](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/488)  
PR: [#515](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/515)

### Game: Console commands

`CommandServer`, `CommandLine` and `CommandConsole` register and run commands with typed arguments, help and Tab completion, plus cheat codes.

![The in-game console after /help with Tab completion for /emote.](images/Whats-New/0.3.0/console.png)

Wiki: [Console commands](Commands)  
Issue: [#645](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/645)  
PR: [#658](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/658)

### Game: Statistics and achievements

`StatisticsServer` counts values over time and `AchievementsServer` unlocks achievements from them.

![The statistics view.](images/Whats-New/0.3.0/statistics.png)
![The achievements controls popup.](images/Whats-New/0.3.0/achievements.png)

Wiki: [Statistics](Statistics), [Achievements](Achievements)  
Issue: [#651](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/651), [#659](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/659)  
PR: [#660](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/660)

### GUI: Mask2D

`Mask2D` clips its children to a shape.

![Mask2D modes side by side.](images/Whats-New/0.3.0/mask2d.png)

Wiki: [Mask2D](Mask2D)  
Issue: [#627](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/627)

### GUI: FlexContainer

`FlexContainer` lays out children in rows that wrap and shrink, like CSS flexbox.

![FlexContainer wrapping and shrinking children in the 2D viewport.](images/Whats-New/0.3.0/flex-container.png)

Wiki: [FlexContainer](Flex-Container)  
Issue: [#473](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/473)

### Audio: AudioDeviceOptionButton

`AudioDeviceOptionButton` lists output or input devices and stores the choice in `AudioDeviceSettings`.

![AudioDeviceSettings in the Inspector.](images/Whats-New/0.3.0/audio-device.png)

Wiki: [AudioDeviceOptionButton](Audio-Device-Option-Button)  
PR: [#564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

### Core: CallableServer

`CallableServer` registers named callables that scripts and resources call by name.

Wiki: [CallableServer](Callable-Server)  
Issue: [#599](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/599)

### And more!

- Build: Release builds for all platforms and architectures like a Godot release ([#419](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/419), [#475](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/475)).
- Build: Test project split into `guides/` and `unit-tests/<feature>/` ([#695](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/695)).
- Build: Wiki pages embed code lines from the repository ([#522](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/522), [#523](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/523)).
- Build: Godot 4.8 RC 2 merged (0.2.2: RC 1).
- C#: `Variant` finalizer crash at quit fixed; pending finalizers run before Godot shuts down ([#711](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/711), [#724](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/724)).
- Editor: `--import` crash at exit fixed ([#121](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/121), [#727](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/727)).
- Editor: No `draw` disconnect error after freeing an inspected Control ([#548](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/548)).
- Editor: The speaker inspector plugin no longer crashes for editors without an object ([#501](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/501)).
- Core: A typed `Ref` argument rejects an object of the wrong class ([#621](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/621), [#626](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/626)).
- Core: Load tokens are freed at exit ([#488](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/488)).
- GUI: A local that shadowed the OptionButton popup is renamed ([#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500), [#672](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/672)).

## Upgrade notes

- `capacity` is no longer a member of Array or the Packed arrays: use `get_capacity()` (C#: `Capacity` property). (#661, #662, #725)
- The `Array(n)` capacity constructor is replaced by `Array.with_capacity()` / `with_capacity_typed()` (C#: `WithCapacity()`). ([#725](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/725))
- Settings classes and other APIs are renamed without container words; scripts must use the new names ([#499](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/499), [#635](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/635)):
  - `AudioBusSettings` → `AudioBusSetting` (one bus), `AudioBusListSettings` → `AudioBusSettings`; the same pattern for TTS persona and input map settings.
  - `ListSettingsServer` → `RecordSettingsServer`, `InputIconSet` → `InputIconTheme`, `*_vector` → `*_direction`.
  - `create_from_dictionary` → `create_from_data`, `get_row_as_dictionary` → `get_row_values`; the deprecated `preload_lists`, `preload_from_list` and `execute_list` are removed.
- `DataTable*` renames with `DataTable` v2. ([#478](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/478))
- Enum names lose their C# `Enum` suffix. ([#559](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/559), [#561](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/561))
- Serializer internals are private. ([#612](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/612))
- The INI dock is replaced by the Data Tree dock; the SQLite table dialog by the Database dock. ([#518](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/518), [#437](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/437))

## Measurements

- HTTP server: longest frame while sending 8 MiB 17 ms (expected below 100 ms).
- 2D rendering: tiles with Y-sort 9.03 → 4.55 ms render CPU (Forward+, Ryzen 9 9900X, RTX 3080).
- Data files load up to 10× faster (see [Data Tables](Data-Tables)).
- The HTTP and data-file numbers are as stated in the 0.3.0 release post, without machine or build type; the Y-sort numbers name the machine there.

## Changelog

**154 issues** were closed with **131 pull requests** for this release (since 0.2.2). Full range: [truely-v0.2.2-godot4.8-rc1...truely-v0.3.0-godot4.8-rc2](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/compare/truely-v0.2.2-godot4.8-rc1...truely-v0.3.0-godot4.8-rc2).

## Downloads

Download the files from the [release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-v0.3.0-godot4.8-rc2); the [Releases](Releases) page explains the file names.

## Bug reports

Report bugs on the [issues page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues).

← [Version 0.2.2](Whats-New-0.2.2) · [Version 0.3.1](Whats-New-0.3.1) →
