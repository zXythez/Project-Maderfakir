# Project-Maderfakir

Experimental PS4-to-Android static recompilation research targeting ARM64 and Snapdragon devices.

## Status

**Early research and development — not a working PS4 emulator or game-compatible engine.**

### A1 — Initial translation-pipeline experiment

A1 is a small x86-64 arithmetic fixture used to investigate generated ARM64 code execution on Android. The experiment focuses on addition behavior and execution-state checks. Full reproducibility details, exact test counts, environment information, and upstream attribution are pending archival review.

### Next: A2

Expand instruction semantics testing and independently validate the x86-64-to-ARM64 translation path with reproducible fixtures and recorded results.

## Scope and limitations

This project does not currently demonstrate PS4 game compatibility, graphics translation, system API emulation, or complete x86-64 instruction support. No copyrighted game files should be committed.

## Research principles

- Prefer reproducible tests and evidence over unverified compatibility claims.
- Document failures and limitations alongside successes.
- Preserve upstream attribution and verify applicable licenses before incorporating third-party code.
