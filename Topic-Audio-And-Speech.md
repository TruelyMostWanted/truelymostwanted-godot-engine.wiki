# Audio and Speech

![Audio and Speech: Play music, sounds, voices and subtitles](images/Home/header-audio-and-speech.webp)

Play music, sounds, voices and subtitles. Choose a guide below.

<!-- toc -->
**Contents**

1\. [Audio](#audio)<br>
2\. [Speech and subtitles](#speech-and-subtitles)<br>
3\. [Coming in 0.4.0](#coming-in-040)
<!-- /toc -->

## Audio

<table>
<tr>
<td width="38%"><a href="Audio-Mixer"><img src="images/Home/guides/Audio-Mixer.webp" alt="Audio mixer" width="100%"></a></td>
<td><b><a href="Audio-Mixer">Audio mixer</a></b><br>Play music, ambience and sound effects on named channels that don't depend on any scene: the music keeps playing through a scene change, a playlist moves on by itself, and tracks cross-fade.</td>
</tr>
<tr>
<td width="38%"><a href="Audio-Commands"><img src="images/Home/guides/Audio-Commands.webp" alt="Audio commands" width="100%"></a></td>
<td><b><a href="Audio-Commands">Audio commands</a></b><br>Let a sound designer, a level or a mod decide what plays when, by editing a <code>.tres</code> or a CSV file instead of scripts.</td>
</tr>
<tr>
<td width="38%"><a href="Audio-Player-Fades-And-Playlists"><img src="images/Home/guides/Audio-Player-Fades-And-Playlists.webp" alt="Audio player and playlist" width="100%"></a></td>
<td><b><a href="Audio-Player-Fades-And-Playlists">Audio player and playlist</a></b><br>Fade music in and out, crossfade between two tracks and show what a playlist plays, all on the player node in your scene.</td>
</tr>
<tr>
<td width="38%"><a href="Audio-Track-Information"><img src="images/Home/guides/Audio-Track-Information.webp" alt="Audio Stream Track Info" width="100%"></a></td>
<td><b><a href="Audio-Track-Information">Audio Stream Track Info</a></b><br>Every <code>AudioStream</code> now carries the track information of its file: title, artist, album, track number, year, genre, a cover image and more, plus the format (sample rate, channels, bitrate, codec).</td>
</tr>
<tr>
<td width="38%"><a href="Audio-Waveform"><img src="images/Home/guides/Audio-Waveform.webp" alt="Audio Waveform" width="100%"></a></td>
<td><b><a href="Audio-Waveform">Audio Waveform</a></b><br>Show the waveform of a sound in a game or a tool: a music player, a voice-line review tool, a rhythm game seek bar.</td>
</tr>
<tr>
<td width="38%"><a href="Audio-Bus-Slider"><img src="images/Home/guides/Audio-Bus-Slider.webp" alt="Audio Bus Slider" width="100%"></a></td>
<td><b><a href="Audio-Bus-Slider">Audio Bus Slider</a></b><br>Let the player set the volume of one audio bus with one node, without script.</td>
</tr>
</table>

## Speech and subtitles

<table>
<tr>
<td width="38%"><a href="Text-to-Speech"><img src="images/Home/guides/Text-to-Speech.webp" alt="Text to speech" width="100%"></a></td>
<td><b><a href="Text-to-Speech">Text to speech</a></b><br>Read dialog, menus and tutorials aloud, for accessibility or as narration, with a different voice per character.</td>
</tr>
<tr>
<td width="38%"><a href="Subtitles"><img src="images/Home/guides/Subtitles.webp" alt="Subtitles" width="100%"></a></td>
<td><b><a href="Subtitles">Subtitles</a></b><br>Show subtitles and closed captions for voice lines, cutscenes and videos.</td>
</tr>
<tr>
<td width="38%"><a href="Subtitle-Player"><img src="images/Home/guides/Subtitle-Player.webp" alt="Subtitle Player" width="100%"></a></td>
<td><b><a href="Subtitle-Player">Subtitle Player</a></b><br>Show the subtitle of a voice line, a video or an animation without code for the timing.</td>
</tr>
<tr>
<td width="38%"><a href="Subtitle-Display"><img src="images/Home/guides/Subtitle-Display.webp" alt="Subtitle display" width="100%"></a></td>
<td><b><a href="Subtitle-Display">Subtitle display</a></b><br>Show subtitles on screen with one node. <code>SubtitleLabel</code> shows the lines of a <code>SubtitlePlayer</code>, with speaker names and colors, and follows the player's accessibility settings (on or off, text size) by itself.</td>
</tr>
<tr>
<td width="38%"><a href="Subtitles-Dock"><img src="images/Home/guides/Subtitles-Dock.webp" alt="Subtitles dock" width="100%"></a></td>
<td><b><a href="Subtitles-Dock">Subtitles dock</a></b><br>Edit subtitles where you can see and hear them. The Subtitles dock at the bottom of the editor shows the segments of a subtitle file as a table and on a timeline with the waveform of the voice line.</td>
</tr>
</table>

## Coming in 0.4.0

- [Support one AudioStreamPlayer with many speakers](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)
- [Add an AudioStreamPlayerServer to manage all players](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/927) · Guide: [Controlling all audio players](Controlling-All-Audio-Players)
- [Add a Pad base class and AudioStreamPad for soundboards](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/929)
- [Add AudioStreamTransition for changes between streams](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952) · Guide: [Stream transitions](Stream-Transitions)
- [Add AudioSpectrumTexture for live spectrum and waveform textures](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928) · Guide: [Audio Spectrum Texture](Audio-Spectrum-Texture)
- [Add a mute button node for games](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/953)
- [Add AudioStreamTransitionArea2D and 3D that change the music of a place](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010) · Guide: [Stream transition areas](Stream-Transition-Areas)
- [Run audio commands on a player or a speaker](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1589) · Guide: [Audio commands on players](Audio-Commands-On-Players)

[Home](Home) · Previous topic: [Data Formats](Topic-Data-Formats) · Next topic: [Settings and Input](Topic-Settings-And-Input)
