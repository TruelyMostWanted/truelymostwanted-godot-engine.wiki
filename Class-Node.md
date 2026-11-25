# Node

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class for all scene objects.

> This page lists only what this engine adds to `Node`. Everything else is described in the official [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [C# additions](#c-additions)<br>
&emsp;3.1\. [GetChildren&lt;T&gt;](#getchildrenlttgt)<br>
&emsp;3.2\. [FindChildren&lt;T&gt;](#findchildrenlttgt)
<!-- /toc -->

## Description

This engine adds two generic C# methods that return the children of a type. In GDScript, use `find_children(pattern, type, recursive, owned)`; see the guide [Children of a Type](Children-of-a-Type).

## Tutorials

- [Guide: Children-of-a-Type](Children-of-a-Type)

## C# additions

### GetChildren&lt;T&gt;
`List<T>` **GetChildren&lt;T&gt;**(includeInternal: `bool` = false) where T : class

Returns the direct children of this node that are of type `T` or inherit from it, in the order of the scene tree. `T` can be any class or interface, also a C# class without `[GlobalClass]`. With `includeInternal`, internal children are included.

### FindChildren&lt;T&gt;
`List<T>` **FindChildren&lt;T&gt;**(recursive: `bool` = true, owned: `bool` = false, includeInternal: `bool` = false) where T : class

Returns the descendants of this node that are of type `T` or inherit from it, in tree order (each child before its own children), like `find_children()` with a type. With `recursive = false`, only direct children are checked. With `owned = true`, only nodes with an owner are checked and searched; the default `false` includes the nodes of instanced scenes.
