# MarkdownEdit

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#617](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/617)

**Inherits:** [CodeEdit](https://docs.godotengine.org/en/stable/classes/class_codeedit.html)

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [check_delay](#check_delay)<br>
&emsp;5.2\. [live_checks](#live_checks)<br>
&emsp;5.3\. [markdown](#markdown)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [check_now](#check_now)<br>
&emsp;6.2\. [get_sections](#get_sections)<br>
&emsp;6.3\. [get_validation](#get_validation)<br>
7\. [Signal Descriptions](#signal-descriptions)<br>
&emsp;7.1\. [outline_changed](#outline_changed)<br>
&emsp;7.2\. [validation_changed](#validation_changed)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

`MarkdownEdit` edits Markdown in a game, for example notes or the documentation of a mod. It is a [CodeEdit](https://docs.godotengine.org/en/stable/classes/class_codeedit.html) with a built-in highlighter. A gutter marks the lines reported by [Markdown.validate](Class-Markdown#validate); the tooltip of a mark shows the messages. Checks run [check_delay](#check_delay) seconds after the last change. See [Guide: Markdown Files](Markdown-Files).

## Properties

| Version | Type | Name |
|---|---|---|
| 0.3.0 | `float` | [check_delay](#check_delay) = 0.3 |
| 0.3.0 | `bool` | [live_checks](#live_checks) = true |
| 0.3.0 | [Markdown](Class-Markdown) | [markdown](#markdown) |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `void` | [check_now](#check_now)() |
| 0.3.0 | `MarkdownSection[]` | [get_sections](#get_sections)() |
| 0.3.0 | `DataTableValidation` | [get_validation](#get_validation)() const |

## Signals

- [outline_changed](#outline_changed)()
- [validation_changed](#validation_changed)()

## Property Descriptions

### check_delay
`float` **check_delay** = `0.3`

The time in seconds between the last change of the text and the check.

**GDScript**
```gdscript
edit.check_delay = 0.5
```

**C#**
```csharp
edit.CheckDelay = 0.5;
```

**C++ (GDExtension)**
```cpp
edit->set_check_delay(0.5);
```

### live_checks
`bool` **live_checks** = `true`

If `true`, the text is checked while it changes and the lines are marked.

### markdown
[Markdown](Class-Markdown) **markdown**

The bound [Markdown](Class-Markdown). Reading it first writes the text typed since the last check into it. A change of the [Markdown](Class-Markdown) from code shows in the edit. Without a [Markdown](Class-Markdown), the control checks its own text.

## Method Descriptions

### check_now
`void` **check_now**()

Writes the text into [markdown](#markdown) and runs the checks now.

**GDScript**
```gdscript
edit.check_now()
```

**C#**
```csharp
edit.CheckNow();
```

**C++ (GDExtension)**
```cpp
edit->check_now();
```

### get_sections
`MarkdownSection[]` **get_sections**()

Returns the sections of the current text (see [Markdown.get_sections](Class-Markdown#get_sections)).

### get_validation
`DataTableValidation` **get_validation**() const

Returns the result of the last check, or `null` before the first one.

**GDScript**
```gdscript
print(edit.get_validation().get_issue_count())
```

**C#**
```csharp
GD.Print(edit.GetValidation().GetIssueCount());
```

**C++ (GDExtension)**
```cpp
UtilityFunctions::print(edit->get_validation()->get_issue_count());
```

## Signal Descriptions

### outline_changed
**outline_changed**()

Emitted after a check when a heading, its level or its line changed.

**GDScript**
```gdscript
edit.outline_changed.connect(func(): print(edit.get_sections().size()))
```

**C#**
```csharp
edit.OutlineChanged += () => GD.Print(edit.GetSections().Count);
```

**C++ (GDExtension)**
```cpp
edit->connect("outline_changed", callable_mp(this, &MyNode::_on_outline_changed));
```

### validation_changed
**validation_changed**()

Emitted after each check. Use [get_validation](#get_validation).

## Example

**GDScript**
```gdscript
var edit := MarkdownEdit.new()
edit.markdown = load("res://notes.md")
edit.outline_changed.connect(func(): print(edit.get_sections().size()))
add_child(edit)
```

**C#**
```csharp
var edit = new MarkdownEdit();
edit.Markdown = GD.Load<Markdown>("res://notes.md");
edit.OutlineChanged += () => GD.Print(edit.GetSections().Count);
AddChild(edit);
```

**C++ (GDExtension)**
```cpp
MarkdownEdit *edit = memnew(MarkdownEdit);
edit->set_markdown(ResourceLoader::get_singleton()->load("res://notes.md"));
edit->connect("outline_changed", callable_mp(this, &MyNode::_on_outline_changed));
add_child(edit);
```

## Guides

- [Guide: Markdown Files](Markdown-Files)
