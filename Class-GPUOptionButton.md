# GPUOptionButton

Inherits: `OptionButton`

A menu that lists the GPUs of the system for the next start. Guide: [Device Option Buttons](Device-Option-Buttons).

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
| int | `gpu_index` | `-1` (`GPU_INDEX_AUTOMATIC`) |

## Methods

| Return | Method |
|---|---|
| PackedStringArray | `get_adapter_names()` static |
| void | `refresh()` |

## Signals

- `gpu_selected(index: int)`: the player selected an entry (after the settings were set, if `apply_to_settings`).

## Descriptions

- `GPU_INDEX_AUTOMATIC` = -1: the "Automatic" entry.
- `apply_to_settings`: selecting sets `WindowSettingsServer.gpu_index` (saved, used from the next start, reported in `restart_required`); the button follows `gpu_index_changed`.
- `gpu_index`: `GPU_INDEX_AUTOMATIC` or an adapter index; an adapter that is gone stays listed. At the next start a stored adapter whose name changed falls back to automatic selection.
- `get_adapter_names()`: adapter names in index order; empty on Compatibility, the Web and headless (the button is then disabled).
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/gpu_option_button.h`. C#: `GpuOptionButton`.
