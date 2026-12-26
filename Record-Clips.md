# Record clips

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958)

A player lands a crazy jump and wants to send it to a friend. This page adds a record key to a jump game. Related: [ClipRecorderServer](Class-ClipRecorderServer), [ClipRecordingOptions](Class-ClipRecordingOptions), [Screenshots](Screenshots), [WebM video](WebM-Video), [Animated images](Animated-Images).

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
8\. [Further](#further)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## Which way do I need?

| I want | Take |
|---|---|
| A clip that the player makes while playing | `ClipRecorderServer`, steps 1 to 6 |
| A trailer with perfect frames, and time does not matter | Movie Maker, see [Make a trailer in the editor](#make-a-trailer-in-the-editor) |
| One picture | `ScreenshotServer`, see [Screenshots](Screenshots) |

WebM has sound and suits longer clips. GIF has none and suits a few seconds in a chat or wiki.

## Where you see it

The settings are under **Project Settings > Display > Clips**. You need to change nothing to start.

![Sketch of the project settings, Display > Clips, with file name, format, pictures per second, height, length, quality and sound](images/Record-Clips/project-settings.png)

<!-- chapter 3: replace the sketches by screenshots -->

## Data model and files

A clip lands in the folder of the screenshots, **Display > Screenshots > Folder**:

```
user://screenshots/Clip 2026-12-22 14-03-09.webm
```

- The name has the placeholders of a screenshot: `{year}`, `{month}`, `{day}`, `{hour}`, `{minute}`, `{second}`, `{millisecond}`, `{unix}`, `{project}`.
- No clip is overwritten: the next one with the same name gets ` (2)`.
- While it is written, the file ends with `.part`.

## Use it

### 1. Record with one key

Add an action `record_clip` in the Input Map with the key R. The first press starts, the second stops.

**GDScript**
```gdscript
func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("record_clip"):
		if ClipRecorderServer.is_recording():
			ClipRecorderServer.stop_recording()
		else:
			ClipRecorderServer.start_recording()
```

**C#**
```csharp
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
```

After 60 seconds the clip stops by itself and is saved (**Max Length**).

### 2. Leave the bar out of the clip

The clip shows the whole window. To keep a bar out, record only a `SubViewport` with the game:

- `ClipExample` (VBoxContainer)
  - `Game` (SubViewportContainer), **Stretch** on
    - `View` (SubViewport): your game
  - `Bar` (HBoxContainer)
    - `Status` (Label), `Show` (Button), `Download` (Button), `Record` (Button)
  - `Player` (VideoStreamPlayer)
  - `Preview` (TextureRect), for the GIF preview of step 5 (needs #931)

**GDScript**
```gdscript
ClipRecorderServer.start_recording($Game/View)
```

**C#**
```csharp
ClipRecorderServer.StartRecording(viewport: GetNode<SubViewport>(path: "Game/View"));
```

### 3. Show what happens

![Sketch of the jump game in six states: ready, recording, saving, saved, failed, saved on the web](images/Record-Clips/game.png)

Wait for `recording_saved` before you open the file. This is the script of the scene from step 2. It replaces the code of step 1 and needs the functions of steps 4, 5 and 6:

**GDScript**
```gdscript
extends VBoxContainer

# Step 3: show what happens.
@onready var status: Label = $Bar/Status
@onready var show_button: Button = $Bar/Show
@onready var download_button: Button = $Bar/Download
@onready var record_button: Button = $Bar/Record

var clip_path := ""


func _ready() -> void:
	status.text = "Press R to record"
	show_button.hide()
	download_button.hide()
	show_button.pressed.connect(_on_show_pressed)
	download_button.pressed.connect(_on_download_pressed)
	record_button.pressed.connect(_on_record_pressed)
	ClipRecorderServer.state_changed.connect(_on_state_changed)
	ClipRecorderServer.recording_saved.connect(_on_recording_saved)
	ClipRecorderServer.recording_failed.connect(_on_recording_failed)
	# Step 5: show every saved clip.
	ClipRecorderServer.recording_saved.connect(show_clip)
	# As in the mockup: the text of a failed clip is red.
	ClipRecorderServer.recording_failed.connect(_color_failed_text)
	ClipRecorderServer.state_changed.connect(_clear_last_clip)


# Step 1: record with one key.
func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("record_clip"):
		_on_record_pressed()


func _process(_delta: float) -> void:
	if ClipRecorderServer.is_recording():
		var seconds := int(ClipRecorderServer.get_recording_length())
		status.text = "Recording %d:%02d" % [seconds / 60, seconds % 60]


func _on_record_pressed() -> void:
	if ClipRecorderServer.is_recording():
		ClipRecorderServer.stop_recording()
		return
	show_button.hide()
	download_button.hide()
	# Step 2: only the game. A browser records no SubViewport as WebM, so the web starts the GIF of step 4.
	var error: Error = start_chat_gif() if OS.has_feature("web") else ClipRecorderServer.start_recording($Game/View)
	if error != OK:
		status.text = "No clip possible"


func _on_state_changed(state: ClipRecorderServer.State) -> void:
	record_button.disabled = state == ClipRecorderServer.STATE_SAVING
	record_button.text = "Stop" if state == ClipRecorderServer.STATE_RECORDING else "Record"
	if state == ClipRecorderServer.STATE_SAVING:
		status.text = "Saving clip..."


func _on_recording_saved(path: String) -> void:
	clip_path = path
	status.text = "Clip saved"
	show_button.visible = not OS.has_feature("web")
	download_button.visible = OS.has_feature("web")


func _on_recording_failed(_path: String, error: Error) -> void:
	status.text = "No clip: " + error_string(error)


func _on_show_pressed() -> void:
	OS.shell_show_in_file_manager(ProjectSettings.globalize_path(clip_path))


func _color_failed_text(_path: String, _error: Error) -> void:
	status.add_theme_color_override("font_color", Color("ff9d9d"))


## A new clip takes the red color and the preview of the last one away.
func _clear_last_clip(state: ClipRecorderServer.State) -> void:
	if state == ClipRecorderServer.STATE_RECORDING:
		status.remove_theme_color_override("font_color")
		$Player.stream = null
```

**C#**
```csharp
using Godot;

public partial class Example : VBoxContainer
{
    // Step 3: show what happens.
    private Label _status;
    private Button _showButton;
    private Button _downloadButton;
    private Button _recordButton;
    private string _clipPath = "";

    public override void _Ready()
    {
        _status = GetNode<Label>(path: "Bar/Status");
        _showButton = GetNode<Button>(path: "Bar/Show");
        _recordButton = GetNode<Button>(path: "Bar/Record");
        _downloadButton = GetNode<Button>(path: "Bar/Download");
        _status.Text = "Press R to record";
        _showButton.Hide();
        _downloadButton.Hide();
        _showButton.Pressed += OnShowPressed;
        _downloadButton.Pressed += OnDownloadPressed;
        _recordButton.Pressed += OnRecordPressed;
        ClipRecorderServer.StateChanged += OnStateChanged;
        ClipRecorderServer.RecordingSaved += OnRecordingSaved;
        ClipRecorderServer.RecordingFailed += OnRecordingFailed;
        // Step 5: show every saved clip.
        ClipRecorderServer.RecordingSaved += ShowClip;
        // As in the mockup: the text of a failed clip is red.
        ClipRecorderServer.RecordingFailed += ColorFailedText;
        ClipRecorderServer.StateChanged += ClearLastClip;
    }

    public override void _ExitTree()
    {
        ClipRecorderServer.StateChanged -= OnStateChanged;
        ClipRecorderServer.RecordingSaved -= OnRecordingSaved;
        ClipRecorderServer.RecordingFailed -= OnRecordingFailed;
        ClipRecorderServer.RecordingSaved -= ShowClip;
        ClipRecorderServer.RecordingFailed -= ColorFailedText;
        ClipRecorderServer.StateChanged -= ClearLastClip;
    }

    // Step 1: record with one key.
    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event.IsActionPressed(action: "record_clip"))
        {
            OnRecordPressed();
        }
    }

    public override void _Process(double delta)
    {
        if (ClipRecorderServer.IsRecording())
        {
            int seconds = (int)ClipRecorderServer.GetRecordingLength();
            _status.Text = $"Recording {seconds / 60}:{seconds % 60:00}";
        }
    }

    private void OnRecordPressed()
    {
        if (ClipRecorderServer.IsRecording())
        {
            ClipRecorderServer.StopRecording();
            return;
        }
        _showButton.Hide();
        _downloadButton.Hide();
        // Step 2: only the game. A browser records no SubViewport as WebM, so the web starts the GIF of step 4.
        Error error = OS.HasFeature(tagName: "web")
            ? StartChatGif()
            : ClipRecorderServer.StartRecording(viewport: GetNode<SubViewport>(path: "Game/View"));
        if (error != Error.Ok)
        {
            _status.Text = "No clip possible";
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
        _showButton.Visible = !OS.HasFeature(tagName: "web");
        _downloadButton.Visible = OS.HasFeature(tagName: "web");
    }

    private void OnRecordingFailed(string path, Error error)
    {
        _status.Text = "No clip: " + error;
    }

    private void OnShowPressed()
    {
        OS.ShellShowInFileManager(fileOrDirPath: ProjectSettings.GlobalizePath(path: _clipPath));
    }

    private void ColorFailedText(string path, Error error)
    {
        _status.AddThemeColorOverride(name: "font_color", color: new Color("ff9d9d"));
    }

    // A new clip takes the red color and the preview of the last one away.
    private void ClearLastClip(ClipRecorderServer.State state)
    {
        if (state == ClipRecorderServer.State.Recording)
        {
            _status.RemoveThemeColorOverride(name: "font_color");
            GetNode<VideoStreamPlayer>(path: "Player").Stream = null;
        }
    }
}
```

`cancel_recording()` throws the running clip away. No file stays.

### 4. A small GIF for the chat

Create a [ClipRecordingOptions](Class-ClipRecordingOptions) in the FileSystem dock, save it as `resources/chat_gif.tres` and set **Format** to GIF. `0` means that the value fits the format.

![Sketch of the Inspector with new options, with a small GIF and with a tooltip](images/Record-Clips/inspector.png)

**GDScript**
```gdscript
# Step 4: a small GIF for the chat.
func start_chat_gif() -> Error:
	var chat_gif: ClipRecordingOptions = load("res://resources/chat_gif.tres")
	return ClipRecorderServer.start_recording($Game/View, chat_gif)
```

**C#**
```csharp
// Step 4: a small GIF for the chat.
private Error StartChatGif()
{
    var chatGif = GD.Load<ClipRecordingOptions>(path: "res://resources/chat_gif.tres");
    return ClipRecorderServer.StartRecording(viewport: GetNode<SubViewport>(path: "Game/View"), options: chatGif);
}
```

- A WebM without sound: turn **Record Audio** off.
- Your own file name: the third value of `start_recording()`, such as `"user://bug_17.webm"`. The ending picks the format. An existing file is replaced.

### 5. Show the clip in the game

A clip is a normal file. The preview of a GIF needs `AnimatedImage` of [#931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931). Until it is there, leave that branch out.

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

A browser game cannot put a file on the desktop, so the player downloads it:

**GDScript**
```gdscript
# Step 6: in a web export.
func _on_download_pressed() -> void:
	JavaScriptBridge.download_buffer(FileAccess.get_file_as_bytes(clip_path), clip_path.get_file())
```

**C#**
```csharp
// Step 6: in a web export.
private void OnDownloadPressed()
{
    byte[] bytes = FileAccess.GetFileAsBytes(path: _clipPath);
    JavaScriptBridge.DownloadBuffer(buffer: bytes, name: _clipPath.GetFile());
}
```

- **GIF:** works as everywhere, also for a `SubViewport`, so the script of step 3 starts the GIF on the web. It is written between two game frames: keep it small and short.
- **WebM:** the browser records the whole game, so call `start_recording()` without a `SubViewport`. Some browsers write `.mp4` instead. The path in `recording_saved` has the right ending. This engine cannot play an `.mp4`, the download works.
- Ask `is_format_supported()` first and hide the button if the browser cannot do it.

## Make a trailer in the editor

Movie Maker makes the game wait for every picture.

![Sketch of the project settings, Editor > Movie Writer, the file dialog and the Movie Maker button](images/Record-Clips/movie-maker.png)

1. Open **Project Settings > Editor > Movie Writer** and set **Movie File** to `res://trailer.webm`. For a GIF take `res://trailer.gif`.
2. Click the film reel at the top right to turn on Movie Maker mode.
3. Run the scene. Close it when you have enough.

- **Video Quality** counts for a WebM, too. The sound has two channels.
- A GIF gets **GIF > FPS** pictures per second, even if the movie runs with 60, and at most **GIF > Max Height**.
- The command line works as before: `--write-movie trailer.gif`. It also works in an exported game.

## Example

The jump game from above is in the folder `record-clips/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing).

<!-- chapter 3: embed the example -->

## If something is wrong

![Sketch of the Debugger with three errors and one warning](images/Record-Clips/output.png)

| You see | Why | What to do |
|---|---|---|
| "A recording is running already" | A second start, or the clip before is still being saved | Wait for `recording_saved` |
| "Use .webm or .gif" | Another ending in the path | Change the ending |
| "Cannot write", signal `recording_failed` | The disk is full, or the folder cannot be written | Free some space. No half file stays |
| "Pictures were left out" | Writing was too slow. The clip is saved | A smaller **Max Height** or fewer pictures per second |
| `ERR_UNAVAILABLE` | Headless, Movie Maker is on, a build without WebM, or a `SubViewport` as WebM on the web | Take GIF, or record the window |
| The clip is silent | It is a GIF, or the player muted the game | Take WebM |
| Strange dots in a GIF | A GIF has at most 256 colors per picture | Take WebM |

## Further

- **Pause and slow motion:** the clip runs in real time and shows the pause menu, too.
- **Scene change:** the clip goes on. If the recorded `SubViewport` is removed, the clip is saved up to there.
- **Quitting the game** saves the clip up to there. A closed browser tab or an app that the phone ends does not.
- **Phones:** the same calls. `user://` belongs to the app, so sharing the file needs a plugin.
- **Smaller export:** build the template with `webm_encoder=no`. GIF stays.
- **Not possible:** the seconds before the start, MP4 on the desktop, two clips at once, the microphone.
- Issue: [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958)

## Measurements

<!-- chapter 3: Expected | Measured from the concept: time per picture, size of the export template, memory, game frame time -->
