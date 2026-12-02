---
layout: post
title: Portable Guitar Preamp
description: My Discovery Project, a JFET guitar preamp with a three-band EQ for quiet headphone practice. Working prototype!
---

**Discovery Project** · Status: **working prototype** (December 2026), next step is the enclosure

<img src="{{ site.baseurl }}/assets/images/preamp-setup.jpg" alt="The finished preamp prototype on a lab bench, with an electric guitar plugged into it and headphones plugged into its output">

## Overview

For my ECE Discovery Project, I built a small, battery-powered guitar preamp so I can practice through headphones without playing through a loud amplifier. The build follows the [Portable Guitar Preamp](https://www.instructables.com/Portable-Guitar-Preamp){:target="_blank"} guide on Instructables, which is based on a [solid-state Fender Blackface preamp](http://www.redcircuits.com/Page120.htm){:target="_blank"} that uses JFET transistors in place of vacuum tubes. In place of the original Fender tone controls, it uses the passive tone stack from the [Tonemender](https://runoffgroove.com/tonemender.html){:target="_blank"} by runoffgroove, which gives me bass, mid, and treble controls.

<img src="{{ site.baseurl }}/assets/images/preamp-signal-flow.svg" alt="Signal flow diagram: guitar into a JFET gain stage, through the passive Tonemender tone stack with bass, mid, treble and mid shift, then volume with a bright switch, then a second JFET gain stage and output buffer to headphones or an amp. Powered by 18 volts from two 9 volt batteries.">

## The problem

I wanted to practice guitar at home without disturbing my family. A full amplifier is loud, and turning it all the way down usually makes the tone thin and lifeless. Commercial headphone amps exist, but I wanted to understand how a guitar signal is shaped, not just buy a box that does it for me. That made it a good engineering problem: design something small and portable that still sounds good at low volume.

## The design

- **Two JFET gain stages** do the work that vacuum tubes do in a Fender amp, with a **Fender-style input** network in front.
- **A passive tone stack** with **Bass, Mid, and Treble** knobs and a **Mid Shift** switch (a DPDT toggle) that changes the voicing between a Fender-style and a Marshall-style midrange.
- **A volume control with a Bright switch**, which uses a small 120 pF capacitor to let more treble through at lower volume settings.
- **An output buffer** so the preamp can drive headphones or an amp input without losing signal.
- **18 V power** from two 9 V batteries in series, switched by a latching push button. The circuit draws only a few milliamps, so the batteries last a long time.

## The process

**Research.** I started by studying the source designs and comparing their schematics, parts lists, and power requirements. Combining the two meant working out details the guides don't spell out. For example, the Tonemender's tone stack originally connects to an op-amp bias voltage, and in this JFET circuit those points connect to ground instead.

**Planning and parts.** I built a full parts list with suppliers and prices before ordering, then picked the right switch for each job: a 6-terminal DPDT toggle for Mid Shift (both halves have to switch together), a 3-terminal toggle for Bright, and a latching push button for power.

**Building.** I assembled the circuit on perfboard following a stripboard layout, wired up the pots, switches, and jacks with flying leads, and tested each part before connecting the next.

<img src="{{ site.baseurl }}/assets/images/preamp-board.jpg" alt="Close-up of the hand-wired perfboard circuit held in helping hands, with wires running to the potentiometers, toggle switches, jacks, push-button power switch and 9 volt batteries">

**Debugging.** Most of the real learning happened here. I used a multimeter's continuity mode to identify the tip, ring, and sleeve lugs on each jack before soldering, found a jack whose ring contact was touching ground and worked out when that matters, checked electrolytic capacitor polarity, and confirmed the latching behavior of the power button. My experience assembling harnesses at Roytec helped: it's much easier to catch a problem early than after everything is permanently connected.

<img src="{{ site.baseurl }}/assets/images/preamp-bench.jpg" alt="The workbench during testing, with the prototype board, multimeter, wire strippers and the stripboard layout open on a laptop">

## The outcome

**It works!** I plugged my guitar into the input and my headphones into the output, pressed the power button, and heard my guitar through the preamp. The circuit is now a working prototype, and I'm one enclosure away from a preamp I can use for quiet practice at home.

Next steps:

1. Move the circuit into a grounded metal enclosure to cut hum
2. Shorten the wiring and use shielded cable on the input and volume pot
3. Measure the frequency response of the tone stack and compare it with the published Tonemender curves
4. Label the controls and use it for real practice sessions, then note what I'd change in a second version

## What I learned

- **A good design starts with understanding the problem, not the parts list.** Building on proven designs let me focus on why each part of the circuit matters.
- **Read the circuit, not just the layout.** Small details, like which jack is the high-gain input or where the tone stack's reference point connects, change how the whole circuit behaves.
- **Test before you solder.** A multimeter and a few minutes of continuity checks saved me from mistakes that would have been hard to find later.
- **Analog circuits are about signal levels and impedance.** Gain staging, high-impedance inputs, and output buffering went from textbook ideas to things I could hear.

*Circuit references: the Portable Guitar Preamp guide on Instructables, the solid-state Fender Blackface preamp on redcircuits.com, and the Tonemender by runoffgroove. Photos and the signal flow diagram are my own.*
