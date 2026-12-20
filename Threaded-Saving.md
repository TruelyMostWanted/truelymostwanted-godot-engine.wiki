# Threaded Saving

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#668](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/668) [!701](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/701) [!700](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/700)

`ResourceSaver.save_threaded_request()` saves a resource to a file without blocking the frame on the file write. It returns a `SaveRequest` that is already running. Related: [[Class-SaveRequest]], [[Class-ResourceSaver]].

<!-- toc -->
**Contents**

1\. [What runs where](#what-runs-where)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [GDScript](#gdscript)<br>
&emsp;3.2\. [C#](#c)<br>
&emsp;3.3\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Rules](#rules)<br>
5\. [Example](#example)<br>
&emsp;5.1\. [GDScript](#gdscript-1)<br>
&emsp;5.2\. [C#](#c-1)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## What runs where
- **Calling thread (main):** the resource is serialized inside the call. Change the resource right after it, the file keeps the state of the call.
- **Worker thread (WorkerThreadPool):** compresses the bytes (with `ResourceSaver.FLAG_COMPRESS`), writes `<path>.tmp` and replaces `<path>`.
- **Main thread again:** `changed`, `finished` and `failed` arrive in the message queue, never inside the call.

## Data model and files
- The target is any path that `save()` accepts, for example `user://world.res`.
- The temporary file is `<path>.tmp`. It is reserved: a stale file of that name is overwritten by the next save.
- A failed, canceled or killed save leaves the old file at `<path>` unchanged. A killed save can leave a stale `<path>.tmp`.
- `SaveRequest.state`: `STATE_RUNNING`, `STATE_FINISHED`, `STATE_FAILED`, `STATE_CANCELED`.
- `SaveRequest.progress`: share of the uncompressed bytes written, 0.0 to 1.0.
- `SaveRequest.result`: `null` while running; holds the error and the message when the request ends.

## Use it
This is game code, not an editor feature: call it wherever the game saves.

### GDScript
<!-- embed: minimal-test-projects/threaded-saving/scripts/gd/Example.gd#L9-L13 -->
```gdscript
var world: Gradient = Gradient.new()
var request: SaveRequest = ResourceSaver.save_threaded_request(world, "user://threaded_saving_example.res", ResourceSaver.FLAG_COMPRESS)
request.changed.connect(_on_progress)
request.finished.connect(_on_world_saved)
request.failed.connect(func(error): push_error(error_string(error)))
```
<sub>[`minimal-test-projects/threaded-saving/scripts/gd/Example.gd`, lines 9–13](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/threaded-saving/scripts/gd/Example.gd#L9-L13)</sub>
<!-- /embed -->
### C#
<!-- embed: minimal-test-projects/threaded-saving/scripts/cs/Example.cs#L11-L15 -->
```csharp
var world = new Gradient();
SaveRequest request = ResourceSaver.SaveThreadedRequest(world, "user://threaded_saving_example.res", ResourceSaver.SaverFlags.Compress);
request.Changed += () => GD.Print("Progress changed");
request.Finished += OnWorldSaved;
request.Failed += error => GD.PushError(error.ToString());
```
<sub>[`minimal-test-projects/threaded-saving/scripts/cs/Example.cs`, lines 11–15](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/threaded-saving/scripts/cs/Example.cs#L11-L15)</sub>
<!-- /embed -->
### C++ (GDExtension)
```cpp
#include "core/io/resource_saver.h"
#include "core/io/save_request.h"

Ref<SaveRequest> request = ResourceSaver::save_threaded_request(world, "user://world.res", ResourceSaver::FLAG_COMPRESS);
request->connect("changed", callable_mp(this, &MyNode::_on_progress));
request->connect("finished", callable_mp(this, &MyNode::_on_world_saved));
request->connect("failed", callable_mp(this, &MyNode::_on_world_failed));
```

## Rules
- Exactly one of `finished` and `failed` arrives. A canceled request emits nothing.
- Two saves to one path: one runs, at most one waits. A newer request replaces the waiting one, which ends `STATE_CANCELED`.
- `ResourceSaver.save()` to the same path waits until the running save has written its file, then writes; the waiting request ends `STATE_CANCELED`.
- The engine keeps a request alive until it ended, even if the game drops its reference, and waits for running saves on quit.
- Only one-file savers: binary (`.res`, `.scn`) and text (`.tres`, `.tscn`) serialize into memory. Savers that write several files (glTF with a `.bin` and images) must use `save()`.
- Other savers, including `ResourceFormatSaver` scripts, write the whole file inside the call; only the replace is deferred.
- Call from the main thread only. From another thread the call returns a request that already failed with `ERR_UNAVAILABLE`.

## Example
The whole test-project example: it saves a `Gradient`, follows the progress and removes the file again.

### GDScript
<!-- embed: minimal-test-projects/threaded-saving/scripts/gd/Example.gd#L1-L27 -->
```gdscript
extends Node
## Minimal example of Threaded Saving: the snippets of the wiki guide, in order.
## Wiki: https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/wiki/Threaded-Saving

var _done := false


func _ready() -> void:
    var world: Gradient = Gradient.new()
    var request: SaveRequest = ResourceSaver.save_threaded_request(world, "user://threaded_saving_example.res", ResourceSaver.FLAG_COMPRESS)
    request.changed.connect(_on_progress)
    request.finished.connect(_on_world_saved)
    request.failed.connect(func(error): push_error(error_string(error)))
    await request.finished
    request = null
    world = null
    await get_tree().process_frame
    DirAccess.remove_absolute("user://threaded_saving_example.res")
    get_tree().quit()


func _on_world_saved() -> void:
    print("World saved")


func _on_progress() -> void:
    print("Progress changed")
```
<sub>[`minimal-test-projects/threaded-saving/scripts/gd/Example.gd`, lines 1–27](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/threaded-saving/scripts/gd/Example.gd#L1-L27)</sub>
<!-- /embed -->
### C#
<!-- embed: minimal-test-projects/threaded-saving/scripts/cs/Example.cs#L1-L26 -->
```csharp
using System.Threading.Tasks;
using Godot;

namespace TruelyInteractive.ThreadedSaving;

/// <summary>Minimal example of Threaded Saving: the snippets of the wiki guide, in order. Same as scripts/gd/Example.gd.</summary>
public partial class Example : Node
{
    public override async void _Ready()
    {
        var world = new Gradient();
        SaveRequest request = ResourceSaver.SaveThreadedRequest(world, "user://threaded_saving_example.res", ResourceSaver.SaverFlags.Compress);
        request.Changed += () => GD.Print("Progress changed");
        request.Finished += OnWorldSaved;
        request.Failed += error => GD.PushError(error.ToString());
        await ToSignal(request, SaveRequest.SignalName.Finished);
        DirAccess.RemoveAbsolute("user://threaded_saving_example.res");
        await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);
        GetTree().Quit();
    }

    private static void OnWorldSaved()
    {
        GD.Print("World saved");
    }
}
```
<sub>[`minimal-test-projects/threaded-saving/scripts/cs/Example.cs`, lines 1–26](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/threaded-saving/scripts/cs/Example.cs#L1-L26)</sub>
<!-- /embed -->

![Editor Output panel: request running right after the call, then finished, state FINISHED with progress 1.0, file exists and loads back as Gradient](images/Threaded-Saving/save-request.png)

## Further
- Web without threads: the file is written inside the call; `state` and `result` are final on return, only the signals arrive later.
- Files only in `user://` and the PCK on the web.
- Related classes: [[Class-ResourceSaver]], [[Class-SaveRequest]].

Issue: #692

## Measurements
Machine: AMD Ryzen 9 9900X (12 cores, 24 threads), 62 GB RAM, Windows 11 (10.0.26200). Build: editor, mono, `target=editor` (optimized, no dev_build), GDScript, headless. Resource: a `Resource` with N sub-resources (PackedFloat32Array of 128, string, Transform3D, 20 ints). Median of 9 runs per process (2 warm-up), median of 3 processes.

Expected values are the bench plan's estimates; measured values are medians on the machine above. Measured is far above expected because serializing runs on the calling thread and costs about 22 ms per MiB, about 3-5 times the estimate. The call saves about 35 % of `save()`, the part that moves to the worker.

| Case | Expected | Measured |
|---|---|---|
| save 1 MiB (`save()`) | ~10 ms | 24.15 ms |
| call 1 MiB (`save_threaded_request()` at the call) | save() minus ~1-3 ms | 14.69 ms |
| finished 1 MiB (signal arrives) | save() ± 5 ms | 36.11 ms |
| save 8 MiB | ~30-60 ms | 182.4 ms |
| call 8 MiB | save() minus ~5-15 ms | 123.7 ms |
| finished 8 MiB | save() ± 10 ms | 193.7 ms |
| save 64 MiB | ~150-400 ms | 1475 ms |
| call 64 MiB | save() minus ~60-200 ms | 958.5 ms |
| finished 64 MiB | save() ± 20 ms | 1549 ms |
| editor: `<path>.tmp` under `res://` (FileSystem dock, import, console) | skipped by the scan (extension outside `valid_extensions`, read from the code) | not measured |
| plain `save()` per call (small graph) | < 1 µs guard overhead | 371.8 µs per call (guard not separable) |

- Byte identity with `save()`: `.res` at 1, 8 and 64 MiB: identical (true).
- Failed, canceled and killed saves: target byte-identical (true); killed at 16 MB of a 67 MB temporary file, the stale `.tmp` stays.
- Worst single runs: 64 MiB finished 2315-3691 ms; 8 MiB finished 323-1509 ms (frame and disk spikes).
