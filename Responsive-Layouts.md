# Responsive Layouts

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

One menu for every screen: a row on a desktop, a column on a phone, and nothing under the notch. This page builds a title screen and an inventory. Every name is explained in [[Class-ResponsiveContainer]], [[Class-ResponsiveRule]] and [[Class-SafeAreaContainer]].

![Sketch of the menu on a desktop, a tablet and a phone](images/Responsive-Layouts/menu-desktop-tablet-phone.png)

<!-- chapter 3: screenshots title-desktop.png and title-phone.png -->

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Choose the limit](#1-choose-the-limit)<br>
&emsp;3.2\. [2. Build the column for the phone](#2-build-the-column-for-the-phone)<br>
&emsp;3.3\. [3. Add a rule for the row](#3-add-a-rule-for-the-row)<br>
&emsp;3.4\. [4. Look at every layout](#4-look-at-every-layout)<br>
&emsp;3.5\. [5. Stay away from the notch](#5-stay-away-from-the-notch)<br>
&emsp;3.6\. [6. Use one rule in several menus](#6-use-one-rule-in-several-menus)<br>
&emsp;3.7\. [7. Do more when the layout changes](#7-do-more-when-the-layout-changes)<br>
&emsp;3.8\. [8. Use it in a small place](#8-use-it-in-a-small-place)<br>
&emsp;3.9\. [9. Put one inside another](#9-put-one-inside-another)<br>
&emsp;3.10\. [10. Test sizes you do not have](#10-test-sizes-you-do-not-have)<br>
&emsp;3.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.12\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Further](#further)<br>
5\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| A row on wide screens, a column on narrow ones | `ResponsiveContainer` |
| Cards of the same size that fill the lines | [[Class-FlexContainer]] with `wrap`, no rules needed |
| Content away from the notch | `SafeAreaContainer` |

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

A rule asks for a width or for an aspect ratio. Which one notices a phone depends on **Project > Project Settings > Display > Window > Stretch**. In a project with 1152 x 648 pixels:

| Mode, aspect | Desktop 1920 x 1080 | Upright phone 1080 x 2400 | Take |
|---|---|---|---|
| `canvas_items`, `expand` | 1152 wide, ratio 1.78 | 1152 wide, ratio 0.45 | `min_aspect_ratio` |
| `canvas_items`, `keep` | 1152 wide, ratio 1.78 | 1152 wide, ratio 1.78 | `expand` instead, if you want the column |
| `disabled`, with the scale of the screen | 1920 wide, ratio 1.78 | about 411 wide, ratio 0.45 | `min_width` or `min_aspect_ratio` |

> [!WARNING]
> With `keep`, the picture has the same shape on every screen, and black bars fill the rest. The ratio of this visible picture counts, so a rule by ratio never changes anything, also on an upright phone. If you want the column there, take `expand`.

With `disabled`, set the scale once when the game starts. Otherwise everything is tiny on a phone:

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

The title screen takes `min_aspect_ratio`. It works with `expand` and with `disabled`.

### 2. Build the column for the phone

1. Add the nodes from above. Set `TitleScreen`, `Background` and `Safe` to "Full Rect".
2. Set `direction` of `Menu` to Column and `gap` to 8. These values count when no rule applies.
3. Give the buttons a `custom_minimum_size` of 100 x 44, so a finger hits them.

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

The inspector shows a picture of every layout below the rules. The one in use has a blue frame.

To see the real buttons, start the game and make the window higher than wide. The row becomes a column. It also does when a translation is too long for the row, so no button is cut off.

![Sketch of the states: above and below the limit, long text, sidebar, scroll bar](images/Responsive-Layouts/layout-states.png)

### 5. Stay away from the notch

`Safe` does it already. `Background` is outside and fills the whole screen. Try it with a test notch:

1. Open **Project > Project Settings > Debug > Safe Area** and set "Test Margins" to 90, 0, 0, 40.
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

Click the arrow next to the rule, choose "Save As" and name it `wide.tres`. Load it in the other menus. A change in the file reaches all of them.

### 7. Do more when the layout changes

A rule only places the children. The rest is a line in your script, for example a logo that hides on a phone:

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

`min_width` looks at the container, not at the window. A list of tools with a rule from 400 stays a column in a sidebar of 160 pixels, also on a large screen. If the player drags the sidebar wider, it becomes a row.

### 9. Put one inside another

An inventory has cards and the details of one item. On a desktop the details stand next to the cards, on a phone below them. Each container decides for itself.

![Sketch of the inventory, wide, in between and narrow, and without Expand](images/Responsive-Layouts/inventory-nested.png)

1. Add the nodes of `inventory.tscn` from above. Set `Layout` to "Full Rect", with a distance of 16 on each side.
2. `Layout`: set `direction` to Column, `gap` to 16, and load `wide.tres` into its rules.
3. `Cards`: set `wrap` to Wrap and `gap` and `line_gap` to 8. Each card has a `custom_minimum_size` of 96 x 96.
4. `Details`: set `direction` to Column and `gap` to 8, and add a rule with a `min_width` of 420, `align_items` on Start and `gap` 8. Start keeps the picture from growing as high as the window. The picture is 128 x 128, the text has `autowrap_mode` on Word.
5. Switch on "Expand" in the horizontal size of `Cards`, `Details` and `Text`. Without it, a child in a row gets only the width it needs, and no warning tells you.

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

This is what to expect with the stretch mode `disabled`, on the phone with the scale from step 1. The widths are calculated, not measured:

| Window | Cards and details | Width of `Details` | Picture and text |
|---|---|---|---|
| 1152 x 648 | side by side | 568 | side by side |
| 800 x 600 | side by side | 392 | below each other |
| 411 x 914 | below each other | 379 | below each other |

> [!TIP]
> Use `min_width` for the inner container. The aspect ratio is the same inside and outside, so both would change together.

With `canvas_items` and `expand`, an upright phone is 1152 wide. The details stand below the cards and get the whole width, so picture and text stand side by side.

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
| On the phone it is still a row | The stretch mode keeps the width: use `min_aspect_ratio`. With black bars the ratio stays too: set the aspect to `expand`. See step 1. |
| It is always a column | The content needs more room than there is. The inspector shows how much. |
| Inside a row it keeps the narrow layout, without a warning | "Expand" is off, see step 9. |
| Buttons are very high in the column | `flex_basis` is a height there. Use `custom_minimum_size`. |
| No distance to the notch in the browser | The browser does not report it. |

A wrong number gives an error, and the old value stays:

![Sketch of the completion in the script editor and of the errors](images/Responsive-Layouts/script-and-messages.png)

### C++ (GDExtension)

godot-cpp knows the three classes by name only if you regenerate `extension_api.json` with this engine. Without that, reach them with `call()`, `set()`, `get()` and `connect()`, as in the examples above. Register `TitleScreen` like any other class.

<!-- chapter 3: embed of the C++ example -->

## Further

- All layouts of a rule: [Flex container](Flex-Container).
- Messages that avoid the notch: [[Toasts]].
- Works on Windows, Linux, macOS, Android, iOS and the web, also without threads.
- Issue: [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

<!-- chapter 3: section Example before Further: embed of the title screen from the test project, GDScript and C# -->
## Measurements

Editor build of the engine, Windows 11, headless, median of three runs. The runs differ by more than the result.

| Case | Expected | Measured |
|---|---|---|
| Resize 1000 times, 100 children: 10 rules against the same row without rules | at most +10 % | -0.8 % (30.9 ms against 31.1 ms) |
| A frame in which nothing changes: 50 `SafeAreaContainer` against none | no difference beyond the noise | 0.004 ms and 0.004 ms |
