# LoadRequest

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#488](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/488) [!504](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/504)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Guide: [Load Requests](Load-Requests).

One request for everything that loads: resources, the files of a [FilesManifest](Class-FilesManifest), [Preloads](Class-Preloads) and custom steps, with progress events.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [changed()](#changed)<br>
&emsp;4.2\. [failed(error: `Error`)](#failederror-error)<br>
&emsp;4.3\. [finished()](#finished)<br>
&emsp;4.4\. [started()](#started)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Kind](#enum-kind)<br>
&emsp;5.2\. [enum State](#enum-state)<br>
&emsp;5.3\. [enum WeightMode](#enum-weightmode)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [indeterminate](#indeterminate)<br>
&emsp;6.2\. [keep_finished_steps](#keep_finished_steps)<br>
&emsp;6.3\. [status_text](#status_text)<br>
&emsp;6.4\. [timing_profile](#timing_profile)<br>
&emsp;6.5\. [weigh_files_by_size](#weigh_files_by_size)<br>
&emsp;6.6\. [weight](#weight)<br>
&emsp;6.7\. [weight_mode](#weight_mode)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_custom](#add_custom)<br>
&emsp;7.2\. [add_manifest](#add_manifest)<br>
&emsp;7.3\. [add_preloads](#add_preloads)<br>
&emsp;7.4\. [add_request](#add_request)<br>
&emsp;7.5\. [add_resource](#add_resource)<br>
&emsp;7.6\. [add_scene](#add_scene)<br>
&emsp;7.7\. [add_spawn](#add_spawn)<br>
&emsp;7.8\. [cancel](#cancel)<br>
&emsp;7.9\. [complete_unit](#complete_unit)<br>
&emsp;7.10\. [get_completed_count](#get_completed_count)<br>
&emsp;7.11\. [get_current_status_text](#get_current_status_text)<br>
&emsp;7.12\. [get_current_step](#get_current_step)<br>
&emsp;7.13\. [get_error](#get_error)<br>
&emsp;7.14\. [get_kind](#get_kind)<br>
&emsp;7.15\. [get_name](#get_name)<br>
&emsp;7.16\. [get_node](#get_node)<br>
&emsp;7.17\. [get_ratio](#get_ratio)<br>
&emsp;7.18\. [get_resource](#get_resource)<br>
&emsp;7.19\. [get_resources](#get_resources)<br>
&emsp;7.20\. [get_state](#get_state)<br>
&emsp;7.21\. [get_step](#get_step)<br>
&emsp;7.22\. [get_steps](#get_steps)<br>
&emsp;7.23\. [get_total_count](#get_total_count)<br>
&emsp;7.24\. [is_finished](#is_finished)<br>
&emsp;7.25\. [is_running](#is_running)<br>
&emsp;7.26\. [set_completed_count](#set_completed_count)<br>
&emsp;7.27\. [set_total_count](#set_total_count)<br>
&emsp;7.28\. [start](#start)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)<br>
10\. [Planned Changes](#planned-changes)<br>
&emsp;10.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

A `LoadRequest` starts loads and reports their progress with signals instead of polling. A request made with `LoadRequest.new()` is a group: `add_resource()`, `add_manifest()`, `add_preloads()`, `add_custom()` and `add_request()` add steps to it, and every step is again a `LoadRequest`. `start()` starts all steps; steps added to a running request start at once.

The progress is event-driven: `changed` is emitted only after a file finished, a loader finished a load step inside a file (a sub-resource of a text or binary resource), a custom unit completed (`complete_unit()`), or a value such as `status_text` was set. Workers never emit: the events are collected and applied on the main thread, so each request emits `changed` at most once per message queue flush, even when a thousand files finish in one frame. Steps are updated before their group, so a group always sees the final state of its steps.

**Units and weights:** `get_completed_count()` and `get_total_count()` count files and custom units, for example "12 / 40 files". `get_ratio()` also includes the load steps inside a file that is still loading. How the steps of a group share its bar is chosen with `weight_mode`: `WEIGHT_MODE_COUNT` (the real units of all steps together), `WEIGHT_MODE_PROFILE` (the measured durations of the last run, see `timing_profile`) or `WEIGHT_MODE_CUSTOM` (the `weight` of each step). `weigh_files_by_size` lets large files take a larger part of their step.

**Dependencies:** a resource step lists the external resources of the file (recursively, from the file headers) when it starts and counts each one that is not cached yet as one more file. They load with the main file as their own load tasks and carry progress only: whether a broken dependency fails the main file is decided by the main load, the same on every platform. The files are collected on a worker task (with threads) or in the first frame slice of the step (without threads), never blocking `start()`.



**Note:** Without thread support (the default Web export) the files load on the main thread, one file per frame, so the progress moves per file and the page keeps drawing. A single large file is still one blocking step.

**Note:** Add steps, call `start()` and `cancel()`, and set properties on the main thread. `complete_unit()` may be called from any thread.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.3.0 | `bool` | [indeterminate](#indeterminate) = `false` |
| 0.3.0 | `bool` | [keep_finished_steps](#keep_finished_steps) = `true` |
| 0.3.0 | `String` | [status_text](#status_text) = `""` |
| 0.3.0 | `String` | [timing_profile](#timing_profile) = `""` |
| 0.3.0 | `bool` | [weigh_files_by_size](#weigh_files_by_size) = `false` |
| 0.3.0 | `float` | [weight](#weight) = `1.0` |
| 0.3.0 | `WeightMode` | [weight_mode](#weight_mode) = `0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `LoadRequest` | [add_custom](#add_custom)(name: `StringName`, total: `int` = `1`) |
| 0.3.0 | `LoadRequest` | [add_manifest](#add_manifest)(manifest: `FilesManifest`, name: `StringName` = `&""`) |
| 0.3.0 | `LoadRequest` | [add_preloads](#add_preloads)(preloads: `Preloads`, name: `StringName` = `&""`) |
| 0.3.0 | `LoadRequest` | [add_request](#add_request)(request: `LoadRequest`, name: `StringName` = `&""`) |
| 0.3.0 | `LoadRequest` | [add_resource](#add_resource)(path: `String`, type_hint: `String` = `""`, name: `StringName` = `&""`) |
| 0.3.0 | `LoadRequest` | [add_scene](#add_scene)(path: `String`, parent: `Node` = `null`, name: `StringName` = `&""`) |
| 0.3.0 | `LoadRequest` | [add_spawn](#add_spawn)(scene: `PackedScene`, count: `int`, parent: `Node`, setup: `Callable` = `Callable()`, name: `StringName` = `&""`) |
| 0.3.0 | `void` | [cancel](#cancel)() |
| 0.3.0 | `void` | [complete_unit](#complete_unit)(count: `int` = `1`) |
| 0.3.0 | `int` | [get_completed_count](#get_completed_count)() const |
| 0.3.0 | `String` | [get_current_status_text](#get_current_status_text)() const |
| 0.3.0 | `LoadRequest` | [get_current_step](#get_current_step)() const |
| 0.3.0 | `Error` | [get_error](#get_error)() const |
| 0.3.0 | `Kind` | [get_kind](#get_kind)() const |
| 0.3.0 | `StringName` | [get_name](#get_name)() const |
| 0.3.0 | `Node` | [get_node](#get_node)() const |
| 0.3.0 | `float` | [get_ratio](#get_ratio)() const |
| 0.3.0 | `Resource` | [get_resource](#get_resource)(path: `String`) const |
| 0.3.0 | `Dictionary` | [get_resources](#get_resources)() const |
| 0.3.0 | `State` | [get_state](#get_state)() const |
| 0.3.0 | `LoadRequest` | [get_step](#get_step)(name: `StringName`) const |
| 0.3.0 | `LoadRequest[]` | [get_steps](#get_steps)() const |
| 0.3.0 | `int` | [get_total_count](#get_total_count)() const |
| 0.3.0 | `bool` | [is_finished](#is_finished)() const |
| 0.3.0 | `bool` | [is_running](#is_running)() const |
| 0.3.0 | `void` | [set_completed_count](#set_completed_count)(count: `int`) |
| 0.3.0 | `void` | [set_total_count](#set_total_count)(count: `int`) |
| 0.3.0 | `void` | [start](#start)() |

## Signals

### changed()

Emitted on the main thread after a unit or a load step of this request or one of its steps completed, a step was added or left, or a value was set. At most once per flush of the message queue.

### failed(error: `Error`)

Emitted once on the main thread when a file of this request or one of its steps failed, with the first error. The other steps keep loading.

### finished()

Emitted on the main thread when every unit and every step is done. A group with `keep_finished_steps` set to `false` can finish many times.

### started()

Emitted when `start()` moves the request from idle or finished to running.

## Enumerations

### enum Kind

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `KIND_GROUP` | 0 | A group of steps, made with `LoadRequest.new()`. |
| 0.3.0 | `KIND_RESOURCE` | 1 | A resource with its dependencies, see `add_resource()`. |
| 0.3.0 | `KIND_MANIFEST` | 2 | The files of a [FilesManifest](Class-FilesManifest), see `add_manifest()`. |
| 0.3.0 | `KIND_PRELOADS` | 3 | [Preloads](Class-Preloads) loaded into the [ResourceDatabase](Class-ResourceDatabase), see `add_preloads()`. |
| 0.3.0 | `KIND_CUSTOM` | 4 | Units of game code, see `add_custom()`. |
| 0.3.0 | `KIND_SCENE` | 5 | A scene loaded and built in slices, see `add_scene()`. |
| 0.3.0 | `KIND_SPAWN` | 6 | Instances of a scene added in slices, see `add_spawn()`. |
| 0.3.0 | `KIND_MAX` | 7 | Represents the size of the `Kind` enum. |

### enum State

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `STATE_IDLE` | 0 | Not started yet. |
| 0.3.0 | `STATE_RUNNING` | 1 | Started, not all steps are done. |
| 0.3.0 | `STATE_FINISHED` | 2 | Every unit and every step is done. |
| 0.3.0 | `STATE_FAILED` | 3 | A file of this request or one of its steps failed, see `get_error()`. |
| 0.3.0 | `STATE_CANCELED` | 4 | Canceled with `cancel()`. |
| 0.3.0 | `STATE_MAX` | 5 | Represents the size of the `State` enum. |

### enum WeightMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `WEIGHT_MODE_COUNT` | 0 | The real units of all steps together: 80 files and 20 custom units give the files 80% of the bar. |
| 0.3.0 | `WEIGHT_MODE_PROFILE` | 1 | Each step weighs its duration of the last run, read from `timing_profile`. While a step has no measured duration, the counts decide (`WEIGHT_MODE_COUNT`). |
| 0.3.0 | `WEIGHT_MODE_CUSTOM` | 2 | Each step weighs its `weight`. |
| 0.3.0 | `WEIGHT_MODE_MAX` | 3 | Represents the size of the `WeightMode` enum. |

## Property Descriptions

### indeterminate
`bool` **indeterminate** = `false`
- `void set_indeterminate(value: bool)`
- `bool is_indeterminate()`

If `true`, the progress has no meaningful ratio right now, for example the place in a queue. A bar can show an indeterminate state then, like `ProgressBar.indeterminate`.

### keep_finished_steps
`bool` **keep_finished_steps** = `true`
- `void set_keep_finished_steps(value: bool)`
- `bool is_keep_finished_steps()`

If `false`, a step leaves this group when it finishes; its units, weight and duration stay with the group, so the counts, `get_ratio()` and `timing_profile` stay complete. Use it for a long-lived group that streams in the background: add a step and call `start()` whenever something is needed; the group emits `started` and `finished` again for each burst.

### status_text
`String` **status_text** = `""`
- `void set_status_text(value: String)`
- `String get_status_text()`

A text for the player, for example "Streaming assets". See `get_current_status_text()`.

### timing_profile
`String` **timing_profile** = `""`
- `void set_timing_profile(value: String)`
- `String get_timing_profile()`

A [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) path for the durations of the steps of this group. When the group finishes, the duration of each step is saved in milliseconds under its name in the section `durations`; with `WEIGHT_MODE_PROFILE` the next run reads it at `start()` and weights the steps by these durations, so the bar moves at an even pace. The profile is only written to `user://` paths (the one place that is writable on every platform); other paths, for example a profile shipped in `res://`, are only read.

### weigh_files_by_size
`bool` **weigh_files_by_size** = `false`
- `void set_weigh_files_by_size(value: bool)`
- `bool is_weigh_files_by_size()`

If `true`, the files of a step share it by their size in bytes (the imported file for imported resources), so a large file takes more of the bar than a small one. Applies to the steps of this request and of all its steps when they start. The units (`get_completed_count()`) stay files. The sizes are read with the file list, off the main thread when threads exist.

### weight
`float` **weight** = `1.0`
- `void set_weight(value: float)`
- `float get_weight()`

The share of this step in its group when the group uses `WEIGHT_MODE_CUSTOM`. The weights are relative: `0.3` and `0.7` give the same split as `3` and `7`. If every step weighs `0`, the counts decide.

### weight_mode
`WeightMode` **weight_mode** = `0`
- `void set_weight_mode(value: WeightMode)`
- `WeightMode get_weight_mode()`

How the steps of this group share its progress.

## Method Descriptions

### add_custom
`LoadRequest` **add_custom**(name: `StringName`, total: `int` = `1`)

Adds a custom step named `name` with `total` units and returns it (`KIND_CUSTOM`). Game code completes its units with `complete_unit()` or `set_completed_count()`, for example when a server answered or a navigation mesh was baked. It is finished when `get_completed_count()` reaches `get_total_count()`; a step with a total of `0` does not finish until a total is set. Fails if this request is not a group or a step with this name exists.

### add_manifest
`LoadRequest` **add_manifest**(manifest: `FilesManifest`, name: `StringName` = `&""`)

Adds a step that loads every file of `manifest` (see [`ResourceLoader.get_manifest_paths()`](Class-ResourceLoader#get_manifest_paths)) and returns it (`KIND_MANIFEST`). Each file is one unit; the files are resolved when the step starts. Without `name` the step is named after the path of the manifest. Get the loaded resources with `get_resources()` or `get_resource()`.

### add_preloads
`LoadRequest` **add_preloads**(preloads: `Preloads`, name: `StringName` = `&""`)

Adds a step that loads `preloads` into the [ResourceDatabase](Class-ResourceDatabase) and returns it (`KIND_PRELOADS`): its direct resources are stored when the step starts, each file of its paths and manifests is one unit, and after the last file the keys are applied and [`ResourceDatabase.preload_finished`](Class-ResourceDatabase#preload_finishedpreloads-preloads-error-error) is emitted, like [`ResourceDatabase.preload_from()`](Class-ResourceDatabase#preload_from).

### add_request
`LoadRequest` **add_request**(request: `LoadRequest`, name: `StringName` = `&""`)

Adds an existing `request` as a step and returns it, for example a request that another system built. With `name` the step is renamed. Fails if `request` is already a step of another request, or if it would contain itself.

### add_resource
`LoadRequest` **add_resource**(path: `String`, type_hint: `String` = `""`, name: `StringName` = `&""`)

Adds a step that loads the resource at `path` with its dependencies and returns it (`KIND_RESOURCE`). The file and each dependency that is not cached yet are one unit each; the load steps inside a file move `get_ratio()` while it loads. Without `name` the step is named after `path`. Get the resource with `get_resource()`.

### add_scene
`LoadRequest` **add_scene**(path: `String`, parent: `Node` = `null`, name: `StringName` = `&""`)

Adds a step that loads the scene at `path` like `add_resource()` (with its dependencies), then builds its nodes in slices on the main thread, and returns it (`KIND_SCENE`). Each frame builds as many nodes as fit into `ProjectSettings.application/run/load_request_frame_budget_msec`; an instanced sub-scene, and in an inherited scene the whole base scene, is built in one go as one node. Signal connections, groups and node path properties are set up after the last node, exactly as `PackedScene.instantiate()` does. If `parent` is given, the root is added to it with one [`Node.add_child()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-method-add-child) when it is built, so [`Node._enter_tree()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-enter-tree) and [`Node._ready()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-ready) of all its nodes run in that frame: this last step gets a frame of its own and takes about as long as building the nodes did. For a large scene, split it into smaller scenes or add its many repeated nodes with `add_spawn()`, which adds them to the tree spread over several frames. Without a parent the root stays outside the tree: get it with `get_node()` and add or free it yourself, as with a node from `PackedScene.instantiate()`.

`get_completed_count()` counts the files loaded and the nodes built; the node count is known once the file is loaded. In `get_ratio()` building is one more unit after the files, filled by the nodes.

**GDScript**
```gdscript
var request := LoadRequest.new()
var arena := request.add_scene("res://battle/arena.tscn", $World, &"arena")
arena.status_text = "Building the arena"
request.start()
await request.finished
var root: Node = arena.get_node()
```

**C#**
```csharp
var request = new LoadRequest();
LoadRequest arena = request.AddScene(path: "res://battle/arena.tscn", parent: GetNode(path: "World"), name: "arena");
arena.StatusText = "Building the arena";
request.Finished += () => GD.Print("Built: ", arena.GetNode().Name);
request.Start();
```

Fails with `ERR_INVALID_DATA` if the file is not a [PackedScene](https://docs.godotengine.org/en/stable/classes/class_packedscene.html), with `ERR_CANT_CREATE` if the scene cannot be built, and with `ERR_DOES_NOT_EXIST` if `parent` was freed before the root was added (the built nodes are freed then). `cancel()` while the nodes are built frees them at once. When the game quits while nodes are built, they are freed with the [SceneTree](Class-SceneTree).

### add_spawn
`LoadRequest` **add_spawn**(scene: `PackedScene`, count: `int`, parent: `Node`, setup: `Callable` = `Callable()`, name: `StringName` = `&""`)

Adds a step that instantiates `scene` `count` times in slices on the main thread and adds each instance to `parent`, and returns it (`KIND_SPAWN`). Each instance is one unit. `setup` is called as `setup(node, index)` before the instance is added, so it can be placed before its [`Node._ready()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-ready) runs; a `setup` that cannot be called with these two arguments prints one error and fails the step with `ERR_INVALID_PARAMETER`. Use it for many nodes at once, for example units, props or bullets of a pool: unlike `add_scene()`, the nodes enter the tree spread over several frames.

**GDScript**
```gdscript
func _place(node: Node3D, index: int) -> void:
	node.position = Vector3(index % 100, 0.0, floorf(index / 100.0))

func _deploy() -> void:
	var request := LoadRequest.new()
	request.add_spawn(preload("res://units/soldier.tscn"), 5000, $World/Units, _place).status_text = "Deploying units"
	request.start()
	await request.finished
```

**C#**
```csharp
private void Place(Node3D node, int index)
{
	node.Position = new Vector3(x: index % 100, y: 0, z: index / 100);
}

private void Deploy()
{
	var request = new LoadRequest();
	var soldier = GD.Load<PackedScene>(path: "res://units/soldier.tscn");
	request.AddSpawn(scene: soldier, count: 5000, parent: GetNode(path: "World/Units"), setup: Callable.From<Node3D, int>(Place)).StatusText = "Deploying units";
	request.Start();
}
```

Fails with `ERR_CANT_CREATE` if an instance cannot be created and with `ERR_DOES_NOT_EXIST` if `parent` was freed meanwhile. `cancel()` stops the spawning; the instances added so far stay.

### cancel
`void` **cancel**()

Cancels this request and all its steps: `get_state()` becomes `STATE_CANCELED` and neither `finished` nor `failed` follows. Files that already load finish in the background and are released then.

### complete_unit
`void` **complete_unit**(count: `int` = `1`)

Completes `count` units of a custom step (see `add_custom()`), up to `get_total_count()`. On the main thread the count changes at once; from another thread it is applied on the main thread with the next flush. Fails on steps that are not custom.

### get_completed_count
`int` **get_completed_count**() const

Returns the completed units: the files loaded (and failed) of a resource, manifest or preloads step, the completed units of a custom step, the sum over the steps of a group (steps that left the group with `keep_finished_steps` off included).

### get_current_status_text
`String` **get_current_status_text**() const

Returns the `status_text` of the deepest running step (see `get_current_step()`) that has one, otherwise the own `status_text`. Use it for a single status line over several steps.

### get_current_step
`LoadRequest` **get_current_step**() const

Returns the first step that is not finished, failed or canceled, or `null` if there is none.

### get_error
`Error` **get_error**() const

Returns the first error of this request or one of its steps, or `OK`. It is set when the request fails (see `failed`).

### get_kind
`Kind` **get_kind**() const

Returns what this request loads: `KIND_GROUP` for a request made with `LoadRequest.new()`, otherwise the kind of the step.

### get_name
`StringName` **get_name**() const

Returns the name of this step inside its group. Names are unique within a group; `get_step()` finds a step by its name, and `timing_profile` stores the durations under it.

### get_node
`Node` **get_node**() const

Returns the root of the scene built by a scene step (see `add_scene()`) once the step finished, or `null` before, after a failure, for other steps, or when the root was freed.

### get_ratio
`float` **get_ratio**() const

Returns the progress from `0.0` to `1.0`. For a group it is weighted by `weight_mode`; for a resource, manifest or preloads step it includes the load steps inside files that are still loading. It is `1.0` exactly when the request is finished, and it never goes back while the request runs: once `changed` reported a value, later steps or totals do not lower it. Changing `weight_mode` or a `weight` starts over from the new value. Canceled steps count as complete for their group. A request without units returns `0.0` until it is finished.

### get_resource
`Resource` **get_resource**(path: `String`) const

Returns the loaded resource of `path` from this request or one of its steps, or `null` if it is not loaded (yet). Dependencies are loaded but not returned.

### get_resources
`Dictionary` **get_resources**() const

Returns all loaded resources of this request and its steps as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) from path to [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html). Files that failed and dependencies are left out.

### get_state
`State` **get_state**() const

Returns the state of this request.

### get_step
`LoadRequest` **get_step**(name: `StringName`) const

Returns the step named `name`, or `null`.

### get_steps
`LoadRequest[]` **get_steps**() const

Returns the steps of this group in the order they were added.

### get_total_count
`int` **get_total_count**() const

Returns the total units: the files of a resource (with its dependencies), manifest or preloads step once its files are collected, the units of a custom step, the sum over the steps of a group (steps that left the group included). The files of a step are collected after `start()`, off the main thread where threads exist, so the total of a file step is `0` until the next flush.

### is_finished
`bool` **is_finished**() const

Returns `true` if `get_state()` is `STATE_FINISHED`.

### is_running
`bool` **is_running**() const

Returns `true` if `get_state()` is `STATE_RUNNING`.

### set_completed_count
`void` **set_completed_count**(count: `int`)

Sets the completed units of a custom step (see `add_custom()`), clamped to `get_total_count()`. Main thread only; fails on steps that are not custom.

### set_total_count
`void` **set_total_count**(count: `int`)

Sets the total units of a custom step, for example once the server told how many parts follow. Main thread only; fails on steps that are not custom.

### start
`void` **start**()

Starts this request and its steps: `get_state()` is `STATE_RUNNING` when it returns. Does nothing while it runs. A finished group runs again for the steps added since, and emits `started` again (background streaming, see `keep_finished_steps`): its `get_ratio()` starts over from `0.0`, while `get_completed_count()` and `get_total_count()` keep the steps that left in earlier runs. A finished file or custom step does not run again. `finished` follows with the next flush, also when there is nothing to load.

## Example
**GDScript**

```gdscript
var request := LoadRequest.new()
request.add_manifest(preload("res://boot.manifest.tres"), &"assets").status_text = "Loading assets"
request.add_resource("res://menus/main_menu.tscn", "", &"menu")
var server := request.add_custom(&"server")
server.status_text = "Asking the server"
request.changed.connect(func(): $Bar.value = request.get_ratio() * 100.0)
request.start()
# Later, when the server answered:
server.complete_unit()
await request.finished
var menu: PackedScene = request.get_resource("res://menus/main_menu.tscn")
```

**C#**

```csharp
var request = new LoadRequest();
request.AddManifest(manifest: GD.Load<FilesManifest>(path: "res://boot.manifest.tres"), name: "assets").StatusText = "Loading assets";
request.AddResource(path: "res://menus/main_menu.tscn", typeHint: "", name: "menu");
LoadRequest server = request.AddCustom(name: "server");
server.StatusText = "Asking the server";
request.Changed += () => GetNode<ProgressBar>(path: "Bar").Value = request.GetRatio() * 100.0;
request.Finished += () => GD.Print("Loaded: ", request.GetResources().Count);
request.Start();
// Later, when the server answered:
server.CompleteUnit();
```

## Guides

- [Dialogue and cutscenes](Dialogue-And-Cutscenes)
- [Load Requests](Load-Requests)
- [Scene Transitions](Scene-Transitions)
- [Startup preloads](Startup-Preloads)

## Planned Changes

### Version 0.4.0

Features: [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `int` | [frame_budget_msec](#frame_budget_msec) = `0` |

#### Enumerations

##### enum Kind

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `KIND_DATA_READ` | 7 | A data file that is loaded into a target. |
| 0.4.0 | `KIND_DATA_WRITE` | 8 | Values that are saved into a data file. |

#### Property Descriptions

##### frame_budget_msec
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)

`int` **frame_budget_msec** = `0`

Milliseconds per frame this request may use to build objects. 0 uses the project setting `application/run/load_request_frame_budget_msec` (8 ms). It can change while the request runs and counts from the next frame. When several requests build in the same frame, they share the largest of their budgets. On a group it counts for all steps that have 0. On invalid input: a negative number is an error and changes nothing.

#### Feature #919

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)

- **Does:** runs one load or save in the background, shows its progress, cancels it.
- **Does not:** read or write a format (the serializers and deserializers do) or show a bar ([LoadRequestObserver](Class-LoadRequestObserver) does).

Members: [frame_budget_msec](#frame_budget_msec), `KIND_DATA_READ` and `KIND_DATA_WRITE` (in [enum Kind](#enum-kind)).

| Change | Before | After |
|---|---|---|
| `KIND_MAX` | 7 | 9 |

The values 0 to 6 stay.

**`get_result()`**: the [DataResult](Class-DataResult) of a data request, with error, text and line. `null` while it runs, after `cancel()` and for other kinds.

These calls keep their names and return such a request, already running:

| Formats | Load | Save |
|---|---|---|
| JSON, CSV, INI, XML, YAML, TOML, binary, Parquet | `request_deserialize_from_file_into()` | `request_serialize_to_file()` |
| SQLite | `request_deserialize_table_into()` | `request_serialize_to_table()` |

##### What holds for every format
| Topic | Load | Save |
|---|---|---|
| Progress | `get_ratio()`: bytes used, below 1.0 until `finished` | records written |
| `get_completed_count()` | records built | records written |
| `get_total_count()` | 0 until the file is read | all records |
| In a group | counts as one unit, like one file | the same |
| When | the target is filled in the last step, then `finished` comes | values are copied inside the call, later changes are not in the file |
| `cancel()` | the target stays as it was | the old file stays, `<path>.tmp` is deleted |
| Same file | reads the old file while a save runs | waits for the running save, then starts by itself |
| Scene change | goes on, also without a variable that holds it | goes on |
| Game quits | stops | the engine waits until the file is written |

YAML, TOML, INI and XML files are read in one piece. Their progress moves only while objects are built, and on the web the frame may stop for a moment. JSON, CSV and binary files load in small steps there.

`build_on_worker` of the options works in every format: objects are built on the worker, except nodes and classes with an own converter.

##### On invalid input
| Case | What happens |
|---|---|
| File missing, no permission, broken text | `failed(error)`, `get_result()` has the text and the line, the target stays as it was |
| A value does not fit the target | the same, with the name of the variable |
| Target is no list, dictionary or object | `failed(ERR_INVALID_PARAMETER)` |
| Target object or node was freed | `failed(ERR_DOES_NOT_EXIST)` |
| Save to `res://` in an exported game, disk full | `failed(error)`, the old file stays |
| Direct save, such as `serialize_to_file()`, while a request writes the same file | the direct call returns `ERR_BUSY`, the request goes on |
| Other calls on a SQLite database during a request | `ERR_BUSY` until it is done or rolled back |
| `cancel()` after the end | nothing |

`finished` and `failed` never come inside the call itself, so there is time to connect them. If nothing is connected to `failed`, the error is printed in the console. `cancel()` sends neither of them.

**GDScript**
```gdscript
var items: Array[Item] = []
var request := JSONDeserializer.request_deserialize_from_file_into("user://items.json", items)
request.frame_budget_msec = 14  # behind a loading screen
request.changed.connect(func(): $Bar.value = request.get_ratio())
request.finished.connect(func(): print(items.size()))
request.failed.connect(func(_error): print(request.get_result().get_error_message()))
```

**C#**
```csharp
var items = new Godot.Collections.Array<Item>();
LoadRequest request = JsonDeserializer.RequestDeserializeFromFileInto(path: "user://items.json", target: items);
request.FrameBudgetMsec = 14;  // behind a loading screen
request.Changed += () => GetNode<ProgressBar>(path: "Bar").Value = request.GetRatio();
request.Finished += () => GD.Print(items.Count);
request.Failed += error => GD.Print(request.GetResult().GetErrorMessage());
```

##### Decisions
- **How does one load get more time?** A property of the request, so every format has it without a new option. (decided by the agent, 2026-12-19)
- **Is there a limit for the pause at the start of a save?** Not yet: the baseline is measured first (REQ-24 of [#866](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/866)). (decided by the agent, 2026-12-19)
- **May a third save replace the second?** No, all run in order. A game that saves faster than the disk writes gets a warning at 8 waiting saves. (decided by the agent, 2026-12-19)
