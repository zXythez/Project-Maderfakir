# Project Maderfakir

**Console and PC recompilation and native-porting research for ARM64 Android.**

Project Maderfakir is Shattercore's research initiative exploring how software from across console generations and PC platforms can be adapted for ARM64 Android devices. It began with PS4 static recompilation research and has expanded into a broader, cross-console effort.

Research areas include static recompilation, binary translation, ABI bridging, runtime compatibility, graphics translation, and reproducible execution tests. The scope spans console platforms broadly; individual research tracks advance as tools, evidence, and development time allow.

## Debut project: FESDroid

**Persona 3 FES (PlayStation 2) → Android mobile**  
**Status: In progress — experimental development**

FESDroid is Project Maderfakir's debut game-porting project: an effort to bring the PS2 version of Persona 3 FES to ARM64 Android mobile devices.

Work is ongoing on startup, runtime compatibility, graphics initialization, and Android integration. FESDroid remains under development; a completed or fully playable port is not yet claimed.

## Research tracks

| Track | Source architecture | Key research questions |
| --- | --- | --- |
| PlayStation 2 | MIPS / VU | CPU and coprocessor semantics, runtime and graphics; FESDroid is the debut project |
| PlayStation 3 | PowerPC / Cell SPUs | Heterogeneous execution, memory ordering, system services |
| PlayStation 4 | x86-64 | ABI, OS services, graphics and instruction semantics |
| Original Xbox | x86 | 32-bit semantics, platform runtime and graphics |
| Xbox 360 | PowerPC | CPU semantics, system services and graphics |
| PC | x86 / x86-64 (and other applicable targets) | ABI, OS API compatibility and graphics |
| Nintendo Switch | ARM64 | Platform compatibility and graphics; deferred |

These tracks form a research roadmap, not a compatibility list. Different platforms require different technical approaches; shared research infrastructure does not imply one translator can handle every platform. Further consoles may be investigated as the project develops.

## Foundational milestone: A1

A1 is an early x86-64 arithmetic fixture used to investigate generated ARM64 execution on Android, including addition behavior and execution-state checks. The final test count, toolchain, hashes, and reproducibility evidence must be confirmed from the archived experiment before publication as verified results.

**Planned A2** — extend semantic tests and independently validate the x86-64-to-ARM64 translation path.

## Research principles

- Publish reproducible fixtures, exact commands, results, and limitations.
- Record failures as carefully as successes.
- Separate verified execution from hypothetical compatibility.
- Attribute upstream work and check licenses before incorporating third-party code.
- Do not commit copyrighted game binaries, firmware, keys, or other unauthorized assets.

## Status

**Active experimental R&D. FESDroid: in progress.**

Maderfakir is not currently a universal porting engine, emulator, or compatibility layer. Platform coverage describes research scope rather than working game support.
