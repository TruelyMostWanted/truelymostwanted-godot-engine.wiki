# Camera3DSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#28](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/28)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings server for the player camera: field of view, clip planes and motion values.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [far_changed(far: `float`)](#far_changedfar-float)<br>
&emsp;3.2\. [field_of_view_changed(fov: `float`)](#field_of_view_changedfov-float)<br>
&emsp;3.3\. [head_bob_intensity_changed(intensity: `float`)](#head_bob_intensity_changedintensity-float)<br>
&emsp;3.4\. [keep_aspect_changed(keep_aspect: `Camera3D.KeepAspect`)](#keep_aspect_changedkeep_aspect-camera3dkeepaspect)<br>
&emsp;3.5\. [motion_blur_intensity_changed(intensity: `float`)](#motion_blur_intensity_changedintensity-float)<br>
&emsp;3.6\. [near_changed(near: `float`)](#near_changednear-float)<br>
&emsp;3.7\. [shake_intensity_changed(intensity: `float`)](#shake_intensity_changedintensity-float)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_camera](#add_camera)<br>
&emsp;4.2\. [apply_to_cameras](#apply_to_cameras)<br>
&emsp;4.3\. [get_camera_group](#get_camera_group)<br>
&emsp;4.4\. [get_far](#get_far)<br>
&emsp;4.5\. [get_field_of_view](#get_field_of_view)<br>
&emsp;4.6\. [get_head_bob_intensity](#get_head_bob_intensity)<br>
&emsp;4.7\. [get_keep_aspect](#get_keep_aspect)<br>
&emsp;4.8\. [get_managed_cameras](#get_managed_cameras)<br>
&emsp;4.9\. [get_motion_blur_intensity](#get_motion_blur_intensity)<br>
&emsp;4.10\. [get_near](#get_near)<br>
&emsp;4.11\. [get_shake_intensity](#get_shake_intensity)<br>
&emsp;4.12\. [has_camera](#has_camera)<br>
&emsp;4.13\. [is_enabled](#is_enabled)<br>
&emsp;4.14\. [remove_camera](#remove_camera)<br>
&emsp;4.15\. [set_enabled](#set_enabled)<br>
&emsp;4.16\. [set_far](#set_far)<br>
&emsp;4.17\. [set_field_of_view](#set_field_of_view)<br>
&emsp;4.18\. [set_head_bob_intensity](#set_head_bob_intensity)<br>
&emsp;4.19\. [set_keep_aspect](#set_keep_aspect)<br>
&emsp;4.20\. [set_motion_blur_intensity](#set_motion_blur_intensity)<br>
&emsp;4.21\. [set_near](#set_near)<br>
&emsp;4.22\. [set_shake_intensity](#set_shake_intensity)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`Camera3DSettingsServer` is the settings domain `"camera_3d"`: it stores the field of view, whether it is vertical or horizontal, the near and far clip plane, and the game-side motion values (camera shake, head bob, motion blur) for the player. The settings resource is a [Camera3DSettings](Class-Camera3DSettings); the file is `user://settings/camera_3d.ini` by default, in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`).

**Which cameras:** every [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html) in the group `"camera_3d_settings"` (`get_camera_group()`) gets the values when it enters the scene tree, also after a scene change, and every later change at once. Cameras can also be passed to `add_camera()`. Cameras outside the group, such as cutscene cameras, are never changed, also when they are current. In the editor, the cameras of the edited scene are not changed.

**Authored values:** the first time a camera gets the settings, its own `Camera3D.fov`, `Camera3D.keep_aspect`, `Camera3D.near` and `Camera3D.far` are remembered. `remove_camera()` and [`Camera3DSettings.enabled`](Class-Camera3DSettings#enabled) = `false` give them back.

The defaults are the project settings `ProjectSettings.settings/camera_3d/field_of_view`, `ProjectSettings.settings/camera_3d/keep_aspect`, `ProjectSettings.settings/camera_3d/near` and `ProjectSettings.settings/camera_3d/far`. The domain is applied in `SettingsServer.APPLY_PHASE_SCENE`, before the main scene is loaded. Values out of range are clamped with a warning.

**Note:** This class does not exist when the engine is built with `disable_3d=yes`.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/camera3d.hpp>
#include <godot_cpp/classes/camera_3d_settings_server.hpp>

Camera3DSettingsServer *camera_settings = Camera3DSettingsServer::get_singleton();
camera_settings->set_field_of_view(90.0);
camera_settings->set_keep_aspect(Camera3D::KEEP_WIDTH);
camera->add_to_group(Camera3DSettingsServer::get_camera_group());
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_camera](#add_camera)(camera: `Camera3D`) |
| 0.1.0 | `void` | [apply_to_cameras](#apply_to_cameras)() |
| 0.1.0 | `StringName` | [get_camera_group](#get_camera_group)() static |
| 0.1.0 | `float` | [get_far](#get_far)() const |
| 0.1.0 | `float` | [get_field_of_view](#get_field_of_view)() const |
| 0.1.0 | `float` | [get_head_bob_intensity](#get_head_bob_intensity)() const |
| 0.1.0 | `Camera3D.KeepAspect` | [get_keep_aspect](#get_keep_aspect)() const |
| 0.1.0 | `Camera3D[]` | [get_managed_cameras](#get_managed_cameras)() const |
| 0.1.0 | `float` | [get_motion_blur_intensity](#get_motion_blur_intensity)() const |
| 0.1.0 | `float` | [get_near](#get_near)() const |
| 0.1.0 | `float` | [get_shake_intensity](#get_shake_intensity)() const |
| 0.1.0 | `bool` | [has_camera](#has_camera)(camera: `Camera3D`) const |
| 0.1.0 | `bool` | [is_enabled](#is_enabled)() const |
| 0.1.0 | `void` | [remove_camera](#remove_camera)(camera: `Camera3D`) |
| 0.1.0 | `void` | [set_enabled](#set_enabled)(enabled: `bool`) |
| 0.1.0 | `void` | [set_far](#set_far)(far: `float`) |
| 0.1.0 | `void` | [set_field_of_view](#set_field_of_view)(degrees: `float`) |
| 0.1.0 | `void` | [set_head_bob_intensity](#set_head_bob_intensity)(intensity: `float`) |
| 0.1.0 | `void` | [set_keep_aspect](#set_keep_aspect)(keep_aspect: `Camera3D.KeepAspect`) |
| 0.1.0 | `void` | [set_motion_blur_intensity](#set_motion_blur_intensity)(intensity: `float`) |
| 0.1.0 | `void` | [set_near](#set_near)(near: `float`) |
| 0.1.0 | `void` | [set_shake_intensity](#set_shake_intensity)(intensity: `float`) |

## Signals

### far_changed(far: `float`)

Emitted once when a changed [`Camera3DSettings.far`](Class-Camera3DSettings#far) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it to adapt fog or level of detail to the view distance.

### field_of_view_changed(fov: `float`)

Emitted once when a changed [`Camera3DSettings.field_of_view`](Class-Camera3DSettings#field_of_view) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Use it for cameras that the domain does not manage, for example a weapon camera.

### head_bob_intensity_changed(intensity: `float`)

Emitted once when a changed [`Camera3DSettings.head_bob_intensity`](Class-Camera3DSettings#head_bob_intensity) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Scale the head bob of the game by it.

### keep_aspect_changed(keep_aspect: `Camera3D.KeepAspect`)

Emitted once when a changed [`Camera3DSettings.keep_aspect`](Class-Camera3DSettings#keep_aspect) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### motion_blur_intensity_changed(intensity: `float`)

Emitted once when a changed [`Camera3DSettings.motion_blur_intensity`](Class-Camera3DSettings#motion_blur_intensity) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Scale the motion blur effect of the game by it.

### near_changed(near: `float`)

Emitted once when a changed [`Camera3DSettings.near`](Class-Camera3DSettings#near) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

### shake_intensity_changed(intensity: `float`)

Emitted once when a changed [`Camera3DSettings.shake_intensity`](Class-Camera3DSettings#shake_intensity) reached the engine: by [`SettingsServer.apply()`](Class-SettingsServer#apply) (also at startup after the settings file is loaded, and after [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) in `SettingsServer.APPLY_MODE_IMMEDIATE`), [`SettingsServer.apply_with_confirmation()`](Class-SettingsServer#apply_with_confirmation), [`SettingsServer.cancel_confirmation()`](Class-SettingsServer#cancel_confirmation) (with the restored value) or a session override. Not emitted for pending changes in `SettingsServer.APPLY_MODE_MANUAL`; [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) reports those.

Scale the camera shake of the game by it.

## Method Descriptions

### add_camera
`void` **add_camera**(camera: `Camera3D`)

Gives the settings to `camera` now and on every later change, for example a camera created in code or one that is not in the group. Its authored values are remembered the first time. Calling it again does nothing more.

### apply_to_cameras
`void` **apply_to_cameras**()

Gives the settings to every camera in the group `get_camera_group()` that has not got them yet. Use it after adding a camera to the group while it is already in the scene tree; cameras that enter the tree in the group get the values without it.

### get_camera_group
`StringName` **get_camera_group**() static

Returns the group of the cameras that get the settings when they enter the scene tree: `"camera_3d_settings"`.

### get_far
`float` **get_far**() const

Returns the pending far clip plane distance. See [`Camera3DSettings.far`](Class-Camera3DSettings#far).

### get_field_of_view
`float` **get_field_of_view**() const

Returns the pending field of view in degrees. See [`Camera3DSettings.field_of_view`](Class-Camera3DSettings#field_of_view).

### get_head_bob_intensity
`float` **get_head_bob_intensity**() const

Returns the pending head bob intensity. See [`Camera3DSettings.head_bob_intensity`](Class-Camera3DSettings#head_bob_intensity).

### get_keep_aspect
`Camera3D.KeepAspect` **get_keep_aspect**() const

Returns the pending FOV axis. See [`Camera3DSettings.keep_aspect`](Class-Camera3DSettings#keep_aspect).

### get_managed_cameras
`Camera3D[]` **get_managed_cameras**() const

Returns the cameras that have the settings now: the cameras in the group that entered the tree and the cameras passed to `add_camera()`, without those freed or passed to `remove_camera()`.

### get_motion_blur_intensity
`float` **get_motion_blur_intensity**() const

Returns the pending motion blur intensity. See [`Camera3DSettings.motion_blur_intensity`](Class-Camera3DSettings#motion_blur_intensity).

### get_near
`float` **get_near**() const

Returns the pending near clip plane distance. See [`Camera3DSettings.near`](Class-Camera3DSettings#near).

### get_shake_intensity
`float` **get_shake_intensity**() const

Returns the pending camera shake intensity. See [`Camera3DSettings.shake_intensity`](Class-Camera3DSettings#shake_intensity).

### has_camera
`bool` **has_camera**(camera: `Camera3D`) const

Returns `true` if `camera` has the settings (see `get_managed_cameras()`).

### is_enabled
`bool` **is_enabled**() const

Returns `true` if the managed cameras use the settings. See [`Camera3DSettings.enabled`](Class-Camera3DSettings#enabled).

### remove_camera
`void` **remove_camera**(camera: `Camera3D`)

Gives `camera` its authored values back and stops changing it. A camera still in the group gets the settings again when it enters the tree the next time; remove it from the group first if it should keep its own values.

### set_enabled
`void` **set_enabled**(enabled: `bool`)

Turns the settings on or off for the managed cameras. See [`Camera3DSettings.enabled`](Class-Camera3DSettings#enabled).

### set_far
`void` **set_far**(far: `float`)

Sets the far clip plane distance in meters. See [`Camera3DSettings.far`](Class-Camera3DSettings#far).

### set_field_of_view
`void` **set_field_of_view**(degrees: `float`)

Sets the field of view in degrees. See [`Camera3DSettings.field_of_view`](Class-Camera3DSettings#field_of_view).

### set_head_bob_intensity
`void` **set_head_bob_intensity**(intensity: `float`)

Sets the head bob intensity (`0` to `1`). See [`Camera3DSettings.head_bob_intensity`](Class-Camera3DSettings#head_bob_intensity).

### set_keep_aspect
`void` **set_keep_aspect**(keep_aspect: `Camera3D.KeepAspect`)

Sets the axis the field of view is measured on. See [`Camera3DSettings.keep_aspect`](Class-Camera3DSettings#keep_aspect).

### set_motion_blur_intensity
`void` **set_motion_blur_intensity**(intensity: `float`)

Sets the motion blur intensity (`0` to `1`). See [`Camera3DSettings.motion_blur_intensity`](Class-Camera3DSettings#motion_blur_intensity).

### set_near
`void` **set_near**(near: `float`)

Sets the near clip plane distance in meters. See [`Camera3DSettings.near`](Class-Camera3DSettings#near).

### set_shake_intensity
`void` **set_shake_intensity**(intensity: `float`)

Sets the camera shake intensity (`0` to `1`). See [`Camera3DSettings.shake_intensity`](Class-Camera3DSettings#shake_intensity).

## Example

**GDScript**
```gdscript
func _ready():
	var camera_3d_settings = Engine.get_singleton("Camera3DSettingsServer")
	$Menu/FieldOfView.value = camera_3d_settings.get_field_of_view()
	# The player camera of every level gets the values.
	$Player/Camera3D.add_to_group(Camera3DSettingsServer.get_camera_group())

func _on_field_of_view_value_changed(value):
	Engine.get_singleton("Camera3DSettingsServer").set_field_of_view(value)

func shake(strength):
	var intensity = Engine.get_singleton("Camera3DSettingsServer").get_shake_intensity()
	$ShakeEffect.start(strength * intensity)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<HSlider>("Menu/FieldOfView").Value = Camera3DSettingsServer.GetFieldOfView();
    // The player camera of every level gets the values.
    GetNode<Camera3D>("Player/Camera3D").AddToGroup(Camera3DSettingsServer.GetCameraGroup());
}

private void OnFieldOfViewValueChanged(double value)
{
    Camera3DSettingsServer.SetFieldOfView((float)value);
}
```

## Guides

- [Guide: Camera-3D-Settings](Camera-3D-Settings)
- [Guide: Settings-Servers](Settings-Servers)
