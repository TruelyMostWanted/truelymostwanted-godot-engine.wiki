# Performance recorder

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#78](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/78) [#79](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/79) [#80](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/80) [!111](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/111) [!160](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/160) [!181](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/181)

Find out how long each frame took on the player's phone or in the browser, in a release export, and fail a CI run when the game gets slower. `PerformanceRecorder` records one row per frame into a ring buffer and a CSV file, sums up the run (mean, percentiles, hitches) and checks it against a performance budget.

To follow along, open the folder `performance-recorder/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/performance-recorder): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`60_fps_budget.tres`, `dotnet_profile.tres`, `frame_timing_profile.tres`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Record frame times to a CSV file](#record-frame-times-to-a-csv-file)<br>
3\. [Choose the columns](#choose-the-columns)<br>
4\. [Record your own values](#record-your-own-values)<br>
5\. [Record a benchmark from the command line](#record-a-benchmark-from-the-command-line)<br>
6\. [Keep only the seconds before a hitch](#keep-only-the-seconds-before-a-hitch)<br>
7\. [Read the statistics of a run](#read-the-statistics-of-a-run)<br>
8\. [Count hitches](#count-hitches)<br>
9\. [Write the statistics as JSON](#write-the-statistics-as-json)<br>
10\. [Create a performance budget](#create-a-performance-budget)<br>
11\. [Check a performance budget in CI](#check-a-performance-budget-in-ci)<br>
12\. [Record .NET garbage collection](#record-net-garbage-collection)<br>
13\. [Keep the rows on mobile and download them on the Web](#keep-the-rows-on-mobile-and-download-them-on-the-web)<br>
14\. [Add a metric source in a C++ module](#add-a-metric-source-in-a-c-module)<br>
15\. [Further](#further)<br>
&emsp;15.1\. [Platforms](#platforms)<br>
&emsp;15.2\. [Limitations](#limitations)<br>
&emsp;15.3\. [Related](#related)
<!-- /toc -->

## How it works

`Performance` monitors show the maximum of the last second, and the debugger profiler exists only in debug builds. The recorder instead writes one row per frame (or every N frames): engine timings, `Performance` monitors, [process memory](Process-Memory), GPU time, values your game pushes, and metric sources of engine modules such as .NET. All memory is allocated in `start()`; a row costs no allocation and no lock. While it records, the recorder also keeps the count, minimum, maximum, sum and a histogram of every column, so `get_summary()` covers the whole run, even when it is longer than the ring buffer. A `PerformanceBudget` resource turns the summary into pass or fail. A `PerformanceRecordingProfile` resource chooses columns, intervals and the output file.

Full API: [PerformanceRecorder](Class-PerformanceRecorder), [PerformanceRecordingProfile](Class-PerformanceRecordingProfile), [PerformanceSummary](Class-PerformanceSummary), [PerformanceColumnSummary](Class-PerformanceColumnSummary), [PerformanceBudget](Class-PerformanceBudget), [PerformanceBudgetRule](Class-PerformanceBudgetRule), [PerformanceBudgetResult](Class-PerformanceBudgetResult), [PerformanceBudgetFailure](Class-PerformanceBudgetFailure).

## Record frame times to a CSV file

Without a profile, the recorder writes the default columns to `user://performance/<date>_<time>.csv`.

**GDScript**
```gdscript
func _ready() -> void:
	PerformanceRecorder.recording_stopped.connect(func(path: String) -> void: print("CSV written to ", path))
	PerformanceRecorder.start()

func _exit_tree() -> void:
	PerformanceRecorder.stop()
```

**C#**
```csharp
public override void _Ready()
{
    PerformanceRecorder.RecordingStopped += path => GD.Print($"CSV written to {path}");
    PerformanceRecorder.Start();
}

public override void _ExitTree()
{
    PerformanceRecorder.Stop();
}
```

**C++ (GDExtension)**
```cpp
void Game::_ready() {
	PerformanceRecorder::get_singleton()->start();
}

void Game::_exit_tree() {
	PerformanceRecorder::get_singleton()->stop();
}
```

The first rows of a headless run (times in microseconds, memory in bytes):

