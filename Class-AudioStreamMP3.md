# AudioStreamMP3

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#104](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/104)

**Inherits:** [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

MP3 audio stream driver.

> This page lists only what this engine adds to `AudioStreamMP3`. Everything else is described in the official [AudioStreamMP3](https://docs.godotengine.org/en/stable/classes/class_audiostreammp3.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Runtime loading](#runtime-loading)<br>
3\. [Example](#example)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

This engine adds no new methods or properties. It registers a runtime `ResourceFormatLoader` for `.mp3` files, so that `ResourceLoader` handles MP3 files that are not imported, with the resource cache, `load_threaded_request()` and `exists()`.

## Runtime loading

- **Loading:** `.mp3` files without an import (in `user://`, a mod folder, at an absolute path or in a PCK as raw files) load as `AudioStreamMP3` with the default import options (`loop` off, no `bpm`). The data stays compressed and is decoded while playing. With `mp3_extra_formats=yes` (off by default), `.mp1` and `.mp2` files load the same way.
- **Importer precedence:** `.mp3` files under `res://` with a `.import` file still load through the importer, unless the import mode is "Keep File" or "Skip File".
- **Saving:** not possible; the engine has no MP3 encoder. Save as `.tres` or `.res` instead.

## Example

**GDScript**
```gdscript
var music := ResourceLoader.load("user://music/theme.mp3") as AudioStreamMP3
music.loop = true
```

**C#**
```csharp
var music = ResourceLoader.Load<AudioStreamMP3>("user://music/theme.mp3");
music.Loop = true;
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_mp3.hpp>
#include <godot_cpp/classes/resource_loader.hpp>

using namespace godot;

Ref<AudioStreamMP3> music = ResourceLoader::get_singleton()->load("user://music/theme.mp3");
music->set_loop(true);
```

## Guides

- [Guide: Audio-Files](Audio-Files)
- [Audio Stream Track Info](Audio-Track-Information)
