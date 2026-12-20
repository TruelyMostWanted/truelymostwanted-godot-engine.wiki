# AudioStreamPlaybackOpus

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#195](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/195)

**Inherits:** [AudioStreamPlaybackResampled](https://docs.godotengine.org/en/stable/classes/class_audiostreamplaybackresampled.html) < [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Playback class used for [AudioStreamOpus](Class-AudioStreamOpus).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Example](#example)<br>
3\. [Guides](#guides)
<!-- /toc -->

## Description

Playback component of [AudioStreamOpus](Class-AudioStreamOpus).

## Example

**GDScript**
```gdscript
var playback := stream.instantiate_playback()
playback.start(0.0)
print(playback.is_playing())
```

**C#**
```csharp
AudioStreamPlayback playback = stream.InstantiatePlayback();
playback.Start(0.0);
GD.Print(playback.IsPlaying());
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamPlayback> playback = stream->instantiate_playback();
playback->start(0.0);
UtilityFunctions::print(playback->is_playing());
```

## Guides

- [Guide: 195-feature-opus-audio](Opus-Audio)
