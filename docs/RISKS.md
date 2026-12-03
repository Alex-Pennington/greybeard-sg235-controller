# Risk register

| ID | Hazard | Required mitigation / gate |
|---|---|---|
| R01 | High power into searching tuner | Independent power/inhibit design; <= approved tuning ceiling, no automatic PA escalation |
| R02 | Stale TUNED or incorrect PTT OUT interpretation | Context invalidation, independent measurements and verified jumper behavior |
| R03 | SG-500 bypass policy conflict | Integrated tune blocked until owner approves joint contract |
| R04 | Reset/HOLD change under RF | Independent RF absence, guarded controls, no forced timeout changes |
| R05 | Power loss resets matching network under RF | Hardware safety design and failure-mode qualification; software not sufficient |
| R06 | Wrong cable voltage/polarity or RS-232 levels | Verify board, cable and current/voltage before wiring; isolation |
| R07 | End-fed terminal voltage, RF burn, lightning | Qualified antenna/counterpoise, exposure and protection design |
| R08 | Continuous digital heating or unsuitable load | Calibrated conservative measured envelope, thermal review |
| R09 | Stuck relay, cable break, MCU reset or EMI | Independent inhibit, safe bias, fail-safe hardware and EMC tests |
| R10 | Unsafe automatic retune/rearm | Explicit operator decisions; no autonomous RF, retry or recovery |
| R11 | Private station information in public repo | Synthetic data only; local private profiles ignored |

All open; critical risks block physical commissioning. No license selected.
