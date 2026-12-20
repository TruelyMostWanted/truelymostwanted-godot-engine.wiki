# LocaleDialog

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#789](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/789) [!796](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/796)

**Inherits:** [ConfirmationDialog](https://docs.godotengine.org/en/stable/classes/class_confirmationdialog.html) < [AcceptDialog](https://docs.godotengine.org/en/stable/classes/class_acceptdialog.html) < [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) < [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A dialog with a [LocalePicker](Class-LocalePicker) to pick a locale.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [locale_selected(locale: `String`)](#locale_selectedlocale-string)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [locale](#locale)<br>
&emsp;5.2\. [ok_button_text](#ok_button_text)<br>
&emsp;5.3\. [project_locales_only](#project_locales_only)<br>
&emsp;5.4\. [show_native_names](#show_native_names)<br>
&emsp;5.5\. [title](#title)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_picker](#get_picker)<br>
&emsp;6.2\. [popup_locale_dialog](#popup_locale_dialog)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

`LocaleDialog` is a `ConfirmationDialog` that holds a `LocalePicker` (`get_picker()`). The OK button is enabled once a language is picked. OK, or activating an entry, emits `locale_selected` and closes the dialog.

- The dialog never changes the language of the game. Set it yourself in the handler of the signal.
- The picker gets the focus when the dialog opens, so the dialog works with keyboard and gamepad.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | `String` | [locale](#locale) | `""` |
| 0.3.2 | `String` | [ok_button_text](#ok_button_text) | `"Select"` |
| 0.3.2 | `bool` | [project_locales_only](#project_locales_only) | `false` |
| 0.3.2 | `bool` | [show_native_names](#show_native_names) | `true` |
| 0.3.2 | `String` | [title](#title) | `"Select a Locale"` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.2 | `LocalePicker` | [get_picker](#get_picker)() const |
| 0.3.2 | `void` | [popup_locale_dialog](#popup_locale_dialog)() |

## Signals

### locale_selected(locale: `String`)

Emitted when the player confirms a locale with OK or by activating an entry.

## Property Descriptions

### locale
`String` **locale** = `""`
- `void set_locale(value: String)`
- `String get_locale()`

The picked locale, see `LocalePicker.locale`.

### ok_button_text
`String` **ok_button_text** = `"Select"`
- `void set_ok_button_text(value: String)`
- `String get_ok_button_text()`

Overrides `AcceptDialog`.

### project_locales_only
`bool` **project_locales_only** = `false`
- `void set_project_locales_only(value: bool)`
- `bool is_project_locales_only()`

Limits the lists to the locales of the project, see `LocalePicker.project_locales_only`.

### show_native_names
`bool` **show_native_names** = `true`
- `void set_show_native_names(value: bool)`
- `bool is_showing_native_names()`

Shows the languages in their own language, see `LocalePicker.show_native_names`.

### title
`String` **title** = `"Select a Locale"`
- `void set_title(value: String)`
- `String get_title()`

Overrides `Window`.

## Method Descriptions

### get_picker
`LocalePicker` **get_picker**() const

Returns the `LocalePicker` of the dialog, for example to connect `LocalePicker.locale_selected` or to set `LocalePicker.filter_text`. It belongs to the dialog: do not free it.

### popup_locale_dialog
`void` **popup_locale_dialog**()

Opens the dialog in the center of its parent window with a size of up to 640 by 480 pixels, at most 80% of the parent.

## Example

**GDScript**
```gdscript
var dialog := LocaleDialog.new()
dialog.project_locales_only = true
dialog.locale_selected.connect(func(locale: String) -> void: TranslationServer.set_locale(locale))
add_child(dialog)
dialog.locale = TranslationServer.get_locale()
dialog.popup_locale_dialog()
```

**C#**
```csharp
var dialog = new LocaleDialog();
dialog.ProjectLocalesOnly = true;
dialog.LocaleSelected += (locale) => TranslationServer.SetLocale(locale);
AddChild(dialog);
dialog.Locale = TranslationServer.GetLocale();
dialog.PopupLocaleDialog();
```

**GDExtension (C++)**
```cpp
LocaleDialog *dialog = memnew(LocaleDialog);
dialog->set_project_locales_only(true);
dialog->connect("locale_selected", callable_mp(this, &MyMenu::_on_locale));
add_child(dialog);
dialog->set_locale(TranslationServer::get_singleton()->get_locale());
dialog->popup_locale_dialog();
```

## Guides

- [Locale-Picker](Locale-Picker): the guide
- See also: [Class-LocalePicker](Class-LocalePicker)
