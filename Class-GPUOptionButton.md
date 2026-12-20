# GPUOptionButton

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!672](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/672) [!564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

Inherits: `OptionButton`

A menu that lists the GPUs of the system for the next start. Guide: [Device Option Buttons](Device-Option-Buttons).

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
| 0.3.1 | int | `gpu_index` | `-1` (`GPU_INDEX_AUTOMATIC`) |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.1 | PackedStringArray | `get_adapter_names()` static |
| 0.3.1 | void | `refresh()` |

## Signals

- `gpu_selected(index: int)`: the player selected an entry (after the settings were set, if `apply_to_settings`).

## Descriptions

- `GPU_INDEX_AUTOMATIC` = -1: the "Automatic" entry.
- `apply_to_settings`: selecting sets `WindowSettings.gpu_index` (saved, used from the next start, reported in `restart_required`); the button follows `gpu_index_changed`.
- `gpu_index`: `GPU_INDEX_AUTOMATIC` or an adapter index; an adapter that is gone stays listed. At a start where the adapter in use does not have the stored name, `WindowSettingsServer` prints a warning and sets `gpu_index` back to automatic for the next start.
- `get_adapter_names()`: adapter names in index order; empty on Compatibility, the Web and headless (the button is then disabled).
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/gpu_option_button.h`. C#: `GpuOptionButton`.

## Guides

- [Device Option Buttons](Device-Option-Buttons)
