# Planned: Audio speakers and video textures

*Old notes from before the planning. The plans are frozen now and win over this page: [Audio Speakers](Audio-Speakers) ([#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926)) and [Video On Many Surfaces](Video-On-Many-Surfaces) ([#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)). The open questions below are from that time.*

Part of [Version 0.4.0](Planned-Version-0.4.0)

<!-- toc -->
**Contents**

1\. [The idea in short](#the-idea-in-short)<br>
2\. [How it works today](#how-it-works-today)<br>
&emsp;2.1\. [Who does what](#who-does-what)<br>
&emsp;2.2\. [Audio: from the player to the device](#audio-from-the-player-to-the-device)<br>
&emsp;2.3\. [Audio: what happens over time](#audio-what-happens-over-time)<br>
&emsp;2.4\. [Normal, 2D and 3D players](#normal-2d-and-3d-players)<br>
&emsp;2.5\. [Video: picture and sound](#video-picture-and-sound)<br>
&emsp;2.6\. [What both have in common](#what-both-have-in-common)<br>
3\. [What changes](#what-changes)<br>
&emsp;3.1\. [1 player, N speakers](#1-player-n-speakers)<br>
&emsp;3.2\. [Speakers on `Master`](#speakers-on-master)<br>
&emsp;3.3\. [`output_mode` of a bus](#output_mode-of-a-bus)<br>
&emsp;3.4\. [1 player, 1 texture, N usages](#1-player-1-texture-n-usages)<br>
&emsp;3.5\. [Today and planned side by side](#today-and-planned-side-by-side)<br>
4\. [Names](#names)<br>
5\. [Open questions](#open-questions)
<!-- /toc -->

## The idea in short

| | Today | Planned |
|---|---|---|
| **Audio** | 1 player = 1 position in the world | **1 player, N speakers**: the sound is decoded once and comes out of many places |
| **Video** | The player draws itself; other places need code | **1 player, 1 texture, N usages**: the video is decoded once and shows on many surfaces |

Example: a DJ mixes two songs. The result comes out of 6 speakers in the club, and the music video runs on the screen behind the DJ.

## How it works today

### Who does what

| Part | Job | Compare with |
|---|---|---|
| `AudioStream` | Holds the audio data, for example `song.ogg` | Record |
| `AudioStreamPlayback` | One running playback with its own position. Delivers samples | Turntable |
| `AudioStreamPlayer`, `2D`, `3D` | Node with play, stop, volume and bus | Buttons |
| Bus | Adds up sounds, applies effects, sends the result to the next bus | Mixer channel |
| `AudioServer` | Asks every playback for samples and mixes the buses | Mixing desk |
| `AudioDriver` | Hands the finished mix to the operating system | Cable to the speakers |

### Audio: from the player to the device

Every player has its own playback. The `AudioServer` **adds** all of them into their buses. `Master` is always the last bus.

```mermaid
flowchart LR
    P1["AudioStreamPlayer<br/>song_a.ogg"] --> B1["Playback 1"]
    P2["AudioStreamPlayer<br/>song_b.ogg"] --> B2["Playback 2"]
    P3["AudioStreamPlayer2D<br/>coin.wav"] --> B3["Playback 3"]
    P4["AudioStreamPlayer3D<br/>steps.wav"] --> B4["Playback 4"]
    subgraph AS["AudioServer"]
        M["Bus: Music<br/>sum, effects, volume"]
        S["Bus: Sfx<br/>sum, effects, volume"]
        MA["Bus: Master<br/>sum, effects, volume"]
    end
    B1 -- "x volume" --> M
    B2 -- "x volume" --> M
    B3 -- "x volume left / right" --> S
    B4 -- "x volume left / right" --> S
    M --> MA
    S --> MA
    MA --> D["AudioDriver"] --> O["Headphones"]
```

Effects run once per bus, not once per player.

### Audio: what happens over time

`play()` makes no sound by itself. It only registers the playback. The audio device then asks for one small block after another (512 frames, about 12 ms at 44.1 kHz).

```mermaid
sequenceDiagram
    participant G as Game script
    participant P as AudioStreamPlayer
    participant S as AudioServer
    participant B as AudioStreamPlayback
    participant D as AudioDriver
    G->>P: play()
    P->>B: create from the AudioStream
    P->>S: start_playback_stream(playback, bus, volume, pitch)
    loop Every block, usually on the audio thread
        D->>S: next block, please
        S->>B: mix()
        B-->>S: decoded samples
        S->>S: multiply by volume, add into the bus
        S->>S: last bus to Master: effects, volume, send
        S-->>D: finished Master mix
    end
```

### Normal, 2D and 3D players

All three take the same path. They differ only in how they calculate the volume. The position is turned into "how loud left, how loud right" **before** the bus. Inside a bus there are no positions any more.

| | `AudioStreamPlayer` | `AudioStreamPlayer2D` | `AudioStreamPlayer3D` |
|---|---|---|---|
| **Volume from** | `volume_db` | Position on the screen, distance | Position and distance to the listener |
| **Extra** | - | Bus override by `Area2D` | Muffled highs, Doppler, reverb bus and bus override by `Area3D` |
| **Starts** | At once | In the next physics frame | In the next physics frame |

### Video: picture and sound

`VideoStreamPlayer` is a `Control`. It decodes the file itself, draws the picture and writes the sound into its bus.

```mermaid
flowchart LR
    F["film.webm / film.ogv"] --> V["VideoStreamPlayer<br/>(Control)"]
    V --> PB["VideoStreamPlayback"]
    PB -- "picture" --> T["ImageTexture"]
    T --> C["Player draws itself<br/>as a Control"]
    T -. "only by code:<br/>get_video_texture()" .-> X["Material, Sprite2D, ..."]
    PB -- "sound" --> R["Resampler buffer"]
    R -- "x volume" --> B["Bus"]
    B --> MA["Bus: Master"] --> D["AudioDriver"]
```

### What both have in common

| | `AudioStreamPlayer` | `VideoStreamPlayer` |
|---|---|---|
| **File** | `AudioStream` | `VideoStream` |
| **Running playback** | `AudioStreamPlayback` | `VideoStreamPlayback` |
| **Controls** | Play, stop, pause, position, volume, bus | The same, plus the audio track |
| **Sound ends up in** | A bus | A bus |
| **Who decodes** | The `AudioServer` asks for samples, block by block | The player decodes every game frame and fills a buffer |
| **Position in the world** | 2D and 3D | None |
| **Outputs** | 1 | 1 picture as a `Control`, 1 sound |

The most important point: **both write their sound into a bus.** Whatever can play a bus can therefore play songs, sound effects and videos.

## What changes

### 1 player, N speakers

New nodes `AudioSpeaker`, `AudioSpeaker2D` and `AudioSpeaker3D`. A speaker takes the finished mix of one bus (default: `Master`) and puts it out at its own position, with its own volume and range.

```mermaid
flowchart LR
    P1["AudioStreamPlayer<br/>song_a.ogg"] --> DJ
    P2["AudioStreamPlayer<br/>song_b.ogg"] --> DJ
    DJ["Bus: DJ<br/>sum, effects, volume"]
    DJ --> S1["AudioSpeaker3D 1<br/>own position"]
    DJ --> S2["AudioSpeaker3D 2<br/>own position"]
    DJ --> S3["AudioSpeaker3D N<br/>own position"]
    S1 --> MA["Bus: Master"]
    S2 --> MA
    S3 --> MA
    MA --> D["AudioDriver"]
    classDef new fill:#2e7d32,color:#ffffff,stroke:#1b5e20
    class S1,S2,S3 new
```

Green is new. Today the position is calculated before the bus; a speaker calculates it **after** the bus. The songs are still decoded once each, and the effects run once.

### Speakers on `Master`

`Master` works too, so nobody has to know about buses. The speakers then sit **behind** `Master` and go straight to the device. Their sound never enters `Master` again, so there is no feedback loop.

```mermaid
flowchart LR
    P["All players"] --> MA["Bus: Master<br/>sum, effects, volume"]
    MA --> S1["AudioSpeaker3D 1"]
    MA --> S2["AudioSpeaker3D N"]
    S1 --> X["Final sum"]
    S2 --> X
    X --> D["AudioDriver"]
    classDef new fill:#2e7d32,color:#ffffff,stroke:#1b5e20
    class S1,S2,X new
```

With `Master`, everything comes out of the speakers, also steps and menu clicks. For music only, use an own bus.

### `output_mode` of a bus

| Value | Behavior |
|---|---|
| `AUTO` (default) | Heard directly until an active `AudioSpeaker` plays this bus, then only through the speakers |
| `DIRECT_AND_SPEAKERS` | Heard directly and through the speakers |
| `SPEAKERS_ONLY` | Only through the speakers; silent without one |

```mermaid
flowchart TD
    A["Bus mix is finished"] --> M{"output_mode"}
    M -- "AUTO" --> Q{"Active AudioSpeaker<br/>on this bus?"}
    Q -- "no" --> DI["Direct, as today"]
    Q -- "yes" --> SP["Only speakers"]
    M -- "DIRECT_AND_SPEAKERS" --> BO["Direct and speakers"]
    M -- "SPEAKERS_ONLY" --> SP
```

### 1 player, 1 texture, N usages

`VideoStreamPlayer` gets `target_texture` (a `DrawableTexture2D`) and its own `output_mode`. The same texture goes into as many materials, sprites and controls as needed, in the Inspector and without code.

```mermaid
flowchart LR
    F["film.webm / film.ogv"] --> V["VideoStreamPlayer"]
    V -- "picture" --> T["target_texture<br/>DrawableTexture2D"]
    T --> U1["MeshInstance3D<br/>material"]
    T --> U2["Sprite2D"]
    T --> U3["TextureRect"]
    V -- "sound" --> B["Bus: Cinema"]
    B --> S1["AudioSpeaker3D 1"]
    B --> S2["AudioSpeaker3D N"]
    S1 --> MA["Bus: Master"]
    S2 --> MA
    MA --> D["AudioDriver"]
    classDef new fill:#2e7d32,color:#ffffff,stroke:#1b5e20
    class T,S1,S2 new
```

| `output_mode` | Behavior |
|---|---|
| `AUTO` (default) | Draws itself until a `target_texture` is set, then only into the texture |
| `DIRECT_AND_TEXTURE` | Draws itself and into the texture |
| `TEXTURE_ONLY` | Only into the texture; the editor warns when none is set |

`ColorRect` has no texture property; it needs a shader material. The sound needs no switch of its own: the bus decides.

### Today and planned side by side

| Case | Today | Planned |
|---|---|---|
| One song from 6 places | 6 players, 6 times decoded, can drift apart | 1 player, 6 speakers, decoded once |
| Mix of two songs with effects from 6 places | Not possible with nodes | Both players on one bus, 6 speakers |
| One video on 10 TVs | Code with `get_video_texture()` | 1 player, 1 texture, 10 usages |
| Existing project | - | Unchanged: without speakers and `target_texture` everything stays as it is |

## Names

| Name | Kind | Job |
|---|---|---|
| `AudioSpeaker`, `AudioSpeaker2D`, `AudioSpeaker3D` | New nodes | Put out the mix of one bus. Counterpart of `AudioListener2D` and `AudioListener3D` |
| `output_mode` of a bus | New enum | Directly, through speakers or both |
| `output_mode` of `VideoStreamPlayer` | New enum | Draw itself, into the texture or both |
| `target_texture` of `VideoStreamPlayer` | New property | The `DrawableTexture2D` the video is written into |

Existing Godot classes keep their names.

## Open questions

- **Where does a speaker send its sound?** Proposal: to the place its bus would have sent it, so no extra setting is needed.
- **Clipping:** many speakers add up, and a limiter on `Master` does not see speakers that play `Master`. How is this limited?
- **Web export:** sounds played as samples bypass the mixer, so speakers would not get them.
- **Cost of the video copy:** writing into a `DrawableTexture2D` is one extra copy per frame. How much is it for large videos and on phones?
- **Many different videos in one room:** each needs its own bus. Should a speaker also take a player directly as its source later?
- **Picture and sound in sync:** Godot currently does not correct the delay of the audio device for videos.
- **Doppler per speaker:** not in the first version.
