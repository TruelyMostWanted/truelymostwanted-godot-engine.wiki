# Values and Rules: Changes in #836

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

*Rules: [Data Mapper](Data-Mapper), [Node records](Node-Records), [Node path calls](Node-Path-Calls).*

Issue #836 changes how `DataMapper` writes values. This page lists what changed for script users.

<!-- toc -->
**Contents**

1\. [What Changed](#what-changed)<br>
2\. [Example](#example)<br>
3\. [Open Points](#open-points)<br>
4\. [Measurements](#measurements)
<!-- /toc -->

## What Changed

- **Resource with a file.** `DataMapper.to_values()` writes a resource that has a file, below the top-level object, as its path, like `res://resources/icon.png`. `from_values()` reads the path back to the resource.
- **Flags.** An `@export_flags` variable is a list of names in lower case, like `["ice", "poison"]`. The names drop the prefix the flags share. Reading accepts the names in any case, or the number.
- **Lists of parts.** A list of values with parts, like `PackedVector2Array`, is one text in the flat formats: `0 0,16 0`. The parts of one value are joined with a space, the values with a comma. JSON, YAML and TOML keep a list of records.
- **Flat tables.** The columns of a table follow the declared type of the variable, not its value. So an empty list and a null object give the same columns.
- **Empty object cells.** An empty cell of an object read back gives `null`.
- **Escaped column names.** A dot inside a flat column name is escaped as `\.`, so `reward\.gold` is one name and not a part.
- **`number_to_text`.** Numbers are written as text with the same digits every time.

## Example

```gdscript
var item := ValueRulesItem.new()
item.elements = 6
item.icon = load("res://value-rules/resources/icon.png")
var values: Variant = DataMapper.to_values(item)
print(values)
var back: ValueRulesItem = DataMapper.from_values(values, ValueRulesItem)
print(back.elements, " ", back.category, " ", back.tint, " ", back.icon.resource_path)
```

```csharp
var script = GD.Load<GDScript>("res://value-rules/scripts/gd/ValueRulesItem.gd");
var item = (GodotObject)script.New();
item.Set("elements", 6);
item.Set("icon", GD.Load<Texture2D>("res://value-rules/resources/icon.png"));
var values = Godot.DataMapper.ToValues(item, null);
GD.Print(values);
var back = Godot.DataMapper.FromValues(values, script).AsGodotObject();
GD.Print(back.Get("elements"), " ", back.Get("category"), " ", back.Get("tint"), " ", ((Resource)back.Get("icon")).ResourcePath);
```

```cpp
// item: a Ref<Resource> with the variables elements and icon
DataMapper *mapper = DataMapper::get_singleton();
Variant values = mapper->to_values(item);
print_line(values);
Variant back = mapper->from_values(values, item->get_script());
```

The value of `elements` is `["ice", "poison"]`. The value of `icon` is the path, and reading it back gives the same resource again.

## Open Points

- Colors: always `#rrggbbaa`, also an opaque one (`#ff8000ff`). An HDR color (a part below 0 or above 1) is written as its parts `r`, `g`, `b`, `a`. Reading accepts `#rrggbb`, `#rrggbbaa`, a color name and the parts.

## Measurements

Not measured yet: the baseline comes first.
