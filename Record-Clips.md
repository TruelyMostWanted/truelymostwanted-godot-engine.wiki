# Record clips

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958)

A player lands a crazy jump and wants to send it to a friend. Here a jump game gets a record key. Related: [ClipRecorderServer](Class-ClipRecorderServer), [ClipRecordingOptions](Class-ClipRecordingOptions), [Screenshots](Screenshots), [WebM video](WebM-Video), [Animated images](Animated-Images).

<!-- toc -->
**Contents**

1\. [Which way do I need?](#which-way-do-i-need)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Record with one key](#1-record-with-one-key)<br>
&emsp;4.2\. [2. Leave the bar out of the clip](#2-leave-the-bar-out-of-the-clip)<br>
&emsp;4.3\. [3. Show what happens](#3-show-what-happens)<br>
&emsp;4.4\. [4. A small GIF for the chat](#4-a-small-gif-for-the-chat)<br>
&emsp;4.5\. [5. Show the clip in the game](#5-show-the-clip-in-the-game)<br>
&emsp;4.6\. [6. In a web export](#6-in-a-web-export)<br>
5\. [Make a trailer in the editor](#make-a-trailer-in-the-editor)<br>
6\. [Example](#example)<br>
7\. [If something is wrong](#if-something-is-wrong)<br>
8\. [Further](#further)
<!-- /toc -->

## Which way do I need?

| I want | Take |
|---|---|
| A clip while playing | `ClipRecorderServer`, steps 1 to 6 |
| A trailer with perfect frames | [Movie Maker](#make-a-trailer-in-the-editor) |
| One picture | [Screenshots](Screenshots) |

WebM has sound, GIF has none and suits a few seconds.

## Where you see it

Settings: **Project Settings > Display > Clips**, all optional.

![Sketch of the clip settings](images/Record-Clips/project-settings.png)

<!-- chapter 3: replace the sketches by screenshots -->

## Data model and files

Clips land in **Display > Screenshots > Folder**:

```
user://screenshots/Clip 2026-12-22 14-03-09.webm
```

- Name placeholders, as for screenshots: `{year}`, `{month}`, `{day}`, `{hour}`, `{minute}`, `{second}`, `{millisecond}`, `{unix}`, `{project}`.
- No clip is overwritten, the next gets ` (2)`.
- While it is written, the file ends with `.part`.

## Use it

### 1. Record with one key

Add an action `record_clip` in the Input Map with the key R. The first press starts, the second stops.

**GDScript**
```gdscript
func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("record_clip"):
		_on_record_pressed()


func _on_record_pressed() -> void:
	if ClipRecorderServer.is_recording():
		ClipRecorderServer.stop_recording()
		return
	ClipRecorderServer.start_recording()
```

**C#**
```csharp
public override void _UnhandledInput(InputEvent @event)
{
    if (@event.IsActionPressed(action: "record_clip"))
    {
        OnRecordPressed();
    }
}

private void OnRecordPressed()
{
    if (ClipRecorderServer.IsRecording())
    {
        ClipRecorderServer.StopRecording();
        return;
    }
    ClipRecorderServer.StartRecording();
}
```

**C++ (GDExtension)** reaches the server through `get_singleton()`:

```cpp
ClipRecorderServer *recorder = ClipRecorderServer::get_singleton();
if (recorder->is_recording()) {
	recorder->stop_recording();
} else {
	recorder->start_recording();
}
```

After 60 seconds (**Max Length**) the clip stops and is saved.

### 2. Leave the bar out of the clip

To keep a bar out of the clip, record only the `SubViewport` with the game:

- `ClipExample` (VBoxContainer)
  - `Game` (SubViewportContainer, **Stretch** on) with `View` (SubViewport): your game
  - `Bar` (HBoxContainer): `Status` (Label), `Show`, `Download`, `Record` (Buttons)
  - `Player` (VideoStreamPlayer), `Preview` (TextureRect, for #931)

This adds the view to step 1:

**GDScript**
```gdscript
func _on_record_pressed() -> void:
	if ClipRecorderServer.is_recording():
		ClipRecorderServer.stop_recording()
		return
	ClipRecorderServer.start_recording($Game/View)
```

**C#**
```csharp
private void OnRecordPressed()
{
    if (ClipRecorderServer.IsRecording())
    {
        ClipRecorderServer.StopRecording();
        return;
    }
    ClipRecorderServer.StartRecording(viewport: GetNode<SubViewport>(path: "Game/View"));
}
```

### 3. Show what happens

![Sketch of the game in six states](images/Record-Clips/game.png)

This adds three signals and the running length. Wait for `recording_saved` before you open the file.

**GDScript**
```gdscript
@onready var status: Label = $Bar/Status
@onready var record_button: Button = $Bar/Record

var clip_path := ""


func _ready() -> void:
	ClipRecorderServer.state_changed.connect(_on_state_changed)
	ClipRecorderServer.recording_saved.connect(_on_recording_saved)
	ClipRecorderServer.recording_failed.connect(_on_recording_failed)


func _process(_delta: float) -> void:
	if ClipRecorderServer.is_recording():
		var seconds := int(ClipRecorderServer.get_recording_length())
		status.text = "Recording %d:%02d" % [seconds / 60, seconds % 60]


func _on_state_changed(state: ClipRecorderServer.State) -> void:
	record_button.disabled = state == ClipRecorderServer.STATE_SAVING
	record_button.text = "Stop" if state == ClipRecorderServer.STATE_RECORDING else "Record"
	if state == ClipRecorderServer.STATE_SAVING:
		status.text = "Saving clip..."


func _on_recording_saved(path: String) -> void:
	clip_path = path
	status.text = "Clip saved"


func _on_recording_failed(_path: String, error: Error) -> void:
	status.text = "No clip: " + error_string(error)
```

**C#**
```csharp
private Label _status;
private Button _recordButton;
private string _clipPath = "";

public override void _Ready()
{
    _status = GetNode<Label>(path: "Bar/Status");
    _recordButton = GetNode<Button>(path: "Bar/Record");
    ClipRecorderServer.StateChanged += OnStateChanged;
    ClipRecorderServer.RecordingSaved += OnRecordingSaved;
    ClipRecorderServer.RecordingFailed += OnRecordingFailed;
}

public override void _ExitTree()
{
    ClipRecorderServer.StateChanged -= OnStateChanged;
    ClipRecorderServer.RecordingSaved -= OnRecordingSaved;
    ClipRecorderServer.RecordingFailed -= OnRecordingFailed;
}

public override void _Process(double delta)
{
    if (ClipRecorderServer.IsRecording())
    {
        int seconds = (int)ClipRecorderServer.GetRecordingLength();
        _status.Text = $"Recording {seconds / 60}:{seconds % 60:00}";
    }
}

private void OnStateChanged(ClipRecorderServer.State state)
{
    _recordButton.Disabled = state == ClipRecorderServer.State.Saving;
    _recordButton.Text = state == ClipRecorderServer.State.Recording ? "Stop" : "Record";
    if (state == ClipRecorderServer.State.Saving)
    {
        _status.Text = "Saving clip...";
    }
}

private void OnRecordingSaved(string path)
{
    _clipPath = path;
    _status.Text = "Clip saved";
}

private void OnRecordingFailed(string path, Error error)
{
    _status.Text = "No clip: " + error;
}
```

`cancel_recording()` discards the running clip and its file. The `Show` button calls `OS.shell_show_in_file_manager(ProjectSettings.globalize_path(clip_path))`.

### 4. A small GIF for the chat

Create a [ClipRecordingOptions](Class-ClipRecordingOptions), save it as `resources/chat_gif.tres` and set **Format** to GIF. `0` means that the value fits the format.

![Sketch of the options in the Inspector](images/Record-Clips/inspector.png)

This adds a start with these options:

**GDScript**
```gdscript
func start_chat_gif() -> Error:
	var chat_gif: ClipRecordingOptions = load("res://resources/chat_gif.tres")
	return ClipRecorderServer.start_recording($Game/View, chat_gif)
```

**C#**
```csharp
private Error StartChatGif()
{
    var chatGif = GD.Load<ClipRecordingOptions>(path: "res://resources/chat_gif.tres");
    return ClipRecorderServer.StartRecording(viewport: GetNode<SubViewport>(path: "Game/View"), options: chatGif);
}
```

- A WebM without sound: turn **Record Audio** off.
- Your own file name: the third value of `start_recording()`, such as `"user://bug_17.webm"`. The ending picks the format. An existing file is replaced.

### 5. Show the clip in the game

This adds a preview of the saved file; connect it to `recording_saved` too. The GIF branch needs `AnimatedImage` of [#931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931): until then, leave it out.

**GDScript**
```gdscript
func show_clip(path: String) -> void:
	if path.get_extension() == "gif":
		# Needs AnimatedImage (#931).
		$Preview.texture = AnimatedImageTexture.create_from_animated_image(AnimatedImage.load_from_file(path))
	else:
		$Player.stream = load(path)
		$Player.play()
```

**C#**
```csharp
private void ShowClip(string path)
{
    if (path.GetExtension() == "gif")
    {
        // Needs AnimatedImage (#931).
        AnimatedImage image = AnimatedImage.LoadFromFile(path: path);
        GetNode<TextureRect>(path: "Preview").Texture = AnimatedImageTexture.CreateFromAnimatedImage(animatedImage: image);
    }
    else
    {
        var player = GetNode<VideoStreamPlayer>(path: "Player");
        player.Stream = GD.Load<VideoStream>(path: path);
        player.Play();
    }
}
```

### 6. In a web export

A browser game cannot put a file on the desktop. This adds the download:

**GDScript**
```gdscript
func _on_download_pressed() -> void:
	JavaScriptBridge.download_buffer(FileAccess.get_file_as_bytes(clip_path), clip_path.get_file())
```

**C#**
```csharp
private void OnDownloadPressed()
{
    byte[] bytes = FileAccess.GetFileAsBytes(path: _clipPath);
    JavaScriptBridge.DownloadBuffer(buffer: bytes, name: _clipPath.GetFile());
}
```

- Show `Download` only if `OS.has_feature("web")`, else `Show`.
- **GIF:** works for a `SubViewport` too, so on the web start as in step 4. Written between game frames: keep it small and short.
- **WebM:** records the whole game, so call `start_recording()` without a `SubViewport`. Some browsers write `.mp4`; `recording_saved` has the right path. The download works, this engine cannot play it.
- Ask `is_format_supported()` and hide the button if the browser cannot.

## Make a trailer in the editor

Movie Maker waits for every picture.

![Sketch of the Movie Writer setup](images/Record-Clips/movie-maker.png)

1. In **Project Settings > Editor > Movie Writer** set **Movie File** to `res://trailer.webm` or `res://trailer.gif`.
2. Turn on Movie Maker mode (film reel, top right).
3. Run the scene and close it when done.

- **Video Quality** counts for WebM too, with two sound channels.
- A GIF keeps **GIF > FPS** (also if the movie runs with 60) and **GIF > Max Height**.
- `--write-movie trailer.gif` works too, also in an exported game.

## Example

The whole script is in the folder `record-clips/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing).

<!-- chapter 3: embed the example -->

## If something is wrong

![Sketch of the Debugger messages](images/Record-Clips/output.png)

| You see | Why | What to do |
|---|---|---|
| "A recording is running already" | Second start, or still saving | Wait for `recording_saved` |
| "Use .webm or .gif" | Wrong ending | Change it |
| "Cannot write", `recording_failed` | Disk full or folder not writable | Free space. No half file stays |
| "Pictures were left out" | Writing too slow, clip is saved | Lower **Max Height** or frame rate |
| `ERR_UNAVAILABLE` | Headless, Movie Maker on, no WebM in the build, or web WebM of a `SubViewport` | Take GIF or the window |
| Silent clip, or dots | GIF has no sound and 256 colors; or the game was muted | Take WebM |

## Further

- **Pause, slow motion:** recorded in real time, pause menu included.
- **Scene change:** the clip goes on. A removed `SubViewport` saves it up to there.
- **Quitting** saves the clip. A closed browser tab or an app ended by the phone does not.
- **Phones:** same calls; sharing from `user://` needs a plugin.
- **Smaller export:** `webm_encoder=no`, GIF stays.
- **Not possible:** seconds before the start, MP4 on desktop, two clips at once, microphone.
