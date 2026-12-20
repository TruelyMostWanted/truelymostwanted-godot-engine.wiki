# TextureStreamingSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for texture streaming: on or off, VRAM budget and mip levels.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_max_lod](#get_max_lod)<br>
&emsp;3.2\. [get_memory_budget_bytes_used](#get_memory_budget_bytes_used)<br>
&emsp;3.3\. [get_memory_budget_mb](#get_memory_budget_mb)<br>
&emsp;3.4\. [get_min_lod](#get_min_lod)<br>
&emsp;3.5\. [get_unsupported_setting_names](#get_unsupported_setting_names)<br>
&emsp;3.6\. [is_enabled](#is_enabled)<br>
&emsp;3.7\. [is_memory_budget_enabled](#is_memory_budget_enabled)<br>
&emsp;3.8\. [is_renderer_supported](#is_renderer_supported)<br>
&emsp;3.9\. [set_enabled](#set_enabled)<br>
&emsp;3.10\. [set_max_lod](#set_max_lod)<br>
&emsp;3.11\. [set_memory_budget_enabled](#set_memory_budget_enabled)<br>
&emsp;3.12\. [set_memory_budget_mb](#set_memory_budget_mb)<br>
&emsp;3.13\. [set_min_lod](#set_min_lod)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

`TextureStreamingSettingsServer` is the settings domain `"texture_streaming"`: it stores whether textures are streamed and how much VRAM they may use, for the player. The settings resource is a [TextureStreamingSettings](Class-TextureStreamingSettings); the file is `user://settings/texture_streaming.ini` by default, in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`). If it does not exist yet, the file of the former domain name (`user://settings/video_texture_streaming.ini`) is read once at startup and written under the new name; the old file is kept.

**When values take effect:** `enabled` needs a restart (`SettingsServer.SETTING_FLAG_RESTART_REQUIRED`, see [`SettingsServer.get_restart_required_names()`](Class-SettingsServer#get_restart_required_names)): the domain is applied in `SettingsServer.APPLY_PHASE_PRE_DISPLAY` and writes `ProjectSettings.rendering/textures/streaming/enabled` before the renderers compile their shaders. `memory_budget_enabled` takes effect on the next frame. `memory_budget_mb`, `min_lod` and `max_lod` go to `TextureStreaming.memory_budget_mb_override`, `TextureStreaming.min_lod_override` and `TextureStreaming.max_lod_override` at once; at startup they wait until the [TextureStreaming](https://docs.godotengine.org/en/stable/classes/class_texturestreaming.html) singleton exists. The project settings are changed for the running game only; they are never saved to `project.godot`, and the domain does not change them in the editor.

The defaults are the project settings `rendering/textures/streaming/enabled`, `memory_budget_enabled`, `memory_budget_mb`, `min_lod` and `max_lod`.

**Renderers and platforms:** texture streaming works with the Forward+ and Mobile renderers (Windows, Linux, macOS, Android, iOS). The Compatibility renderer has no texture streaming: [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported) returns `false` for every value and they are stored, but not pushed. The domain exists only when the engine is built with the `texture_streaming` module, which needs a [RenderingDevice](https://docs.godotengine.org/en/stable/classes/class_renderingdevice.html): in the Web export, `Engine.has_singleton("TextureStreamingSettingsServer")` returns `false`.

Values out of range are clamped with a warning: `memory_budget_mb` `0` to `65535`, `min_lod` and `max_lod` `0` to `13`.

**Note:** Because the class is missing in some builds, code that must run in every build reaches it through [`Engine.get_singleton()`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-method-get-singleton) and `Object.call()`, as above. In builds with the module, C# also has the static class `TextureStreamingSettingsServer`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>

Engine *engine = Engine::get_singleton();
if (engine->has_singleton("TextureStreamingSettingsServer")) {
	Object *streaming = engine->get_singleton("TextureStreamingSettingsServer");
	streaming->call("set_memory_budget_enabled", true);
	streaming->call("set_memory_budget_mb", 512);
}
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `int` | [get_max_lod](#get_max_lod)() const |
| 0.1.0 | `int` | [get_memory_budget_bytes_used](#get_memory_budget_bytes_used)() const |
| 0.1.0 | `int` | [get_memory_budget_mb](#get_memory_budget_mb)() const |
| 0.1.0 | `int` | [get_min_lod](#get_min_lod)() const |
| 0.1.0 | `PackedStringArray` | [get_unsupported_setting_names](#get_unsupported_setting_names)() const |
| 0.1.0 | `bool` | [is_enabled](#is_enabled)() const |
| 0.1.0 | `bool` | [is_memory_budget_enabled](#is_memory_budget_enabled)() const |
| 0.1.0 | `bool` | [is_renderer_supported](#is_renderer_supported)() static |
| 0.1.0 | `void` | [set_enabled](#set_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_max_lod](#set_max_lod)(lod: `int`) |
| 0.1.0 | `void` | [set_memory_budget_enabled](#set_memory_budget_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_memory_budget_mb](#set_memory_budget_mb)(mb: `int`) |
| 0.1.0 | `void` | [set_min_lod](#set_min_lod)(lod: `int`) |

## Method Descriptions

### get_max_lod
`int` **get_max_lod**() const

Returns the pending worst mip level. See [`TextureStreamingSettings.max_lod`](Class-TextureStreamingSettings#max_lod).

### get_memory_budget_bytes_used
`int` **get_memory_budget_bytes_used**() const

Returns the VRAM used by streamed textures now, in bytes (`TextureStreaming.get_memory_budget_bytes_used()`), for example to show it next to `get_memory_budget_mb()` in a settings menu. Returns `0` if texture streaming does not run.

### get_memory_budget_mb
`int` **get_memory_budget_mb**() const

Returns the pending memory budget in MiB. See [`TextureStreamingSettings.memory_budget_mb`](Class-TextureStreamingSettings#memory_budget_mb).

### get_min_lod
`int` **get_min_lod**() const

Returns the pending best mip level. See [`TextureStreamingSettings.min_lod`](Class-TextureStreamingSettings#min_lod).

### get_unsupported_setting_names
`PackedStringArray` **get_unsupported_setting_names**() const

Returns the names of the values the current renderer ignores: all of them in the Compatibility renderer, none in Forward+ and Mobile. See [`SettingsServer.is_value_supported()`](Class-SettingsServer#is_value_supported).

### is_enabled
`bool` **is_enabled**() const

Returns the pending texture streaming (at the next start). See [`TextureStreamingSettings.enabled`](Class-TextureStreamingSettings#enabled).

### is_memory_budget_enabled
`bool` **is_memory_budget_enabled**() const

Returns the pending memory budget. See [`TextureStreamingSettings.memory_budget_enabled`](Class-TextureStreamingSettings#memory_budget_enabled).

### is_renderer_supported
`bool` **is_renderer_supported**() static

Returns `true` if the current renderer can stream textures (Forward+ and Mobile, not Compatibility).

### set_enabled
`void` **set_enabled**(enabled: `bool`)

Sets the texture streaming (at the next start) (setting `"enabled"`). See [`TextureStreamingSettings.enabled`](Class-TextureStreamingSettings#enabled).

### set_max_lod
`void` **set_max_lod**(lod: `int`)

Sets the worst mip level (setting `"max_lod"`). See [`TextureStreamingSettings.max_lod`](Class-TextureStreamingSettings#max_lod).

### set_memory_budget_enabled
`void` **set_memory_budget_enabled**(enabled: `bool`)

Sets the memory budget (setting `"memory_budget_enabled"`). See [`TextureStreamingSettings.memory_budget_enabled`](Class-TextureStreamingSettings#memory_budget_enabled).

### set_memory_budget_mb
`void` **set_memory_budget_mb**(mb: `int`)

Sets the memory budget in MiB (setting `"memory_budget_mb"`). See [`TextureStreamingSettings.memory_budget_mb`](Class-TextureStreamingSettings#memory_budget_mb).

### set_min_lod
`void` **set_min_lod**(lod: `int`)

Sets the best mip level (setting `"min_lod"`). See [`TextureStreamingSettings.min_lod`](Class-TextureStreamingSettings#min_lod).

## Example

**GDScript**
```gdscript
func _ready():
	if not Engine.has_singleton("TextureStreamingSettingsServer"):
		$Streaming.hide() # Built without the texture_streaming module (Web).
		return
	var streaming = Engine.get_singleton("TextureStreamingSettingsServer")
	$Streaming/Budget.value = streaming.get_memory_budget_mb()
	streaming.restart_required.connect(func(_names): $RestartHint.show())

func _on_budget_value_changed(value):
	Engine.get_singleton("TextureStreamingSettingsServer").set_memory_budget_mb(int(value))
```

**C#**
```csharp
public override void _Ready()
{
    if (!Engine.HasSingleton("TextureStreamingSettingsServer"))
    {
        GetNode<Control>("Streaming").Hide(); // Built without the texture_streaming module (Web).
        return;
    }
    GodotObject streaming = Engine.GetSingleton("TextureStreamingSettingsServer");
    GetNode<SpinBox>("Streaming/Budget").Value = streaming.Call("get_memory_budget_mb").AsInt32();
}
```

## Guides

- [Guide: Texture-Settings](Texture-Settings)
- [Guide: Settings-Servers](Settings-Servers)
- [Texture Streaming Settings](Texture-Streaming-Settings)
