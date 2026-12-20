# ViewportServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#251](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/251)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A registry of every [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) and [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) in the scene tree.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [viewport_added(viewport: `Viewport`)](#viewport_addedviewport-viewport)<br>
&emsp;3.2\. [viewport_removed(viewport: `Viewport`)](#viewport_removedviewport-viewport)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_viewport_by_rid](#get_viewport_by_rid)<br>
&emsp;4.2\. [get_viewport_count](#get_viewport_count)<br>
&emsp;4.3\. [get_viewports](#get_viewports)<br>
&emsp;4.4\. [get_window_by_id](#get_window_by_id)<br>
&emsp;4.5\. [get_windows](#get_windows)<br>
&emsp;4.6\. [has_viewport](#has_viewport)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

Knows every [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) (including [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html)s and [Window](https://docs.godotengine.org/en/stable/classes/class_window.html)s) that is inside the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html), so settings and tools don't have to search the tree for them. It also finds the node behind a viewport [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html) or a window ID.

The graphics settings servers use it for `SettingsServer.VIEWPORT_TARGET_ALL_VIEWPORTS`, for example [`RenderQualitySettingsServer.viewport_target`](Class-RenderQualitySettingsServer#viewport_target).


The registry follows `SceneTree.node_added` and `SceneTree.node_removed`. It starts at the first frame, or earlier at the first call of one of its methods, and then lists every viewport that is already in the tree. `viewport_added` is only emitted for viewports that enter the tree after that, so call `get_viewports()` for the ones that are there already.

**Note:** Viewports that are not inside the tree are not listed. In the editor, the registry also lists the editor's own viewports.

**Note:** Use this server from the main thread only, like the scene tree.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Viewport` | [get_viewport_by_rid](#get_viewport_by_rid)(rid: `RID`) |
| 0.1.0 | `int` | [get_viewport_count](#get_viewport_count)() |
| 0.1.0 | `Viewport[]` | [get_viewports](#get_viewports)() |
| 0.1.0 | `Window` | [get_window_by_id](#get_window_by_id)(window_id: `int`) |
| 0.1.0 | `Window[]` | [get_windows](#get_windows)() |
| 0.1.0 | `bool` | [has_viewport](#has_viewport)(viewport: `Viewport`) |

## Signals

### viewport_added(viewport: `Viewport`)

Emitted when `viewport` (a [SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html), a [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) or another [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html)) has entered the tree and was registered.

### viewport_removed(viewport: `Viewport`)

Emitted when `viewport` is about to leave the tree and was unregistered. It is still valid during the signal.

## Method Descriptions

### get_viewport_by_rid
`Viewport` **get_viewport_by_rid**(rid: `RID`)

Returns the registered viewport whose `Viewport.get_viewport_rid()` is `rid`, or `null` if no viewport in the tree has this [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html).

### get_viewport_count
`int` **get_viewport_count**()

Returns the number of viewports in the tree, windows included.

### get_viewports
`Viewport[]` **get_viewports**()

Returns every viewport in the tree, windows included, in the order they entered the tree. The root window comes first.

### get_window_by_id
`Window` **get_window_by_id**(window_id: `int`)

Returns the window whose `Window.get_window_id()` is `window_id`, or `null` if no window in the tree has this ID. `0` (`DisplayServer.MAIN_WINDOW_ID`) is the root window. Embedded windows have no window ID of their own and are never returned.

### get_windows
`Window[]` **get_windows**()

Returns every [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) in the tree, in the order they entered the tree. The root window comes first.

### has_viewport
`bool` **has_viewport**(viewport: `Viewport`)

Returns `true` if `viewport` is registered, that is, inside the tree.

## Example
**GDScript**
```gdscript
func _ready():
    for window in ViewportServer.get_windows():
        print(window.title, " has window ID ", window.get_window_id())
    ViewportServer.viewport_added.connect(_on_viewport_added)

func _on_viewport_added(viewport):
    viewport.msaa_3d = Viewport.MSAA_4X
```

**C#**
```csharp
public override void _Ready()
{
    foreach (Window window in ViewportServer.GetWindows())
    {
        GD.Print(window.Title, " has window ID ", window.GetWindowId());
    }
    ViewportServer.ViewportAdded += OnViewportAdded;
}

private void OnViewportAdded(Viewport viewport)
{
    viewport.Msaa3D = Viewport.Msaa.Msaa4X;
}
```

## Guides
- [Guide: Viewport registry](Viewport-Registry)
