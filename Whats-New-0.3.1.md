# What's New in Truely 0.3.1

*2026-12-09 · Godot 4.8 RC 3 · commit [`fa7f69d190`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/fa7f69d190) · [Release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-0.3.1-godot4.8-rc3)*

![Truely 0.3.1: the PCK Package dock opens a pack read-only](images/Whats-New/0.3.1/cover-pck-dock.png)

Truely 0.3.1 adds audio waveforms and track information, resources in array tables, option buttons for devices, HTTP request targets, user values and input icons. It is based on Godot 4.8 RC 3.

Jump to the [Downloads](#downloads) section.

<!-- toc -->
**Contents**

1\. [Highlights](#highlights)<br>
&emsp;1.1\. [Editor: PCK Package dock with Build Pack](#editor-pck-package-dock-with-build-pack)<br>
&emsp;1.2\. [Audio: Waveforms without editor code](#audio-waveforms-without-editor-code)<br>
&emsp;1.3\. [Audio: Track information on AudioStream](#audio-track-information-on-audiostream)<br>
&emsp;1.4\. [Audio: Bus sliders](#audio-bus-sliders)<br>
&emsp;1.5\. [Data: Resources in array tables](#data-resources-in-array-tables)<br>
&emsp;1.6\. [Data: Statistics and Achievements as data tables](#data-statistics-and-achievements-as-data-tables)<br>
&emsp;1.7\. [Localization: Catalogs and insertion values as data tables](#localization-catalogs-and-insertion-values-as-data-tables)<br>
&emsp;1.8\. [Settings: UserValuesServer for small saved values](#settings-uservaluesserver-for-small-saved-values)<br>
&emsp;1.9\. [Settings: Option buttons for devices and pickers](#settings-option-buttons-for-devices-and-pickers)<br>
&emsp;1.10\. [Settings: Settings base class and new project settings layout](#settings-settings-base-class-and-new-project-settings-layout)<br>
&emsp;1.11\. [GUI: Splash and loading screen templates](#gui-splash-and-loading-screen-templates)<br>
&emsp;1.12\. [GUI: Subtitle files and speaker voices in dialogue](#gui-subtitle-files-and-speaker-voices-in-dialogue)<br>
&emsp;1.13\. [Input: Input icons](#input-input-icons)<br>
&emsp;1.14\. [Networking: HTTPRequestTarget and HTTPResponse](#networking-httprequesttarget-and-httpresponse)<br>
&emsp;1.15\. [2D: Tile map path graph updates itself](#2d-tile-map-path-graph-updates-itself)<br>
&emsp;1.16\. [And more!](#and-more)<br>
2\. [Upgrade notes](#upgrade-notes)<br>
3\. [Measurements](#measurements)<br>
4\. [Changelog](#changelog)<br>
5\. [Downloads](#downloads)<br>
6\. [Bug reports](#bug-reports)
<!-- /toc -->

## Highlights

### Editor: PCK Package dock with Build Pack

Building a pack meant writing a script or a command line, and a finished pack could not be looked into. The PCK Package dock lists the files of a pack, and Build Pack writes a new pack from a description resource. A pack file itself stays read-only; Create Description makes an editable copy.

Open a `.pck` file in the FileSystem dock and use the PCK Package dock at the bottom, or work with `PCKPackage` in scripts.

![The PCK Package dock lists the files of sample_pack.pck, with the PCKPackage in the Inspector.](images/Whats-New/0.3.1/pck-dock.png)

Wiki: [PCK Packages](PCK-Packages)  
Issue: [#465](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/465)  
PR: [#764](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/764)

### Audio: Waveforms without editor code

Showing the shape of a sound in a game needed custom code to read the samples. `AudioWaveform`, `AudioWaveformData` and `AudioWaveformTexture` now compute the peaks of an `AudioStream` and draw them. The texture can be used by any `TextureRect`.

Set the `stream` of an `AudioWaveform` node, or assign an `AudioWaveformTexture` as texture. The two sliders above the waveforms are the new bus sliders.

![An AudioWaveform control (white) and a TextureRect with an AudioWaveformTexture (orange), next to a horizontal and a vertical bus slider.](images/Whats-New/0.3.1/waveform.png)

Wiki: [Audio Waveform](Audio-Waveform)  
Issue: [#749](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/749)  
PR: [#773](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/773)

### Audio: Track information on AudioStream

Music files carry tags such as title, artist and album, but the engine ignored them. Every `AudioStream` now has track information (title, artist, album, cover and more). The Import dock reads the file tags and shows them as placeholders, so a value left empty falls back to the tag.

Use the `Info` group in the Import dock, or read the properties of the stream.

![The Info group of the Import dock shows the tags of sample.mp3 as placeholders.](images/Whats-New/0.3.1/track-info.png)

Wiki: [Audio Track Information](Audio-Track-Information)  
Issue: [#363](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/363)  
PR: [#761](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/761)

### Audio: Bus sliders

Volume controls for an audio bus had to be wired by hand. Bus sliders are `HSlider` and `VSlider` variants that bind to an audio bus setting and keep its volume.

Add the bus slider node and pick the bus. The same change removes the duplicate Inspector and dock displays; the Inspector shows read-only previews and editing happens in the docks.

Wiki: [Audio Bus Slider](Audio-Bus-Slider)  
Issue: [#754](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/754)  
PR: [#778](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/778)

### Data: Resources in array tables

Arrays of resources could not be written to a table without losing the resource class. Sub-resources are now written as records and external resources as paths. The choice is made per column over all rows, and the class of sub-resources, nulls and array elements is kept.

Open a resource with an array of resources in the Data Table dock.

Wiki: [Data Tables](Data-Tables)  
Issue: [#497](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/497)  
PR: [#748](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/748), [#772](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/772)

### Data: Statistics and Achievements as data tables

Statistics and Achievements were edited as plain resources. They now open in the Data Table dock, with a row per entry and a marked cell when an entry has an issue, such as a duplicate ID.

Select a `Statistics` or `Achievements` resource.

![The Data Table dock shows a Statistics resource; the duplicate ID kills is marked.](images/Whats-New/0.3.1/statistics-table.png)

Wiki: [Statistics](Statistics)  
Issue: [#638](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/638)  
PR: [#763](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/763)

### Localization: Catalogs and insertion values as data tables

Localization catalogs and insertion values are lists of rows, but had only a tree view. They now open as data tables. A drop outside the cells of a table adds a row, see [Data Table Grid](Data-Table-Grid).

Select a localization catalog resource.

Wiki: [Localization Catalogs](Localization-Catalogs)  
Issue: [#531](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/531)  
PR: [#766](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/766)

### Settings: UserValuesServer for small saved values

Games keep small values such as a seen tutorial or a high score, and each project wrote its own file for them. `UserValuesServer` stores them in `user://user_values.bin` and keeps them between runs. The Debugger shows the current values in its User Values tab.

Call `UserValuesServer` from GDScript, C# or C++.

![The User Values tab of the Debugger lists the keys, types and values of UserValuesServer.](images/Whats-New/0.3.1/user-values.png)

Wiki: [User Values](User-Values)  
Issue: [#759](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/759)  
PR: [#776](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/776)

### Settings: Option buttons for devices and pickers

Settings menus need a list of GPUs, windows, actions, voices, input devices, screens and resolutions, and each game built its own. Ready-made option buttons now fill themselves with these entries and apply the choice.

Add the option button for the picker you need to a settings scene.

![Option buttons of a running settings menu.](images/Whats-New/0.3.1/option-buttons.png)

Wiki: [Device Option Buttons](Device-Option-Buttons)  
Issue: [#750](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/750)  
PR: [#774](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/774)

### Settings: Settings base class and new project settings layout

All settings domains now share a `Settings` base class ([Settings Servers](Settings-Servers)). Our project settings moved into Godot's own sections, and Project Settings got a Localization tab and a Preloads tab ([Startup Preloads](Startup-Preloads)).

Old setting names migrate automatically.

![The Localization tab in Project Settings: the Catalogs and Insertions sections.](images/Whats-New/0.3.1/localization-tab.png)

Wiki: [Project Settings Of Truely](Project-Settings-Of-Truely)  
Issue: [#751](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/751), [#756](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/756), [#754](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/754)  
PR: [#775](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/775), [#778](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/778), [#782](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/782)

### GUI: Splash and loading screen templates

A game's own splash or loading screen usually starts from an empty scene. Templates that look like the boot splash are now created from Project > Tools and can be changed like any scene.

Use Project > Tools and pick the splash or loading template.

![The loading screen template.](images/Whats-New/0.3.1/loading-template.png)

Wiki: [Scene Transitions](Scene-Transitions)  
Issue: [#440](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/440)  
PR: [#768](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/768)

### GUI: Subtitle files and speaker voices in dialogue

Dialogue lines were spoken as one block. A line can now point to a subtitle file with `subtitle_path`; the text is spoken per timed segment with the voice of the speaker.

Set `subtitle_path` on a `DialogueLineNode`.

Wiki: [Dialogue And Cutscenes](Dialogue-And-Cutscenes)  
Issue: [#468](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/468)  
PR: [#771](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/771)

### Input: Input icons

Showing the right key or button in a prompt needed a table of textures per game. `InputIconSet` and `InputIconServer` return the icon of an `InputEvent` for keys, mouse buttons, gamepad buttons and axes. In the editor, new icon themes are filled with the Input Map icons, also from New Resource.

Call `InputIconServer` with an `InputEvent`.

![An InputIconTheme with groups for keyboard, mouse and gamepad.](images/Whats-New/0.3.1/input-icon-theme.png)

Wiki: [Input Icons](Input-Icons)  
Issue: [#198](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/198)  
PR: [#769](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/769)

### Networking: HTTPRequestTarget and HTTPResponse

An `HTTPRequest` needed URL, headers and body set in code. `HTTPRequestTarget` describes one request as an editable resource, and `HTTPResponse` is the typed result.

Assign an `HTTPRequestTarget` to an `HTTPRequest` node. Note the rename `accept_gzip` to `gzip` (see Upgrade notes).

![An HTTPRequestTarget in the Inspector.](images/Whats-New/0.3.1/http-target.png)

Wiki: [HTTP Requests](HTTP-Requests)  
Issue: [#100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/100)  
PR: [#767](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/767)

### 2D: Tile map path graph updates itself

A `TileMapPathGraph` had to be rebuilt after painting. With `auto_update` it follows the map, and a TileSet arrow painter sets the exits of a tile.

Enable `auto_update` on the graph.

![The path graph overlay on a tile map.](images/Whats-New/0.3.1/path-graph.png)

Wiki: [Tile Map Pathfinding](Tile-Map-Pathfinding)  
Issue: [#512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/512)  
PR: [#770](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/770)

### And more!

Smaller changes of this release:

- Audio: Callable-Server: `CallableServer`, `NamedCall` and `CallableButton` get a documentation and API polish ([#598](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/598)).
- Build: The SQLite module and the subtitle formats register their own save extensions, so save dialogs offer only the extensions of the resource's own format ([#752](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/752), [#762](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/762)).
- Build: Release files carry the commit hash in their names ([#760](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/760)).
- Build: Lint rules P30 and P31, GLOSSARY rework, smaller SCU units for the GCC sanitizer double editor ([#751](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/751), [#758](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/758), [#780](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/780), [#721](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/721)).
- Fixes: Bus volume is kept when the display mode changes ([#754](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/754)).
- Fixes: Tile map path graph follows the map while painted, also with a hidden or disabled layer ([#512](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/512)).

## Upgrade notes

- Project settings renamed ([#756](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/756)): our settings moved into Godot's section names with clear groups (for example `analytics/*` for statistics and achievements). Old names migrate automatically: they are read at load and moved on save. See [Project Settings Of Truely](Project-Settings-Of-Truely) for the new names.
- `HTTPRequestTarget.accept_gzip` is now `gzip` ([#100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/100)): a three-way mode (`GZIP_MODE_INHERIT` takes the node's value). Saved targets with `accept_gzip` are read into `gzip` when they load; scripts need the new name.

## Measurements

- Engine: 3126 test cases, 0 failed.
- Test project: GDScript 11896 passed, 0 failed; C# 11628 passed, 0 failed; 121/121 C# projects build.
- Machine: Windows 11, MSVC editor build with Mono (as in the release post).

## Changelog

**23 issues** were closed with **23 pull requests** for this release. Full range: [truely-v0.3.0-godot4.8-rc2...truely-0.3.1-godot4.8-rc3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/compare/truely-v0.3.0-godot4.8-rc2...truely-0.3.1-godot4.8-rc3).

## Downloads

Files are listed in the [Release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-0.3.1-godot4.8-rc3); file names are explained on the [Releases](Releases) page.

## Bug reports

Report bugs on the [issues page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues).

← [Version 0.3.0](Whats-New-0.3.0)
