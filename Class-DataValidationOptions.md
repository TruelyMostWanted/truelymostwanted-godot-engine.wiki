# DataValidationOptions

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings of one data validation.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [keep_positions](#keep_positions)<br>
&emsp;3.2\. [max_issues](#max_issues)<br>
&emsp;3.3\. [stop_on_first](#stop_on_first)
<!-- /toc -->

## Description

Passed to [`DataSchema.validate()`](Class-DataSchema#validate) and [`TextDataFormat.validate()`](Class-TextDataFormat#validate). `null` there means the defaults: at most 1000 issues, no lines.

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [keep_positions](#keep_positions) | `false` |
| `int` | [max_issues](#max_issues) | `1000` |
| `bool` | [stop_on_first](#stop_on_first) | `false` |

## Property Descriptions

### keep_positions
`bool` **keep_positions** = `false`
- `void set_keep_positions(value: bool)`
- `bool is_keep_positions()`

If `true`, [`TextDataFormat.validate()`](Class-TextDataFormat#validate) fills the line of every issue from the text kept by [`TextDataFormat.parse()`](Class-TextDataFormat#parse). Costs one pass over the text; editors turn it on, games usually do not need it.

### max_issues
`int` **max_issues** = `1000`
- `void set_max_issues(value: int)`
- `int get_max_issues()`

The most issues kept. Validation stops when the limit is reached. `-1` keeps all.

### stop_on_first
`bool` **stop_on_first** = `false`
- `void set_stop_on_first(value: bool)`
- `bool is_stop_on_first()`

If `true`, validation stops at the first issue (a quick yes or no).
