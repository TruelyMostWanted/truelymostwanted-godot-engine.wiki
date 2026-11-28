# Subtitles dock

Edit subtitles where you can see and hear them. The **Subtitles** dock at the bottom of the editor shows the segments of a subtitle file as a table and on a timeline with the waveform of the voice line. Move and trim segments with the mouse, or play the audio and set the segment times with the keyboard while it plays ("spotting").

The Inspector of a `Subtitle` keeps its small table as the quick path; the dock is the full editor.

![The Subtitles dock with the segments of a voice line](images/Subtitles-Dock/subtitles-dock.png)

<!-- toc -->
**Contents**

1\. [Opening the dock](#opening-the-dock)<br>
2\. [The audio](#the-audio)<br>
3\. [The timeline](#the-timeline)<br>
4\. [The table](#the-table)<br>
5\. [Spotting with the keyboard](#spotting-with-the-keyboard)<br>
6\. [Saving and undo](#saving-and-undo)<br>
7\. [Platforms](#platforms)<br>
8\. [Further](#further)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## Opening the dock

- **A subtitle:** the dock opens by itself when you open a subtitle file (`.srt`, `.vtt`, `.ttml`, `.ass`, `.sbv`) or a `Subtitle` resource (`.tres`) in the FileSystem dock.
- **An audio stream with a subtitle** (its `subtitle_path`, or a sidecar `.srt`/`.vtt` with the same name next to it, such as `voice/intro.wav` and `voice/intro.srt`, see [Subtitle Player](Subtitle-Player)): press **Open in Subtitles Dock** in its Inspector. The dock does not open by itself for audio files, so listening to voice lines does not take over the bottom panel.

The Inspector of a `Subtitle` has the same button, also for a subtitle that is built into a scene or another resource. The dock stays open while you inspect other things (for example a segment you double-clicked), and opening the same subtitle again keeps your selection, zoom and playhead. It closes with its close button, or when its file is deleted. **Editor > Editor Settings > Shortcuts > Bottom Panels > Toggle Subtitles Dock** toggles it.

![The button in the Inspector of a Subtitle](images/Subtitles-Dock/subtitles-inspector-button.png)

## The audio

The audio is found like this:

- opened from an audio stream: that stream;
- opened from a subtitle file: an audio file with the same name next to it (`intro.srt` → `intro.wav`, `intro.ogg`, `intro.mp3`, ...);
- otherwise pick one in the audio field of the toolbar. The pick is for editing only and is not saved.

The toolbar shows the name of the audio file next to the field. Without audio there is no waveform, and **Play** runs a clock instead, so you can still spot segments against speech or a video that plays elsewhere.

## The timeline

From top to bottom: the time ruler, the waveform, and the segment lane.

| Action | Mouse |
|---|---|
| Move the playhead | Click or drag on the ruler or the waveform |
| Select a segment | Click it (the table selects its row) |
| Move a segment | Drag it |
| Trim a segment | Drag its left or right edge |
| Cancel a drag | Escape |
| Inspect all properties of a segment | Double-click it |
| Scroll | Mouse wheel, or the scrollbar |
| Zoom | Ctrl + mouse wheel (around the mouse) |

Times move in milliseconds, the steps that subtitle files store; a segment stays at least 0.1 seconds long and within the audio. Segments with problems (overlap, empty text, end before start, more than 20 characters per second) are drawn in the warning color; the table row tells why in its tooltip. The timeline shows the times as heard, that is the segment times plus the subtitle's `time_offset`. With the keyboard, select segments in the table.

## The table

One row per segment: **#**, **Start**, **End**, **Speaker**, **Kind**, **Text**. Click a cell of the selected row to edit it.

- **Start** and **End** take `5.5`, `0:05.500`, `1:00:05.500` or an SRT time `00:00:05,500`.
- **Kind** is a drop-down (Dialog, Narration, Sound, ...).
- **Text** is edited with several lines.
- Selecting a row scrolls the timeline to the segment and moves the playhead to its start, ready to play from there.
- Double-click **#** to inspect all properties of the segment (placement, off-screen, translation context).

## Spotting with the keyboard

Click the timeline or the table, then (default keys):

| Key | Action |
|---|---|
| Space or K | Play / pause from the playhead |
| J / L | Playhead one second back / forward |
| I | Start of the selected segment at the playhead. Without a selected segment: a new segment starts there |
| O | End of the selected segment at the playhead, then select the next segment |
| N | New two-second segment at the playhead (kept in time order) |
| Delete (macOS: Cmd+Backspace) | Remove the selected segment |

A typical pass over a voice line: select the first row, press Space, and press I when the line starts and O when it ends; the next segment is selected, so keep pressing I and O while the audio plays. The keys work while the timeline or the table has the focus, never while you type in a cell or elsewhere. Change them in **Editor Settings > Shortcuts > Subtitles Dock**; the toolbar tooltips show the current keys.

![Segment 1 spotted from 0:01.000 to 0:02.500](images/Subtitles-Dock/subtitles-dock-spotted.png)

## Saving and undo

Every change is a step in **Undo/Redo** (Ctrl+Z, Ctrl+Y). The file name in the toolbar shows `(*)` while there are unsaved changes. **Save** in the dock, or Godot's own saving of edited resources, writes the subtitle in its own format (an `.srt` stays an `.srt`). A file format without a time offset gets the offset added to its times (the Save tooltip says so). A subtitle built into a scene or resource is saved with it.

The dock edits the same `Subtitle` resource as the Inspector and as a `SubtitlePlayer` that uses it in the editor: changes show everywhere at once.

## Platforms

The dock is part of the editor (Windows, Linux, macOS, and the Android editor, where the shortcuts need a keyboard). It adds nothing to exported games, so the Web export and all other export platforms are not affected.

## Further

- [Subtitles](Subtitles): the subtitle formats and `SubtitleServer`.
- [Subtitle Player](Subtitle-Player): `subtitle_path` and sidecar files.
- [Subtitle Player](Subtitle-Player) and [Subtitle Display](Subtitle-Display): playing and showing subtitles in the game.
- Planned: shifting all segments and two-point sync, splitting and merging segments, a video preview for video streams.

Issue: #325

## Measurements

Windows 11, editor build (`target=editor`), a subtitle with 2000 segments of 1.5 s, the dock open, extra time per keypress beyond the frame (a frame takes about 7 ms):

| Action | First version | After the review fixes |
|---|---|---|
| Spot (I), only the dock shows the subtitle | not measured separately | 0.3 ms |
| Spot (I), the Inspector also shows the subtitle | 268 ms | 104 ms (spent in the Inspector's own table) |
| Add a segment (N) | not measured | 42 ms (226 ms when all rows were rebuilt) |

The dock refills only the rows that changed. Adding or removing a segment reuses the rows and only touches cells whose text changed.
