# MarkdownSection

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#617](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/617)

**Inherits:** `RefCounted`

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [level](#level)<br>
&emsp;4.2\. [line_end](#line_end)<br>
&emsp;4.3\. [line_start](#line_start)<br>
&emsp;4.4\. [parent](#parent)<br>
&emsp;4.5\. [text](#text)<br>
&emsp;4.6\. [title](#title)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`MarkdownSection` is one heading of a [Markdown](Class-Markdown) file with its position and text. It is a read-only snapshot, returned by [Markdown.get_sections](Class-Markdown#get_sections) and [Markdown.get_section](Class-Markdown#get_section). After the text changed, the section is stale: get the sections again. Edit through the methods of [Markdown](Class-Markdown). See [Guide: Markdown Files](Markdown-Files).

## Properties

| Version | Type | Name |
|---|---|---|
| 0.3.0 | `int` | [level](#level) = 1 |
| 0.3.0 | `int` | [line_end](#line_end) = 1 |
| 0.3.0 | `int` | [line_start](#line_start) = 1 |
| 0.3.0 | `int` | [parent](#parent) = -1 |
| 0.3.0 | `String` | [text](#text) = "" |
| 0.3.0 | `String` | [title](#title) = "" |

## Methods

None.

## Property Descriptions

### level
`int` **level** = `1`

The heading level, `1` for `#` to `6` for `######`.

### line_end
`int` **line_end** = `1`

The last line of the section including its subsections. Counted from 1.

### line_start
`int` **line_start** = `1`

The line of the heading. Counted from 1.

### parent
`int` **parent** = `-1`

The index of the parent section in [Markdown.get_sections](Class-Markdown#get_sections), or `-1` for a top-level section.

### text
`String` **text** = `""`

The text of the section without the heading line and without its subsections (up to the next heading), as in the file.

### title
`String` **title** = `""`

The title of the heading without the `#` marks and without a closing `#` sequence.

## Example

**GDScript**
```gdscript
for section in guide.get_sections():
	print(section.level, " ", section.title, " at line ", section.line_start)
```

**C#**
```csharp
foreach (MarkdownSection section in guide.GetSections())
{
    GD.Print(section.Level, " ", section.Title, " at line ", section.LineStart);
}
```

**C++ (GDExtension)**
```cpp
Ref<MarkdownSection> section = guide->get_sections()[0];
UtilityFunctions::print(section->get_level(), " ", section->get_title(), " at line ", section->get_line_start());
```

## Guides

- [Guide: Markdown Files](Markdown-Files)
