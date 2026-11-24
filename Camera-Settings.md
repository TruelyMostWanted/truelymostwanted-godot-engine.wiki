# Camera settings

`CameraSettingsServer` (domain `camera`) is a ready-made settings domain on the base of [Settings-Servers](Settings-Servers). It is an engine singleton, started automatically. It loads `user://settings/camera.ini` when the SceneTree exists, before the main scene is loaded, and gives the field of view and the clip planes to the player cameras: every `Camera3D` in the group `camera_settings`, also after a scene change. Cutscene cameras and other cameras outside the group keep their own values.

| Setting | Target | Takes effect |
|---|---|---|
| `enabled` | on: the settings; off: the authored values of each camera | at once |
| `field_of_view` | `Camera3D.fov` (degrees, 1-179) | at once |
| `keep_aspect` | `Camera3D.keep_aspect` (`KEEP_HEIGHT` = vertical FOV, `KEEP_WIDTH` = horizontal FOV) | at once |
| `near`, `far` | `Camera3D.near`, `Camera3D.far` (meters) | at once |
| `shake_intensity` | game-side (0-1) | read by the game |
| `head_bob_intensity` | game-side (0-1) | read by the game |
| `motion_blur_intensity` | game-side (0-1) | read by the game |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Which cameras](#which-cameras)<br>
3\. [Authored values](#authored-values)<br>
4\. [Horizontal or vertical FOV](#horizontal-or-vertical-fov)<br>
5\. [Motion values](#motion-values)<br>
6\. [Behavior](#behavior)<br>
7\. [Platforms](#platforms)
<!-- /toc -->

## Quick start

Put the player camera into the group `camera_settings` (in the editor: Node dock, Groups, or in code), then connect the menu.

**GDScript**
```gdscript
func _ready():
	$FieldOfView.value = CameraSettingsServer.get_field_of_view()
	$HorizontalFov.button_pressed = CameraSettingsServer.get_keep_aspect() == Camera3D.KEEP_WIDTH


func _on_field_of_view_value_changed(value):
	CameraSettingsServer.set_field_of_view(value) # Applied to the player camera and saved at once.


func _on_horizontal_fov_toggled(enabled):
	CameraSettingsServer.set_keep_aspect(Camera3D.KEEP_WIDTH if enabled else Camera3D.KEEP_HEIGHT)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<HSlider>("FieldOfView").Value = CameraSettingsServer.GetFieldOfView();
    GetNode<CheckBox>("HorizontalFov").ButtonPressed = CameraSettingsServer.GetKeepAspect() == Camera3D.KeepAspectEnum.Width;
}

private void OnFieldOfViewValueChanged(double value) => CameraSettingsServer.SetFieldOfView((float)value);

private void OnHorizontalFovToggled(bool enabled) =>
    CameraSettingsServer.SetKeepAspect(enabled ? Camera3D.KeepAspectEnum.Width : Camera3D.KeepAspectEnum.Height);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/camera3d.hpp>
#include <godot_cpp/classes/camera_settings_server.hpp>

CameraSettingsServer *camera_settings = CameraSettingsServer::get_singleton();
camera_settings->set_field_of_view(90.0);
camera_settings->set_keep_aspect(Camera3D::KEEP_WIDTH);
camera_settings->set_far(2000.0);
```

## Which cameras

- **Group:** every `Camera3D` in the group `camera_settings` (`CameraSettingsServer.get_camera_group()`) gets the values when it enters the tree and every later change at once. Save the group in the scene of the player (persistent group), and each new level's camera gets the values.
- **By hand:** `add_camera(camera)` for cameras created in code or kept outside the group.
- **Joined the group while already in the tree:** call `apply_to_cameras()`; cameras that enter the tree in the group need no call.
- **Not changed:** cameras outside the group, also when they are current (cutscenes), and the cameras of a scene open in the editor.

```gdscript
$Player/Camera3D.add_to_group(CameraSettingsServer.get_camera_group(), true) # true: saved with the scene.
CameraSettingsServer.add_camera($Vehicle/ChaseCamera)
print(CameraSettingsServer.get_managed_cameras())
```

```csharp
GetNode<Camera3D>("Player/Camera3D").AddToGroup(CameraSettingsServer.GetCameraGroup(), true);
CameraSettingsServer.AddCamera(GetNode<Camera3D>("Vehicle/ChaseCamera"));
```

## Authored values

The first time a camera gets the settings, its own `fov`, `keep_aspect`, `near` and `far` are remembered.

- `remove_camera(camera)` gives them back and stops changing the camera. A camera still in the group gets the settings again when it enters the tree the next time; remove it from the group first.
- `enabled = false` gives every managed camera its authored values back; the player's values stay stored, and `enabled = true` applies them again.
- `reset_to_defaults()` (on `SettingsServer`) sets the project defaults, not the authored values.

```gdscript
CameraSettingsServer.set_enabled(false) # The cameras use the values of their scenes.
```

## Horizontal or vertical FOV

`Camera3D` measures `fov` vertically by default (`KEEP_HEIGHT`): on a wider screen the player sees more to the sides. Many PC games show a horizontal FOV; set `keep_aspect` to `KEEP_WIDTH` and the same angle is measured horizontally. The angle goes to the camera as it is; the server does not convert between the two.

## Motion values

`shake_intensity`, `head_bob_intensity` and `motion_blur_intensity` are game-side values (`SETTING_FLAG_NO_ENGINE_TARGET`): Godot has no camera shake, head bob or motion blur, so they are stored, validated (0-1) and signaled, and the game multiplies its effects with them. A "reduced motion" option sets them to 0.

```gdscript
func shake(strength: float) -> void:
	$CameraShake.start(strength * CameraSettingsServer.get_shake_intensity())
```

```csharp
private void Shake(float strength) =>
    GetNode<CameraShake>("CameraShake").Start(strength * CameraSettingsServer.GetShakeIntensity());
```

```cpp
float bob = base_bob * CameraSettingsServer::get_singleton()->get_head_bob_intensity();
```

## Behavior

- **Order:** player's file > project settings. No command-line options.
- **Defaults** are the project settings `settings/camera/field_of_view` (75), `settings/camera/keep_aspect` (Keep Height), `settings/camera/near` (0.05) and `settings/camera/far` (4000). A `CameraSettings` resource named in `settings/defaults/camera` replaces them.
- **Startup:** applied in `APPLY_PHASE_SCENE`, before the main scene is loaded; its cameras get the values when they enter the tree.
- **Ranges:** clamped with a warning: FOV 1-179, near 0.001-10, far 0.01-1000000, intensities 0-1. A camera always gets `far` at least 0.01 above `near`.
- **No confirmation, no restart.**
- **Storage:** one record in the format of `settings/storage/format` (INI by default). `read_from_engine()` keeps the values last pushed (cameras may differ from each other).
- A game that sets `fov` on a managed camera itself (for example to zoom while aiming) keeps it until the next change of the settings; zoom relative to `CameraSettingsServer.get_field_of_view()`.
- C#: the static class `CameraSettingsServer` has the methods of this class; the methods of `SettingsServer` go through `CameraSettingsServer.Singleton`.

## Platforms

| | Windows | Linux | macOS | Android | iOS | Web |
|---|---|---|---|---|---|---|
| FOV, keep aspect, clip planes | yes | yes | yes | yes | yes | yes |
| Game-side motion values | yes | yes | yes | yes | yes | yes |
| Settings file | `user://` | `user://` | `user://` | `user://` | `user://` | IndexedDB (`user://`) |

Main thread only, no threads, no cost per frame (work only when a camera enters the tree or a value changes). Not available in engine builds with `disable_3d=yes`.

Classes: [CameraSettingsServer](Class-CameraSettingsServer), [CameraSettings](Class-CameraSettings), [SettingsServer](Class-SettingsServer).
Issue: #28
