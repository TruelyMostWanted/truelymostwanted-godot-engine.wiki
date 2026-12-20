# Property Filter

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!882](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/882)

*Related: [Data Mapper](Data-Mapper), [Data Tables](Data-Tables), [Node Records](Node-Records), [Platforms](#platforms).*

Choose which variables of a class become columns of a table or keys of a file. A `PropertySelection` lists the names, a `DataMapperOptions` carries it into a call.

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [The problem](#the-problem)<br>
3\. [The selection](#the-selection)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [GDScript](#gdscript)<br>
&emsp;4.2\. [C#](#c)<br>
&emsp;4.3\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Platforms](#platforms)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it
- No dock and no Project Setting: the selection is part of the call.
- Every format options object (`JSONOptions`, `CSVOptions`, ...) holds one `DataMapperOptions` as `mapping`; its `selection` is the filter.

## The problem
- Without a selection a table or a file takes every stored variable of the class.
- A game often needs only some: a CSV of names and prices, not the icon and the sound of an item.

## The selection
`PropertySelection` has two lists:

| Member | Meaning |
|---|---|
| `properties` | variable names as declared; any of the four name cases matches (`item_name`, `itemName`, `ItemName`) |
| `classes` | node classes, a script `class_name` is allowed; only [Node Records](Node-Records) use it, `DataMapper` ignores it |

- An empty selection takes all stored variables. `is_empty()` tells.
- A nested resource: `reward.gold` selects the field `gold` of `reward`.
- The columns follow the order of the class, not the order of the list.
- 0.3.2 had prefixes (`p:`, `c:Class`, `t:Type`), an exclude mode and `nested_mode`. They are gone: list the names to keep. A nested resource always becomes columns with dotted names (`reward.gold`); an object with a file below it is its path.

## Use it
Choose the columns of a table:

### GDScript
<!-- embed: minimal-test-projects/data-tables/scripts/gd/Example.gd#L155-L162 -->
### C#
<!-- embed: minimal-test-projects/data-tables/scripts/cs/Example.cs#L191-L195 -->
### C++ (GDExtension)
Not in the test project yet; the classes are core, the calls are the same:
```cpp
Ref<PropertySelection> selection;
selection.instantiate();
selection->set_properties(PackedStringArray({ "name", "tint" }));
Ref<DataMapperOptions> options;
options.instantiate();
options->set_selection(selection);
Ref<DataTable> table = DataTable::create_from_array(items, Ref<DataLayout>(), options);
```

A file takes the same object as `mapping`, for example `CSVOptions.mapping.selection`.

## Platforms
No platform code; the same on Windows, Linux, macOS, Android, iOS and the web.

## Measurements
Not measured: a selection only skips variables.
