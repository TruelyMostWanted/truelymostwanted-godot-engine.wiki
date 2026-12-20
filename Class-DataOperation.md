# DataOperation

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/551)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

One edit of a [DataTable](Class-DataTable) that can be applied, reverted and applied again (undo and redo).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum Kind](#enum-kind)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_kind](#get_kind)<br>
&emsp;4.2\. [get_memory_usage](#get_memory_usage)<br>
&emsp;4.3\. [group](#group)<br>
&emsp;4.4\. [insert_column](#insert_column)<br>
&emsp;4.5\. [insert_rows](#insert_rows)<br>
&emsp;4.6\. [is_applied](#is_applied)<br>
&emsp;4.7\. [is_removal](#is_removal)<br>
&emsp;4.8\. [merge](#merge)<br>
&emsp;4.9\. [move_column](#move_column)<br>
&emsp;4.10\. [order_rows](#order_rows)<br>
&emsp;4.11\. [remove_column](#remove_column)<br>
&emsp;4.12\. [remove_rows](#remove_rows)<br>
&emsp;4.13\. [rename_column](#rename_column)<br>
&emsp;4.14\. [set_cells](#set_cells)<br>
&emsp;4.15\. [set_column_type](#set_column_type)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A `DataOperation` is one edit of a [DataTable](Class-DataTable): cells, rows or columns. Build it with a static method, then `DataTable.apply_operation()` applies or redoes it and `DataTable.revert_operation()` undoes it. It stores only what it changes, never a copy of the table.

Operations are valid in strict history order only: revert the last applied operation first. [DataTable.revert_operation()](Class-DataTable#revert_operation) returns `ERR_INVALID_DATA` when the row or column count of the table changed since the operation was applied.

Tutorial: [Data Tables](Data-Tables#undo-redo-and-editing-large-files).

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `int` | [get_kind](#get_kind)() const |
| 0.3.0 | `int` | [get_memory_usage](#get_memory_usage)() const |
| 0.3.0 | `DataOperation` | [group](#group)(operations: `DataOperation[]`) static |
| 0.3.0 | `DataOperation` | [insert_column](#insert_column)(name: `StringName`, type: `Variant.Type`, at: `int` = `-1`) static |
| 0.3.0 | `DataOperation` | [insert_rows](#insert_rows)(at: `int`, rows: `Dictionary[]`) static |
| 0.3.0 | `bool` | [is_applied](#is_applied)() const |
| 0.3.0 | `bool` | [is_removal](#is_removal)() const |
| 0.3.0 | `bool` | [merge](#merge)(next: `DataOperation`) |
| 0.3.0 | `DataOperation` | [move_column](#move_column)(from: `int`, to: `int`) static |
| 0.3.0 | `DataOperation` | [order_rows](#order_rows)(order: `PackedInt32Array`) static |
| 0.3.0 | `DataOperation` | [remove_column](#remove_column)(column: `int`) static |
| 0.3.0 | `DataOperation` | [remove_rows](#remove_rows)(rows: `PackedInt32Array`) static |
| 0.3.0 | `DataOperation` | [rename_column](#rename_column)(column: `int`, name: `StringName`) static |
| 0.3.0 | `DataOperation` | [set_cells](#set_cells)(rows: `PackedInt32Array`, columns: `PackedInt32Array`, values: `Array`) static |
| 0.3.0 | `DataOperation` | [set_column_type](#set_column_type)(column: `int`, type: `Variant.Type`) static |

## Enumerations

### enum Kind

- **KIND_CELLS** = `0`: cells were set (edit, fill, paste).
- **KIND_ROWS** = `1`: rows were inserted or removed.
- **KIND_ORDER_ROWS** = `2`: rows were put in a new order (sort).
- **KIND_INSERT_COLUMN** = `3`: a column was inserted.
- **KIND_REMOVE_COLUMN** = `4`: a column was removed.
- **KIND_MOVE_COLUMN** = `5`: a column was moved.
- **KIND_RENAME_COLUMN** = `6`: a column was renamed.
- **KIND_SET_COLUMN_TYPE** = `7`: a column was converted to another type.
- **KIND_GROUP** = `8`: several operations that form one undo step.

## Method Descriptions

### get_kind

`int` **get_kind**() const

Returns what the operation edits, as a [Kind](#enum-kind).

### get_memory_usage

`int` **get_memory_usage**() const

Returns about how many bytes the operation keeps: its values, the removed rows, and a removed or retyped column. An edit of one cell keeps a few hundred bytes at any row count.

### group

`DataOperation` **group**(operations: `DataOperation[]`) static

Returns an operation of kind `KIND_GROUP` that applies `operations` in order and reverts them backwards, as one undo step. If one part fails to apply, the parts applied before it are reverted.

### insert_column

`DataOperation` **insert_column**(name: `StringName`, type: `Variant.Type`, at: `int` = `-1`) static

Returns an operation that adds a column named `name` of type `type` at the position `at` (`-1`: at the end). Returns `null` if the name is empty or `type` is not a data type.

### insert_rows

`DataOperation` **insert_rows**(at: `int`, rows: `Dictionary[]`) static

Returns an operation that inserts `rows` (records by column name; a missing key is an absent cell) before the row `at`. `DataTable.apply_operation()` refuses it with `ERR_INVALID_PARAMETER` while a key names no column of the table.

### is_applied

`bool` **is_applied**() const

Returns `true` if the operation is applied to a table and not reverted since.

### is_removal

`bool` **is_removal**() const

Returns `true` for an operation of [remove_rows()](#remove_rows), `false` for [insert_rows()](#insert_rows) and the other kinds.

### merge

`bool` **merge**(next: `DataOperation`)

Merges the edit `next` into this operation if both set the same single cell: this operation keeps its first old value and takes the new value of `next`, so typing in one cell is one undo step. Returns `false` and changes nothing otherwise. Merging applies nothing: apply `next` to the table yourself, before or after the merge.

### move_column

`DataOperation` **move_column**(from: `int`, to: `int`) static

Returns an operation that moves the column `from` to the position `to`, with its cells.

### order_rows

`DataOperation` **order_rows**(order: `PackedInt32Array`) static

Returns an operation that puts the rows in a new order: row `idx` becomes the current row `order[idx]`. `order` must name every row once, for example the result of [DataTable.get_sorted_rows()](Class-DataTable#get_sorted_rows). Returns `null` otherwise.

### remove_column

`DataOperation` **remove_column**(column: `int`) static

Returns an operation that removes the column `column`. The column is kept with its cells and field until the operation is reverted.

### remove_rows

`DataOperation` **remove_rows**(rows: `PackedInt32Array`) static

Returns an operation that removes `rows` (in any order; a row given twice is removed once). The rows are kept with their cells until the operation is reverted, then they come back at their places.

### rename_column

`DataOperation` **rename_column**(column: `int`, name: `StringName`) static

Returns an operation that renames the column `column` to `name`.

### set_cells

`DataOperation` **set_cells**(rows: `PackedInt32Array`, columns: `PackedInt32Array`, values: `Array`) static

Returns an operation that sets the cells (`rows[idx]`, `columns[idx]`) to `values[idx]`; a `null` value makes the cell absent. Returns `null` if the three arrays differ in size. Applying it fails with `ERR_PARAMETER_RANGE_ERROR` for a cell outside the table and with `ERR_INVALID_DATA` for a value that does not convert to the column type.

### set_column_type

`DataOperation` **set_column_type**(column: `int`, type: `Variant.Type`) static

Returns an operation that converts the column `column` to `type`, like [DataTable.set_column_type()](Class-DataTable#set_column_type). The old column is kept, so a revert brings back also the cells that did not convert.

## Guides

- [Data tables](Data-Tables)
