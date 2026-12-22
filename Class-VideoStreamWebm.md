# VideoStreamWebm

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#200](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/200)

**Inherits:** [VideoStream](https://docs.godotengine.org/en/stable/classes/class_videostream.html) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

[VideoStream](https://docs.godotengine.org/en/stable/classes/class_videostream.html) resource for WebM videos.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Example](#example)<br>
3\. [Guides](#guides)<br>
4\. [Planned Changes](#planned-changes)<br>
&emsp;4.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

[VideoStream](https://docs.godotengine.org/en/stable/classes/class_videostream.html) resource handling the [WebM](https://www.webmproject.org/) video format with `.webm` extension. WebM is currently decoded on the CPU, but decoding its video may be hardware-accelerated in the future.

The supported video codecs are VP9 and VP8, and the supported audio codecs are Opus and Vorbis.

WebM is more efficient than [VideoStreamTheora](https://docs.godotengine.org/en/stable/classes/class_videostreamtheora.html), but is more intensive to decode on the CPU.

**Note:** The AV1 and AV2 video codecs are not supported, and will result in a blank video. VP8 is missing too if the engine was built with `webm_vp8=no`.

**Note:** Unlike [VideoStreamTheora](https://docs.godotengine.org/en/stable/classes/class_videostreamtheora.html), an alpha channel (also known as transparency) is supported. This means WebM videos may contain transparent areas.

**Runtime loading:** `.webm` files are not imported. [`ResourceLoader.load()`](Class-ResourceLoader#load) returns a `VideoStreamWebm` for any `.webm` path, also outside the project (for example in `user://`, in a mod folder, at an absolute path or in a PCK), with the resource cache, [`ResourceLoader.load_threaded_request()`](Class-ResourceLoader#load_threaded_request) and [`ResourceLoader.exists()`](https://docs.godotengine.org/en/latest/classes/class_resourceloader.html#class-resourceloader-method-exists). Any base class works as type hint ([VideoStream](https://docs.godotengine.org/en/stable/classes/class_videostream.html), [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)). The resource only stores the path in `VideoStream.file`: each playback opens the file and streams it, so the video is never held in memory as a whole, and the file must stay in place while it plays. Loading checks only that the file starts with an EBML header (otherwise it fails with `ERR_FILE_UNRECOGNIZED`); the codec headers are read when playback starts. If an editor import plugin imports `.webm` files (a `.import` file next to the video), those files are loaded through their importer, unless the import mode is "Keep File" or "Skip File".

**Note:** [`ResourceSaver.save()`](Class-ResourceSaver#save) cannot write `.webm` files, because the engine has no WebM encoder.


**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/video_stream_webm.hpp>

using namespace godot;

Ref<VideoStreamWebm> stream;
stream.instantiate();
stream->set_file("user://videos/intro.webm");
player->set_stream(stream);
player->play();
```

## Example
**GDScript**
```gdscript
var video = ResourceLoader.load("user://videos/intro.webm") as VideoStreamWebm
$VideoStreamPlayer.stream = video
$VideoStreamPlayer.play()
```

**C#**
```csharp
var video = ResourceLoader.Load<VideoStreamWebm>("user://videos/intro.webm");
GetNode<VideoStreamPlayer>("VideoStreamPlayer").Stream = video;
GetNode<VideoStreamPlayer>("VideoStreamPlayer").Play();
```

## Guides
- [Guide: 196-feature-webm-video](WebM-Video)
- [Guide: WebM Video](WebM-Video#load-at-runtime)
- [Opus audio](Opus-Audio)

## Planned Changes

### Version 0.4.0

Features: [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958) (Planned). When a feature is released, its rows and texts move into the sections above.

#### Recorded Clips

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958)

The engine gets a WebM encoder. No property and no call of this class changes.

- [ClipRecorderServer](Class-ClipRecorderServer) and Movie Maker write `.webm` files with VP8 and Opus. This class plays them.
- `ResourceSaver.save()` still cannot write `.webm`: a `VideoStreamWebm` holds a path, not the pictures.
- A build with `webm_encoder=no` only plays. A build with `webm_vp8=no` can write clips, but not play them.

Guide: [Record Clips](Record-Clips).
