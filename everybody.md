---
layout: default
title: Everybody Wants to Rule the World
---

[← Back to all projects](index.html)

## Everybody Wants to Rule the World
*Rebuilding a Tears for Fears song from sine waves*

<div class="player" data-title="Everybody Wants to Rule the World"><audio src="everybody.wav" controls></audio></div>

**Built with:** Max, Audacity

### Introduction
Two teammates and I recreated this song using additive synthesis, which builds a sound by adding sine waves together. We each took one part: I made the **synth chords**, and my teammates made the bass and guitar melody.

### How I made the chords
1. **Studied the original:** I used Audacity to see which frequencies were loudest and how the sound changed over time.
2. **Designed the sound:** I set the level and envelope of 14 sine waves. The higher ones fade sooner, so each note starts bright and turns warm.
3. **Built the chord:** I recorded D4, A4, and C5 separately, then combined them in Audacity.

![My settings on the 14-oscillator additive synth](chords-synth.png)

### How close did I get?
<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 20px; text-align: center;">
  <div><img src="spectrum-original.png" alt="Frequency spectrum of the original chords" style="width: 100%;"><br><em>Original</em></div>
  <div><img src="spectrum-mine.png" alt="Frequency spectrum of my recreated chords" style="width: 100%;"><br><em>My version</em></div>
</div>

- **What matched:** the main notes, the energy in the midrange, and how the high frequencies drop off (about 10-11 dB per octave).
- **What didn't:** my chords sound more like a smooth pad than punchy hits, and they're missing the bright attack.
- **What I'd change:** shorter envelopes, more high frequencies, and effects like reverb and filtering.

<script src="player.js"></script>
