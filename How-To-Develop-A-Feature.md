# How to develop a feature

The red thread from idea to merge. Every feature of this engine goes this way: issue → plan → approval → tasks → common build → merge. A person approves the plan, AI agents do the rest: [Full Agentic](Full-Agentic-Development). This page shows the technical steps. They are the same when you build by hand.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Naming](#naming)<br>
4\. [Step 1: Write the issue](#step-1-write-the-issue)<br>
5\. [Step 2: Plan it](#step-2-plan-it)<br>
6\. [Step 3: Get the approval](#step-3-get-the-approval)<br>
7\. [Step 4: Cut the tasks](#step-4-cut-the-tasks)<br>
8\. [Step 5: Create the branches](#step-5-create-the-branches)<br>
9\. [Step 6: Build a task](#step-6-build-a-task)<br>
10\. [Step 7: Common build with Mono](#step-7-common-build-with-mono)<br>
11\. [Step 8: Test in the test project](#step-8-test-in-the-test-project)<br>
12\. [Step 9: Finish and merge](#step-9-finish-and-merge)<br>
13\. [Step 10: CI and release](#step-10-ci-and-release)<br>
14\. [Watch out](#watch-out)<br>
15\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
16\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Write the **issue** of the feature.
2. Make the **plan**: requirements, concept, mockup, class pages and guide.
3. **APPROVE FEATURE**: a person says yes. Nothing is built before.
4. Cut the plan into **tasks**, each one issue, one branch, one pull request.
5. **Build** each task: code, unit tests, class reference. The hooks must pass.
6. **Common build** with Mono: the unit tests of its features, Example and Test in GDScript and C#, playtest.
7. **Finish**: check the docs, merge, report. Keep the feature branch.

## Where the files go
| What | Where |
|---|---|
| Rules for code and issues | [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md) |
| Which class kind for what | [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md) |
| What only the CI checks | [`truely/PIPELINE-CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/PIPELINE-CONVENTIONS.md) |
| Branches, build and merge in full | [`truely/FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md) |
| Issue forms | [Issue symbols](Issue-Symbols#in-issue-titles): every type with its form |
| Pull request template | [`.github/PULL_REQUEST_TEMPLATE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/PULL_REQUEST_TEMPLATE.md) |
| Tests in GDScript and C# | [truelymostwanted-godot-engine-testing](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing), one folder per guide |

## Naming
- Feature branch: `<issue>-feature-<short-name>`, issue number at least two digits: `03-feature-path-prefix-server`.
- Task branch: `<issue>-<kind>-<short-name>`, kind = `code`, `ui`, `art`, `files`: `1627-code-table-spec`.
- Test folder and wiki guide: the **topic**, not the branch: guide `Path-Prefixes`, folder `path-prefixes/`.
- Commits and PR titles: what it does, issue at the end: `Subtitles dock: timing tools (#443)`.

## Step 1: Write the issue
- Search first: `gh issue list --state all --search "<word>"`. Reuse what the fork already has ([`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md)).
- One idea = one FEATURE. A class and its editor part belong together. Two ideas are two features.
- Use the form of the type: [Issue symbols](Issue-Symbols#in-issue-titles). In English.
- Labels: one `type:`, at least one `area:` (`core`, `scene`, `servers`, `editor`, …), up to three `topic:`.

## Step 2: Plan it
| Part | Lives in | Content |
|---|---|---|
| DECISIONS | comment 1 of the FEATURE | Every question and its answer |
| BRAINSTORM, RESEARCH | comments 2 and 3 | Ideas, and what already exists |
| REQUIREMENTS | comment 4 | Numbered sentences `REQ-1`, `REQ-2`, …, each with values and a proof |
| CONCEPT | comment 5 | How it works, its data, new folders and classes. Does it work in the engine? |
| MOCKUP | issue, only with a screen | A picture of every screen in every state |
| DOCS | issue, pages in this wiki | [Class pages and guide](How-To-Update-Documentation), **before** the code |

- **Platforms:** Windows, Linux, macOS, Android, iOS **and Web** (one thread, files only in `user://` and the PCK, little memory). The CONCEPT says what doesn't work where.
- **Decisions** are rows in the comment DECISIONS of the FEATURE: [Questions and decisions](Workflow-Questions-and-Decisions).
- **The class pages are the contract.** The code follows them exactly.

## Step 3: Get the approval
- The issue `APPROVE FEATURE 📝` links the mockup, the docs and the requirements. A person reads these three: [Reading a plan](Workflow-Reading-a-Plan).
- Done on this issue is the yes. It is the only gate.

## Step 4: Cut the tasks
- The estimated lines of code decide the number: up to 250 lines one task does everything, up to 500 one or two, above it more. The table: [How many tasks for a feature?](Workflow-Pull-Request-Size#4-how-many-tasks-for-a-feature)
- ART and risky parts, such as changes to the core of Godot, are always tasks of their own.
- One task = one issue = one pull request, [small enough to read](Workflow-Pull-Request-Size). It says what to do on half a page: [What is in a task?](Full-Agentic-Development#331-what-is-in-a-task)
- Order from the inside to the outside: data → logic → nodes → icons → controls → editor → test project.
- The list stands under `## Tasks` of the FEATURE.

## Step 5: Create the branches
Same on all systems:
```bash
git switch truely-godot-engine
git pull
git switch -c 03-feature-path-prefix-server      # the feature
git switch -c 21-code-path-prefix-rules          # a task, from the feature branch
```
- A feature branch always starts from `truely-godot-engine`, never from another feature branch.

## Step 6: Build a task
- Pick the class kind: data = `Resource`, runtime state = playback, shared state = server, `Node` only as a thin link to the scene.
- Pick the how-to for your part:
  - classes: [Nodes and resources](How-To-Nodes-And-Resources), [server](How-To-Add-A-Server), [module](How-To-Add-A-Module), [file format](How-To-Add-A-File-Format), [GUI control](How-To-Add-A-GUI-Control), [change or deprecate API](How-To-Change-And-Deprecate-API)
  - editor: [dock](How-To-Add-A-Dock), [main screen tab](How-To-Add-A-Main-Screen-Tab), [Inspector](How-To-Customize-The-Inspector), [importer and context menu](How-To-Add-An-Importer-And-Context-Menu), [icons and theme](How-To-Add-Icons-And-Theme)
  - settings: [Project Settings](How-To-Add-Project-Settings), [Editor Settings](How-To-Add-Editor-Settings)
- Own files first; in Godot's files only one line with `// Fork:` (see [How-To-Sync-With-Godot](How-To-Sync-With-Godot)).
- Unit tests belong to the task of their class: one per requirement, expected values from the class pages, never from the code.
- Commit as often as you like. Never `--no-verify`: if a hook reformats a file, stage it again and commit.
- A task needs no engine build: a trial compile of the changed files, the hooks and the lint are enough.
- Existing tests stay as they are. A script stops the merge when one was changed or loosened without a reason: [the checks](How-To-Test-And-Check#checks-that-guard-the-tests-and-the-plan).
- After a larger task the unit tests of the feature run early, in one shared build folder.
- After the **last** task the feature is built and runs its own tests. It does not wait for other features.
- The pull request goes into the feature branch and is squashed. It says what was not compiled or not run:
```bash
gh pr create --base 03-feature-path-prefix-server --head 21-code-path-prefix-rules
gh pr merge --squash --delete-branch      # only a task branch is deleted
```

## Step 7: Common build with Mono
Eight finished features share one build. It is the final proof, with only the tests of these features: [why](Full-Agentic-Development#333-one-build-for-several-features).

**Windows (PowerShell)**
```powershell
./truely/build.ps1 module_mono_enabled=yes tests=yes
./bin/godot.windows.editor.x86_64.mono.exe --headless --generate-mono-glue modules/mono/glue
python modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=windows --push-nupkgs-local ../nuget-local
```
**Linux**
```bash
BUILD_NAME=truely GODOT_VERSION_STATUS=$(cat truely/godot-status.txt) scons platform=linuxbsd target=editor module_mono_enabled=yes tests=yes -j$(nproc)
bin/godot.linuxbsd.editor.x86_64.mono --headless --generate-mono-glue modules/mono/glue
python3 modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=linuxbsd --push-nupkgs-local ../nuget-local
```
**macOS**
```bash
BUILD_NAME=truely GODOT_VERSION_STATUS=$(cat truely/godot-status.txt) scons platform=macos arch=arm64 target=editor module_mono_enabled=yes tests=yes -j$(sysctl -n hw.ncpu)
bin/godot.macos.editor.arm64.mono --headless --generate-mono-glue modules/mono/glue
python3 modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=macos --push-nupkgs-local ../nuget-local
```
- Regenerate the glue after **every** change to a bound class, or C# won't see it.
- Unit tests, doctool and the CI-only rules: [How-To-Test-And-Check](How-To-Test-And-Check).
- A mistake becomes a BUGFIX task of its feature, with a test that shows it. Tests are never loosened.

## Step 8: Test in the test project
The files are written with the tasks (FILES), the checks run on the common build.
- New topic: `./tools/new-feature.ps1 -Name path-prefixes` (Linux/macOS: `pwsh ...`, PowerShell 7, untested). Changed topic: use its folder.
- **Example** (`Example.gd`, `Example.cs`): the snippets of the wiki guide, in order, with `print()`.
- **Test** (`Test.gd`, `Test.cs`): the whole API plus edge cases, with `expect()`.
- One statement per line. Both languages show the same.
```powershell
./tools/run-checks.ps1 -Godot <engine>/bin/godot.windows.editor.x86_64.mono.console.exe -Feature path-prefixes
```
- Linux/macOS: `pwsh ./tools/run-checks.ps1 -Godot <engine>/bin/godot.linuxbsd.editor.x86_64.mono -Feature path-prefixes` (macOS: `godot.macos.editor.arm64.mono`; untested). Details: [How-To-Test-And-Check](How-To-Test-And-Check#step-7-test-project-example-and-test).
- A feature with a screen is also played: every state next to its picture in the MOCKUP. Start the engine with a console: [playtest](How-To-Test-And-Check#step-8-editor-playtest).

## Step 9: Finish and merge
- The feature passes the five checks: API, bindings, documentation, build, test project ([`FEATURE-WORKFLOW.md`, section 6](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md#6-acceptance-definition-of-done)).
- [Locally green](How-To-Test-And-Check#two-kinds-of-green) = build without errors or warnings, the unit tests of the feature, Example and Test in both languages, `--doctool` without diff, no console errors.
- Class pages, guide and glossary match the code: [How-To-Update-Documentation](How-To-Update-Documentation).
- The feature goes into the main branch with a **merge commit**, so its task commits stay. **Keep the feature branch.** More: [GitHub rules](Workflow-GitHub-Rules).
```bash
gh pr create --base truely-godot-engine --head 03-feature-path-prefix-server
gh pr merge --merge
```
- A small fix that belongs to no feature has no tasks. It goes in with one squash.
- The [report](Full-Agentic-Development#5-the-report) says what is open, what was decided and what was measured. How far a measurement may miss: [tolerance](How-To-Test-And-Check#measurements-and-tolerance).

## Step 10: CI and release
- Pushes to feature branches and merges into `truely-godot-engine` start **no** CI.
- The full CI runs when `truely-godot-engine` goes to `truely-godot-engine-releases`: [How-To-Create-A-Release](How-To-Create-A-Release).
- Unsure about one platform? Start it by hand: `gh workflow run runner.yml --ref <branch>`.
- Before a batch release, run the pre-release subset on the batch branch: `gh workflow run runner.yml --ref <branch> -f pre-release=true` (static checks, syntax check and five builds).

## Watch out
- C# doesn't know the new class → glue not regenerated or assemblies not rebuilt.
- CI red on the release branch, green locally → a rule MSVC lets through; see `PIPELINE-CONVENTIONS.md`. Fix it **on the feature branch** and merge again.
- Old changes come back twice when you work on a merged branch → first `git merge truely-godot-engine` into the feature branch.
- `--delete-branch` on a feature → never; feature branches stay forever. Only task branches are deleted.
- No commits on `master`, no edits to `version.py`, no push to `upstream`.
- PR opened against `godotengine/godot` → check the *base repository*: it must be `TruelyMostWanted/truelymostwanted-godot-engine`.

## From GDScript, C# or GDExtension?
- Every bound API is usable from all three; that is the point of `_bind_methods()`. Each feature is tested in GDScript and C#, and the wiki shows C++ (GDExtension) too.

## Checklist
- [ ] FEATURE with labels, requirements, concept, platforms.
- [ ] Class pages and guide written, mockup drawn.
- [ ] APPROVE FEATURE is Done.
- [ ] Tasks cut, as few as the size allows, each with its own branch and pull request.
- [ ] Code by the conventions, unit tests, hooks pass.
- [ ] Feature built after its last task, its own tests green.
- [ ] Common build: Mono, glue, assemblies, unit tests, doctool clean.
- [ ] Example and Test in GDScript and C#, playtest.
- [ ] XML, wiki, glossary match the code.
- [ ] Merged with a merge commit, feature branch kept, report written.

See also: [How-To-Test-And-Check](How-To-Test-And-Check), [How-To-Update-Documentation](How-To-Update-Documentation), [How-To-Sync-With-Godot](How-To-Sync-With-Godot), [How-To-Create-A-Release](How-To-Create-A-Release)
