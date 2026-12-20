# JSONFormatter

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Pretty-prints and minifies JSON text.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [minify](#minify)<br>
&emsp;3.2\. [pretty_print](#pretty_print)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[JSONFormatter](Class-JSONFormatter) rewrites valid JSON text without parsing the values: number texts and the key order stay as written. A list or object whose members are all simple values is written on one line, every other one with one member per line. Invalid text returns an empty string and prints the error with its line.




See [JSON](JSON).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `String` | [minify](#minify)(text: String) static |
| 0.3.3 | `String` | [pretty_print](#pretty_print)(text: String, options: JSONOptions = null) static |

## Method Descriptions

### minify
Returns `text` without whitespace outside strings.

### pretty_print
Returns `text` indented with `JSONOptions.indent`, with a final newline.

## Example
**GDScript**

```gdscript
var pretty := JSONFormatter.pretty_print('{"a":[1,2],"b":{"c":1}}')
var small := JSONFormatter.minify(pretty)
```

**C#**

```csharp
string pretty = JsonFormatter.PrettyPrint("{\"a\":[1,2],\"b\":{\"c\":1}}");
string small = JsonFormatter.Minify(pretty);
```

## Guides

- No guide yet.

