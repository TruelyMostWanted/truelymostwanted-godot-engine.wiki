# Camera settings

`CameraSettingsServer` (domain `camera`) covers the player camera: field of view, the axis it is measured on, near and far clip planes, and three game-side motion intensities (camera shake, head bob, motion blur). It applies to every `Camera3D` in the group `camera_settings` (and cameras added with `add_camera()`) as `fov`, `keep_aspect`, `near` and `far`, in `APPLY_PHASE_SCENE`, before the main scene is loaded; the cameras of a scene get the values when they enter the tree. Not available in builds with `disable_3d=yes`.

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

Read, change, apply and save through the server. Cameras get the group name from `get_camera_group()`. In C#, the methods of `SettingsServer` go through `Singleton`.

**GDScript**
```gdscript
$Player/Camera3D.add_to_group(CameraSettingsServer.get_camera_group(), true)   # true: saved with the scene
CameraSettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL      # optional, default applies at once
print(CameraSettingsServer.get_field_of_view())                         # read
CameraSettingsServer.set_field_of_view(90.0)                            # change (pending)
CameraSettingsServer.set_keep_aspect(Camera3D.KEEP_WIDTH)
CameraSettingsServer.apply()                                            # push to the cameras
CameraSettingsServer.save()                                             # write now (autosave does it too)
```

**C#**
```csharp
GetNode<Camera3D>("Player/Camera3D").AddToGroup(CameraSettingsServer.GetCameraGroup(), true);
CameraSettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(CameraSettingsServer.GetFieldOfView());
CameraSettingsServer.SetFieldOfView(90.0f);
CameraSettingsServer.SetKeepAspect(Camera3D.KeepAspectEnum.Width);
CameraSettingsServer.Singleton.Apply();
CameraSettingsServer.Singleton.Save();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/camera3d.hpp>
#include <godot_cpp/classes/camera_settings_server.hpp>
using namespace godot;

CameraSettingsServer *camera = CameraSettingsServer::get_singleton();
camera->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
camera->set_field_of_view(90.0);
camera->set_keep_aspect(Camera3D::KEEP_WIDTH);
camera->apply();
camera->save();
```

## Values

One record, `CameraSettings`. Defaults are the project settings `settings/camera/*`. Values out of range are clamped with a warning.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `enabled` | `bool` | `true` | `false` gives the managed cameras their authored values back | no | - |
| `field_of_view` | `float`, 1 to 179 | `75.0` | `Camera3D.fov` | no | - |
| `keep_aspect` | `Camera3D.KeepAspect` | `1` (keep height) | `Camera3D.keep_aspect` | no | - |
| `near` | `float`, 0.001 to 10 | `0.05` | `Camera3D.near` | no | - |
| `far` | `float`, 0.01 to 1000000 | `4000.0` | `Camera3D.far` (at least `near` + 0.01) | no | - |
| `shake_intensity`, `head_bob_intensity`, `motion_blur_intensity` | `float`, 0 to 1 | `1.0` | game-side only (`SETTING_FLAG_NO_ENGINE_TARGET`); your game multiplies its effects with them | no | - |


## Methods worth knowing

| Method | Use |
|---|---|
| `get/set_field_of_view()`, `get/set_keep_aspect()`, `get/set_near()`, `get/set_far()` | camera values |
| `get/set_shake_intensity()`, `get/set_head_bob_intensity()`, `get/set_motion_blur_intensity()` | game-side motion values |
| `is_enabled()`, `set_enabled()` | switch the settings on or off for the managed cameras |
| `get_camera_group()` | group name `camera_settings` |
| `add_camera(camera)`, `remove_camera(camera)`, `has_camera()`, `get_managed_cameras()` | cameras created in code or outside the group; `remove_camera()` restores authored values |
| `apply_to_cameras()` | for cameras that joined the group while already in the tree |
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
| File | `user://settings/camera.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV |
| Project defaults | `settings/camera/field_of_view` (75), `settings/camera/keep_aspect`, `settings/camera/near` (0.05), `settings/camera/far` (4000); a resource in `settings/defaults/camera` replaces them |

Order of precedence: player's file > project settings; there are no command-line options.

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- Cameras outside the group (cutscenes) and cameras of a scene open in the editor are not changed. The first time a camera gets the settings, its own values are remembered (authored values); `reset_to_defaults()` sets the project defaults, not the authored values.
- A game that sets `fov` on a managed camera itself (zoom while aiming) keeps it until the next change of the settings; zoom relative to `get_field_of_view()`.
- `Camera3D` measures `fov` vertically by default (`KEEP_HEIGHT`); `KEEP_WIDTH` measures the same angle horizontally. The server does not convert between them.
- `read_from_engine()` keeps the values last pushed. The domain costs nothing per frame and runs on every platform, including the Web (settings file in IndexedDB).

## UI binding

A field-of-view slider and a "horizontal FOV" check box call `set_field_of_view()` and `set_keep_aspect()`. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [CameraSettingsServer](Class-CameraSettingsServer), [CameraSettings](Class-CameraSettings), [SettingsServer](Class-SettingsServer).
Issue: #28
