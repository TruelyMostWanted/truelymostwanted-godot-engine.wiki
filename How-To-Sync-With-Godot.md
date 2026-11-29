# How to sync with Godot

This fork follows [godotengine/godot](https://github.com/godotengine/godot). Syncing brings Godot's new commits into `master` and then into our engine branch. Do it often: small syncs mean small conflicts.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Branches and remotes](#branches-and-remotes)<br>
4\. [Step 1: Check what will happen](#step-1-check-what-will-happen)<br>
5\. [Step 2: Run the sync](#step-2-run-the-sync)<br>
6\. [Step 3: Resolve conflicts](#step-3-resolve-conflicts)<br>
7\. [Step 4: Keep the carried PRs up to date](#step-4-keep-the-carried-prs-up-to-date)<br>
8\. [Step 5: Update the Godot status](#step-5-update-the-godot-status)<br>
9\. [Why conflicts stay small](#why-conflicts-stay-small)<br>
10\. [Contributing a fix to Godot](#contributing-a-fix-to-godot)<br>
11\. [Watch out](#watch-out)<br>
12\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
13\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Check first: `./truely/merge-chain.ps1 -Check`.
2. Sync: `./truely/merge-chain.ps1 -Push` (Godot + the Godot PRs we carry), or `./truely/sync-upstream.ps1 -MergeIntoEngine -Push` (Godot only).
3. On a conflict: resolve, `git add`, `git commit --no-edit`, run the script again.
4. Godot moved to a new status (beta6, rc1, stable)? Update `truely/godot-status.txt`.
5. Build and run the tests before you push the result.

## Where the files go
| What | Where |
|---|---|
| Sync Godot only | [`truely/sync-upstream.ps1`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/sync-upstream.ps1) |
| Sync Godot and the carried PRs | [`truely/merge-chain.ps1`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/merge-chain.ps1) |
| Godot PRs we use before Godot merges them | [`truely/upstream-prs.tsv`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/upstream-prs.tsv) |
| Status of the Godot base (`rc1`, …) | [`truely/godot-status.txt`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/godot-status.txt) |
| Branch and remote rules | [`truely/README.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/README.md) |

## Branches and remotes
| Name | What it is |
|---|---|
| `upstream` | godotengine/godot. Fetch only, push is set to `DISABLED`. |
| `origin` | this fork. You push here. |
| `master` | a pure copy of `upstream/master`. **No own commits, ever.** Only fast-forwards. |
| `truely-godot-engine` | our engine. Gets `master`, the carried PR branches and the feature branches. |
| `195-feature-opus-audio`, … | carried Godot PRs, one branch per line of `upstream-prs.tsv`. |

## Step 1: Check what will happen
- `-Check` only fetches and probes the merges. It changes no branch.
```powershell
./truely/merge-chain.ps1 -Check
```
- Each step prints "merges cleanly", "already in truely-godot-engine" or the files that would conflict.

## Step 2: Run the sync
- `merge-chain.ps1` runs the whole chain, top to bottom:
  1. fetch `origin` and `upstream`
  2. `master` ← `upstream/master` (fast-forward only)
  3. `truely-godot-engine` ← `master`
  4. per line of `upstream-prs.tsv`: branch ← PR head on Godot, then `truely-godot-engine` ← branch
  5. with `-Push`: push everything to `origin` (never forced)
```powershell
./truely/merge-chain.ps1 -Push
```
- Need only Godot, without the carried PRs? `sync-upstream.ps1` does steps 1–3 (and 5).
- Both scripts stop at once if `master` has own commits:
<!-- embed: truely/sync-upstream.ps1#L40-L43 -->
```powershell
$ahead = [int](git rev-list --count upstream/master..master)
if ($ahead -gt 0) {
    throw "master hat $ahead eigene Commits, die nicht in upstream sind. master muss eine reine Kopie von upstream bleiben - verschiebe die Commits auf einen Feature-Branch."
}
```
<sub>[`truely/sync-upstream.ps1`, lines 40–43](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/truely/sync-upstream.ps1#L40-L43)</sub>
<!-- /embed -->

## Step 3: Resolve conflicts
- The script stops at the first conflict and tells you the worktree.
- Open the files, keep **both** sides: Godot's new code and our lines.
- Then `git add <files>` and `git commit --no-edit`, and run the script again. Finished steps are no-ops.
- `git rerere` is on: a conflict you solved once is solved the same way next time.
<!-- embed: truely/sync-upstream.ps1#L87-L93 -->
```powershell
& git merge master --no-edit
if ($LASTEXITCODE -ne 0) {
    Write-Host ''
    Write-Host "Merge-Konflikte in $engineDir. Loesen, dann 'git add <dateien>' und 'git commit --no-edit'." -ForegroundColor Yellow
    Write-Host '(rerere ist aktiv: einmal geloeste Konflikte werden beim naechsten Mal automatisch wiederverwendet.)' -ForegroundColor Yellow
    $switchedBack = $null   # nicht wegwechseln, solange der Merge offen ist
    exit 1
```
<sub>[`truely/sync-upstream.ps1`, lines 87–93](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/truely/sync-upstream.ps1#L87-L93)</sub>
<!-- /embed -->
- Build the editor and run the unit tests before you push. A clean merge can still break the build.

## Step 4: Keep the carried PRs up to date
- One line per Godot PR: branch, PR number, our issue, title. A PR built on another one comes after it.
<!-- embed: truely/upstream-prs.tsv -->
```
# Upstream pull requests carried in truely-godot-engine until Godot merges them.
# merge-chain.ps1 updates each branch from refs/pull/<pr>/head and merges it into
# truely-godot-engine, top to bottom. Order matters: a PR based on another comes after it.
# Remove a line once the PR is merged upstream (master then brings it in).
# branch    pr  issue   title
195-feature-opus-audio  117921  195 Opus audio files
196-feature-webm-video  119299  196 WebM video (VP9), based on 117921
```
<sub>[`truely/upstream-prs.tsv`, whole file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/truely/upstream-prs.tsv)</sub>
<!-- /embed -->
- If Godot merges the PR, delete its line. `master` brings it in from then on.
- If the PR author rebased, the script records a merge commit on our branch. It never force-pushes.

## Step 5: Update the Godot status
- The release name uses the status of the Godot base. The script reminds you at the end:
<!-- embed: truely/merge-chain.ps1#L171-L173 -->
```powershell
$statusFile = Join-Path $Root 'truely/godot-status.txt'
$status = if (Test-Path $statusFile) { (Get-Content $statusFile -TotalCount 1).Trim() } else { '(missing)' }
Write-Host "Reminder: truely/godot-status.txt says '$status'. If Godot moved to a new status (e.g. beta6, rc1, stable), update it." -ForegroundColor Yellow
```
<sub>[`truely/merge-chain.ps1`, lines 171–173](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/truely/merge-chain.ps1#L171-L173)</sub>
<!-- /embed -->
- **Never change `version.py`.** It is Godot's file; any edit conflicts on every sync. Our own version lives in `truely/version.txt`.

## Why conflicts stay small
- **Own files first.** New classes go in new files (`scene/gui/data_grid.cpp`), not into Godot's files.
- **One line in Godot's files**, with a `// Fork:` comment and the issue. You see at once what is ours when a conflict shows up there:
<!-- embed: scene/register_scene_types.cpp#L645-L646 -->
```cpp
GDREGISTER_CLASS(SubtitleLabel); // Fork: subtitle display (#324).
GDREGISTER_CLASS(DataGrid); // Fork: virtualized table control (#479).
```
<sub>[`scene/register_scene_types.cpp`, lines 645–646](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/register_scene_types.cpp#L645-L646)</sub>
<!-- /embed -->
- Bigger hooks become one call into our file, like the editor theme:
<!-- embed: editor/themes/editor_theme_manager.cpp#L236 -->
```cpp
EditorDataGrid::populate_editor_theme(theme); // Fork: DataGrid looks like Tree (#479).
```
<sub>[`editor/themes/editor_theme_manager.cpp`, line 236](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/themes/editor_theme_manager.cpp#L236)</sub>
<!-- /embed -->

## Contributing a fix to Godot
- PR branches for Godot start from `master`, never from `truely-godot-engine`. Otherwise the PR drags all our features along.
```powershell
git switch -c my-fix master
git push -u origin my-fix
gh pr create --repo godotengine/godot --base master
git switch truely-godot-engine; git merge my-fix   # use it here right away
```
- Only on explicit request. Check the *base repository* before you submit.
- Godot asks for changes? Rebase the PR branch on `upstream/master` and `git push --force-with-lease`.

## Watch out
- "master has N own commits" → someone committed on `master`. Move the commits to a feature branch, reset `master` to `upstream/master`.
- "is not checked out in any worktree" → `git switch truely-godot-engine` (or open its worktree) and run again.
- "Worktree … has uncommitted changes" → commit or stash first.
- Old version string in the build after a status change → build without the SCons cache.
- Feature branches are not touched by the sync. They get the new state when they merge into `truely-godot-engine`.

## From GDScript, C# or GDExtension?
- Not relevant: syncing is git work. After a sync, rebuild the editor, the C# glue and the assemblies, so the test project sees Godot's new API.

## Checklist
- [ ] `merge-chain.ps1 -Check` read.
- [ ] Sync run, conflicts resolved keeping both sides.
- [ ] Editor builds, unit tests pass.
- [ ] Merged PR lines removed from `upstream-prs.tsv`.
- [ ] `godot-status.txt` matches Godot's status; `version.py` untouched.
- [ ] Pushed with `-Push` (or by hand), nothing forced.

See also: [How-To-Develop-A-Feature](How-To-Develop-A-Feature), [How-To-Create-A-Release](How-To-Create-A-Release), [How-To-Test-And-Check](How-To-Test-And-Check)
