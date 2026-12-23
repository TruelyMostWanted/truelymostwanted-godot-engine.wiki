# Current Report

**Last update: 2026-12-23 13:58.** Red first. The development run Truely0.4.0-Dev1 is red on GitHub, the proof for its fix is open. Eleven features are merged: nine from builds 1 and 2, and now [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) and [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963). A new common build runs with [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920), [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942), [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316), [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) and the fix [#2662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662) for [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953). The development run Truely0.4.0-Dev2 is waiting. Next are [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948), [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) and [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786), and [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916) is being written.

This dashboard shows how far version 0.4.0 is, what runs now and what needs your decision.

| Key number | Now |
|---|---|
| Features merged this night (since 2026-12-23 04:00) | `███████░░░` 11 / 15 (goal: 15 to 20 by 2026-12-23 12:00) |
| Features of version 0.4.0 merged | 13 of 58 |
| Features in work | 22 |
| Features waiting for a build | 3 |
| Red pull requests and red builds | 0 |
| Waiting for you | [6](#needs-you) |

[Needs you](#needs-you) · [Now running](#now-running) · [Builds](#builds) · [Timeline of the night](#timeline-of-the-night) · [Features](#features) · [Red or not tested](#red-or-not-tested) · [Decided by the AI](#decided-by-the-ai) · [Symbols](#symbols) · [How this page is made](#how-this-page-is-made)

---

<!-- toc -->
**Contents**

1\. [Needs you](#needs-you)<br>
2\. [Now running](#now-running)<br>
3\. [Builds](#builds)<br>
4\. [Timeline of the night](#timeline-of-the-night)<br>
5\. [Features](#features)<br>
&emsp;5.1\. [In the builds and in work tonight](#in-the-builds-and-in-work-tonight)<br>
&emsp;5.2\. [Other features in work](#other-features-in-work)<br>
&emsp;5.3\. [Merged](#merged)<br>
&emsp;5.4\. [Not started](#not-started)<br>
6\. [Red or not tested](#red-or-not-tested)<br>
7\. [Decided by the AI](#decided-by-the-ai)<br>
&emsp;7.1\. [#1551 Add an ApplicationParameterServer to read the start parameters](#1551-add-an-applicationparameterserver-to-read-the-start-parameters)<br>
&emsp;7.2\. [#920 Add DateTime Datatype and DateTimePicker Control](#920-add-datetime-datatype-and-datetimepicker-control)<br>
&emsp;7.3\. [#951 Support streaming a video into a DrawableTexture2D](#951-support-streaming-a-video-into-a-drawabletexture2d)<br>
&emsp;7.4\. [#932 Draw thousands of Y-sorted sprites with one node](#932-draw-thousands-of-y-sorted-sprites-with-one-node)<br>
&emsp;7.5\. [#961 Add CollisionChunk3D for merged static colliders](#961-add-collisionchunk3d-for-merged-static-colliders)<br>
&emsp;7.6\. [#936 Support OpenStreetMap data and map nodes](#936-support-openstreetmap-data-and-map-nodes)<br>
&emsp;7.7\. [#937 Add charts that show data in a running game](#937-add-charts-that-show-data-in-a-running-game)<br>
&emsp;7.8\. [#1564 Add VideoStreamPlaylist for videos that play one after the other](#1564-add-videostreamplaylist-for-videos-that-play-one-after-the-other)<br>
&emsp;7.9\. [#955 Add a CallablePad that calls functions](#955-add-a-callablepad-that-calls-functions)<br>
&emsp;7.10\. [#1239 Add an EventPad that sends events](#1239-add-an-eventpad-that-sends-events)<br>
&emsp;7.11\. [#963 Support transition screens from tweens](#963-support-transition-screens-from-tweens)<br>
&emsp;7.12\. [#797 Add queue and heap methods to Array](#797-add-queue-and-heap-methods-to-array)<br>
&emsp;7.13\. [#942 Add a Stopwatch class for performance measurement](#942-add-a-stopwatch-class-for-performance-measurement)<br>
8\. [Symbols](#symbols)<br>
9\. [How this page is made](#how-this-page-is-made)
<!-- /toc -->

## Needs you

- [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551): the command line in the window starts with the full path of the engine, the mockup shows only `godot`. Recommendation: the full path, only then a copied line works. Built like that
- [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551): the tooltip says only "Run Current Scene" adds `--scene`, but "Run Project" does too. Recommendation: name both. Built like that
- [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551): a program in front (`prime-run %command%`) starts the game. "Stop" ends only that program. Recommendation: say so in the guide
- [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316): when the slider is locked, the mockup shows the part between the handles paler, but the planned theme items have nothing for it. Recommendation: only the handles get pale, as in `HSlider`. Built like that
- [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963): should step 5 of the guide show how to end the pause when a transition is refused? Recommendation: yes. It holds nothing back
- [#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945) (64 collision layers) waits for APPROVE FEATURE. It is not built before. Approve here: [APPROVE FEATURE #1102](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1102)

## Now running

| What | Since | State |
|---|---|---|
| Common build 3: [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920), [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942), [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316), [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551), [#2662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662) | 2026-12-23 13:46 | running |

## Builds

| Build | Features | Started | Ended | Result |
|---|---|---|---|---|
| 1, tested | [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921), [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922), [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923), [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951), [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116) | 2026-12-23 04:15 | 2026-12-23 08:17 | [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921) [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116) merged, [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) waits |
| 2, tested | [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925), [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944), [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948), [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949), [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950), [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951), [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) | 2026-12-23 08:43 | 2026-12-23 11:30 | [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925) [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949) [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) merged after a short build of their own, [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) and [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) go into build 3 |
| 3 | [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797), [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920), [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942), [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) | 2026-12-23 12:00 | 2026-12-23 13:46 | [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) merged, [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) and [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) taken out red, both fixed since then (not tested yet) |
| 3 | [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920), [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942), [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316), [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551), [#2662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662) | 2026-12-23 13:46 | - | - |

---

## Timeline of the night

Since 2026-12-23 04:00, the newest first.

- 2026-12-23 13:56: Merged: [PR #2703 - Add Parquet to the data files of the editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2703)
- 2026-12-23 13:56: Task closed: [#2266 PERFORMANCE ⚡ Measure the speed of queues and heaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2266)
- 2026-12-23 13:56: Task closed: [#2226 Add Parquet to the data files of the editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2226)
- 2026-12-23 13:56: The wiki pages of [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) and [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) are published, with their pictures and ticked boxes
- 2026-12-23 13:56: The new build is compiled. One compiler warning in the tests of [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316) would be red on GitHub. The tests are running
- 2026-12-23 13:49: Merged: [PR #2702 - Use std_size in the test of the API dump](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2702)
- 2026-12-23 13:49: The fix [#2701](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2701) for the red development run is merged. The next run has to prove it
- 2026-12-23 13:49: The development run Truely0.4.0-Dev2 with [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797), [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) and [#2701](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2701) is queued
- 2026-12-23 13:47: Merged: [PR #2700 - Extend DataTableReader and DataTableView with Parquet files](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2700)
- 2026-12-23 13:47: Task closed: [#2225 Extend DataTableReader and DataTableView with Parquet files](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2225)
- 2026-12-23 13:46: Merged: [PR #2699 - Run transition screens as a step of a Tween](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2699)
- 2026-12-23 13:46: Feature merged: [#963 Support transition screens from tweens](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963)
- 2026-12-23 13:46: [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) and [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) are merged. [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) and [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) were taken out of this build because they were red
- 2026-12-23 13:46: The next common build has started with [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920), [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942), [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316), [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) and [#2662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662)
- 2026-12-23 13:46: Common build 3 started ([#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316) [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) [#2662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662))
- 2026-12-23 13:46: Common build 3 ended: [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) merged, [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) and [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) taken out red, both fixed since then (not tested yet)
- 2026-12-23 13:45: Merged: [PR #2698 - Gray out the elapsed time of a Stopwatch in the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2698)
- 2026-12-23 13:45: Merged: [PR #2697 - Add queue and heap methods to Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2697)
- 2026-12-23 13:45: Task closed: [#2693 BUGFIX 🔨 Gray out the elapsed time of a Stopwatch in the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2693)
- 2026-12-23 13:45: Feature merged: [#797 Add queue and heap methods to Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797)
- 2026-12-23 13:45: The red point of [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) is fixed: the elapsed time is grayed out in the debugger ([#2693](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2693)). Not tested yet
- 2026-12-23 13:43: Task closed: [#2694 BUGFIX 🔨 Fix the red unit tests and the low window of DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2694)
- 2026-12-23 13:42: Merged: [PR #2696 - Fix the red unit tests and the low window of DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2696)
- 2026-12-23 13:42: Merged: [PR #2695 - Add ParquetDeserializer with background loading](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2695)
- 2026-12-23 13:42: Task closed: [#2224 Add ParquetDeserializer with background loading](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2224)
- 2026-12-23 13:42: The red unit tests and the low window of [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) are fixed ([#2694](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2694)). Not tested yet
- 2026-12-23 13:34: Merged: [PR #2692 - Make the DateTimePicker smaller and the picked day clear](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2692)
- 2026-12-23 13:34: Task closed: [#2688 Make the DateTimePicker smaller and the picked day visible](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2688)
- 2026-12-23 13:34: The TimeSpan and DateTime pickers have a smaller design ([#2687](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2687), [#2688](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2688)). Written, not tested
- 2026-12-23 13:32: Merged: [PR #2691 - Add ParquetSerializer with background saving](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2691)
- 2026-12-23 13:32: Task closed: [#2223 Add ParquetSerializer with background saving](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2223)
- 2026-12-23 13:31: Merged: [PR #2690 - Add table values to DataMapper and Parquet requests in pieces](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2690)
- 2026-12-23 13:25: Task closed: [#2687 Make the TimeSpanPicker smaller and calmer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2687)
- 2026-12-23 13:24: Merged: [PR #2689 - Make the TimeSpanPicker smaller and its minus clear](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2689)
- 2026-12-23 13:17: The development run Truely0.4.0-Dev1 is red: std_size is not used in one test, so it does not compile on Linux
- 2026-12-23 13:16: GitHub cleanup is done: 1388 old artifacts and 23 caches were to be deleted, two of them were already gone
- 2026-12-23 13:15: Merged: [PR #2686 - Fix the findings of the second look at Shared Tile Cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2686)
- 2026-12-23 13:15: Task closed: [#2685 BUGFIX 🔨 Fix the findings of the second look at Shared Tile Cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2685)
- 2026-12-23 13:15: [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786) is complete, with the findings of the second look fixed. It waits for a build
- 2026-12-23 13:08: The development run Truely0.4.0-Dev1 has started
- 2026-12-23 13:07: The development pipeline is merged, and every run on GitHub Actions has a name ([#2680](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2680))
- 2026-12-23 13:04: Merged: [PR #2683 - Bring back the cells of several layers after Paste Properties](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2683)
- 2026-12-23 13:04: Task closed: [#2679 BUGFIX 🔨 Keep the painted cells of several layers when shared cells are pasted](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2679)
- 2026-12-23 12:58: Merged: [PR #2682 - Add the example level with walls, shadow and minimap](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2682)
- 2026-12-23 12:58: Task closed: [#1773 Add the example level with walls, shadow and minimap](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1773)
- 2026-12-23 12:55: Merged: [PR #2681 - Add the project checks and the measurement of shared cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2681)
- 2026-12-23 12:55: Task closed: [#1769 Add the project checks and the measurement of shared cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1769)
- 2026-12-23 12:41: Merged: [PR #2678 - Add the shared cells note to the TileMap editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2678)
- 2026-12-23 12:41: Task closed: [#1765 Add the shared cells note to the TileMap editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1765)
- 2026-12-23 12:34: Merged: [PR #2677 - Let stock godot-cpp compile against the API dump again](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2677)
- 2026-12-23 12:34: Task closed: [#2639 BUGFIX 🔨 Let stock godot-cpp compile against the API dump again](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2639)
- 2026-12-23 12:34: [#2639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2639) is merged: the usual godot-cpp compiles against this engine again, a test extension uses `TimeSpan` through `Variant`. 3794 unit tests green. Only tested on Windows
- 2026-12-23 12:30: Merged: [PR #2676 - Keep the painted cells when shared cells are dropped or pasted](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2676)
- 2026-12-23 12:30: Task closed: [#2348 BUGFIX 🔨 Keep the painted cells when shared cells are dropped or pasted](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2348)
- 2026-12-23 12:27: Merged: [PR #2675 - Add --user-dir to the engine parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2675)
- 2026-12-23 12:27: Task closed: [#2671 Add --user-dir to the engine parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2671)
- 2026-12-23 12:26: Merged: [PR #2674 - Fix shared tile cells and exits in inherited levels](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2674)
- 2026-12-23 12:26: Task closed: [#2672 BUGFIX 🔨 Remove the compiler warnings of the DateTimePicker test](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2672)
- 2026-12-23 12:26: Task closed: [#2323 BUGFIX 🔨 Fix shared tile cells and exits in inherited levels](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2323)
- 2026-12-23 12:25: Merged: [PR #2673 - Remove the compiler warnings of the DateTimePicker test](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2673)
- 2026-12-23 12:20: Work on [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786) goes on while the pipeline runs
- 2026-12-23 12:20: The GDExtension error of `TimeSpan` goes first: [#2639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2639) gets a build of its own and is merged before build 3a
- 2026-12-23 12:20: From now on only Windows with .NET is built on the PC. Everything else is tested on GitHub Actions, as you decided. The full pipeline runs for the state with the nine merged features
- 2026-12-23 12:00: [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) learns the new start parameter `--user-dir` of [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949) ([#2671](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2671))
- 2026-12-23 12:00: The wiki pages of [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925), [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944), [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949), [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) and [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) are published, with five screenshots
- 2026-12-23 12:00: Common build 3 started ([#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963))
- 2026-12-23 12:00: Build 3a has started. Ten parts were too many for one build, one red part would hold back all others
- 2026-12-23 11:54: Merged: [PR #2670 - Optimize the search for class names before a run](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2670)
- 2026-12-23 11:54: Task closed: [#2661 Optimize the search for class names before a run](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2661)
- 2026-12-23 11:54: Task closed: [#2644 PERFORMANCE ⚡ Measure the time to write a video picture into a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2644)
- 2026-12-23 11:54: [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925), [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949), [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953), [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) and [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) are merged. The short build before: 3791 unit tests green, none red, all checks in GDScript and C# green
- 2026-12-23 11:54: The fixes [#2659](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2659) for [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) and [#2662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662) for [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) are in their feature branches, [#2661](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2661) for [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) is written. None of them has run yet, build 3 tests them
- 2026-12-23 11:51: Merged: [PR #2669 - Report background, focus and window changes on all platforms](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2669)
- 2026-12-23 11:51: Task closed: [#2662 BUGFIX 🔨 Fix gamepad A and the blurry big icon of the mute button](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662)
- 2026-12-23 11:51: Feature merged: [#944 Report background, focus and window changes on all platforms](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944)
- 2026-12-23 11:50: Merged: [PR #2668 - Fix gamepad A and the blurry big icon of the mute button](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2668)
- 2026-12-23 11:49: Merged: [PR #2667 - Support streaming a video into a DrawableTexture2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2667)
- 2026-12-23 11:49: Merged: [PR #2666 - Add a mute button node for games](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2666)
- 2026-12-23 11:49: Merged: [PR #2665 - Fix the missing warning of an encrypted read in C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2665)
- 2026-12-23 11:49: Merged: [PR #2664 - Add a start parameter to choose the user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2664)
- 2026-12-23 11:49: Task closed: [#2659 BUGFIX 🔨 Fix the missing warning of an encrypted read in C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2659)
- 2026-12-23 11:49: Feature merged: [#953 Add a mute button node for games](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953)
- 2026-12-23 11:49: Feature merged: [#951 Support streaming a video into a DrawableTexture2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)
- 2026-12-23 11:49: Feature merged: [#949 Add a start parameter to choose the user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949)
- 2026-12-23 11:48: Merged: [PR #2663 - Save and load HTTP responses as resources](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2663)
- 2026-12-23 11:48: Feature merged: [#925 Save and load HTTP responses as resources](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925)
- 2026-12-23 11:36: Three fixes have their issues: [#2659](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2659) for the missing warning of [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948), [#2661](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2661) for the search time of [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) (measured in [#2660](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2660)), [#2662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662) for gamepad A of [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953). They go into build 3
- 2026-12-23 11:36: The short build of the five green features [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925), [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944), [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949), [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) and [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) has started
- 2026-12-23 11:30: [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) is red: a real export with C# shows 14 of 15 warnings. [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) is red: too slow
- 2026-12-23 11:30: Common build 2 ended: [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925) [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949) [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) merged after a short build of their own, [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) and [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) go into build 3
- 2026-12-23 11:30: Build 2 is tested: 3808 unit tests green, in the release template 3288 green. [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925), [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944), [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949), [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) and [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) are green
- 2026-12-23 11:23: All findings of the second looks at [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316) ([#2652](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2652)), [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) ([#2654](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2654)) and [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) ([#2655](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2655), 15 findings) are fixed. All seven parts of build 3 are written, nothing of them has run yet
- 2026-12-23 11:22: Merged: [PR #2658 - Fix the findings of the second look at DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2658)
- 2026-12-23 11:22: Merged: [PR #2657 - Fix the findings of the second look at the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2657)
- 2026-12-23 11:22: Task closed: [#2655 BUGFIX 🔨 Fix the findings of the second look at the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2655)
- 2026-12-23 11:22: Task closed: [#2654 BUGFIX 🔨 Fix the findings of the second look at DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2654)
- 2026-12-23 11:14: Merged: [PR #2656 - Fix the findings of the second look at the range slider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2656)
- 2026-12-23 11:14: Task closed: [#2652 BUGFIX 🔨 Fix the findings of the second look at the range slider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2652)
- 2026-12-23 10:41: [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) is fast enough now, in all 15 runs. [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) is still too slow in all 3 runs, it gets a task of its own
- 2026-12-23 10:31: [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) is written, with its example project ([#2475](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2475), [#2476](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2476)). Nothing of it has run yet. The second look has started
- 2026-12-23 10:31: Second look at [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) is complete: 21 findings, 3 of them major. They are fixed in [#2654](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2654) before build 3
- 2026-12-23 09:46: [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950): collecting the class names of 5000 scripts takes 1.487 s, at most 1 s was planned. It is measured again
- 2026-12-23 09:45: Merged: [PR #2653 - Extend Run Instances with the parameters of the chosen game](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2653)
- 2026-12-23 09:45: Task closed: [#2475 Extend Run Instances with the parameters of the chosen game](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2475)
- 2026-12-23 09:44: Build 2: the playtests of [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925), [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944), [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949), [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) and [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) are green
- 2026-12-23 09:42: [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) and [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316) are written, with their example projects ([#2433](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2433), [#2434](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2434), [#2463](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2463)). Nothing of it has run yet
- 2026-12-23 09:42: [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551): the command line can be written from the parameters ([#2474](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2474))
- 2026-12-23 09:42: Second look at [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920), first half (the type, C#, the checks): 10 findings, 2 of them major. The second half (calendar, dialog, inspector) is being read
- 2026-12-23 09:42: Second look at [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316) done: 10 findings, 3 of them bugs. They are fixed in [#2652](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2652) before build 3
- 2026-12-23 09:33: Merged: [PR #2651 - Add the formatting of the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2651)
- 2026-12-23 09:33: Task closed: [#2474 Add the formatting of the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2474)
- 2026-12-23 09:32: Build 2: 3808 unit tests and the checks of all seven features are green, none red
- 2026-12-23 09:18: Task closed: [#2433 Add the DateTime row of the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2433)
- 2026-12-23 09:18: [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951): the video fills the texture once instead of twice ([#2645](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2645)). Build 2 measures whether it is fast enough now
- 2026-12-23 09:18: [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551): the server for the start parameters is written ([#2473](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2473))
- 2026-12-23 09:18: The fixes of build 2 are in their feature branches: [#2641](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2641) for [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) and [#2642](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2642) for [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953). Not tested yet
- 2026-12-23 09:18: Build 2 goes on: compiled again with the fixes and with [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)
- 2026-12-23 09:17: Merged: [PR #2650 - Add the DateTime row of the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2650)
- 2026-12-23 09:17: Merged: [PR #2649 - Fix the test setup of the AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2649)
- 2026-12-23 09:17: Task closed: [#2642 BUGFIX 🔨 Fix the test setup of the AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2642)
- 2026-12-23 09:16: Merged: [PR #2648 - Optimize writing a video picture into a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2648)
- 2026-12-23 09:16: Task closed: [#2645 Optimize writing a video picture into a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2645)
- 2026-12-23 09:15: Merged: [PR #2647 - Add ApplicationParameterServer and ApplicationParameter](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2647)
- 2026-12-23 09:15: Task closed: [#2641 BUGFIX 🔨 Fix the class list that a mounted pack brings back](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2641)
- 2026-12-23 09:15: Task closed: [#2473 Add ApplicationParameterServer and ApplicationParameter](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2473)
- 2026-12-23 09:14: Merged: [PR #2646 - Fix the class list that a mounted pack brings back](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2646)
- 2026-12-23 09:10: Merged: [PR #2643 - Extend RangeSlider with keys, gamepad and screen reader](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2643)
- 2026-12-23 09:10: Task closed: [#2462 Extend RangeSlider with keys, gamepad and screen reader](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2462)
- 2026-12-23 09:10: [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316): keys, gamepad and screen reader of the range slider are in the feature branch ([#2462](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2462)). Only the example project is left
- 2026-12-23 09:10: The fixes of build 2 have started: [#2641](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2641) for [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) and [#2642](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2642) for [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953). Work on [#2433](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2433) of [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) and [#2473](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2473) of [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) goes on
- 2026-12-23 09:05: Build 2: the checks in GDScript and C# are done. [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925), [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944), [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) and [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949) are green so far, playtests and exports follow. [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) has one real bug and [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) a wrong test setup, both get a fix
- 2026-12-23 08:58: Merged: [PR #2640 - Add the DateTimeDialog window](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2640)
- 2026-12-23 08:58: Task closed: [#2432 Add the DateTimeDialog window](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2432)
- 2026-12-23 08:58: [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920): the DateTimeDialog is written ([#2432](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2432)), two tasks are left
- 2026-12-23 08:57: Build 2 is compiled. 18 of 3788 unit tests are red: 4 of [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) and 14 of [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953). The other four features are green so far, the checks run
- 2026-12-23 08:55: Work on [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) (start parameters) started. The fix of the GDExtension error ([#2639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2639)) is written, build 3 has to prove it
- 2026-12-23 08:55: The guides, class pages and test projects of [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921), [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922), [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) and [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116) are published, proven boxes are ticked. What is still open stands in each feature
- 2026-12-23 08:54: Task closed: [#2407 BUGFIX 🔨 Stop an endless chain of events in the event bus](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2407)
- 2026-12-23 08:54: Task closed: [#2390 PLAYTEST 🎮 Test the whole feature: Add a SceneNotificationServer to send notifications to nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2390)
- 2026-12-23 08:53: Task closed: [#2391 BUGFIX 🔨 Fix the findings of the validation of node tags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2391)
- 2026-12-23 08:53: Task closed: [#2364 PLAYTEST 🎮 Test the whole feature: Add an event bus for broadcast events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2364)
- 2026-12-23 08:45: Task closed: [#2461 Add RangeSlider, HRangeSlider and VRangeSlider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2461)
- 2026-12-23 08:45: [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316): the range slider itself is written ([#2461](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2461)). Keys, gamepad and screen reader come next
- 2026-12-23 08:45: The GDExtension error has a solution: the API dump leaves out the new types, extensions use `TimeSpan` through `Variant`. It is built in [#2639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2639)
- 2026-12-23 08:44: Merged: [PR #2638 - Add RangeSlider, HRangeSlider and VRangeSlider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2638)
- 2026-12-23 08:43: Common build 2 started ([#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925) [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949) [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953))
- 2026-12-23 08:43: Build 2 started with six features, on the base with the four merged ones
- 2026-12-23 08:40: Merged: [PR #2637 - Add the SceneNotificationServer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2637)
- 2026-12-23 08:40: Feature merged: [#1116 Add a SceneNotificationServer to send notifications to nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116)
- 2026-12-23 08:40: [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921) (EventServer) and [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116) (SceneNotificationServer) are merged. The base is the tested tree plus the fixed test file
- 2026-12-23 08:38: Merged: [PR #2636 - Add the EventServer for broadcast events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2636)
- 2026-12-23 08:38: Feature merged: [#921 Add an event bus for broadcast events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921)
- 2026-12-23 08:37: Merged: [PR #2635 - Add the DateTimePickerButton control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2635)
- 2026-12-23 08:37: Merged: [PR #2634 - Fix two tests of the event bus in a release template](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2634)
- 2026-12-23 08:37: Task closed: [#2631 BUGFIX 🔨 Fix two tests of the event bus in a release template](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2631)
- 2026-12-23 08:37: Task closed: [#2431 Add the DateTimePickerButton control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2431)
- 2026-12-23 08:37: [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920): the DateTimePicker, its AM/PM, Now and Clear buttons and the DateTimePickerButton are written ([#2430](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2430), [#2624](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2624), [#2431](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2431))
- 2026-12-23 08:26: Merged: [PR #2633 - Add specific errors to the Error enum](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2633)
- 2026-12-23 08:26: Feature merged: [#923 Add more specific values to the Error enum](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)
- 2026-12-23 08:26: [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922) (node tags) and [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) (specific errors) are merged. Both issues stay open until their last sub-issues are done
- 2026-12-23 08:25: Merged: [PR #2632 - Add node tags, a tag bitmask for nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2632)
- 2026-12-23 08:25: Feature merged: [#922 Add a tag bitmask for nodes next to string groups](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)
- 2026-12-23 08:23: Merged: [PR #2630 - Add Interval, a control base with two values in order](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2630)
- 2026-12-23 08:23: Task closed: [#2623 BUGFIX 🔨 Fix the findings of the code review of Stopwatch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2623)
- 2026-12-23 08:23: Task closed: [#2460 Add Interval](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2460)
- 2026-12-23 08:22: Merged: [PR #2629 - Fix the findings of the code review of Stopwatch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2629)
- 2026-12-23 08:22: Merged: [PR #2628 - Add AM/PM, Now and Clear to the DateTimePicker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2628)
- 2026-12-23 08:22: Task closed: [#2625 BUGFIX 🔨 Fix the findings of the code review of tween transitions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2625)
- 2026-12-23 08:22: Task closed: [#2624 Add AM/PM, Now and Clear to the DateTimePicker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2624)
- 2026-12-23 08:21: Merged: [PR #2627 - Fix the findings of the code review of tween transitions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2627)
- 2026-12-23 08:19: Task closed: [#2430 Add the DateTimePicker control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2430)
- 2026-12-23 08:18: Merged: [PR #2626 - Add the DateTimePicker control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2626)
- 2026-12-23 08:17: Common build 1 ended: [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921) [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116) merged, [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) waits
- 2026-12-23 08:17: Build 1 without [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) and [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951): 3708 unit tests green, none red. In the release template 3199 of 3201 are green, the two red ones belong to [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921) and are wrong tests, fixed in [#2631](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2631)
- 2026-12-23 07:55: [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951): memory is fine. Copying a 1080p picture takes 0.031 to 0.038 ms, at most 0.03 was planned, so it waits
- 2026-12-23 07:17: Second look at [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) done: 7 findings, one bug, in the example project. They are fixed in [#2625](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2625) before build 3
- 2026-12-23 07:15: [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116): the flood test was repeated three times, nothing is lost, the requirement is met
- 2026-12-23 07:09: The findings of the second look at [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) are fixed in [#2623](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2623). Not compiled yet
- 2026-12-23 06:58: Task [#2430](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2430) of [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) is split, the second half is [#2624](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2624). Work on [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) goes on
- 2026-12-23 06:58: Pause is over. Started: the rest of build 1, the search for the godot-cpp error of [#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966), the review findings of [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942), the split of task [#2430](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2430) of [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920)
- 2026-12-23 05:28: Build 1: compiled, 3755 unit tests green, none red, checks and playtests done. Template tests and repeated measurements follow after the pause
- 2026-12-23 05:18: Pause of the usage limit until 06:56. Build 1 finishes its running step
- 2026-12-23 05:04: Build 2 is ready: all findings of the second looks are fixed. It starts after build 1
- 2026-12-23 05:02: Merged: [PR #2622 - Add the calendar page of the DateTimePicker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2622)
- 2026-12-23 05:02: Merged: [PR #2621 - Fix the findings of the code review of AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2621)
- 2026-12-23 05:02: Task closed: [#2619 BUGFIX 🔨 Fix the findings of the code review of AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2619)
- 2026-12-23 05:02: Task closed: [#2428 Add the calendar page of the DateTimePicker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2428)
- 2026-12-23 05:01: [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) has its new method names in the code and in the test project. It is tested again in build 3
- 2026-12-23 05:00: Task closed: [#2617 Adjust the checks and examples of Array to the new names](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2617)
- 2026-12-23 04:59: Task closed: [#2616 Adjust the names of the queue and priority methods of Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2616)
- 2026-12-23 04:58: Merged: [PR #2620 - Name the queue and priority methods of Array after what they do](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2620)
- 2026-12-23 04:58: Second look at [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) done: 7 small findings. The findings of [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) are fixed
- 2026-12-23 04:54: Merged: [PR #2618 - Fix the findings of the code review of the missing export files](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2618)
- 2026-12-23 04:54: Task closed: [#2612 BUGFIX 🔨 Fix the findings of the code review of the missing export files](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2612)
- 2026-12-23 04:52: The new method names of [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) are decided and in the plan
- 2026-12-23 04:50: The findings of [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925) and [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) are fixed and in their feature branches
- 2026-12-23 04:49: Task closed: [#2610 BUGFIX 🔨 Fix the findings of the code review of HTTPResponse](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2610)
- 2026-12-23 04:48: Merged: [PR #2615 - Fix the findings of the code review of HTTPResponse](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2615)
- 2026-12-23 04:48: Merged: [PR #2614 - Add the editor icons of DateTime and its three controls](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2614)
- 2026-12-23 04:48: Task closed: [#2427 Add the editor icons of DateTime and its three controls](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2427)
- 2026-12-23 04:46: Merged: [PR #2613 - Add DateTime to the C# marshalling and source generators](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2613)
- 2026-12-23 04:46: Task closed: [#2441 Add DateTime to the C# marshalling and source generators](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2441)
- 2026-12-23 04:45: Second look at [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) done: 9 findings, no serious bug. They are fixed before build 2
- 2026-12-23 04:42: Merged: [PR #2611 - Fix the findings of the code review of the class names](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2611)
- 2026-12-23 04:42: Task closed: [#2608 BUGFIX 🔨 Fix the findings of the code review of the class names](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2608)
- 2026-12-23 04:41: [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) gets other method names than `heap_*`, as you asked. It is merged after that, not with build 1
- 2026-12-23 04:39: Second look at [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925) done: 8 findings, 3 of them major. They are fixed before build 2
- 2026-12-23 04:38: Merged: [PR #2609 - Extend binary files, the network and GDScript with DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2609)
- 2026-12-23 04:38: Task closed: [#2438 Extend binary files, the network and GDScript with DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2438)
- 2026-12-23 04:34: Second look at [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) done: 5 findings, 2 of them major. They are fixed before build 2
- 2026-12-23 04:33: Merged: [PR #2607 - Add the transition step of Tween](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2607)
- 2026-12-23 04:33: Task closed: [#2470 Add the transition step of Tween](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2470)
- 2026-12-23 04:30: Merged: [PR #2606 - Add DateTime as a Variant type](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2606)
- 2026-12-23 04:30: Task closed: [#2437 Add DateTime as a Variant type](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2437)
- 2026-12-23 04:27: Second look at [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) started, for build 2
- 2026-12-23 04:23: Task closed: [#2449 Add the checks and the level example of Stopwatch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2449)
- 2026-12-23 04:23: [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) is written, both tasks are done
- 2026-12-23 04:19: Task closed: [#2440 Extend the C# struct Godot.DateTime with calculating, changing and text](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2440)
- 2026-12-23 04:18: Merged: [PR #2605 - Extend the C# struct Godot.DateTime with calculating, changing and text](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2605)
- 2026-12-23 04:17: Merged: [PR #2604 - Add the Stopwatch class with its unit tests and class reference](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2604)
- 2026-12-23 04:17: Task closed: [#2448 Add Stopwatch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2448)
- 2026-12-23 04:15: Work on [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) started
- 2026-12-23 04:15: Common build 1 started ([#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921) [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116))

---

## Features

23 more are planned and not started.

| Feature of this night | State | Tasks done | Build |
|---|---|---|---|
| [#921 Add an event bus for broadcast events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921) | MERGED 🟪 | 12 of 13 | - |
| [#922 Add a tag bitmask for nodes next to string groups](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922) | MERGED 🟪 | 5 of 8 | - |
| [#923 Add more specific values to the Error enum](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) | MERGED 🟪 | 8 of 10 | - |
| [#951 Support streaming a video into a DrawableTexture2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) | MERGED 🟪 | 6 of 8 | - |
| [#1116 Add a SceneNotificationServer to send notifications to nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116) | MERGED 🟪 | 8 of 9 | - |
| [#925 Save and load HTTP responses as resources](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925) | MERGED 🟪 | 5 of 5 | - |
| [#944 Report background, focus and window changes on all platforms](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) | MERGED 🟪 | 9 of 11 | - |
| [#948 Report res:// files that are missing from the export](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) | IN PROGRESS 🟨 | 4 of 4 | waits for a build |
| [#949 Add a start parameter to choose the user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949) | MERGED 🟪 | 4 of 7 | - |
| [#950 Fix misleading class_name errors in headless and check-only runs](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) | IN PROGRESS 🟨 | 7 of 8 | waits for a build |
| [#953 Add a mute button node for games](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) | MERGED 🟪 | 6 of 6 | - |
| [#797 Add queue and heap methods to Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) | MERGED 🟪 | 8 of 11 | - |
| [#920 Add DateTime Datatype and DateTimePicker Control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) | IN PROGRESS 🟨 | 18 of 19 | 3 |
| [#942 Add a Stopwatch class for performance measurement](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) | IN PROGRESS 🟨 | 4 of 4 | 3 |
| [#963 Support transition screens from tweens](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) | MERGED 🟪 | 2 of 3 | - |
| [#1316 Add a range slider with two handles](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316) | IN PROGRESS 🟨 | 4 of 5 | 3 |
| [#1551 Add an ApplicationParameterServer to read the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) | IN PROGRESS 🟨 | 5 of 6 | 3 |
| [#786 Share painted tile cells between TileMapLayers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786) | IN PROGRESS 🟨 | 12 of 14 | waits for a build |

### In the builds and in work tonight

A task can be merged into its feature while the feature itself is not merged yet.

#### #948 Report res:// files that are missing from the export

4 of 4 tasks done. Build: waits for a build.

<details>
<summary>Tasks and pull requests of #948</summary>

- [IN PROGRESS]🟨 [ISSUE #948 - FEATURE 📦 Report res:// files that are missing from the export](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948) (4 of 4 tasks closed)
  - [DONE]✅ [ISSUE #2425 - CODE 💻 Add the warning for project files missing from an export](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2425), closed 2026-12-23 02:44
    - [MERGED]🟪 [PR #2443 - Add the warning for project files missing from an export](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2443), merged 2026-12-23 02:43
  - [DONE]✅ [ISSUE #2426 - FILES 📁 Add the checks for files missing from an export](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2426), closed 2026-12-23 02:48
  - [DONE]✅ [ISSUE #2612 - BUGFIX 🔨 Fix the findings of the code review of the missing export files](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2612), closed 2026-12-23 04:54
    - [MERGED]🟪 [PR #2618 - Fix the findings of the code review of the missing export files](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2618), merged 2026-12-23 04:54
  - [DONE]✅ [ISSUE #2659 - BUGFIX 🔨 Fix the missing warning of an encrypted read in C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2659), closed 2026-12-23 11:49
    - [MERGED]🟪 [PR #2665 - Fix the missing warning of an encrypted read in C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2665), merged 2026-12-23 11:49

</details>

#### #950 Fix misleading class_name errors in headless and check-only runs

7 of 8 tasks done. Build: waits for a build.

<details>
<summary>Tasks and pull requests of #950</summary>

- [IN PROGRESS]🟨 [ISSUE #950 - FEATURE 📦 Fix misleading class_name errors in headless and check-only runs](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) (7 of 8 tasks closed)
  - [DONE]✅ [ISSUE #2421 - CODE 💻 Refactor the class name search of the editor into its own class](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2421), closed 2026-12-23 02:40
    - [MERGED]🟪 [PR #2442 - Move the class name search of the editor into GlobalClassScanner](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2442), merged 2026-12-23 02:40
  - [DONE]✅ [ISSUE #2422 - CODE 💻 Add fresh class names to runs without the editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2422), closed 2026-12-23 02:46
    - [MERGED]🟪 [PR #2445 - Read the class names of all scripts in runs without the editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2445), merged 2026-12-23 02:45
  - [DONE]✅ [ISSUE #2423 - FILES 📁 Add the checks and the measurement of command-line runs](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2423), closed 2026-12-23 02:51
  - [DONE]✅ [ISSUE #2424 - FILES 📁 Add the example of command-line runs in three languages](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2424), closed 2026-12-23 02:51
  - [DONE]✅ [ISSUE #2608 - BUGFIX 🔨 Fix the findings of the code review of the class names](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2608), closed 2026-12-23 04:42
    - [MERGED]🟪 [PR #2611 - Fix the findings of the code review of the class names](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2611), merged 2026-12-23 04:42
  - [DONE]✅ [ISSUE #2641 - BUGFIX 🔨 Fix the class list that a mounted pack brings back](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2641), closed 2026-12-23 09:15
    - [MERGED]🟪 [PR #2646 - Fix the class list that a mounted pack brings back](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2646), merged 2026-12-23 09:14
  - [PLANNED]🟦 [ISSUE #2660 - PERFORMANCE ⚡ Measure the time to find the class names before a run](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2660)
  - [DONE]✅ [ISSUE #2661 - CODE 💻 Optimize the search for class names before a run](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2661), closed 2026-12-23 11:54
    - [MERGED]🟪 [PR #2670 - Optimize the search for class names before a run](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2670), merged 2026-12-23 11:54

</details>

#### #920 Add DateTime Datatype and DateTimePicker Control

18 of 19 tasks done. Build: 3.

<details>
<summary>Tasks and pull requests of #920</summary>

- [IN PROGRESS]🟨 [ISSUE #920 - FEATURE 📦 Add DateTime Datatype and DateTimePicker Control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) (18 of 19 tasks closed)
  - [DONE]✅ [ISSUE #2427 - ART 🧱 Add the editor icons of DateTime and its three controls](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2427), closed 2026-12-23 04:48
    - [MERGED]🟪 [PR #2614 - Add the editor icons of DateTime and its three controls](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2614), merged 2026-12-23 04:48
  - [DONE]✅ [ISSUE #2428 - UI/UX 🎨 Add the calendar page of the DateTimePicker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2428), closed 2026-12-23 05:02
    - [MERGED]🟪 [PR #2622 - Add the calendar page of the DateTimePicker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2622), merged 2026-12-23 05:02
  - [DONE]✅ [ISSUE #2430 - UI/UX 🎨 Add the DateTimePicker control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2430), closed 2026-12-23 08:19
    - [MERGED]🟪 [PR #2626 - Add the DateTimePicker control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2626), merged 2026-12-23 08:18
  - [DONE]✅ [ISSUE #2431 - UI/UX 🎨 Add the DateTimePickerButton control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2431), closed 2026-12-23 08:37
    - [MERGED]🟪 [PR #2635 - Add the DateTimePickerButton control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2635), merged 2026-12-23 08:37
  - [DONE]✅ [ISSUE #2432 - UI/UX 🎨 Add the DateTimeDialog window](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2432), closed 2026-12-23 08:58
    - [MERGED]🟪 [PR #2640 - Add the DateTimeDialog window](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2640), merged 2026-12-23 08:58
  - [DONE]✅ [ISSUE #2433 - UI/UX 🎨 Add the DateTime row of the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2433), closed 2026-12-23 09:18
    - [MERGED]🟪 [PR #2650 - Add the DateTime row of the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2650), merged 2026-12-23 09:17
  - [PLANNED]🟦 [ISSUE #2434 - FILES 📁 Add the test project and the guild event example of DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2434)
  - [DONE]✅ [ISSUE #2435 - CODE 💻 Add DateTime as a C++ value: create, read, compare](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2435), closed 2026-12-23 02:50
    - [MERGED]🟪 [PR #2446 - Add DateTime as a C++ value: create, read, compare](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2446), merged 2026-12-23 02:50
  - [DONE]✅ [ISSUE #2436 - CODE 💻 Extend DateTime with calculating, changing and text](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2436), closed 2026-12-23 03:06
    - [MERGED]🟪 [PR #2477 - Extend DateTime with calculating, changing and text](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2477), merged 2026-12-23 03:06
  - [DONE]✅ [ISSUE #2437 - CODE 💻 Add DateTime as a Variant type](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2437), closed 2026-12-23 04:30
    - [MERGED]🟪 [PR #2606 - Add DateTime as a Variant type](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2606), merged 2026-12-23 04:30
  - [DONE]✅ [ISSUE #2438 - CODE 💻 Extend binary files, the network and GDScript with DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2438), closed 2026-12-23 04:38
    - [MERGED]🟪 [PR #2609 - Extend binary files, the network and GDScript with DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2609), merged 2026-12-23 04:38
  - [DONE]✅ [ISSUE #2439 - CODE 💻 Add the C# struct Godot.DateTime: create, read, compare, .NET](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2439), closed 2026-12-23 02:53
    - [MERGED]🟪 [PR #2447 - Add the C# struct Godot.DateTime: create, read, compare, .NET](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2447), merged 2026-12-23 02:53
  - [DONE]✅ [ISSUE #2440 - CODE 💻 Extend the C# struct Godot.DateTime with calculating, changing and text](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2440), closed 2026-12-23 04:19
    - [MERGED]🟪 [PR #2605 - Extend the C# struct Godot.DateTime with calculating, changing and text](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2605), merged 2026-12-23 04:18
  - [DONE]✅ [ISSUE #2441 - CODE 💻 Add DateTime to the C# marshalling and source generators](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2441), closed 2026-12-23 04:46
    - [MERGED]🟪 [PR #2613 - Add DateTime to the C# marshalling and source generators](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2613), merged 2026-12-23 04:46
  - [DONE]✅ [ISSUE #2624 - UI/UX 🎨 Add AM/PM, Now and Clear to the DateTimePicker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2624), closed 2026-12-23 08:22
    - [MERGED]🟪 [PR #2628 - Add AM/PM, Now and Clear to the DateTimePicker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2628), merged 2026-12-23 08:22
  - [DONE]✅ [ISSUE #2654 - BUGFIX 🔨 Fix the findings of the second look at DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2654), closed 2026-12-23 11:22
    - [MERGED]🟪 [PR #2658 - Fix the findings of the second look at DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2658), merged 2026-12-23 11:22
  - [DONE]✅ [ISSUE #2672 - BUGFIX 🔨 Remove the compiler warnings of the DateTimePicker test](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2672), closed 2026-12-23 12:26
    - [MERGED]🟪 [PR #2673 - Remove the compiler warnings of the DateTimePicker test](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2673), merged 2026-12-23 12:25
  - [DONE]✅ [ISSUE #2688 - UI/UX 🎨 Make the DateTimePicker smaller and the picked day visible](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2688), closed 2026-12-23 13:34
    - [MERGED]🟪 [PR #2692 - Make the DateTimePicker smaller and the picked day clear](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2692), merged 2026-12-23 13:34
  - [DONE]✅ [ISSUE #2694 - BUGFIX 🔨 Fix the red unit tests and the low window of DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2694), closed 2026-12-23 13:43
    - [MERGED]🟪 [PR #2696 - Fix the red unit tests and the low window of DateTime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2696), merged 2026-12-23 13:42

</details>

#### #942 Add a Stopwatch class for performance measurement

4 of 4 tasks done. Build: 3.

<details>
<summary>Tasks and pull requests of #942</summary>

- [IN PROGRESS]🟨 [ISSUE #942 - FEATURE 📦 Add a Stopwatch class for performance measurement](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) (4 of 4 tasks closed)
  - [DONE]✅ [ISSUE #2448 - CODE 💻 Add Stopwatch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2448), closed 2026-12-23 04:17
    - [MERGED]🟪 [PR #2604 - Add the Stopwatch class with its unit tests and class reference](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2604), merged 2026-12-23 04:17
  - [DONE]✅ [ISSUE #2449 - FILES 📁 Add the checks and the level example of Stopwatch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2449), closed 2026-12-23 04:23
  - [DONE]✅ [ISSUE #2623 - BUGFIX 🔨 Fix the findings of the code review of Stopwatch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2623), closed 2026-12-23 08:23
    - [MERGED]🟪 [PR #2629 - Fix the findings of the code review of Stopwatch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2629), merged 2026-12-23 08:22
  - [DONE]✅ [ISSUE #2693 - BUGFIX 🔨 Gray out the elapsed time of a Stopwatch in the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2693), closed 2026-12-23 13:45
    - [MERGED]🟪 [PR #2698 - Gray out the elapsed time of a Stopwatch in the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2698), merged 2026-12-23 13:45

</details>

#### #1316 Add a range slider with two handles

4 of 5 tasks done. Build: 3.

<details>
<summary>Tasks and pull requests of #1316</summary>

- [IN PROGRESS]🟨 [ISSUE #1316 - FEATURE 📦 Add a range slider with two handles](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316) (4 of 5 tasks closed)
  - [DONE]✅ [ISSUE #2460 - CODE 💻 Add Interval](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2460), closed 2026-12-23 08:23
    - [MERGED]🟪 [PR #2630 - Add Interval, a control base with two values in order](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2630), merged 2026-12-23 08:23
  - [DONE]✅ [ISSUE #2461 - CODE 💻 Add RangeSlider, HRangeSlider and VRangeSlider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2461), closed 2026-12-23 08:45
    - [MERGED]🟪 [PR #2638 - Add RangeSlider, HRangeSlider and VRangeSlider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2638), merged 2026-12-23 08:44
  - [DONE]✅ [ISSUE #2462 - CODE 💻 Extend RangeSlider with keys, gamepad and screen reader](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2462), closed 2026-12-23 09:10
    - [MERGED]🟪 [PR #2643 - Extend RangeSlider with keys, gamepad and screen reader](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2643), merged 2026-12-23 09:10
  - [PLANNED]🟦 [ISSUE #2463 - FILES 📁 Add the checks and the shop example of the range slider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2463)
  - [DONE]✅ [ISSUE #2652 - BUGFIX 🔨 Fix the findings of the second look at the range slider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2652), closed 2026-12-23 11:14
    - [MERGED]🟪 [PR #2656 - Fix the findings of the second look at the range slider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2656), merged 2026-12-23 11:14

</details>

#### #1551 Add an ApplicationParameterServer to read the start parameters

5 of 6 tasks done. Build: 3.

<details>
<summary>Tasks and pull requests of #1551</summary>

- [IN PROGRESS]🟨 [ISSUE #1551 - FEATURE 📦 Add an ApplicationParameterServer to read the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) (5 of 6 tasks closed)
  - [DONE]✅ [ISSUE #2473 - CODE 💻 Add ApplicationParameterServer and ApplicationParameter](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2473), closed 2026-12-23 09:15
    - [MERGED]🟪 [PR #2647 - Add ApplicationParameterServer and ApplicationParameter](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2647), merged 2026-12-23 09:15
  - [DONE]✅ [ISSUE #2474 - CODE 💻 Add the formatting of the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2474), closed 2026-12-23 09:33
    - [MERGED]🟪 [PR #2651 - Add the formatting of the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2651), merged 2026-12-23 09:33
  - [DONE]✅ [ISSUE #2475 - UI/UX 🎨 Extend Run Instances with the parameters of the chosen game](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2475), closed 2026-12-23 09:45
    - [MERGED]🟪 [PR #2653 - Extend Run Instances with the parameters of the chosen game](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2653), merged 2026-12-23 09:45
  - [PLANNED]🟦 [ISSUE #2476 - FILES 📁 Add the checks and the start example of the application parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2476)
  - [DONE]✅ [ISSUE #2655 - BUGFIX 🔨 Fix the findings of the second look at the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2655), closed 2026-12-23 11:22
    - [MERGED]🟪 [PR #2657 - Fix the findings of the second look at the start parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2657), merged 2026-12-23 11:22
  - [DONE]✅ [ISSUE #2671 - CODE 💻 Add --user-dir to the engine parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2671), closed 2026-12-23 12:27
    - [MERGED]🟪 [PR #2675 - Add --user-dir to the engine parameters](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2675), merged 2026-12-23 12:27

</details>

#### #786 Share painted tile cells between TileMapLayers

12 of 14 tasks done. Build: waits for a build.

<details>
<summary>Tasks and pull requests of #786</summary>

- [IN PROGRESS]🟨 [ISSUE #786 - FEATURE 📦 Share painted tile cells between TileMapLayers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786) (12 of 14 tasks closed)
  - [DONE]✅ [ISSUE #1751 - CODE 💻 Add the TileMapCells resource](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1751), closed 2026-12-22 14:27
    - [MERGED]🟪 [PR #2293 - Add the TileMapCells resource](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2293), merged 2026-12-22 14:27
  - [DONE]✅ [ISSUE #1755 - CODE 💻 Extend TileMapLayer with shared cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1755), closed 2026-12-22 15:03
    - [MERGED]🟪 [PR #2315 - Extend TileMapLayer with shared cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2315), merged 2026-12-22 15:03
  - [DONE]✅ [ISSUE #1758 - CODE 💻 Extend TileMapPathGraph with shared exits](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1758), closed 2026-12-22 16:16
    - [MERGED]🟪 [PR #2324 - Extend TileMapPathGraph with shared exits](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2324), merged 2026-12-22 16:16
  - [DONE]✅ [ISSUE #1759 - CODE 💻 Adjust undo and coordinate conversion to shared cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1759), closed 2026-12-22 17:02
    - [MERGED]🟪 [PR #2339 - Adjust undo and coordinate conversion to shared cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2339), merged 2026-12-22 17:02
  - [DONE]✅ [ISSUE #1761 - UI/UX 🎨 Add the Shared Cells field to the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1761), closed 2026-12-22 17:40
    - [MERGED]🟪 [PR #2353 - Add the Shared Cells field to the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2353), merged 2026-12-22 17:40
  - [DONE]✅ [ISSUE #1765 - UI/UX 🎨 Add the shared cells note to the TileMap editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1765), closed 2026-12-23 12:41
    - [MERGED]🟪 [PR #2678 - Add the shared cells note to the TileMap editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2678), merged 2026-12-23 12:41
  - [DONE]✅ [ISSUE #1769 - CODE 💻 Add the project checks and the measurement of shared cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1769), closed 2026-12-23 12:55
    - [MERGED]🟪 [PR #2681 - Add the project checks and the measurement of shared cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2681), merged 2026-12-23 12:55
  - [DONE]✅ [ISSUE #1773 - FILES 📁 Add the example level with walls, shadow and minimap](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1773), closed 2026-12-23 12:58
    - [MERGED]🟪 [PR #2682 - Add the example level with walls, shadow and minimap](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2682), merged 2026-12-23 12:58
  - [DONE]✅ [ISSUE #2323 - BUGFIX 🔨 Fix shared tile cells and exits in inherited levels](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2323), closed 2026-12-23 12:26
    - [MERGED]🟪 [PR #2674 - Fix shared tile cells and exits in inherited levels](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2674), merged 2026-12-23 12:26
  - [DONE]✅ [ISSUE #2348 - BUGFIX 🔨 Keep the painted cells when shared cells are dropped or pasted](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2348), closed 2026-12-23 12:30
    - [MERGED]🟪 [PR #2676 - Keep the painted cells when shared cells are dropped or pasted](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2676), merged 2026-12-23 12:30
  - [PLANNED]🟦 [ISSUE #2360 - PLAYTEST 🎮 Test the whole feature: Share painted tile cells between TileMapLayers (part 1)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2360)
  - [PLANNED]🟦 [ISSUE #2361 - PLAYTEST 🎮 Test the whole feature: Share painted tile cells between TileMapLayers (part 2)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2361)
  - [DONE]✅ [ISSUE #2679 - BUGFIX 🔨 Keep the painted cells of several layers when shared cells are pasted](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2679), closed 2026-12-23 13:04
    - [MERGED]🟪 [PR #2683 - Bring back the cells of several layers after Paste Properties](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2683), merged 2026-12-23 13:04
  - [DONE]✅ [ISSUE #2685 - BUGFIX 🔨 Fix the findings of the second look at Shared Tile Cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2685), closed 2026-12-23 13:15
    - [MERGED]🟪 [PR #2686 - Fix the findings of the second look at Shared Tile Cells](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2686), merged 2026-12-23 13:15

</details>


### Other features in work

The last one worked on comes first.

#### #916 Store data field after field and add Apache Parquet

11 of 19 tasks done.

<details>
<summary>Tasks and pull requests of #916</summary>

- [IN PROGRESS]🟨 [ISSUE #916 - FEATURE 📦 Store data field after field and add Apache Parquet](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916) (11 of 19 tasks closed)
  - [DONE]✅ [ISSUE #2216 - CODE 💻 Add the field order to binary layouts](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2216), closed 2026-12-22 12:13
    - [MERGED]🟪 [PR #2273 - Add the field order to binary layouts](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2273), merged 2026-12-22 12:13
  - [DONE]✅ [ISSUE #2217 - CODE 💻 Add reading one field and overwriting one value of a binary file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2217), closed 2026-12-22 13:28
    - [MERGED]🟪 [PR #2277 - Add reading one field and overwriting one value of a binary file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2277), merged 2026-12-22 13:28
  - [DONE]✅ [ISSUE #2218 - CODE 💻 Add the Parquet module with ParquetOptions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2218), closed 2026-12-22 14:13
    - [MERGED]🟪 [PR #2282 - Add the Parquet module with ParquetOptions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2282), merged 2026-12-22 14:12
  - [DONE]✅ [ISSUE #2219 - CODE 💻 Add reading and writing the end of a Parquet file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2219), closed 2026-12-22 14:25
    - [MERGED]🟪 [PR #2289 - Add reading and writing the end of a Parquet file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2289), merged 2026-12-22 14:25
  - [DONE]✅ [ISSUE #2220 - CODE 💻 Add packing and unpacking of Parquet columns](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2220), closed 2026-12-22 14:56
    - [MERGED]🟪 [PR #2311 - Add packing and unpacking of Parquet columns](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2311), merged 2026-12-22 14:55
  - [DONE]✅ [ISSUE #2221 - CODE 💻 Add ParquetWriter](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2221), closed 2026-12-22 16:33
    - [MERGED]🟪 [PR #2328 - Add ParquetWriter](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2328), merged 2026-12-22 16:32
  - [DONE]✅ [ISSUE #2222 - CODE 💻 Add ParquetReader](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2222), closed 2026-12-22 17:34
    - [MERGED]🟪 [PR #2350 - Add ParquetReader](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2350), merged 2026-12-22 17:34
  - [DONE]✅ [ISSUE #2223 - CODE 💻 Add ParquetSerializer with background saving](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2223), closed 2026-12-23 13:32
    - [MERGED]🟪 [PR #2690 - Add table values to DataMapper and Parquet requests in pieces](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2690), merged 2026-12-23 13:31
    - [MERGED]🟪 [PR #2691 - Add ParquetSerializer with background saving](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2691), merged 2026-12-23 13:32
  - [DONE]✅ [ISSUE #2224 - CODE 💻 Add ParquetDeserializer with background loading](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2224), closed 2026-12-23 13:42
    - [MERGED]🟪 [PR #2695 - Add ParquetDeserializer with background loading](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2695), merged 2026-12-23 13:42
  - [DONE]✅ [ISSUE #2225 - CODE 💻 Extend DataTableReader and DataTableView with Parquet files](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2225), closed 2026-12-23 13:47
    - [MERGED]🟪 [PR #2700 - Extend DataTableReader and DataTableView with Parquet files](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2700), merged 2026-12-23 13:47
  - [DONE]✅ [ISSUE #2226 - CODE 💻 Add Parquet to the data files of the editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2226), closed 2026-12-23 13:56
    - [MERGED]🟪 [PR #2703 - Add Parquet to the data files of the editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2703), merged 2026-12-23 13:56
  - [PLANNED]🟦 [ISSUE #2227 - CODE 💻 Add changing and saving Parquet tables without loading them](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2227)
  - [PLANNED]🟦 [ISSUE #2228 - UI/UX 🎨 Add Parquet to Serialize As and Deserialize From](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2228)
  - [PLANNED]🟦 [ISSUE #2229 - UI/UX 🎨 Add the view of Parquet files to the Tables dock](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2229)
  - [PLANNED]🟦 [ISSUE #2230 - UI/UX 🎨 Add Edit Mode for Parquet files to the Tables dock](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2230)
  - [PLANNED]🟦 [ISSUE #2231 - UI/UX 🎨 Add the example game with the level chart](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2231)
  - [PLANNED]🟦 [ISSUE #2232 - CODE 💻 Add the test project with checks and measurements](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2232)
  - [PLANNED]🟦 [ISSUE #2362 - PLAYTEST 🎮 Test the whole feature: Store data field after field and add Apache Parquet (part 1)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2362)
  - [PLANNED]🟦 [ISSUE #2363 - PLAYTEST 🎮 Test the whole feature: Store data field after field and add Apache Parquet (part 2)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2363)

</details>

#### #946 Add a BitmaskEdit control for bit flags

5 of 9 tasks done.

<details>
<summary>Tasks and pull requests of #946</summary>

- [IN PROGRESS]🟨 [ISSUE #946 - FEATURE 📦 Add a BitmaskEdit control for bit flags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946) (5 of 9 tasks closed)
  - [DONE]✅ [ISSUE #1825 - CODE 💻 Add BitmaskEdit with its bits and mixed state](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1825), closed 2026-12-22 14:30
    - [MERGED]🟪 [PR #2296 - Add BitmaskEdit with its bits and mixed state](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2296), merged 2026-12-22 14:30
  - [DONE]✅ [ISSUE #1829 - CODE 💻 Add the bit names of BitmaskEdit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1829), closed 2026-12-22 14:47
    - [MERGED]🟪 [PR #2306 - Add the bit names of BitmaskEdit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2306), merged 2026-12-22 14:47
  - [DONE]✅ [ISSUE #1832 - UI/UX 🎨 Add the number cells of BitmaskEdit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1832), closed 2026-12-22 16:30
    - [MERGED]🟪 [PR #2327 - Draw the number cells of BitmaskEdit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2327), merged 2026-12-22 16:30
  - [DONE]✅ [ISSUE #1836 - UI/UX 🎨 Add the name cells of BitmaskEdit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1836), closed 2026-12-22 17:16
    - [MERGED]🟪 [PR #2341 - Add the name cells of BitmaskEdit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2341), merged 2026-12-22 17:16
  - [DONE]✅ [ISSUE #1840 - UI/UX 🎨 Add mouse, touch, keys and screen reader to BitmaskEdit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1840), closed 2026-12-22 18:04
    - [MERGED]🟪 [PR #2359 - Add mouse, touch, keys and screen reader to BitmaskEdit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2359), merged 2026-12-22 18:03
  - [PLANNED]🟦 [ISSUE #1844 - UI/UX 🎨 Add bit cells for BitmaskEdit in the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1844)
  - [PLANNED]🟦 [ISSUE #1849 - FILES 📁 Add the example and the checks of BitmaskEdit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1849)
  - [PLANNED]🟦 [ISSUE #2382 - PLAYTEST 🎮 Test the whole feature: Add a BitmaskEdit control for bit flags (part 1)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2382)
  - [PLANNED]🟦 [ISSUE #2383 - PLAYTEST 🎮 Test the whole feature: Add a BitmaskEdit control for bit flags (part 2)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2383)

</details>

#### #940 Add a paint tool for DrawableTexture2D

4 of 19 tasks done.

<details>
<summary>Tasks and pull requests of #940</summary>

- [IN PROGRESS]🟨 [ISSUE #940 - FEATURE 📦 Add a paint tool for DrawableTexture2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940) (4 of 19 tasks closed)
  - [DONE]✅ [ISSUE #2093 - CODE 💻 Add the paint brush and the paint layer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2093), closed 2026-12-22 14:32
    - [MERGED]🟪 [PR #2300 - Add the paint brush and the paint layer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2300), merged 2026-12-22 14:32
  - [DONE]✅ [ISSUE #2096 - CODE 💻 Extend the paint layer with strokes, shapes and fill](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2096), closed 2026-12-22 14:59
    - [MERGED]🟪 [PR #2313 - Extend the paint layer with strokes, shapes and fill](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2313), merged 2026-12-22 14:59
  - [DONE]✅ [ISSUE #2099 - CODE 💻 Add the paint picture with its layers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2099), closed 2026-12-22 16:45
    - [MERGED]🟪 [PR #2333 - Add the paint picture with its layers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2333), merged 2026-12-22 16:44
  - [DONE]✅ [ISSUE #2102 - CODE 💻 Extend PaintPicture and DrawableTexture2D with the flat image](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2102), closed 2026-12-22 17:58
    - [MERGED]🟪 [PR #2357 - Extend PaintPicture and DrawableTexture2D with the flat image](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2357), merged 2026-12-22 17:58
  - [PLANNED]🟦 [ISSUE #2105 - CODE 💻 Add the paint step for undo and redo](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2105)
  - [PLANNED]🟦 [ISSUE #2108 - ART 🧱 Add the icons of the paint tool](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2108)
  - [PLANNED]🟦 [ISSUE #2111 - UI/UX 🎨 Add the paint canvas that shows a picture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2111)
  - [PLANNED]🟦 [ISSUE #2114 - UI/UX 🎨 Extend the paint canvas with painting by mouse and pen](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2114)
  - [PLANNED]🟦 [ISSUE #2117 - UI/UX 🎨 Extend the paint canvas with view control, touch, keyboard and gamepad](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2117)
  - [PLANNED]🟦 [ISSUE #2119 - UI/UX 🎨 Add the paint toolbar](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2119)
  - [PLANNED]🟦 [ISSUE #2121 - UI/UX 🎨 Add the paint layer panel that lists the layers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2121)
  - [PLANNED]🟦 [ISSUE #2124 - UI/UX 🎨 Extend the paint layer panel with changes of the layers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2124)
  - [PLANNED]🟦 [ISSUE #2126 - UI/UX 🎨 Add the paint editor with undo for a game](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2126)
  - [PLANNED]🟦 [ISSUE #2128 - UI/UX 🎨 Add the paint window of the editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2128)
  - [PLANNED]🟦 [ISSUE #2130 - UI/UX 🎨 Extend the paint window for textures that were never painted](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2130)
  - [PLANNED]🟦 [ISSUE #2131 - FILES 📁 Add the example and the test project of the paint tool](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2131)
  - [PLANNED]🟦 [ISSUE #2331 - BUGFIX 🔨 Load a paint picture of another size in place](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2331)
  - [PLANNED]🟦 [ISSUE #2355 - BUGFIX 🔨 Stop the growing memory of a DrawableTexture2D with mipmaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2355)
  - [PLANNED]🟦 [ISSUE #2380 - PLAYTEST 🎮 Test the whole feature: Add a paint tool for DrawableTexture2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2380)

</details>

#### #952 Add AudioStreamTransition for changes between streams

4 of 12 tasks done.

<details>
<summary>Tasks and pull requests of #952</summary>

- [IN PROGRESS]🟨 [ISSUE #952 - FEATURE 📦 Add AudioStreamTransition for changes between streams](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952) (4 of 12 tasks closed)
  - [DONE]✅ [ISSUE #1837 - CODE 💻 Add AudioStreamTransition that describes a stream change](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1837), closed 2026-12-22 14:33
    - [MERGED]🟪 [PR #2302 - Add AudioStreamTransition that describes a stream change](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2302), merged 2026-12-22 14:32
  - [DONE]✅ [ISSUE #1841 - CODE 💻 Extend the audio players with a change to another stream](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1841), closed 2026-12-22 15:06
    - [MERGED]🟪 [PR #2317 - Extend the audio players with a change to another stream](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2317), merged 2026-12-22 15:06
  - [DONE]✅ [ISSUE #1845 - CODE 💻 Add the list of transitions with its rules](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1845), closed 2026-12-22 17:18
    - [MERGED]🟪 [PR #2342 - Add the list of transitions with its rules](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2342), merged 2026-12-22 17:18
  - [DONE]✅ [ISSUE #1850 - CODE 💻 Extend the audio players with the lists of the project and the player](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1850), closed 2026-12-22 17:57
    - [MERGED]🟪 [PR #2356 - Extend the audio players with the lists of the project and the player](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2356), merged 2026-12-22 17:56
  - [PLANNED]🟦 [ISSUE #1855 - CODE 💻 Extend AudioStreamPlaylist with transitions between its tracks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1855)
  - [PLANNED]🟦 [ISSUE #1859 - CODE 💻 Add the test project of the stream transitions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1859)
  - [PLANNED]🟦 [ISSUE #1863 - ART 🧱 Add the icons of the stream transitions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1863)
  - [PLANNED]🟦 [ISSUE #1867 - ART 🧱 Add the music of the stream transitions example](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1867)
  - [PLANNED]🟦 [ISSUE #1871 - UI/UX 🎨 Add the picture of a stream transition to the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1871)
  - [PLANNED]🟦 [ISSUE #1875 - UI/UX 🎨 Add the rule list of the stream transitions to the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1875)
  - [PLANNED]🟦 [ISSUE #1877 - FILES 📁 Add the example of the stream transitions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1877)
  - [PLANNED]🟦 [ISSUE #2387 - PLAYTEST 🎮 Test the whole feature: Add AudioStreamTransition for changes between streams](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2387)

</details>

#### #929 Add a Pad base class and AudioStreamPad for soundboards

4 of 12 tasks done.

<details>
<summary>Tasks and pull requests of #929</summary>

- [IN PROGRESS]🟨 [ISSUE #929 - FEATURE 📦 Add a Pad base class and AudioStreamPad for soundboards](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/929) (4 of 12 tasks closed)
  - [DONE]✅ [ISSUE #2012 - CODE 💻 Add the resources PadConfig and SoundBank](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2012), closed 2026-12-22 14:30
    - [MERGED]🟪 [PR #2297 - Add the resources PadConfig and SoundBank](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2297), merged 2026-12-22 14:30
  - [DONE]✅ [ISSUE #2017 - CODE 💻 Add the Pad with press, strength and MIDI](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2017), closed 2026-12-22 15:01
    - [MERGED]🟪 [PR #2314 - Add the Pad with press, strength and MIDI](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2314), merged 2026-12-22 15:01
  - [DONE]✅ [ISSUE #2021 - CODE 💻 Extend the Pad with settings from a file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2021), closed 2026-12-22 16:53
    - [MERGED]🟪 [PR #2335 - Extend the Pad with settings from a file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2335), merged 2026-12-22 16:53
  - [DONE]✅ [ISSUE #2025 - CODE 💻 Add the AudioStreamPad with hits and loops](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2025), closed 2026-12-22 17:43
    - [MERGED]🟪 [PR #2354 - Add the AudioStreamPad with hits and loops](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2354), merged 2026-12-22 17:42
  - [PLANNED]🟦 [ISSUE #2028 - ART 🧱 Add the editor icons of the pad classes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2028)
  - [PLANNED]🟦 [ISSUE #2031 - ART 🧱 Add the sounds of the soundboard example](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2031)
  - [PLANNED]🟦 [ISSUE #2033 - UI/UX 🎨 Add the look of all pads](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2033)
  - [PLANNED]🟦 [ISSUE #2036 - UI/UX 🎨 Add the inspector lists and warnings of pads](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2036)
  - [PLANNED]🟦 [ISSUE #2039 - CODE 💻 Add the test project and the measurement of soundboards](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2039)
  - [PLANNED]🟦 [ISSUE #2043 - FILES 📁 Add the example project of the soundboard guide](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2043)
  - [PLANNED]🟦 [ISSUE #2373 - PLAYTEST 🎮 Test the whole feature: Add a Pad base class and AudioStreamPad for soundboards (part 1)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2373)
  - [PLANNED]🟦 [ISSUE #2374 - PLAYTEST 🎮 Test the whole feature: Add a Pad base class and AudioStreamPad for soundboards (part 2)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2374)

</details>

#### #931 Support animated PNG and GIF images

4 of 12 tasks done.

<details>
<summary>Tasks and pull requests of #931</summary>

- [IN PROGRESS]🟨 [ISSUE #931 - FEATURE 📦 Support animated PNG and GIF images](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931) (4 of 12 tasks closed)
  - [DONE]✅ [ISSUE #2055 - CODE 💻 Add the animated image module with a GIF reader](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2055), closed 2026-12-22 14:32
    - [MERGED]🟪 [PR #2301 - Add the animated image module with a GIF reader](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2301), merged 2026-12-22 14:32
  - [DONE]✅ [ISSUE #2058 - CODE 💻 Add the AnimatedImage class](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2058), closed 2026-12-22 14:52
    - [MERGED]🟪 [PR #2309 - Add the AnimatedImage class](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2309), merged 2026-12-22 14:52
  - [DONE]✅ [ISSUE #2061 - CODE 💻 Support animated PNG in AnimatedImage](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2061), closed 2026-12-22 16:57
    - [MERGED]🟪 [PR #2336 - Support animated PNG in AnimatedImage](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2336), merged 2026-12-22 16:56
  - [DONE]✅ [ISSUE #2064 - CODE 💻 Add the AnimatedImageTexture class](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2064), closed 2026-12-22 17:36
    - [MERGED]🟪 [PR #2351 - Add the AnimatedImageTexture class](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2351), merged 2026-12-22 17:36
  - [PLANNED]🟦 [ISSUE #2067 - CODE 💻 Extend AnimatedImageTexture with reading ahead and mipmaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2067)
  - [PLANNED]🟦 [ISSUE #2069 - CODE 💻 Add the importer for animated textures](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2069)
  - [PLANNED]🟦 [ISSUE #2072 - CODE 💻 Support SpriteFrames from animated images](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2072)
  - [PLANNED]🟦 [ISSUE #2074 - ART 🧱 Add the animated test pictures](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2074)
  - [PLANNED]🟦 [ISSUE #2076 - UI/UX 🎨 Add the Inspector preview of animated images](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2076)
  - [PLANNED]🟦 [ISSUE #2080 - FILES 📁 Add the test project of animated images](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2080)
  - [PLANNED]🟦 [ISSUE #2083 - FILES 📁 Add the example scenes of the animated images guide](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2083)
  - [PLANNED]🟦 [ISSUE #2375 - PLAYTEST 🎮 Test the whole feature: Support animated PNG and GIF images](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2375)

</details>

#### #924 Add unit tests in code for GDScript and C#

6 of 11 tasks done.

<details>
<summary>Tasks and pull requests of #924</summary>

- [IN PROGRESS]🟨 [ISSUE #924 - FEATURE 📦 Add unit tests in code for GDScript and C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/924) (6 of 11 tasks closed)
  - [DONE]✅ [ISSUE #1831 - CODE 💻 Add the @test mark to GDScript](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1831), closed 2026-12-22 14:17
    - [MERGED]🟪 [PR #2285 - Add the @test mark to GDScript](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2285), merged 2026-12-22 14:16
  - [DONE]✅ [ISSUE #1835 - CODE 💻 Add the \[Test\] attribute and call C# tests](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1835), closed 2026-12-22 14:26
    - [MERGED]🟪 [PR #2291 - Add the \[Test\] attribute and call C# tests](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2291), merged 2026-12-22 14:26
  - [DONE]✅ [ISSUE #1839 - CODE 💻 Add build errors for wrong \[Test\] methods](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1839), closed 2026-12-22 14:34
    - [MERGED]🟪 [PR #2303 - Add build errors for wrong \[Test\] methods](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2303), merged 2026-12-22 14:34
  - [DONE]✅ [ISSUE #1843 - CODE 💻 Add the test runner with results and time limit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1843), closed 2026-12-22 15:05
    - [MERGED]🟪 [PR #2316 - Add the test runner with results and time limit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2316), merged 2026-12-22 15:04
  - [DONE]✅ [ISSUE #1848 - CODE 💻 Add the start of a test run from command line and editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1848), closed 2026-12-22 16:38
    - [MERGED]🟪 [PR #2330 - Add the start of a test run from command line and editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2330), merged 2026-12-22 16:38
  - [DONE]✅ [ISSUE #1853 - UI/UX 🎨 Add the Tests tab to the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1853), closed 2026-12-22 17:28
    - [MERGED]🟪 [PR #2347 - Add the Tests tab to the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2347), merged 2026-12-22 17:27
  - [PLANNED]🟦 [ISSUE #1858 - FILES 📁 Add the test project of unit tests](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1858)
  - [PLANNED]🟦 [ISSUE #1862 - FILES 📁 Add the example project of unit tests](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1862)
  - [PLANNED]🟦 [ISSUE #2366 - PLAYTEST 🎮 Test the whole feature: Add unit tests in code for GDScript and C# (part 1)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2366)
  - [PLANNED]🟦 [ISSUE #2367 - PLAYTEST 🎮 Test the whole feature: Add unit tests in code for GDScript and C# (part 2)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2367)
  - [PLANNED]🟦 [ISSUE #2368 - PLAYTEST 🎮 Test the whole feature: Add unit tests in code for GDScript and C# (part 3)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2368)

</details>

#### #926 Support one AudioStreamPlayer with many speakers

3 of 13 tasks done.

<details>
<summary>Tasks and pull requests of #926</summary>

- [IN PROGRESS]🟨 [ISSUE #926 - FEATURE 📦 Support one AudioStreamPlayer with many speakers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926) (3 of 13 tasks closed)
  - [DONE]✅ [ISSUE #1895 - CODE 💻 Add the output mode to the audio buses](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1895), closed 2026-12-22 14:25
    - [MERGED]🟪 [PR #2290 - Add the output mode to the audio buses](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2290), merged 2026-12-22 14:25
  - [DONE]✅ [ISSUE #1898 - CODE 💻 Add speakers of a bus to the audio mixer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1898), closed 2026-12-22 14:44
    - [MERGED]🟪 [PR #2304 - Add speakers of a bus to the audio mixer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2304), merged 2026-12-22 14:43
  - [DONE]✅ [ISSUE #1903 - CODE 💻 Adjust the web playback of sounds on buses with speakers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1903), closed 2026-12-22 17:26
    - [MERGED]🟪 [PR #2346 - Adjust the web playback of sounds on buses with speakers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2346), merged 2026-12-22 17:25
  - [PLANNED]🟦 [ISSUE #1906 - CODE 💻 Refactor the place math of the 3D audio player into a shared helper](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1906)
  - [PLANNED]🟦 [ISSUE #1910 - CODE 💻 Refactor the place math of the 2D audio player into the shared helper](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1910)
  - [PLANNED]🟦 [ISSUE #1914 - CODE 💻 Add AudioSpeaker for a bus without a place](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1914)
  - [PLANNED]🟦 [ISSUE #1916 - CODE 💻 Add AudioSpeaker2D for a bus at a place in 2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1916)
  - [PLANNED]🟦 [ISSUE #1921 - CODE 💻 Add AudioSpeaker3D for a bus at a place in 3D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1921)
  - [PLANNED]🟦 [ISSUE #1924 - ART 🧱 Add the icons of the three speakers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1924)
  - [PLANNED]🟦 [ISSUE #1928 - UI/UX 🎨 Add the output mode to the audio panel](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1928)
  - [PLANNED]🟦 [ISSUE #1931 - UI/UX 🎨 Extend the 3D audio gizmo with the range of a speaker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1931)
  - [PLANNED]🟦 [ISSUE #1934 - FILES 📁 Add the test project and the guide example of the speakers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1934)
  - [PLANNED]🟦 [ISSUE #2369 - PLAYTEST 🎮 Test the whole feature: Support one AudioStreamPlayer with many speakers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2369)

</details>

#### #933 Add a path graph node for free paths in 2D

3 of 13 tasks done.

<details>
<summary>Tasks and pull requests of #933</summary>

- [IN PROGRESS]🟨 [ISSUE #933 - FEATURE 📦 Add a path graph node for free paths in 2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/933) (3 of 13 tasks closed)
  - [DONE]✅ [ISSUE #2133 - CODE 💻 Add the WaypointGraph2D resource with points and connections](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2133), closed 2026-12-22 15:25
    - [MERGED]🟪 [PR #2320 - Add the WaypointGraph2D resource with points and connections](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2320), merged 2026-12-22 15:25
  - [DONE]✅ [ISSUE #2134 - CODE 💻 Extend WaypointGraph2D with saving and loading](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2134), closed 2026-12-22 16:51
    - [MERGED]🟪 [PR #2334 - Extend WaypointGraph2D with saving and loading](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2334), merged 2026-12-22 16:51
  - [DONE]✅ [ISSUE #2135 - CODE 💻 Add the PathGraph2D node with its closed points](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2135), closed 2026-12-22 17:24
    - [MERGED]🟪 [PR #2345 - Add the PathGraph2D node with its closed points](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2345), merged 2026-12-22 17:23
  - [PLANNED]🟦 [ISSUE #2136 - CODE 💻 Extend PathGraph2D with the way between two positions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2136)
  - [PLANNED]🟦 [ISSUE #2137 - CODE 💻 Add the drawing of the path graph with the colors of the tile path graph](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2137)
  - [PLANNED]🟦 [ISSUE #2138 - ART 🧱 Add the icons of PathGraph2D and WaypointGraph2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2138)
  - [PLANNED]🟦 [ISSUE #2139 - UI/UX 🎨 Add the path graph toolbar with Create Graph and Select Points](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2139)
  - [PLANNED]🟦 [ISSUE #2140 - UI/UX 🎨 Add the Add Points mode of the path graph](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2140)
  - [PLANNED]🟦 [ISSUE #2141 - UI/UX 🎨 Extend the path graph toolbar with delete, direction, weight and closed points](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2141)
  - [PLANNED]🟦 [ISSUE #2142 - UI/UX 🎨 Add the Preview Path mode of the path graph](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2142)
  - [PLANNED]🟦 [ISSUE #2143 - CODE 💻 Add the test project of free paths in 2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2143)
  - [PLANNED]🟦 [ISSUE #2144 - FILES 📁 Add the village example of free paths in 2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2144)
  - [PLANNED]🟦 [ISSUE #2376 - PLAYTEST 🎮 Test the whole feature: Add a path graph node for free paths in 2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2376)

</details>

#### #935 Support sending many draw commands to the GPU as one batch

3 of 8 tasks done.

<details>
<summary>Tasks and pull requests of #935</summary>

- [IN PROGRESS]🟨 [ISSUE #935 - FEATURE 📦 Support sending many draw commands to the GPU as one batch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935) (3 of 8 tasks closed)
  - [PLANNED]🟦 [ISSUE #1314 - PERFORMANCE ⚡ Measure batches with up to 100,000 shapes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1314)
  - [PLANNED]🟦 [ISSUE #1315 - PERFORMANCE ⚡ Optimize batches with large amounts of shapes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1315)
  - [DONE]✅ [ISSUE #1728 - CODE 💻 Add the draw batch for filled shapes to the rendering server](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1728), closed 2026-12-22 16:12
    - [MERGED]🟪 [PR #2322 - Add the draw batch for filled shapes to the rendering server](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2322), merged 2026-12-22 16:12
  - [DONE]✅ [ISSUE #1729 - CODE 💻 Extend the draw batch with lines, outlines and smooth edges](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1729), closed 2026-12-22 16:59
    - [MERGED]🟪 [PR #2337 - Extend the draw batch with lines, outlines and smooth edges](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2337), merged 2026-12-22 16:58
  - [DONE]✅ [ISSUE #1730 - CODE 💻 Add the two draw batch calls to CanvasItem](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1730), closed 2026-12-22 17:22
    - [MERGED]🟪 [PR #2344 - Add the two draw batch calls to CanvasItem](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2344), merged 2026-12-22 17:22
  - [PLANNED]🟦 [ISSUE #1731 - CODE 💻 Add the test project of the draw batch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1731)
  - [PLANNED]🟦 [ISSUE #1732 - FILES 📁 Add the star map example of the draw batch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1732)
  - [PLANNED]🟦 [ISSUE #2378 - PLAYTEST 🎮 Test the whole feature: Support sending many draw commands to the GPU as one batch](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2378)

</details>

#### #938 Add named color tokens with light, dark and high-contrast variants

3 of 13 tasks done.

<details>
<summary>Tasks and pull requests of #938</summary>

- [IN PROGRESS]🟨 [ISSUE #938 - FEATURE 📦 Add named color tokens with light, dark and high-contrast variants](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938) (3 of 13 tasks closed)
  - [DONE]✅ [ISSUE #1942 - CODE 💻 Add ColorTokens with the 24 common names](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1942), closed 2026-12-22 14:49
    - [MERGED]🟪 [PR #2307 - Add ColorTokens with the 24 common names](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2307), merged 2026-12-22 14:48
  - [DONE]✅ [ISSUE #1945 - CODE 💻 Add ColorTokenServer with light, dark and system mode](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1945), closed 2026-12-22 16:27
    - [MERGED]🟪 [PR #2326 - Add ColorTokenServer with light, dark and system mode](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2326), merged 2026-12-22 16:27
  - [DONE]✅ [ISSUE #1947 - CODE 💻 Extend ColorTokenServer with colors for shaders](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1947), closed 2026-12-22 17:20
    - [MERGED]🟪 [PR #2343 - Extend ColorTokenServer with colors for shaders](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2343), merged 2026-12-22 17:20
  - [PLANNED]🟦 [ISSUE #1951 - CODE 💻 Extend the accessibility settings with high contrast colors of the project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1951)
  - [PLANNED]🟦 [ISSUE #1954 - CODE 💻 Extend the web platform with the dark mode of the browser](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1954)
  - [PLANNED]🟦 [ISSUE #1959 - CODE 💻 Add ColorTokenTheme with links from theme items to names](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1959)
  - [PLANNED]🟦 [ISSUE #1963 - CODE 💻 Extend ColorTokenTheme with links for all built-in controls](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1963)
  - [PLANNED]🟦 [ISSUE #1966 - CODE 💻 Add the project checks and the measurement of color tokens](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1966)
  - [PLANNED]🟦 [ISSUE #1970 - UI/UX 🎨 Add the tab Colors to the project settings](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1970)
  - [PLANNED]🟦 [ISSUE #1973 - UI/UX 🎨 Extend the tab Colors with color cells and the preview](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1973)
  - [PLANNED]🟦 [ISSUE #1975 - UI/UX 🎨 Add lists for the links of a ColorTokenTheme to the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1975)
  - [PLANNED]🟦 [ISSUE #1979 - FILES 📁 Add the example map with a menu in three looks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1979)
  - [PLANNED]🟦 [ISSUE #2379 - PLAYTEST 🎮 Test the whole feature: Add named color tokens with light, dark and high-contrast variants](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2379)

</details>

#### #927 Add an AudioStreamPlayerServer to manage all players

5 of 9 tasks done.

<details>
<summary>Tasks and pull requests of #927</summary>

- [IN PROGRESS]🟨 [ISSUE #927 - FEATURE 📦 Add an AudioStreamPlayerServer to manage all players](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927) (5 of 9 tasks closed)
  - [DONE]✅ [ISSUE #1944 - CODE 💻 Add the AudioStreamPlayerServer that lists and finds audio players](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1944), closed 2026-12-22 14:24
    - [MERGED]🟪 [PR #2288 - Add the AudioStreamPlayerServer that lists and finds audio players](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2288), merged 2026-12-22 14:23
  - [DONE]✅ [ISSUE #1946 - CODE 💻 Extend the AudioStreamPlayerServer with play, stop and global players](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1946), closed 2026-12-22 14:31
    - [MERGED]🟪 [PR #2299 - Extend the AudioStreamPlayerServer with play, stop and global players](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2299), merged 2026-12-22 14:31
  - [DONE]✅ [ISSUE #1950 - CODE 💻 Extend the AudioStreamPlayerServer with audio commands](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1950), closed 2026-12-22 14:54
    - [MERGED]🟪 [PR #2310 - Extend the AudioStreamPlayerServer with audio commands](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2310), merged 2026-12-22 14:54
  - [DONE]✅ [ISSUE #1953 - CODE 💻 Extend the AudioStreamPlayerServer with rows for the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1953), closed 2026-12-22 16:10
    - [MERGED]🟪 [PR #2321 - Extend the AudioStreamPlayerServer with rows for the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2321), merged 2026-12-22 16:10
  - [DONE]✅ [ISSUE #1957 - UI/UX 🎨 Add the tab Audio Players to the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1957), closed 2026-12-22 17:14
    - [MERGED]🟪 [PR #2340 - Add the tab Audio Players to the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2340), merged 2026-12-22 17:14
  - [PLANNED]🟦 [ISSUE #1961 - CODE 💻 Add the test project for controlling all audio players](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1961)
  - [PLANNED]🟦 [ISSUE #1965 - FILES 📁 Add the example project for controlling all audio players](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1965)
  - [PLANNED]🟦 [ISSUE #2370 - PLAYTEST 🎮 Test the whole feature: Add an AudioStreamPlayerServer to manage all players (part 1)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2370)
  - [PLANNED]🟦 [ISSUE #2371 - PLAYTEST 🎮 Test the whole feature: Add an AudioStreamPlayerServer to manage all players (part 2)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2371)

</details>

#### #934 Support merging static 2D colliders into chunks

1 of 12 tasks done.

<details>
<summary>Tasks and pull requests of #934</summary>

- [IN PROGRESS]🟨 [ISSUE #934 - FEATURE 📦 Support merging static 2D colliders into chunks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/934) (1 of 12 tasks closed)
  - [DONE]✅ [ISSUE #2146 - CODE 💻 Extend static bodies so that their shapes can rest](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2146), closed 2026-12-22 15:23
    - [MERGED]🟪 [PR #2319 - Extend static bodies so that their shapes can rest](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2319), merged 2026-12-22 15:23
  - [PLANNED]🟦 [ISSUE #2147 - CODE 💻 Add the CollisionChunk2D node that finds the walls in its area](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2147)
  - [PLANNED]🟦 [ISSUE #2148 - CODE 💻 Extend CollisionChunk2D with the reasons why a wall stays single](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2148)
  - [PLANNED]🟦 [ISSUE #2149 - CODE 💻 Extend CollisionChunk2D to merge the walls into one collider](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2149)
  - [PLANNED]🟦 [ISSUE #2150 - CODE 💻 Extend CollisionChunk2D to let changed walls go](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2150)
  - [PLANNED]🟦 [ISSUE #2151 - CODE 💻 Extend CollisionChunk2D with a collider per group](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2151)
  - [PLANNED]🟦 [ISSUE #2152 - CODE 💻 Add the project checks and measurements of collision chunks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2152)
  - [PLANNED]🟦 [ISSUE #2153 - UI/UX 🎨 Add the merged outline to the 2D view and the game](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2153)
  - [PLANNED]🟦 [ISSUE #2154 - UI/UX 🎨 Add the area with handles for CollisionChunk2D to the 2D view](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2154)
  - [PLANNED]🟦 [ISSUE #2155 - UI/UX 🎨 Add the numbers and reasons of CollisionChunk2D to the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2155)
  - [PLANNED]🟦 [ISSUE #2156 - FILES 📁 Add the example scenes for collision chunks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2156)
  - [PLANNED]🟦 [ISSUE #2377 - PLAYTEST 🎮 Test the whole feature: Support merging static 2D colliders into chunks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2377)

</details>

#### #928 Add AudioSpectrumTexture for live spectrum and waveform textures

2 of 9 tasks done.

<details>
<summary>Tasks and pull requests of #928</summary>

- [IN PROGRESS]🟨 [ISSUE #928 - FEATURE 📦 Add AudioSpectrumTexture for live spectrum and waveform textures](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928) (2 of 9 tasks closed)
  - [DONE]✅ [ISSUE #1976 - CODE 💻 Extend the audio mixer with a buffer for live samples](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1976), closed 2026-12-22 14:31
    - [MERGED]🟪 [PR #2298 - Extend the audio mixer with a buffer for live samples](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2298), merged 2026-12-22 14:31
  - [DONE]✅ [ISSUE #1980 - CODE 💻 Add AudioSpectrumTexture with its settings](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1980), closed 2026-12-22 14:50
    - [MERGED]🟪 [PR #2308 - Add AudioSpectrumTexture with its settings](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2308), merged 2026-12-22 14:50
  - [PLANNED]🟦 [ISSUE #1983 - CODE 💻 Extend AudioSpectrumTexture with the live spectrum and waveform of a bus](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1983)
  - [PLANNED]🟦 [ISSUE #1987 - CODE 💻 Extend AudioSpectrumTexture with players, messages and the example picture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1987)
  - [PLANNED]🟦 [ISSUE #1990 - CODE 💻 Add the project checks and the measurement of live audio textures](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1990)
  - [PLANNED]🟦 [ISSUE #1993 - UI/UX 🎨 Add the live preview of AudioSpectrumTexture to the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1993)
  - [PLANNED]🟦 [ISSUE #1997 - UI/UX 🎨 Extend the Create Shader dialog with two audio templates](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1997)
  - [PLANNED]🟦 [ISSUE #2001 - FILES 📁 Add the example with a menu, a radio and a lamp](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2001)
  - [PLANNED]🟦 [ISSUE #2372 - PLAYTEST 🎮 Test the whole feature: Add AudioSpectrumTexture for live spectrum and waveform textures](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2372)

</details>

#### #1616 Improve the Create Table window for SQLite

0 of 3 tasks done.

- [IN PROGRESS]🟨 [ISSUE #1616 - FEATURE 📦 Improve the Create Table window for SQLite](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1616) (0 of 3 tasks closed)
  - [IN PROGRESS]🟨 [ISSUE #1627 - CODE 💻 Extend the SQLite table schema with rules, class columns and foreign keys](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1627)
  - [PLANNED]🟦 [ISSUE #1630 - UI/UX 🎨 Add the SQLite table editor with Column List and Advanced](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1630)
  - [PLANNED]🟦 [ISSUE #1632 - UI/UX 🎨 Redesign the two windows that create a table](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1632)


### Merged

Features merged since 2026-12-22.

#### #963 Support transition screens from tweens

2 of 3 tasks done.

<details>
<summary>Tasks and pull requests of #963</summary>

- [IN PROGRESS]🟨 [ISSUE #963 - FEATURE 📦 Support transition screens from tweens](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) (2 of 3 tasks closed), merged 2026-12-23 13:46
  - [DONE]✅ [ISSUE #2470 - CODE 💻 Add the transition step of Tween](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2470), closed 2026-12-23 04:33
    - [MERGED]🟪 [PR #2607 - Add the transition step of Tween](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2607), merged 2026-12-23 04:33
  - [PLANNED]🟦 [ISSUE #2471 - FILES 📁 Add the checks and the house example of the transition step](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2471)
  - [DONE]✅ [ISSUE #2625 - BUGFIX 🔨 Fix the findings of the code review of tween transitions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2625), closed 2026-12-23 08:22
    - [MERGED]🟪 [PR #2627 - Fix the findings of the code review of tween transitions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2627), merged 2026-12-23 08:21
  - [MERGED]🟪 [PR #2699 - Run transition screens as a step of a Tween](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2699), merged 2026-12-23 13:46

</details>

#### #797 Add queue and heap methods to Array

8 of 11 tasks done.

<details>
<summary>Tasks and pull requests of #797</summary>

- [IN PROGRESS]🟨 [ISSUE #797 - FEATURE 📦 Add queue and heap methods to Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) (8 of 11 tasks closed), merged 2026-12-23 13:45
  - [DONE]✅ [ISSUE #1734 - CODE 💻 Extend the Array storage with free places at the front](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1734), closed 2026-12-22 06:37
    - [MERGED]🟪 [PR #2237 - Extend the Array storage with free places at the front](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2237), merged 2026-12-22 06:36
    - [MERGED]🟪 [TEST-PR #103 - Measure front calls, reading and memory of Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/103), merged 2026-12-22 06:38
  - [DONE]✅ [ISSUE #1735 - CODE 💻 Add the queue, heap and sorted insert methods to Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1735), closed 2026-12-22 07:55
    - [MERGED]🟪 [PR #2246 - Add the queue, heap and sorted insert methods to Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2246), merged 2026-12-22 07:54
    - [MERGED]🟪 [TEST-PR #107 - Check the queue, heap and sorted insert methods of Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/107), merged 2026-12-22 07:54
  - [DONE]✅ [ISSUE #1736 - CODE 💻 Add the queue, heap and sorted insert methods to Array in C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1736), closed 2026-12-22 08:43
    - [MERGED]🟪 [PR #2253 - Add the queue, heap and sorted insert methods to Array in C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2253), merged 2026-12-22 08:43
    - [MERGED]🟪 [TEST-PR #108 - Check the queue, heap and sorted insert methods of Array in C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/108), merged 2026-12-22 08:43
  - [DONE]✅ [ISSUE #1737 - CODE 💻 Add the C++ example for queues and heaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1737), closed 2026-12-22 09:17
    - [MERGED]🟪 [TEST-PR #109 - Add the C++ example for queues and heaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/109), merged 2026-12-22 09:17
  - [DONE]✅ [ISSUE #1738 - UI/UX 🎨 Add the battle example for queues and heaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1738), closed 2026-12-22 09:55
    - [MERGED]🟪 [TEST-PR #110 - Add the battle example for queues and heaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/110), merged 2026-12-22 09:55
  - [PLANNED]🟦 [ISSUE #2265 - PLAYTEST 🎮 Playtest queues and heaps in the editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2265)
  - [DONE]✅ [ISSUE #2266 - PERFORMANCE ⚡ Measure the speed of queues and heaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2266), closed 2026-12-23 13:56
  - [PLANNED]🟦 [ISSUE #2267 - REVIEW FEATURE 📝 Check the result of queues and heaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2267)
  - [IN PROGRESS]🟨 [ISSUE #2392 - BUGFIX 🔨 Fix the findings of the validation of queues and heaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2392)
    - [MERGED]🟪 [PR #2396 - Check compare functions at the start and complete the array completion](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2396), merged 2026-12-22 21:37
    - [MERGED]🟪 [TEST-PR #126 - Check functions that cannot be called in queues and heaps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/126), merged 2026-12-22 21:37
  - [DONE]✅ [ISSUE #2616 - CODE 💻 Adjust the names of the queue and priority methods of Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2616), closed 2026-12-23 04:59
    - [MERGED]🟪 [PR #2620 - Name the queue and priority methods of Array after what they do](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2620), merged 2026-12-23 04:58
  - [DONE]✅ [ISSUE #2617 - FILES 📁 Adjust the checks and examples of Array to the new names](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2617), closed 2026-12-23 05:00
  - [MERGED]🟪 [PR #2697 - Add queue and heap methods to Array](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2697), merged 2026-12-23 13:45

</details>

#### #944 Report background, focus and window changes on all platforms

9 of 11 tasks done.

<details>
<summary>Tasks and pull requests of #944</summary>

- [IN PROGRESS]🟨 [ISSUE #944 - FEATURE 📦 Report background, focus and window changes on all platforms](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) (9 of 11 tasks closed), merged 2026-12-23 11:51
  - [DONE]✅ [ISSUE #1779 - CODE 💻 Extend Window with signals for minimized, maximized and restored](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1779), closed 2026-12-22 09:19
    - [MERGED]🟪 [PR #2256 - Extend Window with signals for minimized, maximized and restored](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2256), merged 2026-12-22 09:18
  - [DONE]✅ [ISSUE #1783 - CODE 💻 Add the ApplicationServer and save when the player leaves](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1783), closed 2026-12-22 10:24
    - [MERGED]🟪 [PR #2262 - Add the ApplicationServer and save when the player leaves](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2262), merged 2026-12-22 10:24
  - [DONE]✅ [ISSUE #1787 - CODE 💻 Add the test project for background, focus and window signals](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1787), closed 2026-12-22 10:38
    - [MERGED]🟪 [TEST-PR #111 - Add the test project for background, focus and window signals](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/111), merged 2026-12-22 10:37
  - [DONE]✅ [ISSUE #1792 - CODE 💻 Extend the web export with background and an immediate save](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1792), closed 2026-12-22 12:49
    - [MERGED]🟪 [PR #2275 - Report the background on the web and save at once](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2275), merged 2026-12-22 12:49
  - [DONE]✅ [ISSUE #1797 - CODE 💻 Extend Android with picture-in-picture for the ApplicationServer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1797), closed 2026-12-22 12:42
    - [MERGED]🟪 [PR #2274 - Extend Android with picture-in-picture for the ApplicationServer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2274), merged 2026-12-22 12:42
  - [DONE]✅ [ISSUE #1802 - ART 🧱 Add the icon of Simulate Background](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1802), closed 2026-12-22 12:51
    - [MERGED]🟪 [PR #2276 - Add the icon of Simulate Background](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2276), merged 2026-12-22 12:50
  - [DONE]✅ [ISSUE #1805 - UI/UX 🎨 Add the button Simulate Background to the Game workspace](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1805), closed 2026-12-22 13:49
    - [MERGED]🟪 [PR #2280 - Add the button Simulate Background to the Game workspace](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2280), merged 2026-12-22 13:49
  - [DONE]✅ [ISSUE #1808 - FILES 📁 Add the example game of the guide](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1808), closed 2026-12-22 13:42
    - [MERGED]🟪 [TEST-PR #117 - Add the example game of App in the background](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/117), merged 2026-12-22 13:41
  - [DONE]✅ [ISSUE #2329 - BUGFIX 🔨 Add ApplicationServer to the global scope documentation](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2329), closed 2026-12-22 16:43
    - [MERGED]🟪 [PR #2332 - Add ApplicationServer to the global scope documentation](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2332), merged 2026-12-22 16:43
    - [MERGED]🟪 [TEST-PR #120 - Add the missing uid files of App in the background](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/120), merged 2026-12-22 16:42
  - [IN PROGRESS]🟨 [ISSUE #2358 - BUGFIX 🔨 Report the background when the last window is minimized on Windows](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2358)
    - [MERGED]🟪 [PR #2406 - Report the background when the last window is minimized on Windows](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2406), merged 2026-12-22 22:38
  - [PLANNED]🟦 [ISSUE #2381 - PLAYTEST 🎮 Test the whole feature: Report background, focus and window changes on all platforms](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2381)
  - [MERGED]🟪 [PR #2669 - Report background, focus and window changes on all platforms](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2669), merged 2026-12-23 11:51

</details>

#### #951 Support streaming a video into a DrawableTexture2D

6 of 8 tasks done.

<details>
<summary>Tasks and pull requests of #951</summary>

- [IN PROGRESS]🟨 [ISSUE #951 - FEATURE 📦 Support streaming a video into a DrawableTexture2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) (6 of 8 tasks closed), merged 2026-12-23 11:49
  - [DONE]✅ [ISSUE #1919 - CODE 💻 Adjust the end of a WebM film to keep its last picture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1919), closed 2026-12-22 14:29
    - [MERGED]🟪 [PR #2295 - Keep the last picture at the end of a WebM film](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2295), merged 2026-12-22 14:28
  - [DONE]✅ [ISSUE #1922 - CODE 💻 Extend VideoStreamPlayer with a target texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1922), closed 2026-12-22 15:12
    - [MERGED]🟪 [PR #2318 - Extend VideoStreamPlayer with a target texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2318), merged 2026-12-22 15:12
  - [DONE]✅ [ISSUE #1925 - CODE 💻 Add the project checks of a video in a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1925), closed 2026-12-22 16:47
    - [MERGED]🟪 [TEST-PR #121 - Add the project checks of a video in a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/121), merged 2026-12-22 16:47
  - [DONE]✅ [ISSUE #1929 - FILES 📁 Add the club example with one film on many surfaces](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1929), closed 2026-12-22 17:18
    - [MERGED]🟪 [TEST-PR #122 - Add the club example with one film on many surfaces](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/122), merged 2026-12-22 17:17
  - [PLANNED]🟦 [ISSUE #2386 - PLAYTEST 🎮 Test the whole feature: Support streaming a video into a DrawableTexture2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2386)
  - [IN PROGRESS]🟨 [ISSUE #2400 - BUGFIX 🔨 Fix the findings of the code review of video into a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2400)
    - [MERGED]🟪 [PR #2403 - Fix the findings of the code review of video into a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2403), merged 2026-12-22 22:28
  - [DONE]✅ [ISSUE #2644 - PERFORMANCE ⚡ Measure the time to write a video picture into a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2644), closed 2026-12-23 11:54
  - [DONE]✅ [ISSUE #2645 - CODE 💻 Optimize writing a video picture into a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2645), closed 2026-12-23 09:16
    - [MERGED]🟪 [PR #2648 - Optimize writing a video picture into a texture](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2648), merged 2026-12-23 09:16
  - [MERGED]🟪 [PR #2667 - Support streaming a video into a DrawableTexture2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2667), merged 2026-12-23 11:49

</details>

#### #953 Add a mute button node for games

6 of 6 tasks done.

<details>
<summary>Tasks and pull requests of #953</summary>

- [IN PROGRESS]🟨 [ISSUE #953 - FEATURE 📦 Add a mute button node for games](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953) (6 of 6 tasks closed), merged 2026-12-23 11:49
  - [DONE]✅ [ISSUE #2418 - ART 🧱 Add the two pictures of AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2418), closed 2026-12-23 02:38
    - [MERGED]🟪 [PR #2429 - Add the two pictures of AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2429), merged 2026-12-23 02:38
  - [DONE]✅ [ISSUE #2419 - CODE 💻 Add AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2419), closed 2026-12-23 02:44
    - [MERGED]🟪 [PR #2444 - Add AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2444), merged 2026-12-23 02:44
  - [DONE]✅ [ISSUE #2420 - FILES 📁 Add the checks and the audio menu example of AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2420), closed 2026-12-23 02:48
  - [DONE]✅ [ISSUE #2619 - BUGFIX 🔨 Fix the findings of the code review of AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2619), closed 2026-12-23 05:02
    - [MERGED]🟪 [PR #2621 - Fix the findings of the code review of AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2621), merged 2026-12-23 05:02
  - [DONE]✅ [ISSUE #2642 - BUGFIX 🔨 Fix the test setup of the AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2642), closed 2026-12-23 09:17
    - [MERGED]🟪 [PR #2649 - Fix the test setup of the AudioBusMuteButton](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2649), merged 2026-12-23 09:17
  - [DONE]✅ [ISSUE #2662 - BUGFIX 🔨 Fix gamepad A and the blurry big icon of the mute button](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662), closed 2026-12-23 11:51
    - [MERGED]🟪 [PR #2668 - Fix gamepad A and the blurry big icon of the mute button](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2668), merged 2026-12-23 11:50
  - [MERGED]🟪 [PR #2666 - Add a mute button node for games](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2666), merged 2026-12-23 11:49

</details>

#### #949 Add a start parameter to choose the user:// folder

4 of 7 tasks done.

<details>
<summary>Tasks and pull requests of #949</summary>

- [IN PROGRESS]🟨 [ISSUE #949 - FEATURE 📦 Add a start parameter to choose the user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949) (4 of 7 tasks closed), merged 2026-12-23 11:49
  - [DONE]✅ [ISSUE #1879 - CODE 💻 Extend OS with a chosen user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1879), closed 2026-12-22 14:15
    - [MERGED]🟪 [PR #2284 - Extend OS with a chosen user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2284), merged 2026-12-22 14:15
  - [DONE]✅ [ISSUE #1882 - CODE 💻 Add the start parameter for the user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1882), closed 2026-12-22 14:27
    - [MERGED]🟪 [PR #2292 - Add the start parameter for the user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2292), merged 2026-12-22 14:26
    - [MERGED]🟪 [TEST-PR #128 - Add the test project of the start parameter --user-dir](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/128), merged 2026-12-22 22:46
  - [DONE]✅ [ISSUE #1886 - UI/UX 🎨 Extend the game start of the editor with a folder per game](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1886), closed 2026-12-22 14:45
    - [MERGED]🟪 [PR #2305 - Extend the game start of the editor with a folder per game](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2305), merged 2026-12-22 14:45
  - [DONE]✅ [ISSUE #1888 - FILES 📁 Add the start counter example for the user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1888), closed 2026-12-22 16:10
    - [MERGED]🟪 [TEST-PR #119 - Add the start counter example for the user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/119), merged 2026-12-22 16:09
  - [PLANNED]🟦 [ISSUE #2384 - PLAYTEST 🎮 Test the whole feature: Add a start parameter to choose the user:// folder (part 1)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2384)
  - [PLANNED]🟦 [ISSUE #2385 - PLAYTEST 🎮 Test the whole feature: Add a start parameter to choose the user:// folder (part 2)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2385)
  - [IN PROGRESS]🟨 [ISSUE #2401 - BUGFIX 🔨 Fix the findings of the code review of the start parameter for the user folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2401)
    - [MERGED]🟪 [PR #2404 - Fix the findings of the code review of the start parameter for the user folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2404), merged 2026-12-22 22:29
  - [MERGED]🟪 [PR #2664 - Add a start parameter to choose the user:// folder](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2664), merged 2026-12-23 11:49

</details>

#### #925 Save and load HTTP responses as resources

5 of 5 tasks done.

<details>
<summary>Tasks and pull requests of #925</summary>

- [IN PROGRESS]🟨 [ISSUE #925 - FEATURE 📦 Save and load HTTP responses as resources](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925) (5 of 5 tasks closed), merged 2026-12-23 11:48
  - [DONE]✅ [ISSUE #2412 - CODE 💻 Extend HTTPResponse to a resource that can be saved](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2412), closed 2026-12-23 02:30
    - [MERGED]🟪 [PR #2416 - Make HTTPResponse a resource that can be saved](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2416), merged 2026-12-23 02:29
  - [DONE]✅ [ISSUE #2413 - ART 🧱 Add the icon of HTTPResponse](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2413), closed 2026-12-23 02:32
    - [MERGED]🟪 [PR #2417 - Add the icon of HTTPResponse](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2417), merged 2026-12-23 02:32
  - [DONE]✅ [ISSUE #2414 - FILES 📁 Add the test project of saved HTTP responses](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2414), closed 2026-12-23 02:36
  - [DONE]✅ [ISSUE #2415 - FILES 📁 Add the leaderboard example of saved HTTP responses](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2415), closed 2026-12-23 02:36
  - [DONE]✅ [ISSUE #2610 - BUGFIX 🔨 Fix the findings of the code review of HTTPResponse](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2610), closed 2026-12-23 04:49
    - [MERGED]🟪 [PR #2615 - Fix the findings of the code review of HTTPResponse](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2615), merged 2026-12-23 04:48
  - [MERGED]🟪 [PR #2663 - Save and load HTTP responses as resources](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2663), merged 2026-12-23 11:48

</details>

#### #1116 Add a SceneNotificationServer to send notifications to nodes

8 of 9 tasks done.

<details>
<summary>Tasks and pull requests of #1116</summary>

- [IN PROGRESS]🟨 [ISSUE #1116 - FEATURE 📦 Add a SceneNotificationServer to send notifications to nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116) (8 of 9 tasks closed), merged 2026-12-23 08:40
  - [DONE]✅ [ISSUE #1810 - CODE 💻 Add the SceneNotificationServer with its numbers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1810), closed 2026-12-22 07:46
    - [MERGED]🟪 [PR #2245 - Add the SceneNotificationServer with its numbers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2245), merged 2026-12-22 07:46
  - [DONE]✅ [ISSUE #1814 - CODE 💻 Extend the SceneNotificationServer with sending and spreading](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1814), closed 2026-12-22 09:08
    - [MERGED]🟪 [PR #2254 - Extend the SceneNotificationServer with sending and spreading](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2254), merged 2026-12-22 09:07
  - [DONE]✅ [ISSUE #1819 - CODE 💻 Extend the SceneNotificationServer with groups, types and threads](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1819), closed 2026-12-22 10:22
    - [MERGED]🟪 [PR #2261 - Extend the SceneNotificationServer with groups, types and threads](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2261), merged 2026-12-22 10:21
  - [DONE]✅ [ISSUE #1822 - CODE 💻 Extend the SceneNotificationServer with recording for the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1822), closed 2026-12-22 11:00
    - [MERGED]🟪 [PR #2269 - Extend the SceneNotificationServer with recording for the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2269), merged 2026-12-22 11:00
  - [DONE]✅ [ISSUE #1827 - CODE 💻 Add the test project of scene notifications](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1827), closed 2026-12-22 11:37
    - [MERGED]🟪 [TEST-PR #112 - Add the test project of scene notifications](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/112), merged 2026-12-22 11:37
  - [DONE]✅ [ISSUE #1830 - UI/UX 🎨 Add the Scene Notifications tab to the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1830), closed 2026-12-22 14:18
    - [MERGED]🟪 [PR #2287 - Add the Scene Notifications tab to the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2287), merged 2026-12-22 14:18
  - [DONE]✅ [ISSUE #1834 - FILES 📁 Add the guide examples of scene notifications](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1834), closed 2026-12-22 12:15
    - [MERGED]🟪 [TEST-PR #113 - Add the guide examples of scene notifications](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/113), merged 2026-12-22 12:14
  - [IN PROGRESS]🟨 [ISSUE #2349 - BUGFIX 🔨 Fix the findings of the validation of scene notifications](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2349)
    - [MERGED]🟪 [PR #2405 - Fix the findings of the validation of scene notifications](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2405), merged 2026-12-22 22:30
  - [DONE]✅ [ISSUE #2390 - PLAYTEST 🎮 Test the whole feature: Add a SceneNotificationServer to send notifications to nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2390), closed 2026-12-23 08:54
  - [MERGED]🟪 [PR #2637 - Add the SceneNotificationServer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2637), merged 2026-12-23 08:40

</details>

#### #921 Add an event bus for broadcast events

12 of 13 tasks done.

<details>
<summary>Tasks and pull requests of #921</summary>

- [IN PROGRESS]🟨 [ISSUE #921 - FEATURE 📦 Add an event bus for broadcast events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921) (12 of 13 tasks closed), merged 2026-12-23 08:38
  - [DONE]✅ [ISSUE #2192 - CODE 💻 Add the EventServer with its listeners](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2192), closed 2026-12-22 07:37
    - [MERGED]🟪 [PR #2242 - Add the EventServer with its listeners](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2242), merged 2026-12-22 07:36
  - [DONE]✅ [ISSUE #2193 - CODE 💻 Support sending events through the EventServer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2193), closed 2026-12-22 08:31
    - [MERGED]🟪 [PR #2252 - Support sending events through the EventServer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2252), merged 2026-12-22 08:30
  - [DONE]✅ [ISSUE #2194 - CODE 💻 Support declared event names with warnings and suggestions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2194), closed 2026-12-22 10:12
    - [MERGED]🟪 [PR #2260 - Support declared event names with warnings and suggestions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2260), merged 2026-12-22 10:12
  - [DONE]✅ [ISSUE #2195 - CODE 💻 Support recording events for the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2195), closed 2026-12-22 10:45
    - [MERGED]🟪 [PR #2268 - Support recording events for the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2268), merged 2026-12-22 10:45
  - [DONE]✅ [ISSUE #2196 - UI/UX 🎨 Add the Events tab of the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2196), closed 2026-12-22 13:38
    - [MERGED]🟪 [PR #2278 - Add the Events tab of the debugger](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2278), merged 2026-12-22 13:38
  - [DONE]✅ [ISSUE #2197 - CODE 💻 Test the event bus in GDScript and C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2197), closed 2026-12-22 13:46
    - [MERGED]🟪 [TEST-PR #118 - Test the event bus in GDScript and C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/118), merged 2026-12-22 13:45
  - [DONE]✅ [ISSUE #2198 - CODE 💻 Test the event bus from a GDExtension](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2198), closed 2026-12-22 18:42
    - [MERGED]🟪 [TEST-PR #123 - Test the event bus from a GDExtension](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/123), merged 2026-12-22 18:42
  - [DONE]✅ [ISSUE #2199 - FILES 📁 Add the example of the guide Broadcast Events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2199), closed 2026-12-22 13:37
    - [MERGED]🟪 [TEST-PR #116 - Add the example of the guide Broadcast Events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/116), merged 2026-12-22 13:37
  - [DONE]✅ [ISSUE #2281 - BUGFIX 🔨 Fix the crash when a freed C++ listener of a GDExtension gets an event](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2281), closed 2026-12-22 14:18
    - [MERGED]🟪 [PR #2286 - Fix the crash when a freed C++ listener gets an event](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2286), merged 2026-12-22 14:17
  - [DONE]✅ [ISSUE #2364 - PLAYTEST 🎮 Test the whole feature: Add an event bus for broadcast events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2364), closed 2026-12-23 08:53
  - [IN PROGRESS]🟨 [ISSUE #2394 - BUGFIX 🔨 Fix the findings of the code review of the event bus](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2394)
    - [MERGED]🟪 [PR #2397 - Keep freed listeners and senders of the event bus apart from new ones](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2397), merged 2026-12-22 21:52
    - [MERGED]🟪 [TEST-PR #127 - Use the new message names in the measurement of events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/127), merged 2026-12-22 21:52
  - [DONE]✅ [ISSUE #2407 - BUGFIX 🔨 Stop an endless chain of events in the event bus](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2407), closed 2026-12-23 08:54
    - [MERGED]🟪 [PR #2408 - Stop an endless chain of events in the event bus](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2408), merged 2026-12-22 22:57
  - [DONE]✅ [ISSUE #2631 - BUGFIX 🔨 Fix two tests of the event bus in a release template](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2631), closed 2026-12-23 08:37
    - [MERGED]🟪 [PR #2634 - Fix two tests of the event bus in a release template](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2634), merged 2026-12-23 08:37
  - [MERGED]🟪 [PR #2636 - Add the EventServer for broadcast events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2636), merged 2026-12-23 08:38

</details>

#### #923 Add more specific values to the Error enum

8 of 10 tasks done.

<details>
<summary>Tasks and pull requests of #923</summary>

- [IN PROGRESS]🟨 [ISSUE #923 - FEATURE 📦 Add more specific values to the Error enum](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923) (8 of 10 tasks closed), merged 2026-12-23 08:26
  - [DONE]✅ [ISSUE #1785 - CODE 💻 Add the specific errors, error_base and the project setting](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1785), closed 2026-12-22 05:53
    - [MERGED]🟪 [PR #2235 - Add the specific errors, error_base and the project setting](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2235), merged 2026-12-22 05:53
  - [DONE]✅ [ISSUE #1789 - CODE 💻 Support specific errors where engine and editor compare them](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1789), closed 2026-12-22 06:59
    - [MERGED]🟪 [PR #2240 - Accept the specific errors in engine and editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2240), merged 2026-12-22 06:58
  - [DONE]✅ [ISSUE #1795 - CODE 💻 Support exact causes for files, folders and resources](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1795), closed 2026-12-22 07:39
    - [MERGED]🟪 [PR #2244 - Name the exact cause for files, folders and saved resources](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2244), merged 2026-12-22 07:39
  - [DONE]✅ [ISSUE #1799 - CODE 💻 Support a port error for all servers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1799), closed 2026-12-22 08:15
    - [MERGED]🟪 [PR #2248 - Name a taken port for TCP, UDP, WebSocket and ENet servers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2248), merged 2026-12-22 08:14
  - [DONE]✅ [ISSUE #1803 - CODE 💻 Support exact causes in the classes of this engine](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1803), closed 2026-12-22 10:36
    - [MERGED]🟪 [PR #2263 - Name the exact causes in the classes of this engine](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2263), merged 2026-12-22 10:35
  - [DONE]✅ [ISSUE #1807 - CODE 💻 Support exact causes for files on Android](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1807), closed 2026-12-22 11:19
    - [MERGED]🟪 [PR #2271 - Support exact causes for files on Android](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2271), merged 2026-12-22 11:18
  - [DONE]✅ [ISSUE #1812 - CODE 💻 Add the test project of specific errors](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1812), closed 2026-12-22 12:17
    - [MERGED]🟪 [TEST-PR #114 - Add the test project of specific errors](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/114), merged 2026-12-22 12:17
  - [DONE]✅ [ISSUE #1817 - FILES 📁 Add the crafting and save menu example](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1817), closed 2026-12-22 12:47
    - [MERGED]🟪 [TEST-PR #115 - Add the crafting and save menu example](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/115), merged 2026-12-22 12:47
  - [PLANNED]🟦 [ISSUE #2365 - PLAYTEST 🎮 Test the whole feature: Add more specific values to the Error enum](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2365)
  - [IN PROGRESS]🟨 [ISSUE #2395 - BUGFIX 🔨 Fix the findings of the code review of the specific errors](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2395)
    - [MERGED]🟪 [PR #2399 - Fix the findings of the code review of the specific errors](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2399), merged 2026-12-22 22:16
  - [MERGED]🟪 [PR #2633 - Add specific errors to the Error enum](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2633), merged 2026-12-23 08:26

</details>

#### #922 Add a tag bitmask for nodes next to string groups

5 of 8 tasks done.

<details>
<summary>Tasks and pull requests of #922</summary>

- [IN PROGRESS]🟨 [ISSUE #922 - FEATURE 📦 Add a tag bitmask for nodes next to string groups](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922) (5 of 8 tasks closed), merged 2026-12-23 08:25
  - [DONE]✅ [ISSUE #1740 - CODE 💻 Add node tags with names, checks and lists of nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1740), closed 2026-12-22 06:29
    - [MERGED]🟪 [PR #2236 - Add node tags with names, checks and lists of nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2236), merged 2026-12-22 06:29
  - [DONE]✅ [ISSUE #1741 - UI/UX 🎨 Add node tags to the inspector and the Scene dock](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1741), closed 2026-12-22 07:10
    - [MERGED]🟪 [PR #2241 - Add node tags to the inspector and the Scene dock](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2241), merged 2026-12-22 07:10
  - [DONE]✅ [ISSUE #1743 - CODE 💻 Add the test project and the examples of node tags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1743), closed 2026-12-22 07:36
    - [MERGED]🟪 [TEST-PR #106 - Add the test project and the examples of node tags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/106), merged 2026-12-22 07:36
  - [PLANNED]🟦 [ISSUE #2249 - PLAYTEST 🎮 Playtest node tags in the editor](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2249)
  - [PLANNED]🟦 [ISSUE #2250 - PERFORMANCE ⚡ Measure the cost of node tags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2250)
  - [DONE]✅ [ISSUE #2251 - BUGFIX 🔨 Offer the tag names for every node while typing](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2251), closed 2026-12-22 09:09
    - [MERGED]🟪 [PR #2255 - Offer the node tag names for variables which have only a type](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2255), merged 2026-12-22 09:08
  - [PLANNED]🟦 [ISSUE #2257 - REVIEW FEATURE 📝 Check the result of node tags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2257)
  - [DONE]✅ [ISSUE #2391 - BUGFIX 🔨 Fix the findings of the validation of node tags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2391), closed 2026-12-23 08:53
    - [MERGED]🟪 [PR #2393 - Fix the tooltip, the read-only arrow and the names of node tags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2393), merged 2026-12-22 21:24
    - [MERGED]🟪 [TEST-PR #125 - Check the list field of node tags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/125), merged 2026-12-22 21:24
  - [MERGED]🟪 [PR #2632 - Add node tags, a tag bitmask for nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2632), merged 2026-12-23 08:25

</details>

#### #966 Add TimeSpan Datatype and TimeSpanPicker Control

21 of 22 tasks done.

<details>
<summary>Tasks and pull requests of #966</summary>

- [IN PROGRESS]🟨 [ISSUE #966 - FEATURE 📦 Add TimeSpan Datatype and TimeSpanPicker Control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966) (21 of 22 tasks closed), merged 2026-12-23 01:24
  - [DONE]✅ [ISSUE #2077 - CODE 💻 Add the TimeSpan struct for one duration](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2077), closed 2026-12-22 05:33
    - [MERGED]🟪 [PR #2234 - Add the TimeSpan struct for one duration](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2234), merged 2026-12-22 05:33
  - [DONE]✅ [ISSUE #2079 - CODE 💻 Add TimeSpan as a Variant type](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2079), closed 2026-12-22 07:37
    - [MERGED]🟪 [PR #2243 - Add TimeSpan as a Variant type](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2243), merged 2026-12-22 07:37
  - [DONE]✅ [ISSUE #2081 - CODE 💻 Add saving and loading of TimeSpan values](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2081), closed 2026-12-22 08:08
    - [MERGED]🟪 [PR #2247 - Save and load TimeSpan values as text, binary and JSON](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2247), merged 2026-12-22 08:07
  - [DONE]✅ [ISSUE #2085 - CODE 💻 Extend GDScript with TimeSpan and a warning for a changed copy](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2085), closed 2026-12-22 09:38
    - [MERGED]🟪 [PR #2258 - Extend GDScript with TimeSpan and a warning for a changed copy](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2258), merged 2026-12-22 09:38
  - [DONE]✅ [ISSUE #2087 - CODE 💻 Add the TimeSpan struct to C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2087), closed 2026-12-22 10:01
    - [MERGED]🟪 [PR #2259 - Add the TimeSpan struct to C#](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2259), merged 2026-12-22 10:01
  - [DONE]✅ [ISSUE #2089 - CODE 💻 Extend the C# TimeSpan with text and changes in place](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2089), closed 2026-12-22 10:37
    - [MERGED]🟪 [PR #2264 - Add text and changes in place to the C# TimeSpan](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2264), merged 2026-12-22 10:37
  - [DONE]✅ [ISSUE #2091 - CODE 💻 Extend the C# bindings with TimeSpan](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2091), closed 2026-12-22 11:12
    - [MERGED]🟪 [PR #2270 - Extend the C# bindings with TimeSpan](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2270), merged 2026-12-22 11:12
  - [DONE]✅ [ISSUE #2094 - ART 🧱 Add the icons of TimeSpan and its controls](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2094), closed 2026-12-22 11:24
    - [MERGED]🟪 [PR #2272 - Add the icons of TimeSpan and its controls](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2272), merged 2026-12-22 11:23
  - [DONE]✅ [ISSUE #2097 - UI/UX 🎨 Add the TimeSpan row to the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2097), closed 2026-12-22 13:47
    - [MERGED]🟪 [PR #2279 - Add the TimeSpan row to the inspector](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2279), merged 2026-12-22 13:47
  - [DONE]✅ [ISSUE #2100 - UI/UX 🎨 Add the number field of the pickers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2100), closed 2026-12-22 14:14
    - [MERGED]🟪 [PR #2283 - Add the number field of the pickers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2283), merged 2026-12-22 14:14
  - [DONE]✅ [ISSUE #2103 - UI/UX 🎨 Add the TimeSpanPicker control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2103), closed 2026-12-22 14:27
    - [MERGED]🟪 [PR #2294 - Add the TimeSpan picker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2294), merged 2026-12-22 14:27
  - [DONE]✅ [ISSUE #2106 - UI/UX 🎨 Extend the TimeSpanPicker with negative durations and the limit line](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2106), closed 2026-12-22 14:57
    - [MERGED]🟪 [PR #2312 - Extend the TimeSpanPicker with negative durations and the limit line](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2312), merged 2026-12-22 14:57
  - [DONE]✅ [ISSUE #2109 - UI/UX 🎨 Add the TimeSpanPickerButton control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2109), closed 2026-12-22 17:01
    - [MERGED]🟪 [PR #2338 - Add the TimeSpanPickerButton control](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2338), merged 2026-12-22 17:00
  - [DONE]✅ [ISSUE #2112 - UI/UX 🎨 Add the TimeSpanDialog window](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2112), closed 2026-12-22 17:38
    - [MERGED]🟪 [PR #2352 - Add the TimeSpanDialog window](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2352), merged 2026-12-22 17:38
  - [DONE]✅ [ISSUE #2115 - FILES 📁 Add the test project and the guide example of durations](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2115), closed 2026-12-22 21:16
    - [MERGED]🟪 [TEST-PR #124 - Add the test project and the guide example of durations](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/124), merged 2026-12-22 21:15
  - [DONE]✅ [ISSUE #2388 - PLAYTEST 🎮 Test the whole feature: Add TimeSpan Datatype and TimeSpanPicker Control (part 1)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2388), closed 2026-12-23 01:22
  - [DONE]✅ [ISSUE #2389 - PLAYTEST 🎮 Test the whole feature: Add TimeSpan Datatype and TimeSpanPicker Control (part 2)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2389), closed 2026-12-23 01:22
  - [DONE]✅ [ISSUE #2398 - BUGFIX 🔨 Fix the findings of the code review of TimeSpan](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2398), closed 2026-12-23 01:22
    - [MERGED]🟪 [PR #2402 - Fix the findings of the code review of TimeSpan](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2402), merged 2026-12-22 22:27
  - [DONE]✅ [ISSUE #2409 - BUGFIX 🔨 Fix the sizes and hidden fields of the TimeSpan controls](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2409), closed 2026-12-23 01:05
    - [MERGED]🟪 [PR #2410 - Fix the first size of the TimeSpanDialog and the tests of the TimeSpan controls](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2410), merged 2026-12-23 01:05
  - [DONE]✅ [ISSUE #2639 - BUGFIX 🔨 Let stock godot-cpp compile against the API dump again](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2639), closed 2026-12-23 12:34
    - [MERGED]🟪 [PR #2677 - Let stock godot-cpp compile against the API dump again](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2677), merged 2026-12-23 12:34
  - [DONE]✅ [ISSUE #2687 - UI/UX 🎨 Make the TimeSpanPicker smaller and calmer](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2687), closed 2026-12-23 13:25
    - [MERGED]🟪 [PR #2689 - Make the TimeSpanPicker smaller and its minus clear](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2689), merged 2026-12-23 13:24
  - [IN PROGRESS]🟨 [ISSUE #2701 - BUGFIX 🔨 Use std_size in the test of the API dump](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2701)
    - [MERGED]🟪 [PR #2702 - Use std_size in the test of the API dump](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2702), merged 2026-12-23 13:49
  - [MERGED]🟪 [PR #2411 - Add TimeSpan and the controls to set a duration](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/2411), merged 2026-12-23 01:24
  - [MERGED]🟪 [TEST-PR #129 - Add the test project of durations](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/129), merged 2026-12-23 01:25

</details>

#### #947 Fix the crash at quit caused by static Callables bound to nodes

3 of 3 tasks done.

<details>
<summary>Tasks and pull requests of #947</summary>

- [DONE]✅ [ISSUE #947 - FEATURE 📦 Fix the crash at quit caused by static Callables bound to nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/947) (3 of 3 tasks closed), merged 2026-12-22 06:55
  - [DONE]✅ [ISSUE #1754 - CODE 💻 Add the test project that guards the quit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1754), closed 2026-12-22 04:56
    - [MERGED]🟪 [TEST-PR #102 - Add the test project that guards the quit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/102), merged 2026-12-22 04:56
    - [MERGED]🟪 [TEST-PR #104 - Free the node long before the quit in the static callables checks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/104), merged 2026-12-22 06:50
  - [DONE]✅ [ISSUE #2238 - REVIEW FEATURE 📝 Check the result of the crash at quit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2238), closed 2026-12-22 06:51
  - [DONE]✅ [ISSUE #2239 - FINALIZE 🏁 Finalize the crash at quit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2239), closed 2026-12-22 06:55
  - [MERGED]🟪 [TEST-PR #105 - Check that filled static variables do not crash the game at quit](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/pull/105), merged 2026-12-22 06:54

</details>


### Not started

<details>
<summary>23 planned features</summary>

- [PLANNED]🟦 [ISSUE #919 - FEATURE 📦 Load and save large data files in the background](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919) (16 tasks)
- [PLANNED]🟦 [ISSUE #932 - EPIC 🧩 Draw thousands of Y-sorted sprites with one node](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932) (15 tasks)
- [PLANNED]🟦 [ISSUE #936 - FEATURE 📦 Support OpenStreetMap data and map nodes](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936) (13 tasks)
- [PLANNED]🟦 [ISSUE #937 - FEATURE 📦 Add charts that show data in a running game](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937) (12 tasks)
- [PLANNED]🟦 [ISSUE #939 - FEATURE 📦 Add toast notifications](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939) (7 tasks)
- [PLANNED]🟦 [ISSUE #945 - FEATURE 📦 Support 64 collision layers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945) (1 task)
- [PLANNED]🟦 [ISSUE #954 - FEATURE 📦 Add TexturePath2D and TexturePath3D for a texture band along a path](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/954) (5 tasks)
- [PLANNED]🟦 [ISSUE #955 - FEATURE 📦 Add a CallablePad that calls functions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/955) (3 tasks)
- [PLANNED]🟦 [ISSUE #956 - FEATURE 📦 Add MIDI output to devices](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/956) (no tasks yet)
- [PLANNED]🟦 [ISSUE #957 - FEATURE 📦 Add a PianoRoll control and a read-only MIDI dock](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/957) (no tasks yet)
- [PLANNED]🟦 [ISSUE #958 - FEATURE 📦 Add recording of GIF and WebM in the editor and at runtime](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958) (11 tasks)
- [PLANNED]🟦 [ISSUE #959 - FEATURE 📦 Add info overlays to screenshots](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/959) (5 tasks)
- [PLANNED]🟦 [ISSUE #960 - FEATURE 📦 Add a guide for skill trees, quests, recipes and star maps](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960) (3 tasks)
- [PLANNED]🟦 [ISSUE #961 - FEATURE 📦 Add CollisionChunk3D for merged static colliders](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/961) (10 tasks)
- [PLANNED]🟦 [ISSUE #962 - FEATURE 📦 Add a container that adapts its layout to the screen size](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962) (5 tasks)
- [PLANNED]🟦 [ISSUE #1115 - FEATURE 📦 Add a DeviceNotificationServer for messages of the device](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115) (6 tasks)
- [PLANNED]🟦 [ISSUE #1239 - FEATURE 📦 Add an EventPad that sends events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239) (3 tasks)
- [PLANNED]🟦 [ISSUE #1417 - FEATURE 📦 Add VideoStreamTransition for changes between videos](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417) (8 tasks)
- [PLANNED]🟦 [ISSUE #1564 - FEATURE 📦 Add VideoStreamPlaylist for videos that play one after the other](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564) (7 tasks)
- [PLANNED]🟦 [ISSUE #1577 - FEATURE 📦 Add next, previous and any track to audio playlists](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1577) (3 tasks)
- [PLANNED]🟦 [ISSUE #1589 - FEATURE 📦 Run audio commands on a player or a speaker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589) (4 tasks)
- [PLANNED]🟦 [ISSUE #1602 - FEATURE 📦 Run video commands on a film player](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1602) (4 tasks)
- [PLANNED]🟦 [ISSUE #1617 - FEATURE 📦 Keep table rules when the SQLite dock rebuilds a table](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1617) (3 tasks)

</details>

---

## Red or not tested

- Truely0.4.0-Dev1: red, std::size on Linux. The fix [#2701](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2701) is merged, no run has proven it yet. The macOS and iOS jobs seen so far were cancelled.
- [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797), [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963): built and tested on Windows only. The whole unit test suite has not run.
- [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920), [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942): fixed after they were red, not tested yet. The smaller pickers ([#2687](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2687), [#2688](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2688)) are not tested.
- [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316): a compiler warning in its tests would be red on GitHub.
- TimeSpan: the data mapping for CSV, JSON, SQLite, binary and Parquet refuses it, not tested.
- [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948): `FileAccess.OpenEncrypted()` in C# gives no warning in a real export.
- [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925), [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944), [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949), [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951), [#953](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953): not tested on the web, on phones, Linux and macOS.
- [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950): collecting the class names of 5000 scripts takes 1.487 s, expected at most 1 s. For 100 scripts 0.094 s, expected at most 0.05 s.
- [#1116](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1116): nobody has scrolled a list of 200 paths yet. The flood test meets the requirement.
- [#921](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921): the suggestions of event names in the script editor are not played, only unit tested.
- [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922): creating nodes may cost at most 2 % more, this could not be decided. Web is not tested.
- [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923): a full disk, Android and a new project are not tested.
- [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920), [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942), [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316), [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551), [#2662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2662): the common build is running, not tested yet. [#948](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/948), [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950), [#786](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/786): not in a build yet.

---

## Decided by the AI

Choices the plans left open. Any of them can still be changed.

### [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551) Add an ApplicationParameterServer to read the start parameters

- Quotes around a typed start parameter are removed before the start, on every system. Before, some of them reached the game. This can change what an existing project gets.
- `--path` given twice: the second starts from the first, as in the engine.

### [#920](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/920) Add DateTime Datatype and DateTimePicker Control

- In the inspector a date changes once, when its popup closes, so one popup is one undo step.
- The calendar is 263 px high, and 347 px for touch, as in the pictures of the MOCKUP. Its text says 269 and 353 px.
- From right to left, L1 and R1 of the gamepad lie like the arrows of the header: L1 is the next month there.
- A gamepad leaves the days with Up in the first row, and with Down in the last one or before a grey day.

### [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951) Support streaming a video into a DrawableTexture2D

- The texture is only cleared first when bars stay beside the video. The CONCEPT said always, but that was too slow. The picture is the same.

### [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932) Draw thousands of Y-sorted sprites with one node

- The "+" tile of the Sprite Layer dock opens a file dialog for the same files as a drop.
- Delete removes the selected entries of the dock, in one undo step.
- For a layer without a SpriteSet, the Scene dock shows the same sentence as the Sprite Layer dock (state 1 of [#1514](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1514)).
- `sprite_data` holds a head, the animation names, then 35 bytes per sprite, little-endian.

### [#961](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/961) Add CollisionChunk3D for merged static colliders

- Each `SkipReason` has one short text in the Inspector.
- The Inspector lists three single walls by name, then "N more".
- The groups use a fixed list of 8 colors, repeated from the ninth group.

### [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936) Support OpenStreetMap data and map nodes

- Every closed line is an area, unless it has `highway`, `barrier`, `railway` or `waterway`. `area` = `yes` or `no` wins.
- A category of your own takes the rule of the first of its `tag_values` that the built-in look knows. Empty or unknown: no rule, except `building`.
- The tooltip of Attribution Visible is the text of its class page.

### [#937](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/937) Add charts that show data in a running game

- Until [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938) is there, charts have the colors of the MOCKUP, dark theme only: series 1 to 4 `#4cc2ff`, `#ffb545`, `#5fd38d`, `#ff8ab5`, labels `#b4b4b4`, grid `#3e3e3e`, axes `#959595`, titles `#ffffff`.
- Series 5 to 8, which no picture shows: `#b39dff`, `#ff7b6b`, `#4fd8c8`, `#d8d86a`.
- Charts get no icons of their own, they show the one of `Control`.

### [#1564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1564) Add VideoStreamPlaylist for videos that play one after the other

- Which rule wins is decided per side: film, then list, then empty. After that the usual order of the rules.

### [#955](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/955) Add a CallablePad that calls functions

- `CallablePad` has `set_*()` and `get_*()` for each property, as `CallableButton`.

### [#1239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239) Add an EventPad that sends events

- The three classes have `set_*()` and `get_*()` for each property, as `NamedCall`.

### [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963) Support transition screens from tweens

- A skipped step of a transition uses up its frame, so an endless loop with a wrong path cannot hang.
- One extra covered frame is drawn after the callback of a transition.
- A screen scene that cannot be instantiated gives an error text, also in `change_scene_with_transition()`.

### [#797](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/797) Add queue and heap methods to Array

- `heap_push`, `heap_pop` and `heap_peek` are now `enqueue_by_priority`, `dequeue_by_priority` and `peek_by_priority`, with `_custom` for an own order.
- New beside the Godot names, as you wished: `add_front`, `add_back`, `push`, `remove_front`, `remove_back`. The AI added `pop`, `peek_front` and `peek_back`.

### [#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942) Add a Stopwatch class for performance measurement

- C# gets a small own part of `Stopwatch`, so that `GD.Print(stopwatch)` shows the time.

---

## Symbols

| Status | Meaning |
|---|---|
| DONE ✅ | The issue is closed and finished. |
| MERGED 🟪 | The pull request is merged. |
| REVIEW 👀 | The pull request is ready to be checked. |
| DRAFT 📝 | The pull request is not ready yet. |
| IN PROGRESS 🟨 | The issue is open and has a branch or a pull request. |
| PLANNED 🟦 | The issue is open and has no branch or pull request yet. |
| FAILED ❌ | A check of the pull request is red. |
| REJECTED 🟥 | Closed without a result. |

More: [Status and Reports](Workflow-Status-and-Reports).

## How this page is made

The AI agent that leads the work writes this page anew when the state changes, for example when a build starts or a feature is merged. A script reads issues and pull requests from GitHub; builds, pauses, decisions and questions come from the notes of the agent. All times are German local time (Europe/Berlin).

---

**Part of:** [Agentic Workflows](Agentic-Workflows)
