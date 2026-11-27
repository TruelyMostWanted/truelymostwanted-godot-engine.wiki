# Tile Map Path Graph Debug

See what a [TileMapPathGraph](Class-TileMapPathGraph) sees: blocked cells in red and expensive cells shaded in yellow, in the TileMap editor while you paint and in the running game. Both overlays read the built graph itself, so they show exactly what the pathfinder uses: custom data, `empty_cells_blocked` and your `_is_cell_blocked()` / `_get_cell_cost()` overrides. The editor also previews the path between two cells with the same query the game uses. Setting up the graph itself is covered in [Tile Map Pathfinding](Tile-Map-Pathfinding).

To follow along, open the folder `tile-map-path-graph-debug/` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/tile-map-path-graph-debug): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order.

<!-- toc -->
**Contents**

1\. [In the TileMap editor](#in-the-tilemap-editor)<br>
2\. [Runtime overlay in 4 steps](#runtime-overlay-in-4-steps)<br>
3\. [Large maps: draw only the visible cells](#large-maps-draw-only-the-visible-cells)<br>
4\. [Colors and shading](#colors-and-shading)<br>
5\. [Further](#further)<br>
&emsp;5.1\. [Reference](#reference)<br>
&emsp;5.2\. [Platforms](#platforms)<br>
&emsp;5.3\. [Limitations](#limitations)
<!-- /toc -->

## In the TileMap editor

1. Select a `TileMapLayer` node. The TileMap editor opens at the bottom.
2. Press the path graph toggle (navigation agent icon) in the toolbar, next to the grid toggle.
3. Optional: pick or drag a `TileMapPathGraphOptions` resource into the field next to the toggle. Empty uses the default options (all painted cells walkable, empty cells blocked, cost 1). Use the same `.tres` as your game to see the game's graph.
4. **Alt+click** a cell to set the start, **Alt+click** another cell to set the end: the path from `get_point_path()` is drawn as a line. A third Alt+click starts a new path.

Only the cells on screen are drawn. The graph is rebuilt after each paint stroke, undo or redo, after a TileSet change and when the options resource changes, not on mouse moves. The path uses the debug path color and width of the project settings (`debug/shapes/paths/geometry_color`, `debug/shapes/paths/geometry_width`).

![TileMap editor with the path graph overlay: blocked cells red, expensive cells shaded, an Alt+click path in green](images/Tile-Map-Path-Graph-Debug/tilemap-path-graph-overlay.png)

## Runtime overlay in 4 steps

1. Add a `Node2D` as a child of the `TileMapLayer`, so it shares the layer's transform.
2. Build the graph (or use the one your game already has).
3. In `_draw()`, call `graph.draw_debug(get_canvas_item())`.
4. Connect `updated` to `queue_redraw` so the overlay follows `update_cells()` and `update_all()`.

`path_graph_options.tres` is a `TileMapPathGraphOptions` resource you save in your project (or build the options in code, see [Tile Map Pathfinding](Tile-Map-Pathfinding)). `draw_debug()` works in every build. Guard it yourself, for example with `OS.is_debug_build()` or a debug menu toggle.

**GDScript**
```gdscript
extends Node2D

var graph: TileMapPathGraph

func _ready() -> void:
	if not OS.is_debug_build():
		return
	graph = TileMapPathGraph.create(get_parent(), load("res://path_graph_options.tres"))
	graph.updated.connect(queue_redraw)
	queue_redraw()

func _draw() -> void:
	if graph:
		graph.draw_debug(get_canvas_item())
```

**C#**
```csharp
using Godot;

public partial class PathGraphDebug : Node2D
{
    private TileMapPathGraph _graph;

    public override void _Ready()
    {
        if (!OS.IsDebugBuild())
        {
            return;
        }
        _graph = TileMapPathGraph.Create(GetParent<TileMapLayer>(), GD.Load<TileMapPathGraphOptions>("res://path_graph_options.tres"));
        _graph.Updated += QueueRedraw;
        QueueRedraw();
    }

    public override void _Draw()
    {
        _graph?.DrawDebug(GetCanvasItem());
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/node2d.hpp>
#include <godot_cpp/classes/os.hpp>
#include <godot_cpp/classes/tile_map_layer.hpp>
#include <godot_cpp/classes/tile_map_path_graph.hpp>

using namespace godot;

class PathGraphDebug : public Node2D {
	GDCLASS(PathGraphDebug, Node2D);

	Ref<TileMapPathGraph> graph;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		if (!OS::get_singleton()->is_debug_build()) {
			return;
		}
		graph = TileMapPathGraph::create(Object::cast_to<TileMapLayer>(get_parent()));
		graph->connect("updated", callable_mp(static_cast<CanvasItem *>(this), &CanvasItem::queue_redraw));
		queue_redraw();
	}

	void _draw() override {
		if (graph.is_valid()) {
			graph->draw_debug(get_canvas_item());
		}
	}
};
```

Without a node: create a canvas item with `RenderingServer.canvas_item_create()`, parent it to `layer.get_canvas_item()`, and call `RenderingServer.canvas_item_clear()` before each `draw_debug()`.

## Large maps: draw only the visible cells

A full 400×400 map is 160,000 cells. Drawing it once after `updated` works, but the second argument of `draw_debug()` limits drawing to a cell rect. Pass the cells on screen and redraw when the camera moves:

**GDScript**
```gdscript
var _shown := Rect2i()

func _process(_delta: float) -> void:
	var cells := _visible_cells()
	if cells != _shown:
		_shown = cells
		queue_redraw()

func _draw() -> void:
	if graph:
		graph.draw_debug(get_canvas_item(), _shown)

func _visible_cells() -> Rect2i:
	var layer := get_parent() as TileMapLayer
	var to_local := get_global_transform_with_canvas().affine_inverse()
	var screen := get_viewport_rect()
	var rect := Rect2i(layer.local_to_map(to_local * screen.position), Vector2i())
	rect = rect.expand(layer.local_to_map(to_local * screen.end))
	rect = rect.expand(layer.local_to_map(to_local * Vector2(screen.end.x, screen.position.y)))
	rect = rect.expand(layer.local_to_map(to_local * Vector2(screen.position.x, screen.end.y)))
	return rect.grow(1)
```

**C#**
```csharp
private Rect2I _shown;

public override void _Process(double delta)
{
    Rect2I cells = VisibleCells();
    if (cells != _shown)
    {
        _shown = cells;
        QueueRedraw();
    }
}

public override void _Draw()
{
    _graph?.DrawDebug(GetCanvasItem(), _shown);
}

private Rect2I VisibleCells()
{
    var layer = GetParent<TileMapLayer>();
    Transform2D toLocal = GetGlobalTransformWithCanvas().AffineInverse();
    Rect2 screen = GetViewportRect();
    var rect = new Rect2I(layer.LocalToMap(toLocal * screen.Position), Vector2I.Zero);
    rect = rect.Expand(layer.LocalToMap(toLocal * screen.End));
    rect = rect.Expand(layer.LocalToMap(toLocal * new Vector2(screen.End.X, screen.Position.Y)));
    rect = rect.Expand(layer.LocalToMap(toLocal * new Vector2(screen.Position.X, screen.End.Y)));
    return rect.Grow(1);
}
```

**C++ (GDExtension)**
```cpp
void PathGraphDebug::_draw() {
	if (graph.is_valid()) {
		graph->draw_debug(get_canvas_item(), shown); // shown: Rect2i computed like in the GDScript example.
	}
}
```

All cells go into one `RenderingServer.canvas_item_add_triangle_array()` call, so the cost is one draw command per call, not one per cell.

## Colors and shading

| Cell | Drawn as |
|---|---|
| Blocked (also empty cells when `empty_cells_blocked` is on) | `blocked_color`, default `Color(1, 0.2, 0.1, 0.5)` |
| Walkable, cheapest of the drawn cells | not drawn |
| Walkable, more expensive | `cost_color` (default `Color(1, 0.8, 0, 0.5)`), alpha scaled up to its full value for the most expensive drawn cell |
| All drawn walkable cells cost the same | not drawn |

```gdscript
graph.draw_debug(get_canvas_item(), Rect2i(), Color(0.8, 0, 0.8, 0.6), Color(0, 0.6, 1, 0.6))
```

The shading is relative to the drawn cells, so a mud cell looks the same whether its cost is 5 or 50 when it is the most expensive one on screen. Read exact values with `get_cell_cost()`.

## Further

### Reference

| Member | Description |
|---|---|
| `draw_debug(canvas_item, cells = Rect2i(), blocked_color = …, cost_color = …)` | Draws blocked cells and cost shading of `cells` (empty = whole region) into a canvas item, in local coordinates of the layer. Does not clear the canvas item. |
| `updated` (signal) | Emitted after `update_all()` and `update_cells()`: redraw the overlay. |
| `is_cell_blocked(cell)`, `get_cell_cost(cell)` | The values the overlay draws. |
| TileMap editor: path graph toggle | Overlay of the selected layer, options picker, Alt+click path preview. |

Class reference: [TileMapPathGraph](Class-TileMapPathGraph). Build the graph first: [Tile Map Pathfinding](Tile-Map-Pathfinding).

### Platforms

| Platform | Editor overlay | Runtime `draw_debug()` |
|---|---|---|
| Windows, Linux, macOS | yes | yes |
| Android, iOS | Android editor only | yes |
| Web | no editor | yes (single-threaded, no files, Compatibility renderer) |

### Limitations

- No editing in the overlay: paint custom data in the TileSet editor.
- The runtime overlay draws no path: draw `get_point_path()` with a `Line2D` or `draw_polyline()`.
- The editor overlay is rebuilt after a paint stroke, not during it.
- The editor overlay keeps its options resource for the session only; it is not saved in the scene.

Issue: #283
