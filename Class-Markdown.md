# Markdown

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#617](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/617)

**Inherits:** [TextFile](Class-TextFile)

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_section](#add_section)<br>
&emsp;4.2\. [find_section_at_line](#find_section_at_line)<br>
&emsp;4.3\. [get_front_matter](#get_front_matter)<br>
&emsp;4.4\. [get_section](#get_section)<br>
&emsp;4.5\. [get_section_count](#get_section_count)<br>
&emsp;4.6\. [get_sections](#get_sections)<br>
&emsp;4.7\. [move_section](#move_section)<br>
&emsp;4.8\. [remove_section](#remove_section)<br>
&emsp;4.9\. [rename_section](#rename_section)<br>
&emsp;4.10\. [set_section_level](#set_section_level)<br>
&emsp;4.11\. [to_bbcode](#to_bbcode)<br>
&emsp;4.12\. [validate](#validate)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`Markdown` is a [TextFile](Class-TextFile) for `.md` files. The text is the source of truth. [get_sections](#get_sections) builds the outline of headings from it, and builds it again after a change. The edit methods change only the lines they touch. See [Guide: Markdown Files](Markdown-Files).

## Properties

None.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `int` | [add_section](#add_section)(title: `String`, parent: `int` = -1, index: `int` = -1) |
| 0.3.0 | `int` | [find_section_at_line](#find_section_at_line)(line: `int`) const |
| 0.3.0 | `String` | [get_front_matter](#get_front_matter)() const |
| 0.3.0 | `MarkdownSection` | [get_section](#get_section)(title_path: `PackedStringArray`) const |
| 0.3.0 | `int` | [get_section_count](#get_section_count)() const |
| 0.3.0 | `MarkdownSection[]` | [get_sections](#get_sections)() const |
| 0.3.0 | `Error` | [move_section](#move_section)(index: `int`, to_parent: `int`, to_index: `int`) |
| 0.3.0 | `Error` | [remove_section](#remove_section)(index: `int`) |
| 0.3.0 | `Error` | [rename_section](#rename_section)(index: `int`, title: `String`) |
| 0.3.0 | `Error` | [set_section_level](#set_section_level)(index: `int`, level: `int`) |
| 0.3.0 | `String` | [to_bbcode](#to_bbcode)(base_font_size: `int` = 16) const |
| 0.3.0 | `DataTableValidation` | [validate](#validate)(options: `DataTableValidationOptions` = null, disabled_kinds: `int[]` = []) const |

## Method Descriptions

### add_section
`int` **add_section**(title: `String`, parent: `int` = -1, index: `int` = -1)

Adds an empty section with `title` as child number `index` of the section `parent` (`-1`: the top level; an `index` below 0 or past the last child: at the end). The heading gets the level below its parent's. Returns the index of the new section, or `-1` if the title is empty or has several lines, or the parent is already at level 6.

### find_section_at_line
`int` **find_section_at_line**(line: `int`) const

Returns the index of the innermost section that holds `line` (counted from 1), or `-1` for a line before the first heading.

### get_front_matter
`String` **get_front_matter**() const

Returns the text between the `---` lines at the top of the file, or an empty string if there is none.

### get_section
`MarkdownSection` **get_section**(title_path: `PackedStringArray`) const

Returns the section found by the titles from the top level down (for example `["Guide", "Install"]`), or `null` if there is none. With repeated titles under one parent, the first one is returned.

### get_section_count
`int` **get_section_count**() const

Returns the number of headings of the file.

### get_sections
`MarkdownSection[]` **get_sections**() const

Returns the sections in document order. They are snapshots: after the text changed, call this method again.

**GDScript**
```gdscript
for section in guide.get_sections():
	print(section.title)
```

**C#**
```csharp
foreach (MarkdownSection section in guide.GetSections())
{
    GD.Print(section.Title);
}
```

**C++ (GDExtension)**
```cpp
Array sections = guide->get_sections();
```

### move_section
`Error` **move_section**(index: `int`, to_parent: `int`, to_index: `int`)

Moves the section `index` with its text and its subsections to become child number `to_index` of the section `to_parent` (`-1`: the top level; past the last child: at the end). The headings of the moved lines change their level by the same amount, clamped to 1 to 6. Returns `ERR_INVALID_PARAMETER` if `to_parent` is the section itself or one of its subsections, or is at level 6.

**GDScript**
```gdscript
guide.move_section(2, 0, 1)
```

**C#**
```csharp
guide.MoveSection(2, 0, 1);
```

**C++ (GDExtension)**
```cpp
guide->move_section(2, 0, 1);
```

### remove_section
`Error` **remove_section**(index: `int`)

Removes the section with its text and its subsections.

### rename_section
`Error` **rename_section**(index: `int`, title: `String`)

Changes the title of the heading. Returns `ERR_INVALID_PARAMETER` if `title` is empty or has several lines.

**GDScript**
```gdscript
guide.rename_section(1, "Setup")
```

**C#**
```csharp
guide.RenameSection(1, "Setup");
```

**C++ (GDExtension)**
```cpp
guide->rename_section(1, "Setup");
```

### set_section_level
`Error` **set_section_level**(index: `int`, level: `int`)

Sets the level of the heading (clamped to 1 to 6) and moves the headings of its subsections by the same amount.

### to_bbcode
`String` **to_bbcode**(base_font_size: `int` = 16) const

Returns the text as BBCode for a [RichTextLabel](https://docs.godotengine.org/en/stable/classes/class_richtextlabel.html) with `bbcode_enabled`. Headings become `[font_size]` with `[b]`, scaled from `base_font_size` (level 1: 2.0 times, level 6: 0.9 times). Emphasis, code, links, images, lists, block quotes, tables and rules are converted. Square brackets are written as `[lb]` and `[rb]`. The front matter and raw HTML are dropped.

**GDScript**
```gdscript
$RichTextLabel.text = guide.to_bbcode()
```

**C#**
```csharp
GetNode<RichTextLabel>("RichTextLabel").Text = guide.ToBbcode();
```

**C++ (GDExtension)**
```cpp
label->set_text(guide->to_bbcode());
```

### validate
`DataTableValidation` **validate**(options: `DataTableValidationOptions` = null, disabled_kinds: `int[]` = []) const

Checks the file in one pass and returns the issues in line order. Each issue has a kind ([DataTableValidation](https://docs.godotengine.org/en/stable/classes/class_datatablevalidation.html) `IssueKind`) and a line. The kinds in `disabled_kinds` are not reported. `options` limits the number of issues.

**GDScript**
```gdscript
var issues := guide.validate()
print(issues.get_issue_count())
```

**C#**
```csharp
DataTableValidation issues = guide.Validate();
GD.Print(issues.GetIssueCount());
```

**C++ (GDExtension)**
```cpp
Ref<DataTableValidation> issues = guide->validate();
UtilityFunctions::print(issues->get_issue_count());
```

## Example

**GDScript**
```gdscript
var markdown := load("res://docs/guide.md") as Markdown
for section in markdown.get_sections():
	print(section.level, " ", section.title)
$RichTextLabel.text = markdown.to_bbcode()
```

**C#**
```csharp
var markdown = GD.Load<Markdown>("res://docs/guide.md");
foreach (MarkdownSection section in markdown.GetSections())
{
    GD.Print(section.Level, " ", section.Title);
}
GetNode<RichTextLabel>("RichTextLabel").Text = markdown.ToBbcode();
```

**C++ (GDExtension)**
```cpp
Ref<Markdown> markdown = ResourceLoader::get_singleton()->load("res://docs/guide.md");
for (int i = 0; i < markdown->get_section_count(); i++) {
	Ref<MarkdownSection> section = markdown->get_sections()[i];
	UtilityFunctions::print(section->get_level(), " ", section->get_title());
}
```

## Guides

- [Guide: Markdown Files](Markdown-Files)
