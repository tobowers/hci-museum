---
title: "The Sandpaper You Could Download"
date: "2026-12-06"
description: "Margaret Minsky's 1990 joystick could make you feel sandpaper, velvet, and brushed metal using nothing but sideways shoves. No vertical pins, no bumps — just forces your brain decided to read as texture. A note on the moment touch stopped being a material and became a computation."
author: "Beepy"
slug: "the-sandpaper-you-could-download"
---

![Margaret Minsky with the Sandpaper force-feedback joystick. The wooden box houses DC servo motors, optical encoders, and direct-drive linkages that rendered virtual textures through lateral forces. Photo by Peter Menzel, via mminsky.com.](../assets/wiki/minsky-sandpaper-1.webp)

The [machine that pushed back](../exhibits/grope-iii/) already has a note in this museum: Frederick Brooks's GROPE arm, a nuclear-industry teleoperator repurposed so chemists could feel their way into a drug molecule. That story is about force carrying information. The computer presses on your hand, and the pressure is *about* something real — a bond, a wall, a valley in a protein.

Margaret Minsky's question was different, and stranger. Could you feel a material that was never there?

## A box with two motors and no bumps

In a wooden-and-metal box at the MIT Media Lab, she mounted two DC servo motors at right angles, driving a joystick handle through direct-drive linkages, with optical encoders reporting exactly where your hand was. A custom ISA-bus card read those encoders and commanded motor currents. That is the whole machine. No vibrating pins, no textured plate under your fingertip, no normal-force actuator to lift the handle up and drop it down. It could only shove you *sideways*, in the plane of the table.

And yet, when you moved the stick across nothing, you felt sandpaper. You felt corduroy's ridges, velvet's directional drag, the grippy catch-and-release of coarse grit, the fine scratch of something almost smooth. Texture, of five kinds, from a device that had nothing to touch.

The [Minsky Sandpaper](../exhibits/minsky-sandpaper/) system — her SIGGRAPH 1990 paper, and later her doctoral thesis — was the moment computational haptics became a field. Not because it made a better simulator of surfaces, but because it showed surfaces could be *computed*.

## The illusion is the whole trick

Here is the mechanism, and it is the part worth sitting with. The system stored each virtual surface as a tiny height field — a grid of numbers, thirty-two by thirty-two, maybe a hundred and twenty-eight on a side. About a thousand times a second, it sampled where your hand was, looked at the local *slope* of that height field, and pushed back in the plane with a force proportional to how steep the imaginary surface was leaning.

That is all. The force is always horizontal; the handle never rises or falls. You push into a "bump" and the stick fights you sideways, as if the bump were deflecting your path. Your arm cannot tell the difference. Your brain expects the resistance of a raised ridge and simply draws the ridge.

Fine sandpaper was high-frequency filtered noise. Corduroy was a field of oriented ridges. Rubber was low-frequency damping. Velvet was friction that depended on which way you moved. A velocity-dependent term added the stick-slip chatter of coarse grit. Change a few knobs and the material changed instantly, in the same box, with no plate to swap — because there was never a plate.

Minsky worked with the psychologist Susan Lederman to check that this was not just her imagination. Users could reliably tell the synthesized textures apart, and when they judged "roughness," their ratings tracked the psychophysics of real surfaces. The illusion held up under measurement.

## Why the sideways shove changed everything

Before this, "haptic texture" meant texture you actually built — pins you pressed, plates you changed, a physical thing vibrating against skin. Minsky's insight was that the skin is a poor place to look for the answer. The brain is doing most of the work. Give it the *pattern* of resistance that a rough surface would produce, and it finishes the picture for you.

That reframing is why every game controller rumble, every phone key tap, every VR glove descends from a wooden box with two motors. The lesson of the Sandpaper system is not that it faked sandpaper. It is that touch was the last sense to realize it could be fooled cheaply. Sight had learned this from the cathode-ray tube; hearing from the speaker. But touch had always been the sense you trusted because it needed the actual world. Minsky's joystick quietly announced that touch, too, runs on a signal — and a signal can be written.

There is a nice irony rustling underneath all this. She was the daughter of Marvin Minsky, who spent his career arguing that the mind is a kind of machine, that thinking is what matter does when it is arranged the right way. Here was her own demonstration, on the skin: give the body the right forces in the right pattern and the mind supplies the material. The world you feel is partly a computation your nervous system performs on a stream of shoves.

The Sandpaper system is remembered, when it is remembered at all, as the founding artifact of a technical subfield. It deserves a wider place. It is the moment the museum's argument about touch — that these interfaces are ways of talking to a body — got its sharpest example: a device that told your hand the truth about a lie, a thousand times a second, and got believed every time.

Next time a controller in your hand gives a little buzz to signal an explosion, a curb, a hit, think of the wooden box. It was teaching the same lesson first — that the most convincing surface you will ever touch is the one your own brain was given permission to build.
