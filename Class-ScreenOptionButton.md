# ScreenOptionButton

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!672](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/672) [!564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

Inherits: `OptionButton`

A menu that lists the screens with their size and refresh rate. Guide: [Device Option Buttons](Device-Option-Buttons).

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
| 0.3.1 | int | `screen` | `-2` (`DisplayServer.SCREEN_PRIMARY`) |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.1 | void | `refresh()` |

## Signals

- `screen_selected(screen: int)`: the player selected an entry (after the settings were set, if `apply_to_settings`).

## Descriptions

- `apply_to_settings`: selecting sets `WindowSettings.screen`; the button follows `screen_changed`.
- `screen`: `SCREEN_PRIMARY` or a screen index; a screen that is not connected stays listed.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/screen_option_button.h`.

## Guides

- [Device Option Buttons](Device-Option-Buttons)
