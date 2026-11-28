# INI Dock

The **INI** dock edits an INI file (`.ini`, `.cfg`) as a table: the sections on the left, the keys of the selected section with their type and value on the right. It sits in the bottom panel next to the text editor, so the [Data File Inspector](Data-File-Inspector) stays the quick view and the dock is the place for real editing. The dock changes the file text line by line, so comments, blank lines and formatting stay; every edit shows up right away in the text editor of the same file, and **Ctrl+Z** brings back the exact text.

The examples use `ini/resources/game.ini` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/ini):

```ini
; Game settings
version=3

# Player
[player]
; display name
name="Ann"
speed = 4.5
lives=3
invincible=false
spawn=Vector2(10, 20)

[audio]
; volume 0..1
volume=0.8
muted=false
```

<!-- toc -->
**Contents**

1\. [Open the dock](#open-the-dock)<br>
2\. [Sections](#sections)<br>
3\. [Keys and typed values](#keys-and-typed-values)<br>
4\. [Text editor, undo and saving](#text-editor-undo-and-saving)<br>
5\. [Keyboard](#keyboard)<br>
6\. [The same edits from code](#the-same-edits-from-code)<br>
7\. [Platforms](#platforms)<br>
8\. [Further](#further)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## Open the dock

1. Double-click `game.ini` in the **FileSystem** dock. The text opens in the script editor and the Inspector shows the [data file view](Data-File-Inspector).
2. Click **Open in INI Dock** in the Inspector. The **INI** tab opens in the bottom panel.

![The editor with game.ini in the script editor, the Inspector with Open in INI Dock, and the INI dock below with the sections and the keys of player](images/INI-Dock/ini-dock-editor.png)

To open the dock on every double-click of an INI file, turn on the editor setting **Docks > INI Editor > Open on Double Click** (`docks/ini_editor/open_on_double_click`, off by default). The dock closes when another file is inspected; **Toggle INI Dock** in the bottom panel shortcuts reopens it.

## Sections

![The INI dock: sections (no section), player, audio, ui on the left; Key, Type and Value of player on the right](images/INI-Dock/ini-dock.png)

| Action | How |
|---|---|
| Select a section | Click it. `(no section)` holds the keys before the first `[section]` header. |
| Add a section | **Add Section** adds `new_section` and starts editing its name. |
| Rename a section | Double-click it or press **F2**, type, **Enter**. A name can't be empty, contain `]` or exist already; the status line says why. |
| Remove a section | **Remove Section** or **Delete** in the list removes it with all its keys. |

A new section has no keys yet; the dock still writes its header (`[network]`), and the table says how to go on:

![An empty section network: the table says The section "network" has no keys yet. Add one with Add Key.](images/INI-Dock/ini-dock-empty-section.png)

## Keys and typed values

| Column | Edit |
|---|---|
| **Key** | Double-click, type, **Enter**. The key keeps its position in the section. A key name can't be empty, contain `=`, or start with `;`, `#`, `[` or a quote (the line would be read as a comment, a header or a quoted name). |
| **Type** | Pick `bool`, `int`, `float`, `String`, `Vector2`, `Vector3`, `Color`, `Array` or `Dictionary`. The value is converted: `"5"` becomes `5`, `"Vector2(1, 2)"` becomes a `Vector2`. A conversion that loses the value says so in the status line (`Converted "abc" to 0.`); Ctrl+Z restores it. |
| **Value** | `bool` is a check box. `int` and `float` take numbers only; `String` takes any text; every other type takes [Variant syntax](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#class-globalscope-method-str-to-var) such as `[1, 2]` or `Color(1, 0, 0, 1)`. Text that is no valid value of the type is rejected: `"many" is not a valid int value.` |

**Add Key** adds `new_key` with an empty String to the selected section and starts editing its name; in an empty file it goes before the first section. **Remove Keys** or **Delete** removes the selected keys (several with **Ctrl**/**Shift**). The section stays, also without keys.

Files with plain values (`SerializerOptions.ini_value_style = INI_VALUE_STYLE_PLAIN`) store every value as text: the Type column shows `String` and can't be changed.

![An empty file: The file has no keys yet. Add a section or a key.](images/INI-Dock/ini-dock-empty-file.png)

## Text editor, undo and saving

- An edit in the dock is shown in the open text editor of the file at once (the tab is marked as changed). Text typed in the text editor is taken over by the dock before its next edit, so neither side overwrites the other.
- The dock edits the text of the file one line at a time: a new value replaces only the value after `=` (spaces around `=` stay), a renamed key or section keeps its line, a new key goes below the section's last key, a new section at the end of the file. Comments, blank lines and the order of sections and keys stay as they are.
- **Remove Section** removes the section's lines with the comments inside it; the comment lines above its header stay.
- While the text does not parse (for example `[player` without `]`), the dock does not edit and says where the error is: `Fix the INI text first (line 3): ...`.
- **Ctrl+Z** / **Ctrl+Y** undo and redo each edit: undo brings back the exact text, comments included. After undoing a rename or removal, the section is selected again.
- **Save** or **Ctrl+S** in the dock (the editor's Save Scene shortcut) saves the file once; the text editor tab is marked as saved, and the status line says `Saved "res://...".`

![After a dock edit, the text editor shows name="Cleo" and the dock the same values](images/INI-Dock/ini-dock-text-sync.png)

## Keyboard

| Key | In the section list | In the key table |
|---|---|---|
| **Enter** | Rename the section | Edit the selected cell (toggles a `bool`) |
| **F2** | Rename the section (not `(no section)`) | Rename the key |
| **Delete** | Remove the section | Remove the selected keys |
| **Ctrl+S** | Save | Save |
| **Arrow keys**, **Tab** | Move the selection; Tab moves to the next control | Move between rows and cells |

## The same edits from code

The dock uses the [INI](Class-INI) API; a script or tool does the same edits. A rename keeps the order by setting `data` to a copy:

**GDScript**

```gdscript
var ini: INI = load("res://424-feature-ini-dock/resources/game.ini")
ini.set_value("player", "lives", 5)

var copy: Dictionary = ini.data.duplicate(true)
var renamed := {}
for key in copy["player"]:
	renamed["walk_speed" if key == "speed" else key] = copy["player"][key]
copy["player"] = renamed
ini.data = copy
print(ini.get_section_keys("player"))  # name, walk_speed, lives, invincible, spawn
ResourceSaver.save(ini)
```

**C#**

```csharp
var ini = GD.Load<Ini>("res://424-feature-ini-dock/resources/game.ini");
ini.SetValue("player", "lives", 5);

var copy = ini.Data.AsGodotDictionary().Duplicate(true);
var renamed = new Godot.Collections.Dictionary();
var player = copy["player"].AsGodotDictionary();
foreach (var key in player.Keys)
{
    renamed[key.AsString() == "speed" ? "walk_speed" : key] = player[key];
}
copy["player"] = renamed;
ini.Data = copy;
GD.Print(ini.GetSectionKeys("player")); // name, walk_speed, lives, invincible, spawn
ResourceSaver.Save(ini);
```

**C++ (GDExtension)**

```cpp
Ref<INI> ini = ResourceLoader::get_singleton()->load("res://424-feature-ini-dock/resources/game.ini");
ini->set_value("player", "lives", 5);

Dictionary copy = Dictionary(ini->get_data()).duplicate(true);
Dictionary player = copy["player"];
Dictionary renamed;
Array keys = player.keys();
for (int64_t idx = 0; idx < keys.size(); idx++) {
	renamed[String(keys[idx]) == "speed" ? Variant("walk_speed") : keys[idx]] = player[keys[idx]];
}
copy["player"] = renamed;
ini->set_data(copy);
ResourceSaver::get_singleton()->save(ini);
```

## Platforms

The dock is part of the editor: Windows, Linux, macOS and the Android editor; the Web editor too (no threads, no own file access). Exported games are not affected; they read INI files with the [INI](INI) API on every platform.

## Further

- [INI](INI): the format, value styles, the `INI` resource.
- [Class-INI](Class-INI): every method.
- [Data File Inspector](Data-File-Inspector): the read-only view in the Inspector.
- [CSV](CSV): the CSV Table dock for CSV files.

Issue: #424

## Measurements

Windows 11, editor build `target=editor dev_build=no` (no .NET), 24 logical cores. Data set: an INI file with 1000 sections × 10 keys and a comment per section (13,001 lines, 148,683 bytes), open in the script editor and in the INI dock. Scenario `pt_424_measure` of the #424 playtest; 10 value edits of `section_999/key_5`, median.

| Step | Time |
|---|---|
| Open in INI Dock (first render) | 31.6 ms |
| Value edit: change the line, parse the new text, undo action | 35.9 ms |
| Next frame: text editor reload of the whole text, its re-parse, dock render | 313.1 ms |
| Undo (parse of the old text) | 7.4 ms |

Undo memory: each edit stores the old and the new text as Strings; consecutive edits share them (copy-on-write), so the history grows by about one file text per edit (~150 KB here). Before the review fix, each edit stored two deep copies of `data` and dropped the comments. The frame after an edit includes the text editor reloading and highlighting all 13,000 lines (not measured apart).
