# Specific errors

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

Your functions can fail for many reasons, and `Error` has a fitting value for each. This page starts with a crafting function of your own. Then it builds a save menu that tells the player why saving failed and what to do about it. Every name is explained in [[Class-GlobalScope]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Return a fitting error from your own function](#1-return-a-fitting-error-from-your-own-function)<br>
&emsp;3.2\. [2. Switch specific errors on](#2-switch-specific-errors-on)<br>
&emsp;3.3\. [3. Save and look at the cause](#3-save-and-look-at-the-cause)<br>
&emsp;3.4\. [4. Tell the player what to do](#4-tell-the-player-what-to-do)<br>
&emsp;3.5\. [5. Handle all causes in one branch](#5-handle-all-causes-in-one-branch)<br>
&emsp;3.6\. [6. Load a save from a newer version](#6-load-a-save-from-a-newer-version)<br>
&emsp;3.7\. [7. Delete a save folder](#7-delete-a-save-folder)<br>
&emsp;3.8\. [8. Find a free port for a server](#8-find-a-free-port-for-a-server)<br>
&emsp;3.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.10\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

The finished save menu:

![Four messages of a save menu, one for each cause](images/Specific-Errors/game-save-failed.png)

The script editor suggests the new errors next to the old ones.

![Script editor with the lists of general errors and file errors](images/Specific-Errors/script-editor-completion.png)

<!-- chapter 3: real screenshots instead of the sketches -->

## Data model and files

There are 31 errors for every situation and four for files and ports. Every new error belongs to a general one, for example:

| New error | General error |
|---|---|
| `ERR_FILE_DISK_FULL` | `ERR_FILE_CANT_WRITE` |
| `ERR_FILE_IS_DIRECTORY` | `ERR_FILE_CANT_OPEN` |
| `ERR_DIRECTORY_NOT_EMPTY` | `FAILED` |
| `ERR_PORT_IN_USE` | `ERR_ALREADY_IN_USE` |
| `ERR_CANCELED` | `ERR_SKIP` |
| `ERR_NOT_READY` | `ERR_UNAVAILABLE` |
| `ERR_NOT_ENOUGH`, `ERR_FULL`, `ERR_TOO_NEW` | `FAILED` |

Nothing is saved except one line in `project.godot`:

```ini
[application]

run/specific_errors=true
```

## Use it

### 1. Return a fitting error from your own function

A crafting function can fail for three reasons. `Error` has a value for each, so you need no own codes. This works in every project, without a setting.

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

The caller decides what the player reads:

```gdscript
func _on_craft_pressed() -> void:
	match craft_item():
		OK:
			message.text = "You made a chair."
		ERR_LOCKED:
			message.text = "You do not know this recipe yet."
		ERR_NOT_ENOUGH:
			message.text = "You need 3 wood."
		ERR_FULL:
			message.text = "Your inventory is full."
		var other:
			message.text = "That did not work."
			push_error("Crafting failed: ", error_string(other))
```

```csharp
private void OnCraftPressed()
{
    Error error = CraftItem();
    switch (error)
    {
        case Error.Ok:
            _message.Text = "You made a chair.";
            break;
        case Error.Locked:
            _message.Text = "You do not know this recipe yet.";
            break;
        case Error.NotEnough:
            _message.Text = "You need 3 wood.";
            break;
        case Error.Full:
            _message.Text = "Your inventory is full.";
            break;
        default:
            _message.Text = "That did not work.";
            GD.PushError($"Crafting failed: {error}");
            break;
    }
}
```

![Four messages of a crafting menu, one for each error](images/Specific-Errors/craft-item.png)

| You want to say | Take |
|---|---|
| Wait a moment | `ERR_NOT_READY` |
| You have that reward already | `ERR_ALREADY_DONE` |
| You stopped it | `ERR_CANCELED` |
| The sword must be repaired | `ERR_BROKEN` |
| You need the key | `ERR_MISSING` |
| No more than three towers | `ERR_LIMIT_REACHED` |
| Only the leader may do this | `ERR_FORBIDDEN` |

All values, and how similar ones differ, are in [[Class-GlobalScope]].

### 2. Switch specific errors on

From here on it is about functions of the engine. They name the exact cause only if a setting is on. A new project has it on already. In an older project, open **Project > Project Settings > Application > Run**, switch on **Specific Errors** and restart the editor.

![Project settings with the new switch](images/Specific-Errors/project-settings.png)

Before you do this in an older project, look for places that compare errors, such as `== ERR_FILE_CANT_OPEN`. They need a branch for the new errors. The table in [[Class-GlobalScope]] shows for each function what came before and what comes now.

### 3. Save and look at the cause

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

If you save a resource, `ResourceSaver.save()` returns the same errors. A compressed `.res` or `.scn` (`ResourceSaver.FLAG_COMPRESS`) gives `OK` also on a full disk.

### 4. Tell the player what to do

```gdscript
func explain(error: Error) -> String:
	match error:
		ERR_FILE_DISK_FULL:
			return "The disk is full. Free some space and try again."
		ERR_FILE_NO_PERMISSION:
			return "The game may not write to its folder."
		ERR_FILE_ALREADY_IN_USE:
			return "Another program uses the save file. Close it and try again."
		ERR_TOO_NEW:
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
        case Error.TooNew:
            return "This save was made with a newer version of the game.";
        default:
            GD.PushError($"Saving failed: {error}");
            return "Saving failed.";
    }
}
```

Always keep the last branch. Some systems cannot name the cause, then you get the general error.

### 5. Handle all causes in one branch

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

### 6. Load a save from a newer version

```gdscript
var result := ResourceLoader.load_result("user://save.tres")
if result.error == ERR_TOO_NEW:
	message.text = explain(result.error)  # The file is fine, do not delete it.
```

```csharp
ResourceLoadResult result = ResourceLoader.LoadResult(path: "user://save.tres");
if (result.Error == Error.TooNew)
{
    _message.Text = Explain(error: Error.TooNew);  // The file is fine, do not delete it.
}
```

"Newer" means the version of the engine's file format. For a version number of your own game, write it into the save, compare it yourself and return `ERR_TOO_NEW` from your own function.

### 7. Delete a save folder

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

### 8. Find a free port for a server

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
| Engine functions give only the general errors | the setting is off, or the editor was not restarted | step 2 |
| `error == ERR_SKIP` no longer notices a canceled load | with the setting on it is `ERR_CANCELED` | compare with `ERR_CANCELED`, or use `error_base(error) == ERR_SKIP` |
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

The crafting menu of step 1, and the save menu of this page, with a button "Try again" that calls `save_game()` once more.

## Further

- Windows is the only system that reports "file in use". Others let two programs write to one file.
- Web: files lie in memory first. A full browser storage is not reported. There are no servers.
- Errors with a message and a path: [[Load-Results]].
- Issue: [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

## Measurements

<!-- chapter 3: none planned -->
