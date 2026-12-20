# JSONEdit

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [CodeEdit](https://docs.godotengine.org/en/stable/classes/class_codeedit.html) < [TextEdit](https://docs.godotengine.org/en/stable/classes/class_textedit.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A code editor for JSON text that marks the first error.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [checked](#checked)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [check_delay](#check_delay)<br>
&emsp;5.2\. [max_check_size](#max_check_size)<br>
&emsp;5.3\. [options](#options)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [check](#check)<br>
&emsp;6.2\. [get_result](#get_result)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

[JSONEdit](Class-JSONEdit) parses its text [check_delay](#check_delay) seconds after the last change and marks the line of the first error. The check reads `JSONOptions.name` (it reports a missing entry) and `JSONOptions.layout` (it reports a value that does not convert as a warning), not the indent. Texts longer than [max_check_size](#max_check_size) bytes are not checked.
Setting `TextEdit.text` from code clears the old mark at once and starts the same delayed check as typing; call [check](#check) to get the result right away.

See [JSON](JSON).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | `float` | [check_delay](#check_delay) | `0.5` |
| 0.3.3 | `int` | [max_check_size](#max_check_size) | `-1` |
| 0.3.3 | `JSONOptions` | [options](#options) |  |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `void` | [check](#check)() |
| 0.3.3 | `DataResult` | [get_result](#get_result)() const |

## Signals

### checked
Emitted after a check.

## Property Descriptions

### check_delay
Seconds without typing before the text is checked.

### max_check_size
The largest text in bytes that is checked. `-1` checks every size.

### options
The options of the check. `null` uses the Project Settings.

## Method Descriptions

### check
Checks the text now, marks the line of the first error with `mark_color` (or clears the old mark) and emits [checked](#checked). Without a call the check runs [check_delay](#check_delay) seconds after the last change, also after `TextEdit.text` is set from code, but only while the node is in the scene tree.

### get_result
Returns the result of the last check: the error with line and column, and the warnings.

## Guides

- No guide yet.

