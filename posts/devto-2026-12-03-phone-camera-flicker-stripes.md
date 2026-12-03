---
title: "Your Phone Shows Black Bands on a Lamp. That Doesn't Mean the Lamp Is Harming Your Eyes."
date: 2026-12-03
published: false
tags: [flicker, lighting, photography, health]
description: "Point your phone at a lamp and see rolling dark bands? That's usually the camera's rolling shutter, not a dangerous flicker. A field guide to reading flicker by modulation depth and frequency instead of a phone photo."
---

# Your Phone Shows Black Bands on a Lamp. That Doesn't Mean the Lamp Is Harming Your Eyes.

A friend who runs a small renovation crew sent me a video last week. He'd just installed a row of recessed ceiling lights, pointed his phone at one, and the screen filled with dark bands rolling downward. "These are flickering," he said. "Should I rip the whole batch out? They'll hurt people's eyes."

I asked him to hand me the phone. Same lamp, different camera settings. The bands faded by more than half.

He didn't change the light. He changed the camera.

We build LED drivers, so we see this constantly. Someone photographs a lamp, gets a stripey image, and assumes the fixture is dangerous. Nine times out of ten, what they captured is a camera problem.

## The bands are the camera reading the scene one row at a time

Almost every phone camera uses a **rolling shutter**. It doesn't expose the whole frame at once. It reads the sensor line by line, like a flatbed scanner: top rows collect light first, bottom rows a moment later.

That tiny delay is the whole story. If the lamp's brightness rises and falls in a cycle, the top of the frame catches it bright, and a row further down catches it a fraction of a second later, while it's dim. Stitch the rows together and you get alternating bands.

The surprising part: **point the phone at a blank white wall with no lamp in frame, and the wall can still show bands.** What you're photographing isn't the fixture. It's the light the fixture throws onto the wall — and that light is already arriving in waves.

Where do the waves come from? Mains power in China runs at 50Hz. For *some* lamps, brightness follows the two half-cycles of the AC supply, changing roughly 100 times a second, with about 10 milliseconds between cycles. In 60Hz regions it's closer to 120 times, about 8.3 milliseconds apart.

Note the word *some*. Not every 50Hz lamp flickers 100 times a second; a well-built driver holds the output flat enough that you can wave a phone at it all day and barely get a band.

## Why 1/50 can beat 1/1000

This is counterintuitive. See stripes, and the instinct is to crank the shutter speed up and the resolution to max — "the sharper the photo, the more I'll see." It's the opposite.

Take a light source with a stable 100Hz cycle. At **1/100 of a second**, the exposure covers exactly one cycle. At **1/50 of a second**, it covers two. As long as each row's exposure spans one or more full cycles, the bright phase and the dim phase both get averaged in. Every row ends up with roughly the same average brightness, and the bands go faint.

Now shrink the exposure to **1/1000 of a second**. Each row catches only a sliver of the cycle, landing on a peak or in a trough. Bright versus dim is no longer averaged out — it's amplified.

So cranking the shutter often doesn't touch the actual problem — it just makes a sampling artifact look more dramatic. In typical indoor lighting here, if your phone offers a 25fps mode or a 50Hz anti-flicker option, try that first. It usually beats fighting the shutter speed.

## Stripes don't prove harm — and a clean image doesn't prove safety

Let's be precise: a band on the screen proves exactly one thing — **the camera saw it**. Whether the light is a hazard to your eyes is a separate question, decided by how *deep* the modulation is and how *fast* it cycles, not by the black bars in your photo.

The reverse is also true. **No stripes doesn't mean safe.** The shutter may happen to sync with the lamp and hide the problem entirely. Some fixtures look perfectly normal in a casual snapshot, then reveal themselves the moment you switch to slow-motion, high-speed video, or simply dim the light.

The same lamp can look different on different phones: iPhones ship with default anti-flicker processing that makes them less sensitive detectors than many Android handsets.

## The two rulers that actually matter

The industry judges flicker with a pair of numbers, not a photograph.

| What you look at | What it tells you | Why the phone can't do it |
|---|---|---|
| Percent flicker (modulation depth) | How far brightness swings between its high and low points | A photo samples a random slice of the cycle |
| Frequency | How many times per second the light cycles | Frame timing aliases against the light |
| IEEE 1789 low-risk limits | The reference thresholds that combine the two | Needs both values measured, not inferred |
| SVM < 0.4 and PstLM < 1.0 | A common industry shorthand for "no obvious flicker hazard" | Requires a photometer and a defined waveform |

IEEE 1789 publishes a "percent flicker" figure alongside low-risk limits — that's the table you compare against to know where a fixture really sits.

A widely used industry shorthand: **SVM below 0.4 and PstLM below 1.0 can be treated as no obvious flicker hazard.** Mark that clearly — it's an industry convention, not a mandatory national standard in China.

One honest note: "flicker-free" on a box is marketing. On AC power there's no absolutely zero flicker — only *low-risk* flicker. A brand willing to print the percent-flicker number is usually the more candid one.

## Three checks you can do at home, and what to ask before buying

Two trouble spots:

- **A dimmable desk lamp turned to its lowest setting.** Cheap dimming works by switching the driver on and off — duty cycle. The dimmer you go, the more often it switches, and the harder it flickers.
- **A lamp with an external adapter or charger.** Ripple from the adapter rides straight through to the light output. The lamp is fine; the power supply is dragging it down.

Three checks, no equipment needed:

1. **Dim the lamp all the way down and shoot again.** Everything looks fine at full brightness. The lowest setting is where the truth shows.
2. **Switch the camera to 25fps or 50Hz anti-flicker and compare.** If the bands fade, you were partly photographing your own shutter.
3. **Don't just shoot the bulb — point at a white wall.** Look for bands on the wall, because that's the light itself.

Two things get blamed unfairly: glare and contrast. If a lamp makes you squint or your eyes ache, it might be glare — a small intense surface, or harsh bright-to-dark contrast across the desk — not flicker at all.

Same logic for filming a kids' performance: shoot a few seconds, see how heavy the bands are, then try one different recording setting. A higher resolution rarely helps. And a self-lit display like an electronic bus sign has its own scan rhythm — you can't count its bands and call it a flicker meter.

When you're buying, don't just ask "does it flicker?" Ask three concrete questions:

- Can you provide the percent flicker, or the SVM and PstLM figures?
- Is the lowest dimming step stable, or does it flicker there?
- Is it a constant-current driver?

A seller who can answer those knows the box.

## The phone is a witness, not a judge

My friend didn't return the batch. He dimmed the lights and shot again. The bands thinned but didn't vanish. I told him the low end still has some modulation — fine for a hallway, but for the desk where his kid does homework, pick a fixture whose numbers are published.

A phone can help you *see* something. It can't tell you whether that something is harmful. The real verdict comes from two rulers you can't photograph: how deep the light swings, and how fast.
