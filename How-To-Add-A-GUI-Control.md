# How to add a GUI Control

A **Control** is a node of the user interface: `Button`, `Label`, `Tree`, `OptionButton`. This page shows how to add your own to the engine, so it appears in **Add Node** under Control, follows the theme, works with keyboard, mouse, touch and screen readers, and can be used from GDScript and C#.

The models to copy are three Controls of this fork, from small to big:

| Control | Base | What it shows you |
|---|---|---|
| [`LocaleOptionButton`](Locale-Option-Button) (#414) | `OptionButton` | extend an existing Control: no drawing, just behavior |
| [`SubtitleLabel`](Subtitle-Display) (#324) | `RichTextLabel` | extend a text Control that writes its own text |
| [`DataGrid`](Data-Grid) (#479) | `Control` | a Control from scratch: drawing, theme items, input, focus, accessibility |

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [Which base class?](#which-base-class)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Names and file layout](#names-and-file-layout)<br>
4\. [Step by step: extend an existing Control](#step-by-step-extend-an-existing-control)<br>
5\. [Step by step: a Control from scratch](#step-by-step-a-control-from-scratch)<br>
&emsp;5.1\. [Constructor: focus, clipping, children](#constructor-focus-clipping-children)<br>
&emsp;5.2\. [Theme items](#theme-items)<br>
&emsp;5.3\. [Default theme and editor theme](#default-theme-and-editor-theme)<br>
&emsp;5.4\. [Notifications: theme, size, draw](#notifications-theme-size-draw)<br>
&emsp;5.5\. [Minimum size](#minimum-size)<br>
&emsp;5.6\. [Input and focus](#input-and-focus)<br>
&emsp;5.7\. [Signals](#signals)<br>
&emsp;5.8\. [Accessibility](#accessibility)<br>
6\. [Register, icon, class reference](#register-icon-class-reference)<br>
7\. [Our rules](#our-rules)<br>
8\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
9\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## Which base class?

Start from the **closest existing Control**. You get its drawing, theme, input and accessibility for free.

| Your Control is mostly ... | Inherit |
|---|---|
| a button / a drop-down with special items | `Button`, `OptionButton` |
| text that it writes itself | `Label`, `RichTextLabel` |
| other Controls arranged together | a `Container` (`HBoxContainer`, …) |
| something that draws itself (tables, graphs, timelines) | `Control` |

Only inherit `Control` directly when nothing fits. Then you have to do everything in section 5 yourself.

Also ask: is it a Control **for games** (goes into `scene/gui/`, every project can use it) or **only for the editor** (goes into `editor/gui/`)? The fork's `DataGrid` is a game Control, and `EditorDataGrid` extends it with editor-only features.

## Where the files go

| What | Folder | Example |
|---|---|---|
| Game Controls | `scene/gui/<name>.h` / `.cpp` | `scene/gui/data_grid.*`, `scene/gui/locale_option_button.*`, `scene/gui/subtitle_label.*` |
| Editor-only Controls | `editor/gui/` | `editor/gui/editor_data_grid.*` |
| Registration | `scene/register_scene_types.cpp` (editor ones: `editor/register_editor_types.cpp`) | |
| Default look (games) | `scene/theme/default_theme.cpp` | `DataGrid` block |
| Editor look | `editor/themes/editor_theme_manager.cpp` | calls `EditorDataGrid::populate_editor_theme()` |
| Icon | `editor/icons/<ClassName>.svg` | `editor/icons/SubtitleLabel.svg` |
| Class reference | `doc/classes/<ClassName>.xml` | `doc/classes/DataGrid.xml` |
| Tests | `tests/scene/test_<name>.cpp` | |

## Names and file layout

Same rules as for any class ([How to add a new Node or Resource](How-To-Nodes-And-Resources#names-and-file-layout)), plus:

- The name says what it shows: `DataGrid`, `SubtitleLabel`, `LocaleOptionButton`. Reuse the Godot word of the base (`...Button`, `...Label`, `...Container`).
- **Theme item** names follow Godot: `font`, `font_size`, `font_color`, `panel`, `focus`, `h_separation`, `hovered`, `selected`. A user who knows `Tree` should find the same names in your Control.
- Inside the class, theme values live in a `struct ThemeCache { ... } theme_cache;`.

## Step by step: extend an existing Control

`LocaleOptionButton` is an `OptionButton` that fills itself with the project's languages. It draws nothing itself. See [`locale_option_button.h` (lines 41–84)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/locale_option_button.h#L41-L84):

```cpp
class LocaleOptionButton : public OptionButton {
	GDCLASS(LocaleOptionButton, OptionButton);

	StringName target;
	bool show_native_names = true;

	void _on_item_selected(int p_idx);
	void _on_locale_changed(const StringName &p_channel, const String &p_locale, const String &p_previous_locale);

protected:
	void _notification(int p_what);
	static void _bind_methods();

public:
	void set_target(const StringName &p_target);
	StringName get_target() const;
	void refresh();

	LocaleOptionButton();
};
```

It connects to an outside signal when it enters the tree and disconnects when it leaves, and it stays empty in the editor (otherwise its items would be saved into the scene). See [`locale_option_button.cpp` (lines 188–213)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/locale_option_button.cpp#L188-L213):

```cpp
void LocaleOptionButton::_notification(int p_what) {
	switch (p_what) {
		case NOTIFICATION_POSTINITIALIZE: {
			// Not in the constructor: it reaches the theme before the cache of the base class exists.
			set_auto_translate_mode(AUTO_TRANSLATE_MODE_DISABLED);
		} break;

		case NOTIFICATION_ENTER_TREE: {
			TranslationServer *translation_server = TranslationServer::get_singleton();
			if (translation_server != nullptr && !connected && !Engine::get_singleton()->is_editor_hint()) {
				translation_server->connect(SNAME("locale_changed"), callable_mp(this, &LocaleOptionButton::_on_locale_changed));
				connected = true;
			}
			refresh();
		} break;

		case NOTIFICATION_EXIT_TREE: {
			// ... disconnect again ...
		} break;
	}
}
```

Its own signal and properties are bound like for any class, [`locale_option_button.cpp` (lines 353–376)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/locale_option_button.cpp#L353-L376):

```cpp
ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "target", PROPERTY_HINT_ENUM_SUGGESTION, "interface,audio,subtitles"), "set_target", "get_target");
ADD_SIGNAL(MethodInfo("locale_selected", PropertyInfo(Variant::STRING, "locale")));
```

That's all: no theme items, no drawing. The look comes from `OptionButton`. `SubtitleLabel` works the same way on top of `RichTextLabel` ([`subtitle_label.h` (lines 41–42)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/subtitle_label.h#L41-L42)).

## Step by step: a Control from scratch

### Constructor: focus, clipping, children

Set the basic behavior once in the constructor. [`data_grid.cpp` (lines 2262–2274)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/data_grid.cpp#L2262-L2274):

```cpp
DataGrid::DataGrid() {
	set_focus_mode(FOCUS_ALL);    // Can get keyboard focus (click and Tab).
	set_clip_contents(true);      // Nothing is drawn outside its rect.
	set_default_cursor_shape(CURSOR_ARROW);
	h_scroll = memnew(HScrollBar);
	v_scroll = memnew(VScrollBar);
	h_scroll->hide();
	v_scroll->hide();
	add_child(h_scroll, false, INTERNAL_MODE_FRONT); // Internal: not shown in the scene tree, not saved.
	add_child(v_scroll, false, INTERNAL_MODE_FRONT);
	h_scroll->connect(SceneStringName(value_changed), callable_mp(this, &DataGrid::_scroll_changed));
	v_scroll->connect(SceneStringName(value_changed), callable_mp(this, &DataGrid::_scroll_changed));
}
```

Child Controls you create yourself are **internal** (`INTERNAL_MODE_FRONT`/`BACK`). Otherwise they appear in the user's scene and get saved.

Don't read theme values in the constructor: the theme isn't there yet.

### Theme items

Never hard-code colors, fonts or margins. Every look value is a **theme item**, so users can restyle your Control with a `Theme`. Three steps:

**1. A cache struct in the header**, [`data_grid.h` (lines 145–172)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/data_grid.h#L145-L172):

```cpp
struct ThemeCache {
	Ref<StyleBox> panel_style;
	Ref<StyleBox> focus_style;
	Ref<Font> font;
	int font_size = 0;
	Color font_color;
	Ref<Texture2D> checked;
	int h_separation = 0;
	int v_separation = 0;
} theme_cache;
```

**2. Bind each item** at the end of `_bind_methods()`, [`data_grid.cpp` (lines 2234–2259)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/data_grid.cpp#L2234-L2259):

```cpp
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataGrid, panel_style, "panel"); // Field name differs from the theme name.
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataGrid, focus_style, "focus");
BIND_THEME_ITEM(Theme::DATA_TYPE_FONT, DataGrid, font);                              // Same name.
BIND_THEME_ITEM(Theme::DATA_TYPE_FONT_SIZE, DataGrid, font_size);
BIND_THEME_ITEM(Theme::DATA_TYPE_COLOR, DataGrid, font_color);
BIND_THEME_ITEM(Theme::DATA_TYPE_ICON, DataGrid, checked);
BIND_THEME_ITEM(Theme::DATA_TYPE_CONSTANT, DataGrid, h_separation);
```

The engine fills `theme_cache` for you whenever the theme changes. The items also appear under **Theme Overrides** in the Inspector.

**3. Use the cache** when drawing: `theme_cache.font`, `theme_cache.panel_style`, … Never call `get_theme_color()` in `_draw` for every cell; the cache is much faster.

### Default theme and editor theme

Every theme item needs a **default value**, or the Control is invisible / uses zero. Games get it from `scene/theme/default_theme.cpp`. The fork's `DataGrid` copies the look of `Tree`, [`default_theme.cpp` (lines 969–993)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/theme/default_theme.cpp#L969-L993):

```cpp
// DataGrid (fork, #479): the look of Tree.
theme->set_stylebox(SceneStringName(panel), "DataGrid", make_flat_stylebox(style_normal_color, 4, 4, 4, 5));
theme->set_stylebox("focus", "DataGrid", focus);
theme->set_font(SceneStringName(font), "DataGrid", Ref<Font>());   // Null = the default font.
theme->set_font_size(SceneStringName(font_size), "DataGrid", -1);  // -1 = the default size.
theme->set_color(SceneStringName(font_color), "DataGrid", control_font_low_color);
theme->set_icon("checked", "DataGrid", icons["checked"]);
theme->set_constant("h_separation", "DataGrid", Math::round(4 * scale)); // Scaled for HiDPI.
```

The **editor** has its own theme. If your Control is also used in the editor (in a dock), give it the editor look as well. `DataGrid` takes it from the editor's `Tree`, [`editor_data_grid.cpp` (lines 328–351)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/gui/editor_data_grid.cpp#L328-L351), called from `editor/themes/editor_theme_manager.cpp`:

```cpp
void EditorDataGrid::populate_editor_theme(const Ref<Theme> &p_theme) {
	const StringName tree = SNAME("Tree");
	const StringName grid = SNAME("DataGrid");
	for (const char *style_name : { "panel", "focus", "title_button_normal", "hovered", "selected", "selected_focus", "cursor", "cursor_unfocused" }) {
		p_theme->set_stylebox(style_name, grid, p_theme->get_stylebox(style_name, tree));
	}
	// ... colors, fonts, sizes, icons, constants ...
}
```

Copying from a similar Control is a good trick: when someone changes the editor theme, your Control follows.

### Notifications: theme, size, draw

Three notifications do most of the work. [`data_grid.cpp` (lines 688–705)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/data_grid.cpp#L688-L705):

```cpp
void DataGrid::_notification(int p_what) {
	switch (p_what) {
		case NOTIFICATION_THEME_CHANGED: {
			// Fonts and sizes may differ now: throw away what was measured with the old ones.
			text_cache.clear();
			update_minimum_size();
			queue_redraw();
		} break;

		case NOTIFICATION_RESIZED: {
			_update_scrollbars();
			queue_redraw();
		} break;

		case NOTIFICATION_DRAW: {
			if (theme_cache.panel_style.is_valid()) {
				draw_style_box(theme_cache.panel_style, Rect2(Point2(), get_size()));
			}
			// ... draw only what is visible ...
		} break;
	}
}
```

- `NOTIFICATION_DRAW`: draw with `draw_style_box()`, `draw_string()`, `draw_line()`, `draw_texture()`. Coordinates are local, `(0, 0)` is the top-left corner.
- Never draw from anywhere else. When something changes, call **`queue_redraw()`**; the engine draws once at the end of the frame, no matter how often you asked.
- Draw **only what is visible**. `DataGrid` draws the visible rows only, so 100,000 rows are as fast as 10 ([Data Grid](Data-Grid)).

### Minimum size

`get_minimum_size()` tells containers how small your Control may get. Compute it from the theme. [`data_grid.cpp` (lines 2005–2009)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/data_grid.cpp#L2005-L2009):

```cpp
Size2 DataGrid::get_minimum_size() const {
	Size2 size = theme_cache.panel_style.is_valid() ? theme_cache.panel_style->get_minimum_size() : Size2();
	size.y += _get_title_height() + _get_row_height();
	return size;
}
```

When anything that affects it changes (theme, text, a property), call `update_minimum_size()`.

### Input and focus

Override `gui_input()`. It only gets events that hit your Control (or that arrive while it has focus). [`data_grid.cpp` (line 1786)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/data_grid.cpp#L1786):

```cpp
void DataGrid::gui_input(const Ref<InputEvent> &p_event) {
	ERR_FAIL_COND(p_event.is_null());
	const Ref<InputEventMouseMotion> motion = p_event;
	if (motion.is_valid()) {
		// hover ...
	}
	// mouse buttons, keys (with p_event->is_action("ui_up") etc.), touch ...
}
```

- Use **input actions** (`ui_up`, `ui_accept`, `ui_cancel`, `ui_copy`, …) for keys, not raw key codes, so remapping and gamepads work.
- Call `accept_event()` when you handled an event, so it doesn't reach other nodes.
- Show focus: redraw on `NOTIFICATION_FOCUS_ENTER` / `FOCUS_EXIT` and draw the `focus` style box while `has_focus()`.
- Think of **touch** (Android, iOS, Web on phones): no hover, drag to scroll, bigger hit areas.

### Signals

Tell the game what happened, in the words of your Control. [`data_grid.cpp` (lines 2219–2227)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/data_grid.cpp#L2219-L2227):

```cpp
ADD_SIGNAL(MethodInfo("cell_activated", PropertyInfo(Variant::INT, "row"), PropertyInfo(Variant::INT, "column")));
ADD_SIGNAL(MethodInfo("selection_changed"));
```

Copy the names of similar Godot signals (`item_selected`, `item_activated`, `text_changed`) where they fit.

### Accessibility

Godot 4.8 has screen reader support through the `AccessibilityServer`. Built-in Controls already do it; a Control from scratch must say what it is. Handle `NOTIFICATION_ACCESSIBILITY_UPDATE` and call `queue_accessibility_update()` whenever the content changes (next to `queue_redraw()`). [`data_grid.cpp` (lines 940–944)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/gui/data_grid.cpp#L940-L944):

```cpp
void DataGrid::_update_accessibility() {
	const RID element = get_accessibility_element();
	ERR_FAIL_COND(element.is_null());
	AccessibilityServer *server = AccessibilityServer::get_singleton();
	server->update_set_role(element, AccessibilityServerEnums::AccessibilityRole::ROLE_TABLE);
	// ... actions (scroll), rows, cells, the focused cell ...
}
```

At least set a **role** (button, list, table, …) and a name/value. Look at the closest built-in Control (`Tree`, `ItemList`, `Button`) to see which calls it makes.

## Register, icon, class reference

```cpp
// scene/register_scene_types.cpp, next to the other GUI classes (lines 640–646):
GDREGISTER_CLASS(LocaleOptionButton);
GDREGISTER_CLASS(SubtitleLabel); // Fork: subtitle display (#324).
GDREGISTER_CLASS(DataGrid); // Fork: virtualized table control (#479).
```

See [`register_scene_types.cpp` (lines 640–646)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/register_scene_types.cpp#L640-L646).

- **Icon:** `editor/icons/<ClassName>.svg`, in the **green** of Control icons (copy one, e.g. `editor/icons/OptionButton.svg`). Without one, the icon of the base class is used (`LocaleOptionButton` and `DataGrid` have none yet).
- **Class reference:** `doc/classes/<ClassName>.xml` via `--doctool`, including a description for **every theme item** (they appear in the "Theme Properties" section).
- Editor-only Controls are registered with `GDREGISTER_INTERNAL_CLASS` in `editor/register_editor_types.cpp`, like `EditorDataGrid`.

Details for all three: [How to add a new Node or Resource](How-To-Nodes-And-Resources#icon-class-reference-tests).

## Our rules

- **Extend before you rebuild.** A new behavior on top of `OptionButton` beats a new drop-down from scratch.
- **Reuse our Controls.** Tables use `DataGrid`, not a `Tree` with thousands of items.
- **Everything from the theme**, with defaults in the game theme and in the editor theme.
- **Scale with the theme:** sizes from theme constants (default theme uses `scale`, editor code uses `EDSCALE`). No pixel numbers in `_draw`.
- **Narrow must work:** long text wraps or is clipped with an ellipsis, rows of buttons wrap (`HFlowContainer`).
- **Events, not polling:** redraw on signals and notifications, don't process every frame. Use internal process only while something moves (`DataGrid` only while touch scrolling coasts).
- **All platforms:** mouse, keyboard, gamepad (focus + `ui_*` actions), touch, and the Web.
- **Accessible:** role and name for screen readers.

## Can I do this from GDScript, C# or GDExtension?

Yes. A script can extend any Control, draw in `_draw()`, size itself in `_get_minimum_size()` and handle `_gui_input()`. Theme items are read with `get_theme_color()` & co.; adding *new* theme item types for your class to a `Theme` works, but they aren't listed under Theme Overrides like engine ones.

**GDScript**
```gdscript
@tool
@icon("res://icons/meter.svg")
class_name Meter
extends Control

signal value_changed(value: float)

@export_range(0.0, 1.0) var value := 0.5:
	set(v):
		value = clampf(v, 0.0, 1.0)
		queue_redraw()
		value_changed.emit(value)

func _init() -> void:
	focus_mode = Control.FOCUS_ALL

func _get_minimum_size() -> Vector2:
	return Vector2(64, 16)

func _draw() -> void:
	var bar := get_theme_color("font_color", "Label")
	draw_rect(Rect2(Vector2.ZERO, size), Color(bar, 0.2))
	draw_rect(Rect2(Vector2.ZERO, Vector2(size.x * value, size.y)), bar)

func _gui_input(event: InputEvent) -> void:
	if event.is_action_pressed("ui_right"):
		value += 0.1
		accept_event()
	elif event.is_action_pressed("ui_left"):
		value -= 0.1
		accept_event()
```

**C#**
```csharp
using Godot;

[Tool, GlobalClass, Icon("res://icons/meter.svg")]
public partial class Meter : Control
{
    [Signal]
    public delegate void ValueChangedEventHandler(float value);

    private float _value = 0.5f;

    [Export(PropertyHint.Range, "0,1")]
    public float Value
    {
        get => _value;
        set
        {
            _value = Mathf.Clamp(value, 0f, 1f);
            QueueRedraw();
            EmitSignal(SignalName.ValueChanged, _value);
        }
    }

    public override Vector2 _GetMinimumSize()
    {
        return new Vector2(64, 16);
    }

    public override void _Draw()
    {
        Color bar = GetThemeColor("font_color", "Label");
        DrawRect(new Rect2(Vector2.Zero, Size), new Color(bar, 0.2f));
        DrawRect(new Rect2(Vector2.Zero, new Vector2(Size.X * Value, Size.Y)), bar);
    }
}
```

**C++ (GDExtension)**: the same with `godot_cpp`: subclass `Control`, override `_draw()`, `_get_minimum_size()`, `_gui_input()` (note the leading underscore), register with `GDREGISTER_CLASS` at `MODULE_INITIALIZATION_LEVEL_SCENE`.

Engine or script? Put a Control into the engine when every game of ours should have it, when it must be fast with lots of data (drawing thousands of items), or when it needs theme items, accessibility or internals that scripts can't reach.

## Checklist and common mistakes

- [ ] Closest existing base class chosen; game (`scene/gui/`) or editor (`editor/gui/`) decided.
- [ ] Constructor: focus mode, clipping, internal children; no theme access.
- [ ] Every look value is a theme item: `ThemeCache` + `BIND_THEME_ITEM`, defaults in `default_theme.cpp`, editor look if used in the editor.
- [ ] `THEME_CHANGED` → `update_minimum_size()` + `queue_redraw()`; `RESIZED` handled; draws only what's visible.
- [ ] `get_minimum_size()` from theme values.
- [ ] `gui_input()` with `ui_*` actions, `accept_event()`, visible focus, touch thought through.
- [ ] Signals named like Godot's; properties bound with hints.
- [ ] Accessibility role/name; `queue_accessibility_update()` on changes.
- [ ] `GDREGISTER_CLASS`, icon, class reference including theme items, unit test.
- [ ] Playtest: game theme and editor theme, narrow and wide, keyboard only, touch (or emulated), no errors in the Output.

Typical errors:

- *The Control is invisible or has size 0* → no default theme values, or `get_minimum_size()` returns zero and no anchors/size flags are set.
- *Theme overrides in the Inspector don't change anything* → you read a hard-coded value or a different name than the bound one.
- *Children show up in the scene tree and get saved* → added without `INTERNAL_MODE_*`.
- *It's slow with lots of data* → drawing everything instead of the visible part, or `get_theme_*()` calls inside `_draw` loops.
- *Arrow keys do nothing* → `focus_mode` is `FOCUS_NONE`, or you check raw keys instead of `ui_*` actions.

See also: [How to add a new Node or Resource](How-To-Nodes-And-Resources), [How to add a dock](How-To-Add-A-Dock), [Data Grid](Data-Grid).
