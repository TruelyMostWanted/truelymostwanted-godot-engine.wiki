> Template for a guide page. Copy it to a page named after the topic (e.g. `Path-Prefixes`, not after the class or branch), replace every `{{...}}`, keep the sections in this order, remove this note.
>
> A guide teaches one feature by doing: short, human, second person. One red thread from top to bottom: the same example data (one game situation) runs through the whole page.
> Model: Video-Commands. API tables (properties, methods, signals) never go here: they belong on the `Class-*` pages. Every class the guide uses lists this page under `## Guides` of its class page.
> Version box: 🟡 Planned (written in chapter 1, before the code) -> 🔵 Frozen -> 🟢 Released in FINALIZE; it stays. While planned, code is typed by hand from the class pages,
> and screenshots, embeds and measurements wait as `<!-- chapter 3: ... -->` comments.
> Order: When to use it > Where you see it > Data model and files > Use it > Example > Further > Measurements (only if measured).
> Use it: numbered steps as `### 1. <what the reader wants to do>`, each with one or two sentences, then **GDScript**, **C#** (named arguments), **C++ (GDExtension)**; engine profile only for C++.
> Optional at the end of Use it: `### When something goes wrong` (table What you see | Why) and `### C++ (GDExtension)` (notes for godot-cpp).
> Code from the repository only via `<!-- embed: path#Lx-Ly -->` markers. Every code block has a language tag. Facts from the code of the base branch, never invented API.
> Add the page to its topic in `Home`, the `Topic-*` page and `_Sidebar`. Contents: wiki/toc.py (push.sh runs it). No private paths or repository names. English.

# {{Feature Title}}

> [!IMPORTANT]
> **VERSION:** [{{0.4.0}}](Planned-Version-{{0.4.0}})<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#{{N}}]({{repo}}/issues/{{N}})

{{What it is in one or two sentences, and the game situation this page builds.}} Every name is explained in [[Class-{{MainClass}}]] and [[Class-{{OtherClass}}]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. {{First task}}](#1-first-task)<br>
&emsp;4.2\. [2. {{Next task}}](#2-next-task)<br>
&emsp;4.3\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.4\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| {{A goal in the reader's words}} | `{{method()}}`, step 1 |
| {{A goal next to it}} | `{{other_method()}}`, step 2 |
| {{A goal this feature does not cover}} | [[{{Other-Guide}}]] |

## Where you see it

{{One line that says what to look at.}}

![{{What the picture shows}}](images/{{Page}}/{{name}}.png)

<!-- chapter 3: screenshot images/{{Page}}/{{name}}.png -->

## Data model and files

{{The resource or file on disk, with a short real example of the same data as the steps below.}}

```text
{{column_a,column_b}}
{{value,value}}
```

## Use it

### 1. {{First task}}

{{One or two sentences.}}

**GDScript**
```gdscript
```

**C#**
```csharp
```

**C++ (GDExtension)**
```cpp
```

### 2. {{Next task}}

{{One or two sentences, then the code as in step 1.}}

### When something goes wrong

| What you see | Why |
|---|---|
| "{{The error text}}" | {{Cause and what to do.}} |

### C++ (GDExtension)

{{Notes for godot-cpp: which names it knows only after regenerating `extension_api.json` with this engine.}}

## Example

{{One practical example with the same data as above, in GDScript and in C#.}}

<!-- chapter 3: link to the folder {{folder}} in the test project -->

## Further

- {{Platforms: Windows, Linux, macOS, Android, iOS and the web (single-threaded, files only in `user://` and the PCK).}}
- {{Limits: what the feature deliberately does not do.}}
- Related: [[{{Other-Guide}}]]
- Issue: [#{{N}}]({{repo}}/issues/{{N}})

## Measurements

<!-- Only if measured: machine, build type, data set, Expected | Measured. -->

| Case | Expected | Measured |
|---|---|---|
| {{case}} | {{value}} | {{value}} |
