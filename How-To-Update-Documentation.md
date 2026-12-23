# How to update the documentation

Every change to the API has docs in three places: the **class reference XML** (the editor's help and C# comments), the **wiki** (how to use it) and the **glossary** (the words of this fork). This page says what goes where and when each one changes.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Naming](#naming)<br>
4\. [Step 1: Write the class reference](#step-1-write-the-class-reference)<br>
5\. [Step 2: Mark deprecated and experimental API](#step-2-mark-deprecated-and-experimental-api)<br>
6\. [Step 3: Check the XML](#step-3-check-the-xml)<br>
7\. [Step 4: Write the wiki pages](#step-4-write-the-wiki-pages)<br>
8\. [Step 5: Run the wiki tools](#step-5-run-the-wiki-tools)<br>
9\. [Step 6: Update the glossary](#step-6-update-the-glossary)<br>
10\. [Release notes](#release-notes)<br>
11\. [Watch out](#watch-out)<br>
12\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
13\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Changed a bound class? Run `--doctool`, then fill in the new `<description>`s in the XML.
2. Check the XML with the pre-commit hooks `doc-status` and `make-rst`; `--doctool` again must give no diff.
3. New class → a `Class-<Class>` page in the wiki. New feature → a guide page by topic.
4. Add both to `Home` and `_Sidebar`, then run `wiki-embed.py` and `wiki-toc.py`.
5. New term or feature area → an entry in `GLOSSARY.md` (and a row in its file index).
6. Commit the XML and glossary with the feature; commit and push the wiki on its own.

## Where the files go
| What | Where | Changes when |
|---|---|---|
| Class reference of core, scene, servers, editor | [`doc/classes/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/doc/classes) `<Class>.xml` | any bound method, property, signal, enum, theme item changes |
| Class reference of a module | `modules/<module>/doc_classes/`, e.g. [`modules/toml/doc_classes/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/toml/doc_classes) | same, for module classes |
| Usage, examples | the wiki: a separate git repo, `truelymostwanted-godot-engine.wiki.git` | a feature is added or its use changes |
| Terms of the fork, file index | [`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md) | a new public term or feature area |
| Wiki templates | `Template-Class-Reference.md`, `Template-Guide.md`, `Template-Planned-Version.md` in the wiki | never per feature |
| Wiki tools | [`truely/wiki-embed.py`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/wiki-embed.py), [`truely/wiki-toc.py`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/wiki-toc.py) | never per feature |

A module tells the build where its XML lives in `config.py`:
<!-- embed: modules/toml/config.py#L9-L16 -->
```python
def get_doc_classes():
    return [
        "TOML",
    ]


def get_doc_path():
    return "doc_classes"
```
<sub>[`modules/toml/config.py`, lines 9–16](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/modules/toml/config.py#L9-L16)</sub>
<!-- /embed -->

## Naming
- XML file = class name: `DataTableGrid.xml`, `TOML.xml`.
- Class page = `Class-<Class>`: `Class-DataTableGrid`.
- Guide page = the topic, not the branch: `Data-Grid`, `Path-Prefixes`.
- Images = `images/<Page>/<name>.png` in the wiki repo.

## Step 1: Write the class reference
- Build the editor, then let it write the skeleton. It adds every bound member with an empty description and keeps the text you already wrote.
```bash
<editor> --headless --doctool .
```
(`<editor>` = `bin/godot.windows.editor.x86_64.mono.exe`, `bin/godot.linuxbsd.editor.x86_64.mono` or `bin/godot.macos.editor.arm64.mono`; same on all systems)
- Fill in `brief_description` (one sentence that says what the class **is**, the same as the first sentence of its wiki page), `description`, and each member. Code examples go in `[codeblocks]` with `[gdscript]` and `[csharp]`.
<!-- embed: doc/classes/DataTableGrid.xml#L1-L5 -->
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<class name="DataTableGrid" inherits="Control" api_type="core" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="../class.xsd">
    <brief_description>
        A control that shows and edits the cells of a [DataTable].
    </brief_description>
```
<sub>[`doc/classes/DataTableGrid.xml`, lines 1–5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/doc/classes/DataTableGrid.xml#L1-L5)</sub>
<!-- /embed -->
- Link with BBCode: `[ClassName]`, `[member name]`, `[method name]`, `[signal name]`, `[theme_item name]`; inline code with `[code]`, keys with `[kbd]`.
- Write `>` as `&gt;` and `&` as `&amp;`, also inside code examples. The doctool writes them that way.
<!-- embed: doc/classes/DataTableGrid.xml#L36 -->
```xml
grid.CellEdited += (row, column, value) =&gt; GD.Print(row, " ", column, " = ", value);
```
<sub>[`doc/classes/DataTableGrid.xml`, line 36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/doc/classes/DataTableGrid.xml#L36)</sub>
<!-- /embed -->
- Theme items of a Control are documented too, under `<theme_items>`:
<!-- embed: doc/classes/DataTableGrid.xml#L359-L361 -->
```xml
<theme_item name="font_color" data_type="color" type="Color" default="Color(0.7, 0.7, 0.7, 1)">
    Text color of the cells.
</theme_item>
```
<sub>[`doc/classes/DataTableGrid.xml`, lines 359–361](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/doc/classes/DataTableGrid.xml#L359-L361)</sub>
<!-- /embed -->

## Step 2: Mark deprecated and experimental API
- Old API that a new one replaces gets `deprecated="..."` with a pointer to the new API. It stays, it is not removed. See [How-To-Change-And-Deprecate-API](How-To-Change-And-Deprecate-API).
<!-- embed: doc/classes/TranslationServer.xml#L33 -->
```xml
<method name="add_translation" deprecated="Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code.">
```
<sub>[`doc/classes/TranslationServer.xml`, line 33](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/doc/classes/TranslationServer.xml#L33)</sub>
<!-- /embed -->
- API that may still change gets `experimental=""` (on the class or on one member).
- The XML attribute is only the docs. Renames and compatibility code in C++ are on [How-To-Change-And-Deprecate-API](How-To-Change-And-Deprecate-API).

## Step 3: Check the XML
- The pre-commit hooks run on every commit that touches doc XML:
<!-- embed: .pre-commit-config.yaml#L90-L104 -->
```yaml
- id: make-rst
  name: make-rst
  language: python
  entry: python doc/tools/make_rst.py
  args: [doc/classes, modules, platform, --dry-run, --color]
  pass_filenames: false
  files: ^(doc/classes|.*/doc_classes)/.*\.xml$

- id: doc-status
  name: doc-status
  language: python
  entry: python doc/tools/doc_status.py
  args: [doc/classes, modules/*/doc_classes, platform/*/doc_classes, -c]
  pass_filenames: false
  files: ^(doc/classes|.*/doc_classes)/.*\.xml$
```
<sub>[`.pre-commit-config.yaml`, lines 90–104](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/.pre-commit-config.yaml#L90-L104)</sub>
<!-- /embed -->
- Run `--doctool` once more. `git status` must be clean. The CI step "Check for class reference updates" fails on any diff.

## Step 4: Write the wiki pages
- Clone the wiki once, next to the engine (same on all systems, run from the engine folder):
```bash
git clone https://github.com/TruelyMostWanted/truelymostwanted-godot-engine.wiki.git ../truelymostwanted-godot-engine.wiki
```
- **Class page:** copy `Template-Class-Reference.md` to `Class-<Class>.md`. The first sentence says what the class **is**. Below it, **Not to be confused with** has one line for every similar class, function or Godot name, for example `PaintEditor.get_paint_canvas()` and `CanvasItem.get_canvas()`. Order of the sections: Responsibility, Description, Constructors, Properties, Methods, Operators, Signals, Enumerations, Constants, Theme Properties, the descriptions (Property, Method, Signal), Decisions, Example (optional, one minimal case), Guides (every How-To guide page that links the class), Planned Changes.
- **Planned changes of a released class:** the sections at the top show only what is released, with the `Version` column (`Godot` or our version). Everything planned stands in ONE section `## Planned Changes`, always the last one, grouped by version (`### Version 0.4.0`, later `### Version 0.4.1`): Properties, Methods, Signals, Enumerations, Constants (tables), then their descriptions (each with the box of its feature), then the notes and decisions of each feature. A class that is new (no released version yet) gets a normal class page as always, with no Planned Changes section. When a feature is released, its rows and texts move into the sections at the top, and the box at the top gets `LAST UPDATED IN` and the issue and PR under `FEATURES`. The box at the top: `CREATED IN` (`Godot` for Godot's classes), `LAST UPDATED IN`, `STATUS`, `FEATURES`.
- **Planned version page:** copy [Template-Planned-Version](Template-Planned-Version) to `Planned-Version-<version>.md`.
- **Guide page:** copy `Template-Guide.md`. Two or more new classes or similar terms? Then it starts with `## Terms`: every term with the first sentence of its class page, an everyday comparison where it helps, how the parts belong together, and a labeled picture when there is a screen. Then what it is for, how it works, then one heading per task, each with **GDScript**, **C#** and **C++ (GDExtension)** code. No method tables: they belong on the class page.
- **C# examples use named arguments**, so the code explains itself: `cells.SetCell(coords: new Vector2I(x: 2, y: 3))`, not `cells.SetCell(new Vector2I(2, 3))`. The only exception is a call where a name is not possible or says nothing, such as `GD.Print(text)`.
- Hot paths get a `## Measurements` section at the bottom (time, memory, platforms), the same numbers as in the issue.
- Add the guide to the topic table in `Home.md` and to `_Sidebar.md`; class pages go in `_Sidebar.md` too.
- Screenshots go to `images/<Page>/`.

## Step 5: Run the wiki tools
- Code from the engine goes in through a pair of embed markers (HTML comments `embed: <path>#L10-L20` and `/embed`), not copy and paste. The script fills in the lines and a permalink. The script's header shows the exact syntax.
- The table of contents goes between a pair of HTML comment markers (`toc` and `/toc`) right before the first `##` heading. The script writes it.
Same on all systems (`python3` on Linux/macOS):
```bash
cd ../truelymostwanted-godot-engine.wiki
python ../truelymostwanted-godot-engine/truely/wiki-embed.py --commit truely-godot-engine Class-DataTableGrid.md Data-Table-Grid.md
python ../truelymostwanted-godot-engine/truely/wiki-toc.py Class-DataTableGrid.md Data-Table-Grid.md
git add -A; git commit -m "Data grid: guide and class reference (#479)"; git push origin master
```

## Step 6: Update the glossary
- New classes, servers or workflow words get an entry in `GLOSSARY.md`, in the same pull request (CONVENTIONS 1.5).
- A new feature area also gets a row in the file index: area, classes, source, tests.
<!-- embed: GLOSSARY.md#L584-L586 -->
```markdown
| Area | Classes | Source | Tests |
|---|---|---|---|
| Settings framework | `SettingsServer`, `SettingsServerManager`, `RecordSettingsServer` | `servers/settings/settings_server*.*`, `settings_server_manager.*`, `record_settings_server.*` | `tests/servers/test_settings_server.cpp`, `test_settings_float_precision.cpp` |
```
<sub>[`GLOSSARY.md`, lines 584–586](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/20138824d9518d43108af3f5bac911fc2892c9aa/GLOSSARY.md#L584-L586)</sub>
<!-- /embed -->

## Release notes
- You don't write them by hand. The release workflow builds them from the commit subjects since the last release tag: the `(#N)` at the end is looked up and sorted into topic groups by [`.github/truely/changelog-categories.tsv`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/truely/changelog-categories.tsv). See [How-To-Create-A-Release](How-To-Create-A-Release).
- So: a clear commit subject with the issue number at the end is your release note.

## Watch out
- CI fails at "Check for class reference updates" → `--doctool` was not run, or a `>` was written by hand.
- C# build fails with `CS1570` → a bare `<` or `&` in the XML text; the text becomes a C# XML comment.
- Member shows "There is currently no description" in the editor help → empty `<description>`; `doc-status` lists them.
- Code in the wiki is out of date → it was pasted; use an embed marker and re-run `wiki-embed.py`.
- Wiki page not found from the sidebar → page name and link differ; links are `[Text](Page-Name)` without `.md`.
- Don't mention private repositories anywhere: engine, wiki and test project are public.

## From GDScript, C# or GDExtension?
- GDScript: scripts use `##` doc comments; that is Godot's own feature, not part of this fork's docs.
- C#: you get the XML descriptions as IntelliSense comments through the generated glue. Nothing to write.
- GDExtension: `--doctool` with `--gdextension-docs` writes XML for extension classes; same format.

## Checklist
- [ ] `--doctool` run, all new members described, no diff left.
- [ ] `>` written as `&gt;`, deprecated API has `deprecated="..."` pointing to the new API.
- [ ] `doc-status` and `make-rst` pass.
- [ ] `Class-<Class>` page per new or changed class, guide page per feature, both with GDScript, C# and C++.
- [ ] Several new classes: the guide starts with `## Terms`. The sentence is the same in guide, class page and XML.
- [ ] C# examples use named arguments.
- [ ] `Home` and `_Sidebar` updated, images in `images/<Page>/`.
- [ ] `wiki-embed.py` and `wiki-toc.py` run without errors; wiki pushed to `master`.
- [ ] `GLOSSARY.md` entry and file-index row.

See also: [How-To-Change-And-Deprecate-API](How-To-Change-And-Deprecate-API), [How-To-Test-And-Check](How-To-Test-And-Check), [How-To-Develop-A-Feature](How-To-Develop-A-Feature)
