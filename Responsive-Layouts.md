# Responsive Layouts

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

One menu for every screen: a row on a desktop, a column on a phone, and nothing under the notch. This page builds a title screen with four buttons, and an inventory with one container inside another. Every name is explained in [[Class-ResponsiveContainer]], [[Class-ResponsiveRule]] and [[Class-SafeAreaContainer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Choose the limit](#1-choose-the-limit)<br>
&emsp;4.2\. [2. Build the column for the phone](#2-build-the-column-for-the-phone)<br>
&emsp;4.3\. [3. Add a rule for the row](#3-add-a-rule-for-the-row)<br>
&emsp;4.4\. [4. Look at every layout](#4-look-at-every-layout)<br>
&emsp;4.5\. [5. Stay away from the notch](#5-stay-away-from-the-notch)<br>
&emsp;4.6\. [6. Use one rule in several menus](#6-use-one-rule-in-several-menus)<br>
&emsp;4.7\. [7. Do more when the layout changes](#7-do-more-when-the-layout-changes)<br>
&emsp;4.8\. [8. Use it in a small place](#8-use-it-in-a-small-place)<br>
&emsp;4.9\. [9. Put one inside another](#9-put-one-inside-another)<br>
&emsp;4.10\. [10. Test sizes you do not have](#10-test-sizes-you-do-not-have)<br>
&emsp;4.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.12\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| A row on wide screens, a column on narrow ones | `ResponsiveContainer` |
| Two areas that each adapt to their own room | One `ResponsiveContainer` inside another, see step 9 |
| Cards of the same size that fill the lines | [[Class-FlexContainer]] with `wrap`, no rules needed |
| Content away from the notch | `SafeAreaContainer` |
| Larger text and buttons on a phone | `Window.content_scale_factor` |
| Two completely different screens | Two scenes |

## Where you see it

![Sketch of the menu on a desktop, a tablet and a phone](images/Responsive-Layouts/menu-desktop-tablet-phone.png)

<!-- chapter 3: screenshots title-desktop.png and title-phone.png -->

## Data model and files

- `title_screen.tscn`:
  - `TitleScreen` (Control) with the script below
    - `Background` (TextureRect)
    - `Safe` (SafeAreaContainer)
      - `Column` (VBoxContainer)
        - `Logo` (TextureRect)
        - `Menu` (ResponsiveContainer) with the buttons `NewGame`, `Continue`, `Settings`, `Quit`
- `inventory.tscn`, for step 9:
  - `Inventory` (Control)
    - `Layout` (ResponsiveContainer)
      - `Cards` (FlexContainer) with one button per item
      - `Details` (ResponsiveContainer)
        - `Picture` (TextureRect)
        - `Text` (Label)
- `wide.tres`: a `ResponsiveRule` that several menus share.

## Use it

### 1. Choose the limit

A rule can ask for a width or for an aspect ratio. Which one sees a phone depends on Display, Window, Stretch in the project settings. These are the widths in a project with 1152 x 648 pixels:

| Stretch mode | Desktop 1920 x 1080 | Upright phone 1080 x 2400 | Take |
|---|---|---|---|
| `canvas_items`, aspect `expand` | 1152 | 1152 | `min_aspect_ratio`, because the width is the same |
| `disabled`, with the scale of the screen | 1920 | about 411 | `min_width` or `min_aspect_ratio` |

For the second row, set the scale once when the game starts. Otherwise everything is tiny on a phone:

**GDScript**
```gdscript
get_window().content_scale_factor = DisplayServer.screen_get_scale()
```

**C#**
```csharp
GetWindow().ContentScaleFactor = DisplayServer.ScreenGetScale();
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/display_server.hpp> and <godot_cpp/classes/window.hpp>.
get_window()->set_content_scale_factor(DisplayServer::get_singleton()->screen_get_scale());
```

The title screen uses the aspect ratio, so it works with both.

### 2. Build the column for the phone

1. Add the nodes from above. Set `TitleScreen`, `Background` and `Safe` to "Full Rect".
2. Set `direction` of `Menu` to Column and `gap` to 8. These values count when no rule applies.
3. Give the buttons a `custom_minimum_size` of 100 x 44, so a finger hits them. In the row they stand in the middle, in the column they are as wide as it.

### 3. Add a rule for the row

1. Add an element to `rules` and make a new `ResponsiveRule`.
2. Set `min_aspect_ratio` to 1.0, `justify` to Center and `gap` to 16. `direction` is Row already.
3. Set `resource_name` to "Wide".

![Sketch of the rules in the inspector and of the layouts below them](images/Responsive-Layouts/inspector-rules.png)

The same in code:

**GDScript**
```gdscript
var wide := ResponsiveRule.new()
wide.resource_name = "Wide"
wide.min_aspect_ratio = 1.0
wide.justify = FlexContainer.JUSTIFY_CENTER
wide.gap = 16
$Safe/Column/Menu.rules = [wide] as Array[ResponsiveRule]
```

**C#**
```csharp
var wide = new ResponsiveRule();
wide.ResourceName = "Wide";
wide.MinAspectRatio = 1.0f;
wide.Justify = FlexContainer.JustifyMode.Center;
wide.Gap = 16;
GetNode<ResponsiveContainer>(path: "Safe/Column/Menu").Rules = new Godot.Collections.Array<ResponsiveRule> { wide };
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/class_db_singleton.hpp> and <godot_cpp/classes/resource.hpp>.
Ref<Resource> wide(ClassDBSingleton::get_singleton()->instantiate("ResponsiveRule"));
wide->set_name("Wide");
wide->set("min_aspect_ratio", 1.0);
wide->set("justify", 1); // FlexContainer.JUSTIFY_CENTER
wide->set("gap", 16);

Node *menu = get_node<Node>("Safe/Column/Menu");
Array rules = menu->get("rules"); // Already has the type of the list.
rules.push_back(wide);
menu->set("rules", rules);
```

### 4. Look at every layout

The inspector shows one picture per layout below the rules, and how wide the content is. The layout in use has a blue frame. You do not have to start the game.

To see the real buttons, start the game and drag the edge of the window. Make it higher than wide, and the row becomes a column.

![Sketch of the states: above and below the limit, long text, sidebar, scroll bar](images/Responsive-Layouts/layout-states.png)

If a translation is too long for the row, the column comes too. No button is cut off.

### 5. Stay away from the notch

`Safe` does it already. `Background` is outside, so it fills the whole screen.

1. Open the project settings, Debug, Safe Area. Set "Test Margins" to 90, 0, 0, 40.
2. Select `Safe`. The 2D editor shows the covered part striped, and the menu has moved.
3. Start the game. It keeps the same distance. An exported game ignores the setting and asks the phone.

![Sketch of the test notch in the 2D editor, the setting and the warnings](images/Responsive-Layouts/editor-safe-area.png)

![Sketch of a phone with a notch, without and with the container](images/Responsive-Layouts/phone-notch.png)

A list that may scroll under the bar at the bottom switches that side off:

**GDScript**
```gdscript
$Safe.safe_sides &= ~SafeAreaContainer.SAFE_SIDE_BOTTOM
```

**C#**
```csharp
GetNode<SafeAreaContainer>(path: "Safe").SafeSides &= ~SafeAreaContainer.SafeSide.Bottom;
```

**C++ (GDExtension)**
```cpp
Node *safe = get_node<Node>("Safe");
safe->set("safe_sides", int64_t(safe->get("safe_sides")) & ~8); // SAFE_SIDE_BOTTOM
```

### 6. Use one rule in several menus

Click the arrow next to the rule, choose "Save As" and name it `wide.tres`. Load it in the rules of the other menus. If you change the limit in the file, all menus follow.

### 7. Do more when the layout changes

A rule only places the children. Everything else is one line in a script, for example a logo that hides on a phone:

**GDScript**
```gdscript
extends Control

func _ready() -> void:
	$Safe/Column/Menu.rule_changed.connect(_on_rule_changed)

func _on_rule_changed(rule: ResponsiveRule) -> void:
	$Safe/Column/Logo.visible = rule != null
```

**C#**
```csharp
using Godot;

public partial class TitleScreen : Control
{
    private ResponsiveContainer _menu;

    public override void _Ready()
    {
        _menu = GetNode<ResponsiveContainer>(path: "Safe/Column/Menu");
        _menu.RuleChanged += OnRuleChanged;
    }

    public override void _ExitTree()
    {
        _menu.RuleChanged -= OnRuleChanged;
    }

    private void OnRuleChanged(ResponsiveRule rule)
    {
        GetNode<Control>(path: "Safe/Column/Logo").Visible = rule != null;
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/control.hpp>
#include <godot_cpp/classes/resource.hpp>

using namespace godot;

class TitleScreen : public Control {
	GDCLASS(TitleScreen, Control)

	void on_rule_changed(const Ref<Resource> &rule) {
		get_node<Control>("Safe/Column/Logo")->set_visible(rule.is_valid());
	}

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		get_node<Node>("Safe/Column/Menu")->connect("rule_changed", callable_mp(this, &TitleScreen::on_rule_changed));
	}
};
```

On an upright phone no rule applies at the start, so no signal comes. Hide the logo in the scene, then both cases are right.

### 8. Use it in a small place

`min_width` looks at the container, not at the window. Put the list of tools into a sidebar with 160 pixels and give it a rule from 400. It stays a column, also on a large screen. If the player drags the sidebar wider, it becomes a row.

### 9. Put one inside another

An inventory has cards and the details of one item. On a desktop the details stand next to the cards, on a phone below them. Each container decides for itself, so you can nest them in any order.

![Sketch of the inventory, wide, in between and narrow, and without Expand](images/Responsive-Layouts/inventory-nested.png)

1. Add the nodes of `inventory.tscn` from above. Set `Layout` to "Full Rect", with a distance of 16 on each side.
2. `Layout`: set `direction` to Column, `gap` to 16, and load `wide.tres` into its rules.
3. `Cards`: set `wrap` to Wrap and `gap` and `line_gap` to 8. Each card has a `custom_minimum_size` of 96 x 96.
4. `Details`: set `direction` to Column and `gap` to 8, and add a rule with a `min_width` of 420, `align_items` on Start and `gap` 8. Start keeps the picture from growing as high as the window. The picture is 128 x 128, the text has `autowrap_mode` on Word.
5. Switch on "Expand" in the horizontal size of `Cards`, `Details` and `Text`. In a row, a child without it gets no more than the width it needs. The cards would stand one below the other, and the details would stay narrow.

The main part in code:

**GDScript**
```gdscript
$Layout.rules = [preload("res://wide.tres")] as Array[ResponsiveRule]
$Layout/Cards.wrap = FlexContainer.WRAP_WRAP
$Layout/Cards.size_flags_horizontal = Control.SIZE_EXPAND_FILL

var beside := ResponsiveRule.new()
beside.resource_name = "Beside"
beside.min_width = 420
beside.align_items = FlexContainer.ALIGN_START
beside.gap = 8
$Layout/Details.rules = [beside] as Array[ResponsiveRule]
$Layout/Details.size_flags_horizontal = Control.SIZE_EXPAND_FILL
```

**C#**
```csharp
var wide = GD.Load<ResponsiveRule>(path: "res://wide.tres");
GetNode<ResponsiveContainer>(path: "Layout").Rules = new Godot.Collections.Array<ResponsiveRule> { wide };

var cards = GetNode<FlexContainer>(path: "Layout/Cards");
cards.Wrap = FlexContainer.WrapMode.Wrap;
cards.SizeFlagsHorizontal = Control.SizeFlags.ExpandFill;

var beside = new ResponsiveRule();
beside.ResourceName = "Beside";
beside.MinWidth = 420;
beside.AlignItems = FlexContainer.AlignMode.Start;
beside.Gap = 8;

var details = GetNode<ResponsiveContainer>(path: "Layout/Details");
details.Rules = new Godot.Collections.Array<ResponsiveRule> { beside };
details.SizeFlagsHorizontal = Control.SizeFlags.ExpandFill;
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/class_db_singleton.hpp>, <godot_cpp/classes/control.hpp>,
// <godot_cpp/classes/resource.hpp> and <godot_cpp/classes/resource_loader.hpp>.
Control *layout = get_node<Control>("Layout");
Array outer_rules = layout->get("rules"); // Already has the type of the list.
outer_rules.push_back(ResourceLoader::get_singleton()->load("res://wide.tres"));
layout->set("rules", outer_rules);

Control *cards = get_node<Control>("Layout/Cards");
cards->set("wrap", 1); // FlexContainer.WRAP_WRAP
cards->set_h_size_flags(Control::SIZE_EXPAND_FILL);

Ref<Resource> beside(ClassDBSingleton::get_singleton()->instantiate("ResponsiveRule"));
beside->set_name("Beside");
beside->set("min_width", 420);
beside->set("align_items", 0); // FlexContainer.ALIGN_START
beside->set("gap", 8);

Control *details = get_node<Control>("Layout/Details");
Array inner_rules = details->get("rules");
inner_rules.push_back(beside);
details->set("rules", inner_rules);
details->set_h_size_flags(Control::SIZE_EXPAND_FILL);
```

This is what you get, on the phone with the scale from step 1:

| Window | Cards and details | Width of `Details` | Picture and text |
|---|---|---|---|
| 1152 x 648 | side by side | 568 | side by side |
| 800 x 600 | side by side | 392 | below each other |
| 411 x 914 | below each other | 379 | below each other |

Use `min_width` for the inner container. An aspect ratio looks at the window, so it is the same inside and outside. With the same limit both would change together, even if the details are still narrow.

In a project with the stretch mode `canvas_items`, an upright phone is 1152 wide. There the details get the whole width, and picture and text stand side by side.

### 10. Test sizes you do not have

`find_rule()` answers for any size, without changing the screen:

**GDScript**
```gdscript
var menu: ResponsiveContainer = $Safe/Column/Menu
print(menu.find_rule(1152, 1.78).resource_name) # Wide
print(menu.find_rule(1152, 0.45)) # <null>, the column
```

**C#**
```csharp
var menu = GetNode<ResponsiveContainer>(path: "Safe/Column/Menu");
GD.Print(menu.FindRule(width: 1152, aspectRatio: 1.78f).ResourceName); // Wide
GD.Print(menu.FindRule(width: 1152, aspectRatio: 0.45f) == null); // True, the column
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/variant/utility_functions.hpp>.
Node *menu = get_node<Node>("Safe/Column/Menu");
Ref<Resource> wide(menu->call("find_rule", 1152, 1.78));
UtilityFunctions::print(wide->get_name()); // Wide
```

### When something goes wrong

| What you see | Why |
|---|---|
| On the phone it is still a row | The stretch mode keeps the width. Use `min_aspect_ratio`, see step 1. |
| It is always a column | The content needs more room than there is. The inspector shows how much. |
| Always a column, with a warning in the scene dock | The container is only as wide as its content. Set its horizontal size to Fill. |
| Inside a row it keeps the narrow layout, without a warning | It gets only the width it needs. Switch on "Expand" too, see step 9. |
| "The smallest width of a rule cannot be negative: -600. Nothing changed." | A typo. The old value stays. |
| Buttons are very high in the column | `flex_basis` is a height there. Use `custom_minimum_size`. |
| No distance to the notch in the browser | The browser does not report it. |

![Sketch of the completion in the script editor and of the errors](images/Responsive-Layouts/script-and-messages.png)

### C++ (GDExtension)

godot-cpp knows the three classes by name only if you regenerate `extension_api.json` with this engine. Without that, reach them with `call()`, `set()`, `get()` and `connect()`, as in the examples above. Create a rule by its name with `ClassDBSingleton`. Register `TitleScreen` in your extension like any other class.

<!-- chapter 3: embed of the C++ example -->

## Example

<!-- chapter 3: embed of the title screen from the test project, GDScript and C# -->

The title screen from above, with buttons that give the window the shape of a desktop, a tablet and a phone. The inventory is the second scene.

## Further

- All layouts of a rule: [Flex container](Flex-Container).
- Messages that avoid the notch: [[Toasts]].
- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads.
- Issue: [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

## Measurements

<!-- chapter 3: time to resize a row with 100 children, without and with 10 rules -->
