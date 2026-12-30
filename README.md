<p align="center">
  <a href="https://wozix.org/"><img src="https://raw.githubusercontent.com/arreyder/wozix/f8e011a7601cbd2e1e1787d489ead57bbbbbb895/assets/wozix-rocky.png" width="360" alt="The Wozix winged WZ and Rocky the raccoon"></a>
</p>

# libwoz

**A portable coprocessor library for the Apple II.**

Our first goal is simple to describe: run the same shaded, spinning torus on an Enhanced Apple //e under **ProDOS 8**, **Wozix**, and **a standalone monitor**, using the same A2Pico2 firmware and the same application source. The picture should appear on the Apple’s original composite display, not just on a card’s HDMI output.

**Design preview.** This repository introduces the project. There’s no SDK to install yet, and the API and hardware support are not finalized.

## Why a library?

An Apple II program that draws a mesh shouldn't need to know which slot holds the coprocessor, how its FIFO works, or how to recover from an interrupted frame. And a ProDOS game shouldn't need a Unix-like operating system to use the hardware.

libwoz grew out of [Wozix](https://github.com/arreyder/wozix). We're starting with the 1 MHz 65C02 and the A2Pico2, keeping an eye on the costs that matter on this machine: bytes linked, stack space, and cycles per frame.

## What we plan to build

- **A small core** for device identification, capability checks, bounded waits, cancellation and error recovery.
- **Graphics** through WozGL, with native Apple II video modes and compact updates that send only the changes needed by the next display page.
- **Compute** starting with streaming checksums and hashing, so a utility can use the card without linking a graphics library.
- **Platform adapters** for device ownership, memory mapping and display restoration. The application asks for a capability; the adapter handles the machine-specific details.

## First milestones

1. Compare a portable client with direct hardware calls. Measure code size and frame time, and verify the pixels match.
2. Build the torus from one source tree for standalone and Wozix targets, then bring it to ProDOS 8.
3. Publish a small C example, assembly calling conventions, and a compatibility table distinguishing simulator results from physical hardware tests.

[Roadmap](ROADMAP.md) · [MIT license](LICENSE) · [Wozix project](https://wozix.org/) · [Wozix on GitHub](https://github.com/arreyder/wozix)
