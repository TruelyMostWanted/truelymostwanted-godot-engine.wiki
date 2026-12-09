# Node Tables

Turn the properties of a node tree into a table, edit it (in code, a file or the Data Tables dock) and write the changes back. One row per node, one column per property.

![A node table in the Data Tables dock](images/Node-Tables/dock_nodetable_csv.png)

<!-- toc -->
**Contents**

1\. [The problem](#the-problem)<br>
2\. [Create a node table](#create-a-node-table)<br>
3\. [Choose the columns](#choose-the-columns)<br>
4\. [Write the table back](#write-the-table-back)<br>
5\. [From the Scene dock](#from-the-scene-dock)<br>
&emsp;5.1\. [Create a node table](#create-a-node-table-1)<br>
&emsp;5.2\. [Apply a node table](#apply-a-node-table)<br>
&emsp;5.3\. [The same from code](#the-same-from-code)<br>
6\. [Rules](#rules)<br>
7\. [Example](#example)<br>
8\. [Platforms](#platforms)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## The problem

- Tuning many nodes (enemy stats, light colors, UI visibility) means clicking through each node in the Inspector.
- `DataTable.create_from_array()` needs a typed array of one class; a scene mixes classes.

## Create a node table

- `Node.create_node_table(mode, property_filter, use_relative_paths)` on the node whose subtree you want.
- `mode` (`Node.NodeTableMode`):

| Value | Rows |
|---|---|
| `NODE_TABLE_CHILDREN` | the children |
| `NODE_TABLE_DESCENDANTS` | all descendants, in tree order |
| `NODE_TABLE_SELF_AND_CHILDREN` | the node itself, then the children |
| `NODE_TABLE_SELF_AND_DESCENDANTS` | the node itself, then all descendants |

- The first column is always `node_path`, the table's key column.
  - `use_relative_paths = true` (default): `get_path_to(node)` from the calling node, the node itself is `"."`.
  - `false`: the absolute path (`/root/Level/Player`); the node must be inside the tree.
- `DataTable.create_from_nodes(root, mode, options, use_relative_paths)` is the long form with a full [SerializerOptions](Class-SerializerOptions) (filter mode, nested mode).

## Choose the columns

The [property filter](Property-Filter) of `SerializerOptions` works for nodes like for resources:

- `p:visible`: one property; `p:material.albedo_color` a field of a nested resource. No prefix means `p:`.
- `c:Control`: every property `Control` declares itself (no inherited ones). Script classes work: `c:Player` (GDScript `class_name` or a C# `[GlobalClass]`).
- `t:Color`: every property of that Variant type.
- Mixed lists keep the filter order; a property appears once.
- `SerializerOptions.filter_mode = FILTER_EXCLUDE`: all stored properties except the matches.
- Empty filter: every stored property of all nodes, in the order they are first seen.

## Write the table back

- `Node.apply_node_table(table)` (or `table.apply_to_nodes(root)`) finds each row's node by `node_path` and sets the cells that differ from the property.
- An absent cell leaves the property unchanged; a column the node does not have is ignored.
- A cell is converted to the property type (`"Vector2(1, 2)"` from a CSV becomes a `Vector2`); a resource cell is loaded from its path.
- A row whose node is gone prints one warning and is skipped.
- A table saved as CSV and loaded again keeps `node_path` as its key column, which CSV reads back as `Key`; `apply_node_table()` then uses the key column.

## From the Scene dock

- Editor only: the dialog has no scripting API. It builds the same tables as `DataTable.create_from_nodes()` and applies them like `Node.apply_node_table()`.

### Create a node table

![The Create Node Table dialog](images/Node-Tables/r2_dialog_property_screen.png)

- Right-click a node in the Scene dock and choose **Create Node Table...**.
- Top row: **Nodes** (Children or Descendants), **Include "<node>"** (the node itself becomes the first row) and **Relative paths** (`node_path` relative to the node, or absolute).
- Left, **Classes**: the classes found under the node as an inheritance tree with the number of nodes (derived classes included). Script classes (`class_name`, GDScript or C#) hang under their base class. A check adds `c:Class` to the filter: every property the class itself declares.
- Right, **Properties of <class>**: the stored properties the selected class declares. A check adds `p:property`.
- **Types** menu: a check adds `t:Type`, every property of that Variant type.
- **Filter**: the same filter as text, in the code format of `SerializerOptions.property_filter` (`c:Control, p:visible, t:Color`). You can edit it, **Copy** puts it on the clipboard, and the checks follow the text. A filter that matches nothing is shown in red. An empty filter takes all stored properties.
- **Preview**: up to 10 rows (the first node of each class first, so that every class shows its columns), with the count of all rows. It follows the filter text 0.3 s after you stop typing. Entries that match nothing are listed as "Ignored".
- **Open as Table** opens the whole table as an unsaved table; save it from there in any format.
- The last choice per scene and node is kept in the project's editor metadata.

### Apply a node table

- Right-click the root node and choose **Apply Node Table...**, then pick a table file (any format of `DataTable.load()`).
- Each row is matched by its `node_path` from the chosen node, and the changed cells are written to the nodes.
- The change is one undo action of the scene, **Apply Node Table**. A row without a node is skipped with one warning in the console.
- Changes inside a nested resource (a column such as `material.albedo_color`) are part of the undo action too.

### The same from code

```gdscript
var table := $Level.create_node_table(Node.NODE_TABLE_DESCENDANTS, PackedStringArray(["c:Control", "p:visible"]))
```

```csharp
var table = GetNode("Level").CreateNodeTable(Node.NodeTableMode.Descendants, new[] { "c:Control", "p:visible" });
```

```cpp
Ref<DataTable> table = level->create_node_table(Node::NODE_TABLE_DESCENDANTS, PackedStringArray{ "c:Control", "p:visible" });
```

## Rules

- A node without a column's property has an absent cell (a `Node2D` has no `size`).
- A column has the type of its first present value.
- A resource is a Dictionary of its fields (`NESTED_DEFAULT`, `NESTED_OBJECT`), one column per field (`NESTED_FLATTEN`: `material.albedo_color`, up to 4 levels) or its path (`NESTED_PATH`; a resource without a path is an absent cell). A table has no file format yet, so the default is the object layout; `save()` and `to_text()` of a table made here write it as dotted columns when the file is CSV or TSV and `nested_mode` is default (a loaded CSV applies back with `apply_to_nodes()`). Other tables are not changed. Other objects are absent cells.

## Example

GDScript:

```gdscript
var table := $Level.create_node_table(Node.NODE_TABLE_DESCENDANTS, PackedStringArray(["p:visible", "c:Control"]))
table.set_value("Hud", &"visible", false)
$Level.apply_node_table(table)

var options := SerializerOptions.new()
options.property_filter = PackedStringArray(["t:Color"])
var colors := DataTable.create_from_nodes($Level, Node.NODE_TABLE_DESCENDANTS, options)
colors.save("user://level_colors.csv")
```

C#:

```csharp
var level = GetNode("Level");
var table = level.CreateNodeTable(Node.NodeTableMode.Descendants, new string[] { "p:visible", "c:Control" });
table.SetValue("Hud", "visible", false);
level.ApplyNodeTable(table);

var options = new SerializerOptions { PropertyFilter = ["t:Color"] };
var colors = DataTable.CreateFromNodes(level, Node.NodeTableMode.Descendants, options);
colors.Save("user://level_colors.csv");
```

C++ (GDExtension):

```cpp
Node *level = get_node<Node>("Level");
PackedStringArray filter;
filter.push_back("p:visible");
filter.push_back("c:Control");
Ref<DataTable> table = level->create_node_table(Node::NODE_TABLE_DESCENDANTS, filter);
table->set_value("Hud", "visible", false);
level->apply_node_table(table);
```

Test project: [`node-tables`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/node-tables) (Example and Test in GDScript and C#).

## Platforms

Same on Windows, Linux, macOS, Android, iOS and the web: no threads, no native code; files only through `user://` and `res://`.

## Measurements

Windows 11, Godot 4.8 beta editor build with tests (mono, dev build), 1000 and 10000 `Node2D` children, filter `p:position`, `p:visible`, `p:rotation`; apply after changing 100 cells.

| Case | Expected | Measured |
|---|---|---|
| `create_from_nodes`, 1000 nodes | under 50 ms | 9.4 ms |
| `create_from_nodes`, 10000 nodes | under 500 ms | 122.5 ms |
| `apply_to_nodes`, 1000 nodes | under 10 ms | 0.8 ms |
| `apply_to_nodes`, 10000 nodes | under 100 ms | 6.8 ms |
