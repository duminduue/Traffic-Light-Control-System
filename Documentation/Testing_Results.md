# Testing Results

## Build verification

| Test | Result |
|---|---|
| CODESYS Build | Passed |
| Build errors | 0 |
| Build warnings | 0 |
| Runtime connection and PLC RUN | Previously achieved |

## Functional issues observed

| Test / observation | Result |
|---|---|
| START/STOP control | Not reliable |
| Restart after STOP | Failed / unresolved |
| Green and Red mutually exclusive | Failed during testing; both were observed TRUE |
| Green and Red timer exclusivity | Failed during testing; both elapsed timers were observed running |
| Full repeating sequence | Not yet verified |

## START/STOP observations

During troubleshooting, the `Stop` variable remained TRUE after the STOP button was released. The button was configured with these visualization actions:

```iecst
// OnMouseDown
Traffic_Controller.Stop := TRUE;

// OnMouseUp
Traffic_Controller.Stop := FALSE;
```

The cause of the persistent TRUE value was not established. The intended latch circuit is documented in [Ladder Logic](Ladder_Logic.md), but it has not passed the restart test.

## Overall status

**In Progress — not complete.**

Do not use this project as a real traffic-control system. It is an educational simulation only. The next engineering task is to isolate and correct the STOP command reset behavior, then validate mutually exclusive lamp states and the full timed sequence.
