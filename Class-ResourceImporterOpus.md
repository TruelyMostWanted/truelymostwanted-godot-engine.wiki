# ResourceImporterOpus

**Inherits:** [ResourceImporter](https://docs.godotengine.org/en/stable/classes/class_resourceimporter.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Imports an Opus audio file for playback. Editor only.

> Added by this engine (carried from upstream PR [godotengine/godot#117921](https://github.com/godotengine/godot/pull/117921)). The class exists in the editor, not in exported games.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Import options](#import-options)<br>
3\. [Tutorials](#tutorials)
<!-- /toc -->

## Description

Opus is a lossy format with better quality than MP3 and Ogg Vorbis at the same bitrate. Prefer Opus over MP3, unless your only source is an MP3 (no double lossy compression). Opus needs more CPU to decode than WAV; use WAV for many simultaneous sounds on low-end devices. The importer reads `.opus` files and saves an [AudioStreamOpus](Class-AudioStreamOpus).

The options can also be changed in the `.import` file, then reimport.

**GDScript**
```gdscript
var cfg := ConfigFile.new()
cfg.load("res://music/theme.opus.import")
cfg.set_value("params", "loop", true)
cfg.set_value("params", "loop_offset", 2.0)
cfg.save("res://music/theme.opus.import")
EditorInterface.get_resource_filesystem().reimport_files(["res://music/theme.opus"])
```

**C#**
```csharp
var cfg = new ConfigFile();
cfg.Load("res://music/theme.opus.import");
cfg.SetValue("params", "loop", true);
cfg.SetValue("params", "loop_offset", 2.0);
cfg.Save("res://music/theme.opus.import");
EditorInterface.Singleton.GetResourceFilesystem().ReimportFiles(["res://music/theme.opus"]);
```

**C++ (GDExtension)**
```cpp
Ref<ConfigFile> cfg;
cfg.instantiate();
cfg->load("res://music/theme.opus.import");
cfg->set_value("params", "loop", true);
cfg->set_value("params", "loop_offset", 2.0);
cfg->save("res://music/theme.opus.import");
```

## Import options

| Type | Name | Default |
|---|---|---|
| int | bar_beats | 4 |
| int | beat_count | 0 |
| float | bpm | 0 |
| bool | loop | false |
| float | loop_offset | 0 |

- **bar_beats**, **beat_count**, **bpm**: only for interactive music; the Advanced Import Settings dialog edits them with a preview.
- **loop**: after the end (or the last beat), playback restarts at `loop_offset`. `AudioStreamPlayer.finished` is not emitted for looping audio.
- **loop_offset**: seconds from the start where the loop begins; `0.0` loops the whole file. Only used with `loop`.

## Tutorials

- [Guide: 195-feature-opus-audio](Opus-Audio)
