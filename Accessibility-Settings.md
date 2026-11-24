# Accessibility settings

`AccessibilitySettingsServer` (domain `accessibility`) covers UI scale, font size factor, color scheme (high contrast or a custom `AccessibilityColorScheme`), focus outline width, spoken focus, reduced motion and transparency, colorblind mode and subtitles. UI scale, font size, color scheme and focus outline are applied to the root window as a theme overlay and `content_scale_factor`; spoken focus uses `TTSServer`; the rest are game-side values your game reads. Applied in `APPLY_PHASE_SCENE`, after the root window and the theme database exist, before the main scene is loaded.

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

Read, change, apply and save through the server. In C#, the methods of `SettingsServer` go through `Singleton`.

**GDScript**
```gdscript
AccessibilitySettingsServer.apply_mode = SettingsServer.APPLY_MODE_MANUAL  # optional, default applies at once
print(AccessibilitySettingsServer.get_ui_scale())                          # read
AccessibilitySettingsServer.set_ui_scale(1.5)                              # change (pending)
AccessibilitySettingsServer.set_color_scheme(AccessibilitySettingsServer.COLOR_SCHEME_HIGH_CONTRAST_DARK)
AccessibilitySettingsServer.set_speak_focused_controls(true)
AccessibilitySettingsServer.apply()
AccessibilitySettingsServer.save()
var duration := AccessibilitySettingsServer.get_animation_duration(0.3)    # 0 or shorter with reduced motion
```

**C#**
```csharp
AccessibilitySettingsServer.Singleton.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
GD.Print(AccessibilitySettingsServer.GetUiScale());
AccessibilitySettingsServer.SetUiScale(1.5f);
AccessibilitySettingsServer.SetColorScheme(AccessibilitySettingsServer.ColorScheme.HighContrastDark);
AccessibilitySettingsServer.SetSpeakFocusedControls(true);
AccessibilitySettingsServer.Singleton.Apply();
AccessibilitySettingsServer.Singleton.Save();
double duration = AccessibilitySettingsServer.GetAnimationDuration(0.3);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/accessibility_settings_server.hpp>
using namespace godot;

AccessibilitySettingsServer *access = AccessibilitySettingsServer::get_singleton();
access->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
access->set_ui_scale(1.5);
access->set_color_scheme(AccessibilitySettingsServer::COLOR_SCHEME_HIGH_CONTRAST_DARK);
access->set_speak_focused_controls(true);
access->apply();
access->save();
double duration = access->get_animation_duration(0.3);
```

## Values

One record, `AccessibilitySettings`. "Game-side" values are never pushed to the engine: your game reads them. Defaults for reduced motion, reduced transparency and increased contrast (`COLOR_SCHEME_HIGH_CONTRAST_DARK`) come from the operating system when the domain starts; a saved value wins.

