---
layout: default
title: FPGA Drum Kit
---

[← Back to all projects](index.html)

## FPGA Drum Kit
### Introduction
A playable drum machine with recording and looping.

<p align="center">
  <video src="drumkit-demo.mp4" controls playsinline style="width: 80%; border-radius: 8px;"></video>
</p>

This drum kit plays five sounds: cymbal, hi-hat, tom, snare, and kick. You can play freely with the buttons or record a beat for up to about 10 seconds and loop it. I built it with three teammates for Introduction to Digital Electronics at Tufts.

**Built with:** SystemVerilog, UPduino 3.1 (Lattice iCE40 UP5K FPGA), Python, Audacity, op-amp amplifier, VGA display

### How do you play it?

| To do this | Do this |
|:---|:---|
| **Play a drum** | Press its labeled button |
| **Record a beat** | Press record, then play |
| **Loop your beat** | Press play, then press it again to stop |
| **Change the volume** | Turn the blue knob |

### How does it work?
**Basic flow:** Button &rarr; FPGA &rarr; amplifier &rarr; speaker

- **Sounds:** each drum sample is stored in the FPGA's memory as 8-bit audio.
- **Playback:** one press plays the whole sample, even if you let go early.
- **Audio output:** the FPGA uses pulse width modulation (PWM), switching a pin on and off very quickly to recreate the sound wave.
- **Looper:** a state machine switches between idle, record, and play. It saves which drum was hit and when, instead of the audio itself, which takes far less memory.
- **Display:** a VGA screen animates the hi-hat, tom, and cymbal when they're hit.

![Flow chart of the audio process, from WAV file to speaker](drumkit-audio-flow.png)
<p align="center">*Flow Chart of the Audio Process*</p>

### My Contributions
I was responsible for the **audio**, from sound files to speaker.

- **Prepared the drum samples** in Audacity and wrote Python scripts to convert them for the FPGA and check the results
- **Programmed the audio playback** in SystemVerilog, including sample timing, drum selection, and PWM output
- **Built the amplifier** with an op-amp, a capacitor, and a potentiometer for volume control
- **Added button debouncing** so each press triggers one clean hit

My teammates built the looper and the VGA display.

### Biggest Challenges

**Getting sound out of the FPGA**
- **Problem:** we got no sound using I2S or a class-D amplifier.
- **Fix:** I connected the FPGA directly to the speaker, which showed that the audio itself worked. It played too fast, so I tuned the playback speed by ear until the drums sounded right. It was also too quiet, so I built an amplifier.
- **Result:** all five drums played clearly, and the amplifier gave us a volume knob.

**Fitting the sounds in memory**
- **Problem:** at 44.1 kHz, a 0.11-second cymbal took up 38,808 bits, and there were four more sounds to fit.
- **Fix:** I lowered the samples to 8 kHz.
- **Result:** the cymbal became almost three times longer in about half the memory, and all five sounds fit in 82,560 bits.

### Additional Images
<p align="center">
  <img src="drumkit.jpg" alt="FPGA drum kit on a breadboard with labeled buttons and a speaker" style="width: 80%;">
</p>
