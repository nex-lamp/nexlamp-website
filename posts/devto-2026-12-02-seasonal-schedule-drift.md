---
title: "The Lights Still Turn On at Summer Time: Why Smart Lighting Schedules Drift Every Season"
date: 2026-12-02
published: false
tags: [lighting, smarthome, homeautomation, diy]
description: "Why a smart lighting schedule written as a fixed clock time quietly breaks every autumn: the three layers of sun-driven triggers, why a lux sensor should never be the only condition, and the simple rule of the clock for people and the sun for lights."
---

# The Lights Still Turn On at Summer Time: Why Smart Lighting Schedules Drift Every Season

A customer sent me a photo last week. His entryway, shot from the door, mostly dark, one shoe visible. The message underneath: "the light got lazy."

It hadn't. He set that light to come on at 18:30 back in June, when the sun was still up at that hour and the lamp came on just as things dimmed. Last week he got home at a quarter past five, the sky already grey, and stood in a dark hallway waiting for a lamp still an hour and a bit from its appointment.

The lamp wasn't lazy. The schedule was.

## A fixed clock time is a photograph of one day

`18:30` is not a description of the evening. It's a snapshot of one specific evening, taken on the day you set it, replayed forever regardless of what the sky does.

Sunset moves, and not by a correction you can ignore. Summer sunset around 19:30 and winter sunset around 17:00 is a normal spread — illustrative, varies by region, but the direction is always the same. Hard-code a clock time and you've picked one day of the year and decided the rest should behave like it.

The failure is asymmetric, which is why people don't notice for months. Set the time in summer and autumn arrives as a slow, invisible drift. Nothing beeps, nothing errors; the automation reports success every evening at 18:30 because it did exactly what it was told. The only signal is human: someone walks into a dark room and feels annoyed. And the same schedule that feels late in December feels early in March, when the lamp snaps on in full daylight.

## Layer one: let the sun be the clock

The fix is to describe the evening the way a human would — "when it starts getting dark" — and let the system convert, because the conversion depends on where you are and what day it is.

| Approach | What you actually write | Behaviour across the year | Main failure mode |
|---|---|---|---|
| Fixed clock | `18:30` every day | Constant clock time, drifting light level. Late all winter, early all spring. | Ignores the season entirely |
| Sunset offset | `30 or 45 minutes before sunset` | Tracks the season, holds a consistent relationship to dusk | Follows the sun's clock, not yours; wrong on heavy overcast |
| Sun elevation | `sun below -4°` | Tracks the season *and* the light level at your position | Sensitive to wrong coordinates, timezone, or location |

Sun elevation is the interesting one, because it's expressed in the language of light rather than time:

- **Civil twilight: 0° to -6°.** Sun below the horizon, still enough scattered light to be outdoors. Most "it's getting dark" decisions live here.
- **Nautical twilight: -6° to -12°.** Horizon faintly visible at sea, streetlights on. Too dark for indoor triggers.
- **Astronomical twilight: -12° to -18°.** Essentially full dark. Useful for security lighting, not a hallway.

Home Assistant's own documentation uses `-4°` as its worked example for "the sun is setting, do the evening thing." That sits inside civil twilight and matches "it's dimming now" better than 0°, because 0° is sunset, and at sunset it's often still bright enough that turning on the entryway lamp looks silly.

The catch with sun-based triggers is that they are computed, not observed. Latitude, longitude, date, and timezone go in, and the math comes out. Get any of those wrong and the answer is wrong in a way that looks like a bug in the lamp. A home pointed at the wrong city — a common leftover from setup — computes a sunset that is minutes or hours off, and every downstream automation inherits the error silently. Check location and timezone before debugging the automation. It's boring and it's usually the answer.

## Layer two: lux is a witness, not a judge

So you reach for a light sensor: if the problem is "the room is too dark," measure the room. Except lux is a worse decision input than it looks, and the failure modes are physical rather than logical.

**Overcast and rain.** A dark storm afternoon reads like dusk, and the lamp turns on at two in the afternoon: technically correct, practically absurd.

**Dust.** Sensors sit near ceilings and collect it. The reading creeps down over months until someone finally wipes the lens.

**Placement lies.** A sensor taped to a window measures the weather outside, not the room you're in. "The room is dark" and "the sensor reads dark" are different claims.

**The strobe.** If the sensor sees the lamp it controls, you've built a loop: lamp off → reads dark → lamp on → reads bright → lamp off. You get a flicker.

The fix is not "don't use lux." It's to demote it. Sunset is the **primary trigger** — deterministic, identical for everyone in your city, indifferent to dust — and lux is only a **correction** that can veto or confirm. Then add a wide hysteresis band so the system can't chatter: on below one value, off only above a clearly higher value, with a gap normal fluctuation can't cross twice.

Values are local, so treat these as illustrations of shape, not settings to copy. A commonly deployed pattern is 150 lux to turn on and 600 lux to turn off — a case value from one installation, not a standard; the off threshold sits far above the on threshold, and the gap is the point. Some sensors expose on/off steps as small integers instead of lux; 15 on and 25 off is the same idea as control-module steps, not lux. If your device reports steps, tune in steps. Mixing the two units is how a lamp ends up turning on at noon.

And mount the sensor where it cannot see the fixture. Around a corner, facing a wall, above the doorframe on the opposite side. No amount of hysteresis fully saves you from a sensor staring at its own light.

## Layer three: two signals, one decision

The configuration that holds up is a negotiation, not a single rule. Sun elevation or sunset answers "is it evening yet." Lux answers "is it dark in here." Neither acts alone: the sun sets the window of possibility, lux decides inside it, and outside that window lux is ignored entirely — which kills the two-in-the-afternoon problem outright.

Then make the transition human. A lamp going from zero to full in one frame reads as an alarm, especially at dusk when your eyes are still adapted to daylight. A **2–3 second transition** is enough to feel like dimming rather than switching. Staging brightness helps more: something like 30% at dusk rising to 80% as evening closes in gives the room a slope instead of a step. Colour temperature can follow the same slope — 4000K as the sun goes down, drifting to 2700K as night settles — so the light doesn't feel clinical at nine in the evening.

## The clock for people, the sun for lights

Here's the rule I give people now.

**The clock is for lights that follow people. The sun is for lights that follow the sky.**

Lights that follow people: the bedtime dim-down, the weekday wake-up light, everything off at 23:30. These belong to the clock, because they're tied to *your* schedule, and your schedule doesn't care when the sun sets. Move the wake-up light to sunrise in December and you're waking people in the dark.

Lights that follow the sky: the entryway, the yard, the hallway, the porch. Nobody sets those by intention. They exist because the space stopped being usable, and it stops being usable when the light goes, not when a number on a phone says so. Sun elevation or a sunset offset, lux as a sanity check, wide hysteresis band.

The entryway light in that photo now runs on a sun-elevation trigger, with the lux sensor demoted to a veto and mounted where it can't see the fixture. It comes on when the hallway actually gets dim — early in December, late in June — and nobody has mentioned it since.

That's the whole trick. The lamp was never lazy. It was just keeping summer hours in December.
