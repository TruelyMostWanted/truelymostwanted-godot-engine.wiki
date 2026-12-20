# TextureStreamingSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#243](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/243)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [TextureStreamingSettingsServer](Class-TextureStreamingSettingsServer): texture streaming and its VRAM budget.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [enabled](#enabled)<br>
&emsp;3.2\. [max_lod](#max_lod)<br>
&emsp;3.3\. [memory_budget_enabled](#memory_budget_enabled)<br>
&emsp;3.4\. [memory_budget_mb](#memory_budget_mb)<br>
&emsp;3.5\. [min_lod](#min_lod)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The data of the settings domain `"texture_streaming"`. [TextureStreamingSettingsServer](Class-TextureStreamingSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/texture_streaming.ini`. Change the values through the methods of [TextureStreamingSettingsServer](Class-TextureStreamingSettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

The setters store values as they are; [TextureStreamingSettingsServer](Class-TextureStreamingSettingsServer) clamps values out of range with a warning when they are set or loaded.

**Note:** This class only exists when the engine is built with the `texture_streaming` module (not in the Web export, which has no [RenderingDevice](https://docs.godotengine.org/en/stable/classes/class_renderingdevice.html)).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [enabled](#enabled) | `false` |
| 0.1.0 | `int` | [max_lod](#max_lod) | `3` |
| 0.1.0 | `bool` | [memory_budget_enabled](#memory_budget_enabled) | `false` |
| 0.1.0 | `int` | [memory_budget_mb](#memory_budget_mb) | `512` |
| 0.1.0 | `int` | [min_lod](#min_lod) | `0` |

## Property Descriptions

### enabled
`bool` **enabled** = `false`
- `void set_enabled(value: bool)`
- `bool is_enabled()`

If `true`, textures imported with streaming are streamed: only the mip levels the camera needs are kept in VRAM. Written to `ProjectSettings.rendering/textures/streaming/enabled` before the renderers start, so a change takes effect at the **next start** of the game (`SettingsServer.SETTING_FLAG_RESTART_REQUIRED`): the renderers compile the streaming shader path and [TextureStreaming](https://docs.godotengine.org/en/stable/classes/class_texturestreaming.html) starts its threads only at startup. Forward+ and Mobile only.

### max_lod
`int` **max_lod** = `3`
- `void set_max_lod(value: int)`
- `int get_max_lod()`

The worst mip level streamed textures may drop to, pushed to `TextureStreaming.max_lod_override`. Valid range: `0` to `13`. Takes effect at once.

### memory_budget_enabled
`bool` **memory_budget_enabled** = `false`
- `void set_memory_budget_enabled(value: bool)`
- `bool is_memory_budget_enabled()`

If `true`, texture streaming keeps the streamed textures within `memory_budget_mb` by lowering their mip levels. Written to `ProjectSettings.rendering/textures/streaming/memory_budget_enabled`, which [TextureStreaming](https://docs.godotengine.org/en/stable/classes/class_texturestreaming.html) reads again when the project settings change: takes effect on the next frame.

### memory_budget_mb
`int` **memory_budget_mb** = `512`
- `void set_memory_budget_mb(value: int)`
- `int get_memory_budget_mb()`

The VRAM budget of streamed textures in MiB, pushed to `TextureStreaming.memory_budget_mb_override`. Used while `memory_budget_enabled` is on. Lower values use less VRAM and show blurrier textures. Valid range: `0` to `65535`. Takes effect at once.

### min_lod
`int` **min_lod** = `0`
- `void set_min_lod(value: int)`
- `int get_min_lod()`

The best mip level streamed textures may use (`0` = full resolution), pushed to `TextureStreaming.min_lod_override`. `1` halves the largest texture size and saves about three quarters of the VRAM of streamed textures. Valid range: `0` to `13`. Takes effect at once.

## Example

**GDScript**
```gdscript
var streaming = Engine.get_singleton("TextureStreamingSettingsServer")
var applied: TextureStreamingSettings = streaming.get_applied_settings()
print("Streaming: ", applied.enabled, ", budget: ", applied.memory_budget_mb, " MiB")
```

**C#**
```csharp
GodotObject streaming = Engine.GetSingleton("TextureStreamingSettingsServer");
var applied = (TextureStreamingSettings)streaming.Call("get_applied_settings").AsGodotObject();
GD.Print("Streaming: ", applied.Enabled, ", budget: ", applied.MemoryBudgetMb, " MiB");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/resource.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

Object *streaming = Engine::get_singleton()->get_singleton("TextureStreamingSettingsServer");
if (streaming) {
	Ref<Resource> applied = streaming->call("get_applied_settings");
	UtilityFunctions::print("Streaming: ", applied->get("enabled"), ", budget: ", applied->get("memory_budget_mb"), " MiB");
}
```

## Guides

- [Guide: Texture-Settings](Texture-Settings)
- [Guide: Settings-Servers](Settings-Servers)
- [Texture Streaming Settings](Texture-Streaming-Settings)
