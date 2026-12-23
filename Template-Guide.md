> Template for a guide page. Copy it to a page named after the topic (e.g. `Path-Prefixes`, not after the class or branch), replace every `{{...}}`, keep the sections in this order, remove this note.
>
> **Humanized.** A guide teaches one feature by doing. Write as you would explain it to a friend at the desk: second person, short sentences, plain words, no internal terms (heap, fast path, bucket).
> Start with a game situation ("a tower shoots only at flying enemies"), not with the API. One red thread from top to bottom: the same game and the same example data run through the whole page.
> Model pages: Node-Tags (editor and code steps), Video-Commands (code steps). API tables (properties, methods, signals) never go here: they belong on the `Class-*` pages,
> and every class the guide uses lists this page under `## Guides` of its class page.
>
> **Editor steps and code steps.** Depending on the area, a feature is used in the editor, in code, or both. `## Use it` lists the steps in the order the reader does them:
> - **In-editor step** (project settings, inspector, docks, scene tree, import): what to click and where, menu paths in bold (**Project > Project Settings > ...**), then ONE mockup of that screen. No code.
> - **In-code step** (scripts, the running game): one or two sentences, then **GDScript**, **C#** (named arguments) and **C++ (GDExtension)** (engine profile only).
> - The label under the heading (`*In the editor*` or `*In code*`) tells the reader at a glance what kind of step it is. A pure code feature has only code steps, an editor tool mostly editor steps.
>
> **Mockups.** Every editor step and `## Where you see it` show a picture; a game situation may show one too. Pictures are finished graphics in the style of Godot (theme colors, icons, font),
> one PNG per screen and state, numbered markers with a legend under the picture, never ASCII art or code blocks. Path `images/<Page>/<name>.png`; alt text starts with "Sketch of ..." while planned.
> In phase 2 a real screenshot replaces the sketch (`<!-- phase 2: screenshot ... -->`).
>
> Version box: 🟡 Planned (written in phase 1, before the code) -> 🔵 Frozen (by APPROVE FEATURE) -> 🟢 Released in FINISH; it stays. While planned, code is typed by hand from the class pages; embeds and measurements wait as `<!-- phase 2: ... -->` comments.
> Order: When to use it > Where you see it > Data model and files > Use it > Example > Further > Measurements (only if measured).
> Code from the repository only via `<!-- embed: path#Lx-Ly -->` markers. Every code block has a language tag. Facts from the code of the base branch, never invented API.
> Add the page to its topic in `Home`, the `Topic-*` page and `_Sidebar`. Contents: wiki/toc.py (push.sh runs it). No private paths or repository names. English.

# {{Feature Title}}

> [!IMPORTANT]
> **VERSION:** [{{0.4.0}}](Planned-Version-{{0.4.0}})<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#{{N}}]({{repo}}/issues/{{N}})

{{The game situation in one or two sentences, e.g. "Your tower should only shoot at flying enemies." Then what the feature is and what this page builds with it.}} Every name is explained in [[Class-{{MainClass}}]] and [[Class-{{OtherClass}}]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. {{Set it up in the editor}}](#1-set-it-up-in-the-editor)<br>
&emsp;4.2\. [2. {{Use it in a script}}](#2-use-it-in-a-script)<br>
&emsp;4.3\. [3. {{Check it in the editor}}](#3-check-it-in-the-editor)<br>
&emsp;4.4\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.5\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| {{A goal in the reader's words, e.g. "Mark enemies that fly"}} | {{the inspector field}}, step 1 |
| {{A goal next to it, e.g. "Shoot only at flying enemies"}} | `{{method()}}`, step 2 |
| {{A goal this feature does not cover}} | [[{{Other-Guide}}]] |

## Where you see it

{{One line that says where the feature lives and what to look at.}}

![Sketch of {{the screen and its states, e.g. the inspector with and without values}}](images/{{Page}}/{{name}}.png)

1. {{Marker 1: what it is.}}
2. {{Marker 2: what it is.}}

<!-- phase 2: screenshot images/{{Page}}/{{name}}.png -->

## Data model and files

{{The resource or file on disk, in plain words, with a short real example of the same game data as the steps below.}}

```text
{{column_a,column_b}}
{{value,value}}
```

## Use it

### 1. {{Set it up in the editor}}

*In the editor*

{{What to click, in the order the reader does it: "Open **Project > Project Settings > ...** and write `enemy` and `flying` into the first two fields."}}

![Sketch of {{the screen after this step}}](images/{{Page}}/{{name}}.png)

{{One sentence on what the reader sees now, or a small table of the example data.}}

### 2. {{Use it in a script}}

*In code*

{{One or two sentences: what the code does in the game.}}

**GDScript**
```gdscript
```

**C#**
```csharp
```

**C++ (GDExtension)**
```cpp
```

### 3. {{Check it in the editor}}

*In the editor*

{{Where the reader sees the result while working, with a mockup as in step 1.}}

### When something goes wrong

| What you see | Why |
|---|---|
| "{{The error text}}" | {{Cause and what to do, in plain words.}} |

### C++ (GDExtension)

{{Notes for godot-cpp: which names it knows only after regenerating `extension_api.json` with this engine.}}

## Example

{{The whole game situation of this page as one small example, in GDScript and in C#.}}

<!-- phase 2: link to the folder {{folder}} in the test project -->

## Further

- {{Platforms: Windows, Linux, macOS, Android, iOS and the web (single-threaded, files only in `user://` and the PCK).}}
- {{Limits: what the feature deliberately does not do.}}
- Related: [[{{Other-Guide}}]]
- Issue: [#{{N}}]({{repo}}/issues/{{N}})

## Measurements

<!-- Only if measured: machine, build type, data set. -->

| Case | Expected | Measured |
|---|---|---|
| {{case}} | {{value}} | {{value}} |
