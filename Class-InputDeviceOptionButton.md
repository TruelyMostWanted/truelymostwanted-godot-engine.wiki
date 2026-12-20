# InputDeviceOptionButton

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!672](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/672) [!564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

Inherits: `OptionButton`

A menu that lists the input devices: any device, keyboard, mouse and the connected gamepads. Guide: [Device Option Buttons](Device-Option-Buttons).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
4\. [Descriptions](#descriptions)
<!-- /toc -->

## Properties

| Type | Name | Default |
|---|---|---|
| bool | `apply_to_settings` | `false` |
| int | `device` | `-1` (`DEVICE_ANY`) |
| bool | `show_any` | `true` |
| bool | `show_joypads` | `true` |
| bool | `show_keyboard` | `true` |
| bool | `show_mouse` | `true` |

## Methods

| Return | Method |
|---|---|
| void | `refresh()` |

## Signals

- `device_selected(device: int)`: the player selected an entry (after the settings were set, if `apply_to_settings`).

## Descriptions

- `DEVICE_ANY` = -1: constant of the "Any device" entry.
- `apply_to_settings`: selecting sets `InputSettings.first_player_device_id`; the button follows `first_player_device_id_changed`.
- `device`: `DEVICE_ANY` or a device id; keyboard, mouse and the first gamepad are 0.
- `show_any`, `show_joypads`, `show_keyboard`, `show_mouse` (getters `is_showing_*()`): which entries are listed.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/input_device_option_button.h`.
