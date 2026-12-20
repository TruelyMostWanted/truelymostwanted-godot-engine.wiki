# NodeRecords

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** Object

Saves the nodes of a scene as records and applies records back to them.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [apply](#apply)<br>
&emsp;4.2\. [collect](#collect)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`NodeRecords` turns the nodes below a node into plain records, one `Dictionary` per node, that any data format can write: `node_path` (relative to the node passed to `collect`, `"."` for itself), `type` (the engine class), `script` (the script path or an empty text) and then the chosen variables as plain values of [[Class-DataMapper]]. Children are records of their own and are never nested.
Without a `PropertySelection`, the stored script variables of every node are chosen. A node without a chosen variable gives no record. A variable that holds a node is written as a node path: relative to the scene root when both nodes are in the same scene, else relative to the nearest `Window` above the node.

Guide: [[Node-Records]]

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | DataResult | apply(Node node, Array records, DataMapperOptions options=null) |
| 0.3.3 | Dictionary[] | collect(Node node, PropertySelection selection=null, int scope=3, DataMapperOptions options=null) |

## Enumerations

- `Scope.SCOPE_CHILDREN` = 0: The direct children of the node.
- `Scope.SCOPE_DESCENDANTS` = 1: All nodes below the node.
- `Scope.SCOPE_SELF_AND_CHILDREN` = 2: The node and its direct children.
- `Scope.SCOPE_SELF_AND_DESCENDANTS` = 3: The node and all nodes below it.

## Method Descriptions

### apply

`apply(Node node, Array records, DataMapperOptions options=null)`

Writes the variables of `records` into the nodes below `node`. Each record finds its node by `node_path`; a record with a `type` is only applied when the class of the node is the same. Keys like `position.x` are grouped into `position`, and names match in any of the four cases of `DataMapperOptions.NameStyle`. `script` is never read.
 Never adds, moves, renames a node or changes its script. The `DataMapperOptions.selection` of `options` limits the nodes (`PropertySelection.classes`) and the variables (`PropertySelection.properties`) that are written.
 The value of the result is the number of records whose node was found and whose type matched. A record without a node, a node of another type, a value that does not convert (`records[3].count`) and a second record for the same node (the last one wins) are listed as warnings; the rest is applied.

### collect

`collect(Node node, PropertySelection selection=null, int scope=3, DataMapperOptions options=null)`

Returns one record per node of `scope`, in tree order. Internal nodes are skipped. `selection` wins over the selection of `options`, also when it is empty: `PropertySelection.classes` chooses the nodes (a script class counts, as in `Node.find_children`), `PropertySelection.properties` the variables (built-in ones like `position` too; `reward.gold` chooses one part).
 A chosen variable named `node_path`, `type` or `script` stops the call: it prints an error and returns an empty array.

## Example

**GDScript**
```gdscript
var selection := PropertySelection.new()
selection.classes = ["Marker2D"]
selection.properties = ["enemy_id", "count"]
var records := NodeRecords.collect($Level, selection)
var result := NodeRecords.apply($Level, records)
```

**C#**
```csharp
var selection = new PropertySelection();
selection.Classes = ["Marker2D"];
selection.Properties = ["enemy_id", "count"];
var records = NodeRecords.Collect(GetNode("Level"), selection);
DataResult result = NodeRecords.Apply(GetNode("Level"), records);
```

**C++ (GDExtension)** (not compiled yet; the calls are the bound ones)
```cpp
Ref<PropertySelection> selection;
selection.instantiate();
selection->set_classes(PackedStringArray({ "Marker2D" }));
selection->set_properties(PackedStringArray({ "enemy_id", "count" }));
Node *level = get_node<Node>("Level");
TypedArray<Dictionary> records = NodeRecords::collect(level, selection);
Ref<DataResult> result = NodeRecords::apply(level, records);
```

## Guides

- No guide yet.
