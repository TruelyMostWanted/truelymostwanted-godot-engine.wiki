# AudioStreamWAV

> [!IMPORTANT]
> **EXTENDED IN:** [0.1.0](Whats-New-0.1.0), [0.2.1](Whats-New-0.2.1), [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#102](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/102) [!417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/417) [!762](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/762)

**Inherits:** [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Stores audio data loaded from WAV files.

> This page lists only what this engine adds to `AudioStreamWAV`. Everything else is described in the official [AudioStreamWAV](https://docs.godotengine.org/en/stable/classes/class_audiostreamwav.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Runtime loading and saving](#runtime-loading-and-saving)
<!-- /toc -->

## Description

This engine adds no new methods or properties to `AudioStreamWAV`. It registers a runtime `ResourceFormatLoader` and `ResourceFormatSaver` for `.wav` files, so that `ResourceLoader` and `ResourceSaver` handle WAV files that are not imported, with the resource cache, `load_threaded_request()` and `exists()`.

**GDScript**
```gdscript
var stream := ResourceLoader.load("user://sounds/click.wav") as AudioStreamWAV
ResourceSaver.save(stream, "user://sounds/click_copy.wav")
```

**C#**
```csharp
var stream = ResourceLoader.Load<AudioStreamWav>("user://sounds/click.wav");
ResourceSaver.Save(stream, "user://sounds/click_copy.wav");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_wav.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/resource_saver.hpp>

using namespace godot;

Ref<AudioStreamWAV> stream = ResourceLoader::get_singleton()->load("user://sounds/click.wav");
ResourceSaver::get_singleton()->save(stream, "user://sounds/click_copy.wav");
```

## Tutorials

- [Guide: Audio-Files](Audio-Files)

## Runtime loading and saving

- **Loading:** `.wav` files without an import (for example in `user://`, in a mod folder, at an absolute path or in a PCK as raw files) load as `AudioStreamWAV` with the default import options (no compression, loop points from the file). Use `load_from_file(path, options)` to pass other options.
- **Importer precedence:** `.wav` files under `res://` with a `.import` file still load through the importer, unless the import mode is "Keep File" or "Skip File".
- **Saving:** `ResourceSaver.save()` writes a stream with `FORMAT_8_BITS` or `FORMAT_16_BITS` data to a `.wav` file, like `save_to_wav()`. `FORMAT_IMA_ADPCM` and `FORMAT_QOA` return `ERR_UNAVAILABLE`. Loop points and `tags` are not written.
