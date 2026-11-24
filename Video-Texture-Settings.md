# Video texture settings

Two ready-made settings domains on the base of [Settings-Servers](Settings-Servers) cover the texture options of a graphics menu: anisotropic filtering, the pixel-art filter and pixel snap, and the VRAM budget of texture streaming. Both are engine singletons, started automatically.

- `VideoTextureSettingsServer` (domain `video_texture`): texture filtering and Canvas2D. It loads `user://settings/video_texture.ini` when the root viewport exists, before the main scene is loaded, and pushes every change at once.
- `VideoTextureStreamingSettingsServer` (domain `video_texture_streaming`): texture streaming and its VRAM budget. It loads `user://settings/video_texture_streaming.ini` before the renderers start. It exists only in builds with the `texture_streaming` module (not in the Web export).

| Setting | Engine target | Takes effect |
|---|---|---|
| `anisotropic_filtering_level` | `Viewport.anisotropic_filtering_level` | at once |
| `texture_mipmap_bias` | `Viewport.texture_mipmap_bias` | at once |
| `light_projector_filter` | `RenderingServer.light_projectors_set_filter()` (global) | at once |
| `decal_filter` | `RenderingServer.decals_set_filter()` (global) | at once |
| `canvas_item_default_texture_filter` | `Viewport.canvas_item_default_texture_filter` | at once |
| `canvas_item_default_texture_repeat` | `Viewport.canvas_item_default_texture_repeat` | at once |
| `snap_2d_transforms_to_pixel` | `Viewport.snap_2d_transforms_to_pixel` | at once |
| `snap_2d_vertices_to_pixel` | `Viewport.snap_2d_vertices_to_pixel` | at once |
| `sdf_oversize`, `sdf_scale` | `Viewport.sdf_oversize`, `Viewport.sdf_scale` | at once |
| `canvas_shadow_atlas_size` | `RenderingServer.canvas_set_shadow_texture_size()` (global) | at once |
| `enabled` (streaming) | `ProjectSettings.rendering/textures/streaming/enabled` | next start |
| `memory_budget_enabled` (streaming) | `ProjectSettings.rendering/textures/streaming/memory_budget_enabled` | next frame |
| `memory_budget_mb` (streaming) | `TextureStreaming.memory_budget_mb_override` | at once |
| `min_lod`, `max_lod` (streaming) | `TextureStreaming.min_lod_override`, `TextureStreaming.max_lod_override` | at once |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Unsupported values](#unsupported-values)<br>
3\. [Texture streaming and restarts](#texture-streaming-and-restarts)<br>
4\. [Further viewports](#further-viewports)<br>
5\. [Behavior](#behavior)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
func _ready():
	$Anisotropy.selected = VideoTextureSettingsServer.get_anisotropic_filtering_level()
	$PixelSnap.button_pressed = VideoTextureSettingsServer.is_snap_2d_transforms_to_pixel_enabled()
	# Grey out what the current renderer ignores.
	$DecalFilter.disabled = not VideoTextureSettingsServer.is_value_supported(&"decal_filter")


func _on_anisotropy_item_selected(index):
	VideoTextureSettingsServer.set_anisotropic_filtering_level(index as Viewport.AnisotropicFiltering) # Applied and saved at once.


func _on_pixel_snap_toggled(enabled):
	VideoTextureSettingsServer.set_snap_2d_transforms_to_pixel(enabled)
	VideoTextureSettingsServer.set_canvas_item_default_texture_filter(
			Viewport.DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST if enabled else Viewport.DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_LINEAR)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<OptionButton>("Anisotropy").Selected = (int)VideoTextureSettingsServer.GetAnisotropicFilteringLevel();
    GetNode<CheckBox>("PixelSnap").ButtonPressed = VideoTextureSettingsServer.IsSnap2DTransformsToPixelEnabled();
    // Grey out what the current renderer ignores. Methods of SettingsServer go through Singleton.
    GetNode<OptionButton>("DecalFilter").Disabled = !VideoTextureSettingsServer.Singleton.IsValueSupported("decal_filter");
}

private void OnAnisotropyItemSelected(long index) => VideoTextureSettingsServer.SetAnisotropicFilteringLevel((Viewport.AnisotropicFiltering)index);

private void OnPixelSnapToggled(bool enabled)
{
    VideoTextureSettingsServer.SetSnap2DTransformsToPixel(enabled);
    VideoTextureSettingsServer.SetCanvasItemDefaultTextureFilter(enabled
            ? Viewport.DefaultCanvasItemTextureFilter.Nearest
            : Viewport.DefaultCanvasItemTextureFilter.Linear);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_texture_settings_server.hpp>

VideoTextureSettingsServer *texture = VideoTextureSettingsServer::get_singleton();
texture->set_anisotropic_filtering_level(Viewport::ANISOTROPY_8X);
texture->set_snap_2d_transforms_to_pixel(true);
texture->set_canvas_item_default_texture_filter(Viewport::DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST);
```

Startup: `video_texture` is applied in `APPLY_PHASE_SCENE` (before the main scene), `video_texture_streaming` in `APPLY_PHASE_PRE_DISPLAY` (before the renderers start). See [Settings-Servers](Settings-Servers).

## Unsupported values

Values the current renderer ignores are **stored** (the file stays valid everywhere), but **not pushed**; a warning names each skipped value once.

- `video_texture`: `light_projector_filter` and `decal_filter` are unsupported in the Compatibility renderer (no light projector filter, no decals). Every other value works in every renderer.
- `video_texture_streaming`: every value is unsupported in the Compatibility renderer. Forward+ and Mobile support all of them.
- `is_value_supported(name)` (on `SettingsServer`) returns `false` for them, `get_unsupported_setting_names()` lists them: grey the options out in the menu.
- `is_renderer_supported(name)` is the static check without the domain.

## Texture streaming and restarts

`VideoTextureStreamingSettingsServer` does not exist in every build. It is built and registered only with the `texture_streaming` module, which needs a `RenderingDevice`: it is missing in the Web export. Code that must run in every build reaches it through `Engine.get_singleton()`:

**GDScript**
```gdscript
func _ready():
	if not Engine.has_singleton("VideoTextureStreamingSettingsServer"):
		$Streaming.hide() # Built without the texture_streaming module (Web).
		return
	var streaming = Engine.get_singleton("VideoTextureStreamingSettingsServer")
	$Streaming/Enabled.button_pressed = streaming.is_enabled()
	$Streaming/Budget.value = streaming.get_memory_budget_mb()
	$Streaming/Enabled.disabled = not streaming.is_value_supported(&"enabled")
	streaming.restart_required.connect(func(_names): $RestartHint.show())
```

**C#**
```csharp
public override void _Ready()
{
    if (!Engine.HasSingleton("VideoTextureStreamingSettingsServer"))
    {
        GetNode<Control>("Streaming").Hide(); // Built without the texture_streaming module (Web).
        return;
    }
    GodotObject streaming = Engine.GetSingleton("VideoTextureStreamingSettingsServer");
    GetNode<CheckBox>("Streaming/Enabled").ButtonPressed = streaming.Call("is_enabled").AsBool();
    GetNode<SpinBox>("Streaming/Budget").Value = streaming.Call("get_memory_budget_mb").AsInt32();
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>

Engine *engine = Engine::get_singleton();
if (engine->has_singleton("VideoTextureStreamingSettingsServer")) {
	Object *streaming = engine->get_singleton("VideoTextureStreamingSettingsServer");
	streaming->call("set_memory_budget_enabled", true);
	streaming->call("set_memory_budget_mb", 512);
}
```

In builds with the module, C# also has the typed static class `VideoTextureStreamingSettingsServer`, as for the other domains.

**`enabled` needs a restart.** The renderers read `rendering/textures/streaming/enabled` once, while the scene shaders are compiled, and `TextureStreaming` starts its threads once at startup. The domain therefore stores the value and writes the project setting in `APPLY_PHASE_PRE_DISPLAY` of the next start. The value is flagged `SETTING_FLAG_RESTART_REQUIRED`: after a change, the signal `restart_required` is emitted and `get_restart_required_names()` (on `SettingsServer`) lists the names (here `enabled`), so that the menu can show a hint such as "Restart the game to apply".

The other streaming values need no restart: `memory_budget_enabled` takes effect on the next frame, `memory_budget_mb`, `min_lod` and `max_lod` at once. The project settings are changed for the running game only; they are never saved to `project.godot`, and the domain does not change them in the editor. `get_memory_budget_bytes_used()` returns the VRAM the streamed textures use now, to show next to the budget.

## Further viewports

The per-viewport values of `video_texture` also go to other viewports, for example a `SubViewport` that renders a pixel-art game at a low resolution:

```gdscript
# By hand: gets the current values at once and every later change.
VideoTextureSettingsServer.add_viewport($GameViewport)

# Or by group: every Viewport in the group gets the values when it enters the tree.
$GameViewport.add_to_group(VideoTextureSettingsServer.get_viewport_group()) # &"video_texture_settings"
```

```csharp
VideoTextureSettingsServer.AddViewport(GetNode<SubViewport>("GameViewport"));
GetNode<SubViewport>("GameViewport").AddToGroup(VideoTextureSettingsServer.GetViewportGroup());
```

`remove_viewport()` stops the updates; a freed viewport is dropped on its own. The global values (`light_projector_filter`, `decal_filter`, `canvas_shadow_atlas_size`) are not per viewport.

## Behavior

- **Order:** player's file > project settings. No command-line options.
- **Defaults** are the project settings (`rendering/textures/default_filters/*`, `rendering/textures/light_projectors/filter`, `rendering/textures/decals/filter`, `rendering/textures/canvas_textures/*`, `rendering/2d/snap/*`, `rendering/2d/sdf/*`, `rendering/2d/shadow_atlas/size`, `rendering/textures/streaming/*`) with their feature overrides (`.mobile`, `.ios`, `.macos`). A `VideoTextureSettings` or `VideoTextureStreamingSettings` resource named in `settings/defaults/video_texture` or `settings/defaults/video_texture_streaming` replaces them. `reset_to_defaults()` brings the project values back.
- **Player-facing streaming values:** `memory_budget_mb`, `min_lod` and `max_lod` are stored with the project values as defaults and pushed as overrides, so that a menu shows "512 MB" instead of "no override".
- **Ranges:** clamped with a warning: `texture_mipmap_bias` -2.0 to 2.0, `canvas_shadow_atlas_size` 128 to 16384 (the renderer rounds it to a power of two), `memory_budget_mb` 0 to 65535, `min_lod` and `max_lod` 0 to 13. Invalid enum values fall back to the default.
- **Storage:** one record per domain in the format of `settings/storage/format` (INI by default): `user://settings/video_texture.ini` and `user://settings/video_texture_streaming.ini`, plain INI that can be read and edited with any text editor.
- A game that sets these properties on the root viewport itself overwrites the player's values until they are applied again. The domains are never applied to the editor itself.

## Platforms

| | Windows | Linux | macOS | Android | iOS | Web |
|---|---|---|---|---|---|---|
| Default renderer | Forward+ | Forward+ | Forward+ | Mobile | Mobile | Compatibility |
| Anisotropy, mipmap bias | yes | yes | yes | yes | yes | yes (needs `GL_EXT_texture_filter_anisotropic`, in most browsers) |
| Canvas2D (filter, repeat, pixel snap, SDF, 2D shadow atlas) | yes | yes | yes | yes | yes | yes |
| Light projector / decal filter | yes | yes | yes | yes | yes | stored only |
| Texture streaming | Forward+, Mobile | Forward+, Mobile | Forward+, Mobile | Mobile (Vulkan) | Mobile (Metal) | module missing |

`is_value_supported()` reports what the running renderer and build can apply. `video_texture` uses no threads and no files outside `user://` and keeps a few bytes of state: it costs nothing extra on the Web.

## Limitations

- Main thread only, like every settings server. No per-material or per-texture settings, only viewport and renderer globals.
- Texture streaming has no effect in the Compatibility renderer and is missing in the Web export.

Classes: [VideoTextureSettingsServer](Class-VideoTextureSettingsServer), [VideoTextureSettings](Class-VideoTextureSettings), [VideoTextureStreamingSettingsServer](Class-VideoTextureStreamingSettingsServer), [VideoTextureStreamingSettings](Class-VideoTextureStreamingSettings), [SettingsServer](Class-SettingsServer). See also [Video-Quality-Settings](Video-Quality-Settings).
Issue: #22
