# Accessibility settings

Larger text, high contrast, less motion and spoken menus make a game playable for more people. `AccessibilitySettingsServer` is a ready-made [settings server](Settings-Servers) that stores these options and applies the ones the engine can apply by itself: UI scale, font size, color scheme, focus outline and spoken focus. Reduced motion, colorblind mode and subtitles are stored for your game to read.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Add text size and high contrast options](#add-text-size-and-high-contrast-options)<br>
3\. [Respect reduced motion in your animations](#respect-reduced-motion-in-your-animations)<br>
4\. [React when the player changes the UI scale](#react-when-the-player-changes-the-ui-scale)<br>
5\. [Speak the focused control](#speak-the-focused-control)<br>
6\. [Ship other defaults](#ship-other-defaults)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`AccessibilitySettingsServer` (domain `accessibility`) is an engine singleton that applies its values before the main scene loads, so the first menu already uses them. Font size, color scheme and focus outline go into an **overlay theme** on the root window: a copy of your theme with the changed items, so your project theme stays untouched and themes on your own nodes still win. The UI scale multiplies the content scale of the root window. Where the operating system reports it, reduced motion, reduced transparency and high contrast start with the player's system choice. The **game-side values** (`reduce_motion`, `reduce_transparency`, `colorblind_mode`, `subtitles_enabled`, `subtitle_scale`) are only stored; your game reads them.

Full API: [AccessibilitySettingsServer](Class-AccessibilitySettingsServer), [AccessibilitySettings](Class-AccessibilitySettings), [AccessibilityColorScheme](Class-AccessibilityColorScheme).

## Add text size and high contrast options

**GDScript**
```gdscript
func _on_text_size_value_changed(value: float) -> void:
	AccessibilitySettingsServer.set_font_size_factor(value) # 1.0 = as designed.

func _on_high_contrast_toggled(on: bool) -> void:
	AccessibilitySettingsServer.set_color_scheme(
			AccessibilitySettingsServer.COLOR_SCHEME_HIGH_CONTRAST_DARK if on
			else AccessibilitySettingsServer.COLOR_SCHEME_DEFAULT)
```

**C#**
```csharp
private void OnTextSizeValueChanged(double value) =>
    AccessibilitySettingsServer.SetFontSizeFactor((float)value);

private void OnHighContrastToggled(bool on) =>
    AccessibilitySettingsServer.SetColorScheme(on
        ? AccessibilitySettingsServer.ColorScheme.HighContrastDark
        : AccessibilitySettingsServer.ColorScheme.Default);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/accessibility_settings_server.hpp>

AccessibilitySettingsServer *a11y = AccessibilitySettingsServer::get_singleton();
a11y->set_font_size_factor(1.25);
a11y->set_color_scheme(AccessibilitySettingsServer::COLOR_SCHEME_HIGH_CONTRAST_DARK);
```

All built-in controls follow at once. For a scheme of your own, save an `AccessibilityColorScheme` as `.tres`, pass its path to `set_custom_color_scheme_path()` and select `COLOR_SCHEME_CUSTOM`.

## Respect reduced motion in your animations

`get_animation_duration(seconds)` returns `0.0` when the player reduced motion; `get_motion_scale()` returns `0.0` or `1.0` for shake, parallax and screen effects.

**GDScript**
```gdscript
var tween := create_tween()
tween.tween_property($Panel, "position:x", 0.0, AccessibilitySettingsServer.get_animation_duration(0.4))
```

**C#**
```csharp
Tween tween = CreateTween();
tween.TweenProperty(GetNode("Panel"), "position:x", 0.0f, AccessibilitySettingsServer.GetAnimationDuration(0.4f));
```

**C++ (GDExtension)**
```cpp
Ref<Tween> tween = create_tween();
tween->tween_property(panel, "position:x", 0.0, AccessibilitySettingsServer::get_singleton()->get_animation_duration(0.4));
```

## React when the player changes the UI scale

`ui_scale_changed(scale)` is emitted when the new scale is in use, for example to lay out UI that your game draws itself. To recolor such UI, connect `color_scheme_changed(scheme)` and read the colors from the scheme.

**GDScript**
```gdscript
func _ready() -> void:
	AccessibilitySettingsServer.ui_scale_changed.connect(func(scale): $Minimap.custom_minimum_size = Vector2(200, 200) * scale)
```

**C#**
```csharp
AccessibilitySettingsServer.Singleton.UiScaleChanged +=
    scale => GetNode<Control>("Minimap").CustomMinimumSize = new Vector2(200, 200) * scale;
```

**C++ (GDExtension)**
```cpp
AccessibilitySettingsServer::get_singleton()->connect("ui_scale_changed",
		callable_mp(this, &Hud::on_ui_scale_changed));
```

## Speak the focused control

With spoken focus on, every control that gets the focus is read aloud with [Text to Speech](Text-to-Speech): its accessibility name, else its text, placeholder or tooltip. Nothing is spoken while a screen reader is active.

**GDScript**
```gdscript
AccessibilitySettingsServer.set_speak_focused_controls(true)
AccessibilitySettingsServer.set_speech_persona("narrator") # A TTSServer persona.
```

**C#**
```csharp
AccessibilitySettingsServer.SetSpeakFocusedControls(true);
AccessibilitySettingsServer.SetSpeechPersona("narrator");
```

**C++ (GDExtension)**
```cpp
AccessibilitySettingsServer::get_singleton()->set_speak_focused_controls(true);
```

## Ship other defaults

Save an `AccessibilitySettings` resource as `.tres` and add the project setting `settings/defaults/accessibility` with its path.

![Inspector of an AccessibilitySettings resource](images/Accessibility-Settings/insp-accessibility-settings.png)

## Platforms

All platforms. Windows and macOS report the system's motion, transparency and contrast choices; Linux depends on the desktop; Android, iOS and the Web start with everything off. Spoken focus uses the Web Speech API in browsers that have voices.

## Limitations

- Only flat style boxes of the built-in controls are recolored; only the root window gets the overlay theme (set `get_overlay_theme()` on embedded windows yourself).
- No colorblind filter: `colorblind_mode` is for your game's own palettes.

Issues: #27, #173
