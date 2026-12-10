# MonteDroid
### well, specifically MonteDroid *Reborn*

The original MonteDroid project (~2010) was one big lie - a repository full of
unrelated sources (an Ideos kernel, JetQi, AOSP) with no real Monte-specific
work. It never released. How about we try and change that?

## What exists now
- boot chain reversed: `preboot -> stage2 -> boot1b -> boot2`
- UART "download mode" proven impossible with a boot2 bricked unit (the loader
  never reads the UART)
- Linux 2.6.29 builds for ARMv6 (ARM1136J-S) and boots in an emulator up to
  `execve("/init")`
- SHP WebKit source (the Avila browser family) obtained and audited
- assets extracted: sounds, boot logos, carved icons
- documentation in `montedroid-docs/`

## Current *plan*
- find a vulnerability that allows a Linux kernel handoff
- or decrypt the firmware (including `boot2.img`) and boot from that
- precedent: JetDroid on the Samsung Jet flashed a replacement bootloader
  (JetQi) that boots Android from SD. Our boot1b reversal suggests it checks a
  magic (`0xBABEFACE`) rather than a signature, so a custom boot2 may be
  possible on a sacrificial unit.

## Hardware
Samsung Monte GT-S5620: Broadcom BCM2153, ARM1136J-S (ARMv6) at 311 MHz (likely underclocked),
128 MB RAM, 240x400 display, SHP platform.
