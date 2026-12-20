# Video files

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#105](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/105) [!119](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/119) [!210](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/210)

Play Ogg Theora videos (`.ogv`) from any folder: intro videos in `res://`, cutscenes a mod ships, or videos downloaded to `user://`. `load()` returns a `VideoStreamTheora` for every path.

WebM videos (`.webm`, VP9 with Opus or Vorbis audio, transparent video) load the same way as `VideoStreamWebm`; see [WebM Video](WebM-Video#load-at-runtime).

To follow along, open the folder `video-files/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/video-files): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`clip.ogv`, `kept_clip.ogv`, `testsrc.webm`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Play a video from any folder](#play-a-video-from-any-folder)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A runtime loader creates a [`VideoStreamTheora`](https://docs.godotengine.org/en/latest/classes/class_videostreamtheora.html) that stores only the path; the file is read while the video plays. Godot never imports `.ogv` files, so project files and files added at runtime behave the same, and the cache, `exists()`, background loading and [path prefixes](Path-Prefixes) work.

Full API: [ResourceLoader](Class-ResourceLoader).

![FileSystem dock with an .ogv and a .webm file; neither shows an Import tab, since videos are not imported](images/Video-Files/filesystem-video.png)

## Play a video from any folder

**GDScript**
```gdscript
$VideoStreamPlayer.stream = load("user://videos/intro.ogv")
$VideoStreamPlayer.play()
```

**C#**
```csharp
var player = GetNode<VideoStreamPlayer>("VideoStreamPlayer");
player.Stream = GD.Load<VideoStreamTheora>("user://videos/intro.ogv");
player.Play();
```

**C++ (GDExtension)**
```cpp
Ref<VideoStreamTheora> video = ResourceLoader::get_singleton()->load("user://videos/intro.ogv");
if (video.is_valid()) {
	player->set_stream(video);
	player->play();
}
```

## Platforms

All platforms; Theora is decoded on the CPU. On the Web, files come from `user://` (IndexedDB) and the PCK.

## Limitations

- The file must stay in place while the video plays; don't delete or overwrite it.
- Loading only checks the Ogg container. A broken Theora stream loads, and the error shows when playback starts.
- Only the extension `.ogv`: a Theora video named `.ogg` loads as audio ([Audio Files](Audio-Files)). Rename it.
- Videos can't be saved; copy the file with `DirAccess.copy_absolute()`. "New Resource" does not offer `VideoStreamTheora` or `VideoStreamWebm`, and **Save As** in the editor offers no `.tres` or `.res`; from code, `ResourceSaver.save()` still writes them as `.tres` or `.res`.

Issue: #105, #200
