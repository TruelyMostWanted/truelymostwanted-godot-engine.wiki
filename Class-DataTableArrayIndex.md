# DataTableArrayIndex

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#586](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/586)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Finds the elements of a typed array by the value of a key property.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [create](#create)<br>
&emsp;3.2\. [get_by_key](#get_by_key)<br>
&emsp;3.3\. [get_key_column](#get_key_column)<br>
&emsp;3.4\. [has_key](#has_key)<br>
&emsp;3.5\. [rebuild](#rebuild)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

Looks up the objects that [`DataTable.load_array()`](Class-DataTable#load_array) filled into a typed array of your own class by the value of one property (the key column). The index is built on the first lookup and again when the array changed in size or when a found element no longer has its key, so a lookup costs one hash access afterwards. If you change the key of an element to a new value, call [`rebuild()`](#rebuild) so that the new key is found.

Keys are compared as text: `3` and `"3"` are the same key. If several elements have the same key, the first one is found.

See the guide [Load rows into your own classes](Load-Rows-Into-Your-Own-Classes).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | DataTableArrayIndex | [create](#create)(array: Array, key_column: StringName = &"") static |
| 0.3.0 | Variant | [get_by_key](#get_by_key)(key: Variant) |
| 0.3.0 | StringName | [get_key_column](#get_key_column)() |
| 0.3.0 | bool | [has_key](#has_key)(key: Variant) |
| 0.3.0 | void | [rebuild](#rebuild)() |

## Method Descriptions

### create
`DataTableArrayIndex` **create**(array: `Array`, key_column: `StringName` = `&""`) static

Index over a class-typed array. An empty `key_column` takes `DataTableSchema.key_column` of the class schema; `null` if there is neither.

### get_by_key
`Variant` **get_by_key**(key: `Variant`)

Returns the first element whose key property equals `key`, or `null`.

### get_key_column
`StringName` **get_key_column**()

Returns the key property the index looks up.

### has_key
`bool` **has_key**(key: `Variant`)

Returns `true` if an element has `key`.

### rebuild
`void` **rebuild**()

Forgets the index, so that the next lookup builds it again. Call it after you changed the key property of many elements.

## Example

**GDScript**
```gdscript
var index := DataTableArrayIndex.create(items, &"id")
var sword: ShopItem = index.get_by_key(1001)
print(index.has_key(9999))
```

**C#**
```csharp
var index = DataTableArrayIndex.Create(items, "Id");
var sword = (Item)index.GetByKey(1001);
```

**C++ (GDExtension)**
```cpp
Ref<DataTableArrayIndex> index = DataTableArrayIndex::create(items, "id");
Variant sword = index->get_by_key(1001);
```

## Guides

- No guide yet.
