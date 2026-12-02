# Node Tables

Turn the properties of a node tree into a table, edit it (in code, a file or the Data Table dock) and write the changes back. One row per node, one column per property.

![A node table in the Data Table dock](images/Node-Tables/dock_nodetable_csv.png)

<!-- toc -->
**Contents**

1\. [The problem](#the-problem)<br>
2\. [Create a node table](#create-a-node-table)<br>
3\. [Choose the columns](#choose-the-columns)<br>
4\. [Write the table back](#write-the-table-back)<br>
5\. [Rules](#rules)<br>
6\. [Example](#example)<br>
7\. [Platforms](#platforms)<br>
8\. [Measurements](#measurements)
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

Test project: [`node-tables`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/node-tables) (Example and Test in GDScript and C#).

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
