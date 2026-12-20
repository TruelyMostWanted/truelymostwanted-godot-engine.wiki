# ResourceImporterOpus

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#363](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/363) [!761](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/761)

**Inherits:** [ResourceImporter](https://docs.godotengine.org/en/stable/classes/class_resourceimporter.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Imports an Opus audio file for playback.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [bar_beats](#bar_beats)<br>
&emsp;3.2\. [beat_count](#beat_count)<br>
&emsp;3.3\. [bpm](#bpm)<br>
&emsp;3.4\. [loop](#loop)<br>
&emsp;3.5\. [loop_offset](#loop_offset)<br>
4\. [Import options](#import-options)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

Opus is a lossy audio format, with better audio quality compared to [ResourceImporterMP3](https://docs.godotengine.org/en/stable/classes/class_resourceimportermp3.html) and [ResourceImporterOggVorbis](https://docs.godotengine.org/en/stable/classes/class_resourceimporteroggvorbis.html) at a given bitrate.

In most cases, it's recommended to use Opus over MP3. However, if you're using an MP3 sound source with no higher quality source available, then it's recommended to use the MP3 file directly to avoid double lossy compression.

Opus requires more CPU to decode than [ResourceImporterWAV](https://docs.godotengine.org/en/stable/classes/class_resourceimporterwav.html). If you need to play a lot of simultaneous sounds, it's recommended to use WAV for those sounds instead, especially if targeting low-end devices.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `int` | [bar_beats](#bar_beats) | `4` |
| 0.1.0 | `int` | [beat_count](#beat_count) | `0` |
| 0.1.0 | `float` | [bpm](#bpm) | `0` |
| 0.1.0 | `bool` | [loop](#loop) | `false` |
| 0.1.0 | `float` | [loop_offset](#loop_offset) | `0` |

## Property Descriptions

### bar_beats
`int` **bar_beats** = `4`

The number of beats within a single bar in the audio track. This is only relevant for music that wishes to make use of interactive music functionality, not sound effects.

A more convenient editor for `bar_beats` is provided in the **Advanced Import Settings** dialog, as it lets you preview your changes without having to reimport the audio.

### beat_count
`int` **beat_count** = `0`

The length of the audio track, in beats. The actual duration of the audio file might be longer than what is indicated by this property. This is only relevant for music that wishes to make use of interactive music functionality, not sound effects.

A more convenient editor for `beat_count` is provided in the **Advanced Import Settings** dialog, as it lets you preview your changes without having to reimport the audio.

### bpm
`float` **bpm** = `0`

The tempo of the audio track, measured in beats per minute. This should match the BPM measure that was used to compose the track. This is only relevant for music that wishes to make use of interactive music functionality, not sound effects.

A more convenient editor for `bpm` is provided in the **Advanced Import Settings** dialog, as it lets you preview your changes without having to reimport the audio.

### loop
`bool` **loop** = `false`

If enabled, the audio will begin playing either from the beginning or from `loop_offset`, after playback ends by either reaching the end of the audio or reaching the end of the last beat according to the amount specified in `beat_count`.

**Note:** In [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html), the `AudioStreamPlayer.finished` signal won't be emitted for looping audio when it reaches the end of the audio file, as the audio will keep playing indefinitely.

### loop_offset
`float` **loop_offset** = `0`

Determines where audio will start to loop after playback reaches the end of the audio. This can be used to only loop a part of the audio file, which is useful for some ambient sounds or music. The value is determined in seconds relative to the beginning of the audio. A value of `0.0` will loop the entire audio file.

Only has an effect if `loop` is `true`.

A more convenient editor for `loop_offset` is provided in the **Advanced Import Settings** dialog, as it lets you preview your changes without having to reimport the audio.

## Import options

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | int | bar_beats | 4 |
| 0.1.0 | int | beat_count | 0 |
| 0.1.0 | float | bpm | 0 |
| 0.1.0 | bool | loop | false |
| 0.1.0 | float | loop_offset | 0 |

- **bar_beats**, **beat_count**, **bpm**: only for interactive music; the Advanced Import Settings dialog edits them with a preview.
- **loop**: after the end (or the last beat), playback restarts at `loop_offset`. `AudioStreamPlayer.finished` is not emitted for looping audio.
- **loop_offset**: seconds from the start where the loop begins; `0.0` loops the whole file. Only used with `loop`.

## Example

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

## Guides

- [Guide: 195-feature-opus-audio](Opus-Audio)
