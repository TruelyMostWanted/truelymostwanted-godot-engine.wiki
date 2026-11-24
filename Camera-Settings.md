# Camera settings

A field of view slider is a must for first-person games, and players who get motion sick want less camera shake and head bob. `CameraSettingsServer` is a ready-made [settings server](Settings-Servers) for the player camera: field of view, the axis it is measured on, the clip planes, and the intensity of camera shake, head bob and motion blur.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Let the player change the field of view](#let-the-player-change-the-field-of-view)<br>
3\. [Scale camera shake by the player's choice](#scale-camera-shake-by-the-players-choice)<br>
4\. [React when the field of view changes](#react-when-the-field-of-view-changes)<br>
5\. [Set the project defaults](#set-the-project-defaults)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`CameraSettingsServer` (domain `camera`) is an engine singleton. Every `Camera3D` in the group `camera_settings` gets the values when it enters the scene tree, also after a scene change, and every later change at once. Cutscene cameras outside the group are never touched. The first time a camera gets the settings, its own values are remembered and come back when you remove it. Shake, head bob and motion blur are **game-side** values: the server only stores them, and your camera code multiplies its effect with them.

Full API: [CameraSettingsServer](Class-CameraSettingsServer), [CameraSettings](Class-CameraSettings).

## Let the player change the field of view

1. Add the player camera to the group `camera_settings` (Node dock > Groups), or call `add_camera()`.
2. Connect a slider to `set_field_of_view()`.

**GDScript**
```gdscript
func _ready() -> void:
	$FOV.value = CameraSettingsServer.get_field_of_view()

func _on_fov_value_changed(value: float) -> void:
	CameraSettingsServer.set_field_of_view(value) # Degrees.
```

**C#**
```csharp
public override void _Ready() => GetNode<Slider>("FOV").Value = CameraSettingsServer.GetFieldOfView();

private void OnFovValueChanged(double value) => CameraSettingsServer.SetFieldOfView((float)value);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/camera_settings_server.hpp>

CameraSettingsServer::get_singleton()->add_camera(player_camera);
CameraSettingsServer::get_singleton()->set_field_of_view(90.0);
```

`Camera3D` measures the angle vertically by default; `set_keep_aspect(Camera3D.KEEP_WIDTH)` measures it horizontally, as many PC games show it.

## Scale camera shake by the player's choice

**GDScript**
```gdscript
func shake(strength: float) -> void:
	_trauma = strength * CameraSettingsServer.get_shake_intensity() # 0 = off.
```

**C#**
```csharp
public void Shake(float strength) => _trauma = strength * CameraSettingsServer.GetShakeIntensity();
```

**C++ (GDExtension)**
```cpp
trauma = strength * CameraSettingsServer::get_singleton()->get_shake_intensity();
```

## React when the field of view changes

`field_of_view_changed(fov)` is emitted when the new value reached the cameras. A game that zooms while aiming takes it as the base.

**GDScript**
```gdscript
func _ready() -> void:
	CameraSettingsServer.field_of_view_changed.connect(func(fov): _base_fov = fov)

func _process(_delta: float) -> void:
	$Camera3D.fov = _base_fov * (0.6 if Input.is_action_pressed(&"aim") else 1.0)
```

**C#**
```csharp
public override void _Ready() =>
    CameraSettingsServer.Singleton.FieldOfViewChanged += fov => _baseFov = fov;
```

**C++ (GDExtension)**
```cpp
CameraSettingsServer::get_singleton()->connect("field_of_view_changed",
		callable_mp(this, &PlayerCamera::on_field_of_view_changed));
```

## Set the project defaults

The defaults are in **Project Settings > Settings > Camera** (advanced settings).

![Project Settings, section Settings > Camera](images/Camera-Settings/ps-settings-camera.png)

## Platforms

All platforms, including the Web. The server costs nothing per frame.

## Limitations

- Only cameras in the group or added with `add_camera()`; no `Camera2D`.
- No conversion between vertical and horizontal field of view.
- A game that sets `fov` on a managed camera keeps its value until the next settings change.

Issues: #28, #173
