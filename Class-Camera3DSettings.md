# Camera3DSettings

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#28](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/28)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [Camera3DSettingsServer](Class-Camera3DSettingsServer): field of view, clip planes and motion values.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [enabled](#enabled)<br>
&emsp;4.2\. [far](#far)<br>
&emsp;4.3\. [field_of_view](#field_of_view)<br>
&emsp;4.4\. [head_bob_intensity](#head_bob_intensity)<br>
&emsp;4.5\. [keep_aspect](#keep_aspect)<br>
&emsp;4.6\. [motion_blur_intensity](#motion_blur_intensity)<br>
&emsp;4.7\. [near](#near)<br>
&emsp;4.8\. [shake_intensity](#shake_intensity)
<!-- /toc -->

## Description

The data of the settings domain `"camera_3d"`. [Camera3DSettingsServer](Class-Camera3DSettingsServer) keeps three copies of it (defaults, applied and pending values, see [`SettingsServer.get_settings()`](Class-SettingsServer#get_settings)) and stores it in `user://settings/camera.ini`. Change the values through the methods of [Camera3DSettingsServer](Class-Camera3DSettingsServer) or [`SettingsServer.set_value()`](Class-SettingsServer#set_value), not on the resource, so that they are validated and applied.

`enabled`, `field_of_view`, `keep_aspect`, `near` and `far` go to the [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html) nodes that [Camera3DSettingsServer](Class-Camera3DSettingsServer) manages. `shake_intensity`, `head_bob_intensity` and `motion_blur_intensity` are game-side values (`SettingsServer.SETTING_FLAG_NO_ENGINE_TARGET`): the engine has no camera shake, head bob or motion blur, so the game reads them.

The setters store values as they are; [Camera3DSettingsServer](Class-Camera3DSettingsServer) clamps values out of range with a warning when they are set or loaded.

It can also be used as the project defaults of the domain: save a `Camera3DSettings` as a `.tres` file and name it in the project setting `settings/camera_3d/defaults`.

**Note:** This class does not exist when the engine is built with `disable_3d=yes`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/camera_3d_settings.hpp>
#include <godot_cpp/classes/camera_3d_settings_server.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

Ref<Camera3DSettings> applied = Camera3DSettingsServer::get_singleton()->get_applied_settings();
UtilityFunctions::print("FOV: ", applied->get_field_of_view(), ", far: ", applied->get_far());
```

## Tutorials

- [Guide: Camera-3D-Settings](Camera-3D-Settings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [enabled](#enabled) | `true` |
| 0.1.0 | `float` | [far](#far) | `4000.0` |
| 0.1.0 | `float` | [field_of_view](#field_of_view) | `75.0` |
| 0.1.0 | `float` | [head_bob_intensity](#head_bob_intensity) | `1.0` |
| 0.1.0 | `Camera3D.KeepAspect` | [keep_aspect](#keep_aspect) | `1` |
| 0.1.0 | `float` | [motion_blur_intensity](#motion_blur_intensity) | `1.0` |
| 0.1.0 | `float` | [near](#near) | `0.05` |
| 0.1.0 | `float` | [shake_intensity](#shake_intensity) | `1.0` |

## Property Descriptions

### enabled
`bool` **enabled** = `true`
- `void set_enabled(value: bool)`
- `bool is_enabled()`

If `true`, the managed cameras use `field_of_view`, `keep_aspect`, `near` and `far`. If `false`, they get their authored values back (the values they had before they got the settings); the stored values are kept. Takes effect at once.

### far
`float` **far** = `4000.0`
- `void set_far(value: float)`
- `float get_far()`

The distance of the far clip plane in meters, pushed to `Camera3D.far`. A camera always gets at least `near` + `0.01`. Valid range: `0.01` to `1000000`. Takes effect at once.

### field_of_view
`float` **field_of_view** = `75.0`
- `void set_field_of_view(value: float)`
- `float get_field_of_view()`

The field of view in degrees, pushed to `Camera3D.fov`. Vertical or horizontal depending on `keep_aspect`. Valid range: `1` to `179`. Takes effect at once.

### head_bob_intensity
`float` **head_bob_intensity** = `1.0`
- `void set_head_bob_intensity(value: float)`
- `float get_head_bob_intensity()`

Game-side value: how strongly the camera bobs while the player walks, `0` (off) to `1` (full). The game multiplies its head bob with it. Never pushed to the engine.

### keep_aspect
`Camera3D.KeepAspect` **keep_aspect** = `1`
- `void set_keep_aspect(value: Camera3D.KeepAspect)`
- `Camera3D.KeepAspect get_keep_aspect()`

Which axis `field_of_view` is measured on, pushed to `Camera3D.keep_aspect`. `Camera3D.KEEP_HEIGHT` (default): vertical FOV, the view gets wider on wide screens. `Camera3D.KEEP_WIDTH`: horizontal FOV, as many PC games show it. Takes effect at once.

### motion_blur_intensity
`float` **motion_blur_intensity** = `1.0`
- `void set_motion_blur_intensity(value: float)`
- `float get_motion_blur_intensity()`

Game-side value: the strength of the game's motion blur effect, `0` (off) to `1` (full). Never pushed to the engine.

### near
`float` **near** = `0.05`
- `void set_near(value: float)`
- `float get_near()`

The distance of the near clip plane in meters, pushed to `Camera3D.near`. Valid range: `0.001` to `10`. Takes effect at once.

### shake_intensity
`float` **shake_intensity** = `1.0`
- `void set_shake_intensity(value: float)`
- `float get_shake_intensity()`

Game-side value: how strongly the camera shakes (hits, explosions), `0` (off) to `1` (full). The game multiplies its shake with it. Never pushed to the engine.
