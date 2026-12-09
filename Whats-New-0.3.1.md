# What's New in 0.3.1

Only the changes of 0.3.1 since [0.3.0](Whats-New-0.3.0): audio waveforms and track information, array tables with resources, option buttons, HTTP request targets, user values, input icons and the move to Godot RC 3.

- **Godot base:** Godot 4.8 RC 3 (0.3.0: RC 2), commit [`fa7f69d190`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/fa7f69d190).
- **Truely version:** `Engine.get_version_info()["truely_version"]` returns `0.3.1`.
- **Release post:** [Truely 0.3.1 (Godot 4.8 RC 3)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-0.3.1-godot4.8-rc3).
- **Versions:** Previous: [0.3.0](Whats-New-0.3.0) · Next: none (latest) · all versions in the [Features overview](Features-Overview).
- Symbols: ✨ new · 🔧 improved · 🐛 fixed · ⚠️ breaking · 🧪 experimental · 🛠️ editor · 📦 build/release.

<!-- toc -->
**Contents**

1\. [Upgrade note](#upgrade-note)<br>
2\. [Changes](#changes)<br>
&emsp;2.1\. [Audio](#audio)<br>
&emsp;2.2\. [Data tables](#data-tables)<br>
&emsp;2.3\. [Settings and project settings](#settings-and-project-settings)<br>
&emsp;2.4\. [UI](#ui)<br>
&emsp;2.5\. [Input](#input)<br>
&emsp;2.6\. [Networking](#networking)<br>
&emsp;2.7\. [Tile maps](#tile-maps)<br>
&emsp;2.8\. [File formats](#file-formats)<br>
&emsp;2.9\. [Editor](#editor)<br>
3\. [Fixes](#fixes)<br>
4\. [Godot base](#godot-base)<br>
5\. [Measurements](#measurements)
<!-- /toc -->

## Upgrade note

- ⚠️ **Project settings renamed (#756):** our settings moved into Godot's section names with clear groups (for example `analytics/*` for statistics and achievements). Old names migrate automatically: they are read at load and moved on save. Check the [Project Settings of Truely](Project-Settings-Of-Truely) page for the new names.
- **`HTTPRequestTarget.accept_gzip` is now `gzip` (#100):** a three-way mode (`GZIP_MODE_INHERIT` takes the node's value). Saved targets with `accept_gzip` are read into `gzip` when they load; scripts that set `accept_gzip` need the new name.

## Changes

### Audio

- ✨ Track information (title, artist, album, cover, ...) on every `AudioStream`, shown as placeholders in the Import dock: [Audio-Track-Information](Audio-Track-Information) (#761, #363).
- ✨ `AudioWaveform`, `AudioWaveformData` and `AudioWaveformTexture` draw the waveform of a stream without editor code: [Audio-Waveform](Audio-Waveform) (#773, #749).
- ✨ Bus sliders for the audio bus settings: [Audio-Bus-Slider](Audio-Bus-Slider) (#778).

### Data tables

- ✨ Resources in array tables: sub-resources are written as records, external resources as paths, decided per column: [Data-Tables](Data-Tables) (#748, #772, #497).
- ✨ Statistics and Achievements open in the Data Table dock: [Statistics](Statistics) (#763, #638).
- ✨ Localization catalogs and insertion values open as data tables: [Localization-Catalogs](Localization-Catalogs) (#766, #531).
- 🔧 A drop outside the cells of a data table adds a row: [Data-Table-Grid](Data-Table-Grid) (#766).

### Settings and project settings

- ✨ `UserValuesServer` keeps small values between runs, such as a seen tutorial or a high score, in `user://user_values.bin`: [User-Values](User-Values) (#776, #759).
- ✨ Option buttons for GPU, window, action and voice pickers, input devices, screens and resolutions: [Device-Option-Buttons](Device-Option-Buttons) (#774, #750).
- 🔧 A common `Settings` base class for all settings domains: [Settings-Servers](Settings-Servers) (#775, #751).
- 🔧 Project settings in Godot's sections, with Localization and Preloads tabs: [Project-Settings-Of-Truely](Project-Settings-Of-Truely), [Startup-Preloads](Startup-Preloads) (#756, #757, #754).

### UI

- ✨ Splash and loading screen templates that look like the boot splash, created from Project > Tools: [Scene-Transitions](Scene-Transitions) (#768, #440).
- ✨ Dialogue lines can point to a subtitle file and are spoken per segment with the speaker's voice: [Dialogue-And-Cutscenes](Dialogue-And-Cutscenes) (#771, #468).

### Input

- ✨ `InputIconSet` and `InputIconServer` return the icon of an `InputEvent` per key, mouse button, gamepad button and axis: [Input-Icons](Input-Icons) (#769, #198).

### Networking

- ✨ `HTTPRequestTarget` describes one request as an editable resource; `HTTPResponse` is the typed result: [HTTP-Requests](HTTP-Requests) (#767, #100).
- 🔧 [Callable-Server](Callable-Server): `CallableServer`, `NamedCall` and `CallableButton` get a documentation and API polish (#765, #598).

### Tile maps

- ✨ `TileMapPathGraph` with `auto_update`, and a TileSet arrow painter for the exits: [Tile-Map-Pathfinding](Tile-Map-Pathfinding) (#770, #512).

### File formats

- 🔧 [SQLite](SQLite): the SQLite module and the subtitle formats register their own save extensions, so save dialogs match the format (#762).
- 🔧 [Subtitles](Subtitles): WebVTT, TTML/DFXP, SubStation Alpha and SBV save with their own extensions in the dialogs (#762, #233).
- 🔧 Save dialogs offer only the extensions of the resource's own format: [Files-Formats-And-Loading](Files-Formats-And-Loading) (#762, #752).

### Editor

- ✨ PCK Package dock with Build Pack: [PCK-Packages](PCK-Packages) (#764, #465).
- 🔧 Icon themes are filled with the Input Map icons in the editor, also from New Resource: [Input-Icons](Input-Icons) (#769).
- 🔧 Duplicate Inspector and dock displays removed; read-only previews in the Inspector, editing in the docks: [Data-Docks](Data-Docks) (#778, #754).
- 📦 Release files carry the commit hash in their names: see Downloads (#760, #777).

## Fixes

- 🐛 Array tables: the resource class of sub-resources, nulls and array elements is kept (#497, #748).
- 🐛 Tile map path graph follows the map while it is painted, also while the layer is hidden or disabled (#512, #770).
- 🐛 Bus volume is kept when the display mode changes (#754).
- 🐛 CI: smaller SCU units for the GCC sanitizer double editor (#745).

## Godot base

- Godot 4.8 RC 3 merged into `truely-godot-engine` (#746).

## Measurements

- Engine: 3126 test cases, 0 failed.
- Test project: GDScript 11896 passed, 0 failed; C# 11628 passed, 0 failed; 121/121 C# projects build.
- Machine: Windows 11, MSVC editor build with Mono (as in the release post).
