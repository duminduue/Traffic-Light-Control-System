# Traffic Light Control System

A simulation-first PLC traffic light controller built with CODESYS V3.5.

> **Project status: In Progress** — the traffic-light sequence and visualization have been created, but the START/STOP restart behavior is still being debugged. This repository does not claim the system is complete or fully tested.

## Project overview

This project is part of an industrial automation learning portfolio. It models a three-lamp traffic signal using PLC logic and a CODESYS visualization.

## Environment

- PLC development environment: CODESYS V3.5
- Runtime: CODESYS Control Win V3 (x64)
- Implementation: Ladder Diagram (LD) with Structured Text actions for visualization buttons
- Hardware: Simulation only; no physical PLC or traffic signal hardware is used

## Intended sequence

1. Green signal
2. Yellow signal
3. Red signal
4. Repeat the sequence while the controller is running

The current timer values used during development are Green: 5 s, Yellow: 2 s, and Red: 5 s.

## Controls

- **START**: requests the controller to run.
- **STOP**: requests the controller to stop and reset the lamp states.

The START/STOP latch and restart behavior are not yet verified; see [Testing results](Documentation/Testing_Results.md).

## Repository structure

```text
.
├── README.md
├── Documentation/
│   ├── System_Overview.md
│   ├── Ladder_Logic.md
│   └── Testing_Results.md
├── Project/
│   └── README.md
└── Screenshots/
    └── README.md
```

## Project files

The native CODESYS project file (`.project`) and screenshots have not yet been committed. Add the native project file under `Project/` and evidence screenshots under `Screenshots/` after exporting them from CODESYS.

## Learning objectives

- Understand PLC program/task execution in CODESYS.
- Build and test ladder-logic contacts, coils, branches, and timers.
- Connect visualization controls to PLC variables.
- Verify expected behavior using runtime variable monitoring.

## License

No license has been selected yet. All rights are reserved by default unless a license is added.