```csv
frame,time_usec,frame_time,process_time,physics_time,physics_steps,process_memory,recorder_time,time/fps,memory/static,object/objects,object/nodes,raster/total_objects_drawn,raster/total_primitives_drawn,raster/total_draw_calls,video/video_mem
0,13654,357,20,333,1,124194816,12,1,48318128,1746,1,0,0,0,0
1,13670,6,5,0,0,124194816,1,1,48318128,1746,1,0,0,0,0
```

`frame_time` is the engine's work in the frame (physics, process and rendering), without waiting for V-Sync. A value that is missing (for example a metric that was never set) is an empty cell.

## Choose the columns

Create a `PerformanceRecordingProfile` in the Inspector (**New Resource... > PerformanceRecordingProfile**) and save it as `.tres`, or build it in code. `builtins` are engine values, `monitors` are `Performance` monitors: the Inspector lists both by name, so you check the ones you want instead of typing monitor numbers. **Output Path** has a file picker for `.csv` files.

The Inspector groups the profile into columns, sampling, output and summary; this profile records the chosen columns every second frame to `user://perf/`.

![Inspector of a PerformanceRecordingProfile: Columns, Sampling, Output with the output path, and Summary](images/Performance-Recorder/insp-performance-recording-profile.png)

**GDScript**
```gdscript
var profile := PerformanceRecordingProfile.new()
profile.builtins = [PerformanceRecorder.BUILTIN_FRAME_TIME, PerformanceRecorder.BUILTIN_GPU_TIME, PerformanceRecorder.BUILTIN_PROCESS_MEMORY]
profile.monitors = [Performance.TIME_FPS, Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME]
profile.sample_interval_frames = 2 # one row every second frame
profile.output_path = "user://perf/{platform}_{date}_{time}.csv"
PerformanceRecorder.start(profile)
```

**C#**
```csharp
var profile = new PerformanceRecordingProfile
{
    Builtins = [(int)PerformanceRecorder.Builtin.FrameTime, (int)PerformanceRecorder.Builtin.GpuTime, (int)PerformanceRecorder.Builtin.ProcessMemory],
    Monitors = [(int)Performance.Monitor.TimeFps, (int)Performance.Monitor.RenderTotalDrawCallsInFrame],
    SampleIntervalFrames = 2,
    OutputPath = "user://perf/{platform}_{date}_{time}.csv",
};
PerformanceRecorder.Start(profile);
```

**C++ (GDExtension)**
```cpp
Ref<PerformanceRecordingProfile> profile;
profile.instantiate();
PackedInt32Array builtins;
builtins.push_back(PerformanceRecorder::BUILTIN_FRAME_TIME);
builtins.push_back(PerformanceRecorder::BUILTIN_GPU_TIME);
builtins.push_back(PerformanceRecorder::BUILTIN_PROCESS_MEMORY);
profile->set_builtins(builtins);
profile->set_sample_interval_frames(2);
profile->set_output_path("user://perf/{platform}_{date}_{time}.csv");
PerformanceRecorder::get_singleton()->start(profile);
```

