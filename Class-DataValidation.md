# DataValidation

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The issues found by a data validation, with their positions.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum IssueKind](#enum-issuekind)<br>
4\. [Constants](#constants)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_issue](#add_issue)<br>
&emsp;5.2\. [get_invalid_rows](#get_invalid_rows)<br>
&emsp;5.3\. [get_issue_column](#get_issue_column)<br>
&emsp;5.4\. [get_issue_count](#get_issue_count)<br>
&emsp;5.5\. [get_issue_field](#get_issue_field)<br>
&emsp;5.6\. [get_issue_kind](#get_issue_kind)<br>
&emsp;5.7\. [get_issue_line](#get_issue_line)<br>
&emsp;5.8\. [get_issue_message](#get_issue_message)<br>
&emsp;5.9\. [get_issue_path](#get_issue_path)<br>
&emsp;5.10\. [get_issue_row](#get_issue_row)<br>
&emsp;5.11\. [is_valid](#is_valid)<br>
&emsp;5.12\. [resolve_lines](#resolve_lines)
<!-- /toc -->

## Description

Returned by [`DataSchema.validate()`](Class-DataSchema#validate) and [`TextDataFormat.validate()`](Class-TextDataFormat#validate). Each issue has a kind (`IssueKind`), a message and its position:

- the field name (`get_issue_field()`),
- the path of keys and indices joined with `/` (`get_issue_path()`, such as `"enemies/3/hp"`; `~` and `/` in keys are written `~0` and `~1`),
- the 0-based row (the entry of the root list, or the CSV data row without the header) and the 0-based CSV column,
- the 1-based line in the text, only with [`DataValidationOptions.keep_positions`](Class-DataValidationOptions#keep_positions) or after `resolve_lines()`.

Positions that do not apply are `POSITION_NONE`.

**GDScript**
```gdscript
var result = schema.validate(data)
if not result.is_valid():
	for i in result.get_issue_count():
		if result.get_issue_kind(i) == DataValidation.ISSUE_KIND_MISSING_FIELD:
			print("Missing: ", result.get_issue_field(i))
```

**C#**
```csharp
DataValidation result = schema.Validate(data);
if (!result.IsValid())
{
	for (int i = 0; i < result.GetIssueCount(); i++)
	{
		if (result.GetIssueKind(i) == DataValidation.IssueKind.MissingField)
		{
			GD.Print("Missing: ", result.GetIssueField(i));
		}
	}
}
```

Own checks can add issues with `add_issue()`, so one result type serves all checks of a file.

## Methods

| Return | Signature |
|---|---|
| `void` | [add_issue](#add_issue)(kind: `IssueKind`, message: `String`, field: `StringName` = `&""`, path: `String` = `""`, row: `int` = `-1`, column: `int` = `-1`, line: `int` = `-1`) |
| `PackedInt32Array` | [get_invalid_rows](#get_invalid_rows)() const |
| `int` | [get_issue_column](#get_issue_column)(index: `int`) const |
| `int` | [get_issue_count](#get_issue_count)() const |
| `StringName` | [get_issue_field](#get_issue_field)(index: `int`) const |
| `IssueKind` | [get_issue_kind](#get_issue_kind)(index: `int`) const |
| `int` | [get_issue_line](#get_issue_line)(index: `int`) const |
| `String` | [get_issue_message](#get_issue_message)(index: `int`) const |
| `String` | [get_issue_path](#get_issue_path)(index: `int`) const |
| `int` | [get_issue_row](#get_issue_row)(index: `int`) const |
| `bool` | [is_valid](#is_valid)() const |
| `void` | [resolve_lines](#resolve_lines)(text: `String`) |

## Enumerations

### enum IssueKind

| Constant | Value | Description |
|---|---|---|
| `ISSUE_KIND_MISSING_FIELD` | 0 | A [`DataField.required`](Class-DataField#required) key or column is missing. |
| `ISSUE_KIND_UNKNOWN_FIELD` | 1 | A key or column is not in the schema (see [`DataSchema.extra_fields`](Class-DataSchema#extra_fields)). |
| `ISSUE_KIND_TYPE_MISMATCH` | 2 | A value does not have, or does not convert to, the type of its field. |
| `ISSUE_KIND_OUT_OF_RANGE` | 3 | A number is outside the range of `PROPERTY_HINT_RANGE`. |
| `ISSUE_KIND_NOT_IN_ENUM` | 4 | A value is not one of `PROPERTY_HINT_ENUM`. |
| `ISSUE_KIND_PATTERN_MISMATCH` | 5 | A value does not match [`DataField.pattern`](Class-DataField#pattern). |
| `ISSUE_KIND_EMPTY_REQUIRED` | 6 | A value is empty, but [`DataField.allow_empty`](Class-DataField#allow_empty) is `false`. [`CSV.validate_translation()`](Class-CSV#validate_translation) reports missing translations with this kind. |
| `ISSUE_KIND_DUPLICATE_KEY` | 7 | A value of a [`DataField.unique`](Class-DataField#unique) field repeats. [`CSV.validate_translation()`](Class-CSV#validate_translation) reports repeated keys and repeated `?context`/`?plural` columns with this kind. |
| `ISSUE_KIND_PARSE_ERROR` | 8 | The text could not be parsed (see [`TextDataFormat.get_error_message()`](Class-TextDataFormat#get_error_message)). |
| `ISSUE_KIND_INVALID_LOCALE` | 9 | A header cell of a translation table is no locale or has an unknown language code, or the table has no column with a known language code (see [`CSV.validate_translation()`](Class-CSV#validate_translation)). |
| `ISSUE_KIND_MAX` | 10 | Represents the size of the `IssueKind` enum. |

## Constants

| Constant | Value | Description |
|---|---|---|
| `POSITION_NONE` | -1 | The value of a position (row, column, line) that does not apply. |

## Method Descriptions

### add_issue
`void` **add_issue**(kind: `IssueKind`, message: `String`, field: `StringName` = `&""`, path: `String` = `""`, row: `int` = `-1`, column: `int` = `-1`, line: `int` = `-1`)

Adds an issue, for checks of your own. Ignored when the result already holds [`DataValidationOptions.max_issues`](Class-DataValidationOptions#max_issues) issues.

### get_invalid_rows
`PackedInt32Array` **get_invalid_rows**() const

Returns the rows that have at least one issue, sorted, each once.

### get_issue_column
`int` **get_issue_column**(index: `int`) const

Returns the 0-based CSV column of the issue at `index`, or `POSITION_NONE`.

### get_issue_count
`int` **get_issue_count**() const

Returns the number of issues.

### get_issue_field
`StringName` **get_issue_field**(index: `int`) const

Returns the name of the field (key, column or attribute) of the issue at `index`, or an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html).

### get_issue_kind
`IssueKind` **get_issue_kind**(index: `int`) const

Returns the kind of the issue at `index`.

### get_issue_line
`int` **get_issue_line**(index: `int`) const

Returns the 1-based text line of the issue at `index`, or `POSITION_NONE`. Lines are set only with [`DataValidationOptions.keep_positions`](Class-DataValidationOptions#keep_positions) or by `resolve_lines()`.

### get_issue_message
`String` **get_issue_message**(index: `int`) const

Returns the message of the issue at `index`, in English.

### get_issue_path
`String` **get_issue_path**(index: `int`) const

Returns the path of the value of the issue at `index`: keys and indices joined with `/`, such as `"enemies/3/hp"`. For a missing field, the path of the entry that misses it. Empty for issues of the whole data or of a CSV header.

### get_issue_row
`int` **get_issue_row**(index: `int`) const

Returns the 0-based row of the issue at `index` (the entry of the root list, or the CSV data row without the header), or `POSITION_NONE`.

### is_valid
`bool` **is_valid**() const

Returns `true` if there are no issues.

### resolve_lines
`void` **resolve_lines**(text: `String`)

Sets the line of every issue that has a path and no line by searching the keys of its path in `text`, in order; an index `n` picks the `(n + 1)`-th following occurrence of the next key. Use it for [JSON](Class-JSON) data validated with [`DataSchema.validate()`](Class-DataSchema#validate). Best effort: exact for files with one key per line, approximate for keys on one line. Searches are shared between issues, so the cost stays close to one pass over `text` even for many issues.
