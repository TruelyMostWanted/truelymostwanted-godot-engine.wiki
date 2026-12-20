# ResponsiveContainer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

**Inherits:** [FlexContainer](Class-FlexContainer) < [Container](https://docs.godotengine.org/en/stable/classes/class_container.html)

A container that chooses the layout of its children by the room it has: a row on a desktop, a column on a phone.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [rules](#rules)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [find_rule](#find_rule)<br>
&emsp;7.2\. [get_active_rule](#get_active_rule)<br>
8\. [Signal Descriptions](#signal-descriptions)<br>
&emsp;8.1\. [rule_changed](#rule_changed)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** compares its rules with its size and uses the layout that applies.
- **Does not:** hold a layout (that is [ResponsiveRule](Class-ResponsiveRule)), place the children in it (that is [FlexContainer](Class-FlexContainer)) or avoid the notch (that is [SafeAreaContainer](Class-SafeAreaContainer)).
- **Used by:** menus, HUDs and dialogs.
- **Data model:** [#1340](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1340), `ResponsiveContainer`

## Description

Set its own values, such as `direction`, for the smallest screen. Then add rules for larger ones. The sketches are in the mockup [#1338](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1338).

- **Which rule applies:** one whose limits are both reached and whose content fits. Of several, the one with the largest `min_width` wins, then the one with the largest `min_aspect_ratio`, then the upper one in the list. Otherwise the order does not matter.
- **No rule applies:** the values of the container itself count. A rule never changes them.
- **Width:** the own width of the container. In a narrow sidebar it is narrow, also in a large window.
- **Aspect ratio:** the one of the window, or of the `SubViewport` the container is in. In the 2D editor it is the one of the window size in the project settings.
- **Content that does not fit:** the rule is skipped. If not even the own layout fits, it is used anyway.
- **Size:** it can always get as narrow as its narrowest layout, also while a wide one is used. Its height follows the layout in use.
- **At a limit:** the layout changes at most once per new size. If a scroll bar makes the width swing around a limit, the narrower layout stays until the container gets a third width.
- **Change:** at once and without animation, at the end of the frame. The children stay the same nodes and keep the focus.
- **Own children:** "Expand" and `flex_basis` work along the direction. So `flex_basis` is a width in a row and a height in a column. The inspector offers Expand for every direction that the container or one of its rules uses.
- **One inside another:** works, also together with [FlexContainer](Class-FlexContainer), in both orders. The outer container decides first, then the inner one by the width it got, both in the same frame.
- **In the editor:** the inspector shows every layout below the rules. It is only a picture.

The container needs room to grow. In another container, leave its horizontal size on "Fill". Otherwise it stays as narrow as its content, and the scene dock shows a warning. In a row it needs "Expand" too, or it only gets the width of its narrowest layout. There is no warning for that.

The aspect ratio is the same for an outer and an inner container. With the same limit they change together, if both have room for their content. Take `min_width` if the inner one shall decide for itself.

Two rules with the same limits and an empty rule give a warning too.

Like every control, use it only on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Array[ResponsiveRule]` | [rules](#rules) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `ResponsiveRule` | [find_rule](#find_rule)(width: `int`, aspect_ratio: `float`) const |
| 0.4.0 | `ResponsiveRule` | [get_active_rule](#get_active_rule)() const |

## Signals

| Signal | Parameters |
|---|---|
| [rule_changed](#rule_changed) | rule: `ResponsiveRule` |

## Property Descriptions

### rules
`Array[ResponsiveRule]` **rules** = `[]`
- `void set_rules(value: Array[ResponsiveRule])`
- `Array[ResponsiveRule] get_rules()`

The layouts to choose from. Without rules it is a normal [FlexContainer](Class-FlexContainer). You get a copy, so set the list again after a change. A change inside a rule counts at once.

On invalid input: an empty entry is skipped and gives a warning in the scene dock.

## Method Descriptions

### find_rule
`ResponsiveRule` **find_rule**(width: `int`, aspect_ratio: `float`) const

Returns the rule that would apply to this width of the container and this ratio of the window, and `null` if none does. Nothing changes on the screen. Use it in tests, for screens you do not have.

On invalid input: a negative width, or a ratio that is negative, `NAN` or `INF`, gives an error and returns `null`.

```gdscript
var on_phone: ResponsiveRule = $Menu.find_rule(411, 0.45)
print(on_phone == null) # true, the column
```

```csharp
ResponsiveRule onPhone = GetNode<ResponsiveContainer>(path: "Menu").FindRule(width: 411, aspectRatio: 0.45f);
GD.Print(onPhone == null); // True, the column
```

### get_active_rule
`ResponsiveRule` **get_active_rule**() const

Returns the rule that applies now, and `null` if the own values of the container count. In `_ready()` it is still `null`, because the container has no size before the end of the frame. Use [rule_changed](#rule_changed) there. It takes no input, so nothing can be invalid.

## Signal Descriptions

### rule_changed
**rule_changed**(rule: `ResponsiveRule`)

Emitted when another rule applies, after the children have their new places. `rule` is `null` when the own values of the container count again. It also comes when a rule applies for the first time, and not while the container is hidden.

If your script changes children here, the container checks its rules again, at most once.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why does it inherit from `FlexContainer`? | All layouts are there already, and its own values are the layout without a rule. (decided by the agent, 2026-12-20) | `direction = DIRECTION_COLUMN` for the phone |
| Why the largest limit and not the first in the list? | A wrong order cannot break a menu. (decided by the agent, 2026-12-20) | a rule from 600 above one from 1000 |
| Why skip a layout that does not fit? | A longer translation would cut off a button. (decided by the agent, 2026-12-20) | "Einstellungen" for "Settings" |
| Can it stand inside another one? | Yes, and each one measures its own width. (decided by me, 2026-12-20) | cards and details of an inventory |
| Can a rule hide a child? | Not yet. A signal and one line do it. (decided by the agent, 2026-12-20) | `logo.visible = rule != null` |
| Why no animation? | It would run on every step while a window is resized. (decided by the agent, 2026-12-20) | start a `Tween` in `rule_changed` |

## Example

**GDScript**
```gdscript
@onready var menu: ResponsiveContainer = $Safe/Column/Menu

func _ready() -> void:
	menu.rule_changed.connect(_on_rule_changed)

func _on_rule_changed(rule: ResponsiveRule) -> void:
	$Safe/Column/Logo.visible = rule != null
```

**C#**
```csharp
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
```

## Guides

- [Responsive layouts](Responsive-Layouts)
