# Range-Sliders

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316)

Let a player pick a span with one slider and two handles, such as a price from 1,000 € to 25,000 €. This page builds the filter of a shop. Every name is explained on its class page: [[Class-Interval]], [[Class-RangeSlider]], [[Class-HRangeSlider]], [[Class-VRangeSlider]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Put the slider into the scene](#1-put-the-slider-into-the-scene)<br>
&emsp;3.2\. [2. Filter when the player lets go](#2-filter-when-the-player-lets-go)<br>
&emsp;3.3\. [3. Add two number fields](#3-add-two-number-fields)<br>
&emsp;3.4\. [4. Set both handles by code](#4-set-both-handles-by-code)<br>
&emsp;3.5\. [5. Keep a distance between the handles](#5-keep-a-distance-between-the-handles)<br>
&emsp;3.6\. [6. Choose how far a key moves](#6-choose-how-far-a-key-moves)<br>
&emsp;3.7\. [7. Let the slider stand](#7-let-the-slider-stand)<br>
&emsp;3.8\. [8. Make it fit for touch](#8-make-it-fit-for-touch)<br>
&emsp;3.9\. [9. Change the range later](#9-change-the-range-later)<br>
&emsp;3.10\. [10. Build your own control](#10-build-your-own-control)<br>
&emsp;3.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.12\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

In the game, the slider looks like your other sliders. The part between the handles is filled:

![Sketch of a shop with a price filter: a slider with two handles, two number fields and six goods](images/Range-Sliders/price-filter.png)

In the editor, you set everything in the inspector:

![Sketch of the inspector with the properties of the slider, and the warning in the scene dock](images/Range-Sliders/inspector.png)

<!-- chapter 3: screenshots of the shop and of the inspector -->

## Data model and files

The slider has four numbers. The first two are the whole range, the other two are the handles:

| Property | In the shop | Meaning |
|---|---|---|
| `min_value` | 0 | The cheapest price there can be |
| `max_value` | 100,000 | The highest price there can be |
| `lower_value` | 1,000 | The left handle |
| `upper_value` | 25,000 | The right handle |

They are saved in your scene like every other property. What the player has picked is not saved by itself, step 4 shows how to bring it back.

## Use it

### 1. Put the slider into the scene

1. Add an `HRangeSlider`, name it `PriceSlider` and turn on **Access as Unique Name**.
2. Set **Max Value** to 100000, **Lower Value** to 1000 and **Upper Value** to 25000.
3. Turn on **Exp Edit**. Most goods are cheap, and now they get most of the room.
4. Set **Tick Count** to 6 and turn on **Ticks On Borders**. The ticks then stand for 0, 10, 100, 1,000, 10,000 and 100,000 €.
5. Add a `GridContainer` named `Goods`, also with a unique name. Each of its children is one item, with its price in the metadata `price`.

Start the scene. You can pull both handles, and pull the filled part to move both.

### 2. Filter when the player lets go

While the player drags, `values_changed` comes with every step. A shop with many goods should wait until the end, so it listens to `drag_ended`. Keys and the wheel have no drag, so `values_changed` is still needed for them:

**GDScript**
```gdscript
# shop.gd
extends PanelContainer

@onready var price: HRangeSlider = %PriceSlider
@onready var goods: GridContainer = %Goods

func _ready() -> void:
	price.values_changed.connect(_on_price_values_changed)
	price.drag_ended.connect(_on_price_drag_ended)
	show_goods()

func _on_price_values_changed(_lower: float, _upper: float) -> void:
	if not price.is_dragging():
		show_goods()

func _on_price_drag_ended(value_changed: bool) -> void:
	if value_changed:
		show_goods()

func show_goods() -> void:
	for item: Control in goods.get_children():
		var cost: float = item.get_meta("price")
		item.visible = cost >= price.lower_value and cost <= price.upper_value
```

**C#**
```csharp
// Shop.cs
using Godot;

public partial class Shop : PanelContainer
{
    private HRangeSlider _price;
    private GridContainer _goods;

    public override void _Ready()
    {
        _price = GetNode<HRangeSlider>(path: "%PriceSlider");
        _goods = GetNode<GridContainer>(path: "%Goods");
        _price.ValuesChanged += OnPriceValuesChanged;
        _price.DragEnded += OnPriceDragEnded;
        ShowGoods();
    }

    private void OnPriceValuesChanged(double lower, double upper)
    {
        if (!_price.IsDragging())
        {
            ShowGoods();
        }
    }

    private void OnPriceDragEnded(bool valueChanged)
    {
        if (valueChanged)
        {
            ShowGoods();
        }
    }

    private void ShowGoods()
    {
        foreach (Node child in _goods.GetChildren())
        {
            var item = (Control)child;
            double cost = item.GetMeta(name: "price").AsDouble();
            item.Visible = cost >= _price.LowerValue && cost <= _price.UpperValue;
        }
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/grid_container.hpp>
#include <godot_cpp/classes/panel_container.hpp>

using namespace godot;

class Shop : public PanelContainer {
	GDCLASS(Shop, PanelContainer)

	Control *price = nullptr; // The HRangeSlider, through its base class.
	GridContainer *goods = nullptr;

	void _on_price_values_changed(double p_lower, double p_upper) {
		if (!price->call("is_dragging")) {
			show_goods();
		}
	}

	void _on_price_drag_ended(bool p_value_changed) {
		if (p_value_changed) {
			show_goods();
		}
	}

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		price = get_node<Control>("%PriceSlider");
		goods = get_node<GridContainer>("%Goods");
		price->connect("values_changed", callable_mp(this, &Shop::_on_price_values_changed));
		price->connect("drag_ended", callable_mp(this, &Shop::_on_price_drag_ended));
		show_goods();
	}

	void show_goods() {
		const double lower = price->get("lower_value");
		const double upper = price->get("upper_value");
		for (int i = 0; i < goods->get_child_count(); i++) {
			Control *item = Object::cast_to<Control>(goods->get_child(i));
			const double cost = item->get_meta("price");
			item->set_visible(cost >= lower && cost <= upper);
		}
	}
};
```

If you have only a few goods, connect `values_changed` alone and call `show_goods()` each time. The goods then change while the player drags.

### 3. Add two number fields

Some players want to type a price. Add two `SpinBox` nodes, `From` and `To`, with the same **Min Value**, **Max Value** and **Step** as the slider. Then connect them in both directions:

**GDScript**
```gdscript
# price_fields.gd
extends HBoxContainer

@onready var price: HRangeSlider = %PriceSlider
@onready var from: SpinBox = %From
@onready var to: SpinBox = %To

func _ready() -> void:
	from.value_changed.connect(_on_from_value_changed)
	to.value_changed.connect(_on_to_value_changed)
	price.values_changed.connect(_on_price_values_changed)
	_on_price_values_changed(price.lower_value, price.upper_value)

func _on_from_value_changed(value: float) -> void:
	price.lower_value = value
	from.set_value_no_signal(price.lower_value)

func _on_to_value_changed(value: float) -> void:
	price.upper_value = value
	to.set_value_no_signal(price.upper_value)

func _on_price_values_changed(lower: float, upper: float) -> void:
	from.set_value_no_signal(lower)
	to.set_value_no_signal(upper)
```

**C#**
```csharp
// PriceFields.cs
using Godot;

public partial class PriceFields : HBoxContainer
{
    private HRangeSlider _price;
    private SpinBox _from;
    private SpinBox _to;

    public override void _Ready()
    {
        _price = GetNode<HRangeSlider>(path: "%PriceSlider");
        _from = GetNode<SpinBox>(path: "%From");
        _to = GetNode<SpinBox>(path: "%To");
        _from.ValueChanged += OnFromValueChanged;
        _to.ValueChanged += OnToValueChanged;
        _price.ValuesChanged += OnPriceValuesChanged;
        OnPriceValuesChanged(lower: _price.LowerValue, upper: _price.UpperValue);
    }

    private void OnFromValueChanged(double value)
    {
        _price.LowerValue = value;
        _from.SetValueNoSignal(value: _price.LowerValue);
    }

    private void OnToValueChanged(double value)
    {
        _price.UpperValue = value;
        _to.SetValueNoSignal(value: _price.UpperValue);
    }

    private void OnPriceValuesChanged(double lower, double upper)
    {
        _from.SetValueNoSignal(value: lower);
        _to.SetValueNoSignal(value: upper);
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/h_box_container.hpp>
#include <godot_cpp/classes/spin_box.hpp>

using namespace godot;

class PriceFields : public HBoxContainer {
	GDCLASS(PriceFields, HBoxContainer)

	Control *price = nullptr;
	SpinBox *from = nullptr;
	SpinBox *to = nullptr;

	void _on_from_value_changed(double p_value) {
		price->set("lower_value", p_value);
		from->set_value_no_signal(price->get("lower_value"));
	}

	void _on_to_value_changed(double p_value) {
		price->set("upper_value", p_value);
		to->set_value_no_signal(price->get("upper_value"));
	}

	void _on_price_values_changed(double p_lower, double p_upper) {
		from->set_value_no_signal(p_lower);
		to->set_value_no_signal(p_upper);
	}

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		price = get_node<Control>("%PriceSlider");
		from = get_node<SpinBox>("%From");
		to = get_node<SpinBox>("%To");
		from->connect("value_changed", callable_mp(this, &PriceFields::_on_from_value_changed));
		to->connect("value_changed", callable_mp(this, &PriceFields::_on_to_value_changed));
		price->connect("values_changed", callable_mp(this, &PriceFields::_on_price_values_changed));
		_on_price_values_changed(price->get("lower_value"), price->get("upper_value"));
	}
};
```

If the player types 30,000 into `From` while `To` says 25,000, the handle stops at 25,000. `From` then shows 25,000 as well, because the last line of `_on_from_value_changed()` takes back what the slider has accepted. `To` never changes by itself.

### 4. Set both handles by code

A button shows everything again. `set_values()` changes both handles at once. The shop hears it once, and no handle stops at the old place of the other:

**GDScript**
```gdscript
func _on_reset_pressed() -> void:
	price.set_values(price.min_value, price.max_value)
```

**C#**
```csharp
private void OnResetPressed()
{
    _price.SetValues(lower: _price.MinValue, upper: _price.MaxValue);
}
```

**C++ (GDExtension)**
```cpp
void Shop::_on_reset_pressed() {
	price->call("set_values", price->get("min_value"), price->get("max_value"));
}
```

When you bring back a filter from the last visit, nobody has changed anything yet. Use the silent way, then filter once yourself:

**GDScript**
```gdscript
func restore_filter(filter: ConfigFile) -> void:
	var lower: float = filter.get_value("price", "lower", price.min_value)
	var upper: float = filter.get_value("price", "upper", price.max_value)
	price.set_values_no_signal(lower, upper)
	show_goods()
```

**C#**
```csharp
private void RestoreFilter(ConfigFile filter)
{
    double lower = filter.GetValue(section: "price", key: "lower", @default: _price.MinValue).AsDouble();
    double upper = filter.GetValue(section: "price", key: "upper", @default: _price.MaxValue).AsDouble();
    _price.SetValuesNoSignal(lower: lower, upper: upper);
    ShowGoods();
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/config_file.hpp>.
void Shop::restore_filter(const Ref<ConfigFile> &p_filter) {
	const Variant lower = p_filter->get_value("price", "lower", price->get("min_value"));
	const Variant upper = p_filter->get_value("price", "upper", price->get("max_value"));
	price->call("set_values_no_signal", lower, upper);
	show_goods();
}
```

The number fields of step 3 hear nothing then. Set them in the same function.

### 5. Keep a distance between the handles

A match needs players of at least five different levels. Set **Min Distance** to 4 in the inspector, or by code:

**GDScript**
```gdscript
level.min_distance = 4
```

**C#**
```csharp
_level.MinDistance = 4;
```

**C++ (GDExtension)**
```cpp
level->set("min_distance", 4);
```

The handles now stop four levels apart, such as level 10 and level 14.

### 6. Choose how far a key moves

One key press moves a handle by a hundredth of the slider, so even a range of 100,000 is crossed quickly. If every press should be exactly 100 €:

**GDScript**
```gdscript
price.custom_arrow_step = 100
```

**C#**
```csharp
_price.CustomArrowStep = 100;
```

**C++ (GDExtension)**
```cpp
price->set("custom_arrow_step", 100);
```

The wheel follows the same number. Inside a `ScrollContainer`, turn **Scrollable** off, so the wheel scrolls the page and not the price.

### 7. Let the slider stand

Use a `VRangeSlider`, such as for the levels of a match. The small value is at the bottom. It has the same properties and signals:

**GDScript**
```gdscript
@onready var level: VRangeSlider = %LevelSlider

func _ready() -> void:
	level.min_value = 1
	level.max_value = 60
	level.set_values(10, 30)
```

**C#**
```csharp
private VRangeSlider _level;

public override void _Ready()
{
    _level = GetNode<VRangeSlider>(path: "%LevelSlider");
    _level.MinValue = 1;
    _level.MaxValue = 60;
    _level.SetValues(lower: 10, upper: 30);
}
```

**C++ (GDExtension)**
```cpp
void MatchMenu::_ready() {
	level = get_node<Control>("%LevelSlider");
	level->set("min_value", 1);
	level->set("max_value", 60);
	level->call("set_values", 10, 30);
}
```

![Sketch of the standing slider, the mirrored slider and the larger areas for touch](images/Range-Sliders/directions-touch.png)

### 8. Make it fit for touch

A finger needs more room than a mouse. The area around each handle is 24 pixels, on a phone use 44. Add this to `_ready()` of the shop:

**GDScript**
```gdscript
func _ready() -> void:
	if DisplayServer.is_touchscreen_available():
		price.add_theme_constant_override("grab_area_size", 44)
```

**C#**
```csharp
public override void _Ready()
{
    if (DisplayServer.IsTouchscreenAvailable())
    {
        _price.AddThemeConstantOverride(name: "grab_area_size", constant: 44);
    }
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/display_server.hpp>.
void Shop::_ready() {
	if (DisplayServer::get_singleton()->is_touchscreen_available()) {
		price->add_theme_constant_override("grab_area_size", 44);
	}
}
```

For other colors or icons, style `HSlider` in your theme: the range slider follows. To style it alone, add the type `HRangeSlider` to your theme, with the same names. Its `focus` is the frame around the handle that the keys move.

### 9. Change the range later

New goods arrive, and the most expensive one costs 150,000 €. If you only change `max_value`, the right handle stays at its price. Was it at the end, the player meant "no upper limit", so bring it along:

**GDScript**
```gdscript
func set_highest_price(highest: float) -> void:
	var no_limit := price.upper_value == price.max_value
	price.max_value = highest
	if no_limit:
		price.upper_value = highest
```

**C#**
```csharp
private void SetHighestPrice(double highest)
{
    bool noLimit = _price.UpperValue == _price.MaxValue;
    _price.MaxValue = highest;
    if (noLimit)
    {
        _price.UpperValue = highest;
    }
}
```

**C++ (GDExtension)**
```cpp
void Shop::set_highest_price(double p_highest) {
	const bool no_limit = double(price->get("upper_value")) == double(price->get("max_value"));
	price->set("max_value", p_highest);
	if (no_limit) {
		price->set("upper_value", p_highest);
	}
}
```

If the range gets smaller, the handles move inside by themselves, and `values_changed` tells you.

### 10. Build your own control

You want to show a span that nobody can drag, such as the damage of a weapon from 5 to 12. Extend `Interval`: it keeps the two values in order and draws your control again when they change. You only draw:

**GDScript**
```gdscript
# damage_bar.gd
class_name DamageBar
extends Interval

func _draw() -> void:
	var start := ratio_from_value(lower_value) * size.x
	var end := ratio_from_value(upper_value) * size.x
	draw_rect(Rect2(Vector2.ZERO, size), Color.DIM_GRAY)
	draw_rect(Rect2(start, 0, end - start, size.y), Color.ORANGE)
```

**C#**
```csharp
// DamageBar.cs
using Godot;

[GlobalClass]
public partial class DamageBar : Interval
{
    public override void _Draw()
    {
        float start = (float)RatioFromValue(value: LowerValue) * Size.X;
        float end = (float)RatioFromValue(value: UpperValue) * Size.X;
        DrawRect(rect: new Rect2(position: Vector2.Zero, size: Size), color: Colors.DimGray);
        DrawRect(rect: new Rect2(x: start, y: 0, width: end - start, height: Size.Y), color: Colors.Orange);
    }
}
```

**C++ (GDExtension)**
```cpp
// Needs a regenerated extension_api.json, see the end of this section.
#include <godot_cpp/classes/interval.hpp>

using namespace godot;

class DamageBar : public Interval {
	GDCLASS(DamageBar, Interval)

protected:
	static void _bind_methods() {}

public:
	void _draw() override {
		const Vector2 size = get_size();
		const double start = ratio_from_value(get_lower_value()) * size.x;
		const double end = ratio_from_value(get_upper_value()) * size.x;
		draw_rect(Rect2(Vector2(), size), Color(0.41, 0.41, 0.41));
		draw_rect(Rect2(start, 0, end - start, size.y), Color(1.0, 0.65, 0.0));
	}
};
```

Add a `DamageBar` to your scene, give it a size, and set **Max Value** to 20, **Lower Value** to 5 and **Upper Value** to 12. To pick a value with the pointer, `ratio_to_value()` goes the other way. A finished slider with handles is `HRangeSlider`.

### When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| The goods change only with the mouse, not with the keys | You listen only to `drag_ended` | Add `values_changed` as in step 2 |
| An error, and both handles stay | `set_values()` got the larger number first | Pass the lower value first |
| A yellow warning in the scene dock | **Exp Edit** is on and **Min Value** is below 0 | Turn **Exp Edit** off, the scale is even anyway |
| `lower_value` is smaller than the number you set | It stopped at `upper_value`, which is still the old one | Set both with `set_values()`, after the range |
| An animation moves the two handles to the wrong place | Each value stops at the other one, which has not moved yet | Call `set_values()` from one method track or `tween_method()` |
| An `Interval` shows nothing | It is only a base, like `Range`, and draws nothing | Use `HRangeSlider`, or extend it as in step 10 |
| The wheel changes the price while scrolling the page | **Scrollable** is on | Turn it off, step 6 |
| Both handles lie on one spot | That is allowed | Pull towards the side you want, or set **Min Distance** |

### C++ (GDExtension)

The C++ examples above reach the slider through its base class `Control`, with `call()`, `get()`, `set()` and `connect()`. godot-cpp knows `HRangeSlider` and `VRangeSlider` by name only if you regenerate `extension_api.json` with this engine. Then you can write `get_node<HRangeSlider>()` and `price->set_values(1000, 25000)`. `DamageBar` of step 10 always needs this, because a C++ class must know its base class. Functions such as `Shop::restore_filter()` also need a line in their class. Register `Shop`, `PriceFields`, `MatchMenu` and `DamageBar` in your extension like any other class.

<!-- chapter 3: embed of the C++ example -->

## Example

<!-- chapter 3: embed of the shop from the test project, GDScript, C# and C++ -->

The shop from above: six goods from 1,000 € to 24,900 €, the slider, two number fields and a button that shows everything again.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, with mouse, touch, keyboard, gamepad and screen reader.
- One value instead of two: `HSlider` and `VSlider`.
- A duration instead of a number: [[Class-TimeSpanPicker]].
- Issue: [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316)

## Measurements

<!-- chapter 3: the five positions of the uneven scale, next to HSlider -->
