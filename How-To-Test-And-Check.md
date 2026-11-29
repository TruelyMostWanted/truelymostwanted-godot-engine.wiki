# How to test and check a change

Before a feature is merged, everything must be green **locally**: the full CI of all platforms only runs later, when a batch of features goes to `truely-godot-engine-releases`. This page is the complete local run, in the order you do it: build, unit tests, class reference, pre-commit, C# glue, the test project in GDScript and C#, and an editor playtest. Each step says what it catches and what to do when it fails.

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Step by step](#step-by-step)<br>
&emsp;3.1\. [Build without warnings](#build-without-warnings)<br>
&emsp;3.2\. [Write unit tests](#write-unit-tests)<br>
&emsp;3.3\. [Run unit tests](#run-unit-tests)<br>
&emsp;3.4\. [Class reference: doctool without a diff](#class-reference-doctool-without-a-diff)<br>
&emsp;3.5\. [pre-commit and the pipeline lint](#pre-commit-and-the-pipeline-lint)<br>
&emsp;3.6\. [C# glue and assemblies](#c-glue-and-assemblies)<br>
&emsp;3.7\. [Test project: Example and Test in GDScript and C#](#test-project-example-and-test-in-gdscript-and-c)<br>
&emsp;3.8\. [Editor playtest](#editor-playtest)<br>
4\. [What only the CI checks](#what-only-the-ci-checks)<br>
5\. [Our rules](#our-rules)<br>
6\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## How it works

There are two kinds of tests, and every feature has both:

| Kind | Language | Where | Tests ... |
|---|---|---|---|
| **Unit tests** | C++ ([doctest](https://github.com/doctest/doctest)) | `tests/` in the engine | the C++ code directly, fast, also edge cases you can't reach from a script |
| **Feature checks** | GDScript **and** C# | [godot-custom-build-project](https://github.com/TruelyMostWanted/godot-custom-build-project) | the API as a game developer sees it, through the bindings and the C# glue |

Around them are the checks that keep the CI green: the class reference must match the code (`--doctool`), the pre-commit hooks (format, spelling, our pipeline lint), and a build of the C# assemblies.

The exact commands and reasons are in [`truely/FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md) and [`truely/PIPELINE-CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/PIPELINE-CONVENTIONS.md). This page puts them in order.

## Where the files go

| What | Where | Example |
|---|---|---|
| Unit tests | `tests/<area>/test_<name>.cpp`, the area mirrors the source folder | `tests/scene/test_cutscene.cpp` for `scene/main/cutscene_player.cpp` |
| Tests of a module | `modules/<name>/tests/test_<name>.h` | `modules/gltf/tests/test_resource_format_gltf.h` |
| Test helpers | `tests/signal_watcher.h`, `tests/test_utils.h`, `tests/test_macros.h` | |
| New test folder | also add it to the list in `scu_builders.py` | [`scu_builders.py` (lines 421–449)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scu_builders.py#L421-L449) |
| Feature checks | test project, `godot-project/<guide-name>/` | `godot-project/seeds/` |
| Pipeline lint | `truely/pipeline_lint.py` | |

## Step by step

### Build without warnings

```powershell
./truely/build.ps1 module_mono_enabled=yes tests=yes dev_mode=yes
```

`tests=yes` compiles the unit tests into the editor binary. `dev_mode=yes` turns warnings into errors (MSVC `/W4 /WX`), so you see part of what GCC and Clang in the CI would complain about. The goal is **0 errors, 0 warnings**.

### Write unit tests

A test file needs three things, as in [`tests/scene/test_cutscene.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/tests/scene/test_cutscene.cpp#L33-L52):

```cpp
#include "tests/test_macros.h"

TEST_FORCE_LINK(test_cutscene) // 1. Registers the file. The build generates the list, you edit nothing else.

#include "scene/main/cutscene_player.h"

namespace TestCutscene { // 2. Own namespace: helpers can't clash with other test files.

TEST_CASE("[Cutscene] Source, validation and the voice track of a video") { // 3. Tag in [brackets], then a sentence.
	Ref<Cutscene> cutscene;
	cutscene.instantiate();
	CHECK(cutscene->get_source() == Cutscene::SOURCE_NONE);
}

} // namespace TestCutscene
```

**Tags.** The text in brackets is used to filter tests. Use the class name: `[Cutscene]`. Add **`[SceneTree]`** to every test that needs nodes in a tree, windows or viewports: only then the test runner sets up a `SceneTree` with servers. Without it, such tests crash in the CI. See [`test_cutscene.cpp` (lines 129–132)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/tests/scene/test_cutscene.cpp#L129-L132):

```cpp
TEST_CASE("[SceneTree][CutscenePlayer] Skipping an animation applies its end state and the last method keys") {
	Window *root = SceneTree::get_singleton()->get_root().ptr();
	Node *stage = memnew(Node);
	root->add_child(stage);
```

**Signals.** `SIGNAL_WATCH` records the emissions, `SIGNAL_CHECK` checks one with its arguments (an `Array` of argument arrays), `SIGNAL_CHECK_FALSE` checks it was *not* emitted. Always `SIGNAL_UNWATCH` at the end. [`test_cutscene.cpp` (lines 147–163)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/tests/scene/test_cutscene.cpp#L147-L163):

```cpp
Array no_args;
no_args.push_back(Array());
SIGNAL_WATCH(cutscenes, "started");
SIGNAL_WATCH(cutscenes, "finished");
cutscenes->play();
SIGNAL_CHECK("started", no_args);
CHECK(cutscenes->is_playing());
// ...
SIGNAL_CHECK("finished", no_args);
```

**What to test:** every public method once, every signal, the edge cases (empty input, invalid values, freed objects), and every bug you fix (a test that failed before the fix). Use `CHECK` normally and `REQUIRE` when the rest of the test makes no sense if it fails (e.g. a file didn't open).

**Rules that keep the CI green** (from `PIPELINE-CONVENTIONS.md`, section 3):

- Tests of optional modules (YAML, TOML, Ogg, JPG, WebP, 3D) in `#ifdef MODULE_<NAME>_ENABLED`; the minimal template builds without them.
- Test data goes to a temporary or `user://` path; create the folder first. Fresh CI machines don't have it.
- Free every node you create. The sanitizer builds report leaks and use-after-free as failures.
- No assumptions about OS values (memory, timing).

### Run unit tests

All tests:

```powershell
./bin/godot.windows.editor.x86_64.mono.exe --headless --test
```

Only yours, by tag or name (wildcards with `*`):

```powershell
./bin/godot.windows.editor.x86_64.mono.exe --headless --test --test-case="*[Cutscene]*"
./bin/godot.windows.editor.x86_64.mono.exe --headless --test --test-case="*CutscenePlayer*"
```

The last lines show the summary: `test cases: N | N passed | 0 failed`. Run the filter while working, and the full run once before the merge: your change may break someone else's test.

### Class reference: doctool without a diff

```powershell
./bin/godot.windows.editor.x86_64.mono.exe --headless --doctool .
git status
```

`--doctool` rewrites `doc/classes/*.xml` from the code. If `git status` shows changes afterwards, either the code has API that isn't documented yet (fill in the new empty `<description>`s), or the XML has something doctool writes differently (`>` must be `&gt;`, also in code examples). Commit until `git status` is clean after running it. The CI step "Check for class reference updates" does exactly this.

### pre-commit and the pipeline lint

The hooks run on every `git commit`. To run them on demand:

```powershell
pre-commit run --files <changed files>
pre-commit run --all-files
```

They check formatting (`clang-format`), spelling (`codespell`), line endings, header guards, copyright headers, the XML of the class reference, C# formatting, SVG icons, and **`truely-pipeline-lint`** ([`.pre-commit-config.yaml` (lines 235–240)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/.pre-commit-config.yaml#L235-L240)). If a hook fixes a file, add it again and commit again.

The pipeline lint finds C++ patterns that MSVC accepts but GCC, Clang or the SCU build reject: a raw line break in a string literal, `for (const String &x : {"a", "b"})`, names like `near`/`far`/`PAGE_SIZE`, static helpers without a file prefix, a new test folder missing in `scu_builders.py`. Run it on the whole branch:

```bash
python truely/pipeline_lint.py --base truely-godot-engine $(git diff --name-only truely-godot-engine -- '*.cpp' '*.h')
```

The full list of rules (P1–P14), with the CI failure that taught us each one, is in `PIPELINE-CONVENTIONS.md`, section 2. Every new CI failure becomes a new rule there.

### C# glue and assemblies

C# only sees the new API after the glue is generated from the **built** engine and the assemblies are built:

```powershell
./bin/godot.windows.editor.x86_64.mono.exe --headless --generate-mono-glue modules/mono/glue
python modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=windows --push-nupkgs-local P:/Projects/GitHub/nuget-local
```

Do this after **every** change to a bound class. The assembly build runs with warnings as errors and catches C#-only problems:

- `CS0108`: a method name that hides a member of `System.Object` or `GodotObject` (`get_type` → `GetType`). Rename it (`get_port_type`).
- `CS1570`: the class reference has BBCode that is not valid XML in a C# comment (a bare `<` or `&`).

`--push-nupkgs-local` puts the packages into the local NuGet folder; the test project takes `Godot.NET.Sdk` from there.

### Test project: Example and Test in GDScript and C#

Every wiki guide has a folder in [godot-custom-build-project](https://github.com/TruelyMostWanted/godot-custom-build-project), named like the guide in lower case (`Seeds` → `seeds/`). Create a new one from the template:

```powershell
./godot-project/checks/new-feature.ps1 -Name seeds
```

It contains two scripts per language:

| File | Content |
|---|---|
| `scripts/gd/Example.gd`, `scripts/cs/Example.cs` | exactly the snippets of the wiki guide, in its order, with `print()`, no asserts |
| `scripts/gd/Test.gd`, `scripts/cs/Test.cs` | the **whole** API: every method, property, signal and enum, plus edge cases; extends `FeatureTest`, one function per area, `expect()` / `expect_equal()` |

GDScript and C# test **the same things**. Write **one statement per line**, so whoever reads it can follow line by line. Model: [`seeds/scripts/gd/Test.gd` (lines 14–32)](https://github.com/TruelyMostWanted/godot-custom-build-project/blob/49a751b506a6641cfa4c6ce2691690d829ddfb95/godot-project/seeds/scripts/gd/Test.gd#L14-L32):

```gdscript
func _run_tests() -> void:
	SeedServer.clear()
	_test_seed_from_text()
	_test_seed_changed_signal()
	# ...


func _test_seed_from_text() -> void:
	var seed_only: int = SeedServer.get_seed_from_text(DAILY_TEXT)
	expect_equal(seed_only, DAILY_SEED, "get_seed_from_text returns the golden value")
	var seed_set: int = SeedServer.set_seed_from_text(DAILY_TEXT)
	expect_equal(seed_set, DAILY_SEED, "set_seed_from_text returns the seed")
```

The C# twin is [`seeds/scripts/cs/Test.cs` (lines 21–34)](https://github.com/TruelyMostWanted/godot-custom-build-project/blob/49a751b506a6641cfa4c6ce2691690d829ddfb95/godot-project/seeds/scripts/cs/Test.cs#L21-L34): `RunTests()`, `ExpectEqual(...)`.

Run them headless (it builds the C# project first and prints a table):

```powershell
./godot-project/checks/run-checks.ps1 -Godot P:/Projects/GitHub/truelymostwanted-godot-engine/bin/godot.windows.editor.x86_64.mono.exe -Feature seeds
```

Every scene ends with exit code 0 (passed) or 1 (failed). The examples must run without any `ERROR` in the output. Post the result table as a comment in the issue.

Tip: write the test code **before** the engine part is done, from the API in the issue. Then engine work and test code can go on in parallel.

### Editor playtest

Anything with editor UI (a dock, an Inspector plugin, a new node or resource) gets a short playtest in the real editor, with the test project open:

1. Create the node/resource: right icon, right name in **Add Node** / **New Resource**.
2. Edit every property in the Inspector; F1 shows your class reference.
3. Docks: select the object → the dock opens; select something else → it stays; Ctrl+Z / Ctrl+Y work; save, close, reopen.
4. Make the dock and the Inspector narrow and wide: nothing is cut off, no horizontal scroll bar.
5. Look at the **Output** panel: green means **no `ERROR` and no `WARNING`** caused by your feature, not just "no test failed".

## What only the CI checks

The full CI (`.github/workflows/runner.yml`) runs when `truely-godot-engine` goes to `truely-godot-engine-releases`, or by hand:

```powershell
gh workflow run runner.yml --ref <branch>
```

It adds what Windows can't check: GCC and Clang with warnings as errors, the SCU build, sanitizer builds (memory errors, leaks, data races), the minimal template without optional modules, Web without threads, Android, iOS, macOS, and the GDExtension compatibility check. Run it by hand on your branch when you change C++ in `core/` or `servers/`, platform code or thread code.

When it fails: fix it on the **feature branch** of the feature that caused it, add a rule to `PIPELINE-CONVENTIONS.md` (and to the lint, if it can be detected statically), and merge again.

## Our rules

- **Locally green before the merge**: build (0 warnings), unit tests, doctool without a diff, pre-commit, C# assemblies, test project in GDScript and C#, playtest for UI.
- **Both languages.** Every feature has Example and Test in GDScript **and** C#.
- **One statement per line** in examples and tests.
- **A bug fix comes with a test** that failed before.
- **No ERROR/WARNING** from the feature in the console, in tests, examples and the playtest.
- Results go into the issue as a comment.

## Checklist and common mistakes

- [ ] `build.ps1 module_mono_enabled=yes tests=yes dev_mode=yes`: 0 errors, 0 warnings.
- [ ] Unit tests with `TEST_FORCE_LINK`, tags, `[SceneTree]` where needed, module guards; new folder in `scu_builders.py`.
- [ ] `--test` all green (filtered while working, full before merge).
- [ ] `--doctool` → `git status` clean.
- [ ] `pre-commit run --files ...` and the pipeline lint on the branch.
- [ ] Glue regenerated, assemblies built and pushed to the local NuGet folder.
- [ ] Test project: Example + Test, GDScript + C#, `run-checks.ps1` all passed, no `ERROR`.
- [ ] Editor playtest; Output without `ERROR`/`WARNING` from the feature.
- [ ] Results as a comment in the issue.

Typical errors:

- *Test crashes only in the CI* → `[SceneTree]` tag missing, or a module test without `#ifdef MODULE_..._ENABLED`.
- *`undefined symbol: ForceLink::force_link_test_...`* in the CI → new test folder not in `scu_builders.py`.
- *C# test doesn't compile: the new method doesn't exist* → glue or assemblies not rebuilt, or the test project still uses an old NuGet package from the cache.
- *CI fails at "Check for class reference updates"* → doctool diff not committed.
- *Example passes but prints `ERROR`* → not green. Find the cause.

See also: [How to add a new Node or Resource](How-To-Nodes-And-Resources), [How to change or deprecate an API](How-To-Change-And-Deprecate-API).
