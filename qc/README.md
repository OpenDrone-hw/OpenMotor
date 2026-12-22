# Incoming inspection

The checks for motors on receipt. The supplier reports the same ones for each lot.

## Checks

| # | Check | How | Record |
|---|---|---|---|
| 1 | Right size | Stator size, mount pattern, shaft diameter and wire length against the drawing | Measured values |
| 2 | Right KV | Measure at a fixed supply voltage on the bench and compare with the variant KV | Measured KV |
| 3 | It works | Spin by hand, then run unloaded on the bench: it turns smoothly, without rubbing or roughness | Pass or fail |

## Record

One line per motor in `qc/records/<delivery>.csv`: serial, variant, one column per check, verdict, date, inspector. The verdict is entered by the person who inspected the motor.
