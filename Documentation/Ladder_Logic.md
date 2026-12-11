# Ladder Logic Notes

## Program structure

The intended execution structure is:

- `MainTask` calls `Traffic_Controller`.
- The unused `PLC_PRG` call was removed from `MainTask` to avoid maintaining duplicate local control variables in two programs.

## Run latch — intended logic

The intended START/STOP latch expression is:

```text
(Start OR Run) AND NOT Stop -> Run
```

Conceptual ladder representation:

```text
       +----[ Start ]----+
-------|                 |----[/ Stop ]----( Run )
       +----[ Run ]------+
```

- `Start`: normally-open contact.
- `Run`: normally-open holding contact in parallel with `Start`.
- `Stop`: normally-closed contact in series.
- `Run`: normal coil.

**Important:** this is the intended circuit, not a claim that the current implementation has passed the restart test.

## Timer sequence recorded during development

- Green phase: TON preset of 5 seconds; elapsed time connected to `GreenElapsed`; done output to `GreenDone`.
- Yellow phase: TON preset of 2 seconds; elapsed time connected to `YellowElapsed`; done output to `YellowDone`.
- Red phase: TON preset of 5 seconds; elapsed time connected to `RedElapsed`; done output to `RedDone`.

## State transitions recorded

- Green completion requests Yellow.
- Yellow completion requests Red.
- Red completion requests Green.
- Completion conditions also reset the previous lamp state.
- STOP logic was added to reset the three lamp state variables.

## Known logic risks

Testing showed that Green and Red could be TRUE at the same time and their elapsed timers could run concurrently. The START/STOP restart behavior is also unresolved. The present ladder networks therefore need a systematic review and validation before this sequence can be described as working.
