# Node

> [!IMPORTANT]
> **EXTENDED IN:** [0.3.0](Whats-New-0.3.0), [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!632](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/632) [!883](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/883)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class for all scene objects.

> This page lists only what this engine adds to `Node`. Everything else is described in the official [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Planned changes](#planned-changes)<br>
&emsp;2.1\. [Responsibility](#responsibility)<br>
&emsp;2.2\. [Why not simply `tags` and `has_tag()`?](#why-not-simply-tags-and-has_tag)<br>
&emsp;2.3\. [Why does no tag match nothing?](#why-does-no-tag-match-nothing)<br>
&emsp;2.4\. [Why is there no class for the names?](#why-is-there-no-class-for-the-names)<br>
&emsp;2.5\. [Why `ulong` in C#?](#why-ulong-in-c)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [node_tags](#node_tags)<br>
6\. [Methods](#methods)<br>
7\. [Enumerations](#enumerations)<br>
&emsp;7.1\. [enum NodeTableMode](#enum-nodetablemode)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [create_node_table](#create_node_table)<br>
&emsp;8.2\. [apply_node_table](#apply_node_table)<br>
&emsp;8.3\. [get_node_tag_mask](#get_node_tag_mask)<br>
&emsp;8.4\. [get_node_tag_names](#get_node_tag_names)<br>
&emsp;8.5\. [has_all_node_tags](#has_all_node_tags)<br>
&emsp;8.6\. [has_any_node_tag](#has_any_node_tag)<br>
&emsp;8.7\. [has_node_tag](#has_node_tag)<br>
&emsp;8.8\. [set_node_tag](#set_node_tag)<br>
9\. [C# additions](#c-additions)<br>
&emsp;9.1\. [GetChildren&lt;T&gt;](#getchildrenlttgt)<br>
&emsp;9.2\. [FindChildren&lt;T&gt;](#findchildrenlttgt)
<!-- /toc -->

## Description

This engine adds `create_node_table()` and `apply_node_table()` (a table of child or descendant nodes and back, see [Node Tables](Node-Tables)) and two generic C# methods that return the children of a type. In GDScript, use `find_children(pattern, type, recursive, owned)`; see the guide [Children of a Type](Children-of-a-Type).

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

Every node can carry up to 64 named tags, next to its groups. See the guide [Node Tags](Node-Tags).

Members: [node_tags](#node_tags), [get_node_tag_mask](#get_node_tag_mask), [get_node_tag_names](#get_node_tag_names), [has_all_node_tags](#has_all_node_tags), [has_any_node_tag](#has_any_node_tag), [has_node_tag](#has_node_tag), [set_node_tag](#set_node_tag).

### Responsibility

- **Does:** carries its tags, checks them, and turns tag names into a number and back.
- **Does not:** find nodes by tag (that is [SceneTree](Class-SceneTree#get_nodes_with_any_tag)), filter collisions (collision layers do that) or change groups.
- **Used by:** scripts, the inspector, the filter of the Scene dock.
- **Data model:** [#1059](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1059)

The names stand in Project Settings > Layer Names > Node Tags, as `layer_names/node_tags/layer_1` to `layer_64`. They are read when the game starts. In the editor, a new name counts at once. If two tags have the same name, the lower one counts, with a warning.

**GDScript**
```gdscript
extends Node2D

@export_flags_node_tags var targets: int

func can_hit(enemy: Node) -> bool:
	return enemy.has_any_node_tag(targets) and not enemy.has_node_tag("boss")
```

**C#**
```csharp
using Godot;

public partial class FireTower : Node2D
{
    [Export(PropertyHint.LayersNodeTags)] public ulong Targets { get; set; }

    private bool CanHit(Node enemy)
    {
        return enemy.HasAnyNodeTag(mask: Targets) && !enemy.HasNodeTag(name: "boss");
    }
}
```

| New name for script fields | Language |
|---|---|
| `@export_flags_node_tags` | GDScript, for an `int` |
| `PropertyHint.LayersNodeTags` | C#, for a `ulong` |
| `PROPERTY_HINT_LAYERS_NODE_TAGS` | `_get_property_list()` and GDExtension |

As with groups, use these members on the main thread, or on the thread that works on a node outside the tree. The two static methods work on every thread. Everything is the same on the web.

### Why not simply `tags` and `has_tag()`?

Many games have their own `tags` or `has_tag()` in a script. Such a script would no longer load. (decided by the agent, 2026-12-19)

```gdscript
extends CharacterBody2D
var tags: Array[String] = []  # still works
```

### Why does no tag match nothing?

A tower without a choice should wait, not shoot at everybody. (decided by the agent, 2026-12-19)

```gdscript
print(bat.has_any_node_tag(0))   # false
print(bat.has_all_node_tags(0))  # false
```

### Why is there no class for the names?

Two static methods are enough. In C#, the property `NodeTags` would hide a class with the same name. (decided by the agent, 2026-12-19)

### Why `ulong` in C#?

A tag is a bit, not an amount, so the number has no sign. Collision layers are unsigned in C# too. Take the number from `GetNodeTagMask()`. Shifting an `int` goes wrong above tag 32, without an error. (decided by the agent, 2026-12-19)

```csharp
ulong wrong = 1 << 39;   // 128, that is tag 8
ulong right = 1UL << 39; // tag 40
```

## Tutorials

- [Guide: Children-of-a-Type](Children-of-a-Type)
- [Guide: Node-Tables](Node-Tables)

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `int` | [node_tags](#node_tags) = `0` |

## Property Descriptions

### node_tags

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

`int` **node_tags** = `0`
- `void set_node_tags(value: int)`
- `int get_node_tags()`

All tags of this node as one number. Tag 1 is the value 1, tag 2 is 2, tag 3 is 4, tag 4 is 8 and so on up to tag 64. In C# it is a `ulong`.

- `0` means no tags. It is not saved, so old scenes stay as they are.
- Duplicating the node, changing its type and placing its scene keep the tags.
- A scene that inherits and changes one tag saves the whole number. A tag added to the base scene later does not arrive there.
- With tag 64 the number is negative in GDScript and in the scene file. All checks still work.

- Children do not get the tags of their parent.

On invalid input: every whole number is valid. A bit without a name is kept.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `int` | [get_node_tag_mask](#get_node_tag_mask)(names: `PackedStringArray`) static |
| 0.4.0 | `PackedStringArray` | [get_node_tag_names](#get_node_tag_names)(mask: `int`) static |
| 0.4.0 | `bool` | [has_all_node_tags](#has_all_node_tags)(mask: `int`) const |
| 0.4.0 | `bool` | [has_any_node_tag](#has_any_node_tag)(mask: `int`) const |
| 0.4.0 | `bool` | [has_node_tag](#has_node_tag)(name: `StringName`) const |
| 0.4.0 | `void` | [set_node_tag](#set_node_tag)(name: `StringName`, enabled: `bool`) |

## Enumerations

### enum NodeTableMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `NODE_TABLE_CHILDREN` | 0 | One row per child of the node. |
| 0.4.0 | `NODE_TABLE_DESCENDANTS` | 1 | One row per descendant of the node, in tree order. |
| 0.4.0 | `NODE_TABLE_SELF_AND_CHILDREN` | 2 | One row for the node itself, then one per child. |
| 0.4.0 | `NODE_TABLE_SELF_AND_DESCENDANTS` | 3 | One row for the node itself, then one per descendant, in tree order. |

## Method Descriptions

### create_node_table
`DataTable` **create_node_table**(mode: `NodeTableMode`, property_filter: `PackedStringArray` = `PackedStringArray()`, use_relative_paths: `bool` = `true`)

Creates a table of this node's children or descendants: one row per node, the first column `node_path`, then one column per property that `property_filter` selects (`p:visible`, `c:Control`, `t:Color`; empty = every stored property). With `use_relative_paths` the paths are relative to this node (`"."` for itself). Same as `DataTable.create_from_nodes()` with a `SerializerOptions` that holds `property_filter`. Write it back with `apply_node_table()`.

### apply_node_table
`Error` **apply_node_table**(table: `DataTable`)

Writes the changed cells of a node table back to the nodes, finding each row's node by its `node_path` from this node. Same as `table.apply_to_nodes(self)`.

### get_node_tag_mask

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

`int` **get_node_tag_mask**(names: `PackedStringArray`) static

Turns names into one number for `has_any_node_tag()`, `has_all_node_tags()` and the lists of [SceneTree](Class-SceneTree#get_nodes_with_any_tag). An empty list gives `0`.

On invalid input: one unknown name gives an error with that name, and the result is `0`. The other names do not count either, so a tower with a typing mistake waits and does not hit the wrong ones.

```gdscript
var targets := Node.get_node_tag_mask(["flying", "burning"])  # 2 + 4 = 6
```

```csharp
ulong targets = Node.GetNodeTagMask(names: new[] { "flying", "burning" });  // 2 + 4 = 6
```

### get_node_tag_names

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

`PackedStringArray` **get_node_tag_names**(mask: `int`) static

Turns a number back into names, in the order of the project settings. `0` gives an empty list. Use it for save games and debug texts.

On invalid input: a tag without a name is left out, with a warning.

```gdscript
print(Node.get_node_tag_names(bat.node_tags))  # ["enemy", "flying"]
```

```csharp
GD.Print(string.Join(separator: ", ", value: Node.GetNodeTagNames(mask: bat.NodeTags)));  // enemy, flying
```

### has_all_node_tags

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

`bool` **has_all_node_tags**(mask: `int`) const

`true` if the node has every tag in `mask`. It may have more.

On invalid input: with `0` the answer is `false`, without an error.

### has_any_node_tag

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

`bool` **has_any_node_tag**(mask: `int`) const

`true` if the node has at least one tag in `mask`.

On invalid input: with `0` the answer is `false`, without an error.

### has_node_tag

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

`bool` **has_node_tag**(name: `StringName`) const

`true` if the node has the tag. Upper and lower case count, as in group names. The script editor offers the names.

On invalid input: an unknown or empty name gives `false` and this error:

```
Node tag "bos" does not exist. Add it in Project Settings > Layer Names > Node Tags.
```

### set_node_tag

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

`void` **set_node_tag**(name: `StringName`, enabled: `bool`)

Adds the tag, or removes it with `enabled = false`. The other tags stay. The next check and the next list know the change.

On invalid input: an unknown or empty name changes nothing, with the same error as `has_node_tag()`. Adding a tag twice, or removing one that is not there, does nothing.

## C# additions

### GetChildren&lt;T&gt;
`List<T>` **GetChildren&lt;T&gt;**(includeInternal: `bool` = false) where T : class

Returns the direct children of this node that are of type `T` or inherit from it, in the order of the scene tree. `T` can be any class or interface, also a C# class without `[GlobalClass]`. With `includeInternal`, internal children are included.

### FindChildren&lt;T&gt;
`List<T>` **FindChildren&lt;T&gt;**(recursive: `bool` = true, owned: `bool` = false, includeInternal: `bool` = false) where T : class

Returns the descendants of this node that are of type `T` or inherit from it, in tree order (each child before its own children), like `find_children()` with a type. With `recursive = false`, only direct children are checked. With `owned = true`, only nodes with an owner are checked and searched; the default `false` includes the nodes of instanced scenes.
