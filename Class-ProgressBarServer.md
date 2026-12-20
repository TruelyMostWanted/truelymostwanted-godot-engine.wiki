# ProgressBarServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#285](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/285)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A server for many world-space progress bars, such as health bars over units.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [bar_create](#bar_create)<br>
&emsp;3.2\. [bar_free](#bar_free)<br>
&emsp;3.3\. [bar_get_ratio](#bar_get_ratio)<br>
&emsp;3.4\. [bar_set_modulate](#bar_set_modulate)<br>
&emsp;3.5\. [bar_set_offset](#bar_set_offset)<br>
&emsp;3.6\. [bar_set_ratio](#bar_set_ratio)<br>
&emsp;3.7\. [bar_set_style](#bar_set_style)<br>
&emsp;3.8\. [bar_set_visible](#bar_set_visible)<br>
&emsp;3.9\. [bars_set_ratios](#bars_set_ratios)<br>
&emsp;3.10\. [get_bar_count](#get_bar_count)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


Draws progress bars attached to [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html)s without one node per bar. Each bar is a canvas item that is a child of its parent's canvas item, so it moves with the parent and is hidden with it at no per-frame cost. A bar is redrawn only when its ratio, visibility, offset or [ProgressBarStyle](Class-ProgressBarStyle) changes; bars that share [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html)es are batched by the renderer. Only bars whose style uses `ProgressBarStyle.FOLLOW_MODE_POSITION_ONLY` are updated once per frame.

When a parent is deleted, the server frees its bars on the next frame. Freeing them yourself with `bar_free()` (for example in [`Node._exit_tree()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-exit-tree)) is still the cleanest way.

The returned bar [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html) is the [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html) of the bar's canvas item: [RenderingServer](https://docs.godotengine.org/en/stable/classes/class_renderingserver.html) calls such as `RenderingServer.canvas_item_set_z_index()` work on it, but never free it with `RenderingServer.free_rid()`. Call the server from the main thread.

**C++ (GDExtension)**
```cpp
void Unit::_ready() {
	health_bar = ProgressBarServer::get_singleton()->bar_create(this, bar_style);
}

void Unit::_exit_tree() {
	ProgressBarServer::get_singleton()->bar_free(health_bar);
}

void Unit::take_damage(float p_health, float p_max_health) {
	ProgressBarServer::get_singleton()->bar_set_ratio(health_bar, p_health / p_max_health);
}
```

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `RID` | [bar_create](#bar_create)(parent: `CanvasItem`, style: `ProgressBarStyle`) |
| 0.1.0 | `void` | [bar_free](#bar_free)(bar: `RID`) |
| 0.1.0 | `float` | [bar_get_ratio](#bar_get_ratio)(bar: `RID`) const |
| 0.1.0 | `void` | [bar_set_modulate](#bar_set_modulate)(bar: `RID`, color: `Color`) |
| 0.1.0 | `void` | [bar_set_offset](#bar_set_offset)(bar: `RID`, offset: `Vector2`) |
| 0.1.0 | `void` | [bar_set_ratio](#bar_set_ratio)(bar: `RID`, ratio: `float`) |
| 0.1.0 | `void` | [bar_set_style](#bar_set_style)(bar: `RID`, style: `ProgressBarStyle`) |
| 0.1.0 | `void` | [bar_set_visible](#bar_set_visible)(bar: `RID`, visible: `bool`) |
| 0.1.0 | `void` | [bars_set_ratios](#bars_set_ratios)(bars: `RID[]`, ratios: `PackedFloat32Array`) |
| 0.1.0 | `int` | [get_bar_count](#get_bar_count)() const |

## Method Descriptions


### bar_create
`RID` **bar_create**(parent: `CanvasItem`, style: `ProgressBarStyle`)

Creates a bar drawn with `style` as a child of `parent`'s canvas item and returns its [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html). New bars are full (ratio `1.0`). Returns an empty [RID](https://docs.godotengine.org/en/stable/classes/class_rid.html) if `parent` or `style` is `null`.

### bar_free
`void` **bar_free**(bar: `RID`)

Frees the bar and its canvas item.

### bar_get_ratio
`float` **bar_get_ratio**(bar: `RID`) const

Returns the fill ratio of the bar, between `0.0` and `1.0`.

### bar_set_modulate
`void` **bar_set_modulate**(bar: `RID`, color: `Color`)

Multiplies the colors of the bar with `color`, for example to tint enemy bars red. Does not redraw the bar.

### bar_set_offset
`void` **bar_set_offset**(bar: `RID`, offset: `Vector2`)

Moves this bar by `offset` in addition to [`ProgressBarStyle.offset`](Class-ProgressBarStyle#offset), for example to stack a mana bar below a health bar that share a style.

### bar_set_ratio
`void` **bar_set_ratio**(bar: `RID`, ratio: `float`)

Sets the fill ratio of the bar. The value is clamped between `0.0` and `1.0`. The bar is redrawn only if the ratio changes.

### bar_set_style
`void` **bar_set_style**(bar: `RID`, style: `ProgressBarStyle`)

Draws the bar with another style, for example when a unit changes its team.

### bar_set_visible
`void` **bar_set_visible**(bar: `RID`, visible: `bool`)

Shows or hides the bar. A bar is also hidden when its parent is hidden, and by [`ProgressBarStyle.hide_when_full`](Class-ProgressBarStyle#hide_when_full) and [`ProgressBarStyle.hide_when_empty`](Class-ProgressBarStyle#hide_when_empty).

### bars_set_ratios
`void` **bars_set_ratios**(bars: `RID[]`, ratios: `PackedFloat32Array`)

Sets the ratios of many bars in one call: `bars[i]` gets `ratios[i]`. Both arrays must have the same size. Useful for data-oriented game code that updates thousands of units per frame.

### get_bar_count
`int` **get_bar_count**() const

Returns the number of bars that exist.

## Example

**GDScript**
```gdscript
@export var bar_style: ProgressBarStyle
var health_bar: RID

func _ready():
    health_bar = ProgressBarServer.bar_create(self, bar_style)

func _exit_tree():
    ProgressBarServer.bar_free(health_bar)

func take_damage(health, max_health):
    ProgressBarServer.bar_set_ratio(health_bar, health / max_health)
```

**C#**
```csharp
[Export]
public ProgressBarStyle BarStyle { get; set; }
private Rid _healthBar;

public override void _Ready()
{
    _healthBar = ProgressBarServer.BarCreate(this, BarStyle);
}

public override void _ExitTree()
{
    ProgressBarServer.BarFree(_healthBar);
}

public void TakeDamage(float health, float maxHealth)
{
    ProgressBarServer.BarSetRatio(_healthBar, health / maxHealth);
}
```

## Guides

- [Guide: World-Space Progress Bars](World-Space-Progress-Bars)
