---
title: "Your Addressable LED Strip Turns Yellow at the End and Flickers at Random. Those Are Two Different Problems."
date: 2026-12-07
published: false
tags: [lighting, diy, smarthome, hardware]
description: "WS2812B, SK6812 RGBW, WS2815, or COB — how to actually choose an addressable LED strip. And when the install goes wrong, the field rule that saves you from replacing the whole run: yellow tail means power, random flicker means data."
---

# Your Addressable LED Strip Turns Yellow at the End and Flickers at Random. Those Are Two Different Problems.

Last week I went back to a customer's place to check a job. The addressable strip around his living-room feature wall looked perfect near the power supply — clean white — but by the time it reached the far end of the sofa it had gone yellow, and the last stretch was outright orange. The installer took one look and said the strip was dead and the whole run needed replacing.

I didn't let him. I measured the voltage at the far end. The strip was fine. The electricity just never made it all the way down.

This is one of the most common calls I get about addressable (individually controllable, chase-effect) LED strips. Nine times out of ten, the strip itself is not the problem. The selection and the power plan were never lined up. Here is how I approach it.

## Is a yellow tail a dead strip?

Short answer: if the only symptom is that the far end goes yellow and dim, it is almost never damage. It's voltage drop.

The supply copper on an LED strip is not an ideal conductor — think of it as a thin water pipe. For a 5V addressable strip the copper resistance is roughly 0.5–1.0 Ω per metre. Current runs down that copper and every section eats a little voltage. The further it travels, the less the LEDs at the end actually receive.

Below a certain point, the blue and green chips cut out first. So what you see isn't simply "dimmer" — it's yellow, then orange. That's the signature of voltage drop, not a burned-out LED. One practical rule from the supply guides: on a 5V system, once the far-end voltage falls below 4.5V, it's time to inject power.

There's a pattern worth memorising: power-related symptoms are gradual and positional — they get worse the further you are from the supply. Once you recognise that, nobody can talk you into replacing a perfectly good run.

## If it flickers, how do I tell which problem it is?

The one line I give customers first: **yellow tail means power; random flicker means data.**

- Only the far end goes yellow and dim → power problem, voltage drop. Power injection fixes it.
- Random flicker or colour jumps across the whole run → data line or ground problem. It has no clear relationship to position; it's sudden and random.

Keep those two categories separate. Power issues are progressive and positional; data issues are sudden and random. Mix them up and you'll swap power supplies and strips all afternoon for nothing.

## WS2812B, SK6812 RGBW, WS2815, or COB — which one?

Don't pick the "fancier" one. Pick for where it goes and what you want to see. The four-way chart from a 2026 supplier guide is close to what I use in the field:

- **Under 5 m, budget-first, want dynamic effects → WS2812B.** 5V, individually addressable, the most mature ecosystem, safer low voltage for home use, lowest cost for short runs.
- **Want true white and a clean wall-wash → SK6812 RGBW.** It adds a separate white chip alongside RGB, so the white is clean rather than purple-tinted, and it looks noticeably cleaner for washing walls.
- **Over 5–8 m on a feature wall, or sealed inside woodwork where access is painful → WS2815.** It runs on 12V, so at the same brightness the current is only about 40% of a 5V solution and voltage drop drops with it. It also supports break-point continuation: one dead LED doesn't kill the rest of the run, which brings the service cost inside sealed joinery down to nearly zero.
- **Just want even white light with no colour play → COB.** The chips are bonded directly onto the flexible board, producing a continuous, grain-free line — but the whole strip is one colour, so per-pixel animation is out.

## Why does 2 oz copper cost more — and why is it worth it?

Most people ask how many LEDs per metre and never ask about copper thickness. That's the first step toward a voltage-drop problem.

Two strips both labelled WS2812B are not equivalent: double-sided FPC with 2 oz copper has close to half the voltage drop of a cheap single-sided 1 oz board. As noted above, copper resistance around 0.5–1.0 Ω per metre is the dividing line — 2 oz double-sided sits near the low end, 1 oz single-sided near the high end.

One extra question at the point of purchase beats tearing open joinery six months later.

## Do long runs need power injection — and how?

First, a persistent myth: will a bigger power supply fix voltage drop?

No. Headroom on the supply (commonly around 1.2× total rated power) buys you supply longevity, not voltage drop. Make the supply larger and the voltage on the line still falls exactly as much as before.

The right fix is injection — adding extra power entry points along the run. As a working cycle: inject every 2–3 m on 5V, every 8–10 m on 12V, every 15–20 m on 24V. Size for peak current at LEDs × 60 mA, then leave 20–30% headroom. Fuse each branch: 5A per branch at 5V, 3A per branch at 12V.

And the part people get wrong: **injection is parallel, not series.** You bring another supply feed into a point mid-run, same phase and same voltage, and each section feeds itself. Chain two strips end to end and they share one current path, voltage drop stacks, and the far end only gets darker. This approach also applies only to constant-voltage (CV) strips; on constant-current (CC) strips, parallel injection diverts current and breaks the CC loop — those need separately powered segments.

## Is COB always brighter than SMD?

No — that claim is widespread and wrong.

Brightness depends on the chip and driver solution, not the package format. The reason to choose COB is continuous light output, not higher brightness.

The real decision line is a single question: will your eye see the strip itself from within about 30 cm? Inside a cabinet, under a counter, along a feature wall — places where the strip is directly visible — go COB. In a ceiling cove two or three metres away, SMD's individual points have already blurred into an even wash, and paying for COB is money wasted.

## Three questions that eliminate most bad purchases

Ask these: **first, what's the encapsulation material — silicone is preferable; second, what chip batch — established chips age more slowly; third, what's the PCB copper thickness — 1 oz or above carries current better.**

One more detail people overlook: the direction the strip faces inside the channel matters more than the channel depth. Aiming up at the ceiling and bouncing light down gives the softest result but loses over 30% of brightness; aiming straight down is bright but exposes individual points; aiming at 45° across a wall is the most common wall-washing angle. Before the woodwork closes, test a full-size sample lit up — light-diffuser transmission can differ by 20% between brands, and no drawing substitutes for the actual strip on site.

When an installed strip misbehaves, don't reach for the replacement quote. Yellow tail means power. Random flicker means data. Those two sentences have saved a lot of unnecessary spending.

## FAQ

### How long can a 5V addressable strip run?
At 60 LEDs/m at full brightness, roughly 2–3 m; at 30 LEDs/m, roughly 3–4 m. Beyond that, plan injection or move to a 12V option.

### Will a bigger power supply fix a yellow end?
No. Supply headroom addresses lifespan, not voltage drop. Either shorten the segment or inject power.

### Can a 48V strip run indefinitely?
No. Raising voltage only reduces current at the same power, which reduces drop. A 48V long-run series is rated at 30 m per reel; beyond that, segment the feed.
