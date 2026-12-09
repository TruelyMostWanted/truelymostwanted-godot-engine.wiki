# DataTableValidation

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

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
&emsp;5.4\. [get_issue_column_name](#get_issue_column_name)<br>
&emsp;5.5\. [get_issue_count](#get_issue_count)<br>
&emsp;5.6\. [get_issue_kind](#get_issue_kind)<br>
&emsp;5.7\. [get_issue_line](#get_issue_line)<br>
&emsp;5.8\. [get_issue_message](#get_issue_message)<br>
&emsp;5.9\. [get_issue_path](#get_issue_path)<br>
&emsp;5.10\. [get_issue_row](#get_issue_row)<br>
&emsp;5.11\. [is_valid](#is_valid)<br>
&emsp;5.12\. [resolve_lines](#resolve_lines)
<!-- /toc -->

## Description

Returned by `DataTableSchema.validate()` and `TextDataFile.validate()`. Each issue has a kind (`IssueKind`), a message and its position:

- the field name (`get_issue_field()`),
- the path of keys and indices joined with `/` (`get_issue_path()`, such as `"enemies/3/hp"`; `~` and `/` in keys are written `~0` and `~1`),
- the 0-based row (the entry of the root list, or the CSV data row without the header) and the 0-based CSV column,
- the 1-based line in the text, only with `DataTableValidationOptions.keep_positions` or after `resolve_lines()`.

Positions that do not apply are `POSITION_NONE`.

**GDScript**
```gdscript
var result = schema.validate(data)
if not result.is_valid():
	for i in result.get_issue_count():
		if result.get_issue_kind(i) == DataTableValidation.ISSUE_KIND_MISSING_COLUMN:
			print("Missing: ", result.get_issue_field(i))
```

**C#**
```csharp
DataTableValidation result = schema.Validate(data);
if (!result.IsValid())
{
	for (int i = 0; i < result.GetIssueCount(); i++)
	{
		if (result.GetIssueKind(i) == DataTableValidation.IssueKind.MissingColumn)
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
| `StringName` | [get_issue_column_name](#get_issue_column_name)(index: `int`) const |
| `int` | [get_issue_count](#get_issue_count)() const |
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
| `ISSUE_KIND_MISSING_COLUMN` | 0 | A [`DataTableColumn.required`](Class-DataTableColumn#required) key or column is missing. |
| `ISSUE_KIND_UNKNOWN_COLUMN` | 1 | A key or column is not in the schema (see [`DataTableSchema.extra_columns`](Class-DataTableSchema#extra_columns)). |
| `ISSUE_KIND_TYPE_MISMATCH` | 2 | A value does not have, or does not convert to, the type of its column. |
| `ISSUE_KIND_OUT_OF_RANGE` | 3 | A number is outside the range of `PROPERTY_HINT_RANGE`. |
| `ISSUE_KIND_NOT_IN_ENUM` | 4 | A value is not one of `PROPERTY_HINT_ENUM`. |
| `ISSUE_KIND_PATTERN_MISMATCH` | 5 | A value does not match [`DataTableColumn.pattern`](Class-DataTableColumn#pattern). |
| `ISSUE_KIND_EMPTY_REQUIRED` | 6 | A value is empty, but [`DataTableColumn.allow_empty`](Class-DataTableColumn#allow_empty) is `false`. [`CSV.validate_translation()`](Class-CSV#validate_translation) reports missing translations with this kind. |
| `ISSUE_KIND_DUPLICATE_KEY` | 7 | A value of a [`DataTableColumn.unique`](Class-DataTableColumn#unique) column repeats. [`CSV.validate_translation()`](Class-CSV#validate_translation) reports repeated keys and repeated `?context`/`?plural` columns with this kind. |
| `ISSUE_KIND_PARSE_ERROR` | 8 | The text could not be parsed (see [`TextFile.get_error_message()`](Class-TextFile#get_error_message)). |
| `ISSUE_KIND_INVALID_LOCALE` | 9 | A header cell of a translation table is no locale or has an unknown language code, or the table has no column with a known language code (see [`CSV.validate_translation()`](Class-CSV#validate_translation)). |
| `ISSUE_KIND_HEADING_LEVEL_SKIPPED` | 10 | A Markdown heading is more than one level deeper than the heading before it (for example `#` followed by `###`). See [`Markdown.validate()`](Class-Markdown#validate). |
| `ISSUE_KIND_HEADING_DUPLICATE` | 11 | Two Markdown headings with the same title have the same parent heading. See [`Markdown.validate()`](Class-Markdown#validate). |
| `ISSUE_KIND_CODE_FENCE_UNCLOSED` | 12 | A Markdown code fence is opened and never closed. See [`Markdown.validate()`](Class-Markdown#validate). |
| `ISSUE_KIND_TABLE_COLUMN_COUNT` | 13 | A row of a Markdown table has a different number of cells than the header row. See [`Markdown.validate()`](Class-Markdown#validate). |
| `ISSUE_KIND_LINK_BROKEN` | 14 | A relative Markdown link points to a file that does not exist, or to a `#anchor` that no heading of the file has. See [`Markdown.validate()`](Class-Markdown#validate). |
| `ISSUE_KIND_IMAGE_BROKEN` | 15 | A relative Markdown image points to a file that does not exist. See [`Markdown.validate()`](Class-Markdown#validate). |
| `ISSUE_KIND_TRAILING_SPACES` | 16 | A Markdown line ends with spaces or tabs (exactly two spaces, a hard line break, are allowed). See [`Markdown.validate()`](Class-Markdown#validate). |
| `ISSUE_KIND_MAX` | 17 | Represents the size of the `IssueKind` enum. |

## Constants

| Constant | Value | Description |
|---|---|---|
| `POSITION_NONE` | -1 | The value of a position (row, column, line) that does not apply. |

## Method Descriptions

### add_issue
`void` **add_issue**(kind: `IssueKind`, message: `String`, field: `StringName` = `&""`, path: `String` = `""`, row: `int` = `-1`, column: `int` = `-1`, line: `int` = `-1`)

Adds an issue, for checks of your own. Ignored when the result already holds `DataTableValidationOptions.max_issues` issues.

### get_invalid_rows
`PackedInt32Array` **get_invalid_rows**() const

Returns the rows that have at least one issue, sorted, each once.

### get_issue_column
`int` **get_issue_column**(index: `int`) const

Returns the 0-based CSV column of the issue at `index`, or `POSITION_NONE`.

### get_issue_column_name
`StringName` **get_issue_column_name**(index: `int`) const

Returns the name of the column (key, column or attribute) of the issue at `index`, or an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html).

### get_issue_count
`int` **get_issue_count**() const

Returns the number of issues.

### get_issue_kind
`IssueKind` **get_issue_kind**(index: `int`) const

Returns the kind of the issue at `index`.

### get_issue_line
`int` **get_issue_line**(index: `int`) const

Returns the 1-based text line of the issue at `index`, or `POSITION_NONE`. Lines are set only with `DataTableValidationOptions.keep_positions` or by `resolve_lines()`.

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

Sets the line of every issue that has a path and no line by searching the keys of its path in `text`, in order; an index `n` picks the `(n + 1)`-th following occurrence of the next key. Use it for [JSON](https://docs.godotengine.org/en/stable/classes/class_json.html) data validated with `DataTableSchema.validate()`. Best effort: exact for files with one key per line, approximate for keys on one line. Searches are shared between issues, so the cost stays close to one pass over `text` even for many issues.
