# Images by Path

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#3047](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3047)

Your inventory slot should show the item from the save file, and the save file only knows `res://icons/sword.png`. A `RefTextureRect` takes this path and shows the image. This page builds the slot, saves it, and lets players bring their own icons. Every name is explained in [[Class-RefTextureRect]].

<!-- toc -->
**Contents**

1\. [The node in the editor](#the-node-in-the-editor)<br>
2\. [Show an item from a script](#show-an-item-from-a-script)<br>
3\. [Save and load the slot](#save-and-load-the-slot)<br>
4\. [Icons of the player](#icons-of-the-player)<br>
5\. [In an animation](#in-an-animation)<br>
6\. [In the exported game](#in-the-exported-game)<br>
7\. [When something goes wrong](#when-something-goes-wrong)<br>
8\. [Further](#further)
<!-- /toc -->

## The node in the editor

1. Add a **RefTextureRect** to your scene and name it `Icon`.
2. Drag `sword.png` from the FileSystem dock onto **Texture Path**, or pick it with the file button.

The sword is there at once, in **Texture** too. It also works the other way: drop another image on **Texture**, and **Texture Path** shows its path.

![Sketch of the Scene dock, the 2D view and the inspector: Texture Path holds the path of the sword, Texture and the 2D view show it](images/RefTextureRect/inspector-filled.png)

Undo brings back the image from before. If you place the scene in another scene and change the image there, the revert arrow brings back the image of the scene.

> [!NOTE]
> A gradient you make in **Texture** has no path until you save the scene, so **Texture Path** stays empty. Clicking into the empty field and out again does not remove the gradient. After saving, the field shows `res://hud.tscn::GradientTexture2D_<id>`, and emptying it removes the gradient.

## Show an item from a script

Set the path, and the image is there in the next line. If the path is wrong, the slot is empty and the Output names the path. Here the slot then shows a question mark:

**GDScript**
```gdscript
@onready var icon: RefTextureRect = $Icon

func show_item(path: String) -> void:
	icon.texture_path = path
	if path != "" and icon.texture == null: # wrong path
		icon.texture_path = "res://icons/unknown.png"

func clear_slot() -> void:
	icon.texture = null
```

**C#**
```csharp
private RefTextureRect _icon;

public override void _Ready()
{
    _icon = GetNode<RefTextureRect>(path: "Icon");
}

public void ShowItem(string path)
{
    _icon.TexturePath = path;
    if (path != "" && _icon.Texture == null) // wrong path
    {
        _icon.TexturePath = "res://icons/unknown.png";
    }
}

public void ClearSlot()
{
    _icon.Texture = null;
}
```

Ten slots with the same path share one image in memory.

![Sketch of the inspector before and after a wrong path: Texture Path and Texture are empty, the Output shows one error with the path](images/RefTextureRect/wrong-path.png)

> [!TIP]
> A big image stops the game for a moment while it loads. Load it before with [ResourceLoader](Class-ResourceLoader) and keep it in a variable, then setting the path takes no time.

## Save and load the slot

Read `texture_path` to save what the slot shows. An empty slot gives an empty path, and loading that empties the slot without an error.

**GDScript**
```gdscript
func save_slot() -> void:
	var save := ConfigFile.new()
	save.set_value("slot", "icon", icon.texture_path)
	save.save("user://save.cfg")

func load_slot() -> void:
	var save := ConfigFile.new()
	if save.load("user://save.cfg") == OK:
		show_item(save.get_value("slot", "icon", ""))
```

**C#**
```csharp
public void SaveSlot()
{
    var save = new ConfigFile();
    save.SetValue(section: "slot", key: "icon", value: _icon.TexturePath);
    save.Save(path: "user://save.cfg");
}

public void LoadSlot()
{
    var save = new ConfigFile();
    if (save.Load(path: "user://save.cfg") == Error.Ok)
    {
        ShowItem(path: save.GetValue(section: "slot", key: "icon", @default: "").AsString());
    }
}
```

> [!WARNING]
> If you rename or move an image in an update, old save files still hold the old path. The slot then shows the question mark, and `save_slot()` would save the path of the question mark: `texture_path` always belongs to the image you see.
>
> A path inside a scene file (`res://hud.tscn::...`) loads only while that scene is loaded, so do not save it.

## Icons of the player

A player puts `sword.png` into the folder `mods` of the [user data folder](User-Data-Folder). The path works like any other, without an import. Ask first whether the file is there, and take your own icon if not:

**GDScript**
```gdscript
func show_modded_item(item: String) -> void:
	var mod_path := "user://mods/%s.png" % item
	if FileAccess.file_exists(mod_path):
		show_item(mod_path)
	else:
		show_item("res://icons/%s.png" % item)
```

**C#**
```csharp
public void ShowModdedItem(string item)
{
    string modPath = $"user://mods/{item}.png";
    if (FileAccess.FileExists(path: modPath))
    {
        ShowItem(path: modPath);
    }
    else
    {
        ShowItem(path: $"res://icons/{item}.png");
    }
}
```

[Image files](Image-Files) lists the formats that work without an import.

If the player changes the file while the game runs, setting the same path again keeps the old image from the cache. This line reads the file again and renews the image in every slot that shows it:

**GDScript**
```gdscript
ResourceLoader.load("user://mods/sword.png", "", ResourceLoader.CACHE_MODE_REPLACE)
```

**C#**
```csharp
ResourceLoader.Load(path: "user://mods/sword.png", typeHint: "", cacheMode: ResourceLoader.CacheMode.Replace);
```

## In an animation

You can key **Texture Path** in an AnimationPlayer: the image switches at each key. Leave **Update Mode** of the track on **Discrete**, as the editor sets it. **Continuous** mixes the letters of two paths, and the Output fills with errors.

## In the exported game

Two things work in the editor and fail in the exported game:

- **The image is missing.** With **Export selected scenes (and dependencies)**, Godot does not see a path that stands only in a script or a save file. In **Project > Export > Resources**, take **Export all resources in the project**, or add `icons/*.png` to the filter for non-resource files.
- **Upper and lower case.** On Windows the editor finds `sword.png` also as `Sword.png`. The exported game does not. Write the path exactly like the file.

## When something goes wrong

| What you see | Why |
|---|---|
| `Cannot set texture_path: "res://icons/swrd.png" does not exist or is not a Texture2D.` | The path has a typo, or the file is a sound or a scene. |
| The slot is empty only in the exported game | See [In the exported game](#in-the-exported-game). |
| `texture_path = ""` does not remove a gradient | The gradient is not saved in a scene yet and has no path, so nothing changes. `texture = null` always works. |
| `texture_path` is not in the `.tscn` file | This is right. The scene saves `texture`, and the path comes from it. |

## Further

- Platforms: all, web too. On the web, files of the player are only in `user://`.
- Limits: it does not load in the background or from the internet.
- Related: [[Image-Files]], [[User-Data-Folder]]
- Issue: [#3047](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3047)
