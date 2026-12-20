# Settings

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#751](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/751) [!782](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/782) [!775](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/775)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class of the settings domain resources. Guide: [Settings Servers](Settings-Servers).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Inherited by](#inherited-by)<br>
3\. [Your own domain](#your-own-domain)<br>
4\. [Compatibility](#compatibility)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

- No properties, methods or signals: the domain lives on its `SettingsServer`.
- Groups the domains under one "Settings" branch in the "Create New Resource" dialog.
- A resource picker accepts any domain with `PROPERTY_HINT_RESOURCE_TYPE "Settings"`.
- Cannot be created on its own (virtual class); scripts extend it.

## Inherited by

`AccessibilitySettings`, `AudioBusSettings`, `AudioDeviceSettings`, `Camera3DSettings`, `EngineSettings`, `GraphicsPresetSettings`, `InputMapSettings`, `InputSettings`, `LanguageSettings`, `RenderEffectSettings`, `RenderQualitySettings`, `ShadowSettings`, `TextureSettings`, `TextureStreamingSettings`, `TTSPersonaSettings`, `WindowSettings`, `XRSettings`, and `InputActions` (the resource of the `input_map` domain; `InputMapSettings` is its form in the settings file).

Records inside a domain (`AudioBusSetting`, `TTSPersonaSetting`, `GraphicsPreset`, `InputMapSettingsAction`, ...) extend `Resource`.

## Your own domain

**GDScript**
```gdscript
class_name MyGameSettings
extends Settings

@export var difficulty := 1
```

**C#**
```csharp
[GlobalClass]
public partial class MyGameSettings : Settings
{
    [Export] public int Difficulty { get; set; } = 1;
}
```

**C++ (GDExtension)**
```cpp
class MyGameSettings : public Settings {
	GDCLASS(MyGameSettings, Settings);
};
```

## Compatibility

- `.tres` and `.res` files store the class name, not the parent: files saved before `Settings` existed load unchanged.
- A domain resource that extends `Resource` keeps working; its server prints one warning: "extend Settings to show it under Settings".
- `SettingsServer` keeps `Resource` in its API (`_create_settings() -> Resource`).
- C#: a class named `Settings` in your global namespace hides `Godot.Settings`; write `Godot.Settings` there.
- GDScript (migration): a script with `class_name Settings` no longer parses ("hides a native class"). Rename the script class, for example to `GameSettings`, and update its uses.

C++ header: `core/config/settings.h`.

## Guides

- [Settings servers](Settings-Servers)
