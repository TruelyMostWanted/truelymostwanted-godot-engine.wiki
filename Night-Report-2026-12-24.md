# Night report 2026-12-24: the eleven features of 0.4.0

State of 08:42.

**Of the eleven features only two are finished: #955 (merged) and #960 (closed). Nine are not merged.**

<!-- toc -->
**Contents**

1\. [1. Red, open, not tested](#1-red-open-not-tested)<br>
2\. [2. Screenshots next to the mockup](#2-screenshots-next-to-the-mockup)<br>
3\. [3. Decided without you](#3-decided-without-you)<br>
4\. [4. Measurements](#4-measurements)<br>
5\. [5. Pull requests](#5-pull-requests)<br>
6\. [Questions](#questions)
<!-- /toc -->

## 1. Red, open, not tested

Red:

- [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417) video transitions: 7 loudness checks fail on the own build of bf333262d3. The cause is only modelled, neither confirmed nor refuted.
- [#2729](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2729) tile statistics: REQ-22 is not met (part 4). A faster lookup and a fix of the Share column (#2991) are pushed (9913b24b0), neither built nor tested.
- [#1589](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589) audio commands: the last built state fails 1 unit test (REQ-9, JSON, INI, CSV). The fix (#2980) is pushed but was not built (3ce1967474); 0 of its 7 boxes are proven. The build order made it wait for #2729, whose build did not start.
- [#961](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/961) CollisionChunk3D: the long measurement is red on 1c15b321f7. With Godot Physics, `bake_to_gridmap_ratio` (REQ-21) is 18.277 instead of at most 1.5 (part 4). Each of its 5 rounds printed 2 console errors (`Object was freed or unreferenced while a signal is being emitted from it`). The cause is not known. Also the common lint is red for one pushed commit without a task number (see Questions).

State of the nine:

| Feature | State | Missing before the merge |
|---|---|---|
| #961 CollisionChunk3D | **red** (REQ-21); own build 1c15b321f7 green; headless 86 passed, 0 failed; windows dark, light, 200 %, example green | REQ-21 with Godot Physics; the console errors; box 9 of #2983; unit test for REQ-22; pictures against the mockup; proof (preview 26 of 31, not published) |
| #1239 EventPad | never built | base not merged in (all 15 worktree slots taken; the GLOSSARY conflict is prepared) |
| #1417 video transitions | **red**, bf333262d3 | the 7 checks |
| #1564 video playlists | never built (syntax check only) | build, 33 new unit tests never run, window checks |
| #1577 audio playlists | own build b61ceecfc6 green, 4 window runs green | #952 and #927 in the base, one merge conflict |
| #1589 audio commands | **red**, fix not built | build |
| #1602 video commands | never built (syntax check only) | build, #1589 |
| #1617 SQLite table rules | own build 66c89a53d2 green | playtest never run, #1616 first |
| #2729 tile statistics | **red**, newest commit not built | build, REQ-22, window runs, pictures against the mockup |

Outside the eleven, but in the way:

- #952 audio transitions (blocks #1417, #1564, #1577, #1589, #1602): own build 479f409acf green, headless playtests and windows dark, light, 200 % green. Nobody has looked at the pictures yet. Open: common build, REQ-22, REQ-24, REQ-42. Not merged.
- #927 AudioStreamPlayerServer (needed by #1577): own build 967e4a1cae green, unit test of #2978 green. Open: window check at 200 %, REQ-21, REQ-24, PR text, REQ-7 and REQ-8 after #952. Not merged.

Finished, with what is not tested:

- #955: 15 of 22 requirements proven, none red. **REQ-9, 14 to 17 and 20 were green only on the older commit 9c5d9c9b8c** (pad code the same, own build of 4f4c15c758 green). Not tested: guide step by step, C++ examples, real MIDI device, touch screen, unit tests in a release build.
- #960: closed 08:24, guide released. Not tested: playtest, web, mobile, Linux, macOS, C# in an export, building the quest graph by hand in the dock.

Not tested in all of them: no common build ran; web and other platforms.

## 2. Screenshots next to the mockup

Missing: no side by side pictures were collected for this report.

- #955: 12 of 14 compared, no mistake ([PR](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2954)), taken on the older commit.
- #1577: compared, one difference decided (no label "random order").
- #2729: not compared with the newest build.
- #952, #961: window pictures exist or were run, not compared.

## 3. Decided without you

`the AI (stand-in)`, each a row in the table of its feature:

Plan changes:

- #955: two limits are named on the class page of CallablePad (wrong values in a release game; a disabled lit pad that is switched off does not run `calls_when_off`).
- #1577: one player may play several playlists at once. The radio of the example has no label "random order".
- #961: the icon is the cube of the mockup with lightly filled faces.
- #2729: a Share value without the % sign counts as a bug against the mockup (#2991). The issue was closed by a script with 5 open boxes and is open again.

Behavior the class pages did not name:

- #955: a function may change the call list while its calls run (CallableButton read freed memory before).
- #1417: `transition_finished` comes after `play()` and a jump, not after `stop()`.
- #1589: setting the volume by hand ends a volume move; text files write `restart_track`.
- #1602: how `remote.csv` is read and written, Toggle uses no field, errors of `execute()`.
- #2729: flipped tiles are no row of their own; erased path exits are not counted.
- #960: the guide script now finds a too deep table in any order.

Build and tasks:

- #961: #2505 stays one commit of 965 lines (limit 800). #1617: #2536 stays one task with 822 lines.
- #1417: built by a team of two; lint exception for `VideoStreamTransition.Mode`.
- #1577: #2514 stays closed with one planned file unchanged; the example follows the mockup.
- #955, #1577: smaller layout questions of the example scenes.

`the AI`: build order, task cuts and names; the rows stand in the Decisions table of each feature.

## 4. Measurements

| What | Expected | Measured |
|---|---|---|
| #2729 REQ-22, count 160,000 cells, median of 7, quiet machine, editor build da4751fcf9 | 1.15 ms | 1.68 ms (+46 %), red |
| #955, 100,000 presses against CallableButton, editor build, Ryzen 9 9900X, in use | at most 1.2 times | 0.89 to 1.13 times |
| #1577, cut to `track_changed`, WASAPI (first sound not measured) | 25 ms to first sound | 6.9 ms, at most 13.8; not proven |
| #961, moving characters, merged against single walls (REQ-20, 21), Jolt / Godot Physics, median of 5 | at most 0.70 times | 0.618 / 0.377 times, met |
| #961 `bake_to_gridmap_ratio` (REQ-21), Jolt | at most 1.5 times | 0.332 times, met |
| #961 `bake_to_gridmap_ratio` (REQ-21), Godot Physics | at most 1.5 times | 18.277 times (17.782 to 18.709), red |
| #952 REQ-24 | missing | not proven |

#961 runs on the editor build 1c15b321f7; all its other limits are met. With Godot Physics the bake takes 14.74 ms (Jolt 14.34 ms), and the GridMap time it is divided by is 0.79 ms (Jolt 43.39 ms).

## 5. Pull requests

| Feature | Pull request | State | Lines added / removed |
|---|---|---|---|
| #955 | [#2954](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2954) | merged, 77c08dd96e | 950 / 7 |
| #960 | [test project 161](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/161) | merged into the test project; feature closed | missing |
| #961 | [#2961](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2961) | open | 5138 / 21 |
| #1239 | [#2976](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2976) | open | 6142 / 38 |
| #1417 | [#2962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2962) | open | 9916 / 233 |
| #1564 | [#2966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2966) | open | 17427 / 525 |
| #1577 | [#2963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2963) | open | 10870 / 156 |
| #1589 | [#2972](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2972) | open | 13014 / 169 |
| #1602 | [#2973](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2973) | open | 27528 / 609 |
| #1617 | [#2967](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2967) | open | 5352 / 814 |
| #2729 | [#2964](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2964) | open | 2262 / 3 |

Sizes of open pull requests include changes of features they are built on.

Also merged last night, outside the eleven: #926, #929, #2950.

## Questions

- May the frozen workflow diagram change where TEST RUN says "all unit tests"? Recommendation: yes.
- May the lint skip the one pushed commit 488b020feb (#2979, subject without a number)? Recommendation: yes, only this SHA. It loosens a check, so it was not decided by the AI.
