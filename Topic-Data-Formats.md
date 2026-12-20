# Data Formats

![Data Formats: Keep the data of your game in files, tables and databases](images/Home/header-data-formats.png)

Keep the data of your game in files, tables and databases. Choose a guide below.

<!-- toc -->
**Contents**

1\. [Data formats](#data-formats)<br>
2\. [From data to objects](#from-data-to-objects)<br>
3\. [Data tables and SQLite](#data-tables-and-sqlite)<br>
4\. [Data in the editor](#data-in-the-editor)<br>
5\. [Arrays and C#](#arrays-and-c)<br>
6\. [Coming in 0.4.0](#coming-in-040)<br>
<!-- /toc -->

## Data formats

<table>
<tr>
<td colspan="2"><b><a href="Text-Serialization">Text serialization: JSON, INI, CSV, XML, TOML and YAML</a></b><br>One way to write your data to a text file and read it back, the same for every format.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Migrate-From-0.3.2-To-0.3.3">Migrate from 0.3.2 to 0.3.3</a></b><br>You updated a project from 0.3.2 and a script no longer finds a class or a function.</td>
</tr>
<tr>
<td colspan="2"><b><a href="JSON">JSON</a></b><br>The JSON module reads and writes a list of records as JSON text, without a type marker.</td>
</tr>
<tr>
<td colspan="2"><b><a href="INI">INI</a></b><br>The INI module (<code>modules/ini</code>) reads and writes INI files without a type marker.</td>
</tr>
<tr>
<td colspan="2"><b><a href="CSV">CSV</a></b><br>The CSV module reads and writes a table: one line is one record. Everything in the file is text; the type comes from the call, never from the file.</td>
</tr>
<tr>
<td colspan="2"><b><a href="XML">XML</a></b><br>The XML module (<code>modules/xml</code>) reads and writes records as XML elements without a type marker.</td>
</tr>
<tr>
<td colspan="2"><b><a href="TOML">TOML</a></b><br>The TOML module (<code>modules/toml</code>) reads and writes records as TOML 1.0 text, without a type marker.</td>
</tr>
<tr>
<td colspan="2"><b><a href="YAML">YAML</a></b><br>The YAML module reads and writes a list of records as YAML text, without a type marker.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Binary-Layout">Binary Layout</a></b><br>The binary layout module reads and writes fixed-size records. The file holds only the values: no header, no names, no types, no type marker.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Keep-Comments-YAML">Keep Comments When Editing YAML</a></b><br>How the comments of a YAML file survive when a value changes.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Markdown-Files">Markdown Files</a></b><br>Read and write <code>.md</code> files as resources, with an outline of the headings, live checks and a BBCode view.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Files-Formats-And-Loading">Files, formats and loading</a></b><br>Where the code for reading and writing a data file lives, and which call to use.</td>
</tr>
</table>

## From data to objects

<table>
<tr>
<td colspan="2"><b><a href="Data-Mapper">Data Mapper</a></b><br>Data mapper: the rules that turn objects into plain values and back, the same for every format.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Data-Layout">Data Layout</a></b><br>A <code>DataLayout</code> holds the names and types of one record: no defaults, no rules.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Node-Records">Node Records</a></b><br>A node record is one <code>Dictionary</code> per node. It holds the path of the node, its class, its script and the variables I choose.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Property-Filter">Property Filter</a></b><br>Choose which variables of a class become columns of a table or keys of a file.</td>
</tr>
<tr>
<td width="38%"><a href="Serialize-As-And-Deserialize-From"><img src="images/Serialize-As-And-Deserialize-From/array-menu.png" alt="Serialize As and Deserialize From" width="100%"></a></td>
<td><b><a href="Serialize-As-And-Deserialize-From">Serialize As and Deserialize From</a></b><br>You built a list of items in the Inspector and want it as a file for your team, or as a table in a database.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Load-Rows-Into-Your-Own-Classes">Load rows into your own classes</a></b><br>Load the rows of a table file (CSV, TSV, JSON, INI, XML, YAML, TOML, <code>.gdtable</code>, SQLite) straight into objects of a class you write yourself, in GDScript, C# or C++.</td>
</tr>
</table>

## Data tables and SQLite

<table>
<tr>
<td width="38%"><a href="Data-Tables"><img src="images/Data-Tables/row-header-keys.png" alt="Data tables" width="100%"></a></td>
<td><b><a href="Data-Tables">Data tables</a></b><br>Keep rows of game data in one typed table: the units of a strategy game, the items of a shop, the rows of a CSV file or the records of a JSON array.</td>
</tr>
<tr>
<td width="38%"><a href="Binary-Table-Format"><img src="images/Binary-Table-Format/gdtable-in-data-table-dock.png" alt="Binary table format" width="100%"></a></td>
<td><b><a href="Binary-Table-Format">Binary table format</a></b><br>A <code>DataTable</code> can be saved as a binary file with the extension <code>.gdtable</code>.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Large-Data-Tables">Large data tables</a></b><br>Open a table file that is too large for memory, one page at a time: DataTableView.</td>
</tr>
<tr>
<td width="38%"><a href="Data-Table-Grid"><img src="images/Data-Table-Grid/sorted-grid.png" alt="Data grid" width="100%"></a></td>
<td><b><a href="Data-Table-Grid">Data grid</a></b><br>Data table grid: show a data table as a fast table control with sorting, selection, cell editing and own editors.</td>
</tr>
<tr>
<td width="38%"><a href="Data-Formats-Tree-Model"><img src="images/Data-Formats-Tree-Model/data-tree-nested-json.png" alt="Data formats: tree model" width="100%"></a></td>
<td><b><a href="Data-Formats-Tree-Model">Data formats: tree model</a></b><br>Every data format of the engine (JSON, YAML, TOML, INI, XML and CSV in path form) is shown and edited in the editor as the same tree: the same node kinds, the same paths and the same edit operations.</td>
</tr>
<tr>
<td width="38%"><a href="SQLite"><img src="images/SQLite/sqlite-inspector.png" alt="SQLite" width="100%"></a></td>
<td><b><a href="SQLite">SQLite</a></b><br>SQLite databases in <code>user://</code>, <code>res://</code> and PCKs: typed tables (<code>Array[Item]</code> to a table and back), queries, prepared statements, transactions, schema API, table overview in the Inspector, editing in the Data Tables dock.</td>
</tr>
</table>

## Data in the editor

<table>
<tr>
<td width="38%"><a href="Data-Files-View-And-Edit-Mode"><img src="images/Data-Files-View-And-Edit-Mode/modes-json-view.png" alt="Data files: View Mode and Edit Mode" width="100%"></a></td>
<td><b><a href="Data-Files-View-And-Edit-Mode">Data files: View Mode and Edit Mode</a></b><br>You have <code>config.json</code> open in the script editor and the Tables dock next to it.</td>
</tr>
<tr>
<td width="38%"><a href="SQLite-Database-Dock"><img src="images/SQLite-Database-Dock/sqlite-dock-user.png" alt="SQLite Database dock" width="100%"></a></td>
<td><b><a href="SQLite-Database-Dock">SQLite Database dock</a></b><br>You have a <code>game.db</code> with items and players and want to look into it, fix a row, or run a query, without leaving the editor.</td>
</tr>
<tr>
<td width="38%"><a href="Data-File-Inspector"><img src="images/Data-File-Inspector/filesystem-data.png" alt="Data File Inspector" width="100%"></a></td>
<td><b><a href="Data-File-Inspector">Data File Inspector</a></b><br>Click a data file (<code>.csv</code>, <code>.tsv</code>, <code>.json</code>, <code>.yaml</code>, <code>.yml</code>, <code>.toml</code>, <code>.ini</code>, <code>.cfg</code>, <code>.xml</code>) in the FileSystem dock and the Inspector shows a read-only summary: the format and the row count, such as <code>JSON: 2 rows</code>.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Data-Docks">Data docks</a></b><br>You keep your units in <code>units.csv</code> and your levels in <code>levels.json</code>. Two docks show these files as tables and as trees, and edit them.</td>
</tr>
</table>

## Arrays and C#

<table>
<tr>
<td colspan="2"><b><a href="Array-Capacity">Array capacity</a></b><br>Reserve the memory of an <code>Array</code> or a packed array before you fill it, so that appends do not reallocate again and again.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Packed-Array-Views">Packed Array Views</a></b><br>Read a packed array from C# without copying it. <code>Variant.AsPackedArray&lt;T&gt;()</code> and 14 engine getters such as <code>Image.GetDataPacked()</code> return a <code>Godot.Collections.PackedArray&lt;T&gt;</code>, and its <code>AsReadOnlySpan()</code> reads the buffer the engine holds.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Children-of-a-Type">Children of a Type</a></b><br>Find all nodes of a type below a node: all enemies of a level, all buttons of a menu, everything that can take damage.</td>
</tr>
</table>

## Coming in 0.4.0

- [Store data field after field and add Apache Parquet](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)
- [Add queue and heap methods to Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)
- [Add TimeSpan Datatype and TimeSpanPicker Control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)
- [Add DateTime Datatype and DateTimePicker Control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)

[Home](Home) · Previous topic: [Loading and Saving](Topic-Loading-And-Saving) · Next topic: [Audio and Speech](Topic-Audio-And-Speech)
