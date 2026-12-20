# FilesManifestValidation

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#99](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/99)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The result of [`FilesManifestServer.validate()`](Class-FilesManifestServer#validate).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [error](#error)<br>
&emsp;3.2\. [missing_files](#missing_files)<br>
&emsp;3.3\. [missing_folders](#missing_folders)<br>
&emsp;3.4\. [unknown_extensions](#unknown_extensions)<br>
&emsp;3.5\. [valid](#valid)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A `FilesManifestValidation` is returned by [`FilesManifestServer.validate()`](Class-FilesManifestServer#validate). It lists what is missing or unknown in one [FilesManifest](Class-FilesManifest): folders of [`FilesManifest.folder_paths`](Class-FilesManifest#folder_paths) and files of [`FilesManifest.file_paths`](Class-FilesManifest#file_paths) that do not exist, and extensions of [`FilesManifest.extensions`](Class-FilesManifest#extensions) that no resource loader recognizes. It is read-only after creation.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Error` | [error](#error) | `3` |
| 0.1.0 | `PackedStringArray` | [missing_files](#missing_files) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [missing_folders](#missing_folders) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [unknown_extensions](#unknown_extensions) | `PackedStringArray()` |
| 0.1.0 | `bool` | [valid](#valid) | `false` |

## Property Descriptions

### error
`Error` **error** = `3`
- `Error get_error()`

`OK` if nothing is missing or unknown. `ERR_FILE_NOT_FOUND` if `missing_folders` or `missing_files` is not empty, otherwise `ERR_FILE_UNRECOGNIZED` if `unknown_extensions` is not empty. `ERR_DOES_NOT_EXIST` if no manifest is registered under the given name.

### missing_files
`PackedStringArray` **missing_files** = `PackedStringArray()`
- `PackedStringArray get_missing_files()`

The entries of [`FilesManifest.file_paths`](Class-FilesManifest#file_paths) that do not exist, as written in the manifest.

### missing_folders
`PackedStringArray` **missing_folders** = `PackedStringArray()`
- `PackedStringArray get_missing_folders()`

The entries of [`FilesManifest.folder_paths`](Class-FilesManifest#folder_paths) that do not exist, as written in the manifest. [`FilesManifestServer.create_missing_folders()`](Class-FilesManifestServer#create_missing_folders) creates them.

### unknown_extensions
`PackedStringArray` **unknown_extensions** = `PackedStringArray()`
- `PackedStringArray get_unknown_extensions()`

The entries of [`FilesManifest.extensions`](Class-FilesManifest#extensions) that no resource loader recognizes. A multi-part extension such as `.tres.json` is known if its last part is.

### valid
`bool` **valid** = `false`
- `bool is_valid()`

`true` if `error` is `OK`.

## Example

**GDScript**
```gdscript
var validation := FilesManifestServer.validate("mods")
if validation.error == ERR_FILE_NOT_FOUND:
	FilesManifestServer.create_missing_folders("mods")
```

**C#**
```csharp
FilesManifestValidation validation = FilesManifestServer.Validate("mods");
if (validation.Error == Error.FileNotFound)
{
    FilesManifestServer.CreateMissingFolders("mods");
}
```

**C++ (GDExtension)**
```cpp
Ref<FilesManifestValidation> validation = FilesManifestServer::get_singleton()->validate("mods");
if (validation->get_error() == ERR_FILE_NOT_FOUND) {
	FilesManifestServer::get_singleton()->create_missing_folders("mods");
}
```

## Guides

- [Guide: File-Manifests](File-Manifests)
