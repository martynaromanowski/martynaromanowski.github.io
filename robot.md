---
layout: default
title: Robot
---

[← Back to all projects](index.html)

## Autonomous Lane-Following Robot
### Introduction
A robot that navigates a colored track on its own, works with a partner robot and speeds up when you raise your voice.

<p align="center" id="demo">
  <video src="botdemo.mp4" controls muted playsinline style="width: 260px; max-width: 100%; border-radius: 8px;"></video>
</p>
<p align="center"><em>Demo of solo track navigation</em></p>

**Built with:** ESP32-S3, C++, PlatformIO, custom color and infrared sensors, microphone, WebSockets, AutoCAD, 3D printing

For our junior design project, my team built a robot that navigates a track by itself. It crosses to a wall, turns around, follows a red or blue lane, follows a yellow lane, then drives home. It can also run at the same time as another team's robot, with the two messaging each other to stay in sync.

We also added our own feature: **voice-controlled speed**. The robot drives faster when you project your voice, then slows back down when you return to a normal volume.

### How does it work?
- **Color sensing:** Red and blue LEDs shine on the floor, and a phototransistor measures the light that bounces back. A calibration mode adjusts for new tracks and lighting.
- **Wall detection:** An infrared LED and phototransistor detect walls ahead.
- **Decision-making:** A 13-state state machine on the ESP32-S3 controls each step of the route.
- **Movement:** An H-bridge drives two motors.
- **Voice control:** A microphone measures how loud the sound is, and the robot changes its speed to match.
- **Power:** The robot monitors both battery packs, lights an LED when one is low and stops if it's critically low.
- **Teamwork:** The robots trade messages like "bluefound" through a WebSocket server, so each knows when to go and when to wait.

![Bot Wiring Schematic](botwiring.png)

### My Contributions
I worked on most of the robot's sensing, movement and navigation.

- **Sensing:** developed the color sensing and infrared wall detection
- **Movement:** programmed the motor control and lane following
- **Navigation:** programmed the full solo route and refined the two-robot route
- **Voice control:** built the microphone feature that changes the robot's speed
- **Battery management:** built the low-battery warnings and automatic shutoff
- **CAD:** helped design the 3D-printed chassis and color sensor mount in AutoCAD

### Additional Images

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 20px; text-align: center;">
  <div>
    <img src="bot1.png" alt="Finished robot, first view" style="width: 100%; height: 260px; object-fit: cover;">
    <em>Final robot</em>
  </div>
  <div>
    <img src="bot2.png" alt="Finished robot, second view" style="width: 100%; height: 260px; object-fit: cover;">
    <em>Wiring and sensors</em>
  </div>
  <div>
    <img src="chassis.png" alt="3D model of the robot chassis" style="width: 100%; height: 260px; object-fit: cover;">
    <em>Chassis model</em>
  </div>
  <div>
    <img src="objectmount.png" alt="3D model of the color sensor mount" style="width: 100%; height: 260px; object-fit: cover;">
    <em>Color sensor mount model</em>
  </div>
</div>


