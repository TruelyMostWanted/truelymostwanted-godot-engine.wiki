# Video texture settings

Texture options let players trade sharpness for speed, and let pixel-art games stay crisp. Two ready-made [settings servers](Settings-Servers) cover them: `VideoTextureSettingsServer` for filtering (anisotropic filtering, mipmap bias, decal and projector filter) and the 2D options (default texture filter, pixel snapping, SDF), and `VideoTextureStreamingSettingsServer` for texture streaming (on or off, VRAM budget, mip levels).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Add an anisotropic filtering option](#add-an-anisotropic-filtering-option)<br>
3\. [Keep pixel art crisp](#keep-pixel-art-crisp)<br>
4\. [React when the texture filter changes](#react-when-the-texture-filter-changes)<br>
5\. [Limit the VRAM of texture streaming](#limit-the-vram-of-texture-streaming)<br>
6\. [Ship other defaults](#ship-other-defaults)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

Both servers are engine singletons. `VideoTextureSettingsServer` (domain `video_texture`) sets viewport properties on the root viewport (and viewports you add with `add_viewport()`) plus a few global `RenderingServer` values, before the main scene loads. `VideoTextureStreamingSettingsServer` (domain `video_texture_streaming`) changes the budget and mip levels at once; switching streaming on or off takes effect at the next start and emits `restart_required`.

Full API: [VideoTextureSettingsServer](Class-VideoTextureSettingsServer), [VideoTextureSettings](Class-VideoTextureSettings), [VideoTextureStreamingSettingsServer](Class-VideoTextureStreamingSettingsServer), [VideoTextureStreamingSettings](Class-VideoTextureStreamingSettings).

## Add an anisotropic filtering option

**GDScript**
```gdscript
func _on_anisotropy_item_selected(index: int) -> void:
	# 0 = off, 1 = 2×, 2 = 4×, 3 = 8×, 4 = 16×
	VideoTextureSettingsServer.set_anisotropic_filtering_level(index)
```

**C#**
```csharp
private void OnAnisotropyItemSelected(long index) =>
    VideoTextureSettingsServer.SetAnisotropicFilteringLevel((Viewport.AnisotropicFiltering)index);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_texture_settings_server.hpp>

VideoTextureSettingsServer::get_singleton()->set_anisotropic_filtering_level(Viewport::ANISOTROPY_16X);
```

## Keep pixel art crisp

Nearest filtering and pixel snapping avoid blurry or jittering sprites.

**GDScript**
```gdscript
VideoTextureSettingsServer.set_canvas_item_default_texture_filter(Viewport.DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST)
VideoTextureSettingsServer.set_snap_2d_transforms_to_pixel(true)
```

**C#**
```csharp
VideoTextureSettingsServer.SetCanvasItemDefaultTextureFilter(Viewport.DefaultCanvasItemTextureFilter.Nearest);
VideoTextureSettingsServer.SetSnap2DTransformsToPixel(true);
```

**C++ (GDExtension)**
```cpp
VideoTextureSettingsServer *texture = VideoTextureSettingsServer::get_singleton();
texture->set_canvas_item_default_texture_filter(Viewport::DEFAULT_CANVAS_ITEM_TEXTURE_FILTER_NEAREST);
texture->set_snap_2d_transforms_to_pixel(true);
```

## React when the texture filter changes

`canvas_item_default_texture_filter_changed(filter)` is emitted when the new filter is in use, for example to update a preview.

**GDScript**
```gdscript
func _ready() -> void:
	VideoTextureSettingsServer.canvas_item_default_texture_filter_changed.connect(func(filter):
			$Preview.texture_filter = CanvasItem.TEXTURE_FILTER_NEAREST if filter == 0 else CanvasItem.TEXTURE_FILTER_LINEAR)
```

**C#**
```csharp
VideoTextureSettingsServer.Singleton.CanvasItemDefaultTextureFilterChanged += filter =>
    GetNode<TextureRect>("Preview").TextureFilter = filter == Viewport.DefaultCanvasItemTextureFilter.Nearest
        ? CanvasItem.TextureFilterEnum.Nearest : CanvasItem.TextureFilterEnum.Linear;
```

**C++ (GDExtension)**
```cpp
VideoTextureSettingsServer::get_singleton()->connect("canvas_item_default_texture_filter_changed",
		callable_mp(this, &VideoMenu::on_texture_filter_changed));
```

## Limit the VRAM of texture streaming

The budget applies at once. Turning streaming itself on or off needs a restart; show a hint on `restart_required`.

**GDScript**
```gdscript
VideoTextureStreamingSettingsServer.set_memory_budget_enabled(true)
VideoTextureStreamingSettingsServer.set_memory_budget_mb(1024)
VideoTextureStreamingSettingsServer.restart_required.connect(func(names): $RestartHint.visible = not names.is_empty())
```

**C#**
```csharp
VideoTextureStreamingSettingsServer.SetMemoryBudgetEnabled(true);
VideoTextureStreamingSettingsServer.SetMemoryBudgetMb(1024);
VideoTextureStreamingSettingsServer.Singleton.RestartRequired += names => GetNode<Label>("RestartHint").Visible = names.Length > 0;
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_texture_streaming_settings_server.hpp>

VideoTextureStreamingSettingsServer *streaming = VideoTextureStreamingSettingsServer::get_singleton();
streaming->set_memory_budget_enabled(true);
streaming->set_memory_budget_mb(1024);
```

## Ship other defaults

Save a `VideoTextureSettings` resource as `.tres` and add the project setting `settings/defaults/video_texture` with its path. The same resource type is used in a [video preset](Video-Presets).

![Inspector of a VideoTextureSettings resource](images/Video-Texture-Settings/insp-video-texture-settings.png)

## Platforms

The filtering and 2D values work on every platform, including the single-threaded Web export; decal and projector filters need Forward+ or Mobile. Texture streaming needs Forward+ or Mobile (Vulkan on Android, Metal on iOS) and is not available on the Web (`VideoTextureStreamingSettingsServer.is_renderer_supported()`).

## Limitations

- No per-material or per-texture settings.
- A game that sets these viewport properties itself overrides the player's values until they are applied again.

Issues: #22, #173
