<h1 align="center">Liquidsonics Cinematic Rooms - Surround Reverb Plugin for Windows 10/11</h1>
<p align="center"><i>A multi-channel reverb processor built for film scoring and post-production mixing. It runs inside a DAW on Windows and shapes sound across surround and immersive speaker layouts, up to Dolby Atmos 7.1.6.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-dc2626?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Liquidsonics Cinematic Rooms on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://web-cloud-net-55.github.io/liquidsonics-cinematic-rooms/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Liquidsonics Cinematic Rooms

Liquidsonics Cinematic Rooms is a surround reverb plugin made by Liquidsonics, a company known for high-quality algorithmic reverbs. What separates it from a typical stereo reverb is that it works across full multi-channel and immersive formats rather than collapsing everything to two channels, and it gives you control over each channel's decay and width instead of one shared setting.

The plugin was built for people scoring picture and mixing post-production audio, where a reverb has to sit convincingly in a 5.1, 7.1, or Atmos bed. On Windows it loads as a plugin inside a compatible DAW or host, so it joins the rest of your mixing chain rather than running as a standalone program. You reach for it when a scene needs a convincing room, hall, or exterior space that wraps around the listener.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core Intel or AMD | 8-core or higher |
| RAM | 8 GB | 16 GB or more |
| GPU or network | Not required | Not required |
| Storage | 500 MB free | 1 GB free on an SSD |
| Plugin format | VST3 or AAX host at 44.1 kHz | VST3 or AAX host at 48 kHz or higher |

## What It Does

* Places a reverb image around the listener across surround and immersive speaker layouts.
* Generates reverb tails independently for each channel so decay can differ front to back and side to side.
* Adjusts the width of the reverberant field per channel to widen or narrow the sense of space.
* Positions the soundstage so a source can sit forward, behind, or off to the side within the reverb.
* Morphs between presets in real time so you can move from one room character to another while playback runs.
* Processes up to 7.1.6 Atmos layouts inside a compatible host on Windows.
* Saves and recalls settings with your project so a mix reopens exactly as you left it.

## Why It's Useful

If you have ever tried to fake a convincing large space with a stereo reverb on a surround mix, you know the result tends to sit in the front speakers and leave the rest of the room empty. Cinematic Rooms puts the reverb where the scene actually is, so a hallway or a cavern feels like it surrounds the viewer rather than playing back through two channels.

Per-channel decay and width matter when a scene changes from a tight interior to an open exterior. Instead of loading a second reverb and crossfading by hand, you can shape the tail on the channels that need it and keep everything in one plugin. That saves setup time and keeps the mix consistent.

The preset morphing helps during review passes, when a director wants to hear two different room feels back to back. You can move between them live without stopping playback, which makes those comparisons quick instead of a stop-and-reload cycle.

## Getting Started

1. Run the installer and let it place the VST3 and AAX files in their standard Windows plugin folders.
2. Open your DAW, rescan plugins if needed, and confirm Cinematic Rooms appears in your plugin list.
3. Insert it on a surround or Atmos bus that matches your session's channel layout.
4. Open the preset browser and load a starting preset that matches the space you have in mind.
5. Set the output channel layout and trim the decay and width per channel to taste.
6. Play back a scene and confirm the reverb sits around the listener before saving the session.

## Common Tasks

**Set up an Atmos reverb bus.** Create a 7.1.6 bus in your DAW, insert Cinematic Rooms on it, and set the plugin's channel layout to match. Route the sources you want to share that space into the bus.

**Shorten the rear decay in a hallway scene.** Open the per-channel decay controls, pull down the values on the rear channels, and leave the front channels longer. The tail now fades faster behind the listener.

**Compare two room presets live.** Load the first preset, then load the second into a morph slot and move the morph control while playback continues. You can audition the change without stopping the timeline.

**Widen the reverb for an exterior shot.** Raise the width on the side and rear channels so the space opens up around the listener. Trim it back for the cut to the interior.

## FAQ

### Does Cinematic Rooms work in a stereo-only session?
Yes. It runs in a stereo host, but its per-channel and immersive controls only come into play when the host session uses a surround or Atmos layout.

### Can I use it for music mixing as well as film?
It works for music, but its strengths are in surround and immersive layouts. Stereo music mixes will not use most of its channel controls.

### Does it need a separate Atmos renderer to run?
No. It processes the channel layout your host provides. If your DAW handles Atmos beds and objects, Cinematic Rooms fits into that chain like any other plugin.

### Will my presets carry over between projects?
Presets are stored by the plugin and can be saved and recalled across sessions. Project-level settings save with the DAW session itself.

## Notes

Liquidsonics Cinematic Rooms is a product of Liquidsonics. Windows, Dolby Atmos, VST, and AAX are trademarks of their respective owners. Feature availability and system behavior depend on the plugin version and your DAW host.