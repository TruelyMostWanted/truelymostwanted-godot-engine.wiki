# AudioBusHSlider

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#754](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/754) [!778](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/778)

Inherits: `HSlider`

A horizontal slider that sets the volume of one audio bus. Guide: [Audio Bus Slider](Audio-Bus-Slider).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
4\. [Descriptions](#descriptions)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.1 | StringName | `bus_name` | `&""` |
| 0.3.1 | DisplayMode | `display_mode` | `DISPLAY_LINEAR` |
| 0.3.1 | bool | `mute_on_zero` | `false` |
| 0.3.1 | bool | `store` | `true` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.1 | void | `toggle_mute()` |

## Enumerations

- `DisplayMode`: `DISPLAY_LINEAR` = 0 (C#: `Linear`), `DISPLAY_DECIBEL` = 1 (C#: `Decibel`). C# type: `AudioBusHSlider.DisplayModeEnum`.

## Descriptions

- `bus_name`: the bus whose volume the slider sets; the Inspector offers the buses of the project.
- `display_mode`: linear is 0 to 100 percent (100 is 0 dB), decibel is -80 to 24 dB.
- `mute_on_zero`: mutes the bus at the minimum, unmutes it when the slider leaves it.
- `store`: true writes through `AudioBusSettingsServer` (saved); false changes only `AudioServer`.
- `toggle_mute()`: mutes the bus or unmutes it; nothing for an unknown bus.

C++ header: `scene/gui/audio_bus_slider.h`.

## Guides

- [Audio Bus Slider](Audio-Bus-Slider)
