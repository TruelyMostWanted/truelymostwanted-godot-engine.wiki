# Data Files: View Mode and Edit Mode

You have `config.json` open in the script editor and the Tables dock next to it. Who is allowed to change the file now, the text or the dock? A switch decides: **View Mode** or **Edit Mode**. Version 0.3.3, issue [#871](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/871).

<!-- toc -->

<!-- toc -->
**Contents**

1\. [Which files have the switch](#which-files-have-the-switch)<br>
2\. [View Mode (default)](#view-mode-default)<br>
3\. [Edit Mode](#edit-mode)<br>
4\. [What stays the same in both modes](#what-stays-the-same-in-both-modes)<br>
5\. [Selecting a data file in the Inspector](#selecting-a-data-file-in-the-inspector)<br>
6\. [Limits](#limits)
<!-- /toc -->

## Which files have the switch

- TextFiles that are data files: JSON, INI, TOML, XML, CSV and the like.
- A file the script editor opens as text and that a data format claims.
- Large files do not get a document. There the dock is the editor (issue [#873](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/873)); the switch is disabled with a note.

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

The same works for INI. YAML shows as text with its record view.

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

## Limits

- YAML: the text and the preview work, the Tables and Tree docks for YAML modes come with [#873](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/873) and [#875](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/875).
- The 0.3.2 docks are still there until [#879](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/879). They do not enforce View Mode; the new docks do.
- The TOML Inspector preview shows twice (a TOML module plugin also registers one).
- The Project Settings page for data files is not built yet.
