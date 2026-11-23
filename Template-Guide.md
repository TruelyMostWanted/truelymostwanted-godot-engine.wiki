> Template for a feature guide. Copy it to a page named like the feature branch, e.g. `03-feature-path-prefix-server` (issue number first, at least two digits).
> The structure follows the guides of the Godot docs, e.g.
> [Custom resource format loaders](https://docs.godotengine.org/en/4.4/contributing/development/core_and_modules/custom_resource_format_loaders.html).
> Every step shows GDScript, C# and C++ (GDExtension). Remove this note.

# Feature title

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Step title (e.g. "Registering a prefix")](#step-title-eg-registering-a-prefix)<br>
5\. [Next step title](#next-step-title)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

What the feature does and which problem it solves. Two or three short paragraphs.

## References

- [Class-ClassName](Class-ClassName)
- Issue: [#N](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/N)
- Checks: [`nn-feature-name/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/nn-feature-name) in godot-custom-build-project

## What is not covered

What the feature deliberately does not do (from "Out of scope" of the issue).

## Step title (e.g. "Registering a prefix")

What happens in this step and why.

**GDScript**
```gdscript
```

**C#**
```csharp
```

**C++ (GDExtension)**
```cpp
```

## Next step title

…

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | |
| Linux | ✔ | |
| macOS | ✔ | |
| Android | ✔ | |
| iOS | ✔ | |
| Web | ✔ / ✘ | single-threaded export, `user://` in IndexedDB, … |

Other limits and known issues.
