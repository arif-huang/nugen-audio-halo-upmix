<h1 align="center">Nugen Audio Halo Upmix - Immersive Upmixing Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3178c6?style=flat" alt="Release 2026"></p>

<p align="center"><i>Nugen Audio Halo Upmix - stereo to surround upmix, channel spread control, immersive mix plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Nugen Audio Halo Upmix on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://arif-huang.github.io/nugen-audio-halo-upmix/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Nugen Audio Halo Upmix

Nugen Audio Halo Upmix is a surround upmixing plug-in from Nugen Audio that converts stereo and multichannel material into immersive formats. It runs as a VST3, AAX, or AU plugin inside a compatible DAW and exposes adjustable channel spread along with detailed control over the generated surround field.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 16 GB |
| GPU or network | Not required | Not required |
| Storage | 200 MB free | 500 MB free |
| Host format | VST3 or AAX host | 64-bit DAW with multichannel bus support |
​
## Recipes

### Recipe 1: Upmix a stereo stem to 5.1 inside your DAW

Turn a finished stereo mix into a six-channel surround version.

1. Insert Halo Upmix on a stereo track and open the plug-in window.
2. Set the output format selector to 5.1 and confirm the host track bus is routed to a 5.1 output.
3. Adjust the Upmix amount so front L/R stay close to the original.
4. Trim Center and Surround levels with the per-channel faders before rendering.

**Gotcha:** If the host track stays stereo, the surround channels are silently discarded, so set the track output to 5.1 first.

### Recipe 2: Widen the surround field with channel spread

Control how far the upmixed content extends into the rear channels.

1. Load Halo Upmix on the source track and open the Spread controls.
2. Lower the spread value to keep energy anchored to the front pair.
3. Raise spread gradually and A/B against the original stereo mix.
4. Save the setting as a preset in the plug-in preset menu.

**Gotcha:** High spread values smear mono-ish lead vocals into the surrounds, so automate spread lower during vocal sections.

### Recipe 3: Keep the original stereo mix intact with a bypass blend

Deliver a surround version that still matches the stereo reference.

1. Route the source to Halo Upmix and set the Upmix control to 100 percent.
2. Use the dry/wet or blend control to reintroduce part of the untouched stereo signal.
3. Compare a null test against the original file in your editor.
4. Print the surround stem once the blend feels right.

**Gotcha:** Host latency compensation must be enabled, otherwise the dry and wet paths drift and the blend sounds phasey.

### Recipe 4: Upmix a multichannel stem to a larger format

Extend a 5.1 stem up to 7.1 or an immersive layout.

1. Insert Halo Upmix on a 5.1 track and select the target output format.
2. Set the existing channels to pass through and generate only the new channels.
3. Check the LFE and back-surround levels against the original bed.
4. Render a stem and audition it in the target monitoring layout.

**Gotcha:** Some formats require explicit channel mapping in the host after the plug-in, so verify the routing in the DAW mixer.

### Recipe 5: Automate spread over a song section
​
Change the surround width across the timeline for effect.

1. Enable the host automation lane for the Halo Upmix spread parameter.
2. Write a narrow value on the intro and a wider value on the chorus.
3. Set automation to Read and play the full arrangement.
4. Smooth the transition points with the host's curve tools.

**Gotcha:** Parameter automation is only as fine as the host's buffer, so smooth steps if the value jumps audibly.

### Recipe 6: Print stems for a surround deliverable

Export each output channel as a separate file for delivery.

1. Set the DAW track to the target multichannel output and confirm Halo Upmix is active.
2. Solo the surround bus and export using the host's channel-based render option.
3. Name files by channel, for example L, R, C, LFE, Ls, Rs.
4. Re-import the stems and confirm they sum back to the surround mix.
​
**Gotcha:** Stem exports that fold to stereo will hide channel errors, so always verify in a true multichannel monitor path.

## FAQ

### Does Halo Upmix change the original front L/R channels?

It can, depending on the Upmix and blend controls. Lowering the Upmix amount keeps the front pair closer to the source stereo signal while the surrounds are generated.

### Can Halo Upmix run as a VST3 on Windows?

Yes, the Windows build installs VST3 and AAX versions. AU is macOS only, so choose VST3 or AAX in your Windows host.

### How much latency does Halo Upmix add to a session?

The plug-in reports latency to the host, and most DAWs compensate automatically. If you hear a phasey blend, check that delay compensation is on for the track.

### Can I save my own upmix settings as presets?

Yes, the plug-in window includes preset management. Save named presets for recurring formats and call them back per project.

## Notes

Halo Upmix and Nugen Audio are trademarks of their respective owner. Windows is a trademark of Microsoft Corporation. Plug-in behavior depends on the host DAW and its multichannel bus handling.

<!-- m:5fba9a4400 -->

