This page is supposed to be a comprehensive up-to-date overview of the many different problems with new Haswell ThinkPad series (??40). I try to be as accurate as possible, but I can't promise that all details are correct. Feel free to add additional information or correct mistakes! Most problems probably affect more devices than indicated below, there's just not enough data.

### Linux BIOS corruption/brick
Devices known to be affected: T540p

There seems to be a BIOS bug which reliably bricks the device while booting Linux. It might be related to UEFI, SecureBoot and the Debian build of grub2, but the problem is still under investigation. BIOS versions 1.11 and 1.08 are known to be affected. There is no known fix except a motherboard replacement.

A user reports that he's successfully running OpenSuse 13.1 using GPT and presumably UEFI (BIOS 1.09﻿). The author of this page used Arch Linux with Gummiboot and Ubuntu with Grub2 on a T440p with BIOS 1.17 without experiencing any problems.

* https://plus.google.com/+MarcMERLIN/posts/4RDPCGYCDWq
* http://www.reddit.com//r/linux/comments/1tymc4/lenovo_thinkpad_t540p_bricked_booting_linux/

### Linux Optimus memory/disk corruption

Devices known to be affected: T440p, BIOS 1.17

Disabling/enabling the dedicated graphics using bbswitch/Bumblebee on a T440p with the latest BIOS revision crashes the system and corrupts data on the disk and in memory. The problem has been confirmed by multiple users. There are partial workarounds for disabling the card, but the card can't be enabled again without rebooting. The problem might be related to power issues according to Lekensteyn (author of bbswitch), but it can't be reproduced using Windows (tested with Windows 7 and 8.1, suggesting that the Nvidia driver uses a slightly different mechanism to disable the card).

* https://github.com/Bumblebee-Project/bbswitch/issues/78
* https://bbs.archlinux.org/viewtopic.php?id=172526 (scroll down)

### Linux low audio quality 

Devices known to be affected: all

The new audio setup works perfectly fine on Windows using the proprietary Dolby Advanced Audio v2 technology, but the sound quality is unusably low on Linux. The speaker placement seems to be fine-tuned for use with this proprietary driver and does not work correctly without. In previous models, the Dolby driver only enhanced the audio quality, it was still quite good without. Now it seems to be a requirement.

<!-- TODO: upload samples -->

There isn't going to be an easy fix for this, unless Dolby publishes a Linux driver or more information on what exactly their software is doing (which is unlikely).

There are suggestions to use the PulseAudio equalizer or the "Crystalizer" and "Extra Stereo" plugins of Audacious on Linux, which make the audio output indeed a bit more bearable, but it's still no comparision with Windows. It might be possible to run Windows in a VM and route all audio through it, but it would increase audio latency (and is not a very nice workaround).

### Fan noise/vibrations

Devices known to be affected: T440p

There are many reports of rattling noises with the T440p. Not all devices are affected, but replacing the fan did not always fix the problem. The fan noise on the lowest level is still annoyingly loud on "good" devices. On my device, there was an annoying, high-pitched tone in addition to the normal air stream sound. The fan kicks in very often on quad-core devices, even on very low loads.

The RPM setting for the lowest level is rather high (??? RPM according to multiple users), and might be lowered in a future BIOS update, which might alleviate part of the problem (at least for low CPU loads).

The T540p is not affected by either problem and produces much less noise (it has a larger fan and heatsink assembly).

### Backlight bleeding

Devices known to be affected: at least T440p and T540p, probably all models with IPS screen

The problem is probably caused by manufacturing tolerances which result in pressure to the screen edges. The backlight bleeding is only visible on dark backgrounds and is more prominent with a bright backlight setting, which is why the problem seems to disappear after a OS is loaded. In my experience, it is still clearly visible after booting on a very dark screen, but is only a minor annoyance.

### Power supply pr/ docking station disconnect bug

Devices known to be affected: T540p, T440p, W540p, probably all other Haswell models with quad-core CPU

There are many reports of disc

### Random bluescreens on Windows

Devices known to be affected

## Minor problems / annoyances

These aren't really problems/bugs as these are deliberate design decisions by Lenovo, but I think they are still worth mentioning.

### Low Nvidia graphics performance

Devices known to be affected: T440p, T540p, probably any other device with a GT730M

### ClickPad/TrackPoint usability

Devices known to be affected: all

I actually like the new touchpad, but many, many people are complaining about it (loud noise when pressing it down, huge manufacturing tolerances, integrated trackpoint buttons hard to reach, ...) so I'm going to mention it here.

One particular problem which I experienced as well is the inability of the Windows driver to recognize a single middle mouse button click (only scrolling works). None of the suggested fixes seems to work, but this might be fixed with a driver update in the future.

There is only preliminary support for the trackpoint buttons on Linux, but this is going to get better.

### UltraBay

Many 

### 3k screen scaling / slow scrolling

Devices known to be affected: T540p

There is no FHD IPS screen for the T540p, so many people are going to buy it with a 3k screen. There is an ongoing discussion whether or not the screen can be set to FHD resolution without a loss of quality.
