# AudioStreamPlaybackOpus

**Inherits:** [AudioStreamPlaybackResampled](https://docs.godotengine.org/en/stable/classes/class_audiostreamplaybackresampled.html) < [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Playback class used for [AudioStreamOpus](Class-AudioStreamOpus).

> Added by this engine (carried from upstream PR [godotengine/godot#117921](https://github.com/godotengine/godot/pull/117921)). It has no methods or properties of its own; use the [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html) API.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)
<!-- /toc -->

## Description

Playback component of `AudioStreamOpus`. You get one from `AudioStreamOpus.instantiate_playback()`; an `AudioStreamPlayer` does this for you.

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

## Tutorials

- [Guide: 195-feature-opus-audio](Opus-Audio)
