# Keep Comments When Editing YAML

Edit a YAML file in the Data Tree dock or in its tables and the comments stay. Related: [YAML](YAML), [Data Docks](Data-Docks).

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [What is kept](#what-is-kept)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [GDScript](#gdscript)<br>
&emsp;3.2\. [C#](#c)<br>
&emsp;3.3\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

- Open a `.yaml` file in the Data Tree dock (or a table of it) and change a value or rename a key.
- Only that line of the file changes. Comments, blank lines, order and indent stay.
- Every example below uses this file:

```yaml
# heroes
name: knight # the hero
stats:
  hp: 10   # health

  mp: 5
```

![The Data Tree dock before the edit](images/YAML/r4_a_before.png)

![After editing hp: only that line changed, comments kept](images/YAML/r4_a_after_edit.png)

## What is kept

| Edit | Result |
|---|---|
| Set a one-line scalar (plain, `'...'`, `"..."`) | that line patched, trailing `# comment` kept |
| Rename a key | key text patched, value and comments kept |
| Edit a cell in a table | same patch as in the tree |
| Edit in a nested sub-container table | only that key is spliced; notice only if the replaced block held a comment |
| Add, remove, move | file written from the data, notice "comments not kept" |
| Flow style (`[...]`, `{...}`), several documents (`---`), block scalars, multi-line values | file written from the data, notice "comments not kept" |

- Every patch is checked by parsing it and comparing with the data; if that fails, the data write is used.
- Undo restores the exact text and clears the notice.
- TOML keeps no comments: every edit writes the file from the data and shows the notice "comments not kept" when the file had a comment (#477).

![A flow-style file: the notice "comments not kept" after an edit](images/YAML/r4_flow_notice.png)

## Use it

The adapter is an editor class without script bindings: GDScript and C# use the dock. A script that calls `set_value()` on a `YAML` resource edits the data, and the kept text is dropped (see [YAML](YAML)).

### GDScript

```gdscript
var yaml := ResourceLoader.load("res://heroes.yaml") as YAML
yaml.set_value("stats/hp", 11) # data edit: comments are not patched
```

### C#

```csharp
var yaml = GD.Load<Yaml>("res://heroes.yaml");
yaml.SetValue("stats/hp", 11); // data edit: comments are not patched
```

### C++ (GDExtension)

Not available: `YAMLTreeAdapter` exists only in the editor.

## Measurements

Windows, editor Mono build.

| Expected | Measured |
|---|---|
| `--test` all pass | 2811/2811 |
| Yaml Example + Test (GDScript, C#) pass | PASSED |
| Patch above 256 KiB parses only the changed part | not measured |

Issue: #581
