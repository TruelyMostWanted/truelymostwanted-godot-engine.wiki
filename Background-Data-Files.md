# Load and save large data files in the background

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)

Load 100,000 items behind a progress bar, save without a stall, and open a large table in the editor. Every name is explained in [[Class-LoadRequest]]. Related: [[Load-Requests]], [[Large-Data-Tables]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Load with a progress bar](#1-load-with-a-progress-bar)<br>
&emsp;3.2\. [2. Show an error](#2-show-an-error)<br>
&emsp;3.3\. [3. Cancel](#3-cancel)<br>
&emsp;3.4\. [4. Finish sooner behind a loading screen](#4-finish-sooner-behind-a-loading-screen)<br>
&emsp;3.5\. [5. Save while the game goes on](#5-save-while-the-game-goes-on)<br>
&emsp;3.6\. [6. Open a large table in the editor](#6-open-a-large-table-in-the-editor)<br>
&emsp;3.7\. [7. Open the text anyway](#7-open-the-text-anyway)<br>
&emsp;3.8\. [8. Change the size limit](#8-change-the-size-limit)<br>
&emsp;3.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.10\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

In the game, as a loading screen and a small sign while it saves:

![Loading screen with a progress bar and Cancel, saving sign, message after an error](images/Background-Data-Files/game-loading.png)

In the editor, the Tables dock shows a large file page by page:

![Tables dock with a large CSV file and the page bar](images/Background-Data-Files/tables-dock-pages.png)

<!-- chapter 3: real screenshots instead of the sketches -->

## Data model and files

The example uses one file, `user://items.json`, and one class:

```json
[
  { "id": 1, "name": "Sword", "price": 12 },
  { "id": 2, "name": "Shield", "price": 9 }
]
```

**GDScript**
```gdscript
class_name Item
extends Resource

@export var id: int
@export var name: String
@export var price: int
```

**C#**
```csharp
[GlobalClass]
public partial class Item : Resource
{
    [Export] public int Id { get; set; }
    [Export] public string Name { get; set; }
    [Export] public int Price { get; set; }
}
```

While a save runs there is also `user://items.json.tmp`. It replaces the old file at the end. If the game is killed before that, the old file is still whole, and the next save overwrites the rest.

## Use it

### 1. Load with a progress bar

The call returns at once. `items` stays empty until `finished`, then it holds all of them.

**GDScript**
```gdscript
var items: Array[Item] = []
var request: LoadRequest

func load_items() -> void:
	request = JSONDeserializer.request_deserialize_from_file_into("user://items.json", items)
	request.changed.connect(func(): $Bar.value = request.get_ratio())
	request.finished.connect(_on_loaded)
	request.failed.connect(_on_failed)
```

**C#**
```csharp
private Godot.Collections.Array<Item> _items = new();
private LoadRequest _request;

private void LoadItems()
{
    _request = JsonDeserializer.RequestDeserializeFromFileInto(path: "user://items.json", target: _items);
    _request.Changed += () => GetNode<ProgressBar>(path: "Bar").Value = _request.GetRatio();
    _request.Finished += OnLoaded;
    _request.Failed += OnFailed;
}
```

Set `max_value` of the bar to 1. All other formats have the same call, such as `CSVDeserializer.request_deserialize_from_file_into()`.

### 2. Show an error

A broken or missing file leaves `items` as it was.

**GDScript**
```gdscript
func _on_failed(_error: Error) -> void:
	var result := request.get_result()
	$Message.text = "Line %d: %s" % [result.get_error_line(), result.get_error_message()]
```

**C#**
```csharp
private void OnFailed(Error error)
{
    DataResult result = _request.GetResult();
    GetNode<Label>(path: "Message").Text = $"Line {result.GetErrorLine()}: {result.GetErrorMessage()}";
}
```

`await request.finished` waits forever if the load fails or is cancelled. Connect both signals instead.

### 3. Cancel

`items` stays as it was. Neither `finished` nor `failed` comes.

**GDScript**
```gdscript
func _on_cancel_pressed() -> void:
	request.cancel()
	$Bar.hide()
```

**C#**
```csharp
private void OnCancelPressed()
{
    _request.Cancel();
    GetNode<ProgressBar>(path: "Bar").Hide();
}
```

A load goes on when you change the scene. To stop it with the scene, call `cancel()` in `_exit_tree()`.

### 4. Finish sooner behind a loading screen

Objects are built for at most 8 ms per frame, so the game stays smooth. Behind a loading screen a load may take more.

**GDScript**
```gdscript
request.frame_budget_msec = 30
```

**C#**
```csharp
_request.FrameBudgetMsec = 30;
```

### 5. Save while the game goes on

The file shows the moment of the call. What changes afterwards is not in it.

**GDScript**
```gdscript
func save_items() -> void:
	var save := JSONSerializer.request_serialize_to_file("user://items.json", items)
	$Saving.show()
	save.finished.connect($Saving.hide)
	save.failed.connect(func(_error): $Message.text = save.get_result().get_error_message())
```

**C#**
```csharp
private void SaveItems()
{
    LoadRequest save = JsonSerializer.RequestSerializeToFile(path: "user://items.json", value: _items);
    var saving = GetNode<Control>(path: "Saving");
    saving.Show();
    save.Finished += saving.Hide;
    save.Failed += error => GetNode<Label>(path: "Message").Text = save.GetResult().GetErrorMessage();
}
```

- Save twice quickly: the second save waits and then runs by itself. The newest state ends up in the file.
- Cancelled or failed: the old file is still there.
- Quit during a save: the engine waits until the file is written.

### 6. Open a large table in the editor

1. Click a CSV or JSON file above 4 MiB. The Tables dock shows the first 1000 rows at once and counts the rest.
2. Use the arrows of the page bar, or type a page number.
3. Click a column title to sort, or type into the filter. Both work on the whole file.
4. Switch to Edit Mode to change cells, add or remove rows. `Ctrl + S` saves, all other rows keep their text (CSV and JSON). A Parquet file is paged the same way, at any size. Its Save writes the whole file again, and a file with a column the engine cannot read stays view only ([#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)).

![Tables dock while it counts, sorts, saves and after an error](images/Background-Data-Files/tables-dock-states.png)

Columns of such a file cannot be added, renamed or removed.

### 7. Open the text anyway

The Script tab shows a notice instead of a large text. **Open as text anyway** loads all of it, which can take some seconds.

![Notice in the Script tab](images/Background-Data-Files/script-tab-notice.png)

### 8. Change the size limit

Editor Settings, Data Files: one number per format, see [[Class-EditorSettings]].

![Editor Settings, Data Files](images/Background-Data-Files/editor-settings.png)

### When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| `items` is empty after the call | the load still runs | use it in `finished` |
| `ERR_INVALID_DATA`, "does not fit the type" | a converter returns an object of another class than the target holds | return the class of the target; the target keeps its old values |
| `ERR_BUSY` from `serialize_to_file()` | a background save writes the same file | use `request_serialize_to_file()`, it waits |
| The bar stays at 0, then jumps | a YAML, TOML, INI or XML file is read in one piece | use JSON, CSV or binary for large data |
| `ERR_BUSY` from a call on a SQLite database | a load or save holds the database | wait for `finished` or `failed` |
| A CSV error names a column | the file has this column name twice | rename one of them |
| A hint says that the file holds a list | the target is one object | load into a list |
| A save to `res://` fails | it is read-only in an exported game | save to `user://` |

![Debugger with the errors of a load and a save](images/Background-Data-Files/debugger-errors.png)

### C++ (GDExtension)

<!-- chapter 3: example -->

## Example

<!-- chapter 3: folder of the test project -->

A loading screen with a bar and a Cancel button, then a shop that saves after every sale.

## Further

- Desktop, Android and iOS read and write on a worker thread. An app that goes into the background still finishes its save.
- **Web:** no threads, small steps on the main thread, files only in `user://`. A large YAML, TOML, INI or XML file stops the frame for a moment. Use JSON, CSV or binary files there.
- INI: text with one record, read with a type, gives that object. Without a type you get dictionaries.
- Several things behind one bar: `add_request()` of [[Class-LoadRequest]].
- Class pages: [[Class-LoadRequest]], [[Class-DataTableView]], [[Class-EditorSettings]].
- Issue: [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)

## Measurements

<!-- chapter 3: longest frame, peak memory, pause at the start of a save, as Expected | Measured -->
