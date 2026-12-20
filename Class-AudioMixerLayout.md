# AudioMixerLayout

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#74](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/74)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A list of [AudioMixerChannel](Class-AudioMixerChannel) definitions for the [AudioMixerServer](Class-AudioMixerServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [channels](#channels)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_channel](#add_channel)<br>
&emsp;5.2\. [find_channel](#find_channel)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

An `AudioMixerLayout` holds the channel definitions of a project. Edit it in the Inspector, save it as a `.tres` file and set its path in the project setting `audio/mixer/default_layout`; the [AudioMixerServer](Class-AudioMixerServer) loads it on its first use. A layout can also be loaded at any time with [`AudioMixerServer.apply_layout()`](Class-AudioMixerServer#apply_layout).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `AudioMixerChannel[]` | [channels](#channels) | `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_channel](#add_channel)(channel: `AudioMixerChannel`) |
| 0.1.0 | `AudioMixerChannel` | [find_channel](#find_channel)(name: `StringName`) const |

## Property Descriptions

### channels
`AudioMixerChannel[]` **channels** = `[]`
- `void set_channels(value: AudioMixerChannel[])`
- `AudioMixerChannel[] get_channels()`

The channel definitions. If two channels have the same name, the later one replaces the earlier one when the layout is loaded.

## Method Descriptions

### add_channel
`void` **add_channel**(channel: `AudioMixerChannel`)

Appends `channel` to `channels`.

### find_channel
`AudioMixerChannel` **find_channel**(name: `StringName`) const

Returns the first channel whose [`AudioMixerChannel.channel_name`](Class-AudioMixerChannel#channel_name) is `name`, or `null` if there is none.

## Example

**GDScript**
```gdscript
var layout = AudioMixerLayout.new()
for channel_name in [&"music", &"ambience", &"voice", &"sfx"]:
	var channel = AudioMixerChannel.new()
	channel.channel_name = channel_name
	layout.add_channel(channel)
ResourceSaver.save(layout, "res://audio/mixer_layout.tres")

AudioMixerServer.apply_layout(layout)
print(layout.find_channel(&"music").bus)
```

**C#**
```csharp
var layout = new AudioMixerLayout();
foreach (string name in new[] { "music", "ambience", "voice", "sfx" })
{
    layout.AddChannel(new AudioMixerChannel { ChannelName = name });
}
ResourceSaver.Save(layout, "res://audio/mixer_layout.tres");

AudioMixerServer.ApplyLayout(layout);
GD.Print(layout.FindChannel("music").Bus);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_mixer_channel.hpp>
#include <godot_cpp/classes/audio_mixer_layout.hpp>
#include <godot_cpp/classes/audio_mixer_server.hpp>
#include <godot_cpp/classes/resource_saver.hpp>

Ref<AudioMixerLayout> layout;
layout.instantiate();
const char *names[] = { "music", "ambience", "voice", "sfx" };
for (const char *n : names) {
	Ref<AudioMixerChannel> channel;
	channel.instantiate();
	channel->set_channel_name(n);
	layout->add_channel(channel);
}
ResourceSaver::get_singleton()->save(layout, "res://audio/mixer_layout.tres");

AudioMixerServer::get_singleton()->apply_layout(layout);
```

## Guides

- [Guide: Audio-Mixer](Audio-Mixer)
