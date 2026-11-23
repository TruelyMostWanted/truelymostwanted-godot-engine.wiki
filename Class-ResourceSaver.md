# ResourceSaver

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A singleton for saving resource files.

> This page lists only what this engine changes in `ResourceSaver`. Everything else is described in the official [ResourceSaver](https://docs.godotengine.org/en/stable/classes/class_resourcesaver.html) class reference.

## Description

This engine adds no methods to `ResourceSaver`. It removes the limit of 64 registered `ResourceFormatSaver`s: `add_resource_format_saver()` accepts any number of savers, from GDScript, C# and GDExtension. The lookup order stays the same (a saver added with `at_front = true` wins, otherwise the first matching saver wins). Savers can be added and removed while other threads save resources.

## Tutorials

- [Guide: 02-refactoring-resource-format-limits](02-refactoring-resource-format-limits)

## Properties

None added.

## Methods

None added.
