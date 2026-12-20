# AudioStreamOggVorbis

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#103](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/103)

**Inherits:** [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A class representing an Ogg Vorbis audio stream.

> This page lists only what this engine adds to `AudioStreamOggVorbis`. Everything else is described in the official [AudioStreamOggVorbis](https://docs.godotengine.org/en/stable/classes/class_audiostreamoggvorbis.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Runtime loading](#runtime-loading)<br>
3\. [Example](#example)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

This engine adds no new methods or properties. It registers a runtime `ResourceFormatLoader` for `.ogg` files, so that `ResourceLoader` handles Ogg Vorbis files that are not imported, with the resource cache, `load_threaded_request()` and `exists()`.

## Runtime loading

- **Loading:** `.ogg` files without an import (in `user://`, a mod folder, at an absolute path or in a PCK as raw files) load as `AudioStreamOggVorbis` with the default import options (`loop` off, no `bpm`). The data stays compressed and is decoded while playing.
- **Importer precedence:** `.ogg` files under `res://` with a `.import` file still load through the importer, unless the import mode is "Keep File" or "Skip File".
- **Saving:** not possible; the engine has no Ogg Vorbis encoder. Save as `.tres` or `.res` instead.

## Example

**GDScript**
```gdscript
var music := ResourceLoader.load("user://music/theme.ogg") as AudioStreamOggVorbis
music.loop = true
```

**C#**
```csharp
var music = ResourceLoader.Load<AudioStreamOggVorbis>("user://music/theme.ogg");
music.Loop = true;
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_ogg_vorbis.hpp>
#include <godot_cpp/classes/resource_loader.hpp>

using namespace godot;

Ref<AudioStreamOggVorbis> music = ResourceLoader::get_singleton()->load("user://music/theme.ogg");
music->set_loop(true);
```

## Guides

- [Guide: Audio-Files](Audio-Files)
- [Audio Stream Track Info](Audio-Track-Information)
