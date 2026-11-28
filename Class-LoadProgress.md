# LoadProgress

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Snapshot of the progress of loading a set of files.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Tutorials](#tutorials)
<!-- /toc -->

## Description

`LoadProgress` is the one progress model for loading several files: `ResourceDatabase.preload_progress` and `ResourceDatabase.get_preload_progress()` report `ResourceDatabase.preload_from()` (also with manifests), `ResourceLoader.load_threaded_get_manifest_status()` reports a `FilesManifest`, and `TransitionScreen.get_load_progress()` reports a scene transition. A snapshot does not change after it was created: ask again (or wait for the next signal) for newer values.

**GDScript**
```gdscript
var progress := ResourceLoader.load_threaded_step_manifest(manifest)
print("%d / %d loaded (%.0f %%)" % [progress.get_loaded_count(), progress.get_total_count(), progress.get_ratio() * 100.0])
```

**C#**
```csharp
LoadProgress progress = ResourceLoader.LoadThreadedGetManifestStatus(manifest);
GD.Print($"{progress.GetLoadedCount()} / {progress.GetTotalCount()} loaded ({progress.GetRatio() * 100.0:0} %)");
```

**C++ (GDExtension)**
```cpp
Ref<LoadProgress> progress = ResourceLoader::get_singleton()->load_threaded_step_manifest(manifest);
UtilityFunctions::print(progress->get_loaded_count(), " / ", progress->get_total_count(), " loaded");
```

## Methods

| Return | Method |
|---|---|
| `int` | `get_loaded_count()` const: files loaded (or failed, which is also done) |
| `float` | `get_ratio()` const: 0.0 to 1.0, includes files still loading where reported; 1.0 when there is nothing to load |
| `int` | `get_total_count()` const: files to load |
| `bool` | `is_finished()` const: every file is loaded, also if there are no files |

## Tutorials

- [Guide: Scene Transitions](Scene-Transitions#load-progress)
