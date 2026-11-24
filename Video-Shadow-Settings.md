# Video shadow settings

`VideoShadowSettingsServer` (domain `video_shadow`) covers shadow quality: the size and bit depth of the directional shadow map and the positional (omni and spot) shadow atlas, the subdivision of its four quadrants and the soft shadow filter quality of both light kinds. It applies to the root viewport (atlas values) and `RenderingServer` (directional atlas and filter quality, global) in `APPLY_PHASE_SCENE`.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Values](#values)<br>
3\. [Methods worth knowing](#methods-worth-knowing)<br>
4\. [Signals](#signals)<br>
5\. [Storage](#storage)<br>
6\. [Notes](#notes)<br>
7\. [UI binding](#ui-binding)
<!-- /toc -->

## Quick start

Read, change, apply and save through the server. In C#, the methods of `SettingsServer` go through `Singleton`.

**GDScript**
```gdscript
VideoShadowSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
print(VideoShadowSettingsServer.get_directional_shadow_atlas_size())      # read
VideoShadowSettingsServer.set_directional_shadow_atlas_size(2048)         # change (pending)
VideoShadowSettingsServer.set_directional_soft_shadow_filter_quality(RenderingServer.SHADOW_QUALITY_SOFT_LOW)
VideoShadowSettingsServer.set_positional_shadow_atlas_size(0)             # 0 turns omni and spot shadows off
VideoShadowSettingsServer.apply()
VideoShadowSettingsServer.save()
```

**C#**
```csharp
VideoShadowSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(VideoShadowSettingsServer.GetDirectionalShadowAtlasSize());
VideoShadowSettingsServer.SetDirectionalShadowAtlasSize(2048);
VideoShadowSettingsServer.SetDirectionalSoftShadowFilterQuality(RenderingServer.ShadowQuality.SoftLow);
VideoShadowSettingsServer.SetPositionalShadowAtlasSize(0);
VideoShadowSettingsServer.Singleton.Apply();
VideoShadowSettingsServer.Singleton.Save();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_shadow_settings_server.hpp>
using namespace godot;

VideoShadowSettingsServer *shadow = VideoShadowSettingsServer::get_singleton();
shadow->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
shadow->set_directional_shadow_atlas_size(2048);
shadow->set_directional_soft_shadow_filter_quality(RenderingServer::SHADOW_QUALITY_SOFT_LOW);
shadow->set_positional_shadow_atlas_size(0);
shadow->apply();
shadow->save();
```

## Values

One record, `VideoShadowSettings`. Sizes are rounded up to a power of two and clamped to 256 to 16384 (the stored value is the size the atlas really gets); `0` is allowed for the positional atlas. All values work in every renderer.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `directional_shadow_atlas_size` | `int` | `4096` (`.mobile`: 2048) | `RenderingServer.directional_shadow_atlas_set_size()` (global) | no | - |
| `directional_shadow_16_bits` | `bool` | `true` | same call | no | - |
| `directional_soft_shadow_filter_quality` | `RenderingServer.ShadowQuality` | `2` (`.mobile`: hard) | `RenderingServer.directional_soft_shadow_filter_set_quality()` (global) | no | Web: 3 levels only |
| `positional_shadow_atlas_size` | `int`, `0` = off | `4096` (`.mobile`: 2048) | `Viewport.positional_shadow_atlas_size` | no | - |
| `positional_shadow_atlas_16_bits` | `bool` | `true` | `Viewport.positional_shadow_atlas_16_bits` | no | - |
| `positional_shadow_atlas_quad_0` ... `quad_3` | `Viewport.PositionalShadowAtlasQuadrantSubdiv` | `2`, `2`, `3`, `4` | `Viewport.positional_shadow_atlas_quad_*` | no | - |
| `positional_soft_shadow_filter_quality` | `RenderingServer.ShadowQuality` | `2` (`.mobile`: hard) | `RenderingServer.positional_soft_shadow_filter_set_quality()` (global) | no | Web: 3 levels only |

The Compatibility renderer (default on the Web) has three filter levels: hard, PCF 5 samples (`SOFT_LOW`, `SOFT_MEDIUM`) and PCF 13 samples (`SOFT_HIGH`, `SOFT_ULTRA`); `SOFT_VERY_LOW` is hard there.


## Methods worth knowing

| Method | Use |
|---|---|
| `get/set_directional_shadow_atlas_size()`, `is/set_directional_shadow_16_bits()` | directional shadow map |
| `get/set_positional_shadow_atlas_size()`, `is/set_positional_shadow_atlas_16_bits()` | positional atlas |
| `get/set_positional_shadow_atlas_quadrant_subdiv(quadrant, subdiv)` | quadrant `0` to `3` |
| `get/set_directional_soft_shadow_filter_quality()`, `get/set_positional_soft_shadow_filter_quality()` | soft shadow filter |
| `get_unsupported_setting_names()`, `is_renderer_supported(name)` | empty in all renderers |
| `add_viewport(viewport)`, `remove_viewport()`, `has_viewport()` | give extra viewports (a `SubViewport` for the game world) the per-viewport values; the root and every viewport in `get_viewport_group()` get them automatically |
| `is_value_supported(name)`, `apply()`, `revert()`, `reset_to_defaults()`, `reset_value()`, `save()` | from `SettingsServer`; in C# through `Singleton` |


## Signals

The signals of `SettingsServer`; the domain adds none.

| Signal | When it fires | Typical use |
|---|---|---|
| `value_changed(name, value)` | a pending value changed (in manual mode before it is applied) | update the control of that value |
| `applied(names)` | values were pushed to the engine, also when a canceled confirmation restores the old ones | refresh dependent UI |
| `reset()` | after `reset_to_defaults()` | reload all controls |
| `loaded()` | `load()` finished, also without a file | fill the menu at startup |
| `saved()` | `save()` wrote the file | show a "saved" hint |
| `read_from_engine_finished()` | `read_from_engine()` finished | resync the menu with the engine |
| `restart_required(names)` | a restart-flagged value differs from the one the engine started with | show a restart hint |
| `confirmation_requested(timeout_sec)`, `confirmation_finished(kept)` | `apply_with_confirmation()` started or ended | countdown dialog with keep and revert |


## Storage

| | |
|---|---|
| File | `user://settings/video_shadow.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV |
| Project defaults | `rendering/lights_and_shadows/directional_shadow/*` and `rendering/lights_and_shadows/positional_shadow/*` with their feature overrides; a resource in `settings/defaults/video_shadow` replaces them |

Order of precedence: player's file > project settings; there are no command-line options.

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- Changing a size or bit depth frees the atlas; the renderer allocates the new one on the next frame that draws shadows (one slower frame, fine in a menu). Switching the 16-bit setting to a depth the project does not use compiles shadow pipelines on first use (one longer hitch, then cached).
- The global values have no getter in `RenderingServer`: `read_from_engine()` reads the viewport values back from the root viewport and keeps the global ones as pushed.
- VRAM: 4096 x 4096 at 16 bits is 32 MiB, 16384 x 16384 is 512 MiB. On mobile and in the browser, offer at most 4096.
- Platforms: all values on all platforms; Android and iOS defaults come from `.mobile` (2048, hard shadows); the Web uses the Compatibility filter levels.
- Not covered: per-light shadow settings (distance, splits, bias) and presets (#25).

## UI binding

A shadow quality option button sets both filter qualities. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [VideoShadowSettingsServer](Class-VideoShadowSettingsServer), [VideoShadowSettings](Class-VideoShadowSettings), [SettingsServer](Class-SettingsServer). See also [Video-Quality-Settings](Video-Quality-Settings), [Video-Texture-Settings](Video-Texture-Settings).
Issue: #23
