# Keep Comments When Writing YAML

<!-- no version box -->

The `YAML` resource and its editor adapter are removed by #853. Comments are kept by the named write of `YAMLWriter`: the other top entries of the file are copied line by line with their `#` comments, and the entry of that name is replaced in place. Related: [YAML](YAML), [YAMLWriter](Class-YAMLWriter).

<!-- toc -->
**Contents**

1\. [What is kept](#what-is-kept)<br>
2\. [Use it](#use-it)<br>
&emsp;2.1\. [GDScript](#gdscript)<br>
&emsp;2.2\. [C#](#c)<br>
&emsp;2.3\. [C++ (GDExtension)](#c-gdextension)<br>
3\. [Measurements](#measurements)
<!-- /toc -->

## What is kept

- Named write (`YAMLOptions.name`): comments of the other top entries stay; the comment lines directly above the replaced `name:` stay.
- Unnamed write: the file is written from the data; comments are not kept.
- Comments inside a replaced entry are not kept.

## Use it

### GDScript

```gdscript
var options := YAMLOptions.new()
options.name = "stats"
var writer := YAMLWriter.open("res://heroes.yaml", options)
writer.write_record({"hp": 12})
writer.close()
```

### C#

```csharp
var options = new YamlOptions { Name = "stats" };
var writer = YamlWriter.Open("res://heroes.yaml", options);
writer.WriteRecord(new Godot.Collections.Dictionary { { "hp", 12 } });
writer.Close();
```

### C++ (GDExtension)

```cpp
Ref<YAMLOptions> options;
options.instantiate();
options->set_entry_name("stats");
Ref<YAMLWriter> writer = YAMLWriter::open("res://heroes.yaml", options);
writer->write_record(Dictionary({ { "hp", 12 } }));
writer->close();
```

## Measurements

Not measured yet: the baseline comes first.
