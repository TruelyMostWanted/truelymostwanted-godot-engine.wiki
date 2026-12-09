# What's New in 0.3.0

Only the changes of 0.3.0 since [0.2.2](Whats-New-0.2.2): 121 merged pull requests, mostly the HTTP server, data tables and docks, threaded saving, C# views and array capacity.

- **Godot base:** Godot 4.8 RC 2 (0.2.2: RC 1), commit [`6a583e7118`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/6a583e7118).
- **Truely version:** `Engine.get_version_info()["truely_version"]` returns `0.3.0`.
- **Release post:** [Truely v0.3.0 (Godot 4.8 RC 2)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-v0.3.0-godot4.8-rc2).
- **Versions:** Previous: [0.2.2](Whats-New-0.2.2) · Next: [0.3.1](Whats-New-0.3.1) · all versions in the [Features overview](Features-Overview).
- Symbols: ✨ new · 🔧 improved · 🐛 fixed · ⚠️ breaking · 🧪 experimental · 🛠️ editor · 📦 build/release.

<!-- toc -->
**Contents**

1\. [Upgrade notes](#upgrade-notes)<br>
2\. [What's new](#whats-new)<br>
&emsp;2.1\. [Core, files and performance](#core-files-and-performance)<br>
&emsp;2.2\. [Data](#data)<br>
&emsp;2.3\. [Game systems and UI](#game-systems-and-ui)<br>
3\. [Build and release](#build-and-release)<br>
4\. [Fixes](#fixes)<br>
5\. [Measurements](#measurements)
<!-- /toc -->

## Upgrade notes

- ⚠️ `capacity` is no longer a member of Array or the Packed arrays: use `get_capacity()` (C#: `Capacity` property). (#661, #662, #725)
- ⚠️ The `Array(n)` capacity constructor is replaced by `Array.with_capacity()` / `with_capacity_typed()` (C#: `WithCapacity()`). (#725)
- ⚠️ Settings classes and other APIs are renamed without container words; scripts must use the new names (#499, #635):
  - `AudioBusSettings` → `AudioBusSetting` (one bus), `AudioBusListSettings` → `AudioBusSettings`; the same pattern for TTS persona and input map settings.
  - `ListSettingsServer` → `RecordSettingsServer`, `InputIconSet` → `InputIconTheme`, `*_vector` → `*_direction`.
  - `create_from_dictionary` → `create_from_data`, `get_row_as_dictionary` → `get_row_values`; the deprecated `preload_lists`, `preload_from_list` and `execute_list` are removed.
- ⚠️ `DataTable*` renames with `DataTable` v2. (#478)
- ⚠️ Enum names lose their C# `Enum` suffix. (#559, #561)
- ⚠️ Serializer internals are private. (#612)
- ⚠️ The INI dock is replaced by the Data Tree dock; the SQLite table dialog by the Database dock. (#518, #437)

## What's new

### Core, files and performance

- ✨ **[HTTP server](HTTP-Server)**: `HTTPServer`, `HTTPServerRequest`, `HTTPServerResponse`; HTTPS, keep-alive, connection limits per address and file serving. Longest frame while sending 8 MiB: 17 ms (expected below 100 ms). (#671, #698, #726)
- ✨ **[Threaded saving](Threaded-Saving)**: save resources in a thread through a `SaveRequest`; growable in-memory `FileAccess` and a safe file replace. (#668, #701, #691, #700)
- ✨ **[Packed array views](Packed-Array-Views)** (C#): read-only views of packed arrays, `Image` data and the MultiMesh buffer without a copy per call. (#670, #693, #703, #705)
- ✨ **[Array capacity](Array-Capacity)**: `get_capacity()`, `reserve()`, `trim_excess()` on Array, typed Array and Packed arrays; `Array.with_capacity()`. (#661, #662, #725)
- ✨ **[Batched ray queries](Physics-Intersect-Rays)**: `intersect_rays_into()` in 2D and 3D. (#669, #697, #707)
- 🔧 **[2D rendering](2D-Rendering-Performance)**: off-screen canvas commands are skipped and items culled before Y-sort; tiles with Y-sort 9.03 → 4.55 ms render CPU (Forward+, Ryzen 9 9900X, RTX 3080). (#620, #625)

### Data

- ✨ **[Data tables](Data-Tables)**: `DataTable` v2 for every data format, `.gdtable`, `DataTableView` for large tables, C# `DataTableRows<T>`, tables of nodes; data files load up to 10× faster. (#478, #480, #537, #553, #591, #606, #614)
- 🛠️ **[Data docks](Data-Docks)**: Data Tables, Database, Dataset and Data Tree docks on [`DataGrid`](Data-Grid); the Data Tree dock replaces the INI dock. (#437, #436, #518)

### Game systems and UI

- ✨ **[Cutscenes and dialogue speakers](Dialogue-And-Cutscenes)**: `Cutscene`, `CutscenePlayer`, flow nodes for cutscenes and animations; speakers with names, portraits, colors and TTS personas. (#486, #483)
- ✨ **[Load requests](Load-Requests)**: one progress for resources, manifests, preloads and custom steps; `TransitionScreen` uses it. (#488, #515)
- ✨ **[Console commands](Commands)**: `CommandServer`, `CommandLine`, `CommandConsole`, cheat codes. (#645, #658)
- ✨ **[Statistics](Statistics)** and **[achievements](Achievements)**: `StatisticsServer` and `AchievementsServer`. (#651, #659, #660)
- ✨ **[Mask2D](Mask2D)**, **[FlexContainer](Flex-Container)**, **[AudioDeviceOptionButton](Audio-Device-Option-Button)**, **[CallableServer](Callable-Server)**. (#627, #473, #564, #599)

## Build and release

- 📦 Release builds for all platforms and architectures like a Godot release (#419, #475).
- 📦 Test project split into `guides/` (one code sample per feature) and `unit-tests/<feature>/` (#695).
- 📦 Wiki pages embed code lines from the repository (#522, #523).
- 📦 Godot 4.8 RC 2 merged (0.2.2: RC 1).

## Fixes

- 🐛 C# `Variant` finalizer crash at quit: pending finalizers run before Godot shuts down. (#711, #724)
- 🐛 `--import` crash at exit (EditorHelp deferred calls). (#121, #727)
- 🐛 No `draw` disconnect error after freeing an inspected Control. (#548)
- 🐛 The speaker inspector plugin no longer crashes for editors without an object. (#501)
- 🐛 A typed `Ref` argument rejects an object of the wrong class. (#621, #626)
- 🐛 Load tokens are freed at exit. (#488)
- 🐛 A local that shadowed the OptionButton popup is renamed. (#500, #672)

## Measurements

- HTTP server: longest frame while sending 8 MiB 17 ms (expected below 100 ms).
- 2D rendering: tiles with Y-sort 9.03 → 4.55 ms render CPU (Forward+, Ryzen 9 9900X, RTX 3080).
- Data files load up to 10× faster (see [Data-Tables](Data-Tables)).
- The HTTP and data-file numbers are as stated in the 0.3.0 release post, without machine or build type; the Y-sort numbers name the machine there.
