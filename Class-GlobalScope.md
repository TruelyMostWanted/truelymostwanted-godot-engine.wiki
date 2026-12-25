# @GlobalScope

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

**Inherits:** none, global names of the engine

Values and functions that every script can use without a class name.

> This page lists only what this engine adds to `@GlobalScope`. Everything else is described in the official [@GlobalScope](https://docs.godotengine.org/en/stable/classes/class_@globalscope.html) class reference.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Error](#enum-error)<br>
5\. [What Applies When](#what-applies-when)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [error_base](#error_base)<br>
7\. [Decisions](#decisions)<br>
&emsp;7.1\. [How do I handle all write errors in one branch?](#how-do-i-handle-all-write-errors-in-one-branch)<br>
&emsp;7.2\. [Why does `ERR_FILE_NO_PERMISSION` have no general error?](#why-does-err_file_no_permission-have-no-general-error)<br>
&emsp;7.3\. [What does an extension get that was built for an older engine?](#what-does-an-extension-get-that-was-built-for-an-older-engine)<br>
&emsp;7.4\. [May I use my own numbers as an Error?](#may-i-use-my-own-numbers-as-an-error)<br>
&emsp;7.5\. [My script already has an own `ERR_FULL`. What now?](#my-script-already-has-an-own-err_full-what-now)<br>
&emsp;7.6\. [Does `ERR_FILE_DISK_FULL` belong to `ERR_FULL`?](#does-err_file_disk_full-belong-to-err_full)<br>
&emsp;7.7\. [Why is there no `SUCCESS` beside `OK`?](#why-is-there-no-success-beside-ok)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** has a fitting error for every situation, names the exact cause, and leads from it to its general error.
- **Does not:** carry a message, a line or a path. That is [DataResult](Class-DataResult), [ResourceLoadResult](Class-ResourceLoadResult) and [ResourceSaveResult](Class-ResourceSaveResult).
- **Used by:** every function that returns an `Error`, your script.
- **Data model:** the table of numbers in [#1158](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1158).

## Description

`Error` has a word for every usual situation, so your own functions need no own codes. Return the value that fits, in every project: see [Example](#example).

- It also names exact causes. "Can't write file" can mean a full disk or a broken one, `ERR_FILE_DISK_FULL` says which.
- Each new value belongs to a general error, one of Godot's old values: [error_base](#error_base).
- Functions of the engine return exact causes only if the project setting `application/run/specific_errors` is on: [What Applies When](#what-applies-when).
- All of this can be used from every thread.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `int` | [error_base](#error_base)(error: `int`) |

## Enumerations

### enum Error

**State**

| Version | Constant | Value | When to use it | General error | C# |
|---|---|---|---|---|---|
| 0.4.0 | `ERR_NOT_READY` | 258 | It will work soon without any help, for example while a level still loads. | `ERR_UNAVAILABLE` | `Error.NotReady` |
| 0.4.0 | `ERR_NOT_STARTED` | 514 | It must be started first, for example a quest or a timer. | `ERR_UNAVAILABLE` | `Error.NotStarted` |
| 0.4.0 | `ERR_ALREADY_RUNNING` | 300 | The same thing was started before and still runs. | `ERR_BUSY` | `Error.AlreadyRunning` |
| 0.4.0 | `ERR_ALREADY_DONE` | 513 | It can happen only once and has happened, for example a reward that was picked up. | `FAILED` | `Error.AlreadyDone` |
| 0.4.0 | `ERR_INVALID_STATE` | 769 | The call does not fit to what is going on, for example attacking while dead. | `FAILED` | `Error.InvalidState` |
| 0.4.0 | `ERR_DISABLED` | 770 | Somebody switched it off. It can be switched on again. | `ERR_UNAVAILABLE` | `Error.Disabled` |
| 0.4.0 | `ERR_CLOSED` | 1026 | It was open and is not any more, for example a shop, a file or a connection. | `ERR_UNAVAILABLE` | `Error.Closed` |

**Flow**

| Version | Constant | Value | When to use it | General error | C# |
|---|---|---|---|---|---|
| 0.4.0 | `ERR_CANCELED` | 301 | The player or the code stopped it on purpose. | `ERR_SKIP` | `Error.Canceled` |
| 0.4.0 | `ERR_INTERRUPTED` | 1025 | Something from outside stopped it, for example a hit while casting. | `FAILED` | `Error.Interrupted` |
| 0.4.0 | `ERR_REJECTED` | 1281 | The other side said no, for example to a trade. | `FAILED` | `Error.Rejected` |
| 0.4.0 | `ERR_CONFLICT` | 1537 | Two things are fine alone, but not together, for example two changes to the same entry. | `FAILED` | `Error.Conflict` |

**Data and things**

| Version | Constant | Value | When to use it | General error | C# |
|---|---|---|---|---|---|
| 0.4.0 | `ERR_INCOMPLETE` | 286 | A part is not there yet, for example an empty field in a form. | `ERR_INVALID_DATA` | `Error.Incomplete` |
| 0.4.0 | `ERR_BROKEN` | 1793 | A thing does not work any more until it is repaired, for example a sword. | `FAILED` | `Error.Broken` |
| 0.4.0 | `ERR_EMPTY` | 2049 | The container is there, but nothing is in it. | `FAILED` | `Error.Empty` |
| 0.4.0 | `ERR_MISSING` | 289 | Something that is needed is not there, for example the key for a door. | `ERR_DOES_NOT_EXIST` | `Error.Missing` |
| 0.4.0 | `ERR_EXPIRED` | 1282 | Its time is over, for example an offer or a login. | `ERR_UNAVAILABLE` | `Error.Expired` |
| 0.4.0 | `ERR_OUTDATED` | 2305 | It is too old, for example a client that needs an update. | `FAILED` | `Error.Outdated` |
| 0.4.0 | `ERR_TOO_NEW` | 2561 | It was made with a newer version and cannot be read by this one. It is not broken. | `FAILED` | `Error.TooNew` |
| 0.4.0 | `ERR_DUPLICATE` | 288 | The same entry is there twice, for example a card in a deck. | `ERR_ALREADY_EXISTS` | `Error.Duplicate` |

**Amount and size**

| Version | Constant | Value | When to use it | General error | C# |
|---|---|---|---|---|---|
| 0.4.0 | `ERR_FULL` | 2817 | There is no room left, for example in the inventory. | `FAILED` | `Error.Full` |
| 0.4.0 | `ERR_LIMIT_REACHED` | 3073 | A rule allows no more, for example three towers per player. | `FAILED` | `Error.LimitReached` |
| 0.4.0 | `ERR_NOT_ENOUGH` | 3329 | There is too little of it, also if it is zero, for example gold or material. | `FAILED` | `Error.NotEnough` |
| 0.4.0 | `ERR_TOO_SMALL` | 261 | A size, number or text is below the minimum. | `ERR_PARAMETER_RANGE_ERROR` | `Error.TooSmall` |
| 0.4.0 | `ERR_TOO_LARGE` | 517 | A size, number or text is above the maximum. | `ERR_PARAMETER_RANGE_ERROR` | `Error.TooLarge` |

**Permission**

| Version | Constant | Value | When to use it | General error | C# |
|---|---|---|---|---|---|
| 0.4.0 | `ERR_FORBIDDEN` | 260 | It is known who asks, but this one may not do it. | `ERR_UNAUTHORIZED` | `Error.Forbidden` |
| 0.4.0 | `ERR_READ_ONLY` | 279 | It can be read, but not changed. | `ERR_LOCKED` | `Error.ReadOnly` |

**Ability**

| Version | Constant | Value | When to use it | General error | C# |
|---|---|---|---|---|---|
| 0.4.0 | `ERR_NOT_SUPPORTED` | 1538 | It can never work here, for example on this platform or device. | `ERR_UNAVAILABLE` | `Error.NotSupported` |
| 0.4.0 | `ERR_NOT_IMPLEMENTED` | 1794 | The code for it is not written yet. | `ERR_UNAVAILABLE` | `Error.NotImplemented` |
| 0.4.0 | `ERR_INCOMPATIBLE` | 3585 | Two things do not fit to each other, for example a mod and the game. | `FAILED` | `Error.Incompatible` |

**Input**

| Version | Constant | Value | When to use it | General error | C# |
|---|---|---|---|---|---|
| 0.4.0 | `ERR_WRONG_TYPE` | 287 | The value is of another type, for example a text in place of a number. | `ERR_INVALID_PARAMETER` | `Error.WrongType` |
| 0.4.0 | `ERR_WRONG_FORMAT` | 543 | The type is right, but it is written in another way, for example a date. | `ERR_INVALID_PARAMETER` | `Error.WrongFormat` |

**Files and ports**

| Version | Constant | Value | When to use it | General error | C# |
|---|---|---|---|---|---|
| 0.4.0 | `ERR_DIRECTORY_NOT_EMPTY` | 257 | The folder cannot be deleted because it has content. | `FAILED` | `Error.DirectoryNotEmpty` |
| 0.4.0 | `ERR_FILE_IS_DIRECTORY` | 268 | The path leads to a folder, not to a file. | `ERR_FILE_CANT_OPEN` | `Error.FileIsDirectory` |
| 0.4.0 | `ERR_FILE_DISK_FULL` | 269 | There is no space left on the disk, or the quota of the user is used up. | `ERR_FILE_CANT_WRITE` | `Error.FileDiskFull` |
| 0.4.0 | `ERR_PORT_IN_USE` | 278 | Another program, or another server of this game, uses the port. | `ERR_ALREADY_IN_USE` | `Error.PortInUse` |

Similar errors side by side, with Godot's old ones:

| Situation | Which error |
|---|---|
| It does not work now | `ERR_UNAVAILABLE` (old): you cannot say more<br>`ERR_NOT_READY`: wait, it comes by itself<br>`ERR_NOT_STARTED`: start it first<br>`ERR_UNCONFIGURED` (old): set it up first<br>`ERR_DISABLED`: somebody switched it off<br>`ERR_NOT_SUPPORTED`: it never works here<br>`ERR_NOT_IMPLEMENTED`: nobody wrote it yet |
| It runs or is taken | `ERR_BUSY` (old): it does something else, try later<br>`ERR_ALREADY_RUNNING`: exactly this runs already<br>`ERR_ALREADY_DONE`: it ran and cannot run again<br>`ERR_ALREADY_IN_USE` (old): somebody else holds it |
| Something is not there | `ERR_DOES_NOT_EXIST` (old): what you asked for exists nowhere<br>`ERR_MISSING`: a thing that is needed is absent<br>`ERR_EMPTY`: the container exists, with nothing in it<br>`ERR_NOT_ENOUGH`: too little of it, also if it is zero |
| It is damaged | `ERR_FILE_CORRUPT` (old): the content of a file is damaged<br>`ERR_BROKEN`: a thing must be repaired<br>`ERR_INCOMPLETE`: what is there is fine, the rest is missing<br>`ERR_INVALID_DATA` (old): everything is there, but it makes no sense |
| It is not allowed | `ERR_UNAUTHORIZED` (old): log in first<br>`ERR_FORBIDDEN`: logged in, but not allowed<br>`ERR_LOCKED` (old): locked for now, can be unlocked<br>`ERR_READ_ONLY`: looking is fine, changing is not |
| It is there already | `ERR_ALREADY_EXISTS` (old): a new thing would get a name that is taken<br>`ERR_DUPLICATE`: one entry is there twice<br>`ERR_CONFLICT`: two different things cannot go together |
| No room | `ERR_CANT_CREATE` (old): creating failed, the cause is not known<br>`ERR_OUT_OF_MEMORY` (old): the memory of the computer<br>`ERR_FULL`: a container of the game<br>`ERR_LIMIT_REACHED`: a rule, although there is room |
| It did not finish | `ERR_SKIP` (old): left out, nothing is wrong, go on with the next<br>`ERR_CANCELED`: stopped on purpose<br>`ERR_INTERRUPTED`: stopped from outside<br>`ERR_REJECTED`: the other side said no |
| The input is wrong | `ERR_INVALID_PARAMETER` (old): wrong in another way<br>`ERR_WRONG_TYPE`: text in place of a number<br>`ERR_WRONG_FORMAT`: right type, written in another way<br>`ERR_TOO_SMALL`: below the minimum<br>`ERR_TOO_LARGE`: above the maximum |
| Time and version | `ERR_TIMEOUT` (old): waited too long for an answer<br>`ERR_EXPIRED`: its own time is over<br>`ERR_OUTDATED`: too old<br>`ERR_TOO_NEW`: newer than this game knows<br>`ERR_INCOMPATIBLE`: does not fit, whatever the age |

`error_string()` gives a text for each of them: the name in plain words, for example "Not enough" or "File: Disk full". A number that is no error gives "(invalid error code)", also in the `error_message` of a [ResourceLoadResult](Class-ResourceLoadResult) or [ResourceSaveResult](Class-ResourceSaveResult), where it was "Unknown error" before.

## What Applies When

The project setting `application/run/specific_errors` decides what the functions of the engine return:

- It is off in a project that does not have it yet, and on in a project made with this engine.
- It does not touch what your own functions return.
- A change counts from the next start.
- In the editor, `@tool` scripts follow the same setting.

Which function returns what, with the setting on:

| Function | Cause | Error | Error with the setting off |
|---|---|---|---|
| `FileAccess.open()`, read with `get_open_error()` | the path is a folder | `ERR_FILE_IS_DIRECTORY` | `ERR_FILE_CANT_OPEN` |
| | no permission | `ERR_FILE_NO_PERMISSION` | `ERR_FILE_CANT_OPEN` |
| | another program holds the file (Windows) | `ERR_FILE_ALREADY_IN_USE` | `ERR_FILE_CANT_OPEN` |
| `FileAccess.get_error()` after `store_*()` and `flush()` | disk full | `ERR_FILE_DISK_FULL` | `ERR_FILE_CANT_WRITE` |
| `ResourceSaver.save()`, `save_result()` | each cause above | the same errors | `ERR_CANT_CREATE`, `ERR_FILE_CANT_OPEN` |
| `ResourceLoader.load_result()` | saved with a newer version | `ERR_TOO_NEW` | the error as before |
| `PCKPackage`, when it reads a pack | newer pack format | `ERR_TOO_NEW` | `ERR_FILE_UNRECOGNIZED` |
| `DirAccess.remove()`, `remove_absolute()` | the folder has content | `ERR_DIRECTORY_NOT_EMPTY` | `FAILED` |
| | nothing there | `ERR_FILE_NOT_FOUND` | `FAILED` |
| | no permission | `ERR_FILE_NO_PERMISSION` | `FAILED` |
| `TCPServer.listen()`, `HTTPServer.listen()`, `WebSocketMultiplayerPeer.create_server()` | port taken | `ERR_PORT_IN_USE` | `ERR_ALREADY_IN_USE` |
| `UDPServer.listen()`, `PacketPeerUDP.bind()` | port taken | `ERR_PORT_IN_USE` | `ERR_UNAVAILABLE` |
| `ENetMultiplayerPeer.create_server()`, `ENetConnection.create_host_bound()` | port taken | `ERR_PORT_IN_USE` | `ERR_CANT_CREATE` |
| `HTTPServer.listen()` | this server already listens | `ERR_ALREADY_RUNNING` | `ERR_ALREADY_IN_USE` |
| `HTTPServerResponse.set_header()`, `add_header()` | the answer was already sent | `ERR_ALREADY_DONE` | `ERR_ALREADY_IN_USE` |
| `HTTPServerResponse.send()`, `send_text()`, `send_json()`, `send_file()` | the answer was already sent | `ERR_ALREADY_DONE` | `ERR_UNAVAILABLE` |
| | the connection is gone | `ERR_CLOSED` | `ERR_UNAVAILABLE` |
| `SQLiteSerializer`, when it writes | the database is read-only | `ERR_READ_ONLY` | `ERR_FILE_CANT_WRITE` |
| `SaveRequest`, `DataTableContainer.load_finished`, `DataTableView`, `TransitionScreen.load_failed` | canceled | `ERR_CANCELED` | `ERR_SKIP` |
| `TransitionScreen.load_failed` | loading the scene never started | `ERR_NOT_STARTED` | `ERR_SKIP` |

- The general error of a value is not always the error of the last column: `DirAccess.remove()` gave `FAILED` for everything. Code that compares with such an old error needs a new branch, or the setting off.
- If the system does not name the cause, the error of the last column comes, also with the setting on.
- Writing is buffered: a full disk shows after `flush()`.
- With `ResourceSaver.save()`, a compressed `.res` or `.scn` (`FLAG_COMPRESS`) gives `OK` also on a full disk.
- On the web a full browser storage is not reported.

## Method Descriptions

### error_base

`int` **error_base**(error: `int`)

Returns the general error of `error`. A general error returns itself, `OK` returns `OK`. It works the same with the setting on and off. It tells what kind of error it is, not what a function returned before. C#: `GD.ErrorBase(error)`, which takes and returns an `Error`.

On invalid input: a number that is no error returns `FAILED`, without a message. It never returns `OK` for anything but `OK`. A specific error that this engine does not know yet returns its general error.

```gdscript
print(error_base(ERR_FILE_DISK_FULL) == ERR_FILE_CANT_WRITE) # Prints true
print(error_base(ERR_CANCELED) == ERR_SKIP)                  # Prints true
print(error_base(ERR_FULL) == FAILED)                        # Prints true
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

You rarely need them, there is a value for every usual situation. If none fits, use an own enum as the return type: `error_base()` gives `FAILED` for numbers it does not know.

### My script already has an own `ERR_FULL`. What now?

Nothing changes, your own name wins in your script. It is a different number than the global one. An own function `error_base()` is different: the global one hides it. Rename yours or call `self.error_base()`.

```gdscript
const ERR_FULL = 100

func _ready() -> void:
	print(ERR_FULL) # Prints 100
```

### Does `ERR_FILE_DISK_FULL` belong to `ERR_FULL`?

No. The general error is always one of Godot's old values. The same is true for `ERR_DIRECTORY_NOT_EMPTY` and `ERR_EMPTY`.

```gdscript
print(error_base(ERR_FILE_DISK_FULL) == ERR_FILE_CANT_WRITE) # Prints true
```

### Why is there no `SUCCESS` beside `OK`?

Two words for one thing. A second success that is not 0 would also count as an error here:

```gdscript
var error := craft_item()
if error:
	print("Not crafted: ", error_string(error))
```

## Example

**GDScript**
```gdscript
func craft_item() -> Error:
	if not recipe_unlocked:
		return ERR_LOCKED
	if wood < 3:
		return ERR_NOT_ENOUGH
	if items.size() >= 10:
		return ERR_FULL
	wood -= 3
	items.append("chair")
	return OK
```

**C#**
```csharp
private Error CraftItem()
{
    if (!_recipeUnlocked)
    {
        return Error.Locked;
    }
    if (_wood < 3)
    {
        return Error.NotEnough;
    }
    if (_items.Count >= 10)
    {
        return Error.Full;
    }
    _wood -= 3;
    _items.Add(item: "chair");
    return Error.Ok;
}
```

The exact cause of a file that cannot be opened:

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

## Guides

- [Specific errors](Specific-Errors)
