# World-space progress bars

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#285](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/285) [!308](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/308)

Health bars over hundreds of RTS units should not need a `Control` per unit. `ProgressBarServer` draws many bars as plain canvas items attached to the units, styled by a shared `ProgressBarStyle` resource. Static bars cost nothing per frame, and thousands of values can be set in one call. For a single bar in a UI, use the stock `ProgressBar` (see [Single bars with the stock ProgressBar](#single-bars-with-the-stock-progressbar)).

To follow along, open the folder `world-space-progress-bars/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/world-space-progress-bars): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`health_bar.tres`).

<!-- toc -->
**Contents**

1\. [Single bars with the stock ProgressBar](#single-bars-with-the-stock-progressbar)<br>
&emsp;1.1\. [Fill directions](#fill-directions)<br>
&emsp;1.2\. [A separate look for vertical bars](#a-separate-look-for-vertical-bars)<br>
&emsp;1.3\. [A health bar over a unit](#a-health-bar-over-a-unit)<br>
2\. [Many bars with ProgressBarServer](#many-bars-with-progressbarserver)<br>
&emsp;2.1\. [How it works](#how-it-works)<br>
&emsp;2.2\. [Give a unit a health bar](#give-a-unit-a-health-bar)<br>
&emsp;2.3\. [Make a style](#make-a-style)<br>
&emsp;2.4\. [Keep bars upright on rotating units](#keep-bars-upright-on-rotating-units)<br>
&emsp;2.5\. [Update thousands of bars at once](#update-thousands-of-bars-at-once)<br>
&emsp;2.6\. [Benchmark](#benchmark)<br>
3\. [Further](#further)<br>
&emsp;3.1\. [Reference](#reference)<br>
&emsp;3.2\. [Platforms](#platforms)<br>
&emsp;3.3\. [Limitations](#limitations)
<!-- /toc -->

## Single bars with the stock ProgressBar

The stock `ProgressBar` already covers bars in four directions, separate horizontal and vertical looks, and a bar that follows a unit. No new classes are needed for that. Each `ProgressBar` is a full `Control` node with theme lookups, layout and input handling: fine for tens of units. For hundreds of units use [the server](#how-it-works) below.

### Fill directions

`fill_mode` sets the direction in which the bar fills (`scene/gui/progress_bar.h`):

- `FILL_BEGIN_TO_END`: fills left to right (right to left in RTL layouts), for example for health, loading.
- `FILL_END_TO_BEGIN`: fills right to left (left to right in RTL layouts), for example for enemy health on the right side.
- `FILL_TOP_TO_BOTTOM`: fills top to bottom, for example for draining tanks.
- `FILL_BOTTOM_TO_TOP`: fills bottom to top, for example for stamina, heat, charge.

**GDScript**
```gdscript
var bar := ProgressBar.new()
bar.fill_mode = ProgressBar.FILL_BOTTOM_TO_TOP
bar.custom_minimum_size = Vector2(12, 80)
bar.show_percentage = false
bar.value = 40
```

**C#**
```csharp
var bar = new ProgressBar
{
    FillMode = (int)ProgressBar.FillModeEnum.BottomToTop,
    CustomMinimumSize = new Vector2(12, 80),
    ShowPercentage = false,
    Value = 40,
};
```

**C++ (GDExtension)**
```cpp
ProgressBar *bar = memnew(ProgressBar);
bar->set_fill_mode(ProgressBar::FILL_BOTTOM_TO_TOP);
bar->set_custom_minimum_size(Vector2(12, 80));
bar->set_show_percentage(false);
bar->set_value(40);
```

### A separate look for vertical bars

A vertical bar often needs other `StyleBox`es (for example a gradient that runs upwards). Instead of a new `VProgressBar` class, add a **theme type variation** to the project theme and select it on the bar:

1. Open the project theme in the Theme editor, **Add Type** `VProgressBar`, and set its base type to `ProgressBar` (Inspector: *Manage Items* → type variation, or in code below).
2. Override `background` and `fill` for `VProgressBar` only. Everything else is inherited from `ProgressBar`.
3. On each vertical bar set `theme_type_variation` to `VProgressBar`.

The default theme uses the same mechanism for `FlatButton` and `HeaderSmall`.

**GDScript**
```gdscript
var theme := Theme.new()
theme.set_type_variation("VProgressBar", "ProgressBar")
var fill := StyleBoxFlat.new()
fill.bg_color = Color.ORANGE
theme.set_stylebox("fill", "VProgressBar", fill)

bar.theme = theme
bar.theme_type_variation = &"VProgressBar"
```

**C#**
```csharp
var theme = new Theme();
theme.SetTypeVariation("VProgressBar", "ProgressBar");
theme.SetStylebox("fill", "VProgressBar", new StyleBoxFlat { BgColor = Colors.Orange });

bar.Theme = theme;
bar.ThemeTypeVariation = "VProgressBar";
```

**C++ (GDExtension)**
```cpp
Ref<Theme> theme;
theme.instantiate();
theme->set_type_variation("VProgressBar", "ProgressBar");
Ref<StyleBoxFlat> fill;
fill.instantiate();
fill->set_bg_color(Color(1, 0.65, 0));
theme->set_stylebox("fill", "VProgressBar", fill);

bar->set_theme(theme);
bar->set_theme_type_variation("VProgressBar");
```

In a real project, set the variation once in the project theme (**Project Settings → GUI → Theme → Custom**) instead of per bar.

### A health bar over a unit

A `Control` can be a child of a `Node2D`: it then moves, rotates and scales with the unit.

**GDScript**
```gdscript
extends Node2D

var _bar := ProgressBar.new()

func _ready() -> void:
	_bar.show_percentage = false
	_bar.size = Vector2(32, 4)
	_bar.position = Vector2(-16, -24) # Centered above the unit.
	_bar.mouse_filter = Control.MOUSE_FILTER_IGNORE
	add_child(_bar)

func set_health(health: float, max_health: float) -> void:
	_bar.max_value = max_health
	_bar.value = health
```

**C#**
```csharp
public partial class Unit : Node2D
{
    private readonly ProgressBar _bar = new();

    public override void _Ready()
    {
        _bar.ShowPercentage = false;
        _bar.Size = new Vector2(32, 4);
        _bar.Position = new Vector2(-16, -24); // Centered above the unit.
        _bar.MouseFilter = Control.MouseFilterEnum.Ignore;
        AddChild(_bar);
    }

    public void SetHealth(float health, float maxHealth)
    {
        _bar.MaxValue = maxHealth;
        _bar.Value = health;
    }
}
```

**C++ (GDExtension)**
```cpp
void Unit::_ready() {
	bar = memnew(ProgressBar);
	bar->set_show_percentage(false);
	bar->set_size(Vector2(32, 4));
	bar->set_position(Vector2(-16, -24));
	bar->set_mouse_filter(Control::MOUSE_FILTER_IGNORE);
	add_child(bar);
}
```

To keep the bar upright on a rotating unit, set `top_level` on the bar and copy the unit's `global_position` (plus the offset) in `_process()`.

## Many bars with ProgressBarServer

### How it works

- `bar_create(unit, style)` creates a canvas item as a child of the unit's canvas item. It moves, hides and fades with the unit at no per-frame cost.
- A bar is redrawn only when its ratio, visibility, offset or style changes. Bars that share the same `StyleBox`es are batched by the 2D renderer.
- The style is a `Resource`: edit it in the Inspector, save it as `.tres` and share it between unit types. Changing it (or one of its `StyleBox`es) redraws every bar that uses it. An empty `background` or `fill` uses the `ProgressBar` look of the project theme.
- When a unit is deleted, its bars are freed on the next frame. Freeing them in `_exit_tree()` is still the cleanest way.
- The bar `RID` is the bar's canvas item: `RenderingServer` calls such as `canvas_item_set_z_index()` work on it. Never free it through the `RenderingServer`.

Full API: [ProgressBarServer](Class-ProgressBarServer), [ProgressBarStyle](Class-ProgressBarStyle).

### Give a unit a health bar

**GDScript**
```gdscript
extends Node2D

@export var bar_style: ProgressBarStyle
var max_health := 100.0
var health := 100.0
var _bar: RID

func _ready() -> void:
	_bar = ProgressBarServer.bar_create(self, bar_style)

func _exit_tree() -> void:
	ProgressBarServer.bar_free(_bar)

func take_damage(amount: float) -> void:
	health = maxf(health - amount, 0.0)
	ProgressBarServer.bar_set_ratio(_bar, health / max_health)
```

**C#**
```csharp
public partial class Unit : Node2D
{
    [Export] public ProgressBarStyle BarStyle { get; set; }
    private float _maxHealth = 100.0f;
    private float _health = 100.0f;
    private Rid _bar;

    public override void _Ready()
    {
        _bar = ProgressBarServer.BarCreate(this, BarStyle);
    }

    public override void _ExitTree()
    {
        ProgressBarServer.BarFree(_bar);
    }

    public void TakeDamage(float amount)
    {
        _health = Mathf.Max(_health - amount, 0.0f);
        ProgressBarServer.BarSetRatio(_bar, _health / _maxHealth);
    }
}
```

**C++ (GDExtension)**
```cpp
void Unit::_ready() {
	bar = ProgressBarServer::get_singleton()->bar_create(this, bar_style);
}

void Unit::_exit_tree() {
	ProgressBarServer::get_singleton()->bar_free(bar);
}

void Unit::take_damage(float p_amount) {
	health = MAX(health - p_amount, 0.0f);
	ProgressBarServer::get_singleton()->bar_set_ratio(bar, health / max_health);
}
```

### Make a style

In the Inspector: **New ProgressBarStyle**, set `size` and `offset` (the bar's center relative to the unit), assign two `StyleBoxFlat`s to `background` and `fill`, and save it as `health_bar.tres`. The saved style in the Inspector:

![Inspector of a ProgressBarStyle: size 40 x 5, offset 0, -32, StyleBoxFlat background and fill, fill mode Begin to End, follow mode Inherit](images/World-Space-Progress-Bars/insp-progress-bar-style.png)

In code:

**GDScript**
```gdscript
var style := ProgressBarStyle.new()
style.size = Vector2(40, 5)
style.offset = Vector2(0, -32)
var fill := StyleBoxFlat.new()
fill.bg_color = Color.GREEN
style.fill = fill
style.hide_when_full = true # Only hurt units show a bar.
```

**C#**
```csharp
var style = new ProgressBarStyle
{
    Size = new Vector2(40, 5),
    Offset = new Vector2(0, -32),
    Fill = new StyleBoxFlat { BgColor = Colors.Green },
    HideWhenFull = true, // Only hurt units show a bar.
};
```

**C++ (GDExtension)**
```cpp
Ref<ProgressBarStyle> style;
style.instantiate();
style->set_size(Vector2(40, 5));
style->set_offset(Vector2(0, -32));
Ref<StyleBoxFlat> fill;
fill.instantiate();
fill->set_bg_color(Color(0, 1, 0));
style->set_fill(fill);
style->set_hide_when_full(true);
```

`fill_mode` takes the `ProgressBar.FillMode` values (begin to end, end to begin, top to bottom, bottom to top). Two bars on one unit (health and mana) can share a style: move the second one with `bar_set_offset(bar, Vector2(0, 6))`. Tint a bar per team with `bar_set_modulate()` (no redraw).

### Keep bars upright on rotating units

With the default `FOLLOW_MODE_INHERIT` a bar rotates and scales with its unit. Set `follow_mode` to `FOLLOW_MODE_POSITION_ONLY` to keep it upright and unscaled: the server then updates these bars once per frame before drawing (one cached transform read per bar, sent only if it changed).

**GDScript**
```gdscript
style.follow_mode = ProgressBarStyle.FOLLOW_MODE_POSITION_ONLY
```

**C#**
```csharp
style.FollowMode = ProgressBarStyle.FollowModeEnum.PositionOnly;
```

**C++ (GDExtension)**
```cpp
style->set_follow_mode(ProgressBarStyle::FOLLOW_MODE_POSITION_ONLY);
```

### Update thousands of bars at once

Data-oriented game code keeps health in arrays. `bars_set_ratios()` sets all values in one call instead of one call per unit; unchanged values are skipped.

**GDScript**
```gdscript
var bars: Array[RID] = []
var ratios := PackedFloat32Array()

func _process(_delta: float) -> void:
	for i in bars.size():
		ratios[i] = health[i] / max_health[i]
	ProgressBarServer.bars_set_ratios(bars, ratios)
```

**C#**
```csharp
private readonly Godot.Collections.Array<Rid> _bars = new();
private float[] _ratios;

public override void _Process(double delta)
{
    for (int i = 0; i < _ratios.Length; i++)
    {
        _ratios[i] = _health[i] / _maxHealth[i];
    }
    ProgressBarServer.BarsSetRatios(_bars, _ratios);
}
```

**C++ (GDExtension)**
```cpp
TypedArray<RID> bars;
PackedFloat32Array ratios;

void Army::_process(double p_delta) {
	float *w = ratios.ptrw();
	for (int i = 0; i < ratios.size(); i++) {
		w[i] = health[i] / max_health[i];
	}
	ProgressBarServer::get_singleton()->bars_set_ratios(bars, ratios);
}
```

### Benchmark

1000 bars, every value changes every frame (`bars_set_ratios()`): 1.26 ms/frame (GDScript), 1.24 ms/frame (C#), editor debug build, Windows. Web: not measured yet.

## Further

### Reference

- `bar_create(parent, style)`: New bar on a `CanvasItem`, full (ratio `1.0`).
- `bar_free(bar)`: Free the bar.
- `bar_set_ratio(bar, ratio)` / `bar_get_ratio(bar)`: Fill ratio, clamped to `0..1`.
- `bars_set_ratios(bars, ratios)`: Many ratios in one call.
- `bar_set_style(bar, style)`: Another look, for example on team change.
- `bar_set_visible(bar, visible)`: Show or hide one bar.
- `bar_set_offset(bar, offset)`: Extra offset added to the style's `offset`.
- `bar_set_modulate(bar, color)`: Tint without redraw.
- `get_bar_count()`: Number of bars.

### Platforms

All platforms and renderers, including the Web and the Compatibility renderer (WebGL 2): plain canvas items and `StyleBox` drawing, no shaders, no threads, no files. Call the server from the main thread.

### Limitations

- 2D only; there are no 3D billboard bars.
- The bar size is in the unit's local space: bars get smaller when the camera zooms out (no screen-constant size).
- No damage trail, segments or radial fills. Use `TextureProgressBar` for a single radial bar.
- A unit drawn after another one covers that one's bar. Raise the bars with `RenderingServer.canvas_item_set_z_index(bar, 1)` if needed.
- Parents kept outside the scene tree (unit pools) are checked once per frame until they return to the tree or are freed.

Issues: #284, #285
