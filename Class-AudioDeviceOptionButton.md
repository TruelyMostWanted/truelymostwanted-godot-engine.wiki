# AudioDeviceOptionButton

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!672](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/672) [!564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

Inherits: `OptionButton`

A menu that lists the output or input audio devices of the system. Guide: [Audio Device Option Button](Audio-Device-Option-Button).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Descriptions](#descriptions)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | bool | `apply_to_settings` | `false` |
| 0.3.0 | String | `device` | `"Default"` |
| 0.3.0 | Kind | `device_kind` | `KIND_OUTPUT` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | PackedStringArray | `get_devices()` const |
| 0.3.0 | PackedStringArray | `get_system_devices(kind: Kind)` static |
| 0.3.0 | void | `refresh()` |

## Signals

- `device_selected(device: String)`: the player selected an entry (after the settings were set, if `apply_to_settings`).

## Enumerations

- `Kind`: `KIND_OUTPUT` = 0 (C#: `Output`), `KIND_INPUT` = 1 (C#: `Input`).

## Descriptions

- `apply_to_settings`: selecting sets `AudioDeviceSettings.output_device` / `input_device` through `AudioDeviceSettingsServer`; the button follows their `*_changed` signals.
- `device`: name of the selected device; empty means `Default`; a name not in the list is added.
- `device_kind`: output or input devices.
- `get_system_devices(kind)`: `Default` first, then the driver's devices, each once.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/audio_device_option_button.h`.

## Guides

- [Audio Device Option Button](Audio-Device-Option-Button)
