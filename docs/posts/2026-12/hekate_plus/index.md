---
title: Improving hekate
date: 2026-12-14
---

# Improving hekate

Hekate... who doesn't know about it. It's the biggest bootloader for Switch 1 by far.

But it suffers from a lot of problems.
1. There is no way to manage files in the BL. Pretty important if you want to change stuff
2. Docked output isn't supported. This is a problem for "headless"/docked only builds
3. It's slow on Mariko. Hekate in general is really slow on mariko units due to lack of training. It's faster with hocate, but still not great

There are more as well, but this is what comes to mind.

Let's address these.
For #1, it's just a new menu. Added into hocate early on.

For #2, we can borrow the dpout driver from Linux4Switch/HWTest-RCM and embed it. Moderately difficult but doable

The final problem is the biggest hurdle.
You see, hekate does not run on the main CPU. It runs on the BPMP, an ancient CPU. (Think of it as a overclocked game boy advance). Training dram was implemented in hocate, which makes it a lot better, but not instant/level of HOS.

So what do we do? Initialize the main CPU of course!

What I did is initialized the CCPLEX via a custom ARM32 backend (changed to ARM64 later), with NEON. This alone gives an insane performance boost. Furthermore, we can enable CL-DVFS for power saving (huge thanks to Lightos for RE'ing NVIDIA drivers)

I also overclocked ram to 1866mhz as it's safe on all mariko (not on erista ofc)

With this, there's a lot of funny stuff. stay tuned :P

---

← [Back to posts](../../)
