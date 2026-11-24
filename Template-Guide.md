> Template for a feature guide. Name the page after the topic, e.g. `Path-Prefixes` (not after the branch), and add it to the topic table in `Home` and to `_Sidebar`.
> A guide explains and builds understanding: what it is for, how it works (one short paragraph), then tasks. Each task: a heading that says what the reader wants to do, one or two sentences, then code in GDScript, C# and C++ (GDExtension); optionally the resulting file or an editor screenshot (`images/<Page>/<name>.png`). No tables of methods, properties or signals: they belong in the `Class-*` pages. Small tables that help a decision may stay. Every code block has a language tag. Remove this note.

# Feature title

What the feature is for, in two or three sentences: the problem it solves for a game.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Do the first task](#do-the-first-task)<br>
3\. [Do the next task](#do-the-next-task)<br>
4\. [Platforms](#platforms)<br>
5\. [Limitations](#limitations)
<!-- /toc -->

## How it works

One short paragraph on the idea behind it.

Full API: [ClassName](Class-ClassName).

## Do the first task

One or two sentences.

**GDScript**
```gdscript
```

**C#**
```csharp
```

**C++ (GDExtension)**
```cpp
```

## Do the next task

One or two sentences, then the code.

## Platforms

Works on all platforms. Notes for the Web (single-threaded, files only in `user://` and the PCK), Android and iOS.

## Limitations

- What the feature deliberately does not do, and known limits.

Issue: #N
