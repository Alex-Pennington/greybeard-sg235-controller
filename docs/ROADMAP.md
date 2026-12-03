# Roadmap and milestone gates

| Milestone | Deliverable | Gate |
|---|---|---|
| M0 | Engineering baseline, evidence, risks and handoff | Owner review; draft complete |
| M1 / v0.1.0 | Deterministic simulator and synthetic peer tests | T01–T18 pass offline; no device/network I/O |
| M2 / v0.2.0 | Nano and disconnected fixture firmware, signal conditioning design | Hardware identification, reset defaults and safe outputs verified |
| M3 / v0.3.0 | SmartLock-compatible interface and passive telemetry | Actual cable/levels/jumper evidence, qualified review, no RF |
| M4 / v0.4.0 | Calibrated RF/DC sensing and supervised tuner characterization | Independent inhibit, approved manual test plan, measured safe envelope |
| M5 / v0.5.0 | Joint SG-500 integration; optional serial research | Resolve bypass conflict, joint synthetic tests, separately approved physical scope |
| M6 / v1.0.0 | Qualified operator-supervised release | Full acceptance evidence, installation/EMC/exposure and owner approval |

Backlog: M1-01 HAL/clock/observation model; M1-02 state transitions/context/faults; M1-03 parser/CLI; M1-04 synthetic peer contract and invariants; M2-01 inventory, reset and isolated fixture; M3-01 cable and jumper mapping; M3-02 SmartLock signal observations; M4-01 sensors/calibration; M4-02 manually supervised characterization; M5-01 joint architecture review; M5-02 optional RS-232 read-only research before any commands; M6-01 operational signoff. Each ticket includes requirement IDs, tests, actual evidence, limitations, commit and decision updates. All milestones after M1 blocked pending owner authorization; no time promises.
