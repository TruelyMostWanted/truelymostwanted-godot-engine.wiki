# GraphicsPresetSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for graphics presets (Low, Medium, High, Ultra, Custom) over the four video settings domains.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [preset_changed(name: `String`)](#preset_changedname-string)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_preset](#add_preset)<br>
&emsp;4.2\. [apply_preset](#apply_preset)<br>
&emsp;4.3\. [create_builtin_preset](#create_builtin_preset)<br>
&emsp;4.4\. [detect_preset](#detect_preset)<br>
&emsp;4.5\. [get_builtin_preset_names](#get_builtin_preset_names)<br>
&emsp;4.6\. [get_current_preset](#get_current_preset)<br>
&emsp;4.7\. [get_custom_preset_name](#get_custom_preset_name)<br>
&emsp;4.8\. [get_preset](#get_preset)<br>
&emsp;4.9\. [get_preset_names](#get_preset_names)<br>
&emsp;4.10\. [get_presets](#get_presets)<br>
&emsp;4.11\. [has_preset](#has_preset)<br>
&emsp;4.12\. [is_custom](#is_custom)<br>
&emsp;4.13\. [matches_preset](#matches_preset)<br>
&emsp;4.14\. [reload_presets](#reload_presets)<br>
&emsp;4.15\. [remove_preset](#remove_preset)<br>
&emsp;4.16\. [suggest_preset](#suggest_preset)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`GraphicsPresetSettingsServer` is the settings domain `"graphics_preset"`: one call of `apply_preset()` sets the values of a [GraphicsPreset](Class-GraphicsPreset) in [RenderQualitySettingsServer](Class-RenderQualitySettingsServer), [TextureSettingsServer](Class-TextureSettingsServer), [ShadowSettingsServer](Class-ShadowSettingsServer) and [RenderEffectSettingsServer](Class-RenderEffectSettingsServer): all values of each domain the preset has a settings resource for ([`GraphicsPreset.render_quality`](Class-GraphicsPreset#render_quality), ...); a `null` resource leaves its domain as it is. Changing a single value in one of these domains afterwards makes the current preset `"Custom"` (`get_current_preset()`). The domain stores only the name of the chosen preset ([GraphicsPresetSettings](Class-GraphicsPresetSettings), file `user://settings/graphics_preset.ini` by default, in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`)); the values stay in the files of the video domains. If it does not exist yet, the file of the former domain name (`user://settings/video_preset.ini`) is read once at startup and written under the new name; the old file is kept. Window settings ([WindowSettingsServer](Class-WindowSettingsServer)) are not part of a preset.

**Presets:** the four built-in presets `"Low"`, `"Medium"`, `"High"` and `"Ultra"` (`create_builtin_preset()`) and the `.tres` files of `ProjectSettings.settings/graphics_preset/presets`. A project preset with the name of a built-in preset replaces it; `ProjectSettings.settings/graphics_preset/use_builtin_presets` removes the built-in presets. At runtime, `add_preset()` and `remove_preset()` change the list.

**One step per domain:** `apply_preset()` sets all values of a domain first and applies them with one [`SettingsServer.apply()`](Class-SettingsServer#apply) if the domain is in `SettingsServer.APPLY_MODE_IMMEDIATE`: one [`SettingsServer.applied`](Class-SettingsServer#appliednames-packedstringarray) signal, one autosave and, for values with `SettingsServer.SETTING_FLAG_CONFIRM`, one confirmation per domain. In `SettingsServer.APPLY_MODE_MANUAL`, the values stay pending until the game calls [`SettingsServer.apply()`](Class-SettingsServer#apply) of that domain.

**Renderers:** values a domain doesn't support on the current renderer, hardware or build ([`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported)) are skipped and keep their value; they don't count when presets are compared either. On the Compatibility renderer (default in the Web export), for example, the presets' screen-space anti-aliasing, TAA, SSAO, SSIL and SDFGI values are skipped.

**Custom:** after a change in a video domain that is not part of `apply_preset()`, the server compares the pending values with the chosen preset. If they no longer match, the first other preset that matches becomes the current one, else `"Custom"`. A [`SettingsServer.revert()`](Class-SettingsServer#revert) or a cancelled confirmation that restores the values gives the preset back. Domains a preset doesn't touch (`null` resource) don't matter. Numbers are compared approximately.

**First start:** until the player picks a preset or changes a value, the stored name is empty and `get_current_preset()` detects the preset from the values. To start with a preset that fits the hardware, apply `suggest_preset()` when the file [`SettingsServer.file_path`](Class-SettingsServer#file_path) doesn't exist yet.

**Platforms:** works the same on every platform; no threads, only the domain file in `user://` and the preset files in the PCK.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/file_access.hpp>
#include <godot_cpp/classes/graphics_preset_settings_server.hpp>

GraphicsPresetSettingsServer *presets = GraphicsPresetSettingsServer::get_singleton();
if (!FileAccess::file_exists(presets->get_file_path())) {
	presets->apply_preset(presets->suggest_preset()); // First start: a preset for this hardware.
}
PackedStringArray names = presets->get_preset_names(); // "Low", "Medium", "High", "Ultra" and the project's.
Error err = presets->apply_preset("High");
bool custom = presets->is_custom(); // true after a single change in a graphics domain.
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_preset](#add_preset)(preset: `GraphicsPreset`) |
| 0.1.0 | `Error` | [apply_preset](#apply_preset)(name: `String`) |
| 0.1.0 | `GraphicsPreset` | [create_builtin_preset](#create_builtin_preset)(name: `String`) static |
| 0.1.0 | `String` | [detect_preset](#detect_preset)() const |
| 0.1.0 | `PackedStringArray` | [get_builtin_preset_names](#get_builtin_preset_names)() static |
| 0.1.0 | `String` | [get_current_preset](#get_current_preset)() const |
| 0.1.0 | `String` | [get_custom_preset_name](#get_custom_preset_name)() static |
| 0.1.0 | `GraphicsPreset` | [get_preset](#get_preset)(name: `String`) const |
| 0.1.0 | `PackedStringArray` | [get_preset_names](#get_preset_names)() const |
| 0.1.0 | `GraphicsPreset[]` | [get_presets](#get_presets)() const |
| 0.1.0 | `bool` | [has_preset](#has_preset)(name: `String`) const |
| 0.1.0 | `bool` | [is_custom](#is_custom)() const |
| 0.1.0 | `bool` | [matches_preset](#matches_preset)(name: `String`) const |
| 0.1.0 | `void` | [reload_presets](#reload_presets)() |
| 0.1.0 | `void` | [remove_preset](#remove_preset)(name: `String`) |
| 0.1.0 | `String` | [suggest_preset](#suggest_preset)() const |

## Signals

### preset_changed(name: `String`)

Emitted when `get_current_preset()` changes: after `apply_preset()`, after a change in a video domain that gives `"Custom"` or another preset, and when the stored name is loaded, reset or changed.

## Method Descriptions

### add_preset
`void` **add_preset**(preset: `GraphicsPreset`)

Adds `preset` after the other presets, or replaces the preset with the same [`GraphicsPreset.preset_name`](Class-GraphicsPreset#preset_name). The name can't be empty or `"Custom"`. The change lasts until `reload_presets()` or the end of the game.

### apply_preset
`Error` **apply_preset**(name: `String`)

Sets all values of the domain resources of the preset `name` in the video domains (`null` resources are skipped), one step per domain (see the class description), skipping values a domain doesn't support, and stores `name` as the chosen preset. Returns `ERR_DOES_NOT_EXIST` if there is no such preset, `ERR_INVALID_PARAMETER` for `"Custom"`, or the first error of [`SettingsServer.apply()`](Class-SettingsServer#apply).

Values a domain doesn't have are skipped with a warning.

### create_builtin_preset
`GraphicsPreset` **create_builtin_preset**(name: `String`) static

Returns a new [GraphicsPreset](Class-GraphicsPreset) with the values of the built-in preset `name` (`"Low"`, `"Medium"`, `"High"` or `"Ultra"`), or `null` for another name. It has a settings resource for all four domains: a copy of the domain's defaults ([`SettingsServer.get_default_settings()`](Class-SettingsServer#get_default_settings), from the project settings) with the quality values of the preset, so values like brightness or the default texture filter keep the project's choice. A starting point for project presets: change it and save it as a `.tres` file.

The built-in presets set: resolution scale, mesh LOD threshold, 3D MSAA, screen-space anti-aliasing, TAA and debanding ([RenderQualitySettings](Class-RenderQualitySettings)); anisotropic filtering, 2D SDF scale and 2D shadow atlas size ([TextureSettings](Class-TextureSettings)); directional and positional shadow atlas size and soft shadow filter quality ([ShadowSettings](Class-ShadowSettings)); SSAO, SSIL, SDFGI, VoxelGI, volumetric fog, subsurface scattering and depth of field quality, and on Low the switches for SSAO, SSIL, SSR and volumetric fog ([RenderEffectSettings](Class-RenderEffectSettings)). "High" is close to the engine defaults.

### detect_preset
`String` **detect_preset**() const

Returns the name of the first preset whose values match the pending values of the video domains, or `"Custom"`. Unlike `get_current_preset()`, the stored choice doesn't matter.

### get_builtin_preset_names
`PackedStringArray` **get_builtin_preset_names**() static

Returns the names of the built-in presets from the lowest to the highest: `["Low", "Medium", "High", "Ultra"]`.

### get_current_preset
`String` **get_current_preset**() const

Returns the name of the current preset: the one applied last, `"Custom"` after a single change, or (if none was picked yet or the stored preset no longer exists) the result of `detect_preset()`.

### get_custom_preset_name
`String` **get_custom_preset_name**() static

Returns `"Custom"`, the name of the current preset after a single change. No preset can have this name.

### get_preset
`GraphicsPreset` **get_preset**(name: `String`) const

Returns the preset `name`, or `null`. The preset is the one in the list: changes to it take effect on the next `apply_preset()`.

### get_preset_names
`PackedStringArray` **get_preset_names**() const

Returns the names of all presets in their order: the built-in presets first, then the presets added by the project.

### get_presets
`GraphicsPreset[]` **get_presets**() const

Returns all presets in the order of `get_preset_names()`.

### has_preset
`bool` **has_preset**(name: `String`) const

Returns `true` if there is a preset `name`.

### is_custom
`bool` **is_custom**() const

Returns `true` if `get_current_preset()` is `"Custom"`.

### matches_preset
`bool` **matches_preset**(name: `String`) const

Returns `true` if the pending values of the video domains have every supported value of the domain resources of the preset `name`.

### reload_presets
`void` **reload_presets**()

Builds the list of presets again from the built-in presets and `ProjectSettings.settings/graphics_preset/presets`. Presets added with `add_preset()` are dropped.

### remove_preset
`void` **remove_preset**(name: `String`)

Removes the preset `name` from the list until `reload_presets()` or the end of the game. If it was the current preset, `get_current_preset()` detects the preset from the values.

### suggest_preset
`String` **suggest_preset**() const

Returns a preset for the current hardware: `"Low"` for the Compatibility renderer or a CPU adapter, `"Medium"` for the Mobile renderer or an integrated GPU, `"High"` for a discrete GPU (`RenderingServer.get_video_adapter_type()`). `"Ultra"` is never suggested. If the preset doesn't exist, the next lower built-in name that exists; an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) if none does.

## Example

**GDScript**
```gdscript
func _ready():
	for preset_name in GraphicsPresetSettingsServer.get_preset_names():
		$Preset.add_item(tr(preset_name))
	GraphicsPresetSettingsServer.preset_changed.connect(_on_preset_changed)
	_on_preset_changed(GraphicsPresetSettingsServer.get_current_preset())

func _on_preset_item_selected(index):
	GraphicsPresetSettingsServer.apply_preset(GraphicsPresetSettingsServer.get_preset_names()[index])

func _on_preset_changed(preset_name):
	$CustomLabel.visible = GraphicsPresetSettingsServer.is_custom()
	$Preset.selected = GraphicsPresetSettingsServer.get_preset_names().find(preset_name)
```

**C#**
```csharp
public override void _Ready()
{
    var presetButton = GetNode<OptionButton>("Preset");
    foreach (string presetName in GraphicsPresetSettingsServer.GetPresetNames())
    {
        presetButton.AddItem(Tr(presetName));
    }
    GraphicsPresetSettingsServer.PresetChanged += OnPresetChanged;
    OnPresetChanged(GraphicsPresetSettingsServer.GetCurrentPreset());
}

private void OnPresetItemSelected(long index)
{
    GraphicsPresetSettingsServer.ApplyPreset(GraphicsPresetSettingsServer.GetPresetNames()[(int)index]);
}

private void OnPresetChanged(string presetName)
{
    GetNode<Label>("CustomLabel").Visible = GraphicsPresetSettingsServer.IsCustom();
    GetNode<OptionButton>("Preset").Selected = System.Array.IndexOf(GraphicsPresetSettingsServer.GetPresetNames(), presetName);
}
```

## Guides

- [Guide: Graphics-Presets](Graphics-Presets)
- [Guide: Settings-Servers](Settings-Servers)
