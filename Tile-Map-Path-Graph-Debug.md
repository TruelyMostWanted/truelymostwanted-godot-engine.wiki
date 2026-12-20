# Tile Map Path Graph Debug

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#282](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/282) [#283](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/283) [!309](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/309) [!310](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/310) [!326](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/326)

See what a [TileMapPathGraph](Class-TileMapPathGraph) sees: blocked cells in red, walkable cells in green that shade towards yellow with their cost, exits as green arrows and red bars, in the TileMap editor while you paint and in the running game. Both overlays read the built graph itself, so they show exactly what the pathfinder uses: custom data, `empty_cells_blocked` and your `_is_cell_blocked()` / `_get_cell_cost()` overrides. The editor also previews the path between two cells with the same query the game uses. Setting up the graph itself is covered in [Tile Map Pathfinding](Tile-Map-Pathfinding).

To follow along, open the folder `tile-map-path-graph-debug/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/tile-map-path-graph-debug): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order.

<!-- toc -->
**Contents**

1\. [In the TileMap editor](#in-the-tilemap-editor)<br>
2\. [Neighbors: edit exits in the editor](#neighbors-edit-exits-in-the-editor)<br>
3\. [Runtime overlay in 4 steps](#runtime-overlay-in-4-steps)<br>
4\. [Large maps: draw only the visible cells](#large-maps-draw-only-the-visible-cells)<br>
5\. [Colors and shading](#colors-and-shading)<br>
6\. [Further](#further)<br>
&emsp;6.1\. [Reference](#reference)<br>
&emsp;6.2\. [Platforms](#platforms)<br>
&emsp;6.3\. [Limitations](#limitations)
<!-- /toc -->

## In the TileMap editor

1. Select a `TileMapLayer` node. The TileMap editor opens at the bottom.
2. Press the path graph toggle (navigation agent icon) in the toolbar, next to the grid toggle.
3. Optional: pick or drag a `TileMapPathGraphOptions` resource into the field next to the toggle. Empty uses the default options (all painted cells walkable, empty cells blocked, cost 1). Use the same `.tres` as your game to see the game's graph. Without picked options, the TileSet custom data layers named `blocked` (bool) and `cost` (float or int) are used when the TileSet has them. A TileSet with other layer names shows only the green fill until you pick options.
4. **Alt+click** a cell to set the start, **Alt+click** another cell to set the end: the path from `get_point_path()` is drawn as a line. A third Alt+click starts a new path.

**Per layer:** the `TileMapLayer` has two toggles in the Inspector, group **Debug**: `debug_show_path` shades the cells of the layer as a path graph, and `debug_show_neighbors` draws its exits (see below). Both work without the toolbar buttons, are saved with the scene and are only used in the editor. The options picked in the toolbar stay active for these toggles after the toolbar is switched off, because that state is editor-wide.

Only the cells on screen are drawn. The graph is rebuilt after each paint stroke, undo or redo, after a TileSet change and when the options resource changes, not on mouse moves. The path uses the debug path color and width of the project settings (`debug/shapes/paths/geometry_color`, `debug/shapes/paths/geometry_width`).

![Path graph overlay on a square map: blocked cells red, walkable cells green](images/Tile-Map-Path-Graph-Debug/tilemap-path-graph-overlay.png)

## Neighbors: edit exits in the editor

While the overlay is on, the **Neighbors** toggle (icon `OneWayTile`) appears in the toolbar next to it. It shows and edits the [neighbor masks](Tile-Map-Pathfinding#neighbor-masks-blocked-and-one-way-edges) of the graph: towards which neighbors each cell can be left.

1. Press the path graph toggle, then the **Neighbors** toggle.
2. Each cell on screen shows one arrow per exit: an open exit is a green arrow, a closed exit is a red bar across the edge. Blocked cells show no arrows and cannot be toggled. Arrows and bars follow the tile size times the zoom: a 16 px tile gets smaller arrows than a 64 px tile, and zooming out makes them thinner. Every shape has a 1 px black outline.
3. **Click** inside a cell near one of its edges to toggle the exit towards that neighbor. One closed side is a one-way edge.
4. **Shift+click** toggles both directions of that edge at once: the exit of this cell and the matching exit of the neighbor. Use it for walls.
5. **Alt+click** still sets the path preview, so you can check the result at once.

**Exit style:** the menu button next to the **Neighbors** toggle chooses how exits are drawn. The same menu is in the TileSet editor, next to the neighbors data layer, and both share one editor setting, `editors/tiles_editor/path_graph_exit_style`. All styles use the same colors: green is open, red is closed.

| Style | Look | Small tiles |
|---|---|---|
| Arrows (default) | Green arrow for an open exit, red bar across the edge for a closed one | Hidden below 12 px on screen (a 16 px tile at 50 % zoom); only the cell fills stay |
| Edges | The border towards each neighbor, green open, red closed, dark outline | Drawn at every size |
| Points | One dot per direction, green open, red closed, black outline | Drawn at every size |

![Exit styles on 16 px tiles, from left: Arrows, Edges, Points](images/Tile-Map-Path-Graph-Debug/tilemap-path-graph-exit-styles.png)

Use Edges or Points to work zoomed out, where arrows would merge into blobs.

![Neighbors mode zoomed in: open exits green arrows, closed exits red bars](images/Tile-Map-Path-Graph-Debug/tilemap-path-graph-neighbors-zoomed.png)

When too many cells are on screen, the arrows are hidden and the editor shows a hint to zoom in:

![Neighbors mode zoomed out: arrows hidden, hint to zoom in](images/Tile-Map-Path-Graph-Debug/tilemap-path-graph-neighbors-zoom-hint.png)

**Tile painting is off while the Neighbors toggle is on:** every left click, drag and release is used by the Neighbors mode and does not reach the tile tools. Switch the toggle off to paint tiles again.

Each click is one undo/redo action. The result is stored as metadata `path_graph_neighbors` on the `TileMapLayer` (only the painted cells) and saved with the scene, so the game reads it without the editor. A painted cell replaces the mask of the TileSet data layer `neighbors_data_layer`; the arrows show the mask the graph really uses, from every source.

The arrows are only drawn when at most 4096 cells are on screen; otherwise a hint says "Zoom in to see the neighbor arrows." A painted mask equal to the mask of the tile itself is not stored, so reopening an exit removes the entry again.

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
| Blocked (also empty cells when `empty_cells_blocked` is on) | `blocked_color`, default `Color(1, 0.1, 0.1, 0.6)` (red) |
| Walkable, cheapest of the drawn cells | `walkable_color`, default `Color(0.2, 0.9, 0.3, 0.25)` (green) |
| Walkable, most expensive of the drawn cells | `cost_color`, default `Color(1, 0.8, 0, 0.5)` (yellow) |
| Walkable, in between | mix of `walkable_color` and `cost_color`, alpha included |
| All drawn walkable cells cost the same | `walkable_color` |

A color with alpha `0` draws nothing for its cells.

```gdscript
graph.draw_debug(get_canvas_item(), Rect2i(), Color(0.8, 0, 0.8, 0.6), Color(0, 0.6, 1, 0.6), Color(0.2, 0.9, 0.3, 0.25))
```

The shading is relative to the drawn cells, so a mud cell looks the same whether its cost is 5 or 50 when it is the most expensive one on screen. Read exact values with `get_cell_cost()`.

## Further

### Reference

- `draw_debug(canvas_item, cells = Rect2i(), blocked_color = …, cost_color = …, walkable_color = …)`: Draws blocked cells, walkable fill and cost shading of `cells` (empty = whole region) into a canvas item, in local coordinates of the layer. Does not clear the canvas item. `walkable_color` is the trailing parameter (new in #785, target 0.3.2).
- `updated` (signal): Emitted after `update_all()` and `update_cells()`: redraw the overlay.
- `is_cell_blocked(cell)`, `get_cell_cost(cell)`: The values the overlay draws.
- TileMap editor: path graph toggle: Overlay of the selected layer, options picker, Alt+click path preview.
- TileMap editor: Neighbors toggle: Arrows per exit, click toggles an exit, Shift+click toggles both directions of an edge.
- `get_cell_neighbors(cell)`, `set_cell_neighbors(cell, neighbors)`: The masks the arrows show and edit at run time.

Class reference: [TileMapPathGraph](Class-TileMapPathGraph). Build the graph first: [Tile Map Pathfinding](Tile-Map-Pathfinding).

### Platforms

| Platform | Editor overlay | Runtime `draw_debug()` |
|---|---|---|
| Windows, Linux, macOS | yes (with Neighbors) | yes |
| Android, iOS | Android editor only | yes |
| Web | no editor | yes (single-threaded, no files, Compatibility renderer) |

### Limitations

- Only the Neighbors mode edits: paint custom data (blocked, cost) in the TileSet editor.
- The debug toggles read the TileSet custom data layers `blocked` and `cost` only by these names; other names give the green fill only until options are picked.
- The options picked in the toolbar stay active for the debug toggles after the toolbar is switched off (editor-wide state).
- The Neighbors arrows are drawn only while at most 4096 cells are on screen.
- The runtime overlay draws no neighbor arrows; read masks with `get_cell_neighbors()`.
- The runtime overlay draws no path: draw `get_point_path()` with a `Line2D` or `draw_polyline()`.
- The editor overlay is rebuilt after a paint stroke, not during it.
- The editor overlay keeps its options resource for the session only; it is not saved in the scene.

Issue: #283, #512, #785
