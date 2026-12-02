# Node

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class for all scene objects.

> This page lists only what this engine adds to `Node`. Everything else is described in the official [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum NodeTableMode](#enum-nodetablemode)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [create_node_table](#create_node_table)<br>
&emsp;4.2\. [apply_node_table](#apply_node_table)<br>
5\. [C# additions](#c-additions)<br>
&emsp;5.1\. [GetChildren&lt;T&gt;](#getchildrenlttgt)<br>
&emsp;5.2\. [FindChildren&lt;T&gt;](#findchildrenlttgt)
<!-- /toc -->

## Description

This engine adds `create_node_table()` and `apply_node_table()` (a table of child or descendant nodes and back, see [Node Tables](Node-Tables)) and two generic C# methods that return the children of a type. In GDScript, use `find_children(pattern, type, recursive, owned)`; see the guide [Children of a Type](Children-of-a-Type).

## Tutorials

- [Guide: Children-of-a-Type](Children-of-a-Type)
- [Guide: Node-Tables](Node-Tables)

## Enumerations

### enum NodeTableMode

| Constant | Value | Description |
|---|---|---|
| `NODE_TABLE_CHILDREN` | 0 | One row per child of the node. |
| `NODE_TABLE_DESCENDANTS` | 1 | One row per descendant of the node, in tree order. |
| `NODE_TABLE_SELF_AND_CHILDREN` | 2 | One row for the node itself, then one per child. |
| `NODE_TABLE_SELF_AND_DESCENDANTS` | 3 | One row for the node itself, then one per descendant, in tree order. |

## Method Descriptions

### create_node_table
`DataTable` **create_node_table**(mode: `NodeTableMode`, property_filter: `PackedStringArray` = `PackedStringArray()`, use_relative_paths: `bool` = `true`)

Creates a table of this node's children or descendants: one row per node, the first column `node_path`, then one column per property that `property_filter` selects (`p:visible`, `c:Control`, `t:Color`; empty = every stored property). With `use_relative_paths` the paths are relative to this node (`"."` for itself). Same as `DataTable.create_from_nodes()` with a `SerializerOptions` that holds `property_filter`. Write it back with `apply_node_table()`.

### apply_node_table
`Error` **apply_node_table**(table: `DataTable`)

Writes the changed cells of a node table back to the nodes, finding each row's node by its `node_path` from this node. Same as `table.apply_to_nodes(self)`.

## C# additions

### GetChildren&lt;T&gt;
`List<T>` **GetChildren&lt;T&gt;**(includeInternal: `bool` = false) where T : class

Returns the direct children of this node that are of type `T` or inherit from it, in the order of the scene tree. `T` can be any class or interface, also a C# class without `[GlobalClass]`. With `includeInternal`, internal children are included.

### FindChildren&lt;T&gt;
`List<T>` **FindChildren&lt;T&gt;**(recursive: `bool` = true, owned: `bool` = false, includeInternal: `bool` = false) where T : class

Returns the descendants of this node that are of type `T` or inherit from it, in tree order (each child before its own children), like `find_children()` with a type. With `recursive = false`, only direct children are checked. With `owned = true`, only nodes with an owner are checked and searched; the default `false` includes the nodes of instanced scenes.
