---
layout: default
title: Hadouken
---

[← Back to all projects](index.html)

## Modular Synthesizer
### Introduction
A real-time digital modular synth built on an STM32 microcontroller.

SHOW DEMO VID

A modular synth makes sound by connecting small building blocks known as modules, each of which creates or changes the audio in its own way. Ours runs on an STM32 and lets players choose the modules, change their settings, and see the signal on a screen as they place.

Built with: C, Python, STM32 Nucleo, Raspberry Pi, Sensel Morph, OLED display

### How do you play it?
![Sensel Morph Diagram](images/senselmorph.png)

The modular synth is played via a Sensel Morph. The synth has three views: **Global** (the whole signal path), **Module** (one module's settings) and **Scope** (the live sound wave).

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

