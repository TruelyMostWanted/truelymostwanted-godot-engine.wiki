# Viewport registry

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#251](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/251) [!269](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/269) [!271](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/271) [!307](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/307)

Find every `Viewport` and `Window` of the running game without searching the scene tree. `ViewportServer` keeps a list of all viewports in the tree, finds the node behind a viewport `RID` or a window ID, and reports viewports that come and go.

To follow along, open the folder `viewport-registry/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/viewport-registry): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Listing viewports and windows](#listing-viewports-and-windows)<br>
3\. [From an RID or a window ID back to the node](#from-an-rid-or-a-window-id-back-to-the-node)<br>
4\. [Reacting to new viewports](#reacting-to-new-viewports)<br>
5\. [Graphics settings for every viewport](#graphics-settings-for-every-viewport)<br>
6\. [Further](#further)
<!-- /toc -->

## How it works

Godot gives you `DisplayServer.get_window_list()` (window IDs only) and `Viewport.get_viewport_rid()` (an `RID` per viewport), but no list of viewports and no way back from an ID or `RID` to the node. Settings that apply to "every viewport" (MSAA, scaling, debug draw) have to walk the tree or rely on a hand-maintained group.

`ViewportServer` follows `SceneTree.node_added` and `SceneTree.node_removed` and keeps the list for you. Nothing has to be added to a group, and `Viewport` and `Window` are unchanged.

- `get_viewports()`: every viewport in the tree (`SubViewport`s and `Window`s), the root window first.
- `get_windows()`: every `Window` in the tree, the root window first.
- `get_viewport_count()`: the number of viewports in the tree.
- `has_viewport(viewport)`: whether `viewport` is in the tree.
- `get_viewport_by_rid(rid)`: the viewport with this `RID`, or `null`.
- `get_window_by_id(window_id)`: the window with this window ID, or `null`.

## Listing viewports and windows

**GDScript**
```gdscript
func set_msaa_everywhere(msaa: Viewport.MSAA) -> void:
	for viewport in ViewportServer.get_viewports():
		viewport.msaa_3d = msaa

func print_windows() -> void:
	for window in ViewportServer.get_windows():
		print(window.title, ": ", window.size)
```

**C#**
```csharp
public static void SetMsaaEverywhere(Viewport.Msaa msaa)
{
    foreach (Viewport viewport in ViewportServer.GetViewports())
    {
        viewport.Msaa3D = msaa;
    }
}

public static void PrintWindows()
{
    foreach (Window window in ViewportServer.GetWindows())
    {
        GD.Print(window.Title, ": ", window.Size);
    }
}
```

**C++ (GDExtension)**
```cpp
void set_msaa_everywhere(Viewport::MSAA p_msaa) {
    TypedArray<Viewport> viewports = ViewportServer::get_singleton()->get_viewports();
    for (int i = 0; i < viewports.size(); i++) {
        Object::cast_to<Viewport>(viewports[i])->set_msaa_3d(p_msaa);
    }
}
```

![Editor Output panel: 1 viewport at start, 3 in the tree after adding MiniMap and InventoryWindow, RID lookup, MiniMap removed, 2 viewports left](images/Viewport-Registry/output-viewports.png)

## From an RID or a window ID back to the node

A tool that only has an `RID` (for example from `RenderingServer` or a profiler) or a window ID (from `DisplayServer`) gets the node back. A stale `RID` or ID returns `null` without an error.

**GDScript**
```gdscript
var viewport := ViewportServer.get_viewport_by_rid(rid)
if viewport:
	print(viewport.get_path())

for window_id in DisplayServer.get_window_list():
	var window := ViewportServer.get_window_by_id(window_id)
	if window:
		print(window_id, " -> ", window.title)
```

**C#**
```csharp
Viewport viewport = ViewportServer.GetViewportByRid(rid);
if (viewport != null)
{
    GD.Print(viewport.GetPath());
}

foreach (int windowId in DisplayServer.GetWindowList())
{
    Window window = ViewportServer.GetWindowById(windowId);
    if (window != null)
    {
        GD.Print(windowId, " -> ", window.Title);
    }
}
```

**C++ (GDExtension)**
```cpp
Viewport *viewport = ViewportServer::get_singleton()->get_viewport_by_rid(rid);
if (viewport) {
    UtilityFunctions::print(viewport->get_path());
}
Window *main_window = ViewportServer::get_singleton()->get_window_by_id(DisplayServer::MAIN_WINDOW_ID);
```

Embedded windows (shown inside their parent window) have no window ID of their own: `get_window_by_id()` never returns them, but `get_windows()` lists them.

## Reacting to new viewports

`viewport_added` and `viewport_removed` report every viewport that enters or leaves the tree, also inside an added subtree. A `Window` is a `Viewport`, so windows emit them too. During `viewport_removed` the viewport is still valid.

**GDScript**
```gdscript
func _ready() -> void:
	ViewportServer.viewport_added.connect(_on_viewport_added)
	# The viewports that are there already.
	for viewport in ViewportServer.get_viewports():
		_on_viewport_added(viewport)

