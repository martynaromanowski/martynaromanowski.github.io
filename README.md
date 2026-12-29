# WIP!
# About Me
Hi, I'm Martyna! I am a junior studying electrical engineering with a minor in music engineering at Tufts University, originally from New York City. I enjoy building devices where hardware meets sound, including electronic instruments, robots, and embedded systems. I also relish music recording and production.

I am currently looking for a summer 2027 internship in audio engineering/hardware.

# My Projects
### Hadouken
One-sentence summary and a picture.

[Read more](hadouken.md)

### Modular synth

---

## Music & Sound Design

### "Blue Monday" cover

---

## Contact
<!-- ## Hadouken
### Introduction
The Hadouken is a gesture-controlled, wearable instrument, inspired by Street Fighter, where a player gathers a ball of energy in their hands and releases it. Our group wanted something eye-catching and interactive that anyone could play with little training.

To **watch a demo**, click the link [here](https://mma.pages.tufts.edu/emid/). 

![Hadouken Concept Sketch](conceptsketch.png)
 
### How do you play it?
The gloves control the notes and volume. The feet add effects via the footboard. The current mode, octave, instrument, and root note can be viewed on the LCD screen on the footboard. 

**Hands**
- **To play a note**, bend any finger, excluding the thumb
- **To play a chord**, bend multiple fingers, excluding the thumbs
- **Velocity:** if you bend a finger more rapidly, that note will play louder.
- **To change the root key**, increment using the left thumb and decrement using the right thumb; the instrument starts off centered at middle C.
- **To change the volume**, move your hands further away from each other to increase. Move them closer to decrease.

**Feet**
- **To apply panning, pitch bend, or LFO**, glide your feet along that respective effect's slider
- **To sustain a note or chord**, press down on the sustain button.
- **To change the instrument**, increment or decrement using the red buttons.
- **To change the octave**, increment or decrement using the yellow buttons.
- **To change the mode**, increment or decrement using the blue buttons. 

### How does it work?
**Basic Flow:** Sensors -> Arduino Mega -> Max -> Reason -> Audio Output

**Sensors:**
Eight bend sensors track the fingers and a time-of-flight sensor on the left palm measures the distance between the hands. The footboard adds three slide pots and seven buttons.

**Arduino Mega:**
Reads every sensor and sends the values to the computer over USB, 50 times per second.

**Max:**
Turns the readings into MIDI. Each bend sensor has its own tuned threshold for triggering a note and faster bends play louder. It filters out noise and shifts the notes to match the selected key, octave, and mode. Max also sends the current settings back to Arduino which shows them on the LCD screen. 

**Reason:**
Plays the notes through one of the four instruments: a synth pad, fretless bass, vibraphone, or organ.

### My contributions
I led most of the **Max programming** and connected it to Reason.

- **Programmed the Max patches** for notes, velocity, volume, panning, sustain, pitch bend, LFO, instrument changes and the LCD screen
- **Connected Max to Reason** over MIDI and debugged the signal path between them
- **Chose and refined the four instruments**
- **Helped build and wire** the gloves

![Hadouken Full Max Patch](fullmaxpatch.png)

### Biggest Challenges
Two of the biggest challenges my group faced:

**Linking Reason and Max**
- **Problem:** every note also played a second, unintended channel. Reason was sending Max's processed data to whichever track was selected, as well as the right one.
- **First try:** turning off Max as an Easy Midi Input in Reason stopped the extra notes but it also broke our panning and volume controls.
- **Fix:** I split the messages across two MIDI ports. One carries notes, sustain, pitch bend, and LFO, and the other carries only panning and volume. Each instrument then got its own volume mapping, so only the hand sensor changes the one being played.

**Constructing the Gloves**
- **Problem:** the bend sensors are fragile; heat from soldering and hot glue, plus bending too far, made them fail or give inconsistent readings.
- **Fix:** we added flexible 3D-printed (TPU) backings to support the sensors and protect them from the glue's heat; we also replaced the soldered joints with clamp connectors.
- **Result:** the sensors had less strain and more consistent readings and a damaged one could easily be swapped out.

### Additional Pictures
<div style="display: flex; gap: 4%; align-items: flex-start;">
  <img src="instrument.png" alt="Hadouken Final Product" style="width: 48%;">
  <img src="wiring.png" alt="Circuitry" style="width: 48%;">
</div> -->



