# Decision register

Proposed baseline: separate controller; SmartLock first; serial research later; simulation-first; no factory modifications; no autonomous RF. Owner review pending.

| ID | Open decision | Evidence needed |
|---|---|---|
| D01 | Actual SG-235 revision, harness, SmartLock present | Owner inspection, redacted photos |
| D02 | Nano/relay board and power architecture | Model/schematic, coil ratings, isolation |
| D03 | Line drive levels, polarity, reset pulse, HOLD behavior | Qualified bench measurement |
| D04 | JP1/JP2/JP3 configuration and receive bypass | Board revision and behavior evidence |
| D05 | Match validity and green/gray timing | Independent observations and controlled characterization |
| D06 | Independent RF inhibit, absence and failure response | Joint hardware review and measurements |
| D07 | SG-500 bypass conflict and station supervisor ownership | Owner-approved joint interface change; separate repo review |
| D08 | Safe power, SWR and thermal limits and calibration | Approved manual bench plan and measured envelope |
| D09 | Optional RS-232 electrical/protocol details | Manufacturer documentation or authorized isolated characterization |
| D10 | Local UI, serial transport, firmware stack | Owner and M2 review |
| D11 | License, repository visibility | Owner decision |

No guessed values promoted to physical defaults. Record evidence, reviewer, date and change rationale; update related tests.
