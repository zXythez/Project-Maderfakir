# Project Maderfakir

**Console and PC recompilation and native-porting research for ARM64 Android.**

Project Maderfakir is Shattercore's research initiative exploring how software from across console generations and PC platforms can be adapted for ARM64 Android devices. It began with PS4 static recompilation research and has expanded into a broader, cross-console effort.

Research areas include static recompilation, binary translation, ABI bridging, runtime compatibility, graphics translation, and reproducible execution tests. The scope spans console platforms broadly; individual research tracks advance as tools, evidence, and development time allow.

## Debut project: FESDroid

**Persona 3 FES (PlayStation 2) → Android mobile**  
**Status: In progress — experimental development**

FESDroid is Project Maderfakir's debut game-porting project: an effort to bring the PS2 version of Persona 3 FES to ARM64 Android mobile devices.

FESDroid uses PS2Recomp as the basis for an instrumented ARM64 Android startup probe. Current testing uses an iQOO 12 and stages the extracted `DATA.CVM`, `BGM.CVM`, and `BTL.CVM` archives. The latest device checkpoint is **startup probe v0.61**. A visible frame and playable startup are still pending.

### Startup probe milestones

| Probe versions | Work completed |
| --- | --- |
| Through v0.42 | Expanded translated startup coverage through callback tables and indirect targets. v0.35 enabled all mapped entry points, with later passes adding targets recovered from guest pointer tables. |
| v0.43–v0.51 | Added guest debug output, CVM staging, CD search/read/sync tracing, returned-status histograms, callback and interrupt counters, and final scheduler snapshots. |
| v0.52–v0.59 | Added opt-in group 4 dispatch and Thread 4 priority experiments. Extended the run to three modeled EE seconds. The group 4 test uses a threshold of 4,096 consecutive status-2 polls and runs at most once per VBlank tick. The original trigger is still unknown. |
| v0.60–v0.61 | Traced semaphore creation and waits, Thread 4 sleep/wake calls, and entry checkpoints for two guest routines that can signal semaphore 5. The diagnostic changes reproduced the previous I/O and graphics counts. |

### iQOO 12 results with both experiments enabled

- **I/O:** All three CVM archives staged. Returned CD reads increased from 37 in v0.58 to 88 in v0.59, and primary status-3 returns increased from 24 to 75. v0.61 reproduced both v0.59 counts and recorded 179 returned CD syncs. The comparison includes the longer modeled run budget.
- **Graphics:** v0.61 recorded zero GS register writes and one GIF DMA copy. The copy alone leaves delivery of drawing commands to the GS unverified.
- **Group 4:** v0.61 queued 157 injected dispatcher invocations and retired all 157 at guest PC zero. The individual handler at `0x53EA70` showed 157 branch attempts and zero synchronous returns to the expected fallthrough. The counters describe different events. Disc or I/O completion remains an unverified lead for the original trigger.
- **Semaphore 5:** Thread 1 created it at guest call site `0x513184`, and the ID was stored at `0x96F664`. Thread 2 used that slot and reached `WaitSema` at `0x514620`. Two statically identified producers read the same slot before signaling. Both had zero entry hits in v0.61, and the trace observed zero signals for ID 5.
- **Thread 4:** The priority experiment ran worker entry `0x10C7D0` and restored its original priority at its first sleep. v0.61 recorded one sleep and zero wakes targeting Thread 4. The traced wake producer had zero entry hits.

### Next diagnostic

Trace the state and selected jump target at `0x41D330` and check whether execution reaches `0x18F2C0` and its two producer calls. Sample the path to the Thread 4 wake caller separately. Keep the three-second budget and both toggles for comparison. The next graphics milestone is a confirmed guest GS register write or decoded drawing commands reaching the GS.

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
