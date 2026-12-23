# SaveRequest

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#668](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/668) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One resource save that writes its file on a thread.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum State](#enum-state)<br>
6\. [Property Descriptions](#property-descriptions)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [cancel](#cancel)<br>
8\. [Measurements](#measurements)<br>
9\. [Example](#example)<br>
&emsp;9.1\. [GDScript](#gdscript)<br>
&emsp;9.2\. [C#](#c)<br>
&emsp;9.3\. [C++ (GDExtension)](#c-gdextension)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Description

A `SaveRequest` is returned by [ResourceSaver.save_threaded_request()](Class-ResourceSaver#save_threaded_request), already running. It cannot be created in any other way. It holds the `state`, the `progress` and, once it ended, the `result`. Exactly one of `finished` and `failed` arrives, always from the main message queue and never inside the call that created the request; a canceled request emits nothing.

The resource is serialized on the calling thread. A worker compresses the bytes (with `ResourceSaver.FLAG_COMPRESS`), writes `<path>.tmp` and replaces `path` with that file. Guide: [Threaded Saving](Threaded-Saving).

## Properties

| Version | Type | Name |
|---|---|---|
| 0.3.0 | `int` | `flags` |
| 0.3.0 | `String` | `path` |
| 0.3.0 | `float` | `progress` |
| 0.3.0 | `ResourceSaveResult` | `result` |
| 0.3.0 | `int` | `state` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `void` | [cancel](#cancel)() |

## Signals

- `changed()`: emitted on the main thread when `progress` moved, at most once per frame.
- `failed(error: Error)`: emitted when the save failed; `result` holds the error and the message. `finished` is not emitted.
- `finished()`: emitted when the file at `path` has been replaced. `failed` is not emitted.

## Enumerations

### enum State

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `STATE_RUNNING` | 0 | The save waits or runs. |
| 0.3.0 | `STATE_FINISHED` | 1 | The file was written and replaced the target. |
| 0.3.0 | `STATE_FAILED` | 2 | The save failed; see `result`. |
| 0.3.0 | `STATE_CANCELED` | 3 | Canceled with `cancel()` or replaced by a newer save to the same path. The target is unchanged. |

## Property Descriptions

- `flags`: the `ResourceSaver.SaverFlags` the save was requested with.
- `path`: the target path, as given to `save_threaded_request()` (or `Resource.resource_path` if that was empty).
- `progress`: share of the uncompressed bytes written, from `0.0` to `1.0`. `0.0` while waiting and for savers that write by path; `1.0` once `STATE_FINISHED`.
- `result`: `null` while `STATE_RUNNING`. A canceled request holds `ERR_SKIP` (`ERR_CANCELED` with `application/run/specific_errors` on). With the setting on, a failed one holds the exact cause of the file if the system names it. If writing succeeded but the target could not be replaced, `error_message` names the kept temporary file.
- `state`: changes only on the main thread, in the same flush that emits `finished` or `failed`.

## Method Descriptions

### cancel

`void` **cancel**()

Stops the save before the file is written, between two written chunks, or before the target is replaced. The temporary file is deleted and `state` becomes `STATE_CANCELED` in a later frame; no signal is emitted. A request that still waits for another save to the same path ends `STATE_CANCELED` at once.

Once the replace has begun, this method does nothing: the request ends with `finished` or `failed`. Call it on the main thread only.

## Measurements
Timings of `save_threaded_request()` against `save()` at 1, 8 and 64 MiB, with machine and build type, are in the [Measurements of Threaded-Saving](Threaded-Saving#measurements).

## Example

### GDScript
```gdscript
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
```
### C#
```csharp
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
```
The C# enum of `state` is `SaveRequest.StateEnum`.

### C++ (GDExtension)
```cpp
#include "core/io/resource_saver.h"
#include "core/io/save_request.h"

Ref<SaveRequest> request = ResourceSaver::save_threaded_request(world, "user://world.res", ResourceSaver::FLAG_COMPRESS);
request->connect("finished", callable_mp(this, &MyNode::_on_world_saved));
request->connect("failed", callable_mp(this, &MyNode::_on_world_failed));
```

Issue: #692

## Guides

- No guide yet.
