---
layout: default
title: Hadouken
---

[← Back to all projects](index.html)

## Modular Synthesizer
### Introduction
A real-time digital modular synth built on an STM32 microcontroller.

<video src="ModularSynthesizerVideo.mp4" controls playsinline style="display: block; margin: 0 auto; width: 260px; max-width: 100%; border-radius: 8px;"></video>

A modular synth makes sound by connecting small building blocks known as modules, each of which creates or changes the audio in its own way. Ours runs on an STM32 and lets players choose the modules, change their settings, and see the signal on a screen as they place.

**Built with:** C, Python, STM32 Nucleo, Raspberry Pi, Sensel Morph, OLED display

### How do you play it?
The modular synth is played via a Sensel Morph. The synth has three views: **Global** (the whole signal path), **Module** (one module's settings) and **Scope** (the live sound wave).

![Sensel Morph Diagram](senselmorph.png)

Referencing the diagram above:

| Button | View | What it does |
|:---|:---|:---|
| **Pads and keys** | All | Play notes (pads: C1 to D#2, keys: C3 to C4) |
| **Knobs** | All | Adjust the module settings |
| **a / b** | Global | Move left / right between modules |
| | Module | Move up / down through the settings |
| | Scope | Slow down / speed up the refresh rate |
| **c** | Global, Module | Cycle through module types |
| | Scope | Switch between micro and macro mode |
| **d** | Global, Module | Open the scope |
| | Scope | Go back to the previous view |
| **e / f** | All | Unmute / mute |
| **h** | Global | Open the selected module |
| | Module | Go back to the global view |
| | Scope | Split the module view |
| **Top slider** | Module | Choose what controls a setting |
| | Scope | Adjust the y-axis |
| **Bottom slider** | Module | Change a setting's value |
| | Scope | Adjust the x-axis |

**Global View** demonstrates signal flow. The arrows show the path of audio from left to right through different modules before reaching the final output. The bottom row's modules feed into the top row, controlling parameters. Reference the diagram below.

![Global View Diagram](globalviewdiagram.png)

### How does it work?
**Basic Flow:** Sensel Morph &rarr; Raspberry Pi &rarr; STM32 &rarr; speaker

- **Sensel Morph:** a touch controller that sends each press and knob turn as MIDI over USB
- **Raspberry Pi:** filters those messages with a Python script and passes them to the STM32 over UART
- **STM32 Nucleo:** generates and processes the audio in C, and draws the OLED display over I2C
- **Audio output:** DMA streams the samples to the DAC; while one half of the buffer plays, the processor fills the other half, so the sound doesn't cut out
  
![Modular Synth Hardware Diagram](modsynthhardwarediagram.png)
<p align="center"><em>Hardware Diagram</em></p>


### The Modules
Audio moves left to right along the top row of the grid. Modules in the bottom row control the ones above them.

| Module | What it does |
|:---|:---|
| **Oscillator** | Creates the raw sound |
| **Low-pass filter** | Removes high frequencies |
| **High-pass filter** | Removes low frequencies |
| **Envelope** | Shapes how a note starts, holds and fades |
| **LFO** | Slowly changes another module's settings |

### My Contributions
I led most of the **digital signal processing** in C on the STM32.

- **Programmed the audio modules:** oscillator, LFO, low-pass and high-pass filters, envelope and mixer
- **Built the signal routing** that decides which module feeds into which, so players can rearrange the synth while it's running
- **Set up real-time audio output** using DMA and a double buffer, so one half plays while the processor fills the other
- **Designed a shared structure for the modules** using function pointers, so new types can be added without rewriting the audio engine

![Modular Synth Software Diagram](modsynthsoftwarediagram.png)
<p align="center"><em>Software Diagram</em></p>

### Additional Images
![Modular Synth Picture](modsynth.png)

