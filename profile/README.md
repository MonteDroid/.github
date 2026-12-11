# MonteDroid
### well, specifically MonteDroid *Reborn*

The original MonteDroid project (~2010) was one big lie - a repository full of
unrelated sources (an Ideos kernel, JetQi, AOSP) with no real Monte-specific
work. It never released. How about we try and change that?

> For now this README is the only file published. WIP!

## What exists now
- boot chain fully decoded: `preboot -> stage2 -> boot1b -> boot2`
  - `boot1b` only checks the `0xBABEFACE` header magic and the size field
    before jumping to `boot2` - it does not enforce a signature
  - `boot2` is the stage that carries the real download mode (USB/UART), the
    NAND/TFS4 driver and the RSA/SHA1 secure-boot code, and it verifies the
    OS/AP image before jumping to it
- `boot2` recovered in plaintext (from the official boot-repair package) and
  reversed: the AP image is loaded to `0x80F00000` (`0xBABEFACE` at `+0x20`,
  size at `+0x24`) and executed there
- UART is reachable through the micro-USB port: the MAX8986 MUIC supports the
  standard Samsung UART accessory (523 kOhm / 619 kOhm on the ID pin), so a
  cheap UART jig can give a serial console without opening the phone
- Linux 2.6.35.7 (BCM21553/Totoro BSP) builds for ARMv6 (ARM1136J-S) with a
  Monte board and runs in an emulator through init to idle; the emulator also
  models the Monte NAND controller
- SHP WebKit source (the Star/Avila/Tocco Lite browser family), simmiliar enough to monte

## Current *plan*
- patch the `boot2` AP-image verification on a sacrificial unit and boot our
  own payload from the AP partition (the verifier and the jump target are
  identified; `boot2` is plaintext and can be reflashed)
- ship a minimal Linux kernel + initramfs as that payload, which dumps the
  whole NAND to the external microSD card (the kernel already has the NAND and
  MMC drivers for this, and the dump initramfs is built)
- in parallel: use the micro-USB UART jig to reach `boot2`'s
  `[B] Bootrom UART download` / `[R] Bootloader UART download` menu, which needs
  no flashing at all
- precedent: JetDroid on the Samsung Jet flashed a replacement bootloader
  (JetQi) that boots Android from SD

## Hardware
Samsung Monte GT-S5620: Broadcom BCM2153, ARM1136J-S (ARMv6) at 311 MHz (likely
underclocked), 128 MB RAM, 240x400 display, SHP platform (internally
"Brooklyn"), 1 Gbit NAND.
