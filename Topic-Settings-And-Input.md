# Settings and Input

![Settings and Input: Give players their settings, saved and ready to use](images/Home/header-settings-and-input.png)

Give players their settings, saved and ready to use. Choose a guide below.

<!-- toc -->
**Contents**

1\. [Settings: basics](#settings-basics)<br>
2\. [Settings: sound and input](#settings-sound-and-input)<br>
3\. [Settings: display and graphics](#settings-display-and-graphics)<br>
4\. [Settings: ready-made buttons](#settings-ready-made-buttons)<br>
5\. [Coming in 0.4.0](#coming-in-040)<br>
<!-- /toc -->

## Settings: basics

<table>
<tr>
<td width="38%"><a href="Settings-Servers"><img src="images/Settings-Servers/ps-settings-general.png" alt="Settings servers" width="100%"></a></td>
<td><b><a href="Settings-Servers">Settings servers</a></b><br>Player settings (volume, language, key bindings, video mode, your game's own options) are loaded when the game starts, pushed to the engine, changed in an options menu and saved to <code>user://</code>.</td>
</tr>
<tr>
<td width="38%"><a href="Project-Settings-Of-Truely"><img src="images/Project-Settings-Of-Truely/ps-localization-tab.png" alt="Project Settings of Truely" width="100%"></a></td>
<td><b><a href="Project-Settings-Of-Truely">Project Settings of Truely</a></b><br>The Project Settings of this engine are Godot's, plus the settings our fork adds.</td>
</tr>
<tr>
<td width="38%"><a href="Language-Settings"><img src="images/Language-Settings/ps-localization-translations.png" alt="Language Settings" width="100%"></a></td>
<td><b><a href="Language-Settings">Language Settings</a></b><br>The player's language, stored in <code>user://</code> and applied to <code>TranslationServer</code> before the first frame is drawn.</td>
</tr>
<tr>
<td width="38%"><a href="Engine-Settings"><img src="images/Engine-Settings/ps-application-run.png" alt="Engine Settings" width="100%"></a></td>
<td><b><a href="Engine-Settings">Engine Settings</a></b><br>The player's frame rate limit, battery saver and physics interpolation, stored in <code>user://</code> and applied to <code>Engine</code> and <code>OS</code> by the <code>EngineSettingsServer</code> (settings server).</td>
</tr>
<tr>
<td width="38%"><a href="Accessibility-Settings"><img src="images/Accessibility-Settings/ps-gui-theme.png" alt="Accessibility Settings" width="100%"></a></td>
<td><b><a href="Accessibility-Settings">Accessibility Settings</a></b><br>Larger UI and text, high contrast, spoken menus and less motion, stored in <code>user://</code> and applied before the first menu is shown.</td>
</tr>
</table>

## Settings: sound and input

<table>
<tr>
<td width="38%"><a href="Audio-Bus-Settings"><img src="images/Audio-Bus-Settings/audio-dock-layout.png" alt="Audio Bus Settings" width="100%"></a></td>
<td><b><a href="Audio-Bus-Settings">Audio Bus Settings</a></b><br>The player's volume, mute and solo per audio bus, stored in <code>user://</code> and applied to <code>AudioServer</code> before the first sound plays by the <code>AudioBusSettingsServer</code> (settings server).</td>
</tr>
<tr>
<td width="38%"><a href="Audio-Device-Settings"><img src="images/Audio-Device-Settings/ps-settings-audio-device.png" alt="Audio Device Settings" width="100%"></a></td>
<td><b><a href="Audio-Device-Settings">Audio Device Settings</a></b><br>The player's output and input audio device, stored in <code>user://</code> and applied to <code>AudioServer</code> before the first sound plays by the <code>AudioDeviceSettingsServer</code> (settings server).</td>
</tr>
<tr>
<td width="38%"><a href="TTS-Persona-Settings"><img src="images/TTS-Persona-Settings/ps-audio-general.png" alt="TTS Persona Settings" width="100%"></a></td>
<td><b><a href="TTS-Persona-Settings">TTS Persona Settings</a></b><br>The player's voice, speed and volume of your game's text-to-speech personas, and the player's default persona, stored in <code>user://</code> and applied to <code>TTSServer</code> before the game speaks.</td>
</tr>
<tr>
<td width="38%"><a href="Input-Settings"><img src="images/Input-Settings/ps-input-devices-pointing.png" alt="Input Settings" width="100%"></a></td>
<td><b><a href="Input-Settings">Input Settings</a></b><br>How input feels for the player: sensitivity and inversion per device, the gamepad deadzone, vibration, and actions that are toggled instead of held.</td>
</tr>
<tr>
<td width="38%"><a href="Input-Map-Settings"><img src="images/Input-Map-Settings/ps-input-map.png" alt="Input Map Settings" width="100%"></a></td>
<td><b><a href="Input-Map-Settings">Input Map Settings</a></b><br>The player's key, mouse and gamepad bindings, stored in <code>user://</code> and applied to the <code>InputMap</code> before the first scene runs.</td>
</tr>
<tr>
<td width="38%"><a href="Input-Icons"><img src="images/Input-Icons/insp-input-icon-set.png" alt="Input Icons" width="100%"></a></td>
<td><b><a href="Input-Icons">Input Icons</a></b><br>Button prompts ("Press A to jump") need one icon per key, mouse button, gamepad button and stick direction, and the right gamepad family (Xbox, PlayStation, Nintendo).</td>
</tr>
</table>

## Settings: display and graphics

<table>
<tr>
<td width="38%"><a href="Window-Settings"><img src="images/Window-Settings/ps-display-window.png" alt="Window Settings" width="100%"></a></td>
<td><b><a href="Window-Settings">Window Settings</a></b><br>Fullscreen or windowed, the resolution, the monitor and V-Sync: <code>WindowSettingsServer</code> stores the player's choice in <code>user://</code> and opens the main window with it, before the first frame, so it never jumps.</td>
</tr>
<tr>
<td width="38%"><a href="Render-Quality-Settings"><img src="images/Render-Quality-Settings/ps-scaling-3d.png" alt="Render Quality Settings" width="100%"></a></td>
<td><b><a href="Render-Quality-Settings">Render Quality Settings</a></b><br>Render scale, anti-aliasing, mesh LOD, variable rate shading and occlusion culling.</td>
</tr>
<tr>
<td width="38%"><a href="Texture-Settings"><img src="images/Texture-Settings/ps-textures.png" alt="Texture Settings" width="100%"></a></td>
<td><b><a href="Texture-Settings">Texture Settings</a></b><br>Anisotropic filtering, mipmap bias, decal and projector filters and the 2D texture options.</td>
</tr>
<tr>
<td width="38%"><a href="Texture-Streaming-Settings"><img src="images/Texture-Streaming-Settings/ps-textures-streaming.png" alt="Texture Streaming Settings" width="100%"></a></td>
<td><b><a href="Texture-Streaming-Settings">Texture Streaming Settings</a></b><br>Texture streaming keeps only the mip levels the camera needs in VRAM. <code>TextureStreamingSettingsServer</code> stores whether the player wants it and how much VRAM it may use, in <code>user://</code>.</td>
</tr>
<tr>
<td width="38%"><a href="Shadow-Settings"><img src="images/Shadow-Settings/ps-lights-and-shadows.png" alt="Shadow Settings" width="100%"></a></td>
<td><b><a href="Shadow-Settings">Shadow Settings</a></b><br>Shadow resolution and soft shadow quality: <code>ShadowSettingsServer</code> stores the player's choice in <code>user://</code> and pushes it to the renderer and the root viewport before the main scene loads.</td>
</tr>
<tr>
<td width="38%"><a href="Render-Effect-Settings"><img src="images/Render-Effect-Settings/insp-environment.png" alt="Render Effect Settings" width="100%"></a></td>
<td><b><a href="Render-Effect-Settings">Render Effect Settings</a></b><br>Turn off SSAO, glow or fog, set the quality of the screen-space effects and adjust brightness, contrast and saturation.</td>
</tr>
<tr>
<td width="38%"><a href="Graphics-Presets"><img src="images/Graphics-Presets/ps-settings-graphics-preset.png" alt="Graphics Presets" width="100%"></a></td>
<td><b><a href="Graphics-Presets">Graphics Presets</a></b><br>Low, Medium, High, Ultra, your own presets and "Custom": <code>GraphicsPresetSettingsServer</code> sets the values of the four graphics domains in one call and remembers which preset the player picked.</td>
</tr>
<tr>
<td width="38%"><a href="Camera-3D-Settings"><img src="images/Camera-3D-Settings/cam-node-inspector.png" alt="Camera 3D Settings" width="100%"></a></td>
<td><b><a href="Camera-3D-Settings">Camera 3D Settings</a></b><br>The player's field of view, clip planes and the strength of camera shake, head bob and motion blur, stored in <code>user://</code> and applied to your player cameras by the <code>Camera3DSettingsServer</code> (settings server).</td>
</tr>
<tr>
<td width="38%"><a href="XR-Settings"><img src="images/XR-Settings/ps-xr-openxr.png" alt="XR Settings" width="100%"></a></td>
<td><b><a href="XR-Settings">XR Settings</a></b><br>The player's foveation, render scale, refresh rate, performance levels and hand options for a headset, stored in <code>user://</code> and pushed to the OpenXR interface by the <code>XRSettingsServer</code> (settings server).</td>
</tr>
</table>

## Settings: ready-made buttons

<table>
<tr>
<td width="38%"><a href="Device-Option-Buttons"><img src="images/Device-Option-Buttons/option-buttons-running.png" alt="Device Option Buttons" width="100%"></a></td>
<td><b><a href="Device-Option-Buttons">Device Option Buttons</a></b><br>Ready-made menus for an options screen and for tools: the input device of the first player, the screen, the window resolution, the GPU, a window, an input action and a text-to-speech voice.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Audio-Device-Option-Button">Audio Device Option Button</a></b><br>Let the player pick the audio output or the microphone in an options menu.</td>
</tr>
<tr>
<td width="38%"><a href="Locale-Option-Button"><img src="images/Locale-Option-Button/locale-option-button-popup.png" alt="Locale Option Button" width="100%"></a></td>
<td><b><a href="Locale-Option-Button">Locale Option Button</a></b><br>Locale option button: a ready-made language menu that lists the project's locales by their own names.</td>
</tr>
</table>

## Coming in 0.4.0

- [Report background, focus and window changes on all platforms](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944)

[Home](Home) · Previous topic: [Audio and Speech](Topic-Audio-And-Speech) · Next topic: [Languages](Topic-Languages)
