# XML

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73)

*Related: [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [JSON](JSON), [INI](INI), [Errors and platforms](#errors).*

The XML module (`modules/xml`) reads and writes records as XML elements without a type marker. The caller names the type. An `.xml` file loads as an [XML](Class-XML) resource with its text and its element tree as `data` ([Text Files](Text-Files)); `XMLReader` and `XMLWriter` are the reader and writer classes of this module.

<!-- toc -->
**Contents**

1\. [What a file looks like](#what-a-file-looks-like)<br>
2\. [Write and read](#write-and-read)<br>
3\. [Options](#options)<br>
4\. [Layout files](#layout-files)<br>
5\. [Errors](#errors)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## What a file looks like

| Value in your game | In the file |
|---|---|
| A list of records | one `record` element per entry below the top element |
| One object alone | the top element with its attributes |
| A simple value | attribute: `id="first_blood"` |
| A nested object | a child element: `<reward gold="50"/>` |
| A list inside a record | a child element per entry |
| A list of simple values | one attribute text: `tags="melee,metal"` |
| A dictionary | one entry element per key with the attribute `key` |

```xml
<?xml version="1.0" encoding="UTF-8"?>
<items>
	<record id="first_blood" tags="melee,metal">
		<reward gold="50"/>
	</record>
	<record id="survivor"/>
</items>
```

- The declaration is always written. No type, text, CDATA or comment is written.
- Text is escaped. A line break in an attribute is written `&#10;`.
- A character that XML 1.0 cannot hold is an error: nothing is written.
- Reading takes a value from an attribute or from a child element that holds only text.
- Without a class or a layout every value is text. With a class (`Array[Item]`) the values get the types of its variables.
- No `$type` is written. A 0.3.2 file with `$type` or `$script`: these are unknown names.
- A top element with an attribute is one record. Without a type, every child element is one record.
- Comments and processing instructions are dropped on read. A write replaces the whole file.

## Write and read

```gdscript
# A list of records
var quests: Array = [{"id": "first_blood", "tags": ["melee", "metal"], "reward": {"gold": 50}}, {"id": "survivor"}]
var text := XMLSerializer.serialize(quests)
# One object alone, a value with parts
print(XMLSerializer.serialize({"name": "Ada", "position": {"x": 4, "y": 2}}))
# Read back: without a type every value is text
var records: Array = XMLDeserializer.deserialize(text, null)
print(records[0].reward.gold)
# A name, and a file
var options := XMLOptions.new()
options.name = "items"
XMLSerializer.serialize_to_file("user://quests.xml", quests, options)
var result := XMLDeserializer.try_deserialize(FileAccess.get_file_as_string("user://quests.xml"), null, options)
if not result.is_ok():
	print(result.get_error_message(), " at line ", result.get_error_line())
# One record at a time
var reader := XMLReader.open("user://quests.xml")
while not reader.is_eof():
	var record = reader.read_record()
	print(record)
reader.close()
```

```csharp
var first = new Godot.Collections.Dictionary { ["id"] = "first_blood", ["tags"] = new Godot.Collections.Array { "melee", "metal" }, ["reward"] = new Godot.Collections.Dictionary { ["gold"] = 50 } };
var quests = new Godot.Collections.Array { first, new Godot.Collections.Dictionary { ["id"] = "survivor" } };
var text = XmlSerializer.Serialize(quests);
GD.Print(XmlSerializer.Serialize(new Godot.Collections.Dictionary { ["name"] = "Ada", ["position"] = new Godot.Collections.Dictionary { ["x"] = 4, ["y"] = 2 } }));
var records = XmlDeserializer.Deserialize(text, default).AsGodotArray();
GD.Print(records[0].AsGodotDictionary()["reward"]);
var options = new XmlOptions();
options.Name = "items";
XmlSerializer.SerializeToFile("user://quests.xml", quests, options);
var result = XmlDeserializer.TryDeserialize(FileAccess.GetFileAsString("user://quests.xml"), default, options);
if (!result.IsOk())
{
    GD.Print(result.GetErrorMessage(), " at line ", result.GetErrorLine());
}
var reader = XmlReader.Open("user://quests.xml");
while (!reader.IsEof())
{
    GD.Print(reader.ReadRecord());
}
reader.Close();
```

```cpp
Ref<XMLOptions> options;
options.instantiate();
options->set_name("items");
Ref<DataResult> result = XMLDeserializer::try_deserialize(FileAccess::get_file_as_string("user://quests.xml"), Variant(), options);
if (!result->is_ok()) {
	print_line(result->get_error_message(), " at line ", result->get_error_line());
}
Ref<XMLReader> reader = XMLReader::open("user://quests.xml");
while (!reader->is_eof()) {
	Variant record = reader->read_record();
	print_line(record);
}
reader->close();
```

C++ (GDExtension): `XMLWriter::open()`, `write_records()`, `close()`, `XMLReader::open()`, `read_record()`.

The same code is in the test project (`minimal-test-projects/xml`, `Example.gd` and `Example.cs`).

## Options

| Field | Default | Meaning |
|---|---|---|
| `name` | `""` | name of the top element; empty: the file name when it is an XML name, else `records`; a read with a name takes only a top element of that name |
| `record_name` | `"record"` | name of every list entry element, at the top and nested; a read ignores the names of the entries |
| `indent` | `"\t"` | indent of one level: tabs or spaces only; empty writes one line; other characters are refused with an error |
| `layout` | `null` | names and types for a read without a type |
| `build_on_worker` | `false` | `request_` calls build objects on the worker |
| `mapping` | `null` | never null: setting `null` gives fresh default options (`DataMapperOptions`: enum names, color form, name case) |

- `XMLOptions.new()` has the engine defaults; a call without options uses the Project Settings. `create_from_project_settings()` fills an object with them (`data_files/xml/indent`, `data_files/mapping/*`).

## Layout files

`serialize_to_file("user://items.xml", ...)` of typed objects also writes `items_data_layout.xml`: one record per column (`name`, `type`, `kind`, `enum_names`, `object_class`). A read without a type uses it. With `name = "items"` the file is `items.items_data_layout.xml`.

## Errors

`try_` calls return a `DataResult`. A wrong tag: `ERR_PARSE_ERROR`; another encoding than UTF-8, or a character XML 1.0 cannot hold: `ERR_INVALID_DATA`; a name that finds no top element: `ERR_DOES_NOT_EXIST`; two keys of one dictionary that clash: `ERR_DUPLICATE_SYMBOL`; one record above 16 MiB: `ERR_OUT_OF_MEMORY`. A `DOCTYPE` is skipped with a warning and never expanded. Web: `request_` calls run in slices of the main thread.

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, a 10 MiB file, median of 5. No exported template was measured.

| Value of the `XML` resource | Expected | Measured |
|---|---|---|
| `load()` time | 822 ms (0.3.2 baseline) | 833 ms |
| Memory after `load()` | 509 MB (baseline 499 MB plus the 10.5 MB of kept UTF-8 text) | 534 MB |

The serializers and deserializers of this module are not measured.
