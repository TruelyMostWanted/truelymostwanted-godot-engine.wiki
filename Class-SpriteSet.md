# SpriteSet

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The list of what a [SpriteLayer](Class-SpriteLayer) can draw.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [changed()](#changed)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [entries](#entries)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_entry](#add_entry)<br>
&emsp;7.2\. [find_entry](#find_entry)<br>
&emsp;7.3\. [get_entry](#get_entry)<br>
&emsp;7.4\. [get_entry_ids](#get_entry_ids)<br>
&emsp;7.5\. [has_entry](#has_entry)<br>
&emsp;7.6\. [remove_entry](#remove_entry)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [What is the class called?](#what-is-the-class-called)<br>
&emsp;8.2\. [What happens to 300 trees when their entry is deleted?](#what-happens-to-300-trees-when-their-entry-is-deleted)<br>
&emsp;8.3\. [Can a new entry get the number of a removed one?](#can-a-new-entry-get-the-number-of-a-removed-one)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the entries, each under a fixed number.
- **Does not:** say where a sprite stands (that is [PlacedSprites](Class-PlacedSprites)), draw (that is [SpriteLayer](Class-SpriteLayer)), or describe one entry ([SpriteSetEntry](Class-SpriteSetEntry)).
- **Used by:** `SpriteLayer.sprite_set`, the Sprite Layer dock, scripts.
- **Data model:** [#1508](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1508), `SpriteSet`.

## Description

A person, an elephant, a mouse: every figure is one entry. It works like a `TileSet`, but without a grid, so each entry keeps its own size.

Placed sprites remember the number of their entry. So an entry can get another image, name or size at any time, and all its sprites follow. Several layers can share one `SpriteSet`.

It works the same on all platforms and on the web. While a layer shows it, change it only on the main thread.


## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Dictionary[int, SpriteSetEntry]` | [entries](#entries) = `{}` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `int` | [add_entry](#add_entry)(entry: `SpriteSetEntry`, id: `int` = -1) |
| 0.4.0 | `int` | [find_entry](#find_entry)(name: `String`) const |
| 0.4.0 | `SpriteSetEntry` | [get_entry](#get_entry)(id: `int`) const |
| 0.4.0 | `PackedInt32Array` | [get_entry_ids](#get_entry_ids)() const |
| 0.4.0 | `bool` | [has_entry](#has_entry)(id: `int`) const |
| 0.4.0 | `void` | [remove_entry](#remove_entry)(id: `int`) |

## Signals

### changed()

From `Resource`. Emitted when an entry is added, removed or changed. Layers do not need it, they follow on their own.

## Property Descriptions

### entries
`Dictionary[int, SpriteSetEntry]` **entries** = `{}`
- `void set_entries(value: Dictionary[int, SpriteSetEntry])`
- `Dictionary[int, SpriteSetEntry] get_entries()`

All entries by their number. The getter returns a copy, so assign the dictionary again after a change. On invalid input: a negative number or an empty entry is refused with an error, and nothing changes.

## Method Descriptions

### add_entry
`int` **add_entry**(entry: `SpriteSetEntry`, id: `int` = -1)

Adds an entry and returns its number. With `-1` it gets a new number, above all that this list has ever used, also after saving and loading. To bring a removed entry back, pass its old number as `id`. On invalid input: `null`, or a number that is taken, returns `-1` with an error.

### find_entry
`int` **find_entry**(name: `String`) const

Returns the number of the entry with this `resource_name`. If two have the same name, it is the lower number. On invalid input: an unknown name returns `-1`, without an error.

### get_entry
`SpriteSetEntry` **get_entry**(id: `int`) const

Returns an entry. On invalid input: an unknown number returns `null`, without an error.

### get_entry_ids
`PackedInt32Array` **get_entry_ids**() const

Returns all numbers, the smallest first. Takes no input, so nothing can be invalid.

### has_entry
`bool` **has_entry**(id: `int`) const

Returns `true` if there is an entry with this number. On invalid input: there is none, every number may be asked.

### remove_entry
`void` **remove_entry**(id: `int`)

Removes an entry. Sprites that use it stay in their list and are not drawn. On invalid input: an unknown number changes nothing, with an error.

## Decisions

### What is the class called?

`SpriteSet`, next to `TileSet`. Both are a list of what can be drawn. (decided by me, 2026-12-20)

```gdscript
$Ground.tile_set = preload("res://ground.tres")
$Trees.sprite_set = preload("res://nature.tres")
```

### What happens to 300 trees when their entry is deleted?

They stay, but nothing is drawn. Adding the entry again with the same number brings them back. (decided by the agent, 2026-12-20)

```gdscript
sprites.remove_entry(4)
sprites.add_entry(tree, 4)  # all trees are back
```

### Can a new entry get the number of a removed one?

Only if I pass that number. The list saves its next number, so the 300 trees never turn into something else by mistake. (decided by me, 2026-12-20)

```gdscript
sprites.remove_entry(4)
sprites.add_entry(house)  # 5 or higher, also after saving and loading
```

## Example
**GDScript**
```gdscript
var tree := SpriteSetEntry.new()
tree.resource_name = "tree"
tree.texture = preload("res://tree.png")

var sprites := SpriteSet.new()
var tree_id := sprites.add_entry(tree)
print(sprites.find_entry("tree") == tree_id)  # true
```

**C#**
```csharp
var tree = new SpriteSetEntry();
tree.ResourceName = "tree";
tree.Texture = GD.Load<Texture2D>(path: "res://tree.png");

var sprites = new SpriteSet();
int treeId = sprites.AddEntry(entry: tree);
GD.Print(sprites.FindEntry(name: "tree") == treeId);  // true
```
## Guides

- [Guide: Free Sprites](Free-Sprites)
