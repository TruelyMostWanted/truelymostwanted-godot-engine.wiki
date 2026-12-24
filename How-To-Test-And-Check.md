# How to test and check a change

Before a feature is merged, everything must be [locally green](#two-kinds-of-green). The full CI of all platforms runs later, when a batch goes to `truely-godot-engine-releases`. This page is the whole local run, in order: build, unit tests, class reference, pre-commit, C# glue, test project in GDScript and C#, editor playtest.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [How it works](#how-it-works)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Step 1: Build without warnings](#step-1-build-without-warnings)<br>
5\. [Step 2: Write unit tests](#step-2-write-unit-tests)<br>
6\. [Step 3: Run unit tests](#step-3-run-unit-tests)<br>
7\. [Step 4: Class reference without a diff](#step-4-class-reference-without-a-diff)<br>
8\. [Step 5: pre-commit and the pipeline lint](#step-5-pre-commit-and-the-pipeline-lint)<br>
9\. [Step 6: C# glue and assemblies](#step-6-c-glue-and-assemblies)<br>
10\. [Step 7: Test project, Example and Test](#step-7-test-project-example-and-test)<br>
11\. [Step 8: Editor playtest](#step-8-editor-playtest)<br>
12\. [Measurements and tolerance](#measurements-and-tolerance)<br>
13\. [Two kinds of green](#two-kinds-of-green)<br>
14\. [Checks that guard the tests and the plan](#checks-that-guard-the-tests-and-the-plan)<br>
15\. [What only the CI checks](#what-only-the-ci-checks)<br>
16\. [Watch out](#watch-out)<br>
17\. [Checklist](#checklist)
<!-- /toc -->

## At a glance

1. Build with `tests=yes dev_mode=yes`: 0 errors, 0 warnings.
2. Write C++ unit tests; run them with `--test`.
3. `--doctool`: `git status` must be clean.
4. `pre-commit` and the pipeline lint.
5. Regenerate C# glue, build assemblies.
6. Test project: Example and Test in GDScript **and** C#.
7. Editor playtest for anything with UI.
8. The results go into the pull request, for a feature into its report.

## How it works

Every feature has two kinds of tests:

| Kind | Language | Where | Tests ... |
|---|---|---|---|
| **Unit tests** | C++ ([doctest](https://github.com/doctest/doctest)) | [`tests/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/tests) | the C++ code directly, fast, edge cases |
| **Feature checks** | GDScript **and** C# | [truelymostwanted-godot-engine-testing](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing) | the API as a game developer sees it, through bindings and glue |

- Around them: the class reference must match the code, pre-commit must pass, the C# assemblies must build.
- Exact commands and reasons: [`truely/FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md), [`truely/PIPELINE-CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/PIPELINE-CONVENTIONS.md).

## Where the files go

| What | Where |
|---|---|
| Unit tests | [`tests/<area>/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/tests) `test_<name>.cpp`, area mirrors the source folder (`test_cutscene.cpp` for `scene/main/cutscene_player.cpp`) |
| Module tests | `modules/<name>/tests/test_<name>.h`, e.g. [`modules/gltf/tests/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/gltf/tests) |
| Helpers | [`tests/signal_watcher.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/tests/signal_watcher.h), [`tests/test_utils.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/tests/test_utils.h), [`tests/test_macros.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/tests/test_macros.h) |
| New test folder | also in the list in [`scu_builders.py`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scu_builders.py) |
| Feature checks | test project, `unit-test-projects/<guide-name>/` (e.g. `seeds/`) |
| Pipeline lint | [`truely/pipeline_lint.py`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/pipeline_lint.py) |

## Step 1: Build without warnings

**Windows (PowerShell)**
```powershell
./truely/build.ps1 module_mono_enabled=yes tests=yes dev_mode=yes
```
**Linux**
```bash
BUILD_NAME=truely GODOT_VERSION_STATUS=$(cat truely/godot-status.txt) scons platform=linuxbsd target=editor module_mono_enabled=yes tests=yes dev_mode=yes -j$(nproc)
```
**macOS**
```bash
BUILD_NAME=truely GODOT_VERSION_STATUS=$(cat truely/godot-status.txt) scons platform=macos arch=arm64 target=editor module_mono_enabled=yes tests=yes dev_mode=yes -j$(sysctl -n hw.ncpu)
```

- `tests=yes` compiles the unit tests into the editor.
- `dev_mode=yes` makes warnings errors (MSVC `/W4 /WX`, GCC/Clang `-Werror`). On Linux/macOS you see GCC/Clang warnings locally that Windows only gets from the CI.
- Below, `<editor>` is the .NET editor: `bin/godot.windows.editor.x86_64.mono.console.exe`, `bin/godot.linuxbsd.editor.x86_64.mono` or `bin/godot.macos.editor.arm64.mono`.

## Step 2: Write unit tests

- A test file needs three things: `TEST_FORCE_LINK` (registers the file), an own namespace (no clashes), and `TEST_CASE("[Tag] sentence")`.

<!-- embed: tests/scene/test_cutscene.cpp#L31-L33 -->
```cpp
#include "tests/test_macros.h"

TEST_FORCE_LINK(test_cutscene)
```
<sub>[`tests/scene/test_cutscene.cpp`, lines 31–33](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/tests/scene/test_cutscene.cpp#L31-L33)</sub>
<!-- /embed -->

<!-- embed: tests/scene/test_cutscene.cpp#L50-L52 -->
```cpp
namespace TestCutscene {

TEST_CASE("[Cutscene] Source, validation and the voice track of a video") {
```
<sub>[`tests/scene/test_cutscene.cpp`, lines 50–52](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/tests/scene/test_cutscene.cpp#L50-L52)</sub>
<!-- /embed -->

- **Tags** filter tests: use the class name, `[Cutscene]`. Add **`[SceneTree]`** to every test that needs nodes in a tree, windows or viewports. Without it such tests crash in the CI.

<!-- embed: tests/scene/test_cutscene.cpp#L129-L132 -->
```cpp
TEST_CASE("[SceneTree][CutscenePlayer] Skipping an animation applies its end state and the last method keys") {
    Window *root = SceneTree::get_singleton()->get_root().ptr();
    Node *stage = memnew(Node);
    root->add_child(stage);
```
<sub>[`tests/scene/test_cutscene.cpp`, lines 129–132](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/tests/scene/test_cutscene.cpp#L129-L132)</sub>
<!-- /embed -->

- **Signals:** `SIGNAL_WATCH` records, `SIGNAL_CHECK` checks one emission with its arguments, `SIGNAL_CHECK_FALSE` checks it did not happen. End with `SIGNAL_UNWATCH`.

<!-- embed: tests/scene/test_cutscene.cpp#L148-L157 -->
```cpp
Array no_args;
no_args.push_back(Array());
SIGNAL_WATCH(cutscenes, "started");
SIGNAL_WATCH(cutscenes, "skipped");
SIGNAL_WATCH(cutscenes, "finished");
cutscenes->play();
SIGNAL_CHECK("started", no_args);
CHECK(cutscenes->is_playing());
CHECK(animation_player->is_playing());
CHECK(subtitles->get_sync_node() == NodePath("../Animation")); // The subtitles follow the clock.
```
<sub>[`tests/scene/test_cutscene.cpp`, lines 148–157](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/tests/scene/test_cutscene.cpp#L148-L157)</sub>
<!-- /embed -->

- **What to test:** every public method once, every signal, edge cases (empty, invalid, freed), and every bug fix (a test that failed before). `CHECK` normally, `REQUIRE` when the rest makes no sense after a failure.
- **Rules that keep the CI green** ([`PIPELINE-CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/PIPELINE-CONVENTIONS.md), 3):
  - Optional-module tests in `#ifdef MODULE_<NAME>_ENABLED` (the minimal template builds without them).
  - Test data to a temp or `user://` path; create the folder first.
  - Free every node you create (sanitizers report leaks).
  - No assumptions about OS values (memory, timing).

## Step 3: Run unit tests

Same on all systems:
```bash
<editor> --headless --test
<editor> --headless --test --test-case="*[Cutscene]*"
```

- The first runs all, the second only yours (tag or name, `*` wildcards). Locally use the second, for the tests that name a requirement (`REQ-n`) of your feature. The end shows `test cases: N | N passed | 0 failed`.
- The whole suite runs in the pipeline on GitHub. It finds a test of another feature that you broke.

## Step 4: Class reference without a diff

Same on all systems:
```bash
<editor> --headless --doctool .
git status
```

- `--doctool` rewrites `doc/classes/*.xml` from the code. Changes afterwards mean undocumented API (fill the empty `<description>`s), or XML that doctool writes differently (`>` must be `&gt;`, also in code samples). Commit until `git status` is clean. CI step "Check for class reference updates" does the same.

## Step 5: pre-commit and the pipeline lint

Same on all systems (install once: `python -m pip install pre-commit`, then `pre-commit install`):
```bash
pre-commit run --files <changed files>
```

- **Only what belongs to the change:** format and lint check each commit, and only the files it changes. Never the whole repository.
- Hooks run on every commit: format, spelling, line endings, header guards, copyright, class reference XML, C# format, SVG, `actionlint` (with shellcheck, for the workflows), `gitleaks` (secrets in the staged changes), and the pipeline lint:

<!-- embed: .pre-commit-config.yaml#L235-L240 -->
```yaml
- id: truely-pipeline-lint
  name: truely-pipeline-lint
  language: python
  entry: python truely/pipeline_lint.py
  files: \.(cpp|h|hpp|inc)$
  exclude: ^thirdparty/
```
<sub>[`.pre-commit-config.yaml`, lines 235–240](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/.pre-commit-config.yaml#L235-L240)</sub>
<!-- /embed -->

- If a hook fixes a file, add it again and commit again.
- The lint finds C++ that MSVC accepts but GCC, Clang or the SCU build reject: raw line break in a string literal, `for (const String &x : {"a", "b"})`, names like `near` / `far` / `PAGE_SIZE`, static helpers without a file prefix, a new test folder missing in `scu_builders.py`:

<!-- embed: scu_builders.py#L436-L449 -->
```python
        # Truely: test folders of the fork (pipeline lint P13).
        "/editor/audio",
        "/editor/data",
        "/editor/export",
        "/editor/inspector",
        "/editor/scene",
        "/editor/script",
        "/main",
        "/scene",
        "/servers",
        "/servers/rendering",
    ],
    ["test_macros", "test_main"],
)
```
<sub>[`scu_builders.py`, lines 436–449](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/scu_builders.py#L436-L449)</sub>
<!-- /embed -->

In bash (Git Bash on Windows; `python3` on Linux/macOS):
```bash
python truely/pipeline_lint.py --base HEAD~1 $(git diff --name-only HEAD~1 -- '*.cpp' '*.h')
```

- Rules P1-P14, each with the CI failure that taught it: `PIPELINE-CONVENTIONS.md`, section 2. Every new CI failure becomes a new rule.

## Step 6: C# glue and assemblies

- C# sees new API only after the glue is generated from the **built** engine and the assemblies are built. Do it after **every** change to a bound class:

```bash
<editor> --headless --generate-mono-glue modules/mono/glue
python modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=windows --push-nupkgs-local ../nuget-local
```
- Linux/macOS: `python3` and `--godot-platform=linuxbsd` / `--godot-platform=macos`.

- The assembly build runs with warnings as errors:
  - `CS0108` -> a method name hides a member of `System.Object` / `GodotObject` (`get_type` -> `GetType`). Rename it (`get_port_type`).
  - `CS1570` -> BBCode in the class reference is invalid XML in a C# comment (a bare `<` or `&`).
- `--push-nupkgs-local` fills the local NuGet folder; the test project takes `Godot.NET.Sdk` from there.

## Step 7: Test project, Example and Test

- Every wiki guide has a folder in [truelymostwanted-godot-engine-testing](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing), named like the guide in lower case (`Seeds` -> `seeds/`). New one from the template:

```powershell
./tools/new-feature.ps1 -Name seeds
```
- The test project scripts are PowerShell. Linux/macOS: `pwsh ./tools/new-feature.ps1 -Name seeds` (PowerShell 7, untested there).

| File | Content |
|---|---|
| `scripts/gd/Example.gd`, `scripts/cs/Example.cs` | exactly the snippets of the wiki guide, same order, `print()`, no asserts |
| `scripts/gd/Test.gd`, `scripts/cs/Test.cs` | the **whole** API: every method, property, signal, enum, edge cases; extends `FeatureTest`, one function per area, `expect()` / `expect_equal()` |

- GDScript and C# test **the same things**, **one statement per line**. GDScript model: [`seeds/scripts/gd/Test.gd` (lines 14-32)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/unit-test-projects/seeds/scripts/gd/Test.gd#L14-L32). C# twin: [`seeds/scripts/cs/Test.cs` (lines 21-34)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/unit-test-projects/seeds/scripts/cs/Test.cs#L21-L34).
- Run headless (builds the C# project first, prints a table):

**Windows (PowerShell)**
```powershell
./tools/run-checks.ps1 -Godot <engine>/bin/godot.windows.editor.x86_64.mono.console.exe -Feature seeds
```
**Linux / macOS** (PowerShell 7, untested)
```bash
pwsh ./tools/run-checks.ps1 -Godot <engine>/bin/godot.linuxbsd.editor.x86_64.mono -Feature seeds
```
- macOS: `-Godot <engine>/bin/godot.macos.editor.arm64.mono`. `<engine>` is your engine clone.
- What it runs, per project in `unit-test-projects/<guide-name>/` and once for `minimal-test-projects/`: `use-engine.ps1` (packages to `nuget-local`, SDK version into the `.csproj`), `dotnet build`, `<editor> --headless --path . --import`, then the test scenes headless (GDScript and C#).

- Every scene ends with exit code 0 (passed) or 1 (failed). Examples must run with no `ERROR` in the output.
- Tip: write the test code **before** the engine part is done, from the API in the issue.

## Step 8: Editor playtest

Anything with editor UI (dock, Inspector plugin, new node or resource) gets a short playtest in the real editor, test project open.

**Always start the engine with a console,** so you always see the error log:

- On Windows, start the `.console.exe`, never the plain `.exe` without a console.
- No `.console.exe` there? Open a terminal and start the engine's `.exe` from it.
- Write the log into a file, too:

**Windows (PowerShell)**
```powershell
<engine>/bin/godot.windows.editor.x86_64.mono.console.exe --editor --path <project> 2>&1 | Tee-Object playtest.log
```
**Linux / macOS**
```bash
<editor> --editor --path <project> 2>&1 | tee playtest.log
```
- To end the test, close your console or terminal: the engine closes with it. Then check that neither the console nor the engine is still running.
- Engine still running after you closed the terminal? End that one process by its process id. Never end a process you did not start.

In the editor:

1. Create the node or resource: right icon and name in **Add Node** / **New Resource**.
2. Edit every property in the Inspector; F1 shows your class reference.
3. Docks: select the object, the dock opens; select something else, it stays; Ctrl+Z / Ctrl+Y work; save, close, reopen.
4. Narrow and wide dock and Inspector: nothing cut off, no horizontal scroll bar.
5. **Output** panel: green means **no `ERROR` and no `WARNING`** from your feature, not just "no test failed".

## Measurements and tolerance

Measurements are shown as `Expected | Measured`, the expected value written down first. An expected value that is an estimate, for example a time or a size, has some tolerance:

| Measured value, worse than expected by | Result |
|---|---|
| up to 10 % | Met. This is normal. |
| more than 10 %, up to 15 % | Still accepted, but the report names it. |
| more than 15 % | Red. |

- Example: 15 ms expected. Up to 16.5 ms is met, so 16 ms is fine. Up to 17.25 ms is still accepted.
- Always show both numbers. The expected value is never raised afterwards.
- No tolerance for unit tests and exact values.

## Two kinds of green

"Green" always says which one is meant.

| Name | What is green | Enough for |
|---|---|---|
| **Locally green** | The common build on Windows with .NET: build without warnings, the unit tests of the feature, doctool, pre-commit, test project in GDScript and C#, playtest, no `ERROR` or `WARNING` in the console. | Merging a feature into `truely-godot-engine`. |
| **CI green** | The pipeline of exactly that commit, on every platform that has a runner. A platform without a free runner is named as **not tested**, it does not count as green. | A release. |

- A feature that is only locally green can still fail on another platform. The development pipeline after each batch finds that, see [What only the CI checks](#what-only-the-ci-checks).
- No release without CI green. The release script refuses any other commit.

## Checks that guard the tests and the plan

Three scripts run for every feature. Nobody has to remember them.

| Check | When | What it finds | What happens then |
|---|---|---|---|
| **Test guard** | Before every task merge and before the feature is merged | An existing test was changed, loosened or deleted: a removed test case, fewer checks, a new skip or early return, a changed number in a check, a limit or a tolerance. New tests are always fine. | The merge stops until the reason stands in the [decision table](Workflow-Questions-and-Decisions) of the feature. A loosened check is a question to the person. |
| **API against the docs** | In the common build, after doctool. Before the build as far as the class XML shows it. | The built API differs from the approved class page: a name, a type, an argument, a default, a signal, an enum value. | Every difference becomes a question to the person. The AI never decides it, the code follows the page. |
| **Early unit tests** | After a larger task or several small ones, and always when the last task of a feature is done | A unit test of the feature fails, long before the common build. | The task goes back to its developer. |

- **Early unit tests** run only the test filters of the feature, never the whole suite, no C# glue, no playtest. They use one shared build folder that stays warm, so only the changed files are compiled. When the common build runs, they are skipped and the next run covers them. No merge waits for them.
- An example of the test guard: a feature changes the height of a picker, and three size checks of another picker change with it. That can be right, but it must be said.

## What only the CI checks

- The full CI ([`runner.yml`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/workflows/runner.yml)) runs when `truely-godot-engine` goes to `truely-godot-engine-releases`, or by hand:

```powershell
gh workflow run runner.yml --ref <branch>
```

- The syntax check runs after the static checks and before the builds (about 1 min): `-fsyntax-only` (Clang) and `-c -O0 -o /dev/null` (GCC) on the changed `.cpp` files against the merge base, editor and Linux minimal template. It builds the generated `*.gen.h` headers first. Run it by hand on Linux: `python truely/ci_syntax_check.py --config minimal --compiler gcc --base truely-godot-engine`.
- Before a release, a batch or a feature branch can run the pre-release subset: static checks, syntax check and five builds (Linux minimal template, ThreadSanitizer, clang ASAN+UBSAN, GCC doubles with sanitizers, Windows Template w/ GCC). It never starts a release:

```powershell
gh workflow run runner.yml --ref <branch> -f pre-release=true
```

- The full CI adds GCC and Clang with warnings as errors, the SCU build, sanitizers (memory, leaks, races), the minimal template, Web without threads, Android, iOS, macOS, and the GDExtension compatibility check. Run it by hand when you change C++ in `core/` or `servers/`, platform code or thread code.
- When it fails: fix on the **feature branch** that caused it, add a rule to `PIPELINE-CONVENTIONS.md` (and to the lint if it can be seen statically), merge again.

## Watch out

- **[Locally green](#two-kinds-of-green) before merge:** build (0 warnings), unit tests, doctool clean, pre-commit, assemblies, test project in GDScript and C#, playtest for UI.
- **Both languages**, **one statement per line**, **a bug fix comes with a test** that failed before.
- **No ERROR / WARNING** from the feature in the console.
- Test crashes only in CI -> `[SceneTree]` tag missing, or module test without `#ifdef MODULE_..._ENABLED`.
- `undefined symbol: ForceLink::force_link_test_...` in CI -> new test folder not in `scu_builders.py`.
- C# test does not compile, method missing -> glue or assemblies not rebuilt, or the test project uses an old NuGet package from the cache.
- CI fails at "Check for class reference updates" -> doctool diff not committed.
- Example passes but prints `ERROR` -> not green. Find the cause.

## Checklist

- [ ] Build with `module_mono_enabled=yes tests=yes dev_mode=yes`: 0 errors, 0 warnings.
- [ ] Unit tests with `TEST_FORCE_LINK`, tags, `[SceneTree]`, module guards; new folder in `scu_builders.py`.
- [ ] `--test` all green.
- [ ] `--doctool` -> `git status` clean.
- [ ] `pre-commit` and the pipeline lint on the branch.
- [ ] Glue regenerated, assemblies built and pushed to local NuGet.
- [ ] Test project: Example + Test, GDScript + C#, `run-checks.ps1` passed, no `ERROR`.
- [ ] Editor playtest; Output clean.
- [ ] Results in the pull request or the report of the feature.

See also: [How to choose a class kind](How-To-Nodes-And-Resources), [How to change or deprecate an API](How-To-Change-And-Deprecate-API).
