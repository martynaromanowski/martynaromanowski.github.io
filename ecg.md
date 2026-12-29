---
layout: default
title: ECG Heart-Rate Monitor
---

[← Back to all projects](index.html)

## ECG Heart-Rate Monitor
### Introduction
A real-time heartbeat detector built on an STM32 microcontroller

![ECG Detection](ecg-detection.png)

This project reads the heart's electrical signal, finds each heartbeat as it happens, beeps, and shows the heart rate in beats per minute (BPM). I built it for an embedded systems lab at Tufts. It's a class project, not a medical device.

**Built with:** C, FreeRTOS, STM32L432 Nucleo, AD8232 ECG amplifier, 7-segment display, speaker

### How does it work?
**Basic flow:** Electrodes &rarr; AD8232 amplifier &rarr; STM32 &rarr; display and speaker

The STM32 samples the signal about 500 times per second. Each sample goes through these steps:

- **Remove electrical noise:** a notch filter cuts the 60 Hz hum from power lines.
- **Remove drift:** a high-pass filter flattens slow changes in the signal.
- **Find sharp peaks:** a triangle-shaped template makes the spike of each heartbeat stand out.
- **Smooth the result:** a low-pass filter removes leftover ripples.
- **Detect the beat:** a beat counts when the signal crosses a threshold that adapts to the last two seconds or so.
- **Calculate BPM:** the time since the last beat gives the heart rate.

FreeRTOS runs the detection, display, and speaker as separate tasks.

### My Contributions
- **Implemented the detection algorithm in C**, including the moving averages, peak filter, and adaptive threshold
- **Calculated the heart rate** from the time between beats
- **Debugged with recorded ECGs on a computer**, so I could replay the same signal and plot each step
- **Tuned the detector** to stop false beats caused by noise

### Biggest Challenge
- **Problem:** a burst of noise right after a heartbeat was counted as a second beat, giving a false reading of 215 BPM.
- **Fix:** I replayed the recording on a computer to find the cause, then made the detector wait 400 ms after each beat instead of 250 ms.
- **Result:** the false beat disappeared and the readings became realistic.
- **Tradeoff:** the longer wait limits the detector to about 150 BPM, so tracking exercise would need a smarter approach.
