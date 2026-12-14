# Sigil: A Software-Defined Optical Modem for the Adversarial Visual Channel

> RF-Silent Screen-to-Camera Links on Everyday Video Hardware

**Angelo Lorenzo, Michael Lorenzo** — Renzo Sound

[![Read the Whitepaper](https://img.shields.io/badge/Whitepaper-PDF-1B4F72?style=for-the-badge)](whitepaper.pdf)

![Field provisioning a warehouse robot via a Sigil optical link](images/1.jpg)

---

## Abstract

It's easy to recognize the appeal of an "animated QR code." Point your camera at a flashing screen, and you get data without a wireless connection. Despite the appeal, screen-to-camera links haven't become practical infrastructure.

Today, we can broadly categorize screen-to-camera links in two ways: slow animated QR codes that work in the wild, and fast academic prototypes that break down outside a lab. To close this gap we will define the screen-to-camera link as an adversarial visual channel.

In this paper we present Sigil. It overcomes this channel by kitbashing signal-processing primitives into a 2D spatio-temporal Software-Defined Modem (SDM) that takes advantage of the camera's luminance (Y) channel.

By taming a worst-case "Best Buy TV + iPhone + lossy codec" link, Sigil unlocks a wide range of practical, RF-silent uses with commercial-off-the-shelf (COTS) video hardware.

**[Read the full whitepaper (`whitepaper.pdf`)](whitepaper.pdf)**

---

## Live Decode Telemetry Demos

Click any screenshot below to watch the corresponding live decode demo on YouTube.

### Reference Stream (`1.mp4`)
Baseline 1080p, 15-baud standard profile (20.14 kB/s delivered, 99.9% of link-budget ceiling, bit-exact SHA-256).

[![Reference Stream Demo](images/demo_1.jpg)](https://youtu.be/2GFWSQnRgfo)

### Outdoor Handheld Capture (`real_world_1.mov`)
Handheld iPhone capture outdoors with sky reflection, shadow gradients, motion, transient occlusion, and late acquisition (18.09 kB/s post-lock, bit-exact SHA-256).

[![Outdoor Handheld Capture Demo](images/demo_rw1.jpg)](https://youtu.be/1PEWPHLGyeM)

### Wide-Angle Curved-Screen Capture (`real_world_2.mov`)
Wide-angle iPhone capture of a physically curved monitor combining radial lens distortion with 3D screen bowing (18.51 kB/s delivered, 91.8% efficiency, bit-exact SHA-256).

[![Wide-Angle Curved-Screen Capture Demo](images/demo_rw2.jpg)](https://youtu.be/mVMSfgMIDjU)
