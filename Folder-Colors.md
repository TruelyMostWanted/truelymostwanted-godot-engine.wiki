# Folder Colors

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#272](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/272) [!298](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/298)

Mark folders in the FileSystem dock with any color, not only the nine named ones. The color is stored in the project and shown in the dock for you and your team.

The FileSystem dock context menu **Set Folder Color...** offers nine named colors, up to eight recent custom colors of the project, and **Custom...**.

<!-- toc -->
**Contents**

1\. [Quick start (editor)](#quick-start-editor)<br>
2\. [Storage](#storage)<br>
3\. [Further](#further)
<!-- /toc -->

## Quick start (editor)
1. Select one or more folders in the FileSystem dock, right click, **Set Folder Color...** > **Custom...**.
2. Pick a color (no alpha) and press **OK**. The color is stored as `#rrggbb` for all selected folders.
3. The color now appears in the submenu below the named colors (most recent first, at most 8) and applies with one click.
4. **Default (Reset)** removes the color.

Light and dark editor themes both work; the icon tint is scaled for light themes like the named colors.

![FileSystem dock with folders in named and custom colors](images/Folder-Colors/folder-colors-dock.png)

![The Set Folder Color submenu with the named colors, recent custom colors and Custom...](images/Folder-Colors/folder-colors-menu.png)

## Storage
The project setting `file_customization/folder_colors` maps a folder path to a color name (`red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`, `gray`) or an HTML color such as `#3a7bd5`. Old projects keep working. Upstream Godot shows no custom color for a hex value.

```ini
[file_customization]

folder_colors={
"res://art/": "blue",
"res://levels/": "#3a7bd5"
}
```

Renaming or moving a folder keeps its color. Editor only, no effect on exports.

## Further

Editor feature on Windows, Linux, macOS and the editor in the Web. It has no effect on exports or games.

Issue: #272
