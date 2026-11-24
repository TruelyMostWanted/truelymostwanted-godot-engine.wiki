# Accessibility settings

`AccessibilitySettingsServer` (domain `accessibility`) is a ready-made settings domain on the base of [Settings-Servers](Settings-Servers). It is an engine singleton, started automatically. It stores the player's accessibility options in `user://settings/accessibility.ini` and applies them **before the main scene is loaded**, so the first menu already has the right size, colors and focus outline. A change is applied at once and saved at the end of the frame (autosave).

Some values have an engine target and change the GUI without any code in the game; the others are **game-side values**: the engine stores, validates, saves and signals them, and the game applies them, mostly through small helpers.

| Setting | Engine target |
|---|---|
| `ui_scale` (0.5 to 4) | root `Window.content_scale_factor`, times the factor of [Video-Window-Settings](Video-Window-Settings) |
| `font_size_factor` (0.5 to 3) | overlay theme on the root window: `default_font_size` and the font sizes of the built-in types |
| `color_scheme` (default, high contrast dark, high contrast light, custom) + `custom_color_scheme_path` | overlay theme: font, selection and focus colors, flat style boxes |
| `focus_outline_width` (0 = theme's own, 1 to 8 px) | overlay theme: the `focus` style box of every built-in control |
| `speak_focused_controls`, `speech_persona` | root `gui_focus_changed` → `TTSServer.speak()` with the persona ([Text-to-Speech](Text-to-Speech)) |
| `reduce_motion`, `reduce_transparency` | none: `get_animation_duration()`, `get_motion_scale()`; defaults from the OS |
| `colorblind_mode` (none, protanopia, deuteranopia, tritanopia, achromatopsia) | none: the game picks colors or icons |
| `subtitles_enabled`, `subtitle_scale` (0.5 to 3) | none: `scale_subtitle_font_size()` |

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Color schemes](#color-schemes)<br>
3\. [Spoken focus](#spoken-focus)<br>
4\. [Behavior](#behavior)<br>
5\. [Platforms](#platforms)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

An options menu with a UI scale slider, a high-contrast switch and spoken focus, and a panel that slides in unless the player asked for reduced motion.

**GDScript**
```gdscript
extends Control


func _ready():
	$UIScale.value = AccessibilitySettingsServer.get_ui_scale()
	$UIScale.value_changed.connect(AccessibilitySettingsServer.set_ui_scale)
	$HighContrast.button_pressed = AccessibilitySettingsServer.get_color_scheme() != AccessibilitySettingsServer.COLOR_SCHEME_DEFAULT
	$HighContrast.toggled.connect(_on_high_contrast_toggled)
	$SpeakFocus.toggled.connect(AccessibilitySettingsServer.set_speak_focused_controls)
	$PlayButton.accessibility_name = "Start the game" # Spoken instead of an icon.


func _on_high_contrast_toggled(on):
	AccessibilitySettingsServer.set_color_scheme(
			AccessibilitySettingsServer.COLOR_SCHEME_HIGH_CONTRAST_DARK if on
			else AccessibilitySettingsServer.COLOR_SCHEME_DEFAULT)


func open_panel():
	var tween := create_tween()
	tween.tween_property($Panel, "position:y", 0.0, AccessibilitySettingsServer.get_animation_duration(0.3))
```

**C#**
```csharp
using Godot;

public partial class OptionsMenu : Control
{
    public override void _Ready()
    {
        var uiScale = GetNode<Slider>("UIScale");
        uiScale.Value = AccessibilitySettingsServer.GetUiScale();
        uiScale.ValueChanged += value => AccessibilitySettingsServer.SetUiScale((float)value);
        GetNode<CheckButton>("HighContrast").Toggled += on => AccessibilitySettingsServer.SetColorScheme(on
            ? AccessibilitySettingsServer.ColorScheme.HighContrastDark
            : AccessibilitySettingsServer.ColorScheme.Default);
        GetNode<CheckButton>("SpeakFocus").Toggled += on => AccessibilitySettingsServer.SetSpeakFocusedControls(on);
        GetNode<Button>("PlayButton").AccessibilityName = "Start the game";
    }

    public void OpenPanel()
    {
        Tween tween = CreateTween();
        tween.TweenProperty(GetNode("Panel"), "position:y", 0.0, AccessibilitySettingsServer.GetAnimationDuration(0.3));
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/accessibility_settings_server.hpp>
#include <godot_cpp/classes/tween.hpp>

using namespace godot;

void OptionsMenu::_on_high_contrast_toggled(bool p_on) {
	AccessibilitySettingsServer::get_singleton()->set_color_scheme(p_on
			? AccessibilitySettingsServer::COLOR_SCHEME_HIGH_CONTRAST_DARK
			: AccessibilitySettingsServer::COLOR_SCHEME_DEFAULT);
}

void OptionsMenu::open_panel() {
	Ref<Tween> tween = create_tween();
	double duration = AccessibilitySettingsServer::get_singleton()->get_animation_duration(0.3);
	tween->tween_property(get_node<Control>("Panel"), "position:y", 0.0, duration);
}
```

In C#, the static class `AccessibilitySettingsServer` has the methods of this domain; the methods of `SettingsServer` (`Save()`, `ResetToDefaults()`, `ValueChanged`, ...) are on `AccessibilitySettingsServer.Singleton`.

## Color schemes

`AccessibilityColorScheme` is a resource with the colors text, field text, ok, problem, caution, selection, focus, surface, accent, border, accent border and a border width. Two schemes are built in (`create_high_contrast_dark()`, `create_high_contrast_light()`). An own scheme is a `.tres` file:

**GDScript**
```gdscript
func use_sepia_scheme():
	AccessibilitySettingsServer.set_custom_color_scheme_path("res://ui/sepia_scheme.tres")
	AccessibilitySettingsServer.set_color_scheme(AccessibilitySettingsServer.COLOR_SCHEME_CUSTOM)


# UI that the game draws itself follows the scheme.
func _ready():
	AccessibilitySettingsServer.color_scheme_changed.connect(func(_scheme): queue_redraw())


func _draw():
	draw_rect(Rect2(0, 0, 200 * health, 16), AccessibilitySettingsServer.get_scheme_color(&"problem", Color.RED))
```

**C#**
```csharp
public override void _Ready()
{
    AccessibilitySettingsServer.Singleton.Connect("color_scheme_changed", Callable.From<AccessibilityColorScheme>(_ => QueueRedraw()));
}

public override void _Draw()
{
    DrawRect(new Rect2(0, 0, 200 * Health, 16), AccessibilitySettingsServer.GetSchemeColor("problem", Colors.Red));
}
```

**C++ (GDExtension)**
```cpp
void HealthBar::_draw() {
	Color color = AccessibilitySettingsServer::get_singleton()->get_scheme_color("problem", Color(1, 0, 0));
	draw_rect(Rect2(0, 0, 200 * health, 16), color);
}
```

**How the overlay works:** the domain builds a theme and sets it as `theme` of the root window: a copy of the root window's previous theme (if the game set one) plus the items the player changed. It is also put first in the default theme context, so Controls under a plain `Node` or `Node2D` (not below a `Window`) get it too. Theme changes reach Controls from the next frame. The theme lookup asks the root window's theme before the project theme and the default theme, so the overlay wins for built-in controls, and every item it does not set still comes from the project theme, which is never modified. The item names come from the type list of the default theme; only flat style boxes are recolored (empty ones such as the `Label` background stay empty). Themes set on the game's own nodes win over the overlay: use `get_scheme_color()` or `get_overlay_theme()` there. When all theme values are back at their defaults, the root window gets its previous theme back.

## Spoken focus

With `speak_focused_controls` on, every control that gets the focus in the root window is spoken with `TTSServer`, using the persona named in `speech_persona` (the default persona if it is empty or unknown). The newly focused control interrupts the previous one. The text is, in this order: `accessibility_name`, the `text` property (`Button`, `Label`, `LineEdit`, ...), `placeholder_text`, `tooltip_text`. Give icon buttons an `accessibility_name`. `speak_control()` speaks any control on demand, for example for a "read aloud" button.

Screen readers (AccessKit) speak the focused control themselves; while `DisplayServer.accessibility_screen_reader_active()` reports one, the domain stays silent. Spoken focus is off by default.

## Behavior

- **When applied:** `APPLY_PHASE_SCENE`, after the root window and the theme database exist, before the main scene is loaded. A saved UI scale of 150 % and a high-contrast scheme are on screen in the first frame.
- **UI scale and video window:** both domains own a part of the root's `content_scale_factor`; the root gets `video factor × ui_scale`. `VideoWindowSettingsServer.get_content_scale_factor()` keeps returning its own part. With `content_scale_stretch` set to integer, Godot rounds the product down.
- **Defaults from the OS:** `accessibility_should_reduce_animation()`, `accessibility_should_reduce_transparency()` and `accessibility_should_increase_contrast()` (→ `COLOR_SCHEME_HIGH_CONTRAST_DARK`) are read when the domain starts. A value the player saved wins.
- **Signals:** `value_changed` and `applied` of `SettingsServer` for every value, `color_scheme_changed` when the applied scheme changes.
- **Storage:** single record, INI or JSON, never CSV; only values that differ from the defaults are written, for example `ui_scale=1.5`. Project defaults: `settings/defaults/accessibility` (an `AccessibilitySettings` `.tres`).

## Platforms

| Platform | Notes |
|---|---|
| Windows, macOS | everything; OS defaults for reduced motion, transparency and contrast and screen reader detection in builds with AccessKit |
| Linux | everything; OS defaults depend on the desktop; spoken focus needs speech-dispatcher |
| Android, iOS | everything; no OS defaults (the query returns -1), spoken focus with the system voice |
| Web | everything; the file lives in IndexedDB through `user://`; no OS defaults; spoken focus with the Web Speech API where the browser has voices |

Changing a theme value rebuilds the overlay theme once (a walk over the default theme's types, well below a millisecond); nothing runs per frame, no threads.

## Limitations

- No colorblind filter (post processing); `colorblind_mode` is stored for the game.
- Only the root window: embedded sub-windows have their own focus and theme. Set `get_overlay_theme()` on them if they should match.
- Theme types of the game (type variations, custom types) are not recolored automatically.
- No screen reader support beyond speaking focused controls; AccessKit is unchanged.
- Main thread only, like every settings server.

Classes: [AccessibilitySettingsServer](Class-AccessibilitySettingsServer), [AccessibilitySettings](Class-AccessibilitySettings), [AccessibilityColorScheme](Class-AccessibilityColorScheme), [SettingsServer](Class-SettingsServer).
Issue: #27
