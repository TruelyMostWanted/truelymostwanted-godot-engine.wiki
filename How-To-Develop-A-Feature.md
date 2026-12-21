# How to develop a feature

The red thread from idea to merge. Every change to this engine goes this way: issue → branch → code → build → test → docs → merge. Each step links to the page with the details.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Naming](#naming)<br>
4\. [Step 1: Write the issue](#step-1-write-the-issue)<br>
5\. [Step 2: Create the branch](#step-2-create-the-branch)<br>
6\. [Step 3: Implement](#step-3-implement)<br>
7\. [Step 4: Build with Mono](#step-4-build-with-mono)<br>
8\. [Step 5: Test in the test project](#step-5-test-in-the-test-project)<br>
9\. [Step 6: Document](#step-6-document)<br>
10\. [Step 7: Accept and merge](#step-7-accept-and-merge)<br>
11\. [Step 8: CI and release](#step-8-ci-and-release)<br>
12\. [Watch out](#watch-out)<br>
13\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
14\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Write the **issue** (English, template, labels, implementation plan, platforms).
2. Create the **branch** `NN-type-name` from `truely-godot-engine`.
3. **Implement**, commit often; the pre-commit hook must pass.
4. **Build** with Mono, regenerate the C# glue, run the unit tests.
5. **Test** in the test project: Example and Test, in GDScript and C#.
6. **Document**: class reference XML, wiki, glossary.
7. Tick the five **acceptance checks**, then **merge**. Keep the branch.

## Where the files go
| What | Where |
|---|---|
| Rules for code and issues | [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md) |
| Which class kind for what | [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md) |
| What only the CI checks | [`truely/PIPELINE-CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/PIPELINE-CONVENTIONS.md) |
| The workflow in full | [`truely/FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md) |
| Issue and PR templates | [`.github/ISSUE_TEMPLATE/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/.github/ISSUE_TEMPLATE), [`.github/PULL_REQUEST_TEMPLATE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/PULL_REQUEST_TEMPLATE.md) |
| Tests in GDScript and C# | [truelymostwanted-godot-engine-testing](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing), one folder per guide |

## Naming
- Branch: `<issue>-<type>-<short-name>`, issue number at least two digits: `03-feature-path-prefix-server`, `123-bug-…`. Type = `feature`, `refactoring`, `bug`, `concept`.
- Test folder and wiki guide: the **topic**, not the branch: guide `Path-Prefixes`, folder `res://path-prefixes/`.
- Commits and PR titles: what it does, issue at the end: `Subtitles dock: timing tools (#443)`.

## Step 1: Write the issue
- Search first: `gh issue list --state all --search "<word>"`. Reuse what the fork already has ([`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md)).
- Use the template: `[Feature] …` (`feature_request.yml`), `[Refactoring] …`, `[Bug] …`, `[Concept] …`, `[Task] …`. In English.
- Labels: one `type:`, at least one `area:` (`core`, `scene`, `servers`, `editor`, …), up to three `topic:`.
- **Implementation plan:** New (files, classes), Changed (files with line links), Steps. Say what you checked: does it work in the engine?
- **Platforms:** Windows, Linux, macOS, Android, iOS **and Web** (one thread, files only in `user://` and the PCK, little memory). Write down what doesn't work where.
- Editor parts get a rough sketch in the issue.

## Step 2: Create the branch
Same on all systems:
```bash
git switch truely-godot-engine
git pull
git switch -c 03-feature-path-prefix-server
```

## Step 3: Implement
- Pick the class kind: data = `Resource`, runtime state = playback, shared state = server, `Node` only as a thin link to the scene.
- Pick the how-to for your part:
  - classes: [Nodes and resources](How-To-Nodes-And-Resources), [server](How-To-Add-A-Server), [module](How-To-Add-A-Module), [file format](How-To-Add-A-File-Format), [GUI control](How-To-Add-A-GUI-Control), [change or deprecate API](How-To-Change-And-Deprecate-API)
  - editor: [dock](How-To-Add-A-Dock), [main screen tab](How-To-Add-A-Main-Screen-Tab), [Inspector](How-To-Customize-The-Inspector), [importer and context menu](How-To-Add-An-Importer-And-Context-Menu), [icons and theme](How-To-Add-Icons-And-Theme)
  - settings: [Project Settings](How-To-Add-Project-Settings), [Editor Settings](How-To-Add-Editor-Settings)
- Own files first; in Godot's files only one line with `// Fork:` (see [How-To-Sync-With-Godot](How-To-Sync-With-Godot)).
- Commit as often as you like. Never `--no-verify`: if a hook reformats a file, stage it again and commit.

## Step 4: Build with Mono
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

## Step 5: Test in the test project
- New topic: `./tools/new-feature.ps1 -Name path-prefixes` (Linux/macOS: `pwsh ...`, PowerShell 7, untested). Changed topic: use its folder.
- **Example** (`Example.gd`, `Example.cs`): the snippets of the wiki guide, in order, with `print()`.
- **Test** (`Test.gd`, `Test.cs`): the whole API plus edge cases, with `expect()`.
- One statement per line. Both languages show the same.
```powershell
./tools/run-checks.ps1 -Godot <engine>/bin/godot.windows.editor.x86_64.mono.exe -Feature path-prefixes
```
- Linux/macOS: `pwsh ./tools/run-checks.ps1 -Godot <engine>/bin/godot.linuxbsd.editor.x86_64.mono -Feature path-prefixes` (macOS: `godot.macos.editor.arm64.mono`; untested). Details: [How-To-Test-And-Check](How-To-Test-And-Check#step-7-test-project-example-and-test).
- Post the result table as a comment in the issue.

## Step 6: Document
- Class reference XML, wiki class page and guide, glossary: [How-To-Update-Documentation](How-To-Update-Documentation).

## Step 7: Accept and merge
- Tick the five checks in the issue:
<!-- embed: truely/CONVENTIONS.md#L226-L230 -->
```markdown
- [ ] C++ data structures and API created
- [ ] C#/GDScript bindings created and registered
- [ ] Documentation written (class reference in `doc/classes/` and wiki page: GDScript, C#, GDExtension)
- [ ] Test build on the current platform done (no errors or warnings)
- [ ] Tested in the test project (`res://<guide>/`: Example and Test) with a Mono build, in GDScript and in C#
```
<sub>[`truely/CONVENTIONS.md`, lines 226–230](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/truely/CONVENTIONS.md#L226-L230)</sub>
<!-- /embed -->
- Local green = build without errors or warnings, unit tests, Example and Test in both languages, `--doctool` without diff.
- **Keep the branch.** A feature with tasks: each task is squashed into the feature branch, the feature goes in with a merge commit. See [How the branches work](Agentic-AI-Workflow#how-the-branches-work). A small change without tasks is one squash:
```bash
gh pr create --base truely-godot-engine --head 03-feature-path-prefix-server --fill
gh pr merge --squash
```
- PR text follows the PR template: Changes, API, Tests, Measurements, Not in this PR.
- Comments in issues and PRs in first person, no prefixes like "(Owner, date)".

## Step 8: CI and release
- Pushes to feature branches and merges into `truely-godot-engine` start **no** CI.
- The full CI runs when `truely-godot-engine` goes to `truely-godot-engine-releases`: [How-To-Create-A-Release](How-To-Create-A-Release).
- Unsure about one platform? Start it by hand: `gh workflow run runner.yml --ref <branch>`.
- Before a batch release, run the pre-release subset on the batch branch: `gh workflow run runner.yml --ref <branch> -f pre-release=true` (static checks, syntax check and five builds).

## Watch out
- C# doesn't know the new class → glue not regenerated or assemblies not rebuilt.
- CI red on the release branch, green locally → a rule MSVC lets through; see `PIPELINE-CONVENTIONS.md`. Fix it **on the feature branch** and squash-merge again.
- Old changes come back twice when you work on a merged branch → first `git merge truely-godot-engine` into the feature branch.
- `--delete-branch` on merge → never; feature branches stay forever.
- No commits on `master`, no edits to `version.py`, no push to `upstream`.
- PR opened against `godotengine/godot` → check the *base repository*: it must be `TruelyMostWanted/truelymostwanted-godot-engine`.

## From GDScript, C# or GDExtension?
- Every bound API is usable from all three; that is the point of `_bind_methods()`. Each feature is tested in GDScript and C#, and the wiki shows C++ (GDExtension) too.

## Checklist
- [ ] Issue with template, labels, implementation plan, platforms.
- [ ] Branch `NN-type-name` from `truely-godot-engine`.
- [ ] Code by the conventions, hooks pass.
- [ ] Mono build, glue, assemblies, unit tests, doctool clean.
- [ ] Example and Test in GDScript and C#, result in the issue.
- [ ] XML, wiki, glossary.
- [ ] Five checks ticked, merged, branch kept.

See also: [How-To-Test-And-Check](How-To-Test-And-Check), [How-To-Update-Documentation](How-To-Update-Documentation), [How-To-Sync-With-Godot](How-To-Sync-With-Godot), [How-To-Create-A-Release](How-To-Create-A-Release)
