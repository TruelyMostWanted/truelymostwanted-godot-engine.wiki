# Video Effect Settings

Turn off SSAO, glow or fog, set the quality of the screen-space effects and adjust brightness, contrast and saturation: `VideoEffectSettingsServer` stores the player's choice in `user://` and applies it to every environment of the game. It is one of the [settings servers](Settings-Servers).

<!-- toc -->
**Contents**

1\. [The environment](#the-environment)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [An ambient occlusion check box](#an-ambient-occlusion-check-box)<br>
7\. [Further](#further)
<!-- /toc -->

## The environment

Build your look with a `WorldEnvironment` as usual: its `Environment` turns SSAO, SSIL, SDFGI, glow, fog and the adjustments on or off and tunes them per scene. The player's settings switch these effects off or scale them, and never turn on an effect your environment doesn't use.

![Inspector of an Environment with SSAO and Glow turned on](images/Video-Effect-Settings/insp-environment.png)

The quality of the effects is global and comes from **Project Settings > Rendering > Environment**: SSAO, SSIL, subsurface scattering, volumetric fog. **Global Illumination** and **Camera** add SDFGI, VoxelGI and depth of field.

![Project Settings, Rendering > Environment](images/Video-Effect-Settings/ps-environment.png)

## Project settings

**Settings > General** sets the folder and format of all settings files ([details](Settings-Servers#choose-where-and-in-which-format-settings-are-stored)). **Settings > Video Effect** gives this domain its own file name or format.

![Project Settings, Settings > Video Effect](images/Video-Effect-Settings/ps-settings-video-effect.png)

## The settings resource

A `VideoEffectSettings` holds the quality of each effect and, under **Environment**, the player's switches and the brightness, contrast and saturation factors. The server keeps one at runtime. An environment in the group `ignore_quality_settings`, such as a menu background, keeps its own values.

![Inspector of a VideoEffectSettings resource: Allow SSAO off, brightness 1.1](images/Video-Effect-Settings/insp-video-effect-settings.png)

## The file

After the [API example](#using-the-api) below, `user://settings/video_effect.ini` holds only the values that differ from the defaults:

```ini
[root]
$type=VideoEffectSettings
$format_version=1
ssao_quality=High
allow_volumetric_fog=false
brightness=1.2000000476837158
metadata/settings_version=1
```

## Using the API

Each change reaches the renderer at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. SSAO, SSIL, SSR, SDFGI and volumetric fog need Forward+; on the other renderers their values are stored but not applied, and `is_value_supported()` tells a menu what to hide.

In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var effects := VideoEffectSettingsServer

	# Set: applied to every environment at once (APPLY_MODE_IMMEDIATE, the default).
	effects.set_allow_volumetric_fog(false)
	effects.set_ssao_quality(RenderingServer.ENV_SSAO_QUALITY_HIGH)
	effects.set_brightness(1.2)

	# Get: the pending values.
	print(effects.is_volumetric_fog_allowed())  # false
	print(effects.get_ssao_quality())  # 3 (ENV_SSAO_QUALITY_HIGH)

	# In APPLY_MODE_MANUAL, changes wait for apply().
	effects.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	effects.save()
	# load() reads the file into the pending values; apply() pushes them to the renderer.
	effects.load()
	effects.apply()
```
**C#**
```csharp
using Godot;

public partial class EffectOptions : Node
{
    public override void _Ready()
    {
        // Set: applied to every environment at once (APPLY_MODE_IMMEDIATE, the default).
        VideoEffectSettingsServer.SetAllowVolumetricFog(false);
        VideoEffectSettingsServer.SetSsaoQuality(RenderingServer.EnvironmentSsaoQuality.High);
        VideoEffectSettingsServer.SetBrightness(1.2f);

        // Get: the pending values.
        GD.Print(VideoEffectSettingsServer.IsVolumetricFogAllowed()); // False
        GD.Print(VideoEffectSettingsServer.GetSsaoQuality()); // High

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        VideoEffectSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        VideoEffectSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the renderer.
        VideoEffectSettingsServer.Singleton.Load();
        VideoEffectSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/rendering_server.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class EffectOptions : public Node {
	GDCLASS(EffectOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *effects = Engine::get_singleton()->get_singleton("VideoEffectSettingsServer");

		// Set: applied to every environment at once (APPLY_MODE_IMMEDIATE, the default).
		effects->call("set_allow_volumetric_fog", false);
		effects->call("set_ssao_quality", RenderingServer::ENV_SSAO_QUALITY_HIGH);
		effects->call("set_brightness", 1.2);

		// Get: the pending values.
		bool fog = effects->call("is_volumetric_fog_allowed");
		int64_t ssao = effects->call("get_ssao_quality");
		UtilityFunctions::print(fog, " ", ssao); // false 3

		// In APPLY_MODE_MANUAL, changes wait for apply().
		effects->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		effects->call("save");
		// load() reads the file into the pending values; apply() pushes them to the renderer.
		effects->call("load");
		effects->call("apply");
	}
};
```
Output:

```text
false
3
```

## An ambient occlusion check box

The check box lets the player turn SSAO off in every environment, saves the choice and follows `allow_ssao_changed`, so it stays right after a [preset](Video-Presets) or a reset. Where SSAO isn't available, it is disabled.

1. Add a `CheckBox` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name SsaoCheckBox
extends CheckBox

func _ready() -> void:
	text = "Ambient occlusion"
	# The Mobile and Compatibility renderers have no SSAO.
	disabled = not VideoEffectSettingsServer.is_value_supported(&"allow_ssao")
	set_pressed_no_signal(VideoEffectSettingsServer.is_ssao_allowed())
	toggled.connect(_on_toggled)
	VideoEffectSettingsServer.allow_ssao_changed.connect(set_pressed_no_signal)

func _on_toggled(toggled_on: bool) -> void:
	VideoEffectSettingsServer.set_allow_ssao(toggled_on)
	VideoEffectSettingsServer.save()
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class SsaoCheckBox : CheckBox
{
    public override void _Ready()
    {
        Text = "Ambient occlusion";
        // The Mobile and Compatibility renderers have no SSAO.
        Disabled = !VideoEffectSettingsServer.Singleton.IsValueSupported("allow_ssao");
        SetPressedNoSignal(VideoEffectSettingsServer.IsSsaoAllowed());
        Toggled += OnToggled;
        VideoEffectSettingsServer.Singleton.AllowSsaoChanged += SetPressedNoSignal;
    }

    private void OnToggled(bool toggledOn)
    {
        VideoEffectSettingsServer.SetAllowSsao(toggledOn);
        VideoEffectSettingsServer.Singleton.Save();
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(SsaoCheckBox);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/check_box.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class SsaoCheckBox : public CheckBox {
	GDCLASS(SsaoCheckBox, CheckBox)

	Object *effects = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		effects = Engine::get_singleton()->get_singleton("VideoEffectSettingsServer");
		set_text("Ambient occlusion");
		// The Mobile and Compatibility renderers have no SSAO.
		set_disabled(!bool(effects->call("is_value_supported", StringName("allow_ssao"))));
		set_pressed_no_signal(effects->call("is_ssao_allowed"));
		connect("toggled", callable_mp(this, &SsaoCheckBox::on_toggled));
		effects->connect("allow_ssao_changed", callable_mp(this, &SsaoCheckBox::set_pressed_no_signal));
	}

	void on_toggled(bool p_toggled_on) {
		effects->call("set_allow_ssao", p_toggled_on);
		effects->call("save");
	}
};
```

## Further

- [Video Presets](Video-Presets): Low, Medium, High and Ultra set these values together with quality, textures and shadows.
- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [VideoEffectSettingsServer](Class-VideoEffectSettingsServer), [VideoEffectSettings](Class-VideoEffectSettings), [SettingsServer](Class-SettingsServer).

Issues: #24, #173
