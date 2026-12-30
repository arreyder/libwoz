# libwoz roadmap

[Project overview](README.md) · **Design preview**

The first test of portability is a shaded torus on the original Apple //e display. The second is a checksum utility that links no graphics code. Together they answer two questions: can an application move between systems, and can a small program afford the library?

## 1. Establish a baseline

Start with an Enhanced Apple //e and an A2Pico2. Capture a repeatable animation and a binary test file. Measure the direct client before adding abstractions: linked bytes, zero-page use, stack depth, cycles per frame and bytes crossing the slot bus.

Compare thin platform adapters with statically linked modules. Prefer the smallest design that keeps operating-system calls out of the portable code. Leave runtime selection optional until we can measure its cost.

## 2. Bring up a portable client

- Identify a configured device without writing to unknown cards. Report missing or unsupported capabilities explicitly.
- Keep register access in the board driver. Let the platform adapter manage ownership, timeouts, memory mapping and cleanup.
- Test cancellation, device contention, interrupted transfers and recovery. Never silently repeat an operation that may already have changed memory.
- Exercise a streaming CRC-32 or SHA-256 operation and verify that its program does not pull in the renderer.

## 3. Draw the same scene three ways

| Target | What the demo must demonstrate |
| --- | --- |
| Standalone | Draw to native 280 × 192 high-resolution pages and return cleanly to the monitor. |
| Wozix | Acquire and release the display while other processes continue to run. |
| ProDOS 8 | Run without Wozix services and restore the display and memory mapping on exit. |

Use the same application source, scene and A2Pico2 firmware. Startup code, platform adapters and linker layouts can differ. Compare pixels against a host reference, check that updates stay within their assigned memory, and report median and 95th-percentile frame times against the direct client on each target.

## 4. Publish a developer kit

Document a minimal C build, assembly calling conventions, register clobbers and scratch-space requirements. Evaluate LLVM-MOS and cc65 early. Publish a compatibility table that distinguishes host tests, simulation, emulation and physical hardware results.

Additional boards, double high-resolution graphics, compression and bulk memory operations are candidates for later work. Card-local HDMI output is not the same as updating the motherboard's composite display. Each backend must document which output it actually drives.
