# Data Mapper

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
5\. [Error handling](#error-handling)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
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
