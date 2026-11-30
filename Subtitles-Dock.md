# Subtitles dock

Edit subtitles where you can see and hear them. The **Subtitles** dock at the bottom of the editor shows the segments of a subtitle file as a table and on a timeline with the waveform of the voice line. Move and trim segments with the mouse, or play the audio and set the segment times with the keyboard while it plays ("spotting"). Edges snap to where speech starts and stops. Timing tools shift and sync all segments, split and merge them, a side panel shows the selected segment with all its fields and every problem, and a video stream plays right in the dock.

The Inspector of a `Subtitle` is a read-only preview (summary, problems, the segment table); the dock is where you edit.

![The Subtitles dock with the segments of a voice line](images/Subtitles-Dock/subtitles-dock.png)

<!-- toc -->
**Contents**

1\. [Opening the dock](#opening-the-dock)<br>
2\. [The audio](#the-audio)<br>
3\. [The timeline](#the-timeline)<br>
4\. [The table](#the-table)<br>
5\. [The segment panel](#the-segment-panel)<br>
6\. [Spotting with the keyboard](#spotting-with-the-keyboard)<br>
7\. [Snapping to silence](#snapping-to-silence)<br>
8\. [Timing tools](#timing-tools)<br>
9\. [Problems](#problems)<br>
10\. [Video](#video)<br>
11\. [Saving, undo and changes on disk](#saving-undo-and-changes-on-disk)<br>
12\. [From scripts](#from-scripts)<br>
13\. [Platforms](#platforms)<br>
14\. [Further](#further)<br>
15\. [Measurements](#measurements)
<!-- /toc -->

## Opening the dock

- **A subtitle:** the dock opens by itself when you open a subtitle file (`.srt`, `.vtt`, `.ttml`, `.ass`, `.sbv`) or a `Subtitle` resource (`.tres`) in the FileSystem dock.
- **An audio or video stream with a subtitle** (its `subtitle_path`, or a sidecar `.srt`/`.vtt` with the same name next to it, such as `voice/intro.wav` and `voice/intro.srt`, see [Subtitle Player](Subtitle-Player)): open the subtitle file, and the dock opens with the subtitle and the stream next to it. A stream on its own does not open the dock, so browsing voice lines never takes over the bottom panel.

The dock also opens for a subtitle that is built into a scene or another resource. It stays open while you inspect other things (for example a segment you double-clicked), and opening the same subtitle again keeps your selection, zoom and playhead. It closes with its close button, or when its file is deleted. **Editor > Editor Settings > Shortcuts > Bottom Panels > Toggle Subtitles Dock** toggles it.

## The audio

The audio (or video) is found like this:

- opened from an audio stream: that stream;
- opened from a subtitle file: an audio file with the same name next to it (`intro.srt` → `intro.wav`, `intro.ogg`, `intro.mp3`, ...), else a video file with that name (`intro.ogv`);
- otherwise pick one in the stream field of the toolbar: an `AudioStream` or a `VideoStream`. The pick is for editing only and is not saved.

The toolbar shows the name of the stream file next to the field. Without a stream there is no waveform, and **Play** runs a clock instead, so you can still spot segments against speech or a video that plays elsewhere.

## The timeline

From top to bottom: the time ruler, the waveform, and the segment lane.

| Action | Mouse |
|---|---|
| Move the playhead | Click or drag on the ruler or the waveform |
| Select a segment | Click it (the table selects its row, the segment panel shows it) |
| Move a segment | Drag it (edges snap, see [Snapping to silence](#snapping-to-silence)) |
| Trim a segment | Drag its left or right edge |
| Place an edge freely | Hold Shift while dragging |
| Cancel a drag | Escape |
| Inspect all properties of a segment | Double-click it |
| Scroll | Mouse wheel (also with Shift), horizontal wheel, two-finger pan on a touchpad, or the scrollbar |
| Zoom | Ctrl + mouse wheel or pinch (around the mouse), or the zoom buttons in the top-left corner of the timeline (`-`, the percentage resets to 100 %, `+`) |

**Length.** The field after the time in the toolbar is the length of the timeline in seconds. With an audio or video stream it shows the stream's length and cannot be changed. Without a stream, set any length, for example 120 s to spot a two-minute scene against a video that plays elsewhere; the dock remembers it per file in the project's editor metadata (it is not saved in the subtitle, and it stays when the file is moved). Changing it can be undone. By default the timeline is as long as the segments plus five seconds, at least 30 seconds; enter that value again to go back to it. Zoomed out fully, a whole day fits on the screen; the ruler then steps by hours.

Times move in milliseconds, the steps that subtitle files store; a segment stays at least 0.1 seconds long and within the audio. Segments with problems (overlap, empty text, end before start, more than 20 characters per second) are drawn in the warning color; the **Problems** tab tells why. The timeline shows the times as heard, that is the segment times plus the subtitle's `time_offset`. With the keyboard, select segments in the table.

## The table

The table is a [`DataTableContainer`](Class-DataTableContainer): one row per segment, one column per segment property, with a search field and undo and redo buttons. Click a cell of a row to edit it.

![The segment table of the dock](images/Subtitles-Dock/segment-table.png)

- Columns: `start_time`, `end_time`, `text`, `kind`, `speaker`, `off_screen`, `placement`, `translation_context`. The row number on the left is the segment number.
- **Times** are shown like on the timeline and in the segment panel, as heard (with the subtitle's `time_offset`) and in the `0:05.500` format; typing a time in a cell reads the same format. The table itself holds float seconds in segment time, without the offset. The dock does this with a `DataTableGrid` subclass that overrides `_get_cell_text()` and `_parse_cell_text()`.
- **Kind** and **placement** are drop-downs (`OptionButton` cells), not numbers.
- Selecting a row scrolls the timeline to the segment and moves the playhead to its start, ready to play from there (not while playing, so you can edit a cell without losing your place). Selecting a segment on the timeline selects its row.
- An end that is not after the start is refused, and the cell shows the stored value again.
- Every edit is one Undo/Redo step of the subtitle. The undo and redo buttons of the table step through the same history as the timeline, the segment panel and Ctrl+Z.
- Rows with a problem have a warning-colored background (readable when selected), and their tooltip lists the problems (also in the **Problems** tab).
- Several rows can be selected and removed in one step; copy and paste use the same text as the cells show (for example `0:03.600`), and every pasted cell is an Undo step.
- Right-click a row for the segment menu (Add, Remove, Set Start, Set End, Split, Merge, Shift, Pick Speaker and Inspect, which shows all properties of the segment in the Inspector).
- The speaker picker (portrait, name, id and color, see [Dialogue Speakers](Dialogue-Speakers#editor)) opens from the segment panel and from **Pick Speaker...** in the row menu.

The table is built with `Subtitle.to_data_table()` and shows a copy of the segments; the dock applies every edit to the segments itself, so the table stays in sync with all other views.
## The segment panel

Right of the timeline and the table is the side panel with two tabs, **Segment** and **Problems**. **Segment** shows the selected segment in full; selecting a block on the timeline, a row in the table or a problem shows it here, and every edit in one place shows in the others at once.

![The segment panel beside the timeline](images/Subtitles-Dock/segment-panel.png)

- **Speaker:** a known speaker shows its portrait, its name in the editor's font color with a swatch of its color, its id and TTS persona (the same preview as in the Inspector of a `DialogueSpeaker`). An id that is not one of the project's speakers shows a warning. The field takes any id typed by hand; the search button next to it opens the speaker picker ("Pick a speaker").
- **Kind**, **Time** (start and end, as heard, that is with the `time_offset`; the same formats as the table) and **Placement** with **Off-Screen**.
- **Text** with several lines and wrapping; it is applied while you type (one undo step per typing run).
- Speaker and times are applied with Enter, when the field loses focus, and before another segment is shown or the file is saved. An end that is not after the start is not applied, as on the timeline.
- Below, the problems of this segment in the warning color.

Every change is one step in Undo/Redo, and the file is marked as changed. The panel is a reusable editor control (`SubtitleSegmentPanel`). Drag the split to make the panel wider or narrower; the dock remembers the width per project. The **Side Panel** button in the toolbar hides and shows the panel to give the timeline and the table more room.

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
| S | Split the selected segment at the playhead |
| M | Merge the selected segment with the next one |

A typical pass over a voice line: select the first row, press Space, and press I when the line starts and O when it ends; the next segment is selected, so keep pressing I and O while the audio plays. The keys work while the timeline or the table has the focus, never while you type in a cell or elsewhere. Change them in **Editor Settings > Shortcuts > Subtitles Dock**; the toolbar tooltips show the current keys.

![Segment 1 spotted from 0:01.000 to 0:02.500](images/Subtitles-Dock/subtitles-dock-spotted.png)

## Snapping to silence

Speech is loud, the pauses between lines are quiet. With **Timing > Snap to Silence** on (the default, remembered per project), dragged edges snap:

- a dragged start edge to the nearest point where speech **starts** in the waveform, a dragged end edge to where it **stops**, within 8 pixels; a dragged segment snaps by whichever of its edges is nearer to a target;
- also to the start and end of the other segments, so segments can follow each other without a gap.

Times set with the keyboard (I, O, N, S) stay exactly at the playhead, so spotting does what you see; drag an edge afterwards to snap it.

While an edge sits on a snap target, a dashed green line marks it. "Speech" is everything louder than a tenth of the loudest moment of the stream. Hold **Shift** while dragging to place an edge exactly where the mouse is. A video stream has no waveform: only the segment edges are snap targets.

## Timing tools

The **Timing** menu of the toolbar (Split and Merge also have their own toolbar buttons, and a right-click on a table row opens a menu with Add, Remove, Set Start, Set End, Split, Merge, Shift and Inspect):

| Item | What it does |
|---|---|
| **Shift All Segments...** | Adds a time to the segments: `1.5` later, `-1.5` or `-0:01.500` earlier. Choose **All segments**, **The selected segment** or **From the selected segment on**. Prefilled with the time that makes the selected segment start at the playhead: select a line, move the playhead to where it is heard, open the dialog, press Enter. Segments that end up before 0:00 are listed as problems, and a notification says so. |
| **Two-Point Sync...** | For a subtitle that drifts (it fits at the start and is late at the end, for example after a frame-rate change). Pick an early and a late segment and the times at which they should start; every time in between is moved and stretched to match. The selected segment is prefilled at the playhead (as the second point if it is the last segment), the other point with the first or last segment where it is now. The dialog shows the current start of each segment and the resulting stretch. |
| **Split Segment at Playhead** (S) | The selected segment ends at the playhead and a copy (same speaker, kind and placement) starts there. The text is divided at the line break nearest to the split, else at the nearest space; the second part is selected. |
| **Merge Segment with Next** (M) | The selected segment and the next one become one segment from the first start to the last end, the texts one per line. |
| **Snap to Silence** | See above. |

Each tool is one undo step. Below, a shift moved a segment before 0:00: the dock lists it under the problems and says so in a notification.

![The Subtitles dock after a shift: the Timing menu in the toolbar, the problem list on the right and the notification at the bottom](images/Subtitles-Dock/dock-timing-tools.png)

## Problems

The **Problems** tab of the side panel shows every problem that `Subtitle.validate()` finds, one line per problem with the segment number: overlaps, empty texts, an end before the start, more than 20 characters per second, and a speaker that is not in the project's speakers ([Dialogue Speakers](Dialogue-Speakers)). Click a problem to select its segment, scroll the timeline to it and move the playhead to its start (clicking it again jumps again). The tab title counts the segments with problems (**Problems (N)**), and a warning icon on the tab tells that the selected segment has problems, also while the **Segment** tab is open. The list updates with every change, so a fixed problem disappears at once.

![The Problems tab](images/Subtitles-Dock/problems.png)

## Video

Pick a `VideoStream` (for example an `.ogv` file) in the stream field, or open a subtitle with a video of the same name. The picture shows left of the timeline with the segments at the playhead over it, as a player would show them. **Play** plays the video with its sound (**Mute** below the picture silences it); when paused, the picture follows the playhead while you scrub, select rows or jump to problems. While you scrub, the picture updates a dozen times per second and shows the exact frame when you let go. A hidden dock frees the video decoder. Spotting with I, O and N works the same as with audio. A video has no waveform.

![A video stream in the dock: the picture left of the timeline, and the notice that the subtitle file changed on disk and was reloaded](images/Subtitles-Dock/dock-video-reload.png)

## Saving, undo and changes on disk

Every change is a step in **Undo/Redo** (Ctrl+Z, Ctrl+Y). The file name in the toolbar shows `(*)` while there are unsaved changes. **Save** in the dock, or Godot's own saving of edited resources, writes the subtitle in its own format (an `.srt` stays an `.srt`). A file format without a time offset gets the offset added to its times (the Save tooltip says so). A subtitle built into a scene or resource is saved with it.

The dock edits the same `Subtitle` resource as the Inspector and as a `SubtitlePlayer` that uses it in the editor: changes show everywhere at once.

When the subtitle file changes on disk (edited in another program), Godot reloads it when the editor gets the focus back, and the dock shows the new segments right away, keeping the selection, zoom and playhead. The reload is a step in Undo/Redo: **Undo** brings back the segments from before, so unsaved changes are never lost. If there were unsaved changes, a notification says so.

## From scripts

The timing tools are methods of `Subtitle`, for tool scripts and games:

**GDScript**
```gdscript
var subtitle: Subtitle = load("res://dialog/intro.srt")
subtitle.shift_times(-0.5) # Everything half a second earlier.
subtitle.sync_times(1.5, 2.0, 60.0, 62.5) # 1.5 s -> 2.0 s and 60.0 s -> 62.5 s, stretched in between.
var second := subtitle.split_segment(0, 2.0) # Index of the new segment, or -1.
subtitle.merge_segments(0) # Segments 0 and 1 become one again.
ResourceSaver.save(subtitle)
```

**C#**
```csharp
var subtitle = GD.Load<Subtitle>("res://dialog/intro.srt");
subtitle.ShiftTimes(-0.5); // Everything half a second earlier.
subtitle.SyncTimes(1.5, 2.0, 60.0, 62.5); // 1.5 s -> 2.0 s and 60.0 s -> 62.5 s, stretched in between.
int second = subtitle.SplitSegment(0, 2.0); // Index of the new segment, or -1.
subtitle.MergeSegments(0); // Segments 0 and 1 become one again.
ResourceSaver.Save(subtitle);
```

**C++ (GDExtension)**
```cpp
Ref<Subtitle> subtitle = ResourceLoader::get_singleton()->load("res://dialog/intro.srt");
subtitle->shift_times(-0.5); // Everything half a second earlier.
subtitle->sync_times(1.5, 2.0, 60.0, 62.5); // 1.5 s -> 2.0 s and 60.0 s -> 62.5 s, stretched in between.
int64_t second = subtitle->split_segment(0, 2.0); // Index of the new segment, or -1.
subtitle->merge_segments(0); // Segments 0 and 1 become one again.
ResourceSaver::get_singleton()->save(subtitle);
```

The segments are also available as a [`DataTable`](Class-DataTable) (this is what the dock's table shows). `set_from_data_table()` replaces the segments with new ones read from the rows; columns are found by name, and a missing column or cell keeps the default.

**GDScript**
```gdscript
var table: DataTable = subtitle.to_data_table()
table.set_cell(0, table.find_column("text"), "Edited")
subtitle.set_from_data_table(table)
```

**C#**
```csharp
DataTable table = subtitle.ToDataTable();
table.SetCell(0, table.FindColumn("text"), "Edited");
subtitle.SetFromDataTable(table);
```

**C++ (GDExtension)**
```cpp
Ref<DataTable> table = subtitle->to_data_table();
table->set_cell(0, table->find_column("text"), "Edited");
subtitle->set_from_data_table(table);
```
## Platforms

The dock is part of the editor (Windows, Linux, macOS, and the Android editor, where the shortcuts need a keyboard). It adds nothing to exported games, so the Web export and all other export platforms are not affected. The `Subtitle` methods of [From scripts](#from-scripts) work on every platform, the Web included: they only change numbers and texts in memory.

## Further

- [Subtitles](Subtitles): the subtitle formats and `SubtitleServer`.
- [Subtitle Player](Subtitle-Player): `subtitle_path` and sidecar files.
- [Subtitle Player](Subtitle-Player) and [Subtitle Display](Subtitle-Display): playing and showing subtitles in the game.
- [Subtitle](Class-Subtitle): `shift_times()`, `sync_times()`, `split_segment()`, `merge_segments()`, `validate()`.

Issues: #325, #443, #444

## Measurements

Windows 11, editor build (`target=editor`), a subtitle with 2000 segments of 1.5 s, the dock open, extra time per keypress beyond the frame (a frame takes about 7 ms):

| Action | First version | After the review fixes |
|---|---|---|
| Spot (I), only the dock shows the subtitle | not measured separately | 0.3 ms |
| Spot (I), the Inspector also shows the subtitle | 268 ms | 104 ms (spent in the Inspector's own table) |
| Add a segment (N) | not measured | 42 ms (226 ms when all rows were rebuilt) |
| Change one segment, the Inspector table updates in place (#445) | 104 ms | 17 ms (median of 5, incl. 2 frames) |

The dock refills only the rows that changed. Adding or removing a segment reuses the rows and only touches cells whose text changed.

The timing tools, the problem list and the video preview (#443, #444) add no work per keypress beyond the validation the dock already ran: the problem list is rebuilt only when the problems change, snapping reads a loudness table (one value per 10 ms, built once per waveform). A tool replaces the segments once, as one undo step.
