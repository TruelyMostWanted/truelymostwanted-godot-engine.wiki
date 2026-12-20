# TextInsertionTemplate

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#342](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/342)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A text with placeholders, parsed once by [TextInsertionServer](Class-TextInsertionServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_names](#get_names)<br>
&emsp;3.2\. [get_source](#get_source)<br>
&emsp;3.3\. [has_name](#has_name)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

A `TextInsertionTemplate` is created by `TextInsertionServer.parse()`. It stores the text as a list of literal parts and placeholders, so `TextInsertionServer.insert_template()` only looks up the values and joins the parts. It also tells which names the text uses, so a label can insert its text again only when one of them changes.

**GDScript**
```gdscript
var template = TextInsertionServer.parse("{player} has {gold:number} gold.")

func _ready():
	TextInsertionServer.value_changed.connect(_on_value_changed)
	_refresh()

func _on_value_changed(value_name):
	if template.has_name(value_name):
		_refresh()

func _refresh():
	text = TextInsertionServer.insert_template(template)
```

**C#**
```csharp
private TextInsertionTemplate _template = TextInsertionServer.Parse("{player} has {gold:number} gold.");

public override void _Ready()
{
    TextInsertionServer.ValueChanged += OnValueChanged;
    Refresh();
}

private void OnValueChanged(StringName name)
{
    if (_template.HasName(name))
    {
        Refresh();
    }
}

private void Refresh()
{
    Text = TextInsertionServer.InsertTemplate(_template);
}
```

**C++ (GDExtension)**
```cpp
Ref<TextInsertionTemplate> tmpl = TextInsertionServer::get_singleton()->parse("{player} has {gold:number} gold.");
if (tmpl->has_name("gold")) {
	label->set_text(TextInsertionServer::get_singleton()->insert_template(tmpl));
}
```

**Note:** A template does not change after parsing and can be used from several threads.


## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `Array[StringName]` | [get_names](#get_names)() const |
| 0.2.0 | `String` | [get_source](#get_source)() const |
| 0.2.0 | `bool` | [has_name](#has_name)(name: `StringName`) const |


## Method Descriptions

### get_names
`Array[StringName]` **get_names**() const

Returns the names of the placeholders in the text, each name once, in the order of first use.

### get_source
`String` **get_source**() const

Returns the text the template was parsed from.

### has_name
`bool` **has_name**(name: `StringName`) const

Returns `true` if the text has a placeholder for `name`.


## Guides

- [Guide: Text Insertion](Text-Insertion)
- [Localization](Localization)

