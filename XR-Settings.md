# XR settings

On a headset, render scale, refresh rate and foveation decide between a sharp image and a smooth one, and players differ in what they prefer. `XRSettingsServer` is a ready-made [settings server](Settings-Servers) for OpenXR: foveation, render scale, refresh rate, variable rate shading, CPU and GPU performance levels, hand motion ranges and a hand tracking switch. It stores the player's choice, pushes it to the `OpenXRInterface` and tells you what the runtime can't do.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Build an XR options menu](#build-an-xr-options-menu)<br>
3\. [Hide what the runtime can't do](#hide-what-the-runtime-cant-do)<br>
4\. [Offer the refresh rates of the headset](#offer-the-refresh-rates-of-the-headset)<br>
5\. [Ask for more performance](#ask-for-more-performance)<br>
6\. [Respect the hand tracking choice](#respect-the-hand-tracking-choice)<br>
7\. [Ship other defaults](#ship-other-defaults)<br>
8\. [The stored file](#the-stored-file)<br>
9\. [Platforms](#platforms)<br>
10\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`XRSettingsServer` (domain `xr`) is an engine singleton that exists when the engine is built with the OpenXR module. Values go to the OpenXR interface of `XRServer`:

- **No headset yet:** values are stored and saved as usual and wait (`get_deferred_setting_names()`). They are pushed when the OpenXR interface is added and again each time its session begins.
- **Runtime can't do it:** values such as foveation on SteamVR are stored but not pushed (`get_unsupported_setting_names()`).
- **During a session:** everything takes effect at once, except `foveation_with_subsampled_images`, which waits for the next session.
- `hand_tracking_enabled` is a **game-side** value: hide your hand models when it is off.

Full API: [XRSettingsServer](Class-XRSettingsServer), [XRSettings](Class-XRSettings).

## Build an XR options menu

Get the server through `Engine` so the same script also runs in builds without OpenXR (Web).

**GDScript**
```gdscript
var xr_settings: Object

func _ready() -> void:
	if not Engine.has_singleton(&"XRSettingsServer"):
		hide() # No OpenXR in this build.
		return
	xr_settings = Engine.get_singleton(&"XRSettingsServer")
	$RenderScale.value = xr_settings.get_render_target_size_multiplier()
	$Foveation.selected = xr_settings.get_foveation_level()

func _on_render_scale_value_changed(value: float) -> void:
	xr_settings.set_render_target_size_multiplier(value) # 0.1 to 3.

func _on_foveation_item_selected(index: int) -> void:
	xr_settings.set_foveation_level(index) # XRSettings.FOVEATION_LEVEL_OFF ... HIGH.
```

**C#**
```csharp
public override void _Ready()
{
    if (!Engine.HasSingleton("XRSettingsServer"))
    {
        Hide();
        return;
    }
    GetNode<Slider>("RenderScale").Value = XRSettingsServer.GetRenderTargetSizeMultiplier();
    GetNode<OptionButton>("Foveation").Selected = (int)XRSettingsServer.GetFoveationLevel();
}

private void OnRenderScaleValueChanged(double value) =>
    XRSettingsServer.SetRenderTargetSizeMultiplier((float)value);

private void OnFoveationItemSelected(long index) =>
    XRSettingsServer.SetFoveationLevel((XRSettings.FoveationLevel)index);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/xr_settings.hpp>
#include <godot_cpp/classes/xr_settings_server.hpp>

XRSettingsServer *xr_settings = XRSettingsServer::get_singleton();
xr_settings->set_render_target_size_multiplier(1.2);
xr_settings->set_foveation_level(XRSettings::FOVEATION_LEVEL_MEDIUM);
```

## Hide what the runtime can't do

Once the headset is running, ask which values the runtime ignores and hide their controls. Before that the list is empty.

**GDScript**
```gdscript
func _on_session_begun() -> void: # OpenXRInterface.session_begun
	for setting_name in xr_settings.get_unsupported_setting_names():
		get_node(String(setting_name).to_pascal_case()).hide() # "foveation_level" -> $FoveationLevel
```

**C#**
```csharp
private void OnSessionBegun()
{
    foreach (string settingName in XRSettingsServer.GetUnsupportedSettingNames())
    {
        GetNode<Control>(settingName.ToPascalCase()).Hide();
    }
}
```

**C++ (GDExtension)**
```cpp
PackedStringArray unsupported = XRSettingsServer::get_singleton()->get_unsupported_setting_names();
for (const String &setting_name : unsupported) {
	Object::cast_to<Control>(get_node_or_null(NodePath(setting_name.to_pascal_case())))->hide();
}
```

## Offer the refresh rates of the headset

`get_available_display_refresh_rates()` lists the rates of the runtime (Quest, Pico). `0` means "runtime default". Another value goes to the nearest rate the headset has; the player's choice stays stored.

**GDScript**
```gdscript
func _fill_refresh_rates() -> void:
	$RefreshRate.clear()
	$RefreshRate.add_item("Default", 0)
	for rate in xr_settings.get_available_display_refresh_rates():
		$RefreshRate.add_item("%d Hz" % rate, int(rate))

func _on_refresh_rate_item_selected(index: int) -> void:
	xr_settings.set_display_refresh_rate($RefreshRate.get_item_id(index))
```

**C#**
```csharp
private void FillRefreshRates()
{
    var list = GetNode<OptionButton>("RefreshRate");
    list.Clear();
    list.AddItem("Default", 0);
    foreach (double rate in XRSettingsServer.GetAvailableDisplayRefreshRates())
    {
        list.AddItem($"{rate:0} Hz", (int)rate);
    }
}

private void OnRefreshRateItemSelected(long index) =>
    XRSettingsServer.SetDisplayRefreshRate(GetNode<OptionButton>("RefreshRate").GetItemId((int)index));
```

**C++ (GDExtension)**
```cpp
PackedFloat64Array rates = XRSettingsServer::get_singleton()->get_available_display_refresh_rates();
XRSettingsServer::get_singleton()->set_display_refresh_rate(rates.is_empty() ? 0.0 : rates[rates.size() - 1]);
```

## Ask for more performance

The CPU and GPU levels are hints to the runtime (`XR_EXT_performance_settings`). `PERFORMANCE_LEVEL_RUNTIME_DEFAULT` leaves the runtime alone.

**GDScript**
```gdscript
xr_settings.set_gpu_level(XRSettings.PERFORMANCE_LEVEL_SUSTAINED_HIGH)
xr_settings.set_cpu_level(XRSettings.PERFORMANCE_LEVEL_POWER_SAVINGS)
```

**C#**
```csharp
XRSettingsServer.SetGpuLevel(XRSettings.PerformanceLevel.SustainedHigh);
XRSettingsServer.SetCpuLevel(XRSettings.PerformanceLevel.PowerSavings);
```

**C++ (GDExtension)**
```cpp
XRSettingsServer::get_singleton()->set_gpu_level(XRSettings::PERFORMANCE_LEVEL_SUSTAINED_HIGH);
```

## Respect the hand tracking choice

The OpenXR hand tracking extension is switched by the project setting `xr/openxr/extensions/hand_tracking` at startup. The player's choice is for your game: show or hide the hands.

**GDScript**
```gdscript
func _ready() -> void:
	var xr_settings := Engine.get_singleton(&"XRSettingsServer")
	$LeftHand.visible = xr_settings.is_hand_tracking_enabled()
	xr_settings.hand_tracking_enabled_changed.connect(func(enabled: bool) -> void:
		$LeftHand.visible = enabled
		$RightHand.visible = enabled)
```

**C#**
```csharp
public override void _Ready()
{
    GetNode<Node3D>("LeftHand").Visible = XRSettingsServer.IsHandTrackingEnabled();
    XRSettingsServer.Singleton.HandTrackingEnabledChanged += enabled =>
    {
        GetNode<Node3D>("LeftHand").Visible = enabled;
        GetNode<Node3D>("RightHand").Visible = enabled;
    };
}
```

**C++ (GDExtension)**
```cpp
XRSettingsServer::get_singleton()->connect("hand_tracking_enabled_changed",
		callable_mp(this, &Hands::on_hand_tracking_enabled_changed));
```

Every value has such a signal (`foveation_level_changed`, `render_target_size_multiplier_changed`, ...). It fires when the value was applied, also while it waits for the headset.

## Ship other defaults

The defaults are the values of a new `XRSettings` (render scale 1.0, foveation off, runtime refresh rate). To ship others, for example medium foveation on a standalone headset, create an `XRSettings` resource in the Inspector, save it as `.tres` and add the project setting `settings/defaults/xr` with its path ([Settings Servers](Settings-Servers)).

![Inspector of an XRSettings resource](images/XR-Settings/insp-xr-settings.png)

## The stored file

After `set_render_target_size_multiplier(1.2)`, `set_foveation_level(XRSettings.FOVEATION_LEVEL_MEDIUM)` and `save()`, `user://settings/xr.ini` contains:

```ini
[root]
$type=XRSettings
$format_version=1
foveation_level=Medium
render_target_size_multiplier=1.2000000476837158
metadata/settings_version=1
```

Without a headset, `get_deferred_setting_names()` then returns `["foveation_level"]`: the value waits for an OpenXR session.

## Platforms

| Platform | Works |
|---|---|
| Windows, Linux | yes (SteamVR, Meta Quest Link, Monado). Foveation and refresh rate mostly unsupported on desktop runtimes. |
| Android | yes (Meta Quest, Pico, other OpenXR headsets): all values. |
| macOS | the server exists, no OpenXR runtime: values are stored and wait. |
| iOS, Web | no OpenXR module: `Engine.has_singleton("XRSettingsServer")` is `false`. WebXR is not covered. |

The server costs nothing per frame; it only works when a value changes or a session begins.

## Limitations

- Only the OpenXR interface; WebXR and other interfaces are not driven.
- Hand tracking can't be switched on or off at runtime (OpenXR extensions are fixed at startup).
- The runtime does not report whether it supports the CPU and GPU levels; runtimes without the extension ignore them.
- `display_refresh_rate` reads back the player's choice, not the rate the runtime actually uses (see `OpenXRInterface.display_refresh_rate`).

Issue: #30
