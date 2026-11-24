# Video files

Ogg Theora videos (`.ogv`) load with `ResourceLoader.load()` as [`VideoStreamTheora`](https://docs.godotengine.org/en/latest/classes/class_videostreamtheora.html) from any path: `res://`, `user://`, a mod folder, an absolute path, a PCK or a path prefix (see [Path-Prefixes](Path-Prefixes)). The resource cache, `load_threaded_request()` and `exists()` work like for any other resource. Godot never imports `.ogv` files, so project files and files added at runtime behave the same.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
var video := load("user://videos/intro.ogv") as VideoStreamTheora
$VideoStreamPlayer.stream = video
$VideoStreamPlayer.play()

# In the background:
ResourceLoader.load_threaded_request("user://videos/credits.ogv", "VideoStreamTheora")
```

**C#**
```csharp
var video = GD.Load<VideoStreamTheora>("user://videos/intro.ogv");
var player = GetNode<VideoStreamPlayer>("VideoStreamPlayer");
player.Stream = video;
player.Play();

ResourceLoader.LoadThreadedRequest("user://videos/credits.ogv", "VideoStreamTheora");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/video_stream_player.hpp>
#include <godot_cpp/classes/video_stream_theora.hpp>

using namespace godot;

Ref<VideoStreamTheora> video = ResourceLoader::get_singleton()->load("user://videos/intro.ogv");
if (video.is_valid()) {
	player->set_stream(video);
	player->play();
}
```

## Reference

| File | Loaded by |
|---|---|
| `.ogv` anywhere, no `.import` file (the normal case) | runtime loader (`ResourceFormatLoaderTheora`) |
| `.ogv` with a `.import` file of an editor import plugin | that importer |
| `.ogv` with import mode "Keep File" or "Skip File" | runtime loader |

| Call | Result |
|---|---|
| `ResourceLoader.load(path)` / hint `"Resource"` / `"VideoStream"` | `VideoStreamTheora`; `stream.file` is the path |
| `ResourceLoader.exists(path)` | `true` if the file exists |
| `ResourceLoader.load_threaded_request(path)` | loads in the background |
| a file that is not Ogg | `null`, error `ERR_FILE_UNRECOGNIZED` |
| `ResourceSaver.save(stream, "x.ogv")` | fails: no Theora encoder at runtime |

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | Theora is decoded on the CPU while playing. |
| Web | ✔ | Files only in `user://` (IndexedDB) and the PCK. Single-threaded export: `load_threaded_request()` loads on the main thread. |

## Limitations

- **Streamed from the file:** the resource only stores the path. Each playback opens the file and reads it while playing, so the file must stay in place (do not delete or overwrite it during playback).
- **Checked lazily:** loading checks only the Ogg container (`OggS`). A broken Theora stream loads, and the error shows when playback starts.
- **Extension:** only `.ogv`. Rename Theora videos that end in `.ogg` (`.ogg` loads as [`AudioStreamOggVorbis`](Class-AudioStreamOggVorbis)).
- **Saving:** not possible. Movie Maker mode records `.ogv` in the editor only. Copy the file with `DirAccess.copy_absolute()` instead.

Classes: [ResourceLoader](Class-ResourceLoader).
Issue: #105
