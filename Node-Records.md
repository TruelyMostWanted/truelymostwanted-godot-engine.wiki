# Node Records

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!882](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/882) [!891](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/891)

*Related: [Node path calls](Node-Path-Calls), [Data Mapper](Data-Mapper).*

A node record is one `Dictionary` per node. It holds the path of the node, its class, its script and the variables I choose. `NodeRecords` makes records from the nodes of a scene and writes records back to the nodes. It does not write any file. Any data format can write the records.

<!-- toc -->
**Contents**

1\. [What a Record Holds](#what-a-record-holds)<br>
2\. [Collect and Apply in GDScript](#collect-and-apply-in-gdscript)<br>
3\. [Collect and Apply in C#](#collect-and-apply-in-c)<br>
4\. [Collect and Apply in C++](#collect-and-apply-in-c-1)<br>
5\. [Selection Rules](#selection-rules)<br>
6\. [Scopes](#scopes)<br>
7\. [Node Variables as Paths](#node-variables-as-paths)<br>
8\. [Warnings](#warnings)<br>
9\. [Platforms](#platforms)<br>
10\. [Measurements](#measurements)
<!-- /toc -->

## What a Record Holds

| Key | Content | Used when applying |
|---|---|---|
| `node_path` | path of the node, relative to the node I pass to `collect()`; `"."` for that node itself | finds the node |
| `type` | engine class of the node, like `Marker2D` | a different class skips the record with a warning |
| `script` | path of the script, empty without one | not read |
| chosen variables | plain values of `DataMapper` | written to the node |

The keys come in this order: `node_path`, `type`, `script`, then the variables. Children are records of their own. They are never nested in their parent.

## Collect and Apply in GDScript

```gdscript
var selection := PropertySelection.new()
selection.classes = ["Marker2D", "Area2D"]
selection.properties = ["enemy_id", "count", "spawner"]
var records := NodeRecords.collect($Level, selection)
print(records)
# Apply: write the records back, a missing node is a warning
var result := NodeRecords.apply($Level, records)
print(result.get_value(), " ", result.get_warnings())
```

`collect()` returns one record per node of the scope, in tree order. `apply()` returns a `DataResult`. Its value is the number of records that found their node and had the same type.

## Collect and Apply in C#

```csharp
var selection = new PropertySelection();
selection.Classes = ["Marker2D", "Area2D"];
selection.Properties = ["enemy_id", "count", "spawner"];
var records = NodeRecords.Collect(GetNode("Level"), selection, NodeRecords.Scope.SelfAndDescendants, null);
GD.Print(records);
var result = NodeRecords.Apply(GetNode("Level"), records, null);
GD.Print(result.GetValue(), " ", result.GetWarnings());
```

The C# names are PascalCase: `NodeRecords.Collect`, `NodeRecords.Apply` and `NodeRecords.Scope.SelfAndDescendants`. Pass `null` for an optional argument you do not need.

## Collect and Apply in C++

```cpp
TypedArray<Dictionary> records = NodeRecords::collect(level, selection, NodeRecords::SCOPE_SELF_AND_DESCENDANTS, options);
```

For an error, pass a `DataResult` as the last argument of the `collect()` overload: `NodeRecords::collect(node, selection, scope, options, &result)`. The `result` holds the error, and the list is empty.

For undo, call `NodeRecords::plan_apply(node, records, settings, &result)` instead of `apply()`. It returns the `Change` list without writing anything. I write the changes as one undo action in the editor. Each change has the object, the property, the old value and the new value.

## Selection Rules

- `selection.classes` chooses the nodes. A script class counts, as it does in `find_children()`.
- `selection.properties` chooses the variables. Built-in variables like `position` count too.
- `reward.gold` chooses one part of a variable.
- A selection wins over the selection of the options, also when it is empty.
- Without a selection, I get the stored script variables of every node. A node without a chosen variable gives no record.
- A chosen variable named `node_path`, `type` or `script` stops the call with an error. It returns an empty array.

## Scopes

| Scope | Nodes |
|---|---|
| `SCOPE_CHILDREN` | the direct children |
| `SCOPE_DESCENDANTS` | all nodes below |
| `SCOPE_SELF_AND_CHILDREN` | the node and its direct children |
| `SCOPE_SELF_AND_DESCENDANTS` | the node and all nodes below (the default) |

Internal nodes are skipped.

## Node Variables as Paths

A variable that holds a node is written as a node path. The path is relative to the scene root when both nodes are in the same scene. Otherwise it is relative to the nearest `Window` above the node. `apply()` finds the node again from that path.

```gdscript
var records := NodeRecords.collect($Level)
# records[2]["spawner"] is a path such as "Spawners/RatSpawner"
```

I set a node variable to `null` before I apply the records. `apply()` sets it back to the node.

## Warnings

`apply()` never fails for one bad row. It applies the rest and lists these warnings:

- a record without a node;
- a node of another class than the record's `type`;
- a value that does not convert, like `records[3].count`;
- a second record for the same node. The last one wins.

`apply()` never adds, moves or renames a node, and never changes its script.

## Platforms

Node records work on every platform, including the web export. They use no file, no thread and no extra memory beyond the records. Files come into play only when a format writes the records, and then only in `user://` or the PCK.

## Measurements

Not measured yet: the baseline comes first.