The columns of every builtin are listed in [PerformanceRecorder](Class-PerformanceRecorder#enum-builtin). Set `include_custom_monitors` to record your `Performance` custom monitors too. With a .NET build this also records the `dotnet/...` monitors.

## Record your own values

Register a metric once and set it whenever it changes. A gauge keeps its value; a counter is summed and reset after each row. `set_metric()` and `add_metric()` work from any thread.

**GDScript**
```gdscript
var enemies_id := PerformanceRecorder.register_metric(&"enemies_alive")
var spawned_id := PerformanceRecorder.register_metric(&"enemies_spawned", PerformanceRecorder.METRIC_COUNTER)

func _process(_delta: float) -> void:
	PerformanceRecorder.set_metric(enemies_id, get_tree().get_node_count_in_group(&"enemies"))

func spawn_enemy() -> void:
	PerformanceRecorder.add_metric(spawned_id, 1)
```

**C#**
```csharp
private readonly int _enemiesId = PerformanceRecorder.RegisterMetric("enemies_alive");
private readonly int _spawnedId = PerformanceRecorder.RegisterMetric("enemies_spawned", PerformanceRecorder.MetricKind.Counter);

public override void _Process(double delta)
{
    PerformanceRecorder.SetMetric(_enemiesId, GetTree().GetNodeCountInGroup("enemies"));
}

private void SpawnEnemy() => PerformanceRecorder.AddMetric(_spawnedId, 1);
```

**C++ (GDExtension)**
```cpp
PerformanceRecorder *recorder = PerformanceRecorder::get_singleton();
int enemies_id = recorder->register_metric("enemies_alive");
int spawned_id = recorder->register_metric("enemies_spawned", PerformanceRecorder::METRIC_COUNTER);
// Each frame:
recorder->set_metric(enemies_id, get_tree()->get_node_count_in_group("enemies"));
// For each new enemy:
recorder->add_metric(spawned_id, 1);
```

The columns are fixed in `start()`: register metrics before, or list their names in the profile's `metrics`.

## Record a benchmark from the command line

The options also work with release export templates:

```powershell
game.exe --record-performance user://bench.csv --record-performance-profile res://perf/bench.tres --fixed-fps 60 --quit-after 3600
```

`--fixed-fps` gives every frame the same delta, and `--quit-after` stops after 3600 frames; the last rows are written when the engine quits. To record in every run of an export instead, use the project settings under **Debug > Performance Recording** (with **Advanced Settings** on). Feature tags limit it to some exports, for example `debug/performance_recording/enabled.web` = `false`.

![Project Settings, section Debug > Performance Recording](images/Performance-Recorder/ps-debug-performance-recording.png)

## Keep only the seconds before a hitch

With `flush_interval_frames = 0`, nothing is written until `flush()`, and the ring buffer keeps the last `buffer_frames` rows.

**GDScript**
```gdscript
func _ready() -> void:
	var profile := PerformanceRecordingProfile.new()
	profile.flush_interval_frames = 0
	profile.buffer_frames = 600 # 10 s at 60 FPS
	profile.output_path = "user://hitches/{date}_{time}.csv"
	PerformanceRecorder.start(profile)

func _process(delta: float) -> void:
	if delta > 0.1:
		PerformanceRecorder.flush() # writes the last 600 rows
```

**C#**
```csharp
public override void _Process(double delta)
{
    if (delta > 0.1)
    {
        PerformanceRecorder.Flush();
    }
}
```

**C++ (GDExtension)**
```cpp
void Game::_process(double p_delta) {
	if (p_delta > 0.1) {
		PerformanceRecorder::get_singleton()->flush();
	}
}
```

`get_column(&"frame_time")` returns the rows in the buffer, oldest first, for example for an in-game graph.

## Read the statistics of a run

Call `get_summary()` while recording or after `stop()`. Times are in microseconds.

**GDScript**
```gdscript
PerformanceRecorder.stop()
var summary := PerformanceRecorder.get_summary()
var frame_time := summary.get_column("frame_time")
print("%d frames, mean %.0f us, max %.0f us" % [summary.get_frame_count(), frame_time.get_mean(), frame_time.get_maximum()])
```

**C#**
```csharp
PerformanceRecorder.Stop();
PerformanceSummary summary = PerformanceRecorder.GetSummary();
PerformanceColumnSummary frameTime = summary.GetColumn("frame_time");
GD.Print($"{summary.GetFrameCount()} frames, mean {frameTime.GetMean():F0} us, max {frameTime.GetMaximum():F0} us");
```

**C++ (GDExtension)**
```cpp
PerformanceRecorder::get_singleton()->stop();
Ref<PerformanceSummary> summary = PerformanceRecorder::get_singleton()->get_summary();
Ref<PerformanceColumnSummary> frame_time = summary->get_column("frame_time");
UtilityFunctions::print(summary->get_frame_count(), " frames, mean ", frame_time->get_mean(), " us");
```

Output of a short headless run:

```text
119 frames, mean 360 us, max 40385 us
```

`get_p50()`, `get_p95()`, `get_p99()` and `get_percentile(99.9)` give percentiles. `get_histogram(PackedFloat64Array([8333.0, 16667.0, 33333.0]))` counts the frames up to 120, 60 and 30 FPS and slower. Percentiles are exact while the whole run fits in the ring buffer; for longer runs they come from the histogram and are within about 9 % of the exact value. Minimum, maximum and mean are always exact.

## Count hitches

A hitch is a frame slower than the profile's `hitch_threshold_usec` (50 ms by default, `0` turns it off). Every frame is checked, also between two sampled rows.

**GDScript**
```gdscript
var profile := PerformanceRecordingProfile.new()
profile.hitch_threshold_usec = 33333 # slower than 30 FPS
PerformanceRecorder.start(profile)
# Later:
var summary := PerformanceRecorder.get_summary()
print("%d hitches, in frames %s" % [summary.get_hitch_count(), summary.get_hitch_frames()])
```

**C#**
```csharp
var profile = new PerformanceRecordingProfile { HitchThresholdUsec = 33333 };
PerformanceRecorder.Start(profile);
// Later:
PerformanceSummary summary = PerformanceRecorder.GetSummary();
GD.Print($"{summary.GetHitchCount()} hitches, in frames {string.Join(", ", summary.GetHitchFrames())}");
```

**C++ (GDExtension)**
```cpp
Ref<PerformanceRecordingProfile> profile;
profile.instantiate();
profile->set_hitch_threshold_usec(33333);
PerformanceRecorder::get_singleton()->start(profile);
// Later:
Ref<PerformanceSummary> summary = PerformanceRecorder::get_singleton()->get_summary();
UtilityFunctions::print(summary->get_hitch_count(), " hitches");
```

Output of the run above, where frame 29 was delayed by 40 ms:

```text
1 hitches, in frames [29]
```

## Write the statistics as JSON

With `write_summary_json`, `stop()` writes `<csv name>.summary.json` next to the CSV. `get_summary().to_text()` returns the same JSON.

**GDScript**
```gdscript
var profile := PerformanceRecordingProfile.new()
profile.output_path = "user://perf/run.csv"
profile.write_summary_json = true
PerformanceRecorder.start(profile)
```

**C#**
```csharp
var profile = new PerformanceRecordingProfile { OutputPath = "user://perf/run.csv", WriteSummaryJson = true };
PerformanceRecorder.Start(profile);
```

**C++ (GDExtension)**
```cpp
Ref<PerformanceRecordingProfile> profile;
profile.instantiate();
profile->set_output_path("user://perf/run.csv");
profile->set_write_summary_json(true);
PerformanceRecorder::get_singleton()->start(profile);
```

`user://perf/run.summary.json` of the run above, with only the `frame_time` column (the file has one entry per column):

```json
{
	"frame_count": 119,
	"recorded_frame_count": 119,
	"duration_usec": 1970671,
	"percentiles_exact": true,
	"hitches": {
		"threshold_usec": 33333,
		"count": 1,
		"frames": [
			29
		]
	},
	"columns": {
		"frame_time": {
			"count": 119,
			"min": 1.0,
			"max": 40385.0,
			"avg": 360.285714285714,
			"p50": 15.0,
			"p95": 40.1,
			"p99": 304.619999999998
		}
	},
	"frame_time_histogram": {
		"limits_usec": [
			4167.0,
			8333.0,
			16667.0,
			33333.0,
			50000.0,
			100000.0
		],
		"counts": [
			118,
			0,
			0,
			0,
			1,
			0,
			0
		]
	}
}
```

## Create a performance budget

A budget is a list of rules: a column, a statistic (minimum, maximum, mean, percentile or hitch count) and a limit. In the FileSystem dock, choose **Create New > Resource... > PerformanceBudget**, add elements to **Rules** and pick **New PerformanceBudgetRule** for each. The **Column** field suggests the builtin and monitor columns; you can also type the name of a custom metric.

![Inspector of a PerformanceBudgetRule: frame_time, 99th percentile, limit 33333](images/Performance-Recorder/insp-performance-budget-rule.png)

The same in code:

**GDScript**
```gdscript
var budget := PerformanceBudget.new()
var p95 := PerformanceBudgetRule.new()
p95.column = "frame_time"
p95.statistic = PerformanceBudgetRule.STATISTIC_PERCENTILE
p95.percentile = 95.0
p95.limit = 16667.0
budget.add_rule(p95)
var hitches := PerformanceBudgetRule.new()
hitches.statistic = PerformanceBudgetRule.STATISTIC_HITCH_COUNT
hitches.limit = 0
budget.add_rule(hitches)
ResourceSaver.save(budget, "res://perf/budget.tres")
```

**C#**
```csharp
var budget = new PerformanceBudget();
budget.AddRule(new PerformanceBudgetRule { Column = "frame_time", Statistic = PerformanceBudgetRule.StatisticEnum.Percentile, Percentile = 95.0, Limit = 16667.0 });
budget.AddRule(new PerformanceBudgetRule { Statistic = PerformanceBudgetRule.StatisticEnum.HitchCount, Limit = 0 });
ResourceSaver.Save(budget, "res://perf/budget.tres");
```

**C++ (GDExtension)**
```cpp
Ref<PerformanceBudget> budget;
budget.instantiate();
Ref<PerformanceBudgetRule> p95;
p95.instantiate();
p95->set_column("frame_time");
p95->set_statistic(PerformanceBudgetRule::STATISTIC_PERCENTILE);
p95->set_percentile(95.0);
p95->set_limit(16667.0);
budget->add_rule(p95);
Ref<PerformanceBudgetRule> hitches;
hitches.instantiate();
hitches->set_statistic(PerformanceBudgetRule::STATISTIC_HITCH_COUNT);
hitches->set_limit(0);
budget->add_rule(hitches);
ResourceSaver::get_singleton()->save(budget, "res://perf/budget.tres");
```

`res://perf/budget.tres`; the first rule has only default values (`frame_time`, 95th percentile, 16667 µs), so it stores no properties:

```ini
[gd_resource type="PerformanceBudget" format=3]

[sub_resource type="PerformanceBudgetRule" id="PerformanceBudgetRule_yo2qr"]

[sub_resource type="PerformanceBudgetRule" id="PerformanceBudgetRule_2bm2s"]
statistic = 4
limit = 0.0

[resource]
rules = Array[PerformanceBudgetRule]([SubResource("PerformanceBudgetRule_yo2qr"), SubResource("PerformanceBudgetRule_2bm2s")])
```

## Check a performance budget in CI

At the end of a test scene, check the budget and quit with its exit code (`0` passed, `1` failed).

**GDScript**
```gdscript
PerformanceRecorder.stop()
var result := PerformanceRecorder.check_budget(load("res://perf/budget.tres"))
print(result.to_text())
get_tree().quit(result.get_exit_code())
```

**C#**
```csharp
PerformanceRecorder.Stop();
PerformanceBudgetResult result = PerformanceRecorder.CheckBudget(GD.Load<PerformanceBudget>("res://perf/budget.tres"));
GD.Print(result.ToText());
GetTree().Quit(result.GetExitCode());
```

**C++ (GDExtension)**
```cpp
PerformanceRecorder *recorder = PerformanceRecorder::get_singleton();
recorder->stop();
Ref<PerformanceBudgetResult> result = recorder->check_budget(ResourceLoader::get_singleton()->load("res://perf/budget.tres"));
UtilityFunctions::print(result->to_text());
get_tree()->quit(result->get_exit_code());
```

Output of the run above with this budget:

```text
Performance budget failed (1 of 2 rules):
- hitch count = 1.0 exceeds the limit 0.0.
```

Without code, `--performance-budget` checks the budget when the engine quits and sets the exit code to `1` on failure:

```sh
godot --headless --path . --fixed-fps 60 --quit-after 600 --record-performance user://perf/run.csv --performance-budget res://perf/budget.tres
```

A rule on a column that was not recorded fails, so a typo doesn't pass silently.

## Record .NET garbage collection

In .NET builds, the metric source `dotnet` adds garbage collector, allocation, thread pool and JIT values. Add it to the profile's `metric_sources`; the columns are listed in [PerformanceRecorder](Class-PerformanceRecorder#net-runtime-metrics).

**GDScript**
```gdscript
if PerformanceRecorder.has_metric_source(&"dotnet"):
	var profile := PerformanceRecordingProfile.new()
	profile.metric_sources = PackedStringArray(["dotnet"])
	PerformanceRecorder.start(profile)
```

**C#**
```csharp
var profile = new PerformanceRecordingProfile { MetricSources = ["dotnet"] };
PerformanceRecorder.Start(profile);
```

**C++ (GDExtension)**
```cpp
PerformanceRecorder *recorder = PerformanceRecorder::get_singleton();
if (recorder->has_metric_source("dotnet")) {
	Ref<PerformanceRecordingProfile> profile;
	profile.instantiate();
	profile->set_metric_sources(PackedStringArray({ "dotnet" }));
	recorder->start(profile);
}
```

Compare `dotnet/gc_collections_delta` with `frame_time` to find spikes caused by a collection. The same values appear as custom monitors `dotnet/<name>` in **Debugger > Monitors**. Sampling them doesn't allocate.

## Keep the rows on mobile and download them on the Web

Android and iOS can close a paused app without a clean shutdown, so flush when the app is paused. On the Web, offer the file as a download.

**GDScript**
```gdscript
func _notification(what: int) -> void:
	if what == NOTIFICATION_APPLICATION_PAUSED or what == NOTIFICATION_APPLICATION_FOCUS_OUT:
		PerformanceRecorder.flush()

func download_recording() -> void: # Web
	var path := PerformanceRecorder.get_output_path()
	PerformanceRecorder.stop()
	JavaScriptBridge.download_buffer(FileAccess.get_file_as_bytes(path), path.get_file(), "text/csv")
```

**C#**
```csharp
public override void _Notification(int what)
{
    if (what == NotificationApplicationPaused || what == NotificationApplicationFocusOut)
    {
        PerformanceRecorder.Flush();
    }
}

private void DownloadRecording()
{
    string path = PerformanceRecorder.GetOutputPath();
    PerformanceRecorder.Stop();
    JavaScriptBridge.DownloadBuffer(FileAccess.GetFileAsBytes(path), path.GetFile(), "text/csv");
}
```

**C++ (GDExtension)**
```cpp
void Game::_notification(int p_what) {
	if (p_what == NOTIFICATION_APPLICATION_PAUSED || p_what == NOTIFICATION_APPLICATION_FOCUS_OUT) {
		PerformanceRecorder::get_singleton()->flush();
	}
}
```

On the Web, a flush is spread over several frames (`flush_budget_usec`, 2 ms per frame by default), and each part is saved to IndexedDB.

## Add a metric source in a C++ module

An engine module can add columns named `<source>/<value>` through the C++ interface `PerformanceRecorder::MetricSource`. Scripts and GDExtension push values with `set_metric()` instead.

```cpp
struct MyModuleMetrics : public PerformanceRecorder::MetricSource {
	void get_metric_names(Vector<StringName> &r_names) const override {
		r_names.push_back("queue_length");
		r_names.push_back("cache_hits");
	}
	void sample(double *r_values) override { // main thread, once per row, no allocation
		r_values[0] = queue.size();
		r_values[1] = cache_hits;
	}
};

static MyModuleMetrics metrics;
PerformanceRecorder::get_singleton()->register_metric_source("my_module", &metrics);
// Before the module is unloaded:
PerformanceRecorder::get_singleton()->unregister_metric_source("my_module");
```

## Further

### Platforms

| Platform | Recorder | GPU time | `dotnet` source |
|---|---|---|---|
| Windows, Linux, macOS | yes | Forward+ and Mobile; `0` with Compatibility | yes |
| Android, iOS | yes | Vulkan and Metal; `0` with Compatibility | yes (some values `0`) |
| Web | yes, single-threaded | `0` | no |

Exit codes matter on desktop and in CI; on mobile and the Web, read the result through the API.

### Limitations

- When not recording, the cost is one check per frame. Recording costs about 35 µs per row (20 columns, measured headless on Windows); the `recorder_time` column shows it.
- `start()`, `stop()`, `flush()` and `get_column()` must be called on the main thread. At most 256 pushed metrics.
- The frame in which `stop()` is called is not recorded; after a crash, up to `flush_interval_frames` rows are lost.
- An existing file at the output path is overwritten; use `{date}` and `{time}` in the path.
- `gpu_time` lags a few frames and measures the root viewport only.
- About 4 KB of memory per column for the histogram.

### Related

- [Process Memory](Process-Memory) for the memory columns, [Seeds](Seeds) for reproducible benchmark runs.

Issues: #78, #79, #80
