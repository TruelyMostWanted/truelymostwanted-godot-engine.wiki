# Color-Tokens

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938)

A color token is a name such as `ink` with a color for light, dark and high contrast. This page builds a map with a menu: the map is drawn in a script, the trees are a MultiMesh, the river is a shader. One click of the player turns all of it dark. Every name is explained in [[Class-ColorTokens]], [[Class-ColorTokenServer]] and [[Class-ColorTokenTheme]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Create the colors](#1-create-the-colors)<br>
&emsp;3.2\. [2. Draw with a name](#2-draw-with-a-name)<br>
&emsp;3.3\. [3. Color trees, a river and the background](#3-color-trees-a-river-and-the-background)<br>
&emsp;3.4\. [4. Let the player choose](#4-let-the-player-choose)<br>
&emsp;3.5\. [5. Let the menu follow](#5-let-the-menu-follow)<br>
&emsp;3.6\. [6. Support high contrast](#6-support-high-contrast)<br>
&emsp;3.7\. [7. Save the choice](#7-save-the-choice)<br>
&emsp;3.8\. [8. Use another palette](#8-use-another-palette)<br>
&emsp;3.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.10\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

The same game in light, dark and high contrast:

![Sketch of the game in three looks: map, trees, river and menu change together](images/Color-Tokens/game-looks.png)

The colors are in **Project > Project Settings > Colors**:

![Sketch of the tab Colors: the resource, the preview and a table with one row per name](images/Color-Tokens/project-settings-colors.png)

<!-- chapter 3: screenshot images/Color-Tokens/colors-tab.png -->

## Data model and files

The colors are one file, `res://theme/color_tokens.tres`:

```
light = Dictionary[StringName, Color]({
&"ink": Color(0.231, 0.184, 0.125, 1),
&"paper": Color(0.957, 0.925, 0.847, 1),
&"water": Color(0.561, 0.757, 0.851, 1)
})
dark = Dictionary[StringName, Color]({
&"ink": Color(0.851, 0.812, 0.722, 1),
&"paper": Color(0.137, 0.149, 0.169, 1),
&"water": Color(0.173, 0.353, 0.451, 1)
})
```

There are 24 common names, such as `text`, `surface`, `accent` and `problem`. They always have a color. The list is in [Class-ColorTokens](Class-ColorTokens#description).

## Use it

### 1. Create the colors

1. Open **Project > Project Settings > Colors** and click **Create Resource with Defaults**. Save it as `res://theme/color_tokens.tres`. It has the common names.
2. Type `ink` into **New name** and click **Add**. Choose a color for **Light** and one for **Dark**. Do the same for `paper` and `water`.
3. Leave **High Contrast** on **Automatic**, or choose colors there too.
4. Click a look next to **Preview**. The open scenes show it, nothing is saved.

A double click renames a name, the trash can removes it. If you remove a common name, its default color comes back.

### 2. Draw with a name

Ask for the color when you draw, and draw again when the colors change:

**GDScript**
```gdscript
# map.gd
@tool  # shows the preview in the editor
extends Node2D

func _ready() -> void:
	ColorTokenServer.tokens_changed.connect(queue_redraw)

func _draw() -> void:
	draw_rect(Rect2(0, 0, 640, 360), ColorTokenServer.get_color(&"paper"))
	draw_dashed_line(Vector2(40, 300), Vector2(600, 60), ColorTokenServer.get_color(&"ink"), 3.0)
```

**C#**
```csharp
// Map.cs
using Godot;

[Tool]  // shows the preview in the editor
public partial class Map : Node2D
{
    public override void _EnterTree() => ColorTokenServer.Singleton.TokensChanged += QueueRedraw;

    public override void _ExitTree() => ColorTokenServer.Singleton.TokensChanged -= QueueRedraw;

    public override void _Draw()
    {
        DrawRect(rect: new Rect2(x: 0, y: 0, width: 640, height: 360), color: ColorTokenServer.GetColor(token: "paper"));
        DrawDashedLine(from: new Vector2(x: 40, y: 300), to: new Vector2(x: 600, y: 60), color: ColorTokenServer.GetColor(token: "ink"), width: 3.0f);
    }
}
```

Never put the color into a `const` or a variable that is set once. It would stay the same.

### 3. Color trees, a river and the background

Things that are not drawn again need the new color once. Do it at the start and on each change:

**GDScript**
```gdscript
# trees.gd, the MultiMesh has use_colors on
extends MultiMeshInstance2D

func _ready() -> void:
	ColorTokenServer.tokens_changed.connect(update_colors)
	update_colors()

func update_colors() -> void:
	var color := ColorTokenServer.get_color(&"ok")
	for i in multimesh.instance_count:
		multimesh.set_instance_color(i, color)
	RenderingServer.set_default_clear_color(ColorTokenServer.get_color(&"background"))
```

**C#**
```csharp
// Trees.cs, the MultiMesh has UseColors on
using Godot;

public partial class Trees : MultiMeshInstance2D
{
    public override void _EnterTree() => ColorTokenServer.Singleton.TokensChanged += UpdateColors;

    public override void _ExitTree() => ColorTokenServer.Singleton.TokensChanged -= UpdateColors;

    public override void _Ready() => UpdateColors();

    private void UpdateColors()
    {
        Color color = ColorTokenServer.GetColor(token: "ok");
        for (int i = 0; i < Multimesh.InstanceCount; i++)
        {
            Multimesh.SetInstanceColor(instance: i, color: color);
        }
        RenderingServer.SetDefaultClearColor(color: ColorTokenServer.GetColor(token: "background"));
    }
}
```

The last line colors the area where the game draws nothing.

A shader needs no script. Every name is there with the prefix `token_`:

```glsl
// river.gdshader
shader_type canvas_item;

global uniform vec4 token_water : source_color;

void fragment() {
	COLOR = token_water;
}
```

To swap a picture, ask `is_dark()`:

```gdscript
logo.texture = logo_dark if ColorTokenServer.is_dark() else logo_light
```

```csharp
logo.Texture = ColorTokenServer.IsDark() ? logoDark : logoLight;
```

### 4. Let the player choose

Without any code, the game follows the system, on the web the browser. For a choice in the menu, add an `OptionButton` with the entries **As the system**, **Light** and **Dark**, in this order:

```gdscript
# look.gd
extends OptionButton

func _ready() -> void:
	selected = ColorTokenServer.mode
	item_selected.connect(_on_item_selected)

func _on_item_selected(index: int) -> void:
	ColorTokenServer.mode = index as ColorTokenServer.Mode
```

```csharp
// Look.cs
using Godot;

public partial class Look : OptionButton
{
    public override void _Ready()
    {
        Selected = (int)ColorTokenServer.Mode;
        ItemSelected += (index) => ColorTokenServer.Mode = (ColorTokenServer.ModeEnum)index;
    }
}
```

If the system does not tell its choice, the project setting `gui/colors/default_mode` decides. **System** means dark then.

### 5. Let the menu follow

1. In the FileSystem dock, create a new resource `ColorTokenTheme` and save it as `res://theme/game_theme.tres`.
2. If you have a theme, put it into **Source**. It stays as it is.
3. Set **Project Settings > GUI > Theme > Custom** to `res://theme/game_theme.tres` and restart the editor.

Buttons, panels, fields and their icons now use the common names. Colors that your theme sets stay. To let one of them follow, click **Add Link** and choose the type, the item and the name:

![Sketch of the inspector: source, built-in links, three own links, the lists to choose from, and two wrong links](images/Color-Tokens/inspector-color-token-theme.png)

The same in a script:

```gdscript
var theme: ColorTokenTheme = load("res://theme/game_theme.tres")
theme.set_color_link("DangerButton/styles/normal:bg_color", &"problem")
theme.set_color_link("MapLabel/colors/font_color", &"ink")
```

```csharp
var theme = GD.Load<ColorTokenTheme>(path: "res://theme/game_theme.tres");
theme.SetColorLink(path: "DangerButton/styles/normal:bg_color", token: "problem");
theme.SetColorLink(path: "MapLabel/colors/font_color", token: "ink");
```

`DangerButton` and `MapLabel` are type variations of your theme. A control of your own works the same way: give it theme items and link them.

### 6. Support high contrast

You have nothing to do. If the player turns on high contrast in the [accessibility settings](Accessibility-Settings), map and menu get the colors of that scheme. `mode` does not count then.

- A common name on **Automatic** takes the color of the scheme.
- Your own name on **Automatic** keeps its light or dark color. Give `ink` and `paper` colors for high contrast, so the map is as clear as the menu.
- A color that you choose for a common name is used in the menu too.

```gdscript
AccessibilitySettingsServer.set_color_scheme(AccessibilitySettingsServer.COLOR_SCHEME_HIGH_CONTRAST_DARK)
print(ColorTokenServer.get_color(&"text"))  # (1.0, 1.0, 1.0, 1.0)
```

```csharp
AccessibilitySettingsServer.SetColorScheme(scheme: AccessibilitySettingsServer.ColorScheme.HighContrastDark);
GD.Print(ColorTokenServer.GetColor(token: "text"));  // (1, 1, 1, 1)
```

### 7. Save the choice

The choice belongs to the settings of your game, next to volume and difficulty. If you have no [settings server](Settings-Servers) yet, this is a whole one:

```gdscript
# game_settings_resource.gd
class_name GameSettingsResource
extends Settings

@export_enum("System", "Light", "Dark") var look := 0
```

```gdscript
# game_settings.gd, listed in Project Settings > Settings > General > Custom Servers
extends SettingsServer

func _get_domain() -> StringName:
	return &"game"

func _create_settings() -> Resource:
	return GameSettingsResource.new()

func _apply(settings: Resource, names: PackedStringArray) -> void:
	if "look" in names:
		ColorTokenServer.mode = settings.look
```

```csharp
// GameSettingsResource.cs
using Godot;

[GlobalClass]
public partial class GameSettingsResource : Settings
{
    [Export(hint: PropertyHint.Enum, hintString: "System,Light,Dark")]
    public int Look { get; set; }
}
```

```csharp
// GameSettings.cs, listed in Project Settings > Settings > General > Custom Servers
using System;
using Godot;

public partial class GameSettings : SettingsServer
{
    public override StringName _GetDomain() => "game";

    public override Resource _CreateSettings() => new GameSettingsResource();

    public override void _Apply(Resource settings, string[] names)
    {
        if (Array.IndexOf(array: names, value: "Look") >= 0)
        {
            ColorTokenServer.Mode = (ColorTokenServer.ModeEnum)((GameSettingsResource)settings).Look;
        }
    }
}
```

In the menu of step 4, change the setting instead of `mode`. It is saved and is back before the first scene is shown:

```gdscript
func _on_item_selected(index: int) -> void:
	SettingsServerManager.get_server(&"game").set_value(&"look", index)
```

```csharp
ItemSelected += (index) => SettingsServerManager.GetServer(domain: "game").SetValue(name: "Look", value: index);
```

### 8. Use another palette

For color-blind players, a season or a level, make a second resource and set it. This one changes two names and keeps the rest:

```gdscript
var blue_orange: ColorTokens = ColorTokenServer.tokens.duplicate()
for appearance in [ColorTokens.APPEARANCE_LIGHT, ColorTokens.APPEARANCE_DARK]:
	blue_orange.set_color(&"ok", appearance, Color("0072b2"))
	blue_orange.set_color(&"problem", appearance, Color("e07b00"))
ColorTokenServer.tokens = blue_orange
```

```csharp
var blueOrange = (ColorTokens)ColorTokenServer.Tokens.Duplicate();
foreach (var appearance in new[] { ColorTokens.Appearance.Light, ColorTokens.Appearance.Dark })
{
    blueOrange.SetColor(token: "ok", appearance: appearance, color: new Color(code: "0072b2"));
    blueOrange.SetColor(token: "problem", appearance: appearance, color: new Color(code: "e07b00"));
}
ColorTokenServer.Tokens = blueOrange;
```

Everything changes at the end of the frame. The signal `colorblind_mode_changed` of `AccessibilitySettingsServer` tells you when the player wants it.

### When something goes wrong

![Sketch of a wrong name: a magenta road in the game, the warning in the output and the marked line in the shader editor](images/Color-Tokens/wrong-names.png)

| What you see | Why | What to do |
|---|---|---|
| Magenta in the game and one warning | No token has this name | Correct the name, or add it in **Colors** |
| `cannot load "res://theme/color_tokens.tres"` | The file was moved or deleted | Choose it again in **Colors** |
| A color does not change with the look | It is in a `const`, or nobody listens to `tokens_changed` | Ask in `_draw()`, connect the signal |
| A part of the menu does not change | Your theme or the node sets this color | Add a link, or remove the fixed color |
| The theme editor does not show the links | It edits the theme in **Source** | Links are in the inspector of the `ColorTokenTheme` |
| `Global uniform 'token_watr' does not exist` | A wrong name in the shader | Correct it, the prefix is `token_` |
| `mode` changes nothing | High contrast is on | Turn it off in the accessibility settings |

### C++ (GDExtension)

A GDExtension asks the same way, through the singleton:

```cpp
#include <godot_cpp/classes/color_token_server.hpp>

void Map::_ready() {
	ColorTokenServer::get_singleton()->connect("tokens_changed", Callable(this, "queue_redraw"));
}

void Map::_draw() {
	draw_rect(Rect2(0, 0, 640, 360), ColorTokenServer::get_singleton()->get_color("paper"));
}
```

## Example

The game of this page as a small project, in GDScript and C#: a map with 5000 trees, the river, a road and the menu. Its list **Look** has a fourth entry, **High contrast**, which counts for this run only. The project is not published yet.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web. On Linux the desktop has to tell its color choice.
- Fixed colors such as `Color.RED` and `Colors.Red` stay as they are.
- The class pages: [ColorTokens](Class-ColorTokens), [ColorTokenServer](Class-ColorTokenServer), [ColorTokenTheme](Class-ColorTokenTheme), and the [planned changes of AccessibilitySettingsServer](Class-AccessibilitySettingsServer#planned-changes).
- Issue: [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938)

## Measurements

Editor build, Windows 11, RTX 3080, median of 5 runs, 2026-12-23.

| Case | Expected | Measured |
|---|---|---|
| Switch the look of 1000 buttons, compared with a swap of the theme | at most 1.5 times | 0.97 times |
