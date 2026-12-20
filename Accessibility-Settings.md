# Accessibility Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#27](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/27) [!170](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/170)

Larger UI and text, high contrast, spoken menus and less motion, stored in `user://` and applied before the first menu is shown. `AccessibilitySettingsServer` is the [settings server](Settings-Servers) for them.

To follow along, open the folder `accessibility-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/accessibility-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`large_text_settings.tres`, `yellow_on_dark_scheme.tres`).

<!-- toc -->
**Contents**

1\. [The theme and the root window](#the-theme-and-the-root-window)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A UI scale slider](#a-ui-scale-slider)<br>
7\. [Further](#further)
<!-- /toc -->

## The theme and the root window

Build your UI with your theme as usual, set in **Project Settings > GUI > Theme > Custom**. The server lays an overlay theme with the player's font size, colors and focus outline over it on the root window, and multiplies the root window's content scale with the UI scale; your theme files stay untouched.

![Project Settings, GUI > Theme with Custom and Custom Font](images/Accessibility-Settings/ps-gui-theme.png)

## Project settings

**Project Settings > Settings > General** sets the folder and the default format of all settings files (see [Settings Servers](Settings-Servers)). Under **Accessibility**, **File Name** and **Override Format** give the accessibility settings their own file name or format.

![Project Settings, Settings > Accessibility](images/Accessibility-Settings/ps-settings-accessibility.png)

## The settings resource

An `AccessibilitySettings` holds the player's values. The engine applies **Interface** and **Speech** (spoken focus uses a [TTS persona](TTS-Persona-Settings)); **Game** values such as reduced motion and subtitles are stored for your game to read. Where the OS reports it, reduced motion, reduced transparency and high contrast start with the player's system choice.

![Inspector of an AccessibilitySettings resource: UI scale 1.25, font size factor 1.5, High Contrast Dark, Reduce Motion on](images/Accessibility-Settings/insp-accessibility-settings.png)

Saved as a `.tres` and named in the project setting `settings/accessibility/defaults`, it becomes your defaults. An own color scheme is an `AccessibilityColorScheme` saved as `.tres`.

## The file

After the [API example](#using-the-api) below, `user://settings/accessibility.ini` holds the values the player changed:

```ini
[root]
$type=AccessibilitySettings
$format_version=1
ui_scale=1.25
font_size_factor=1.5
color_scheme=High Contrast Dark
reduce_motion=true
metadata/settings_version=1
```

## Using the API

Engine values reach the root window at once and are saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. For game values, helpers such as `get_animation_duration()`, `get_motion_scale()` and `scale_font_size()` do the reading for you. In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it; they are not compiled for this page.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var a11y := AccessibilitySettingsServer

	# Set: the engine applies these to the root window at once.
	a11y.set_ui_scale(1.25)
	a11y.set_font_size_factor(1.5)
	a11y.set_color_scheme(AccessibilitySettingsServer.COLOR_SCHEME_HIGH_CONTRAST_DARK)
	# Set: your game reads this one.
	a11y.set_reduce_motion(true)

	# Get: the pending values, and the root window that uses them.
	print(a11y.get_ui_scale())  # 1.25
	print(get_tree().root.content_scale_factor)  # 1.25
	print(a11y.get_animation_duration(0.4))  # 0.0, because of reduce_motion

	# In APPLY_MODE_MANUAL, changes wait for apply().
	a11y.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	a11y.save()
	# load() reads the file into the pending values; apply() pushes them to the root window.
	a11y.load()
	a11y.apply()
```
**C#**
```csharp
using Godot;

