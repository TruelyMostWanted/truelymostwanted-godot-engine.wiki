# How to add a GUI Control

A **Control** is a node of the user interface: `Button`, `Label`, `Tree`, `OptionButton`. This page adds your own to the engine, so it shows up in **Add Node** under Control, follows the theme, works with keyboard, mouse, touch and screen readers, and is usable from GDScript and C#.

Models to copy, small to big:

| Control | Base | Shows you |
|---|---|---|
| [`LocaleOptionButton`](Locale-Option-Button) (#414) | `OptionButton` | extend a Control: no drawing, just behavior |
| [`SubtitleLabel`](Subtitle-Display) (#324) | `RichTextLabel` | extend a text Control |
| [`DataTableGrid`](Data-Table-Grid) (#479) | `Control` | from scratch: drawing, theme, input, focus, accessibility |

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Which base class?](#which-base-class)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Naming](#naming)<br>
5\. [Step 1: Extend an existing Control](#step-1-extend-an-existing-control)<br>
6\. [Step 2: Constructor (from scratch)](#step-2-constructor-from-scratch)<br>
7\. [Step 3: Theme items](#step-3-theme-items)<br>
8\. [Step 4: Default theme and editor theme](#step-4-default-theme-and-editor-theme)<br>
9\. [Step 5: Notifications and drawing](#step-5-notifications-and-drawing)<br>
10\. [Step 6: Minimum size](#step-6-minimum-size)<br>
11\. [Step 7: Input and focus](#step-7-input-and-focus)<br>
12\. [Step 8: Signals](#step-8-signals)<br>
13\. [Step 9: Accessibility](#step-9-accessibility)<br>
14\. [Step 10: Register, icon, class reference](#step-10-register-icon-class-reference)<br>
15\. [Watch out](#watch-out)<br>
16\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
17\. [Checklist](#checklist)
<!-- /toc -->

## At a glance

1. Pick the closest existing base class.
2. Game Control in `scene/gui/`, editor-only in `editor/gui/`.
3. Extending? Add behavior and bind it. Done.
4. From scratch: constructor, theme items, `_notification`, minimum size, `gui_input`, signals, accessibility.
5. Give every theme item a default (game theme and editor theme).
6. Register, icon, class reference, test.

## Which base class?

Start from the **closest existing Control**: you get its drawing, theme, input and accessibility for free.

| Your Control is mostly ... | Inherit |
|---|---|
| a button or drop-down with special items | `Button`, `OptionButton` |
| text it writes itself | `Label`, `RichTextLabel` |
| other Controls arranged together | a `Container` |
| something that draws itself (tables, graphs, timelines) | `Control` |

- Inherit `Control` directly only when nothing fits.
- Game Control (every project can use it) or editor-only? `DataTableGrid` is a game Control; `EditorDataTableGrid` extends it with editor features.

## Where the files go

| What | Where |
|---|---|
| Game Controls | [`scene/gui/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/gui): `data_table_grid.*`, `locale_option_button.*`, `subtitle_label.*` |
| Editor-only Controls | [`editor/gui/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/gui): `editor_data_table_grid.*` |
| Registration | [`scene/register_scene_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/register_scene_types.cpp); editor: [`editor/register_editor_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/register_editor_types.cpp) |
| Default look (games) | [`scene/theme/default_theme.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/theme/default_theme.cpp) |
| Editor look | [`editor/themes/editor_theme_manager.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/themes/editor_theme_manager.cpp) |
| Icon | [`editor/icons/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/editor/icons) `<ClassName>.svg` |
| Class reference | [`doc/classes/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/doc/classes) `<ClassName>.xml` |
| Tests | [`tests/scene/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/tests/scene) `test_<name>.cpp` |

## Naming

- Same rules as [any class](How-To-Nodes-And-Resources#names-and-file-layout). The name says what it shows; reuse the base word (`...Button`, `...Label`).
- **Theme item** names follow Godot: `font`, `font_size`, `font_color`, `panel`, `focus`, `h_separation`, `hovered`, `selected`. Someone who knows `Tree` finds the same names.
- Theme values live in `struct ThemeCache { ... } theme_cache;`.

## Step 1: Extend an existing Control

`LocaleOptionButton` is an `OptionButton` that fills itself with the project languages. It draws nothing.

- The class and its few members:

<!-- embed: scene/gui/locale_option_button.h#L41-L45 -->
```cpp
class LocaleOptionButton : public OptionButton {
    GDCLASS(LocaleOptionButton, OptionButton);

    StringName target;
    bool show_native_names = true;
```
<sub>[`scene/gui/locale_option_button.h`, lines 41–45](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/locale_option_button.h#L41-L45)</sub>
<!-- /embed -->

- It connects to an outside signal when it enters the tree and disconnects when it leaves. It stays empty in the editor, otherwise its items would be saved into the scene.

<!-- embed: scene/gui/locale_option_button.cpp#L188-L204 -->
```cpp
void LocaleOptionButton::_notification(int p_what) {
    switch (p_what) {
        case NOTIFICATION_POSTINITIALIZE: {
            // Native names must not go through the translation of the interface. Not in the constructor: it
            // reaches the theme before the cache of the base class exists.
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
```
<sub>[`scene/gui/locale_option_button.cpp`, lines 188–204](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/locale_option_button.cpp#L188-L204)</sub>
<!-- /embed -->

- Properties and the signal are bound like on any class:

<!-- embed: scene/gui/locale_option_button.cpp#L370 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "target", PROPERTY_HINT_ENUM_SUGGESTION, "interface,audio,subtitles"), "set_target", "get_target");
```
<sub>[`scene/gui/locale_option_button.cpp`, line 370](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/locale_option_button.cpp#L370)</sub>
<!-- /embed -->

<!-- embed: scene/gui/locale_option_button.cpp#L375 -->
```cpp
ADD_SIGNAL(MethodInfo("locale_selected", PropertyInfo(Variant::STRING, "locale")));
```
<sub>[`scene/gui/locale_option_button.cpp`, line 375](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/locale_option_button.cpp#L375)</sub>
<!-- /embed -->

- No theme items, no drawing: the look comes from `OptionButton`. `SubtitleLabel` does the same on `RichTextLabel`.

## Step 2: Constructor (from scratch)

- Set focus, clipping and children once. Child Controls you create are **internal** (`INTERNAL_MODE_FRONT` / `BACK`), or they appear in the user scene and get saved.
- Do not read theme values here: the theme is not there yet.

<!-- embed: scene/gui/data_table_grid.cpp#L2262-L2274 -->
```cpp
DataTableGrid::DataTableGrid() {
    set_focus_mode(FOCUS_ALL);
    set_clip_contents(true);
    set_default_cursor_shape(CURSOR_ARROW);
    h_scroll = memnew(HScrollBar);
    v_scroll = memnew(VScrollBar);
    h_scroll->hide();
    v_scroll->hide();
    add_child(h_scroll, false, INTERNAL_MODE_FRONT);
    add_child(v_scroll, false, INTERNAL_MODE_FRONT);
    h_scroll->connect(SceneStringName(value_changed), callable_mp(this, &DataTableGrid::_scroll_changed));
    v_scroll->connect(SceneStringName(value_changed), callable_mp(this, &DataTableGrid::_scroll_changed));
}
```
<sub>[`scene/gui/data_table_grid.cpp`, lines 2262–2274](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.cpp#L2262-L2274)</sub>
<!-- /embed -->

## Step 3: Theme items

Never hard-code colors, fonts or margins. Every look value is a **theme item**, so users can restyle your Control.

- A cache struct in the header:

<!-- embed: scene/gui/data_table_grid.h#L145-L172 -->
```cpp
struct ThemeCache {
    Ref<StyleBox> panel_style;
    Ref<StyleBox> focus_style;
    Ref<StyleBox> title_button_style;
    Ref<StyleBox> hovered_style;
    Ref<StyleBox> selected_style;
    Ref<StyleBox> selected_focus_style;
    Ref<StyleBox> cursor_style;
    Ref<StyleBox> cursor_unfocused_style;

    Ref<Font> font;
    int font_size = 0;
    Ref<Font> title_button_font;
    int title_button_font_size = 0;
    Color font_color;
    Color font_selected_color;
    Color font_disabled_color;
    Color title_button_color;
    Color guide_color;

    Ref<Texture2D> checked;
    Ref<Texture2D> unchecked;
    Ref<Texture2D> sort_ascending;
    Ref<Texture2D> sort_descending;

    int h_separation = 0;
    int v_separation = 0;
} theme_cache;
```
<sub>[`scene/gui/data_table_grid.h`, lines 145–172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.h#L145-L172)</sub>
<!-- /embed -->

- Bind each item at the end of `_bind_methods()`. The engine fills the cache whenever the theme changes, and the items show under **Theme Overrides**:

<!-- embed: scene/gui/data_table_grid.cpp#L2234-L2242 -->
```cpp
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataTableGrid, panel_style, "panel");
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataTableGrid, focus_style, "focus");
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataTableGrid, title_button_style, "title_button_normal");
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataTableGrid, hovered_style, "hovered");
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataTableGrid, selected_style, "selected");
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataTableGrid, selected_focus_style, "selected_focus");
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataTableGrid, cursor_style, "cursor");
BIND_THEME_ITEM_CUSTOM(Theme::DATA_TYPE_STYLEBOX, DataTableGrid, cursor_unfocused_style, "cursor_unfocused");
```
<sub>[`scene/gui/data_table_grid.cpp`, lines 2234–2242](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.cpp#L2234-L2242)</sub>
<!-- /embed -->

- Draw with `theme_cache.font`, `theme_cache.panel_style`. Never call `get_theme_color()` per cell in `_draw`.

## Step 4: Default theme and editor theme

- Every item needs a **default**, or the Control is invisible or zero. Games: `default_theme.cpp`. `DataTableGrid` copies the look of `Tree`:

<!-- embed: scene/theme/default_theme.cpp#L969-L979 -->
```cpp
// DataTableGrid (fork, #479): the look of Tree.

theme->set_stylebox(SceneStringName(panel), "DataTableGrid", make_flat_stylebox(style_normal_color, 4, 4, 4, 5));
theme->set_stylebox("focus", "DataTableGrid", focus);
theme->set_stylebox("title_button_normal", "DataTableGrid", make_flat_stylebox(style_pressed_color, 4, 4, 4, 4));
theme->set_stylebox("hovered", "DataTableGrid", make_flat_stylebox(Color(1, 1, 1, 0.07)));
theme->set_stylebox("selected", "DataTableGrid", make_flat_stylebox(style_selected_color));
theme->set_stylebox("selected_focus", "DataTableGrid", make_flat_stylebox(style_selected_color));
theme->set_stylebox("cursor", "DataTableGrid", focus);
theme->set_stylebox("cursor_unfocused", "DataTableGrid", focus);
theme->set_font(SceneStringName(font), "DataTableGrid", Ref<Font>());
```
<sub>[`scene/theme/default_theme.cpp`, lines 969–979](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/theme/default_theme.cpp#L969-L979)</sub>
<!-- /embed -->

- Used in a dock? Give it the editor look too. `DataTableGrid` takes it from the editor `Tree` (called from `editor_theme_manager.cpp`), so it follows editor theme changes:

<!-- embed: editor/gui/editor_data_table_grid.cpp#L250-L260 -->
```cpp
void EditorDataTableGrid::populate_editor_theme(const Ref<Theme> &p_theme) {
    const StringName tree = SNAME("Tree");
    const StringName grid = SNAME("DataTableGrid");
    for (const char *style_name : { "panel", "focus", "title_button_normal", "hovered", "selected", "selected_focus", "cursor", "cursor_unfocused" }) {
        p_theme->set_stylebox(style_name, grid, p_theme->get_stylebox(style_name, tree));
    }
    p_theme->set_stylebox("title_type_chip", grid, p_theme->get_stylebox("hovered", tree));
    for (const char *color_name : { "font_color", "font_selected_color", "font_disabled_color", "title_button_color", "guide_color" }) {
        p_theme->set_color(color_name, grid, p_theme->get_color(color_name, tree));
    }
    for (const char *font_name : { "font", "title_button_font" }) {
```
<sub>[`editor/gui/editor_data_table_grid.cpp`, lines 250–260](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/cb3ad56ea71ccbcd8e6c737f7edc13c4fb270338/editor/gui/editor_data_table_grid.cpp#L250-L260)</sub>
<!-- /embed -->

## Step 5: Notifications and drawing

- Theme change: throw away measured data, update minimum size, redraw. Resize: update scroll bars.

<!-- embed: scene/gui/data_table_grid.cpp#L688-L704 -->
```cpp
void DataTableGrid::_notification(int p_what) {
    switch (p_what) {
        case NOTIFICATION_THEME_CHANGED: {
            _queue_layout();
            text_cache.clear();
            for (ColumnView &view : column_views) {
                view.auto_width = -1;
            }
            _update_scrollbars();
            update_minimum_size();
            queue_redraw();
        } break;

        case NOTIFICATION_RESIZED: {
            _update_scrollbars();
            _place_cell_editor();
            queue_redraw();
```
<sub>[`scene/gui/data_table_grid.cpp`, lines 688–704](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.cpp#L688-L704)</sub>
<!-- /embed -->

- Draw only in `NOTIFICATION_DRAW` (`draw_style_box()`, `draw_string()`, `draw_line()`). Coordinates are local, `(0, 0)` top-left.
- When something changes call **`queue_redraw()`**. The engine draws once per frame however often you ask.
- Draw **only what is visible**: `DataTableGrid` with 100,000 rows is as fast as with 10 ([Data Grid](Data-Table-Grid)).

## Step 6: Minimum size

- Containers ask `get_minimum_size()`. Compute it from the theme; call `update_minimum_size()` when theme, text or a property changes.

<!-- embed: scene/gui/data_table_grid.cpp#L2005-L2009 -->
```cpp
Size2 DataTableGrid::get_minimum_size() const {
    Size2 size = theme_cache.panel_style.is_valid() ? theme_cache.panel_style->get_minimum_size() : Size2();
    size.y += _get_title_height() + _get_row_height();
    return size;
}
```
<sub>[`scene/gui/data_table_grid.cpp`, lines 2005–2009](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.cpp#L2005-L2009)</sub>
<!-- /embed -->

## Step 7: Input and focus

- Override `gui_input()`; it gets events that hit your Control or arrive while it has focus.

<!-- embed: scene/gui/data_table_grid.cpp#L1786-L1789 -->
```cpp
void DataTableGrid::gui_input(const Ref<InputEvent> &p_event) {
    ERR_FAIL_COND(p_event.is_null());
    if (table.is_null()) {
        return;
```
<sub>[`scene/gui/data_table_grid.cpp`, lines 1786–1789](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.cpp#L1786-L1789)</sub>
<!-- /embed -->

- Use **input actions** (`ui_up`, `ui_accept`, `ui_cancel`, `ui_copy`), not raw keys, so remapping and gamepads work.
- Call `accept_event()` when you handled the event.
- Show focus: redraw on `NOTIFICATION_FOCUS_ENTER` / `FOCUS_EXIT`, draw the `focus` style box while `has_focus()`.
- Think of **touch** (Android, iOS, phone Web): no hover, drag to scroll, bigger hit areas.

## Step 8: Signals

- Say what happened in the words of your Control. Copy Godot names where they fit (`item_selected`, `item_activated`, `text_changed`).

<!-- embed: scene/gui/data_table_grid.cpp#L2220 -->
```cpp
ADD_SIGNAL(MethodInfo("cell_activated", PropertyInfo(Variant::INT, "row"), PropertyInfo(Variant::INT, "column")));
```
<sub>[`scene/gui/data_table_grid.cpp`, line 2220](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.cpp#L2220)</sub>
<!-- /embed -->

<!-- embed: scene/gui/data_table_grid.cpp#L2224 -->
```cpp
ADD_SIGNAL(MethodInfo("selection_changed"));
```
<sub>[`scene/gui/data_table_grid.cpp`, line 2224](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.cpp#L2224)</sub>
<!-- /embed -->

## Step 9: Accessibility

- Godot 4.8 has screen reader support. A Control from scratch must say what it is: handle `NOTIFICATION_ACCESSIBILITY_UPDATE`, call `queue_accessibility_update()` next to `queue_redraw()`.

<!-- embed: scene/gui/data_table_grid.cpp#L940-L944 -->
```cpp
void DataTableGrid::_update_accessibility() {
    const RID element = get_accessibility_element();
    ERR_FAIL_COND(element.is_null());
    AccessibilityServer *server = AccessibilityServer::get_singleton();
    server->update_set_role(element, AccessibilityServerEnums::AccessibilityRole::ROLE_TABLE);
```
<sub>[`scene/gui/data_table_grid.cpp`, lines 940–944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/gui/data_table_grid.cpp#L940-L944)</sub>
<!-- /embed -->

- At least a **role** and a name or value. Look at `Tree`, `ItemList` or `Button`.

## Step 10: Register, icon, class reference

<!-- embed: scene/register_scene_types.cpp#L640-L646 -->
```cpp
GDREGISTER_CLASS(LocaleOptionButton);
GDREGISTER_CLASS(SpinBox);
GDREGISTER_CLASS(ColorPicker);
GDREGISTER_CLASS(ColorPickerButton);
GDREGISTER_CLASS(RichTextLabel);
GDREGISTER_CLASS(SubtitleLabel); // Fork: subtitle display (#324).
GDREGISTER_CLASS(DataTableGrid); // Fork: virtualized table control (#479).
```
<sub>[`scene/register_scene_types.cpp`, lines 640–646](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/register_scene_types.cpp#L640-L646)</sub>
<!-- /embed -->

- **Icon:** `editor/icons/<ClassName>.svg` in the **green** of Control icons (copy `OptionButton.svg`). Without one the base icon is used.
- **Class reference:** `doc/classes/<ClassName>.xml` via `--doctool`, with a description for **every theme item**.
- Editor-only Controls use `GDREGISTER_INTERNAL_CLASS` in `editor/register_editor_types.cpp`, like `EditorDataTableGrid`.
- Details: [How to add a new Node or Resource](How-To-Nodes-And-Resources#icon-class-reference-tests).

## Watch out

- **Extend before you rebuild.** New behavior on `OptionButton` beats a new drop-down.
- **Reuse our Controls.** Tables use `DataTableGrid`, not a `Tree` with thousands of items.
- **Everything from the theme**, defaults in game theme and editor theme. Sizes from theme constants (`scale` in the default theme, `EDSCALE` in editor code), no pixel numbers in `_draw`.
- **Narrow must work:** wrap or ellipsis; rows of buttons wrap (`HFlowContainer`).
- **Events, not polling.** Internal process only while something moves.
- **All platforms:** mouse, keyboard, gamepad, touch, Web.
- Control invisible or size 0 -> no default theme values, or `get_minimum_size()` is zero.
- Theme Overrides do nothing -> you read a hard-coded value or another name than the bound one.
- Children show up in the scene tree -> added without `INTERNAL_MODE_*`.
- Slow with lots of data -> drawing everything, or `get_theme_*()` inside `_draw` loops.
- Arrow keys do nothing -> `focus_mode` is `FOCUS_NONE`, or raw keys instead of `ui_*` actions.

## From GDScript, C# or GDExtension?

Yes. A script extends any Control, draws in `_draw()`, sizes itself in `_get_minimum_size()`, handles `_gui_input()`, reads theme items with `get_theme_color()` and friends. Added theme items do not show under Theme Overrides like engine ones. Made-up example:

```gdscript
@tool
class_name Meter
extends Control

@export_range(0.0, 1.0) var value := 0.5:
	set(v):
		value = clampf(v, 0.0, 1.0)
		queue_redraw()
func _get_minimum_size() -> Vector2: return Vector2(64, 16)
func _draw() -> void: draw_rect(Rect2(Vector2.ZERO, Vector2(size.x * value, size.y)), get_theme_color("font_color", "Label"))
```

- **C#:** the same with `[Tool, GlobalClass]`, `_GetMinimumSize()`, `_Draw()`, `QueueRedraw()`, `[Export(PropertyHint.Range, "0,1")]`.
- **GDExtension (C++):** subclass `Control` in `godot_cpp`, override `_draw()`, `_get_minimum_size()`, `_gui_input()` (leading underscore), `GDREGISTER_CLASS` at the scene level.
- Put it in the **engine** when every game should have it, when it must be fast with lots of data, or when it needs theme items, accessibility or internals scripts cannot reach.

## Checklist

- [ ] Closest base class; game or editor decided.
- [ ] Constructor: focus mode, clipping, internal children; no theme access.
- [ ] Every look value is a theme item: `ThemeCache`, `BIND_THEME_ITEM`, defaults, editor look.
- [ ] `THEME_CHANGED` -> `update_minimum_size()` + `queue_redraw()`; `RESIZED` handled; only visible parts drawn.
- [ ] `get_minimum_size()` from the theme.
- [ ] `gui_input()` with `ui_*` actions, `accept_event()`, visible focus, touch.
- [ ] Signals named like Godot's; properties bound with hints.
- [ ] Accessibility role and name.
- [ ] `GDREGISTER_CLASS`, icon, class reference with theme items, unit test.
- [ ] Playtest: game and editor theme, narrow and wide, keyboard only, touch, no errors in Output ([How to test and check](How-To-Test-And-Check)).

See also: [How to choose a class kind](How-To-Nodes-And-Resources), [How to add a dock](How-To-Add-A-Dock), [Data Grid](Data-Table-Grid).