func _on_viewport_added(viewport: Viewport) -> void:
	viewport.msaa_3d = Viewport.MSAA_4X
```

**C#**
```csharp
public override void _Ready()
{
    ViewportServer.ViewportAdded += OnViewportAdded;
    // The viewports that are there already.
    foreach (Viewport viewport in ViewportServer.GetViewports())
    {
        OnViewportAdded(viewport);
    }
}

private void OnViewportAdded(Viewport viewport)
{
    viewport.Msaa3D = Viewport.Msaa.Msaa4X;
}
```

**C++ (GDExtension)**
```cpp
void MyGame::_ready() {
    ViewportServer::get_singleton()->connect("viewport_added", callable_mp(this, &MyGame::_on_viewport_added));
}

void MyGame::_on_viewport_added(Viewport *p_viewport) {
    p_viewport->set_msaa_3d(Viewport::MSAA_4X);
}
```

The registry starts following the tree at the first frame, or earlier at the first call of one of its methods, and then lists everything already in the tree. Viewports that entered the tree before that (for example in an autoload's `_ready()`) are listed by `get_viewports()` but get no `viewport_added`: handle the existing ones as shown above.

## Graphics settings for every viewport

`RenderQualitySettingsServer`, `ShadowSettingsServer` and `TextureSettingsServer` push their per-viewport values (MSAA, 3D scaling, shadow atlas, texture filters, ...) to the root viewport and to the viewports passed to `add_viewport()`. The property `viewport_target` decides which other viewports get them:

- `VIEWPORT_TARGET_ROOT_ONLY`: nothing else.
- `VIEWPORT_TARGET_GROUP` (default): every viewport in the server's group (`get_viewport_group()`).
- `VIEWPORT_TARGET_ALL_VIEWPORTS`: every viewport in `ViewportServer`.

Viewports that enter the tree later get the values when they are targets. When you change the target, the viewports that are targets now get the current values at once; viewports that stop being targets keep what they have. The target is a choice of the game, not a player setting, and is not saved: set it in an autoload.

**GDScript**
```gdscript
func _ready() -> void:
	# Split screen: every SubViewport gets the player's anti-aliasing and texture settings.
	RenderQualitySettingsServer.viewport_target = SettingsServer.VIEWPORT_TARGET_ALL_VIEWPORTS
	TextureSettingsServer.viewport_target = SettingsServer.VIEWPORT_TARGET_ALL_VIEWPORTS
	# Shadows only for the root and the viewports in the group.
	ShadowSettingsServer.viewport_target = SettingsServer.VIEWPORT_TARGET_GROUP
```

**C#**
```csharp
public override void _Ready()
{
    // Split screen: every SubViewport gets the player's anti-aliasing and texture settings.
    RenderQualitySettingsServer.ViewportTarget = SettingsServer.ViewportTargetMode.AllViewports;
    TextureSettingsServer.ViewportTarget = SettingsServer.ViewportTargetMode.AllViewports;
    // Shadows only for the root and the viewports in the group.
    ShadowSettingsServer.ViewportTarget = SettingsServer.ViewportTargetMode.Group;
}
```

**C++ (GDExtension)**
```cpp
void MyGame::_ready() {
    RenderQualitySettingsServer::get_singleton()->set_viewport_target(SettingsServer::VIEWPORT_TARGET_ALL_VIEWPORTS);
    TextureSettingsServer::get_singleton()->set_viewport_target(SettingsServer::VIEWPORT_TARGET_ALL_VIEWPORTS);
    ShadowSettingsServer::get_singleton()->set_viewport_target(SettingsServer::VIEWPORT_TARGET_GROUP);
}
```

## Further

**Limits**

- Main thread only, like the scene tree.
- In the editor the registry also lists the editor's own viewports.
- All platforms, including the Web: pure scene-tree bookkeeping, no threads, no files.
- With the headless display server every native window reports window ID `0`; `get_window_by_id(0)` returns the root window.

Issue: #251

**Not covered**

- Viewports that are not inside the tree are not listed.
- No new `RenderingServer` getters: the registry returns the nodes, and their properties are the API.
- Excluding single viewports from "all viewports": use the group target for "only these viewports".

**References**

- Class: [ViewportServer](Class-ViewportServer)
- Graphics settings servers: [RenderQualitySettingsServer](Class-RenderQualitySettingsServer), [ShadowSettingsServer](Class-ShadowSettingsServer), [TextureSettingsServer](Class-TextureSettingsServer), enum `ViewportTargetMode` in [SettingsServer](Class-SettingsServer)
- Issue: [#251](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/251) (concept: [#242](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/242))
- Test project: [`viewport-registry`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/viewport-registry)

