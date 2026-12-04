---
title: "The ISP Swapped Your Modem. Now Every Smart Light Is Grey. Here's How to Get Most of Them Back in 10 Minutes."
date: 2026-12-04
published: false
tags: [lighting, smarthome, homeautomation, diy]
description: "After a fiber upgrade or a WiFi 7 router swap, half the smart home goes grey. Nine times out of ten it's a settings change, not dead hardware — and the first fix costs nothing: rename the new network to match the old one exactly. A field guide to what comes back, the three that don't, the recovery order, and the WiFi 7 settings that quietly break IoT devices."
---

# The ISP Swapped Your Modem. Now Every Smart Light Is Grey. Here's How to Get Most of Them Back in 10 Minutes.

A regular customer called me last week and I could hear it in his voice before he said anything. His ISP had upgraded his line, a technician had come out and swapped the optical modem, and by the time the guy left, roughly forty devices in the app had gone grey at once. No lights, no curtains, no camera feed. His first sentence: "Did all my lamps burn out?"

I asked him to open the router's admin page. The new modem was broadcasting a default SSID full of random letters, with a random password to match. The old name was simply gone.

That was the whole story. Nothing burned out. Nothing was even broken. The devices were standing exactly where they had always stood, unable to find the one name they knew.

In ten years of doing this, more than nine out of ten "everything died after the swap" cases are this: not a hardware failure, a settings change. And this class of failure costs exactly zero to fix.

## Why does renaming the WiFi bring devices back?

A smart device doesn't remember "my home network." It remembers one specific string plus one specific password. Change a single character and, as far as the device is concerned, that's a different network in a different building. It won't go looking. It will retry, give up, and sit there grey.

So the first move, before you touch a single bulb: log into the new router and set the WiFi name and password to exactly what they were before.

There's a documented case worth knowing. A team writing up their own migration had 40 devices drop off after a router swap. The first thing they did was copy the old SSID and password into the new router and hit save. The devices started coming back on their own. From the moment they saved to the dashboard being mostly green took under 10 minutes. Of the 40, 37 came back.

Copy carefully. The two classic mistakes are lowercase l versus the digit 1, and capital O versus zero. Type it once, then check it against the label on the old router. That check takes a minute; re-pairing forty devices takes an evening.

Then there's a detail that confuses people: the moment the gateway came back online, 18 Zigbee sensors under it turned green at once, and nobody had touched them.

They were never on WiFi. Sensors talk to the gateway, and the gateway is the only thing that talks to WiFi and the cloud. Bring the gateway up and the whole chain behind it comes up with it. That's why the gateway always sits at the top of the recovery order: fix one device, recover a dozen.

## The three that don't come back

37 out of 40 is a good outcome, but those last three die in three specific ways, and I see all three every month.

**Death one: it was paired to somebody's phone hotspot.** The entryway bulb had been commissioned by the renovation electrician using his own phone hotspot. Phone hotspots default to 5GHz, and no amount of matching the name makes your 2.4GHz home network into that hotspot. It cannot reconnect. You reset it: flick the wall switch five times, the lamp starts breathing, it enters pairing mode, and about three minutes later it's back.

**Death two: two bars of signal.** The garage camera did reconnect. You can log into it. But the video stream won't push — it just spins. This is the point where people re-pair it four times and get nowhere, because it was never a pairing problem. It's a placement problem. For a device on the edge of coverage, renaming fixes the login and does nothing for the picture. The only real cure is a node between it and the main router.

**Death three: grey icon, but the device is online — it's an account lock.** The curtain motor had connected to WiFi fine and still showed grey. Digging in, the installer had commissioned it on his own account. The device belongs to his account. Until he removes it, nobody in the household can add it, no matter what you do to the router. You have to get him to delete it in the app, then bind it yourself. Whoever's phone does the commissioning owns the device. Worth telling every homeowner before the installer leaves.

## The order matters more than the effort

With a house full of devices, the fastest way to waste a night is to work at random. The order the community has converged on looks like this.

First, lock the router parameters: name, password, encryption mode, and how 2.4 and 5GHz are split. Write it down. Skip this and everything after it is guesswork.

Then gateways and bridges — one gateway drags a whole Zigbee chain back with it. Then speakers, which often double as the voice entry point. Then cameras and doorbells, which are pointless offline. Then room by room: plugs, fixtures. And the last step that almost everyone skips: open every automation and check it. Automations that point at re-paired devices can silently lose their target. The scene still exists, the action just never fires. You won't notice unless you open it.

One more thing: "remove and re-add" registers the device as brand new. Reuse the original device name and room, or every automation and voice command has to be taught again from scratch.

## WiFi 7 made it worse, and the fix is still free

A newer pattern: people upgrade to WiFi 7 during a sale, the speed barely changes, and the smart devices go on strike. A 115-comment help thread on a Chinese deal forum and an 83-comment hands-on post on Bilibili describe the same thing.

This is a "settings dropout," and the device is innocent. Try these in order, all free:

Update firmware — main router and every node. Search the release notes for "IoT connection stability"; vendors usually say so plainly when they've fixed it. Turn off band steering and split 2.4GHz onto its own SSID, because plenty of older modules only speak 2.4 and pick the wrong band when the names are merged. Set encryption to WPA2+AES; WPA3 simply doesn't negotiate with some older modules. Pin the 2.4GHz channel width to 20MHz. Leave WiFi 7 mode off and disable TWT. Put Mesh nodes into AP mode so two boxes stop fighting over who's in charge. And stagger channels across 1, 6, and 11.

But diagnose before you spend. There are three kinds of dropout. The power-cut kind is fake offline — someone flipped the wall switch, the lamp has no power, nothing you change will help. The settings kind starts right after a router swap, a mesh build, or a firmware update, and the timeline always matches. The overloaded kind gets worse as you add devices, and the router is hot to the touch. Only the third one actually needs money thrown at it.

## What counts as fixed?

Borrow the standard from the person who wrote the troubleshooting thread: put a 4K stream on the TV or saturate the link with a NAS for 15 minutes, then look at the app. Zero devices offline, a switch responds within a second, and the most remote device is still online. All three, or it isn't fixed. Green icons alone prove nothing; some devices hang on by a thread and drop the moment there's load.

## Three habits before the next swap

Write down the old network name and password before anyone arrives. When the installer comes to swap the modem, ask them plainly to keep the existing WiFi name and password — most will happily do it, and it saves you an evening. And if you run more than thirty or forty devices, buy a router with a dedicated IoT network next time; it gives the smart devices their own lane, and the main network can be tinkered with freely.

Smart home gear is invisible until it isn't. Most of the time it isn't broken. Somebody just changed its name.
