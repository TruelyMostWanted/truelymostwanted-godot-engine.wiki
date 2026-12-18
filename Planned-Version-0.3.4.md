# Planned: Version 0.3.4

![Banner of Truely 0.3.4](images/Whats-New/planned/banner-0.3.4.png)

*0.3.4 makes the data file formats of 0.3.3 faster and cleans up behind them. No new features; plans can change.*

After [Version 0.3.3](Whats-New-0.3.3) · Next: [Version 0.4.0](Planned-Version-0.4.0) · Tracker: [#914](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/914)

<!-- toc -->
**Contents**

1\. [Optimize the readers and writers](#optimize-the-readers-and-writers)<br>
2\. [Measure large files in every format](#measure-large-files-in-every-format)<br>
3\. [Clean up](#clean-up)<br>
&emsp;3.1\. [Remove the `.gdtable` format](#remove-the-gdtable-format)<br>
&emsp;3.2\. [Remove replaced code](#remove-replaced-code)<br>
&emsp;3.3\. [Fix the warnings in the release CI](#fix-the-warnings-in-the-release-ci)<br>
4\. [Not in 0.3.4](#not-in-034)
<!-- /toc -->

## Optimize the readers and writers

The readers of 0.3.3 are new and slower than those of 0.3.2. They should be at least as fast again. Class names, methods and results stay, so projects get the speed without a change. Issue: [#913](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/913).

Time to read 100,000 records in GDScript. The target is the time of 0.3.2. All numbers: [Measurements of 0.3.3](Whats-New-0.3.3#reading-data-files).

| Format | Godot 4.8 | Truely 0.3.3 | Target for 0.3.4 |
|---|---|---|---|
| XML | 751 ms | 760 ms | 197 ms |
| INI | 991 ms | 580 ms | 207 ms |
| YAML | – | 433 ms | 185 ms |
| JSON, `JSONReader` | – | 298 ms | 157 ms |
| TOML | – | 270 ms | 192 ms |
| CSV | 999 ms | 213 ms | 187 ms |

- Binary records and SQLite are already as fast as in 0.3.2.
- Loading a JSON file into a table is optimized too: it takes 393 to 415 ms, the target is 78.5 ms.
- The writers are measured first, then the slow ones are optimized.
- A format that misses its target does not hold up the release.

## Measure large files in every format

Reading and writing 100,000 records and 10,000 nested records, in GDScript and C#, with 0.3.2 next to it. Issue: [#842](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/842).

## Clean up

### Remove the `.gdtable` format

0.3.3 has two binary formats for records: `.gdtable` and the [binary layout](Binary-Layout). `.gdtable` goes; JSON, CSV, SQLite and binary records replace it. `DataTable` stays as the table in memory. Issue: [#915](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/915).

**This is the only breaking change.** Convert your files with 0.3.3, before the update:

```gdscript
var table: DataTable = load("res://items.gdtable")
JSONSerializer.serialize_to_file("res://items.json", table.rows)
```

### Remove replaced code

Old and duplicate code that the faster readers and writers replace is removed in the same step.

### Fix the warnings in the release CI

The release runs should show no warning from our code. Issue: [#880](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/880).

## Not in 0.3.4

Loading large files in the background and all new features stay in [0.4.0](Planned-Version-0.4.0).
