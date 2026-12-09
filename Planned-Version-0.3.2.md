# Planned: Version 0.3.2

![Banner of Truely 0.3.2](images/Whats-New/planned/banner-0.3.2.png)

*Planned for 0.3.2: small, self-contained changes. Every item has an issue; plans can change.*

After [Version 0.3.1](Whats-New-0.3.1) · next: [Version 0.4.0](Planned-Version-0.4.0)

<!-- toc -->
**Contents**

1\. [Editor: readable path graph exits and paths](#editor-readable-path-graph-exits-and-paths)<br>
2\. [2D: `Trail2D`](#2d-trail2d)<br>
3\. [GUI: locale picker for games](#gui-locale-picker-for-games)<br>
4\. [Core: `ClockServer`](#core-clockserver)<br>
5\. [Answers to related questions](#answers-to-related-questions)
<!-- /toc -->

## Editor: readable path graph exits and paths

The exit arrows and closed-exit bars of the path graph are 1-2 px thin, and orange closed exits are hard to tell from sand or dirt tiles. Thicker lines, a 1 px black outline, clear green for walkable and clear red for blocked, the same style in the TileMap and TileSet editors, and per-layer Inspector toggles (Debug: show path, show neighbors).

- Issue: [#785](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/785)
- Today: [Tile Map Path Graph Debug](Tile-Map-Path-Graph-Debug)

## 2D: `Trail2D`

Godot 4.8 brings `Trail3D` (on `LineBase3D`): a line that follows a moving node and fades out. `Trail2D` brings the same to 2D on top of `Line2D`: point count or lifetime, width and color curves over the trail length, local or global points.

- Issue: [#788](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/788)

## GUI: locale picker for games

The editor has a locale dialog with two lists (languages and countries), but it is editor-only. A runtime `LocalePicker` control and a `LocaleDialog` let a game offer the same choice, next to the [Locale option button](Locale-Option-Button) of 0.3.1.

- Issue: [#789](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/789)

## Core: `ClockServer`

One place for the clocks a game needs, next to the [TimerServer](Timers):

- Real time (wall clock, e.g. 23:59).
- Play time: total time played (dd:hh:mm:ss), pausable, saved with the game.
- Simulation time: an in-game date and time (24 h days, own speed, own calendar start).

Each clock has a name, a time scale and signals for new minutes, hours and days.

- Issue: [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790), concept [#791](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/791)

## Answers to related questions

- **Shaders on Control nodes:** already possible. Every `Control` is a `CanvasItem`, so its `material` takes a `ShaderMaterial` with `shader_type canvas_item`.
- **Custom Inspector and docks from GDScript and C#:** already possible in an editor plugin (`@tool`): `EditorInspectorPlugin` for custom Inspector controls, `EditorPlugin` for docks and bottom panels. C++ is only needed inside the engine.
