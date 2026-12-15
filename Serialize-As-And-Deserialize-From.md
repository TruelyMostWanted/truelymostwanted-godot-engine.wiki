# Serialize As and Deserialize From

You built a list of items in the Inspector and want it as a file for your team, or as a table in a database. Right-click it. Version 0.3.3, issue [#868](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/868).

<!-- toc -->

<!-- toc -->
**Contents**

1\. [Where the entries are](#where-the-entries-are)<br>
2\. [Serialize As](#serialize-as)<br>
&emsp;2.1\. [Settings...](#settings)<br>
&emsp;2.2\. [Resources and nodes](#resources-and-nodes)<br>
3\. [Deserialize From...](#deserialize-from)<br>
4\. [Save In SQLite Database](#save-in-sqlite-database)<br>
5\. [Limits](#limits)
<!-- /toc -->

## Where the entries are

| Target | Where | Entries |
|---|---|---|
| Array, dictionary | right-click the property in the Inspector | Serialize As, Deserialize From..., Save In SQLite Database |
| Resource | resource menu of the Inspector dock | same |
| Node, node tree | right-click the node in the Scene dock | same |

Formats are always listed in the same order: JSON, YAML, TOML, XML, INI, CSV, Binary Layout. Only formats that are registered show up.

![Menu of a typed array](images/Serialize-As-And-Deserialize-From/array-menu.png)

![Menu with Save In SQLite Database](images/Serialize-As-And-Deserialize-From/array-menu-sqlite.png)

## Serialize As

1. Right-click the property, choose **Serialize As** and a format.
2. Enter the path. The dialog lists every file it will write (a flat format with inner tables writes several).
3. Tick **Data**, **DataLayout** or both. Ticking one exports only that part.
4. Press **Save**. The file is selected in the FileSystem dock.

![Serialize As dialog](images/Serialize-As-And-Deserialize-From/serialize-dialog.png)

Fields:

- **Path**: where to write. `res://` is allowed in the editor.
- **Name**: for JSON, YAML, TOML, XML, INI. XML also asks for the entry name. CSV and Binary Layout have no name.
- **Data / DataLayout**: what goes into the file.
- **Binary Layout** has a picker for its `BinaryLayout`.

![Binary Layout](images/Serialize-As-And-Deserialize-From/serialize-dialog-binary.png)

![Files a flat format will write](images/Serialize-As-And-Deserialize-From/nested-files-dialog.png)

### Settings...

Opens the options of the format for this export. **Use Project Defaults** is ticked at first: the fields are greyed out and show the project values. Untick it to edit. **Reset to Project Settings** restores them. Project Settings never change. The selection of variables is a menu with checkable items in the same popup.

![Settings popup](images/Serialize-As-And-Deserialize-From/serialize-settings-popup.png)

### Resources and nodes

A resource has the same entries in the resource menu.

![Resource menu](images/Serialize-As-And-Deserialize-From/resource-menu.png)

A node adds a node and variable picker on top.

![Node menu](images/Serialize-As-And-Deserialize-From/node-menu.png)

![Node Serialize dialog](images/Serialize-As-And-Deserialize-From/node-serialize-dialog.png)

![Node Serialize dialog with variables](images/Serialize-As-And-Deserialize-From/node-serialize-dialog-2.png)

![After saving](images/Serialize-As-And-Deserialize-From/node-serialize-after-save.png)

## Deserialize From...

1. Choose **Deserialize From...** and pick a file.
2. The preview shows what arrives and what does not fit. A value that does not fit blocks the button.
3. If the file holds several lists, choose one in **List**.
4. Choose replace (default) or **Append**. For a dictionary, Append keeps existing keys and the file wins on the same key.
5. Confirm. It is one undo step.

![File picker](images/Serialize-As-And-Deserialize-From/deserialize-file-picker.png)

![Preview](images/Serialize-As-And-Deserialize-From/deserialize-preview.png)

![List picker](images/Serialize-As-And-Deserialize-From/deserialize-preview-picker.png)

![Preview for nodes](images/Serialize-As-And-Deserialize-From/node-deserialize-preview.png)

## Save In SQLite Database

- **Create New Table**: pick or create a database, enter the table name, pick the key column, adjust columns, create and insert.
- **Insert Into Table**: lists all tables. Tables without a column for every variable are greyed with the missing columns. A row with an existing key is skipped and reported, or replaced (a choice in the dialog). All rows go in one transaction.

![Create New Table](images/Serialize-As-And-Deserialize-From/array-create-table.png)

![Insert Into Table](images/Serialize-As-And-Deserialize-From/insert-into-table.png)

## Limits

- The 0.3.2 menu entries come first until [#879](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/879).
- YAML modes need the 0.3.3 docks ([#873](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/873), [#875](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/875)).
- The Project Settings page and Write Default Values are not built yet.
- Node preview shows a `Vector2` as `{"x": ..}`, not split into `position.x`.
- The Create New Table dialog here is not the same class as the dock's New Table dialog.
- Databases in `res://` are read-only at run time: they are refused outside the editor.
