# SG-235 / SG-500 integration contract — proposal only

Companion baseline: https://github.com/Alex-Pennington/greybeard-sg500-controller at 07af032f1baeb55edf68f7ba73abb1a83391d6ec (reference from project handoff, not modified). Its SYS-17 prohibits TX in bypass/disable/maintenance initially; do not silently relax it. A real low-power tuning path therefore remains BLOCKED until the owner reviews a separate station-level safety design. M1 uses synthetic peer stubs; no radio or RF access.

RF chain concept: exciter -> SG-500 -> rated RF monitor -> SG-235 -> antenna. Control chain: local operator / station supervisor -> independent fail-safe inhibit -> device controllers. Gray PTT OUT is a status/request input to the supervisory safety design, not a direct override of the PA controller. No direct gray-to-PA wiring authorized. Never permit high power just because gray goes low. Tuner PTT input reflects external request only through an approved interface; neither controller originates RF. There must be one authoritative hardware exciter permissive, not competing keying outputs.

| Logical signal | Origin | Meaning |
|---|---|---|
| peer_boot_id, heartbeat | each controller | current session/freshness |
| pa_nonamplifying_observed | SG-500 / independent evidence | verified no PA gain; not a claim of RF absence |
| pa_ready, pa_fault | SG-500 | independent observed readiness/fault |
| tune_permission | tuner supervisor | synthetic bounded manual tune eligibility only |
| match_valid, match_context | tuner supervisor | current-context evidence, not carrier command |
| operating_permission | supervisory gate | synthetic permission only when all prerequisites satisfied |
| rf_present, power_valid | independent measurement | observed RF and validity |
| hardware_inhibit_healthy | independent chain | proof of available inhibition, not USB health |

Rules: neither tune and operating permission simultaneously; no high power while tuner searching/unknown; never use previous-context TUNED as sufficient evidence; any peer loss, fault or context mismatch removes permissions. After a bounded manual tune session, drop tune permission, require RF absent and validated match, then separate explicit operator arm for ordinary operation. No automatic escalation during a carrier, no auto tune on channel changes, no PTT on host reconnect. If receive bypass (JP2) changes the physical path, previously qualified match is not automatically valid for transmit. Match memory is advisory. Timing and power limits must be measured and approved; do not rely on typical recall times for an ALE preamble. Integration milestones require joint test matrix, independent inhibit and manual test authorization; do not alter other repository from this task.
