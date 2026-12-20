# ResourceFormatSaver

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#367](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/367)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

Saves a specific resource type to a file.

> This page lists only what this engine adds to `ResourceFormatSaver`. Everything else is described in the official [ResourceFormatSaver](https://docs.godotengine.org/en/stable/classes/class_resourceformatsaver.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [_get_recognized_extensions](#_get_recognized_extensions)<br>
&emsp;3.2\. [_recognize](#_recognize)<br>
&emsp;3.3\. [_recognize_path](#_recognize_path)<br>
&emsp;3.4\. [_save](#_save)<br>
&emsp;3.5\. [_set_uid](#_set_uid)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

The engine can save resources when you do it from the editor, or when you use the [ResourceSaver](Class-ResourceSaver) singleton. This is accomplished thanks to multiple `ResourceFormatSaver`s, each handling its own format and called automatically by the engine.

By default, Godot saves resources as `.tres` (text-based), `.res` (binary) or another built-in format, but you can choose to create your own format by extending this class. Be sure to respect the documented return types and values. You should give it a global class name with `class_name` for it to be registered. Like built-in ResourceFormatSavers, it will be called automatically when saving resources of its recognized type(s). You may also implement a [ResourceFormatLoader](Class-ResourceFormatLoader).

## Methods

| Version | Return | Signature |
|---|---|---|
| Godot | `PackedStringArray` | [_get_recognized_extensions](#_get_recognized_extensions)(resource: `Resource`) virtual const |
| Godot | `bool` | [_recognize](#_recognize)(resource: `Resource`) virtual const |
| Godot | `bool` | [_recognize_path](#_recognize_path)(resource: `Resource`, path: `String`) virtual const |
| Godot | `Error` | [_save](#_save)(resource: `Resource`, path: `String`, flags: `int`) virtual |
| Godot | `Error` | [_set_uid](#_set_uid)(path: `String`, uid: `int`) virtual |

## Method Descriptions

### _get_recognized_extensions
`PackedStringArray` **_get_recognized_extensions**(resource: `Resource`) virtual const

Returns the list of extensions available for saving the resource object, provided it is recognized (see `_recognize()`).

### _recognize
`bool` **_recognize**(resource: `Resource`) virtual const

Returns whether the given resource object can be saved by this saver.

### _recognize_path
`bool` **_recognize_path**(resource: `Resource`, path: `String`) virtual const

Returns `true` if this saver handles a given save path and `false` otherwise.

If this method is not implemented, the default behavior returns whether the path's extension is within the ones provided by `_get_recognized_extensions()`.

### _save
`Error` **_save**(resource: `Resource`, path: `String`, flags: `int`) virtual

Saves the given resource object to a file at the target `path`. `flags` is a bitmask composed with `ResourceSaver.SaverFlags` constants.

When [`ResourceSaver.save()`](Class-ResourceSaver#save) is called with `ResourceSaver.FLAG_CHANGE_PATH`, `Resource.resource_path` of `resource` already points to the target path while this method runs (unless another loaded resource holds that path).

Returns `OK` on success, or an `Error` constant in case of failure.

### _set_uid
`Error` **_set_uid**(path: `String`, uid: `int`) virtual

Sets a new UID for the resource at the given `path`. Returns `OK` on success, or an `Error` constant in case of failure.

## Guides

- No guide yet.
