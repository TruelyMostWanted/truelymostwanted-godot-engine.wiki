# Video shadow settings

A ready-made settings domain on the base of [Settings-Servers](Settings-Servers) covers the shadow options of a graphics menu: shadow resolution, bit depth, how many omni and spot light shadows fit, and how soft the shadow edges are. It is an engine singleton, started automatically.

- `VideoShadowSettingsServer` (domain `video_shadow`): the directional shadow map, the positional shadow atlas (omni and spot lights) and the soft shadow filter quality. It loads `user://settings/video_shadow.ini` when the root viewport exists, before the main scene is loaded, and pushes every change at once.

| Setting | Engine target | Takes effect |
|---|---|---|
| `directional_shadow_atlas_size`, `directional_shadow_16_bits` | `RenderingServer.directional_shadow_atlas_set_size(size, is_16bits)` (global) | at once |
| `directional_soft_shadow_filter_quality` | `RenderingServer.directional_soft_shadow_filter_set_quality()` (global) | at once |
| `positional_shadow_atlas_size` | `Viewport.positional_shadow_atlas_size` | at once |
| `positional_shadow_atlas_16_bits` | `Viewport.positional_shadow_atlas_16_bits` | at once |
| `positional_shadow_atlas_quad_0` … `_3` | `Viewport.set_positional_shadow_atlas_quadrant_subdiv()` | at once |
| `positional_soft_shadow_filter_quality` | `RenderingServer.positional_soft_shadow_filter_set_quality()` (global) | at once |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Quadrant subdivisions](#quadrant-subdivisions)<br>
3\. [Further viewports](#further-viewports)<br>
4\. [Behavior](#behavior)<br>
5\. [Renderers](#renderers)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
func _ready():
	$ShadowSize.value = VideoShadowSettingsServer.get_directional_shadow_atlas_size()
	$ShadowQuality.selected = VideoShadowSettingsServer.get_directional_soft_shadow_filter_quality()
	$OmniShadows.button_pressed = VideoShadowSettingsServer.get_positional_shadow_atlas_size() > 0


func _on_shadow_size_value_changed(value):
	# Rounded up to a power of two and clamped to 256..16384. Applied and saved at once.
	VideoShadowSettingsServer.set_directional_shadow_atlas_size(int(value))


func _on_shadow_quality_item_selected(index):
	VideoShadowSettingsServer.set_directional_soft_shadow_filter_quality(index as RenderingServer.ShadowQuality)
	VideoShadowSettingsServer.set_positional_soft_shadow_filter_quality(index as RenderingServer.ShadowQuality)


func _on_omni_shadows_toggled(enabled):
	# 0 turns omni and spot light shadows off.
	VideoShadowSettingsServer.set_positional_shadow_atlas_size(4096 if enabled else 0)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<SpinBox>("ShadowSize").Value = VideoShadowSettingsServer.GetDirectionalShadowAtlasSize();
    GetNode<OptionButton>("ShadowQuality").Selected = (int)VideoShadowSettingsServer.GetDirectionalSoftShadowFilterQuality();
    GetNode<CheckBox>("OmniShadows").ButtonPressed = VideoShadowSettingsServer.GetPositionalShadowAtlasSize() > 0;
}

private void OnShadowSizeValueChanged(double value) => VideoShadowSettingsServer.SetDirectionalShadowAtlasSize((int)value);

private void OnShadowQualityItemSelected(long index)
{
    VideoShadowSettingsServer.SetDirectionalSoftShadowFilterQuality((RenderingServer.ShadowQuality)index);
    VideoShadowSettingsServer.SetPositionalSoftShadowFilterQuality((RenderingServer.ShadowQuality)index);
}

private void OnOmniShadowsToggled(bool enabled) => VideoShadowSettingsServer.SetPositionalShadowAtlasSize(enabled ? 4096 : 0);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_shadow_settings_server.hpp>

VideoShadowSettingsServer *shadow = VideoShadowSettingsServer::get_singleton();
shadow->set_directional_shadow_atlas_size(2048);
shadow->set_directional_soft_shadow_filter_quality(RenderingServer::SHADOW_QUALITY_SOFT_LOW);
shadow->set_positional_soft_shadow_filter_quality(RenderingServer::SHADOW_QUALITY_SOFT_LOW);
```

Startup: `video_shadow` is applied in `APPLY_PHASE_SCENE` (before the main scene). See [Settings-Servers](Settings-Servers).

## Quadrant subdivisions

The positional shadow atlas is split into four quadrants; each is split again into 1, 4, 16, 64, 256 or 1024 cells (or disabled). Every omni or spot light that casts a shadow takes one cell; closer lights get a cell in a quadrant with fewer, larger cells. More cells allow more shadowed lights at once, each with a smaller shadow.

**GDScript**
```gdscript
# Many small lights (for example torches): more, smaller cells.
for quadrant in 4:
	VideoShadowSettingsServer.set_positional_shadow_atlas_quadrant_subdiv(quadrant, Viewport.SHADOW_ATLAS_QUADRANT_SUBDIV_64)
```

**C#**
```csharp
// The C# names of the numbered constants are awkward; the values are 0 (disabled) to 6 (1024 cells).
for (int quadrant = 0; quadrant < 4; quadrant++)
{
    VideoShadowSettingsServer.SetPositionalShadowAtlasQuadrantSubdiv(quadrant, (Viewport.PositionalShadowAtlasQuadrantSubdiv)4);
}
```

**C++ (GDExtension)**
```cpp
for (int quadrant = 0; quadrant < 4; quadrant++) {
	VideoShadowSettingsServer::get_singleton()->set_positional_shadow_atlas_quadrant_subdiv(quadrant, Viewport::SHADOW_ATLAS_QUADRANT_SUBDIV_64);
}
```

The settings are stored one per quadrant (`positional_shadow_atlas_quad_0` … `_3`), like the `Viewport` properties.

## Further viewports

The positional atlas values also go to other viewports, for example a `SubViewport` that renders the 3D world:

```gdscript
# By hand: gets the current values at once and every later change.
VideoShadowSettingsServer.add_viewport($WorldViewport)

# Or by group: every Viewport in the group gets the values when it enters the tree.
$WorldViewport.add_to_group(VideoShadowSettingsServer.get_viewport_group()) # &"video_shadow_settings"
```

```csharp
VideoShadowSettingsServer.AddViewport(GetNode<SubViewport>("WorldViewport"));
GetNode<SubViewport>("WorldViewport").AddToGroup(VideoShadowSettingsServer.GetViewportGroup());
```

`remove_viewport()` stops the updates; a freed viewport is dropped on its own. The directional shadow map and both filter qualities are global (one per `RenderingServer`), not per viewport.

## Behavior

- **Order:** player's file > project settings. No command-line options.
- **Defaults** are the project settings `rendering/lights_and_shadows/directional_shadow/{size,16_bits,soft_shadow_filter_quality}` and `rendering/lights_and_shadows/positional_shadow/{atlas_size,atlas_16_bits,atlas_quadrant_0_subdiv … atlas_quadrant_3_subdiv,soft_shadow_filter_quality}` with their feature overrides (`.mobile` gives 2048 px and Hard shadows). A `VideoShadowSettings` resource named in `settings/defaults/video_shadow` replaces them. `reset_to_defaults()` brings the project values back.
- **Sizes:** rounded up to a power of two, like the renderers do, so the stored value is the size the atlas really gets (3000 becomes 4096). Out of range: clamped to 256 … 16384 with a warning. `positional_shadow_atlas_size = 0` disables omni and spot light shadows (a cheap "off" option).
- **Invalid enum values** fall back to the default with a warning.
- **Hitch:** changing a size or a bit depth frees the atlas; the renderer allocates the new one on the next frame that draws shadows and re-renders every shadow in it. Expect one slower frame, which is fine in a settings menu. Setting the same value again costs nothing. Changing the filter quality or a quadrant subdivision costs nothing beyond re-rendering the shadows.
- **16-bit switch:** Forward+ and Mobile precompile the shadow pipelines only for the bit depths in the project settings. Switching to a depth the project does not use compiles them on first use (one longer hitch, then cached).
- **Storage:** one record in the format of `settings/storage/format` (INI by default): `user://settings/video_shadow.ini`, plain INI that can be read and edited with any text editor.
- The global values have no getter in `RenderingServer`: `read_from_engine()` reads the viewport values back from the root viewport and keeps the global ones as pushed.
- A game that sets these properties on the root viewport itself overwrites the player's values until they are applied again. The domain is never applied to the editor itself.

## Renderers

Forward+, Mobile and Compatibility use every value; `get_unsupported_setting_names()` is empty. The Compatibility renderer has three filter levels only:

| `RenderingServer.ShadowQuality` | Forward+, Mobile | Compatibility |
|---|---|---|
| `SHADOW_QUALITY_HARD` | hard | hard |
| `SHADOW_QUALITY_SOFT_VERY_LOW` | soft, few samples | hard |
| `SHADOW_QUALITY_SOFT_LOW` | soft | PCF 5 samples |
| `SHADOW_QUALITY_SOFT_MEDIUM` | soft | PCF 5 samples |
| `SHADOW_QUALITY_SOFT_HIGH` | soft | PCF 13 samples |
| `SHADOW_QUALITY_SOFT_ULTRA` | soft, most samples | PCF 13 samples |

## Platforms

| | Windows | Linux | macOS | Android | iOS | Web |
|---|---|---|---|---|---|---|
| Default renderer | Forward+ | Forward+ | Forward+ | Mobile | Mobile | Compatibility |
| Atlas sizes, 16 bits, subdivisions | yes | yes | yes | yes | yes | yes |
| Soft shadow quality | 6 levels | 6 levels | 6 levels | 6 levels | 6 levels | 3 levels |
| Defaults | project | project | project | `.mobile` (2048, Hard) | `.mobile` (2048, Hard) | project |

Large atlases cost VRAM: 4096 × 4096 at 16 bits is 32 MiB, 16384 × 16384 is 512 MiB. On mobile devices and in the browser, offer at most 4096 in the menu; the renderer also clamps to the GPU's maximum texture size. The domain uses no threads and no files outside `user://`: it works the same in the single-threaded Web export.

## Limitations

- Main thread only, like every settings server.
- Shadow settings per light (distance, splits, bias) belong to the scene and are not part of the domain. Presets come with [#25](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/25).

Classes: [VideoShadowSettingsServer](Class-VideoShadowSettingsServer), [VideoShadowSettings](Class-VideoShadowSettings), [SettingsServer](Class-SettingsServer). See also [Video-Quality-Settings](Video-Quality-Settings), [Video-Texture-Settings](Video-Texture-Settings).
Issue: #23
