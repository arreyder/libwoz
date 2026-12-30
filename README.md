<p align="center">
  <a href="https://wozix.org/"><img src="https://raw.githubusercontent.com/arreyder/wozix/f8e011a7601cbd2e1e1787d489ead57bbbbbb895/assets/wozix-rocky.png" width="360" alt="The Wozix winged WZ and Rocky the raccoon"></a>
</p>

# libwoz

**A portable coprocessor library for the Apple II.**

Our first goal is simple to describe: run the same shaded, spinning torus on an Enhanced Apple //e under **ProDOS 8**, **Wozix**, and **a standalone monitor**, using the same A2Pico2 firmware and the same application source. The picture should appear on the Apple’s original composite display, not just on a card’s HDMI output.

**Status: existing Wozix code, portable SDK in development.** There’s no libwoz release to install yet.

## What already works

The [Wozix](https://github.com/arreyder/wozix) project already has code to identify the A2Pico2, load and run coprocessor modules, and update native Apple II high-resolution graphics. Wozix also uses the card to accelerate streaming SHA-256 and CRC-32.

On a physical 1 MHz Enhanced Apple //e, our standalone A2Pico2 demo averaged **32.14 frames per second** across 540 frames of wireframe and shaded graphics at 280 × 192. That run used A2BENCH, not multitasking Wozix, ProDOS or a released libwoz SDK.

We plan to extract the reusable client code into libwoz and have Wozix use the same library as ProDOS applications. The work ahead is to separate the card protocols from how each system manages memory, shares devices and restores the display, then measure what that portability costs on the 65C02.

## Why a library?

An Apple II program that draws a mesh shouldn't need to know which slot holds the coprocessor, how its FIFO works, or how to recover from an interrupted frame. And a ProDOS game shouldn't need a Unix-like operating system to use the hardware.

## What the SDK will expose

- **A small core** for device identification, capability checks, bounded waits, cancellation and error recovery.
- **Graphics** through WozGL, with native Apple II video modes and compact updates that send only the changes needed by the next display page.
- **Compute** starting with streaming checksums and hashing, so a utility can use the card without linking a graphics library.
- **Platform adapters** for device ownership, memory mapping and display restoration. The application asks for a capability; the adapter handles the machine-specific details.

## First milestones

1. Compare a portable client with direct hardware calls. Measure code size and frame time, and verify the pixels match.
2. Build the torus from one source tree for standalone and Wozix targets, then bring it to ProDOS 8.
3. Publish a small C example, assembly calling conventions, and a compatibility table distinguishing simulator results from physical hardware tests.

[Roadmap](ROADMAP.md) · [MIT license](LICENSE) · [Wozix project](https://wozix.org/) · [Wozix on GitHub](https://github.com/arreyder/wozix)
