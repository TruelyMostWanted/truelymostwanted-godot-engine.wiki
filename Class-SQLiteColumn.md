# SQLiteColumn

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#292](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/292)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A column of a table in an [SQLiteDatabase](Class-SQLiteDatabase).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum Affinity](#enum-affinity)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [affinity](#affinity)<br>
&emsp;4.2\. [declared_type](#declared_type)<br>
&emsp;4.3\. [default_value](#default_value)<br>
&emsp;4.4\. [name](#name)<br>
&emsp;4.5\. [not_null](#not_null)<br>
&emsp;4.6\. [primary_key_index](#primary_key_index)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

[`SQLiteDatabase.get_columns()`](Class-SQLiteDatabase#get_columns) returns one `SQLiteColumn` per column of a table, in table order. All properties are read-only: an `SQLiteColumn` describes the table as it was when [`SQLiteDatabase.get_columns()`](Class-SQLiteDatabase#get_columns) was called and does not change with it.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Affinity` | [affinity](#affinity) | `3` |
| 0.1.0 | `String` | [declared_type](#declared_type) | `""` |
| 0.1.0 | `String` | [default_value](#default_value) | `""` |
| 0.1.0 | `String` | [name](#name) | `""` |
| 0.1.0 | `bool` | [not_null](#not_null) | `false` |
| 0.1.0 | `int` | [primary_key_index](#primary_key_index) | `0` |

## Enumerations

### enum Affinity

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `AFFINITY_INTEGER` | 0 | The column prefers integers (`INTEGER`, `INT`, `BIGINT`, …). |
| 0.1.0 | `AFFINITY_REAL` | 1 | The column prefers floating-point numbers (`REAL`, `FLOAT`, `DOUBLE`, …). |
| 0.1.0 | `AFFINITY_TEXT` | 2 | The column prefers text (`TEXT`, `VARCHAR`, `CLOB`, …). |
| 0.1.0 | `AFFINITY_BLOB` | 3 | The column stores values as they are (`BLOB`, or no declared type). |
| 0.1.0 | `AFFINITY_NUMERIC` | 4 | The column prefers numbers but keeps text that is not a number (`NUMERIC`, `DECIMAL`, `BOOLEAN`, `DATE`, `DATETIME`, …). |

C#: `SQLiteColumn.AffinityEnum` (the enum has a different name there because the property `Affinity` has the same name), for example `SQLiteColumn.AffinityEnum.Integer`. The values are `Integer`, `Real`, `Text`, `Blob` and `Numeric`.

## Property Descriptions

### affinity
`Affinity` **affinity** = `3`
- `Affinity get_affinity()`

The type SQLite prefers for values in this column, derived from `declared_type` by SQLite's rules: a type that contains `INT` is `AFFINITY_INTEGER`; else one with `CHAR`, `CLOB` or `TEXT` is `AFFINITY_TEXT`; else one with `BLOB`, or no type, is `AFFINITY_BLOB`; else one with `REAL`, `FLOAT` or `DOUBLE` (the first four letters are enough) is `AFFINITY_REAL`; everything else is `AFFINITY_NUMERIC`.

**Note:** Except in `STRICT` tables, a column can still hold values of any type.

### declared_type
`String` **declared_type** = `""`
- `String get_declared_type()`

The type as written in `CREATE TABLE`, for example `VARCHAR(40)`. Empty if the column was declared without a type.

### default_value
`String` **default_value** = `""`
- `String get_default_value()`

The SQL text of the `DEFAULT` expression, for example `'none'` (with quotes), `0` or `CURRENT_TIMESTAMP`. Empty if the column has no default.

### name
`String` **name** = `""`
- `String get_name()`

The name of the column.

### not_null
`bool` **not_null** = `false`
- `bool is_not_null()`

If `true`, the column has a `NOT NULL` constraint.

### primary_key_index
`int` **primary_key_index** = `0`
- `int get_primary_key_index()`

The position of the column in the primary key, starting at `1`. `0` if the column is not part of the primary key. For `PRIMARY KEY (b, a)`, `b` is `1` and `a` is `2`.

## Example

**GDScript**
```gdscript
for column in db.get_columns("items"):
	var text = column.name + " " + column.declared_type
	if column.primary_key_index > 0:
		text += " (key)"
	if column.not_null:
		text += " NOT NULL"
	print(text)
```

**C#**
```csharp
foreach (SQLiteColumn column in db.GetColumns("items"))
{
    string text = column.Name + " " + column.DeclaredType;
    if (column.PrimaryKeyIndex > 0)
    {
        text += " (key)";
    }
    if (column.NotNull)
    {
        text += " NOT NULL";
    }
    if (column.Affinity == SQLiteColumn.AffinityEnum.Integer)
    {
        text += " [integer]";
    }
    GD.Print(text);
}
```

**C++ (GDExtension)**
```cpp
TypedArray<SQLiteColumn> columns = db->get_columns("items");
for (int i = 0; i < columns.size(); i++) {
	Ref<SQLiteColumn> column = columns[i];
	String text = column->get_name() + " " + column->get_declared_type();
	if (column->get_primary_key_index() > 0) {
		text += " (key)";
	}
	if (column->is_not_null()) {
		text += " NOT NULL";
	}
	if (column->get_affinity() == SQLiteColumn::AFFINITY_INTEGER) {
		text += " [integer]";
	}
	UtilityFunctions::print(text);
}
```

## Guides

- [Guide: SQLite](SQLite)
