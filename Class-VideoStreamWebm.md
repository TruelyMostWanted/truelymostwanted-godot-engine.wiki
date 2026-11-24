# VideoStreamWebm

**Inherits:** [VideoStream](https://docs.godotengine.org/en/stable/classes/class_videostream.html) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

**Experimental.** [VideoStream](https://docs.godotengine.org/en/stable/classes/class_videostream.html) resource for WebM videos.

> Added by this engine (carried from upstream PR [godotengine/godot#119299](https://github.com/godotengine/godot/pull/119299)). It has no methods or properties of its own; `file` comes from `VideoStream`.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)
<!-- /toc -->

## Description

Handles the [WebM](https://www.webmproject.org/) format with the extension `.webm`. It is decoded on the CPU. Supported video codec: VP9. Supported audio codecs: Opus and Vorbis. WebM is more efficient than `VideoStreamTheora` but needs more CPU to decode.

- VP8, AV1 and AV2 are not supported and give a blank video.
- Unlike Theora, an alpha channel is supported: WebM videos can have transparent areas.

**Runtime loading:** `.webm` files are not imported. `ResourceLoader.load()` returns a `VideoStreamWebm` for any `.webm` path, also outside the project (`user://`, a mod folder, an absolute path, a PCK), with the resource cache, `load_threaded_request()` and `exists()`. Any base class works as type hint (`VideoStream`, `Resource`). The resource only stores the path in `file`: each playback opens the file and streams it, so the video is never held in memory as a whole, and the file must stay in place while it plays. Loading checks only the EBML header (otherwise `ERR_FILE_UNRECOGNIZED`); the codec headers are read when playback starts. If an editor import plugin imports `.webm` files, those files load through it, unless the import mode is "Keep File" or "Skip File".

**Note:** `ResourceSaver.save()` cannot write `.webm` files (no WebM encoder).

**GDScript**
```gdscript
var stream := VideoStreamWebm.new()
stream.file = "user://videos/intro.webm"
$VideoStreamPlayer.stream = stream
$VideoStreamPlayer.play()
```

**C#**
```csharp
var stream = new VideoStreamWebm { File = "user://videos/intro.webm" };
var player = GetNode<VideoStreamPlayer>("VideoStreamPlayer");
player.Stream = stream;
player.Play();
```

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

## Tutorials

- [Guide: 196-feature-webm-video](WebM-Video)
- [Guide: WebM Video](WebM-Video#load-at-runtime)
