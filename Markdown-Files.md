# Markdown Files

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#617](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/617)

Read and write `.md` files as resources, with an outline of the headings, live checks and a BBCode view.

**Red thread:** load the `.md` with `load()`, read `get_sections()`, edit the outline with the section methods, `validate()` it, and show it with `to_bbcode()`.

<!-- toc -->
**Contents**

1\. [The class tree](#the-class-tree)<br>
2\. [Text is the source](#text-is-the-source)<br>
3\. [Sections](#sections)<br>
4\. [Checks](#checks)<br>
5\. [How-to: show Markdown in a RichTextLabel](#how-to-show-markdown-in-a-richtextlabel)<br>
6\. [How-to: edit with live checks](#how-to-edit-with-live-checks)<br>
7\. [Data Tree dock](#data-tree-dock)<br>
8\. [Inspector](#inspector)<br>
9\. [Exports](#exports)<br>
10\. [Platforms](#platforms)<br>
11\. [Measurements](#measurements)
<!-- /toc -->

## The class tree

- `Resource`
  - [TextFile](Class-TextFile): plain text.
    - [Markdown](Class-Markdown): a `.md` file with its outline of headings.
- [MarkdownSection](Class-MarkdownSection) (`RefCounted`): one heading, a snapshot.
- [MarkdownEdit](Class-MarkdownEdit) (`CodeEdit`): a text editor with live checks.

Source: `modules/markdown/markdown.h`, `modules/markdown/markdown_edit.h`.

## Text is the source

- The text stays the source of truth. The outline is built from it and built again after a change.
- Lines count from 1. Section indexes count from 0. A parent of `-1` is the top level.
- Headings in fenced code blocks and in the front matter are not sections. Only `#` to `######` headings are.
- The loader and saver are shared with [Text-Files](Text-Files) (`TextFile`, `TextDataFile`, see Class-TextDataFile).
- `ResourceSaver.save()` to another extension than `.md` returns `ERR_FILE_UNRECOGNIZED`.

**GDScript**
```gdscript
var guide := load("res://markdown/resources/guide.md") as Markdown
for section in guide.get_sections():
	print(section.level, " ", section.title)
```
<sub>[`minimal-test-projects/markdown-files/scripts/gd/Example.gd`, lines 9-11](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/gd/Example.gd#L9-L11)</sub>

**C#**
```csharp
var guide = GD.Load<Markdown>("res://markdown/resources/guide.md");
foreach (MarkdownSection section in guide.GetSections())
    GD.Print(section.Level, " ", section.Title);
```
<sub>[`minimal-test-projects/markdown-files/scripts/cs/Example.cs`, lines 11-13](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/cs/Example.cs#L11-L13)</sub>

**C++ (GDExtension)**
```cpp
Ref<Markdown> guide = ResourceLoader::get_singleton()->load("res://docs/guide.md");
for (int i = 0; i < guide->get_section_count(); i++) {
	Ref<MarkdownSection> section = guide->get_sections()[i];
	UtilityFunctions::print(section->get_level(), " ", section->get_title());
}
```

## Sections

- The edit methods change only the lines of the heading and of the section they move. The rest of the file stays as it is, byte for byte.
- `move_section()` moves a section with its text and its subsections. Headings change level by the same amount, clamped to 1 to 6.
- Each edit emits `changed`. A `MarkdownSection` is a snapshot: after an edit, get the sections again.

**GDScript**
```gdscript
guide.rename_section(1, "Setup")
guide.add_section("Notes", 0)
guide.move_section(2, 0, 1)
```
<sub>[`minimal-test-projects/markdown-files/scripts/gd/Example.gd`, lines 14-16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/gd/Example.gd#L14-L16)</sub>

**C#**
```csharp
guide.RenameSection(1, "Setup");
guide.AddSection("Notes", 0);
guide.MoveSection(2, 0, 1);
```
<sub>[`minimal-test-projects/markdown-files/scripts/cs/Example.cs`, lines 16-18](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/cs/Example.cs#L16-L18)</sub>

**C++ (GDExtension)**
```cpp
guide->rename_section(1, "Setup");
guide->add_section("Notes", 0);
guide->move_section(2, 0, 1);
```

## Checks

- `validate()` checks the file in one pass and returns the issues in line order.
- `validate(options, disabled_kinds)` leaves out the kinds in `disabled_kinds` (an `Array` of `int`).
- Each issue has a kind (`DataTableValidation.IssueKind`) and a line.
- Kinds: heading level skipped, heading duplicate, code fence unclosed, table column count, link broken, image broken, trailing spaces.
- Links are checked relative to the folder of the file. `http`, `https` and `mailto` links are never checked.

**GDScript**
```gdscript
var issues := guide.validate()
for i in issues.get_issue_count():
	print(issues.get_issue_kind(i), " at line ", issues.get_issue_line(i), ": ", issues.get_issue_message(i))
```
<sub>[`minimal-test-projects/markdown-files/scripts/gd/Example.gd`, lines 19-21](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/gd/Example.gd#L19-L21)</sub>

**C#**
```csharp
DataTableValidation issues = guide.Validate();
for (int i = 0; i < issues.GetIssueCount(); i++)
    GD.Print(issues.GetIssueKind(i), " at line ", issues.GetIssueLine(i), ": ", issues.GetIssueMessage(i));
```
<sub>[`minimal-test-projects/markdown-files/scripts/cs/Example.cs`, lines 21-23](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/cs/Example.cs#L21-L23)</sub>

**C++ (GDExtension)**
```cpp
Ref<DataTableValidation> issues = guide->validate();
for (int i = 0; i < issues->get_issue_count(); i++) {
	UtilityFunctions::print(issues->get_issue_kind(i), " at line ", issues->get_issue_line(i), ": ", issues->get_issue_message(i));
}
```

## How-to: show Markdown in a RichTextLabel

- `to_bbcode()` returns the text as BBCode. Headings, emphasis, code, links, lists, tables and rules are converted.
- The front matter is dropped. Square brackets are written as `[lb]` and `[rb]`.
- Code spans and blocks get `[otf=liga=0,calt=0,dlig=0]`, so copied `--` stays two hyphens.
- A link works only when the label handles `meta_clicked`.

**GDScript**
```gdscript
var label := RichTextLabel.new()
label.bbcode_enabled = true
label.text = guide.to_bbcode()
add_child(label)
```
<sub>[`minimal-test-projects/markdown-files/scripts/gd/Example.gd`, lines 24-27](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/gd/Example.gd#L24-L27)</sub>

**C#**
```csharp
var label = new RichTextLabel();
label.BbcodeEnabled = true;
label.Text = guide.ToBbcode();
AddChild(label);
```
<sub>[`minimal-test-projects/markdown-files/scripts/cs/Example.cs`, lines 26-29](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/cs/Example.cs#L26-L29)</sub>

**C++ (GDExtension)**
```cpp
RichTextLabel *label = memnew(RichTextLabel);
label->set_use_bbcode(true);
label->set_text(guide->to_bbcode());
add_child(label);
```

## How-to: edit with live checks

- `MarkdownEdit` is a `CodeEdit` with a Markdown highlighter. The gutter marks the lines with issues; the tooltip shows the messages.
- The `markdown` property is two-way. The typed text is checked `check_delay` seconds after the last change.
- `check_now()` writes the text into the `Markdown` and checks it at once.

![Script editor](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Markdown/r2_script_editor.png)

- Auto-continuing lists and toggle actions are not part of the control.

**GDScript**
```gdscript
var edit := MarkdownEdit.new()
edit.markdown = Markdown.new()
edit.outline_changed.connect(func() -> void: print(edit.get_sections().size(), " sections"))
add_child(edit)
edit.text = "# Title\n\n### Skipped\n"
edit.check_now()
print(edit.get_validation().get_issue_count(), " issues")
```
<sub>[`minimal-test-projects/markdown-files/scripts/gd/Example.gd`, lines 30-36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/gd/Example.gd#L30-L36)</sub>

**C#**
```csharp
var edit = new MarkdownEdit();
edit.Markdown = new Markdown();
edit.OutlineChanged += () => GD.Print(edit.GetSections().Count, " sections");
AddChild(edit);
edit.Text = "# Title\n\n### Skipped\n";
edit.CheckNow();
GD.Print(edit.GetValidation().GetIssueCount(), " issues");
```
<sub>[`minimal-test-projects/markdown-files/scripts/cs/Example.cs`, lines 32-38](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/markdown-files/scripts/cs/Example.cs#L32-L38)</sub>

**C++ (GDExtension)**
```cpp
MarkdownEdit *edit = memnew(MarkdownEdit);
edit->set_markdown(ResourceLoader::get_singleton()->load("res://notes.md"));
add_child(edit);
```

## Data Tree dock

- Select a `.md` file in the FileSystem dock: the Data Tree dock shows one node per section.
- Rename, move, add and remove a section in the tree. The text of the file changes the same way as with the methods.
- A section with issues shows a warning icon and "(n issues)"; the tooltip shows the first message, the status line the total.

![Data Tree](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Markdown/r2_data_tree.png)

## Inspector

- A `.md` resource in the Inspector shows a summary and a rendered preview. The `text` property is hidden; above 200 000 characters only the counts are shown.

![Inspector](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Markdown/r2_inspector.png)

## Exports

- With the export filter "Export all resources", every `.md` file in the project is a Markdown resource and gets exported. This includes the `README.md` files of addons.
- Exclude them in the export preset with the exclude filter, for example `addons/*/README.md`.
- The other export filters are unchanged.

## Platforms

- All platforms, including the web export. Files are read from `user://` and the PCK.
- Link checks use `FileAccess.file_exists()`, `DirAccess.dir_exists_absolute()` and `ResourceLoader.exists()` (imported files such as images in exports). No network is used.
- In an export, a link to an imported file (for example an image) is found through `ResourceLoader.exists()`.
- File names are case-sensitive on Linux, macOS and the web export, but not on Windows.

## Measurements

Machine: AMD Ryzen 9 9900X (12 cores), Windows 11; build: `target=editor` (optimized, MSVC), unit test `[Markdown] Measurements of a 1 MB file` (1 059 780 bytes, 54 001 lines, 9000 sections).

| Case | Expected | Measured |
|---|---|---|
| Parse sections of a 1 MB file | < 50 ms | 1.5 ms |
| Validate a 1 MB file | < 100 ms | 21.9 ms |
| `to_bbcode()` of a 1 MB file | < 150 ms | 102.3 ms |
| `move_section()` on 9000 sections | < 20 ms | 1.1 ms |