| Name | Type | Default | Applied to | Restart | Unsupported on |
|---|---|---|---|---|---|
| `ui_scale` | `float` | `1.0` | root `Window.content_scale_factor`, multiplied with the factor of [Video-Window-Settings](Video-Window-Settings) | no | - |
| `font_size_factor` | `float` | `1.0` | default font size of the overlay theme | no | - |
| `color_scheme` | `AccessibilitySettingsServer.ColorScheme` | `0` (default) | overlay theme of the root window | no | - |
| `custom_color_scheme_path` | `String` | `""` | an `AccessibilityColorScheme` for `COLOR_SCHEME_CUSTOM` | no | - |
| `focus_outline_width` | `int` (px) | `0` (theme's own) | `focus` style box of the built-in controls | no | - |
| `speak_focused_controls` | `bool` | `false` | `TTSServer` speaks the focused control | no | Linux needs speech-dispatcher; silent while a screen reader is active |
| `speech_persona` | `String` | `""` (default persona) | the `TTSPersona` that speaks | no | - |
| `reduce_motion`, `reduce_transparency` | `bool` | OS value | game-side: see `get_animation_duration()`, `get_motion_scale()` | no | no OS default on Android, iOS, Web |
| `colorblind_mode` | `ColorblindMode` | `0` (none) | game-side: the engine applies no filter | no | - |
| `subtitles_enabled`, `subtitle_scale` | `bool`, `float` | `false`, `1.0` | game-side: see `scale_subtitle_font_size()` | no | - |


## Methods worth knowing

| Method | Use |
|---|---|
| `get/set_ui_scale()`, `get/set_font_size_factor()`, `get/set_color_scheme()`, `get/set_focus_outline_width()` | theme and scale values |
| `scale_font_size(size)`, `scale_subtitle_font_size(size)` | font sizes of your own UI with the factors applied |
| `get_animation_duration(duration)`, `get_motion_scale()`, `is_reducing_motion()` | respect reduced motion in tweens and shakes |
| `get_scheme_color(role, default)`, `get_active_color_scheme()`, `get_overlay_theme()` | colors for UI that your game draws itself, or a theme for sub-windows |
| `speak_control(control)`, `get_control_speech_text(control)` | speak a control on demand ("read aloud") |
| `is_screen_reader_active()`, `is_reducing_transparency()`, `is_subtitles_enabled()` | state queries |
| `is_value_supported(name)`, `apply()`, `revert()`, `reset_to_defaults()`, `reset_value()`, `save()` | from `SettingsServer`; in C# through `Singleton` |


## Signals

The signals of `SettingsServer`, plus one of the domain.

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
| `color_scheme_changed(scheme)` | the applied color scheme changed (`null` for the default scheme) | redraw UI that the game draws itself |


## Storage

| | |
|---|---|
| File | `user://settings/accessibility.ini` |
| Format | one record: INI (default), JSON, XML or TOML, never CSV |
| Project defaults | OS accessibility values at startup; a resource in `settings/defaults/accessibility` replaces them |

Only values that differ from the defaults are written, for example `ui_scale=1.5`.

<!-- storage: per-domain path pending #15 -->

Other project settings: `settings/storage/format` (INI by default), `settings/storage/autosave` (default `true`, saves at the end of the frame after a change). All settings of the base: [Settings-Servers](Settings-Servers#project-settings).

## Notes

- Color schemes: `AccessibilityColorScheme` holds text, field text, ok, problem, caution, selection, focus, surface, accent and border colors and a border width; `create_high_contrast_dark()` and `create_high_contrast_light()` are built in, an own scheme is a `.tres` file named by `custom_color_scheme_path`. Only flat style boxes of the built-in controls are recolored; themes on the game's own nodes win over the overlay, so use `get_scheme_color()` or `get_overlay_theme()` there.
- Spoken focus speaks `accessibility_name`, then `text`, `placeholder_text`, `tooltip_text`; the newly focused control interrupts the previous one.
- Only the root window is themed; embedded sub-windows need `get_overlay_theme()` set by hand. No colorblind filter and no screen reader support beyond speaking focus (AccessKit is unchanged).
- Platforms: Windows and macOS read OS defaults for motion, transparency and contrast; Linux depends on the desktop; Android and iOS have no OS defaults; the Web speaks with the Web Speech API where the browser has voices (file in IndexedDB).
- Changing a theme value rebuilds the overlay theme once; nothing runs per frame.

## UI binding

A UI scale slider, a high-contrast check box and a spoken-focus check box call the typed setters. Menus with Apply and Cancel, confirmation dialogs and option lists: [Settings-Servers](Settings-Servers#apply-modes-and-the-options-menu).

Classes: [AccessibilitySettingsServer](Class-AccessibilitySettingsServer), [AccessibilitySettings](Class-AccessibilitySettings), [AccessibilityColorScheme](Class-AccessibilityColorScheme), [SettingsServer](Class-SettingsServer).
Issue: #27
