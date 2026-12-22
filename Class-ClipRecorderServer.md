# ClipRecorderServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURES:** [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Records the running game as a WebM or GIF file while the player plays on.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum State](#enum-state)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [cancel_recording](#cancel_recording)<br>
&emsp;6.2\. [get_dropped_frame_count](#get_dropped_frame_count)<br>
&emsp;6.3\. [get_recording_length](#get_recording_length)<br>
&emsp;6.4\. [get_state](#get_state)<br>
&emsp;6.5\. [is_format_supported](#is_format_supported)<br>
&emsp;6.6\. [is_recording](#is_recording)<br>
&emsp;6.7\. [make_recording_path](#make_recording_path)<br>
&emsp;6.8\. [start_recording](#start_recording)<br>
&emsp;6.9\. [stop_recording](#stop_recording)<br>
7\. [Signal Descriptions](#signal-descriptions)<br>
&emsp;7.1\. [recording_failed(path: `String`, error: `Error`)](#recording_failedpath-string-error-error)<br>
&emsp;7.2\. [recording_saved(path: `String`)](#recording_savedpath-string)<br>
&emsp;7.3\. [state_changed(state: `State`)](#state_changedstate-state)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [Why a server and not a node?](#why-a-server-and-not-a-node)<br>
&emsp;8.2\. [Why does `stop_recording()` return nothing?](#why-does-stop_recording-return-nothing)<br>
&emsp;8.3\. [Why "Clip" and not "Video"?](#why-clip-and-not-video)<br>
&emsp;8.4\. [Why no red dot from the engine?](#why-no-red-dot-from-the-engine)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** starts, stops and saves one clip of a view, and says how it is going.
- **Does not:** hold the choices for a clip (that is [ClipRecordingOptions](Class-ClipRecordingOptions)), take single pictures (that is [ScreenshotServer](Class-ScreenshotServer)), make a movie with perfect frames (that is [MovieWriter](https://docs.godotengine.org/en/stable/classes/class_moviewriter.html)), or play a clip (that is [VideoStreamPlayer](Class-VideoStreamPlayer) and [AnimatedImageTexture](Class-AnimatedImageTexture)).
- **Used by:** the user's scripts.
- **Data model:** #1718 `ClipRecording`

## Description

One call starts a clip, one call stops it. The file lands in the folder of the screenshots, `ProjectSettings.display/screenshots/folder`, with the name of `ProjectSettings.display/clips/file_name`.

- **Saving takes a moment.** After [stop_recording](#stop_recording) the last pictures are written. [recording_saved](#recording_savedpath-string) says when the file is ready.
- **One clip at a time.** A second call gives an error until the first clip is saved.
- **Slow device:** pictures are left out, the game is not slowed down. The clip keeps its speed. See [get_dropped_frame_count](#get_dropped_frame_count).
- **Time:** real time. A paused game and slow motion are recorded as the player sees them.
- **Sound:** what the player hears, two channels, only in a WebM. If the player muted the game, the clip is silent.
- **Window size:** the clip keeps the size it had at the start. If the shape of the window changes, the picture is cut to fit.
- **End of the game:** quitting the game saves the clip up to there. So does removing the recorded `SubViewport`. A closed browser tab, a crash, or a phone that ends the app does not.
- **While it is written,** the file is called `<name>.part`. After a crash only this file is there.

Call everything on the main thread. All signals come on the main thread.

| Platform | GIF | WebM |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | yes | yes |
| Web | yes, written between two game frames, so keep it small and short | the browser records the whole game. A `SubViewport` is not possible. The file is `.webm` or `.mp4`, as the browser decides |
| Headless, or while Movie Maker writes a movie | no | no |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [cancel_recording](#cancel_recording)() |
| 0.4.0 | `int` | [get_dropped_frame_count](#get_dropped_frame_count)() const |
| 0.4.0 | `float` | [get_recording_length](#get_recording_length)() const |
| 0.4.0 | `State` | [get_state](#get_state)() const |
| 0.4.0 | `bool` | [is_format_supported](#is_format_supported)(format: `ClipRecordingOptions.Format`) const |
| 0.4.0 | `bool` | [is_recording](#is_recording)() const |
| 0.4.0 | `String` | [make_recording_path](#make_recording_path)(format: `ClipRecordingOptions.Format`) const |
| 0.4.0 | `Error` | [start_recording](#start_recording)(viewport: `Viewport` = `null`, options: `ClipRecordingOptions` = `null`, path: `String` = `""`) |
| 0.4.0 | `void` | [stop_recording](#stop_recording)() |

## Signals

| Version | Signal |
|---|---|
| 0.4.0 | [recording_failed](#recording_failedpath-string-error-error)(path: `String`, error: `Error`) |
| 0.4.0 | [recording_saved](#recording_savedpath-string)(path: `String`) |
| 0.4.0 | [state_changed](#state_changedstate-state)(state: `State`) |

## Enumerations

### enum State

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `STATE_IDLE` | 0 | Nothing is recorded. A clip can start. |
| 0.4.0 | `STATE_RECORDING` | 1 | A clip is running. |
| 0.4.0 | `STATE_SAVING` | 2 | The clip has stopped, its last pictures are being written. |
| 0.4.0 | `STATE_MAX` | 3 | Number of values. |

## Method Descriptions

### cancel_recording

`void` **cancel_recording**()

Stops the clip and removes its file. It also works while the clip is being saved. The state is `STATE_IDLE` afterwards, and neither `recording_saved` nor `recording_failed` is emitted. No input is invalid: without a clip nothing happens.

### get_dropped_frame_count

`int` **get_dropped_frame_count**() const

How many pictures of the running clip, or of the last one, were left out because writing was too slow. A warning is printed after the clip if it is more than 0. On the web it is always 0 for a WebM. No input is invalid.

### get_recording_length

`float` **get_recording_length**() const

Length of the running clip in seconds, or of the last one. Before the first clip it is `0.0`. No input is invalid.

### get_state

`State` **get_state**() const

What the recorder does right now. No input is invalid.

### is_format_supported

`bool` **is_format_supported**(format: `ClipRecordingOptions.Format`) const

Says whether this build and this platform can record the format. WebM is missing in a build with `webm_encoder=no`, and in a browser without its own recorder. On invalid input: an unknown number gives `false`.

### is_recording

`bool` **is_recording**() const

Says whether a clip is running. It is `false` while a clip is being saved. No input is invalid.

### make_recording_path

`String` **make_recording_path**(format: `ClipRecordingOptions.Format`) const

The path the next clip would get: the folder of the screenshots, the file name with the current time and the ending. If the file exists, ` (2)`, ` (3)`, ... is added. On invalid input: an unknown format gives an error and an empty text.

### start_recording

`Error` **start_recording**(viewport: `Viewport` = `null`, options: `ClipRecordingOptions` = `null`, path: `String` = `""`)

Starts a clip and returns `OK`.

- **viewport:** the view to record. `null` is the main window.
- **options:** `null` takes the project settings `display/clips/*`. The values are read once, at the start. A GIF gets at most 50 pictures per second, also if the options say more. That is no error.
- **path:** empty takes [make_recording_path](#make_recording_path). Otherwise its ending, `.webm` or `.gif`, picks the format, and an existing file is replaced. Missing folders are created.

| Invalid input | Return value, with an error in the Output panel |
|---|---|
| A clip is running or being saved | `ERR_BUSY`. The running clip goes on |
| Another ending than `.webm` or `.gif` | `ERR_FILE_UNRECOGNIZED` |
| The build or platform cannot record this format, there is no picture (headless), or Movie Maker writes a movie | `ERR_UNAVAILABLE` |
| On the web: a `SubViewport` as WebM | `ERR_UNAVAILABLE` |
| The file cannot be created | `ERR_FILE_CANT_WRITE` |

### stop_recording

`void` **stop_recording**()

Stops the clip and saves it. The state changes to `STATE_SAVING`, then `recording_saved` or `recording_failed` follows. It happens by itself after `ClipRecordingOptions.max_length`. No input is invalid: without a running clip nothing happens.

## Signal Descriptions

### recording_failed(path: `String`, error: `Error`)

The clip could not be written, for example because the disk is full. The file has been removed. `path` is where it would have been.

### recording_saved(path: `String`)

The file is ready. Take `path` from here: on the web the ending can be another one than you asked for.

### state_changed(state: `State`)

The state is another one now. It comes before `recording_saved` and `recording_failed`, so a new clip can start in them.

## Decisions

### Why a server and not a node?

(decided by the agent, 2026-12-22) A clip goes on when the scene changes, and one call works from everywhere, as for screenshots.

```gdscript
ClipRecorderServer.start_recording()
```

### Why does `stop_recording()` return nothing?

(decided by the agent, 2026-12-22) The file is not ready yet. A path as return value would invite to open it too early.

```gdscript
ClipRecorderServer.recording_saved.connect(func(path): print("Saved ", path))
```

### Why "Clip" and not "Video"?

(decided by the agent, 2026-12-22) A GIF is no video. "Recorder" alone is taken by `PerformanceRecorder`.

### Why no red dot from the engine?

(decided by the agent, 2026-12-22) It would be in the clip. A game shows its own, outside of the recorded `SubViewport`.

## Example

**GDScript**
```gdscript
func _ready() -> void:
	ClipRecorderServer.recording_saved.connect(_on_recording_saved)


func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("record_clip"):
		if ClipRecorderServer.is_recording():
			ClipRecorderServer.stop_recording()
		else:
			ClipRecorderServer.start_recording()


func _on_recording_saved(path: String) -> void:
	print("Saved ", path)
```

**C#**
```csharp
public override void _Ready()
{
    ClipRecorderServer.RecordingSaved += OnRecordingSaved;
}

public override void _ExitTree()
{
    ClipRecorderServer.RecordingSaved -= OnRecordingSaved;
}

public override void _UnhandledInput(InputEvent @event)
{
    if (!@event.IsActionPressed(action: "record_clip"))
    {
        return;
    }
    if (ClipRecorderServer.IsRecording())
    {
        ClipRecorderServer.StopRecording();
    }
    else
    {
        ClipRecorderServer.StartRecording();
    }
}

private void OnRecordingSaved(string path)
{
    GD.Print("Saved ", path);
}
```

## Guides

- [Record Clips](Record-Clips)
