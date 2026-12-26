# Data Mapper

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!882](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/882) [!891](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/891)

`DataMapper` turns objects, typed arrays, typed dictionaries and resources into plain values and back. The type comes from the call; a file never stores it. Related: [[Data-Layout]], [[Editor-Data-Formats]], [[Class-DataMapper]], [[Class-DataMapperOptions]], [[Class-DataResult]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Settings, three levels](#settings-three-levels)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [GDScript](#gdscript)<br>
&emsp;4.2\. [C#](#c)<br>
&emsp;4.3\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [How values are written](#how-values-are-written)<br>
6\. [Flat tables: nested objects](#flat-tables-nested-objects)<br>
7\. [Reading back](#reading-back)<br>
8\. [Error handling](#error-handling)<br>
9\. [Further](#further)<br>
10\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it
- Project Settings `data_files/mapping/enum_form`, `color_form`, `name_case` (advanced settings).
- No dock of its own: every data format and the data docks are built on it.

## Data model and files
- Example class `DmExampleItem`: `id`, `label`, `rarity` (enum), `tint` (Color).
- Plain values: dictionaries, arrays, text, numbers, booleans, `null`.
- Default values are always written, so every record has the same names.

## Settings, three levels
| Level | Where |
|---|---|
| Project | Project Settings `data_files/mapping/...`: calls without options |
| Call | a `DataMapperOptions` object as the last argument |
| Class | `DataMapper.register_converter(type, to_values, from_values)` |

| Option | Values (default first) |
|---|---|
| `enum_form` | name, number |
| `color_form` | hex (`#ff8000`), parts (`r`, `g`, `b`, `a`) |
| `name_case` | snake, as declared, camel, pascal |

- `DataMapperOptions.new()` has the engine defaults; `create_from_project_settings()` has the project values.
- Reading accepts every enum, color and name form.

## Use it
### GDScript
<!-- embed: minimal-test-projects/data-mapper/scripts/gd/Example.gd#L8-L16 -->
### C#
<!-- embed: minimal-test-projects/data-mapper/scripts/cs/Example.cs#L11-L19 -->
### C++ (GDExtension)
- Missing: no C++ example in the test project yet. The class is core (`api_type="core"`), so the bindings are the same as above.

## How values are written

| Value | JSON, YAML, TOML | XML, INI, flat tables |
|---|---|---|
| Enum | name in lower case without the shared prefix: `heavy_armor` | the same |
| Flags | list of names | names in one text |
| Color | `#rrggbbaa`; an HDR color as `r`, `g`, `b`, `a` | the same |
| `TimeSpan` | text: `04:00:00` | the same |
| `DateTime` | text in UTC: `2026-12-24T17:30:00Z` | the same |
| `Vector2` and other values with parts | record of its parts | XML: child element. INI and flat tables: `grid_size.x` |
| List of simple values | list | one text: `a,"b,c"`, quoted like a CSV line |
| `PackedVector2Array` and other lists of parts | list of records | one text: `0 0,16 0` |
| `PackedByteArray` | Base64 text | the same |
| Resource with a file, inside an object | its path | the same |

- A float is the shortest text that reads back to the same value, always with a decimal point.
- An object that contains itself stops the call with an error.
- Binary layouts store numbers instead of names: see [Binary Layout](Binary-Layout).

## Flat tables: nested objects

CSV, binary layouts and SQLite write one table per list of objects. A `Quest` with a `reward` and a list of `objectives` gives two tables:

```csv
index,id,reward.gold
0,rat_problem,50
```

```csv
parent,kind,count
0,kill,5
```

- The second table is `quests.objectives`. `parent` names the row of the first table: by `index`, or by the variable in the `key` option.
- The columns follow the declared type, so an empty list has the same columns as a full one.
- A dot inside a dictionary key is written `\.`: `prices.iron\.sword`.
- An object whose cells are all empty reads back as `null`.

## Reading back

| In the file | Result |
|---|---|
| A name the class does not have | ignored, with a warning in the `DataResult` |
| A variable is missing | the object keeps its default, with a warning in the `DataResult` |
| A value does not fit its type | error that names the variable |
| A path without a file | `null`, with a warning |
| An inner row whose `parent` names no row | error |

## Error handling
- `to_values`, `from_values`, `from_values_into` print the error and return `null`.
- The `try_` twins return a `DataResult` and never print: `is_ok()`, `get_value()`, `get_error_message()`, `get_error_variable()` (for example `objectives[2].reward.gold`), `get_warnings()`.
- Format calls also fill `get_error_line()` and `get_error_column()` (1-based).

## Further
- Tables: `values_to_tables` / `tables_to_values` flatten records; inner lists become `table.variable` linked by `parent`.
- Reserved variable names: `key`, `index`, `parent`, `value`.
- Platforms (Windows, Linux, macOS, Android, iOS, Web): no files, no threads; lists are safe to read from worker threads. A converter on a worker thread must be thread-safe.
- Issue: #829

## Measurements
- Not measured for this feature.
