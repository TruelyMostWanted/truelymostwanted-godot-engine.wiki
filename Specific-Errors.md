# Specific errors

> **Status:** 🟡 Planned · Docs: [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) · Version: 0.4.0

Saving can fail for many reasons. This page builds a save menu that tells the player the reason and what to do about it. Every name is explained in [[Class-GlobalScope]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Switch specific errors on](#1-switch-specific-errors-on)<br>
&emsp;3.2\. [2. Save and look at the cause](#2-save-and-look-at-the-cause)<br>
&emsp;3.3\. [3. Tell the player what to do](#3-tell-the-player-what-to-do)<br>
&emsp;3.4\. [4. Handle all causes in one branch](#4-handle-all-causes-in-one-branch)<br>
&emsp;3.5\. [5. Load a save from a newer version](#5-load-a-save-from-a-newer-version)<br>
&emsp;3.6\. [6. Delete a save folder](#6-delete-a-save-folder)<br>
&emsp;3.7\. [7. Find a free port for a server](#7-find-a-free-port-for-a-server)<br>
&emsp;3.8\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.9\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

The finished menu:

![Four messages of a save menu, one for each cause](images/Specific-Errors/game-save-failed.png)

The script editor suggests the new errors next to the old ones.

![Script editor with the list of file errors](images/Specific-Errors/script-editor-completion.png)

<!-- chapter 3: real screenshots instead of the sketches -->

## Data model and files

Every specific error belongs to a general one:

| Specific error | General error |
|---|---|
| `ERR_FILE_DISK_FULL` | `ERR_FILE_CANT_WRITE` |
| `ERR_FILE_IS_DIRECTORY` | `ERR_FILE_CANT_OPEN` |
| `ERR_FILE_TOO_NEW` | `ERR_FILE_UNRECOGNIZED` |
| `ERR_DIRECTORY_NOT_EMPTY` | `FAILED` |
| `ERR_PORT_IN_USE` | `ERR_ALREADY_IN_USE` |

Nothing is saved except one line in `project.godot`:

```ini
[application]

run/specific_errors=true
```

## Use it

### 1. Switch specific errors on

A new project has them already. In an older project, open **Project > Project Settings > Application > Run**, switch on **Specific Errors** and restart the editor.

![Project settings with the new switch](images/Specific-Errors/project-settings.png)

Before you do this in an older project, look for places that compare errors, such as `== ERR_FILE_CANT_OPEN`. They need a branch for the new errors. The table in [[Class-GlobalScope]] shows for each function what came before and what comes now.

### 2. Save and look at the cause

`flush()` sends the data to the disk. Without it, a full disk shows up too late.

**GDScript**
```gdscript
func save_game(text: String) -> Error:
	var file := FileAccess.open("user://save.json", FileAccess.WRITE)
	if file == null:
		return FileAccess.get_open_error()
	file.store_string(text)
	file.flush()
	return file.get_error()
```

**C#**
```csharp
private Error SaveGame(string text)
{
    using FileAccess file = FileAccess.Open(path: "user://save.json", flags: FileAccess.ModeFlags.Write);
    if (file == null)
    {
        return FileAccess.GetOpenError();
    }
    file.StoreString(@string: text);
    file.Flush();
    return file.GetError();
}
```

If you save a resource, `ResourceSaver.save()` returns the same errors.

### 3. Tell the player what to do

```gdscript
func explain(error: Error) -> String:
	match error:
		ERR_FILE_DISK_FULL:
			return "The disk is full. Free some space and try again."
		ERR_FILE_NO_PERMISSION:
			return "The game may not write to its folder."
		ERR_FILE_ALREADY_IN_USE:
			return "Another program uses the save file. Close it and try again."
		ERR_FILE_TOO_NEW:
			return "This save was made with a newer version of the game."
		_:
			push_error("Saving failed: ", error_string(error))
			return "Saving failed."
```

```csharp
private string Explain(Error error)
{
    switch (error)
    {
        case Error.FileDiskFull:
            return "The disk is full. Free some space and try again.";
        case Error.FileNoPermission:
            return "The game may not write to its folder.";
        case Error.FileAlreadyInUse:
            return "Another program uses the save file. Close it and try again.";
        case Error.FileTooNew:
            return "This save was made with a newer version of the game.";
        default:
            GD.PushError($"Saving failed: {error}");
            return "Saving failed.";
    }
}
```

Always keep the last branch. Some systems cannot name the cause, then you get the general error.

### 4. Handle all causes in one branch

`error_base()` turns a specific error into its general one. Use it where the exact cause does not matter.

```gdscript
if error_base(error) == ERR_FILE_CANT_WRITE:
	print("Writing failed.")  # Also for a full disk.
```

```csharp
if (GD.ErrorBase(error: error) == Error.FileCantWrite)
{
    GD.Print("Writing failed.");  // Also for a full disk.
}
```

`ERR_FILE_NO_PERMISSION` and `ERR_FILE_ALREADY_IN_USE` have no general error. Name them next to `ERR_FILE_CANT_OPEN`.

### 5. Load a save from a newer version

```gdscript
var result := ResourceLoader.load_result("user://save.tres")
if result.error == ERR_FILE_TOO_NEW:
	message.text = explain(result.error)  # The file is fine, do not delete it.
```

```csharp
ResourceLoadResult result = ResourceLoader.LoadResult(path: "user://save.tres");
if (result.Error == Error.FileTooNew)
{
    _message.Text = Explain(error: Error.FileTooNew);  // The file is fine, do not delete it.
}
```

"Newer" means the version of the engine's file format. For a version number of your own game, write it into the save and compare it yourself.

### 6. Delete a save folder

```gdscript
if DirAccess.remove_absolute("user://saves/slot_1") == ERR_DIRECTORY_NOT_EMPTY:
	print("Delete the files in it first.")
```

```csharp
if (DirAccess.RemoveAbsolute(path: "user://saves/slot_1") == Error.DirectoryNotEmpty)
{
    GD.Print("Delete the files in it first.");
}
```

### 7. Find a free port for a server

```gdscript
var peer := ENetMultiplayerPeer.new()
var port := 7000
while port < 7010 and peer.create_server(port) == ERR_PORT_IN_USE:
	port += 1
```

```csharp
var peer = new ENetMultiplayerPeer();
int port = 7000;
while (port < 7010 && peer.CreateServer(port: port) == Error.PortInUse)
{
    port++;
}
```

### When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| Only the general errors come | the setting is off, or the editor was not restarted | step 1 |
| An add-on no longer reacts to an error | it compares with the old error | add a branch for the new error in the add-on, or switch the setting off |
| A full disk is not reported | the data is still in memory | call `flush()` before `get_error()` |
| "(invalid error code)" | the number is no error | look where it comes from |

### C++ (GDExtension)

The new values are in `Error` after you built your extension with this engine's `extension_api.json`. An older extension gets the same numbers. The general error is in the low 8 bits:

```cpp
int general = error & 255; // 269 becomes 13, ERR_FILE_CANT_WRITE.
```

## Example

<!-- chapter 3: link to the save menu in the test project -->

The save menu of this page, with a button "Try again" that calls `save_game()` once more.

## Further

- Windows is the only system that reports "file in use". Others let two programs write to one file.
- Web: files lie in memory first. A full browser storage is not reported. There are no servers.
- Errors with a message and a path: [[Load-Results]].
- Issue: [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

## Measurements

<!-- chapter 3: none planned -->
