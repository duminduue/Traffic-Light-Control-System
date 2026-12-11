# System Overview

## Purpose

Develop a basic traffic-light controller in CODESYS V3.5 using simulation only. The project is intended for learning PLC programming, timer-based sequencing, and visualization.

## System components

- `Traffic_Controller`: main PLC program for run control, lamp states, and timers.
- `MainTask`: task configured to call `Traffic_Controller`.
- `Traffic_Light_Visual`: visualization with red, yellow, and green lamps plus START and STOP controls.
- `CODESYS Control Win V3 (x64)`: Windows runtime used for simulation.

## Signal variables

| Variable | Purpose |
|---|---|
| `Start` | START command from visualization |
| `Stop` | STOP command from visualization |
| `Run` | Controller run state |
| `RedLight` | Red lamp state |
| `YellowLight` | Yellow lamp state |
| `GreenLight` | Green lamp state |

## Timing values used during development

| Phase | Preset time |
|---|---:|
| Green | 5 seconds |
| Yellow | 2 seconds |
| Red | 5 seconds |

These are development settings, not validated real-world traffic-signal timings.

## Current status and limitations

The project builds successfully with zero errors and zero warnings. The visualization and timer-related logic have been created. However, simultaneous lamp activation and the START-after-STOP behavior were observed during testing. These issues remain unresolved, so correct cyclic operation has not been demonstrated.

No physical traffic-light hardware, road equipment, or safety-critical deployment is included.
