# LoadRequestObserver

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#490](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/490) [!511](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/511)

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Guide: [Load Requests](Load-Requests).

Shows a [LoadRequest](Class-LoadRequest) on a stock node: a bar, a label, a path follower, a line or the visibility of a popup.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [updated(progress: LoadRequest)](#updatedprogress-loadrequest)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Source](#enum-source)<br>
&emsp;4.2\. [enum Display](#enum-display)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [display](#display)<br>
&emsp;5.2\. [preview_ratio](#preview_ratio)<br>
&emsp;5.3\. [preview_status_text](#preview_status_text)<br>
&emsp;5.4\. [progress](#progress)<br>
&emsp;5.5\. [smoothing](#smoothing)<br>
&emsp;5.6\. [source](#source)<br>
&emsp;5.7\. [step](#step)<br>
&emsp;5.8\. [target](#target)<br>
&emsp;5.9\. [text_format](#text_format)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A `LoadRequestObserver` pushes the progress of a [LoadRequest](Class-LoadRequest) into its `target` node, so a loading screen, a status popup or a corner indicator needs no glue code. Add it as a child of the node that shows the progress (an empty `target` is the parent) and set `progress` from code.

The observer is event-driven: it connects to `LoadRequest.changed` and `LoadRequest.started` and writes to the target only then. It does not process per frame; only while `smoothing` moves the shown ratio towards a new value, it processes until the value is reached.

What it writes depends on `display`. With `DISPLAY_AUTO` it is chosen by the type of the target:

| Target | What the observer sets |
|---|---|
| `Range` (`ProgressBar`, `TextureProgressBar`, sliders) | `value` from the ratio, between `min_value` and `max_value`; `ProgressBar.indeterminate` while the request or its current step is `indeterminate` (set on every update, so it overrides a value set from code) |
| `PathFollow2D`, `PathFollow3D` | `progress_ratio` (a ship on a route) |
| `Line2D` | the first part of its points by length (the route filling up behind the ship); the full points come back when the target or `display` changes or the observer leaves the tree; points set from code while the line is cut are the new full points |
| a node with a `text` property (`Label`, `RichTextLabel`, `Button`, `Label3D`) | `text_format` |
| any other node | `visible` while the request runs (a spinner, a popup) |

One bar over all steps is one observer on the whole request; one bar per step is one observer per step (`step`). A bar in a 3D world or in XR is a `ProgressBar` in a `SubViewport`, or a custom drawing connected to `updated` (for example a bar of the [ProgressBarServer](Class-ProgressBarServer)).

In the editor the observer shows `preview_ratio` and `preview_status_text` on its target, so a loading screen looks filled while it is designed. The preview is never saved: the target gets its own value back before the scene is saved and when the observer is removed, and a value typed over the preview is kept. A `Line2D` target is not cut and `visible` is not changed in the editor.

**Note:** On the Web (one thread) the request moves per file, so the bar does too; `smoothing` evens it out.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `Display` | [display](#display) | `0` |
| 0.3.0 | `float` | [preview_ratio](#preview_ratio) | `0.6` |
| 0.3.0 | `String` | [preview_status_text](#preview_status_text) | `"Loading"` |
| 0.3.0 | [LoadRequest](Class-LoadRequest) | [progress](#progress) | `null` |
| 0.3.0 | `float` | [smoothing](#smoothing) | `0.0` |
| 0.3.0 | `Source` | [source](#source) | `0` |
| 0.3.0 | `StringName` | [step](#step) | `&""` |
| 0.3.0 | `NodePath` | [target](#target) | `NodePath("")` |
| 0.3.0 | `String` | [text_format](#text_format) | `"{completed} / {total}"` |

## Signals

### updated(progress: LoadRequest)

Emitted after the observer updated its target for a change of the request, and when `progress` or `step` is set. `progress` is the shown request: the step `step`, or `progress` itself (`null` while that step does not exist). Connect to it for a custom drawing.

## Enumerations

### enum Source

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `SOURCE_PROPERTY` | 0 | The request is set in `progress` from code. |
| 0.3.0 | `SOURCE_RUNNING_TRANSITION` | 1 | The live request of the running [TransitionScreen](Class-TransitionScreen) (see `TransitionScreen.get_load_progress()`), or of the `TransitionScreen` the observer belongs to. It is taken once when the observer enters the tree and stays the same for the whole transition, so the template bars of a loading screen need no code. |
| 0.3.0 | `SOURCE_MAX` | 2 | Represents the size of the `Source` enum. |

### enum Display

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `DISPLAY_AUTO` | 0 | Chooses by the type of the `target`: the ratio for a `Range`, `PathFollow2D`, `PathFollow3D` or `Line2D`, the text for a node with a `text` property, otherwise the visibility. |
| 0.3.0 | `DISPLAY_RATIO` | 1 | Shows the ratio on a `Range`, `PathFollow2D`, `PathFollow3D` or `Line2D`. |
| 0.3.0 | `DISPLAY_TEXT` | 2 | Writes `text_format` to the `text` property of the target. |
| 0.3.0 | `DISPLAY_VISIBLE_WHILE_RUNNING` | 3 | Makes the target visible while the request runs and hides it when the request is idle, finished, failed or canceled. A long-lived request shows it again on `LoadRequest.started`. Not applied in the editor. |
| 0.3.0 | `DISPLAY_MAX` | 4 | Represents the size of the `Display` enum. |

## Property Descriptions

### display
`Display` **display** = `0`
- `void set_display(value: Display)`
- `Display get_display()`

What the observer writes to the `target`. `DISPLAY_AUTO` chooses by the type of the target. A display the target cannot show is a configuration warning in the scene tree.

### preview_ratio
`float` **preview_ratio** = `0.6`
- `void set_preview_ratio(value: float)`
- `float get_preview_ratio()`

The ratio the target shows in the editor, from `0.0` to `1.0`. In the text, `{completed}` and `{total}` show it out of 10. Not used when the project runs.

### preview_status_text
`String` **preview_status_text** = `"Loading"`
- `void set_preview_status_text(value: String)`
- `String get_preview_status_text()`

The `{status}` the target shows in the editor. Not used when the project runs.

### progress
[LoadRequest](Class-LoadRequest) **progress**
- `void set_progress(value: LoadRequest)`
- `LoadRequest get_progress()`

The request to show. Set it from code; with `SOURCE_RUNNING_TRANSITION` the observer sets it itself and replaces a request set from code (`null` without a running screen). Switching `source` back to `SOURCE_PROPERTY` drops the request of the screen. Setting another request disconnects from the previous one, shows the new one at once (without `smoothing`) and emits `updated`. Without a request the target shows an idle request: an empty bar, an empty text, a hidden node.

### smoothing
`float` **smoothing** = `0.0`
- `void set_smoothing(value: float)`
- `float get_smoothing()`

Seconds the shown ratio takes to move to a new, higher ratio, so a bar that jumps per file glides instead. `0.0` shows each ratio at once. A lower ratio (a request that starts again) is shown at once. Applies to bars, path followers and lines; texts always show the exact counts.

### source
`Source` **source** = `0`
- `void set_source(value: Source)`
- `Source get_source()`

Where `progress` comes from.

### step
`StringName` **step** = `&""`
- `void set_step(value: StringName)`
- `StringName get_step()`

The name of a step of `progress` to show instead of the whole request (see `LoadRequest.get_step()`). Empty shows the whole request. A step that does not exist yet shows as idle until it is added.

### target
`NodePath` **target** = `NodePath("")`
- `void set_target(value: NodePath)`
- `NodePath get_target()`

The node that shows the request. Empty is the parent of the observer.

### text_format
`String` **text_format** = `"{completed} / {total}"`
- `void set_text_format(value: String)`
- `String get_text_format()`

The text of a target with a `text` property. The placeholders are filled by [TextInsertionServer](Class-TextInsertionServer)`.insert()`, so modifiers such as `{completed:number}` work:

- `{completed}` and `{total}`: the completed and total units (`LoadRequest.get_completed_count()`, `get_total_count()`).
- `{percent}`: the ratio in percent, rounded down, so `100` only when the request is finished.
- `{status}`: `LoadRequest.get_current_status_text()`.

While the total is `0`, a format with `{completed}`, `{total}` or `{percent}` gives an empty text (no "0 / 0"). A format with only `{status}` is shown anyway, for example on a queue popup.

## Example

```gdscript
var request := LoadRequest.new()
request.add_manifest(preload("res://boot.manifest.tres"), &"assets").status_text = "Loading assets"
request.add_scene("res://menus/main_menu.tscn", null, &"menu")
$ProgressBar/LoadRequestObserver.progress = request
$Status/LoadRequestObserver.progress = request # text_format = "{status} {percent} %"
request.start()
```

```csharp
var request = new LoadRequest();
request.AddManifest(GD.Load<FilesManifest>("res://boot.manifest.tres"), "assets").StatusText = "Loading assets";
request.AddScene("res://menus/main_menu.tscn", null, "menu");
GetNode<LoadRequestObserver>("ProgressBar/LoadRequestObserver").Progress = request;
GetNode<LoadRequestObserver>("Status/LoadRequestObserver").Progress = request; // TextFormat = "{status} {percent} %"
request.Start();
```

```cpp
// GDExtension (godot-cpp)
Ref<LoadRequest> request;
request.instantiate();
request->add_manifest(ResourceLoader::get_singleton()->load("res://boot.manifest.tres"), "assets")->set_status_text("Loading assets");
request->add_scene("res://menus/main_menu.tscn", nullptr, "menu");
LoadRequestObserver *bar_observer = memnew(LoadRequestObserver);
get_node<ProgressBar>("ProgressBar")->add_child(bar_observer);
bar_observer->set_progress(request);
request->start();
```

## Guides

- [Load Requests](Load-Requests)
- [Scene Transitions](Scene-Transitions)
