# Loading and Saving

![Loading and Saving: Load, save and stream everything your game needs](images/Home/header-loading-and-saving.webp)

Load, save and stream everything your game needs. Choose a guide below.

<!-- toc -->
**Contents**

1\. [Loading and saving resources](#loading-and-saving-resources)<br>
2\. [Packs and streaming](#packs-and-streaming)<br>
3\. [Image, sound, video, font and scene files](#image-sound-video-font-and-scene-files)<br>
4\. [Coming in 0.4.0](#coming-in-040)<br>
<!-- /toc -->

## Loading and saving resources

<table>
<tr>
<td colspan="2"><b><a href="Resource-Format-Limits">Resource format limits</a></b><br>Upstream Godot holds at most 64 resource format loaders and 64 savers; a plugin that adds one more fails, and its file format is silently missing.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Loader-Index">Loader index</a></b><br>Fast loader lookup through an index by extension.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Simple-Resource-Formats">Simple resource formats</a></b><br>Teach the engine a new file format with two functions instead of a <code>ResourceFormatLoader</code> and a <code>ResourceFormatSaver</code> class.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Load-Results">Load results</a></b><br>Load and save results with error code and message; C# <code>TryLoad&lt;T&gt;</code>.</td>
</tr>
<tr>
<td width="38%"><a href="Load-Requests"><img src="images/Home/guides/Load-Requests.webp" alt="Load Requests" width="100%"></a></td>
<td><b><a href="Load-Requests">Load Requests</a></b><br>Load everything a screen waits for with one object and show its progress without polling: resources, the files of a manifest, preloads, scenes built over several frames, thousands of spawned nodes and steps of your own.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Threaded-Saving">Threaded Saving</a></b><br>Save a resource on a thread: the file is written and replaced off the frame, with progress and a result; <code>ResourceSaver.save_threaded_request()</code>.</td>
</tr>
<tr>
<td width="38%"><a href="Resource-Paths"><img src="images/Home/guides/Resource-Paths.webp" alt="Resource paths" width="100%"></a></td>
<td><b><a href="Resource-Paths">Resource paths</a></b><br>Every loaded resource knows the file it came from in <code>resource_path</code>, and the resource cache maps each path to at most one resource.</td>
</tr>
<tr>
<td width="38%"><a href="Resource-Database"><img src="images/Home/guides/Resource-Database.webp" alt="Resource database" width="100%"></a></td>
<td><b><a href="Resource-Database">Resource database</a></b><br>Load items, enemies or level data once and find them later by a short key, a type or a pattern, without keeping them alive in a scene.</td>
</tr>
<tr>
<td width="38%"><a href="Startup-Preloads"><img src="images/Home/guides/Startup-Preloads.webp" alt="Startup preloads" width="100%"></a></td>
<td><b><a href="Startup-Preloads">Startup preloads</a></b><br>The menu music, the UI font and the icons of the first screen must be in memory before the first scene shows.</td>
</tr>
</table>

## Packs and streaming

<table>
<tr>
<td width="38%"><a href="PCK-Packages"><img src="images/Home/guides/PCK-Packages.webp" alt="PCK packages" width="100%"></a></td>
<td><b><a href="PCK-Packages">PCK packages</a></b><br>Mods, DLC, patches and level editors all work with <code>.pck</code> files. <code>PCKPackageServer</code> opens a pack and lists its files without mounting it, reads and verifies single files, builds and extracts packs, and mounts and unmounts them while the game runs.</td>
</tr>
<tr>
<td width="38%"><a href="Streaming-Assets"><img src="images/Home/guides/Streaming-Assets.webp" alt="Streaming assets" width="100%"></a></td>
<td><b><a href="Streaming-Assets">Streaming assets</a></b><br>Some files should not go into the main pack in imported form: videos a player seeks in, raw data that a native library opens by OS path, files that modders replace.</td>
</tr>
</table>

## Image, sound, video, font and scene files

<table>
<tr>
<td width="38%"><a href="Image-Files"><img src="images/Home/guides/Image-Files.webp" alt="Image files" width="100%"></a></td>
<td><b><a href="Image-Files">Image files</a></b><br>Load screenshots, mod textures and downloaded pictures with <code>load()</code>, and save images with <code>ResourceSaver.save()</code>.</td>
</tr>
<tr>
<td width="38%"><a href="Audio-Files"><img src="images/Home/guides/Audio-Files.webp" alt="Audio files" width="100%"></a></td>
<td><b><a href="Audio-Files">Audio files</a></b><br>Play music and sounds that the editor never imported: a player's own music folder, sounds of a mod, recordings in <code>user://</code>.</td>
</tr>
<tr>
<td width="38%"><a href="Opus-Audio"><img src="images/Home/guides/Opus-Audio.webp" alt="Opus audio" width="100%"></a></td>
<td><b><a href="Opus-Audio">Opus audio</a></b><br>Play <code>.opus</code> files: music and sounds with better quality than MP3 or Ogg Vorbis at the same bitrate.</td>
</tr>
<tr>
<td width="38%"><a href="Video-Files"><img src="images/Home/guides/Video-Files.webp" alt="Video files" width="100%"></a></td>
<td><b><a href="Video-Files">Video files</a></b><br>Play Ogg Theora videos (<code>.ogv</code>) from any folder: intro videos in <code>res://</code>, cutscenes a mod ships, or videos downloaded to <code>user://</code>.</td>
</tr>
<tr>
<td width="38%"><a href="WebM-Video"><img src="images/Home/guides/WebM-Video.webp" alt="WebM video" width="100%"></a></td>
<td><b><a href="WebM-Video">WebM video</a></b><br>Play <code>.webm</code> videos with VP9 or VP8 video and Opus or Vorbis audio, including videos with an alpha channel (transparency).</td>
</tr>
<tr>
<td width="38%"><a href="Font-Files"><img src="images/Home/guides/Font-Files.webp" alt="Font files" width="100%"></a></td>
<td><b><a href="Font-Files">Font files</a></b><br>Let players and mods bring their own fonts. <code>load()</code> reads TrueType, OpenType, WOFF, WOFF2, Type 1 and BMFont files at runtime as a <code>FontFile</code>, and <code>ResourceSaver.save()</code> writes a loaded font back to its file.</td>
</tr>
<tr>
<td width="38%"><a href="Scene-Formats"><img src="images/Home/guides/Scene-Formats.webp" alt="Scene formats" width="100%"></a></td>
<td><b><a href="Scene-Formats">Scene formats</a></b><br>Load 3D models that a player or a mod brings along, and export scenes from an in-game level editor.</td>
</tr>
</table>

## Coming in 0.4.0

- [Load and save large data files in the background](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)
- [Support animated PNG and GIF images](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931) · Guide: [Animated images](Animated-Images)
- [Support streaming a video into a DrawableTexture2D](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)
- [Add VideoStreamTransition for changes between videos](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417) · Guide: [Video transitions](Video-Transitions)

[Home](Home) · Previous topic: [Paths and Files](Topic-Paths-And-Files) · Next topic: [Data Formats](Topic-Data-Formats)
