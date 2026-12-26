# WebM video

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#196](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/196) [#200](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/200) [#201](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/201) [!204](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/204) [!205](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/205)

Play `.webm` videos with VP9 or VP8 video and Opus or Vorbis audio, including videos with an alpha channel (transparency). Carried from the upstream Godot pull request [#119299](https://github.com/godotengine/godot/pull/119299). **Experimental** (as upstream).

To follow along, open the folder `webm-video/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/webm-video): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`testsrc.webm`, `testsrc_alpha.webm`, `vp8_alpha.webm`, `vp8_vorbis.webm`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Play a video](#play-a-video)<br>
3\. [Load at runtime](#load-at-runtime)<br>
4\. [Transparent video](#transparent-video)<br>
5\. [VP8](#vp8)<br>
6\. [Seek](#seek)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Platforms](#platforms)<br>
&emsp;7.2\. [Limitations](#limitations)
<!-- /toc -->

## How it works

The `webm` module adds [VideoStreamWebm](Class-VideoStreamWebm). A loader returns it for every `.webm` path; the stream stores the path and reads the file while the video plays, like `VideoStreamTheora`. Godot does not import `.webm`, so files in `res://`, `user://` and mods behave the same. WebM is smaller than Theora at the same quality, but the CPU decodes it, so it costs more.

In the FileSystem dock a `.webm` file shows with the video icon, without an import step:

![FileSystem dock with testsrc.webm and testsrc_alpha.webm in a resources folder](images/WebM-Video/filesystem-webm.png)

## Play a video

**GDScript**
```gdscript
$VideoStreamPlayer.stream = load("user://videos/intro.webm")
$VideoStreamPlayer.play()
```

**C#**
```csharp
var player = GetNode<VideoStreamPlayer>("VideoStreamPlayer");
player.Stream = GD.Load<VideoStreamWebm>("user://videos/intro.webm");
player.Play();
```

**C++ (GDExtension)**
```cpp
Ref<VideoStream> video = ResourceLoader::get_singleton()->load("user://videos/intro.webm");
player->set_stream(video);
player->play();
```

You can also create the stream yourself: `var s := VideoStreamWebm.new(); s.file = "user://videos/intro.webm"`.

## Load at runtime

`load()` returns a `VideoStreamWebm` for any `.webm` path: `res://`, `user://`, a mod folder, an absolute path or a [path prefix](Path-Prefixes). The cache, `ResourceLoader.exists()` and `load_threaded_request()` work as for any resource, and every base class works as type hint (`VideoStream`, `Resource`). Loading checks only the EBML header of the file; a file that is not WebM does not load (`ERR_FILE_UNRECOGNIZED`). The codec headers are read when playback starts.

**GDScript**
```gdscript
if ResourceLoader.exists("user://videos/intro.webm", "VideoStream"):
	ResourceLoader.load_threaded_request("user://videos/intro.webm", "VideoStream")
	# ... later:
	$VideoStreamPlayer.stream = ResourceLoader.load_threaded_get("user://videos/intro.webm")
	$VideoStreamPlayer.play()
```

**C#**
```csharp
if (ResourceLoader.Exists("user://videos/intro.webm", "VideoStream"))
{
    ResourceLoader.LoadThreadedRequest("user://videos/intro.webm", "VideoStream");
    // ... later:
    var player = GetNode<VideoStreamPlayer>("VideoStreamPlayer");
    player.Stream = ResourceLoader.LoadThreadedGet("user://videos/intro.webm") as VideoStream;
    player.Play();
}
```

**C++ (GDExtension)**
```cpp
ResourceLoader *loader = ResourceLoader::get_singleton();
if (loader->exists("user://videos/intro.webm", "VideoStream")) {
	loader->load_threaded_request("user://videos/intro.webm", "VideoStream");
	// ... later:
	Ref<VideoStream> video = loader->load_threaded_get("user://videos/intro.webm");
	player->set_stream(video);
	player->play();
}
```

Godot has no importer for `.webm`. If an editor plugin adds one, files with a `.import` file load through it, unless the import mode is "Keep File" or "Skip File" ([which files load raw](Loader-Index#load-runtime-files-next-to-imported-ones)). `ResourceSaver` can't write `.webm` (the resource holds a path, not the pictures); copy the file with `DirAccess.copy_absolute()`.

## Transparent video

A VP9 video with an alpha channel plays like any other; the transparent areas show what is behind the `VideoStreamPlayer`. Encode with `ffmpeg -i in.mov -c:v libvpx-vp9 -pix_fmt yuva420p out.webm`.

Two frames from a local test: a VP8 video with alpha over a green `ColorRect` (left), and a VP8 + Vorbis video after a seek (right).

| VP8 with alpha over a green `ColorRect` | VP8 + Vorbis after a seek |
|---|---|
| ![Banner with alpha](images/WebM-Video/alpha-banner-over-green.jpg) | ![Building video after seek](images/WebM-Video/vp8-vorbis-after-seek.jpg) |

## VP8

Upstream decodes only VP9. This engine also decodes **VP8** (#201), because many existing WebM files use it. The SCons option `webm_vp8` (default `yes`) controls it; `webm_vp8=no` gives the upstream behavior and saves about 40 KB.

## Seek

**GDScript**
```gdscript
print($VideoStreamPlayer.get_stream_length())
$VideoStreamPlayer.stream_position = 5.0
```

**C#**
```csharp
GD.Print(player.GetStreamLength());
player.StreamPosition = 5.0;
```

**C++ (GDExtension)**
```cpp
UtilityFunctions::print(player->get_stream_length());
player->set_stream_position(5.0);
```

## Further

### Platforms

All platforms, including the Web export (single-threaded decoding on the main thread: use small videos there, files in `user://` or the PCK).

### Limitations

- Experimental: the API and behavior can change.
- Video codecs VP9 and VP8 (VP8 can be switched off with `webm_vp8=no`). AV1 and AV2 give a blank video. Audio: Opus and Vorbis.
- Loading only checks the EBML header. A broken stream loads, and the error shows when playback starts.
- `ResourceSaver.save()` can't write `.webm`: the resource holds a path, not the pictures. "New Resource" does not offer `VideoStreamWebm`, and **Save As** in the editor offers no `.tres` or `.res`; from code, `ResourceSaver.save()` still writes it as `.tres` or `.res`.
- Decoded on the CPU; high resolutions can be slow on low-end devices.
- Keep the file in place while the video plays.

Issues: #196 (upstream PR [godotengine/godot#119299](https://github.com/godotengine/godot/pull/119299)), #200
