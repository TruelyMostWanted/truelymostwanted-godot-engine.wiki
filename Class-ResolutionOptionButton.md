# ResolutionOptionButton

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!672](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/672) [!564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

Inherits: `OptionButton`

A menu that lists window resolutions that fit on a screen. Guide: [Device Option Buttons](Device-Option-Buttons).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
4\. [Descriptions](#descriptions)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.1 | bool | `apply_to_settings` | `false` |
| 0.3.1 | bool | `include_current` | `true` |
| 0.3.1 | Vector2i | `resolution` | `Vector2i(0, 0)` |
| 0.3.1 | PackedVector2Array | `resolutions` | `[]` (built-in list) |
| 0.3.1 | int | `screen` | `-2` (`DisplayServer.SCREEN_PRIMARY`) |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.1 | void | `refresh()` |

## Signals

- `resolution_selected(size: Vector2i)`: the player selected an entry (after the settings were set, if `apply_to_settings`).

## Descriptions

- `apply_to_settings`: selecting sets `WindowSettings.window_size`; `resolution` and `screen` follow `window_size_changed` and `screen_changed`.
- `include_current` (getter `is_including_current()`): lists the current size of the main window.
- `resolution`: the selected size; `(0, 0)` selects nothing; a size not in the list stays listed.
- `resolutions`: own sizes; empty is 1280 × 720 to 3840 × 2160 (16:9 and 16:10).
- `screen`: sizes larger than this screen are hidden.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/resolution_option_button.h`.

## Guides

- [Device Option Buttons](Device-Option-Buttons)
