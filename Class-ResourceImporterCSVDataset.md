# ResourceImporterCSVDataset

> [!IMPORTANT]
> **CREATED IN:** [0.2.1](Whats-New-0.2.1)<br>
> **LAST UPDATED IN:** [0.2.1](Whats-New-0.2.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#389](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/389) [!418](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/418) [!417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/417)

**Inherits:** [ResourceImporter](https://docs.godotengine.org/en/stable/classes/class_resourceimporter.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Keeps comma-separated values files as [CSV](Class-CSV) data resources.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Example](#example)<br>
3\. [Guides](#guides)
<!-- /toc -->

## Description

The default importer of `.csv` files whose header row is not a translation header. It writes no file: the source file is kept (also in exported projects, like **Keep File (exported as is)**) and `load()` returns it as a [CSV](Class-CSV) resource. Unlike Keep File, the file has the type [CSV](Class-CSV) in the FileSystem dock, so it can be selected, inspected and edited in the [Data Tables dock](Data-Docks).

Files whose first row has a column with a known language code (see [`TranslationServer.get_all_languages()`](Class-TranslationServer#get_all_languages)) default to [ResourceImporterCSVTranslation](https://docs.godotengine.org/en/stable/classes/class_resourceimportercsvtranslation.html) instead. The importer of a file can be changed in the Import dock.


The importer has no import options.

## Example

**GDScript**
```gdscript
# units.csv has the header name,class,hp,ranged: no language code, so it is a data file.
var units: CSV = load("res://data/units.csv")
print(units.get_row_count())
```

**C#**
```csharp
// units.csv has the header name,class,hp,ranged: no language code, so it is a data file.
var units = GD.Load<Csv>("res://data/units.csv");
GD.Print(units.GetRowCount());
```

## Guides

- [Guide: CSV](CSV)
