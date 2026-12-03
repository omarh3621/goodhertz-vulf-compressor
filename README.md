<h1 align="center">Goodhertz Vulf Compressor - Lo-Fi Compression and Saturation Plugin on Windows 10/11</h1>

<p align="center"><i>Goodhertz Vulf Compressor is an audio plugin that combines compression, saturation, and tape-style modulation into one interface for mixing and mastering. It is aimed at producers of lo-fi hip hop, indie rock, and sample-based music who want their tracks to sound warm, worn, and slightly unstable.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ff8c00?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Goodhertz Vulf Compressor on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://omarh3621.github.io/goodhertz-vulf-compressor/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Goodhertz Vulf Compressor

Goodhertz Vulf Compressor is a VST3 and AAX audio effect plugin from Goodhertz, built around the compression character of the classic Boss CS-2 pedal and expanded with input drive, tape wobble, and a wet/dry mix. Unlike clean bus compressors that aim for transparency, it deliberately colors the signal, adding grit, movement, and a soft upper-mid push that sits a loop or vocal in a mix without surgical tweaking. The wow and flutter controls are what separate it from ordinary saturation plugins, letting you dial in the gentle pitch drift of a worn cassette.

The plugin was made for people working inside a DAW on Windows, whether that is FL Studio, Ableton Live, Reaper, Cubase, or Studio One. It loads on individual tracks, on a drum bus, or across the whole mix, and it slots in beside your existing EQ and reverb chains rather than replacing them. Most users reach for it when a clean digital recording feels too stiff and they want the soft compression and pitch instability of old hardware without buying a tape machine.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i3 or AMD equivalent | Intel Core i5 or AMD Ryzen 5 |
| RAM | 4 GB | 8 GB or more |
| GPU | Not required | Not required |
| Storage | 200 MB for plugin files | 500 MB free on the system drive |
| Host | VST3 or AAX compatible DAW | 64-bit DAW with VST3 support |

## What It Does

* Compresses incoming audio with a fixed, pedal-inspired curve that thickens drums, loops, and vocals.
* Saturates the signal through input drive, adding harmonic grit and soft clipping as the gain goes up.
* Modulates pitch with wow and flutter controls that mimic the drift of a worn tape transport.
* Blends the processed signal against the dry input using a single mix knob for parallel processing.
* Shapes tone with tilt and output controls so the effect sits correctly in a busy arrangement.
* Runs as a VST3 or AAX plugin inside a DAW on Windows 10 and 11 without a separate host application.

## Why It's Useful

When you record into a computer, everything arrives clean and perfectly timed, and that can make a track feel lifeless. Putting Vulf Compressor on a drum loop or a sampled break adds the small pitch wobble and grit that make it sound like it came off a cassette or an old sampler, which is exactly the texture a lot of lo-fi and indie records are chasing.

Mixing with several separate plugins for compression, saturation, and modulation gets tedious, and each one adds its own latency and CPU cost. Vulf Compressor folds those three jobs into one window, so you can shape a bus in a few knob turns instead of stacking a chain and balancing it. The mix knob also means you can keep the effect subtle on a full mix without needing a parallel bus.

It is also forgiving. Because the compression curve is fixed and musical rather than fully parametric, you do not need to understand ratio, attack, and release to get a usable result. That makes it a practical first compressor for someone learning to mix, while still giving experienced producers enough control over drive and wobble to push a sound hard when they want to.

## Getting Started

1. Download the Windows installer from the Goodhertz site and run it, accepting the default VST3 and AAX install locations.
2. Open your DAW and rescan plugins, then load Vulf Compressor on a single audio track or bus.
3. Set the input drive knob first, raising it until the compression LED shows regular movement on the loudest parts.
4. Turn up the wow and flutter knobs slightly if you want tape drift, and leave them at zero for a cleaner sound.
5. Adjust the mix knob to blend the processed signal with the dry input, then set output level to match bypass.
6. Bypass and unbypass the plugin a few times to confirm the level and character change the way you expect.

## Common Tasks

**Add tape wobble to a sampled loop.** Load Vulf Compressor on the sample track, raise the wow knob to around a quarter turn, and nudge flutter up until the pitch drifts audibly. Keep the mix below halfway so the original timing still reads clearly.

**Glue a drum bus together.** Insert the plugin on the drum bus, push input drive until the kick and snare start to soften, and lower the mix to about 60 percent. The fixed compression curve evens out the hits without needing a separate bus compressor.

**Warm up a clean vocal.** Place the plugin on the vocal track, set drive low for gentle saturation, and keep wow and flutter at zero to avoid pitch artifacts. Use the output knob to match the level of the bypassed signal.

**Push a full mix into lo-fi territory.** Put Vulf Compressor on the master bus, raise drive and mix together gradually, and watch the output meter so peaks stay under zero. A small amount of wow adds movement without making the mix sound out of tune.

## FAQ

### Does Vulf Compressor work in FL Studio on Windows?

Yes. The VST3 build loads in FL Studio's plugin manager on Windows 10 and 11, and you can drop it on the mixer insert of any channel or bus.

### Can I use Vulf Compressor without an internet connection?

Yes. Once the plugin is installed and authorized, it runs offline inside your DAW, so you can keep working on a laptop away from a network.

### What is the difference between the wow and flutter knobs?

Wow is a slow pitch drift, like a tape reel with an uneven hub, while flutter is a faster, tighter wobble. Both can be used together or set to zero independently.

### Does the plugin add latency to my session?

It reports a small amount of processing latency to the host, which most DAWs compensate for automatically during playback and mixdown. If timing feels off, check that plugin delay compensation is enabled in your DAW settings.

## Notes

Goodhertz and Vulf Compressor are trademarks of Goodhertz, Inc. This page is an informational overview for Windows users and is not affiliated with or endorsed by Goodhertz. Plugin formats, pricing, and system behavior may change between releases, so check the vendor's official page for current details.