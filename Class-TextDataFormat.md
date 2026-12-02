# TextDataFormat

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class of the data file formats [INI](Class-INI), [CSV](Class-CSV), [XML](Class-XML), [TOML](Class-TOML) and [YAML](Class-YAML).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [data](#data)<br>
&emsp;4.2\. [options](#options)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [clear](#clear)<br>
&emsp;5.2\. [encode_to_text](#encode_to_text)<br>
&emsp;5.3\. [get_error_column](#get_error_column)<br>
&emsp;5.4\. [get_error_line](#get_error_line)<br>
&emsp;5.5\. [get_error_message](#get_error_message)<br>
&emsp;5.6\. [get_parsed_text](#get_parsed_text)<br>
&emsp;5.7\. [get_recognized_extensions](#get_recognized_extensions)<br>
&emsp;5.8\. [load](#load)<br>
&emsp;5.9\. [parse](#parse)<br>
&emsp;5.10\. [save](#save)<br>
&emsp;5.11\. [validate](#validate)
<!-- /toc -->

## Description

`TextDataFormat` holds the parsed `data` of one text file. It is the abstract base of [INI](Class-INI), [CSV](Class-CSV), [XML](Class-XML), [TOML](Class-TOML) and [YAML](Class-YAML) and of formats added by modules or extensions; use one of those classes. Like [JSON](Class-JSON), these classes are [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)s: `load("res://x.ini")` of a plain file returns the format resource, while files with a `$type` marker load as the serialized resource. Plain files load with the project default options.

`TextDataFormat` is the text document of a data file, nothing else: `parse()` with the kept text, the error with line and column, `options`, `load()` and `save()`, `validate()` and the file extensions. It holds no data model shared by the formats. Each format class gives `data` its own type ([CSV](Class-CSV): Array of rows, [INI](Class-INI), [XML](Class-XML) and [TOML](Class-TOML): Dictionary, [YAML](Class-YAML): any value) and has its own API to read and edit it, such as [`CSV.get_cell()`](Class-CSV#get_cell), [`INI.set_value()`](Class-INI#set_value), [`XML.get_root()`](Class-XML#get_root), [`TOML.get_value()`](Class-TOML#get_value) or [`YAML.get_value()`](Class-YAML#get_value). The loaders, the text editor and the serializer treat all formats alike through this class; the editor has an inspector ([Data File Inspector](Data-File-Inspector)) and docks per format. [JSON](Class-JSON) is not a `TextDataFormat`, but works the same way.

| The base does | Each format does |
|---|---|
| `parse()` with kept text, `get_error_message()` / `get_error_line()` / `get_error_column()` | the type of `data` |
| `options`, `load()`, `save()`, `encode_to_text()` | its editing API (`CSV.set_cell()`, `INI.set_value()`, `XML.get_root()`, ...) |
| `validate()` against a [DataTableSchema](Class-DataTableSchema) | how a schema maps to it (CSV columns, XML attributes) |
| `get_recognized_extensions()`, the signal `changed` | its inspector and dock in the editor |

`parse()` reads text into `data`. With `keep_text`, the text is kept (also if it has errors, like [`JSON.data`](Class-JSON#data) after [`JSON.parse()`](Class-JSON#parse)) and written back as it is on save while `data` is unchanged, so comments and formatting survive. The editor keeps the text of files it opens; exported games do not, to save memory.

The instance methods `load()` and `save()` work like `ConfigFile.load()` and `ConfigFile.save()`: they do not use the resource cache and do not set `Resource.resource_path`. In exported games `res://` is read-only, so save to `user://`.

Changing the data (in the inspector, by setting `data`, or with the editing methods of the subclasses such as [`INI.set_value()`](Class-INI#set_value), [`CSV.set_cell()`](Class-CSV#set_cell) or the writes of [XMLElement](Class-XMLElement)) drops the kept text, so comments and formatting are lost on the next save.

`options` decides how text is read and written ([`SerializerOptions`](Class-SerializerOptions) for the mapping; the text properties such as [`CSV.delimiter`](Class-CSV#delimiter) and [`JSON.indent`](Class-JSON#indent) belong to the format instance). `null` uses the project settings.

**GDScript**
```gdscript
var file = TOML.new()
if file.parse("# Window\n[window]\nwidth = 1280\n", true) == OK:
	print(file.data["window"]["width"]) # Prints 1280
	file.save("user://window.toml") # Saved as parsed, with the comment.
else:
	print("Line %d, column %d: %s" % [file.get_error_line(), file.get_error_column(), file.get_error_message()])
```

**C#**
```csharp
var file = new Toml();
if (file.Parse("# Window\n[window]\nwidth = 1280\n", true) == Error.Ok)
{
	GD.Print(file.Data.AsGodotDictionary()["window"].AsGodotDictionary()["width"]); // Prints 1280
	file.Save("user://window.toml"); // Saved as parsed, with the comment.
}
else
{
	GD.Print($"Line {file.GetErrorLine()}, column {file.GetErrorColumn()}: {file.GetErrorMessage()}");
}
```

**Note:** An instance should be used by one thread at a time.

## Properties

| Type | Name | Default |
|---|---|---|
| `Variant` | [data](#data) | `{}` |
| `SerializerOptions` | [options](#options) |  |

## Methods

| Return | Signature |
|---|---|
| `void` | [clear](#clear)() |
| `String` | [encode_to_text](#encode_to_text)() const |
| `int` | [get_error_column](#get_error_column)() const |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| `String` | [get_parsed_text](#get_parsed_text)() const |
| `PackedStringArray` | [get_recognized_extensions](#get_recognized_extensions)() const |
| `Error` | [load](#load)(path: `String`) |
| `Error` | [parse](#parse)(text: `String`, keep_text: `bool` = `false`) |
| `Error` | [save](#save)(path: `String`) |
| `DataTableValidation` | [validate](#validate)(schema: `DataTableSchema`, options: `DataTableValidationOptions` = `null`) const |

## Property Descriptions

### data
`Variant` **data** = `{}`
- `void set_data(value: Variant)`
- `Variant get_data()`

The parsed content: the type depends on the format ([Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) for [INI](Class-INI), [XML](Class-XML) and [TOML](Class-TOML), [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) rows for [CSV](Class-CSV), any [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) for [YAML](Class-YAML)). Setting it drops the kept parsed text and clears the error of the last `parse()`. Setting a value of the wrong type for the format prints an error.

### options
`SerializerOptions` **options**
- `void set_options(value: SerializerOptions)`
- `SerializerOptions get_options()`

The options used by `parse()`, `encode_to_text()` and `save()`. `null` uses the project settings under `filesystem/resources/text_formats/`.

## Method Descriptions

### clear
`void` **clear**()

Resets `data` to the empty value of the format, removes the kept text and clears the error. Subclasses also reset their own state, for example the header of a [CSV](Class-CSV).

### encode_to_text
`String` **encode_to_text**() const

Returns `data` as text of this format, using `options`. Prints an error and returns an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) if `data` does not fit the format. Unlike `save()`, it never returns the kept text.

### get_error_column
`int` **get_error_column**() const

Returns the 1-based column of the error of the last call to `parse()` or `load()`, or `0` if there was no error or the column is unknown. [INI](Class-INI), [CSV](Class-CSV) and [XML](Class-XML) always return `0`; [TOML](Class-TOML) and [YAML](Class-YAML) report the column.

### get_error_line
`int` **get_error_line**() const

Returns the 1-based line of the error of the last call to `parse()` or `load()`, or `0` if there was no error.

### get_error_message
`String` **get_error_message**() const

Returns the error message of the last call to `parse()` or `load()`, or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) if there was no error.

### get_parsed_text
`String` **get_parsed_text**() const

Returns the text kept by `parse()` with `keep_text` set, or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) if no text is kept. The text is dropped when `data` changes.

### get_recognized_extensions
`PackedStringArray` **get_recognized_extensions**() const

Returns the file extensions of this format, without the dot, for example `["yaml", "yml"]` for [YAML](Class-YAML).

### load
`Error` **load**(path: `String`)

Reads the file at `path` and parses it, like `ConfigFile.load()`. The resource cache is not used and `Resource.resource_path` is not changed. Returns `OK`, or an error code if the file can't be read or parsed; see `get_error_message()`.

### parse
`Error` **parse**(text: `String`, keep_text: `bool` = `false`)

Parses `text` with `options` and stores the result in `data`. If `keep_text` is `true`, the text is kept for `get_parsed_text()` and `save()`, also if parsing fails. Returns `OK`, or `ERR_PARSE_ERROR` and stores the error for `get_error_message()`, `get_error_line()` and `get_error_column()`. After an error, `data` is the empty value of the format.

### save
`Error` **save**(path: `String`)

Writes the file at `path`, like `ConfigFile.save()`. If text was kept by `parse()` and `data` has not changed since, the kept text is written, so comments and formatting survive; otherwise `data` is written with `options`. Returns `OK` or an error code. In exported games `res://` is read-only: save to `user://`.

### validate
`DataTableValidation` **validate**(schema: `DataTableSchema`, options: `DataTableValidationOptions` = `null`) const

Validates `data` against `schema` and returns the issues (see [`DataTableSchema.validate()`](Class-DataTableSchema#validate)). If the last `parse()` failed, the result holds one `DataTableValidation.ISSUE_KIND_PARSE_ERROR` with the line of `get_error_line()`.

With [`DataTableValidationOptions.keep_positions`](Class-DataTableValidationOptions#keep_positions) and the text kept by `parse()` (the editor keeps it), every issue gets its 1-based line: exact for [CSV](Class-CSV) rows (also with quoted cells over several lines), searched by the keys of the issue path for the other formats.

**GDScript**
```gdscript
var items = CSV.new()
items.parse(FileAccess.get_file_as_string("res://data/items.csv"))
var result = items.validate(load("res://data/items_schema.tres"))
for i in result.get_issue_count():
	print("Row %d: %s" % [result.get_issue_row(i), result.get_issue_message(i)])
```

**C#**
```csharp
var items = new Csv();
items.Parse(FileAccess.GetFileAsString("res://data/items.csv"));
DataTableValidation result = items.Validate(GD.Load<DataTableSchema>("res://data/items_schema.tres"));
for (int i = 0; i < result.GetIssueCount(); i++)
{
	GD.Print($"Row {result.GetIssueRow(i)}: {result.GetIssueMessage(i)}");
}
```

Validation is never done on load or when `data` changes; call this method when needed.