public partial class AccessibilityOptions : Node
{
    public override void _Ready()
    {
        // Set: the engine applies these to the root window at once.
        AccessibilitySettingsServer.SetUiScale(1.25f);
        AccessibilitySettingsServer.SetFontSizeFactor(1.5f);
        AccessibilitySettingsServer.SetColorScheme(AccessibilitySettingsServer.ColorScheme.HighContrastDark);
        // Set: your game reads this one.
        AccessibilitySettingsServer.SetReduceMotion(true);

        // Get: the pending values, and the root window that uses them.
        GD.Print(AccessibilitySettingsServer.GetUiScale()); // 1.25
        GD.Print(GetTree().Root.ContentScaleFactor); // 1.25
        GD.Print(AccessibilitySettingsServer.GetAnimationDuration(0.4f)); // 0, because of reduce_motion

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        AccessibilitySettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        AccessibilitySettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the root window.
        AccessibilitySettingsServer.Singleton.Load();
        AccessibilitySettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/scene_tree.hpp>
#include <godot_cpp/classes/window.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class AccessibilityOptions : public Node {
	GDCLASS(AccessibilityOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *a11y = Engine::get_singleton()->get_singleton("AccessibilitySettingsServer");
		const int HIGH_CONTRAST_DARK = 1; // AccessibilitySettingsServer::COLOR_SCHEME_HIGH_CONTRAST_DARK

		// Set: the engine applies these to the root window at once.
		a11y->call("set_ui_scale", 1.25);
		a11y->call("set_font_size_factor", 1.5);
		a11y->call("set_color_scheme", HIGH_CONTRAST_DARK);
		// Set: your game reads this one.
		a11y->call("set_reduce_motion", true);

		// Get: the pending values, and the root window that uses them.
		double ui_scale = a11y->call("get_ui_scale");
		double duration = a11y->call("get_animation_duration", 0.4);
		UtilityFunctions::print(ui_scale, " ", get_tree()->get_root()->get_content_scale_factor(), " ", duration); // 1.25 1.25 0.0

		// In APPLY_MODE_MANUAL, changes wait for apply().
		a11y->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		a11y->call("save");
		// load() reads the file into the pending values; apply() pushes them to the root window.
		a11y->call("load");
		a11y->call("apply");
	}
};
```
Output (C# prints `0` for the duration):

```text
1.25
1.25
0.0
```

## A UI scale slider

The slider scales the UI while the player drags, saves when the drag ends and follows `ui_scale_changed`, so it stays right after a reset.

1. Add an `HSlider` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name UIScaleSlider
extends HSlider

func _ready() -> void:
	min_value = 0.75
	max_value = 2.0
	step = 0.25
	value = AccessibilitySettingsServer.get_ui_scale()  # before connecting: no signal
	value_changed.connect(_on_value_changed)
	drag_ended.connect(_on_drag_ended)
	AccessibilitySettingsServer.ui_scale_changed.connect(_on_ui_scale_changed)

func _on_value_changed(new_value: float) -> void:
	AccessibilitySettingsServer.set_ui_scale(new_value)

func _on_drag_ended(_value_changed: bool) -> void:
	AccessibilitySettingsServer.save()

func _on_ui_scale_changed(scale: float) -> void:
	# A reset or a loaded file changed the scale.
	set_value_no_signal(scale)  # no value_changed, no loop
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class UIScaleSlider : HSlider
{
    public override void _Ready()
    {
        MinValue = 0.75;
        MaxValue = 2.0;
        Step = 0.25;
        Value = AccessibilitySettingsServer.GetUiScale(); // before connecting: no signal
        ValueChanged += OnValueChanged;
        DragEnded += OnDragEnded;
        AccessibilitySettingsServer.Singleton.UiScaleChanged += OnUiScaleChanged;
    }

    private void OnValueChanged(double value)
    {
        AccessibilitySettingsServer.SetUiScale((float)value);
    }

    private void OnDragEnded(bool valueChanged)
    {
        AccessibilitySettingsServer.Singleton.Save();
    }

    private void OnUiScaleChanged(double scale)
    {
        // A reset or a loaded file changed the scale.
        SetValueNoSignal(scale); // no ValueChanged, no loop
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(UIScaleSlider);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/h_slider.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class UIScaleSlider : public HSlider {
	GDCLASS(UIScaleSlider, HSlider)

	Object *a11y = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		a11y = Engine::get_singleton()->get_singleton("AccessibilitySettingsServer");
		set_min(0.75);
		set_max(2.0);
		set_step(0.25);
		set_value(a11y->call("get_ui_scale")); // before connecting: no signal
		connect("value_changed", callable_mp(this, &UIScaleSlider::on_value_changed));
		connect("drag_ended", callable_mp(this, &UIScaleSlider::on_drag_ended));
		a11y->connect("ui_scale_changed", callable_mp(this, &UIScaleSlider::on_ui_scale_changed));
	}

	void on_value_changed(double p_value) {
		a11y->call("set_ui_scale", p_value);
	}

	void on_drag_ended(bool p_value_changed) {
		a11y->call("save");
	}

	void on_ui_scale_changed(double p_scale) {
		// A reset or a loaded file changed the scale.
		set_value_no_signal(p_scale); // no value_changed, no loop
	}
};
```

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [AccessibilitySettingsServer](Class-AccessibilitySettingsServer), [AccessibilitySettings](Class-AccessibilitySettings), [AccessibilityColorScheme](Class-AccessibilityColorScheme), [SettingsServer](Class-SettingsServer).
- [TTS Persona Settings](TTS-Persona-Settings): the voice of spoken focus; [Text to Speech](Text-to-Speech).
- Platforms: all. Windows and macOS report the system's motion, transparency and contrast choices, Linux depends on the desktop. Only the root window gets the overlay theme; set `get_overlay_theme()` on your own windows.

Issues: #27, #173
