# SQLiteStatement

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#252](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/252)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A prepared SQL statement of an [SQLiteDatabase](Class-SQLiteDatabase).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum StepResult](#enum-stepresult)<br>
&emsp;3.2\. [enum ColumnType](#enum-columntype)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [bind_blob](#bind_blob)<br>
&emsp;4.2\. [bind_float](#bind_float)<br>
&emsp;4.3\. [bind_int](#bind_int)<br>
&emsp;4.4\. [bind_null](#bind_null)<br>
&emsp;4.5\. [bind_text](#bind_text)<br>
&emsp;4.6\. [bind_value](#bind_value)<br>
&emsp;4.7\. [bind_values](#bind_values)<br>
&emsp;4.8\. [clear_bindings](#clear_bindings)<br>
&emsp;4.9\. [get_bind_parameter_count](#get_bind_parameter_count)<br>
&emsp;4.10\. [get_bind_parameter_index](#get_bind_parameter_index)<br>
&emsp;4.11\. [get_column_blob](#get_column_blob)<br>
&emsp;4.12\. [get_column_count](#get_column_count)<br>
&emsp;4.13\. [get_column_float](#get_column_float)<br>
&emsp;4.14\. [get_column_int](#get_column_int)<br>
&emsp;4.15\. [get_column_name](#get_column_name)<br>
&emsp;4.16\. [get_column_text](#get_column_text)<br>
&emsp;4.17\. [get_column_type](#get_column_type)<br>
&emsp;4.18\. [get_column_value](#get_column_value)<br>
&emsp;4.19\. [get_row](#get_row)<br>
&emsp;4.20\. [get_sql](#get_sql)<br>
&emsp;4.21\. [reset](#reset)<br>
&emsp;4.22\. [step](#step)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

An `SQLiteStatement` is compiled once with [`SQLiteDatabase.prepare()`](Class-SQLiteDatabase#prepare) and can then be bound and run many times, which is faster than passing the same SQL to [`SQLiteDatabase.execute()`](Class-SQLiteDatabase#execute) again and again.


**C++ (GDExtension)**
```cpp
Ref<SQLiteStatement> select = db->prepare("SELECT name, weight FROM items;");
while (select->step() == SQLiteStatement::STEP_RESULT_ROW) {
	UtilityFunctions::print(select->get_column_text(0), " ", select->get_column_float(1));
}
```

Parameter indices start at `1` (as in SQL's `?1`), column indices start at `0`. Errors are reported through the `Error` return values and [`SQLiteDatabase.get_last_error_message()`](Class-SQLiteDatabase#get_last_error_message) of the database. A statement keeps its database object alive, but stops working when the database is closed.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [bind_blob](#bind_blob)(index: `int`, value: `PackedByteArray`) |
| 0.1.0 | `Error` | [bind_float](#bind_float)(index: `int`, value: `float`) |
| 0.1.0 | `Error` | [bind_int](#bind_int)(index: `int`, value: `int`) |
| 0.1.0 | `Error` | [bind_null](#bind_null)(index: `int`) |
| 0.1.0 | `Error` | [bind_text](#bind_text)(index: `int`, value: `String`) |
| 0.1.0 | `Error` | [bind_value](#bind_value)(index: `int`, value: `Variant`) |
| 0.1.0 | `Error` | [bind_values](#bind_values)(params: `Variant`) |
| 0.1.0 | `Error` | [clear_bindings](#clear_bindings)() |
| 0.1.0 | `int` | [get_bind_parameter_count](#get_bind_parameter_count)() const |
| 0.1.0 | `int` | [get_bind_parameter_index](#get_bind_parameter_index)(name: `String`) const |
| 0.1.0 | `PackedByteArray` | [get_column_blob](#get_column_blob)(column: `int`) const |
| 0.1.0 | `int` | [get_column_count](#get_column_count)() const |
| 0.1.0 | `float` | [get_column_float](#get_column_float)(column: `int`) const |
| 0.1.0 | `int` | [get_column_int](#get_column_int)(column: `int`) const |
| 0.1.0 | `String` | [get_column_name](#get_column_name)(column: `int`) const |
| 0.1.0 | `String` | [get_column_text](#get_column_text)(column: `int`) const |
| 0.1.0 | `ColumnType` | [get_column_type](#get_column_type)(column: `int`) const |
| 0.1.0 | `Variant` | [get_column_value](#get_column_value)(column: `int`) const |
| 0.1.0 | `Dictionary` | [get_row](#get_row)() const |
| 0.1.0 | `String` | [get_sql](#get_sql)() const |
| 0.1.0 | `Error` | [reset](#reset)() |
| 0.1.0 | `StepResult` | [step](#step)() |

## Enumerations

### enum StepResult

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `STEP_RESULT_ROW` | 0 | A result row is available. |
| 0.1.0 | `STEP_RESULT_DONE` | 1 | The statement has finished. |
| 0.1.0 | `STEP_RESULT_ERROR` | 2 | The statement failed. |

C#: `SQLiteStatement.StepResult`, for example `SQLiteStatement.StepResult.Row`.

### enum ColumnType

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `COLUMN_TYPE_INTEGER` | 0 | A 64-bit signed integer. |
| 0.1.0 | `COLUMN_TYPE_FLOAT` | 1 | A 64-bit floating-point number. |
| 0.1.0 | `COLUMN_TYPE_TEXT` | 2 | A UTF-8 string. |
| 0.1.0 | `COLUMN_TYPE_BLOB` | 3 | Raw bytes. |
| 0.1.0 | `COLUMN_TYPE_NULL` | 4 | NULL. |

C#: `SQLiteStatement.ColumnType`, for example `SQLiteStatement.ColumnType.Integer`.

## Method Descriptions

### bind_blob
`Error` **bind_blob**(index: `int`, value: `PackedByteArray`)

Binds `value` as a BLOB to the parameter at `index`. Returns `ERR_INVALID_PARAMETER` if `index` is out of range.

### bind_float
`Error` **bind_float**(index: `int`, value: `float`)

Binds `value` as a REAL to the parameter at `index`.

### bind_int
`Error` **bind_int**(index: `int`, value: `int`)

Binds `value` as an INTEGER to the parameter at `index`.

### bind_null
`Error` **bind_null**(index: `int`)

Binds NULL to the parameter at `index`.

### bind_text
`Error` **bind_text**(index: `int`, value: `String`)

Binds `value` as TEXT (UTF-8) to the parameter at `index`.

### bind_value
`Error` **bind_value**(index: `int`, value: `Variant`)

Binds `value` to the parameter at `index`, choosing the SQLite type from the [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) type as described in [SQLiteDatabase](Class-SQLiteDatabase). Returns `ERR_INVALID_PARAMETER` for unsupported types.

### bind_values
`Error` **bind_values**(params: `Variant`)

Binds all parameters at once: an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) binds by position and must have one value per parameter, a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) binds named parameters by their name without the prefix.

### clear_bindings
`Error` **clear_bindings**()

Sets all parameters to NULL. `reset()` keeps the bound values.

### get_bind_parameter_count
`int` **get_bind_parameter_count**() const

Returns the number of parameters of the statement (the largest parameter index).

### get_bind_parameter_index
`int` **get_bind_parameter_index**(name: `String`) const

Returns the index of the named parameter `name`, including its prefix (for example `":id"`), or `0` if there is no such parameter.

### get_column_blob
`PackedByteArray` **get_column_blob**(column: `int`) const

Returns the value of `column` in the current row as bytes.

### get_column_count
`int` **get_column_count**() const

Returns the number of columns in the result rows, `0` for statements that return no rows.

### get_column_float
`float` **get_column_float**(column: `int`) const

Returns the value of `column` in the current row as a `float`.

### get_column_int
`int` **get_column_int**(column: `int`) const

Returns the value of `column` in the current row as an `int`.

### get_column_name
`String` **get_column_name**(column: `int`) const

Returns the name of `column` (its alias if the query uses `AS`).

### get_column_text
`String` **get_column_text**(column: `int`) const

Returns the value of `column` in the current row as a [String](https://docs.godotengine.org/en/stable/classes/class_string.html).

### get_column_type
`ColumnType` **get_column_type**(column: `int`) const

Returns the type of the value of `column` in the current row. SQLite stores a type per value, so the type can change from row to row.

### get_column_value
`Variant` **get_column_value**(column: `int`) const

Returns the value of `column` in the current row as an `int`, `float`, [String](https://docs.godotengine.org/en/stable/classes/class_string.html), [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) or `null`, depending on its type.

### get_row
`Dictionary` **get_row**() const

Returns the current row as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) that maps column names to values, like a row of [`SQLiteDatabase.query()`](Class-SQLiteDatabase#query).

### get_sql
`String` **get_sql**() const

Returns the SQL text of the statement.

### reset
`Error` **reset**()

Resets the statement so that it can run again from the start with `step()`. The bound parameter values are kept.

### step
`StepResult` **step**()

Runs the statement until the next result row. Returns `STEP_RESULT_ROW` when a row is available through the `get_column_*` methods, `STEP_RESULT_DONE` when the statement has finished, and `STEP_RESULT_ERROR` on failure (see [`SQLiteDatabase.get_last_error_message()`](Class-SQLiteDatabase#get_last_error_message)). After `STEP_RESULT_DONE`, further calls return `STEP_RESULT_DONE` until `reset()` is called; call `reset()` before running the statement again.

## Example
**GDScript**
```gdscript
var insert = db.prepare("INSERT INTO items (name, weight) VALUES (?1, ?2);")
for item in items:
	insert.bind_text(1, item.name)
	insert.bind_float(2, item.weight)
	insert.step()
	insert.reset()

var select = db.prepare("SELECT name, weight FROM items;")
while select.step() == SQLiteStatement.STEP_RESULT_ROW:
	print(select.get_column_text(0), " ", select.get_column_float(1))
```

**C#**
```csharp
SQLiteStatement insert = db.Prepare("INSERT INTO items (name, weight) VALUES (?1, ?2);");
foreach (var item in items)
{
    insert.BindText(1, item.Name);
    insert.BindFloat(2, item.Weight);
    insert.Step();
    insert.Reset();
}

SQLiteStatement select = db.Prepare("SELECT name, weight FROM items;");
while (select.Step() == SQLiteStatement.StepResult.Row)
    GD.Print(select.GetColumnText(0), " ", select.GetColumnFloat(1));
```
## Guides

- [Guide: SQLite](SQLite)
