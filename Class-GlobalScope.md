# @GlobalScope

> **Status:** 🟡 Planned · Contract: [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) · Version: 0.4.0

**Inherits:** none, global names of the engine

Values and functions that every script can use without a class name.

> This page lists only what this engine adds to `@GlobalScope`. Everything else is described in the official [@GlobalScope](https://docs.godotengine.org/en/stable/classes/class_@globalscope.html) class reference.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Error](#enum-error)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [error_base](#error_base)<br>
7\. [Decisions](#decisions)<br>
&emsp;7.1\. [How do I handle all write errors in one branch?](#how-do-i-handle-all-write-errors-in-one-branch)<br>
&emsp;7.2\. [Why does `ERR_FILE_NO_PERMISSION` have no general error?](#why-does-err_file_no_permission-have-no-general-error)<br>
&emsp;7.3\. [What does an extension get that was built for an older engine?](#what-does-an-extension-get-that-was-built-for-an-older-engine)<br>
&emsp;7.4\. [May I use my own numbers as an Error?](#may-i-use-my-own-numbers-as-an-error)
<!-- /toc -->

## Responsibility

- **Does:** names the exact cause of an error, and leads from it to its general error.
- **Does not:** carry a message, a line or a path. That is [DataResult](Class-DataResult), [ResourceLoadResult](Class-ResourceLoadResult) and [ResourceSaveResult](Class-ResourceSaveResult).
- **Used by:** every function that returns an `Error`, your script.
- **Data model:** the table of numbers in [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923).

## Description

Some errors have several causes. "Can't write file" can mean a full disk or a broken one. The values below name the cause. Each belongs to the general error with the same meaning.

Functions return them only if the project setting `application/run/specific_errors` is on. The setting is off in a project that does not have it yet, and on in a project made with this engine. A change counts from the next start. In the editor, `@tool` scripts follow the same setting.

**GDScript**
```gdscript
var file := FileAccess.open("user://save.json", FileAccess.WRITE)
if file == null:
	match FileAccess.get_open_error():
		ERR_FILE_NO_PERMISSION:
			print("The folder is protected.")
		ERR_FILE_ALREADY_IN_USE:
			print("Another program holds the file.")
		var other:
			print("Saving failed: ", error_string(other))
```

**C#**
```csharp
using FileAccess file = FileAccess.Open(path: "user://save.json", flags: FileAccess.ModeFlags.Write);
if (file == null)
{
    Error error = FileAccess.GetOpenError();
    GD.Print(error switch
    {
        Error.FileNoPermission => "The folder is protected.",
        Error.FileAlreadyInUse => "Another program holds the file.",
        _ => $"Saving failed: {error}",
    });
}
```

Which function returns what, with the setting on:

| Function | Cause | Error | Error with the setting off |
|---|---|---|---|
| `FileAccess.open()`, read with `get_open_error()` | the path is a folder | `ERR_FILE_IS_DIRECTORY` | `ERR_FILE_CANT_OPEN` |
| | no permission | `ERR_FILE_NO_PERMISSION` | `ERR_FILE_CANT_OPEN` |
| | another program holds the file (Windows) | `ERR_FILE_ALREADY_IN_USE` | `ERR_FILE_CANT_OPEN` |
| `FileAccess.get_error()` after `store_*()` and `flush()` | disk full | `ERR_FILE_DISK_FULL` | `ERR_FILE_CANT_WRITE` |
| `ResourceSaver.save()`, `save_result()` | each cause above | the same errors | `ERR_CANT_CREATE`, `ERR_FILE_CANT_OPEN` |
| `ResourceLoader.load_result()` | saved with a newer version | `ERR_FILE_TOO_NEW` | the error as before |
| `PCKPackage`, when it reads a pack | newer pack format | `ERR_FILE_TOO_NEW` | `ERR_FILE_UNRECOGNIZED` |
| `DirAccess.remove()`, `remove_absolute()` | the folder has content | `ERR_DIRECTORY_NOT_EMPTY` | `FAILED` |
| | nothing there | `ERR_FILE_NOT_FOUND` | `FAILED` |
| | no permission | `ERR_FILE_NO_PERMISSION` | `FAILED` |
| `TCPServer.listen()`, `WebSocketMultiplayerPeer.create_server()` | port taken | `ERR_PORT_IN_USE` | `ERR_ALREADY_IN_USE` |
| `UDPServer.listen()`, `PacketPeerUDP.bind()` | port taken | `ERR_PORT_IN_USE` | `ERR_UNAVAILABLE` |
| `ENetMultiplayerPeer.create_server()`, `ENetConnection.create_host_bound()` | port taken | `ERR_PORT_IN_USE` | `ERR_CANT_CREATE` |

The general error of a value is not always the error of the last column: `DirAccess.remove()` gave `FAILED` for everything. Code that compares with such an old error needs a new branch, or the setting off.

If the system does not name the cause, the error of the last column comes, also with the setting on. Writing is buffered: a full disk shows after `flush()`. On the web a full browser storage is not reported. All of this can be used from every thread.

## Tutorials

- [Specific errors](Specific-Errors)

## Methods

| Return | Signature |
|---|---|
| `int` | [error_base](#error_base)(error: `int`) |

## Enumerations

### enum Error

| Constant | Value | Description |
|---|---|---|
| `ERR_DIRECTORY_NOT_EMPTY` | 257 | The folder cannot be deleted because it has content. General error: `FAILED`. C#: `Error.DirectoryNotEmpty`. |
| `ERR_FILE_IS_DIRECTORY` | 268 | The path leads to a folder, not to a file. General error: `ERR_FILE_CANT_OPEN`. C#: `Error.FileIsDirectory`. |
| `ERR_FILE_DISK_FULL` | 269 | There is no space left on the disk, or the quota of the user is used up. General error: `ERR_FILE_CANT_WRITE`. C#: `Error.FileDiskFull`. |
| `ERR_FILE_TOO_NEW` | 271 | The file was saved with a newer version and cannot be read by this one. It is not broken. General error: `ERR_FILE_UNRECOGNIZED`. C#: `Error.FileTooNew`. |
| `ERR_PORT_IN_USE` | 278 | Another program, or another server of this game, uses the port. General error: `ERR_ALREADY_IN_USE`. C#: `Error.PortInUse`. |

`error_string()` gives a text for each of them, for example "File: Disk full".

## Method Descriptions

### error_base
`int` **error_base**(error: `int`)

Returns the general error of `error`. A general error returns itself, `OK` returns `OK`. It works the same with the setting on and off. It tells what kind of error it is, not what a function returned before. C#: `GD.ErrorBase(error)`, which takes and returns an `Error`.

On invalid input: a number that is no error returns `FAILED`, without a message. It never returns `OK` for anything but `OK`. A specific error that this engine does not know yet returns its general error.

```gdscript
print(error_base(ERR_FILE_DISK_FULL) == ERR_FILE_CANT_WRITE) # Prints true
print(error_base(ERR_BUSY) == ERR_BUSY)                      # Prints true
print(error_base(-5) == FAILED)                              # Prints true
```

## Decisions

### How do I handle all write errors in one branch?

With `error_base()`. The branch also catches causes that are added later.

```gdscript
match error_base(file.get_error()):
	ERR_FILE_CANT_WRITE:
		print("Writing failed.")
```

### Why does `ERR_FILE_NO_PERMISSION` have no general error?

It is one of Godot's own values and keeps its meaning. List it next to the general error.

```gdscript
match error_base(FileAccess.get_open_error()):
	ERR_FILE_CANT_OPEN, ERR_FILE_NO_PERMISSION, ERR_FILE_ALREADY_IN_USE:
		print("The file cannot be opened.")
```

### What does an extension get that was built for an older engine?

The same numbers. It can take the general error from the low 8 bits.

```cpp
int general = error & 255; // 269 becomes 13, ERR_FILE_CANT_WRITE.
```

### May I use my own numbers as an Error?

Better an own enum. `error_base()` gives `FAILED` for numbers it does not know.
