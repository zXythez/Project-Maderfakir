# Project-Maderfakir

**Cross-platform static recompilation and native-porting research for ARM64 Android.**

Project Maderfakir investigates techniques for adapting existing console and PC software to run on ARM64 Android devices. Research areas include static recompilation, binary translation, ABI bridging, runtime compatibility, graphics translation, and reproducible execution tests.

> Research project only. Maderfakir is not currently a working game porting engine, emulator, or universal compatibility layer.

## Research tracks

| Track | Source architecture | Key research questions |
| --- | --- | --- |
| PlayStation 2 | MIPS / VU | CPU and coprocessor semantics, runtime and graphics |
| PlayStation 3 | PowerPC / Cell SPUs | Heterogeneous execution, memory ordering, system services |
| PlayStation 4 | x86-64 | ABI, OS services, graphics and instruction semantics |
| Original Xbox | x86 | 32-bit semantics, platform runtime and graphics |
| Xbox 360 | PowerPC | CPU semantics, system services and graphics |
| PC | x86 / x86-64 (and other applicable targets) | ABI, OS API compatibility and graphics |
| Nintendo Switch | ARM64 | Primarily platform compatibility and graphics, rather than necessarily ISA translation |

These tracks require different technical approaches; sharing research infrastructure does not imply one translator can handle every platform.

## Current milestone: A1

A1 is an early x86-64 arithmetic fixture used to investigate generated ARM64 execution on Android, including addition behavior and execution-state checks. The final test count, toolchain, hashes, and reproducibility evidence must be confirmed from the archived experiment before publication as verified results.

**Next: A2** — extend semantic tests and independently validate the x86-64-to-ARM64 translation path.

## Research principles

- Publish reproducible fixtures, exact commands, results, and limitations.
- Record failures as carefully as successes.
- Separate verified execution from hypothetical compatibility.
- Attribute upstream work and check licenses before incorporating third-party code.
- Do not commit copyrighted game binaries, firmware, keys, or other unauthorized assets.

## Status

**Exploratory R&D.** No console or PC game compatibility is claimed.
