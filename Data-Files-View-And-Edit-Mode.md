# Data Files: View Mode and Edit Mode

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!906](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/906)

You have `config.json` open in the script editor and the Tables dock next to it. Who is allowed to change the file now, the text or the dock? A switch decides: **View Mode** or **Edit Mode**. Version 0.3.3, issue [#871](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/871).

<!-- toc -->
**Contents**

1\. [Which files have the switch](#which-files-have-the-switch)<br>
2\. [View Mode (default)](#view-mode-default)<br>
3\. [Edit Mode](#edit-mode)<br>
4\. [What stays the same in both modes](#what-stays-the-same-in-both-modes)<br>
5\. [Selecting a data file in the Inspector](#selecting-a-data-file-in-the-inspector)<br>
6\. [File size limit](#file-size-limit)<br>
7\. [Limits](#limits)
<!-- /toc -->

## Which files have the switch

- Data files: JSON, INI, TOML, XML, YAML, CSV and TSV.
- A file the script editor opens as text and that a data format claims.
- A file above the [size limit](#file-size-limit) gets no document: the docks name the limit and do not read it. Edit it in the script editor.

## View Mode (default)

1. Double-click `config.json` in the FileSystem dock. The file opens as text.
2. The dock shows the same content. It cannot change it.
3. Type in the script editor. The dock follows your text.

![JSON in View Mode](images/Data-Files-View-And-Edit-Mode/modes-json-view.png)

## Edit Mode

1. Press the switch next to the file. The text tab is locked and says why.
2. Change a value in the dock. The text follows every change.
3. Press the switch again to type text again.

![JSON in Edit Mode](images/Data-Files-View-And-Edit-Mode/modes-json-edit.png)

The same works for INI and YAML: the Tables and Tree docks follow the text in View Mode and edit it in Edit Mode.

![INI in View Mode](images/Data-Files-View-And-Edit-Mode/modes-ini-view.png)

![INI in Edit Mode](images/Data-Files-View-And-Edit-Mode/modes-ini-edit.png)

![YAML in View Mode](images/Data-Files-View-And-Edit-Mode/modes-yaml-view.png)

![YAML in Edit Mode](images/Data-Files-View-And-Edit-Mode/modes-yaml-edit.png)

## What stays the same in both modes

- **One document per file.** Text tab and docks share the unsaved state and one undo history.
- Ctrl+Z and Ctrl+Y undo and redo wherever the focus is.
- Ctrl+S and Save All save the file wherever the focus is.
- Closing the text tab without saving throws away the dock changes too, after the usual question. The dock then shows the file as on disk.
- A change of the file on disk ends the undo history and reloads the document.
- A new editor session starts every file in View Mode.

## Selecting a data file in the Inspector

Selecting a data file shows a read-only preview of its content in the Inspector.

![Data preview in the Inspector](images/Data-Files-View-And-Edit-Mode/inspector-data-preview.png)

## File size limit
- The docks and the Inspector preview read a data file up to **4 MiB**. A bigger file is not read; the dock names the limit and the setting.
- Project Settings, advanced: `data_files/docks/max_file_size_mb` (1 to 1024 MiB, default 4). The smaller of it and `filesystem/data_tables/document_limit_mb` (default 4) counts.
- A bigger file: edit it in the script editor, split it into smaller files, or raise the setting.
- The script editor checks the text while you type up to the editor setting `text_editor/data_files/live_parse_max_size_mb` (default 10, 0 turns it off).

## Limits

