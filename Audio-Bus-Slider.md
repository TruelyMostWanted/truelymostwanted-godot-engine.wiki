# Audio Bus Slider

> [!IMPORTANT]
> **VERSION:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#754](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/754) [!778](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/778)

Let the player set the volume of one audio bus with one node, without script.

- `AudioBusHSlider` (horizontal) and `AudioBusVSlider` (vertical) set the volume of the bus `bus_name`.
- The value is saved through `AudioBusSettingsServer` ([Audio Bus Settings](Audio-Bus-Settings)) and is back after a restart.
- Class reference: [Class-AudioBusHSlider](Class-AudioBusHSlider), [Class-AudioBusVSlider](Class-AudioBusVSlider).

<!-- toc -->
**Contents**

1\. [Adding a volume slider](#adding-a-volume-slider)<br>
2\. [Decibel and not saved](#decibel-and-not-saved)<br>
3\. [Mute](#mute)<br>
4\. [Behaviour](#behaviour)<br>
5\. [Inspector](#inspector)<br>
6\. [Platforms](#platforms)<br>
7\. [Test project](#test-project)
<!-- /toc -->

## Adding a volume slider

- Set `bus_name`; the slider runs from 0 to 100 percent (100 is 0 dB).

**GDScript**
```gdscript
var slider := AudioBusHSlider.new()
slider.bus_name = &"Master"
add_child(slider)
```

**C#**
```csharp
var slider = new AudioBusHSlider();
slider.BusName = "Master";
AddChild(slider);
```

**C++ (GDExtension)**
```cpp
AudioBusHSlider *slider = memnew(AudioBusHSlider);
slider->set_bus_name("Master");
add_child(slider);
```

## Decibel and not saved

- `display_mode = DISPLAY_DECIBEL` gives -80 to 24 dB, the range of the bus sliders in the editor.
- `store = false` changes only `AudioServer`; nothing is saved.

```gdscript
var decibel := AudioBusVSlider.new()
decibel.bus_name = &"Music"
decibel.display_mode = AudioBusVSlider.DISPLAY_DECIBEL
decibel.store = false
add_child(decibel)
```

```csharp
var decibel = new AudioBusVSlider();
decibel.BusName = "Music";
decibel.DisplayMode = AudioBusVSlider.DisplayModeEnum.Decibel;
decibel.Store = false;
AddChild(decibel);
```

```cpp
AudioBusVSlider *decibel = memnew(AudioBusVSlider);
decibel->set_bus_name("Music");
decibel->set_display_mode(AudioBusVSlider::DISPLAY_DECIBEL);
decibel->set_store(false);
add_child(decibel);
```

## Mute

- `mute_on_zero = true` mutes the bus at the minimum and unmutes it when the slider leaves it.
- `toggle_mute()` mutes or unmutes the bus; call it from your own button. The slider has no mute button inside.

```gdscript
slider.mute_on_zero = true
$MuteButton.pressed.connect(slider.toggle_mute)
```

```csharp
slider.MuteOnZero = true;
GetNode<Button>("MuteButton").Pressed += slider.ToggleMute;
```

```cpp
slider->set_mute_on_zero(true);
mute_button->connect("pressed", callable_mp(slider, &AudioBusHSlider::toggle_mute));
```

## Behaviour

- The slider follows changes made through `AudioBusSettingsServer` (for example a second slider of the same bus) and reads the bus again on `AudioServer.bus_layout_changed`. `AudioServer.set_bus_volume_db()` alone emits no signal, so the slider does not see it.
- Changing `display_mode` converts the shown value; the bus volume stays as it is, also when a saved decibel slider is loaded.
- In the editor the slider neither changes nor reads the buses: editing a slider in a scene leaves the editor's buses and the stored settings alone.
- `store = true` uses `AudioBusSettingsServer` when the bus is a player bus and `settings/audio_bus/store_volume` is on; otherwise it sets `AudioServer` directly.
- A bus that the project does not have changes nothing, and the node shows a configuration warning. Without `bus_name` the slider is a plain slider with the range of the display mode.
- The range properties of the slider (`min_value`, `max_value`, `step`) are set by `display_mode`.

## Inspector

- `bus_name` is a drop-down of the buses of the project.
- The `AudioBusListSettings` mixer in the Inspector uses `AudioBusHSlider` (decibel, no bus name) for its volume sliders.
- The Subtitles dock timeline draws its waveform with `AudioWaveform`.

![Inspector of an AudioBusHSlider: Bus Name Master, Display Mode, Store, Mute on Zero](images/Audio-Bus-Slider/insp-audio-bus-h-slider.png)

![Inspector of an AudioBusVSlider with the same properties](images/Audio-Bus-Slider/insp-audio-bus-v-slider.png)

## Platforms

- All platforms, including the web export; no files other than the settings file in `user://`.

## Test project

- [`audio-bus-slider`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-bus-slider): `Example` and `Test` in GDScript and C#.

Issues: #755
