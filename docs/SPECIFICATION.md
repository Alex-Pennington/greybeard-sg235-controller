# Requirements — revision 0.1 draft

Evidence: D manufacturer documentation; P proposed requirement; M measured on actual unit (none); U unknown. All implementation requirements below are P. Scope: external supervisory controls, local indication and readiness evidence; factory matching algorithm unchanged. No antenna design, real RF generation, automatic tuning carrier or live station control in M1. Physical tuning is manually initiated by an authorized operator only under a separate reviewed procedure.

| ID | Requirement |
|---|---|
| TUN-01 | HAL separates requested, commanded and independently observed signals; no physical adapter in M1. |
| TUN-02 | Boot/reset/disconnect/unverified profile: both tune and operating permissions false; no auto restoration. |
| TUN-03 | Represent TUNED and PTT OUT as separate observations with raw values, validity, age; unknown is not false or safe. |
| TUN-04 | RESET, HOLD changes and power changes require verified RF absence, no external TX request and inhibited RF path; no reset while transmitting. |
| TUN-05 | Tuning is an explicitly operator-authorized bounded session, never a command to produce RF. Separate low-power permission from normal operating permission; mutually exclusive. |
| TUN-06 | Low-power tune permission requires independently confirmed PA non-amplifying state, approved hardware power limit, healthy inhibit, valid RF monitoring and explicit session. Default integrated mode blocks tune until peer contract reviewed. |
| TUN-07 | Published tuning maximum 100 W is a ceiling, not target; approved per-unit limit must be lower/equal with uncertainty margin. Exceedance or invalid monitor removes permission and latches fault. |
| TUN-08 | Operating permission requires explicit operator arm, valid current-context match evidence and approved power/thermal/SWR envelope, healthy peer and hardware interlocks. TUNED/PTT OUT alone insufficient. |
| TUN-09 | Invalidate match on frequency-context, antenna-context, receive bypass, RESET, loss of tuner power/heartbeat, unexplained status change, or stale evidence; no blind reuse of memory. |
| TUN-10 | HOLD is commanded state until independently confirmed; no assumption it is observed. Lock cannot make an invalid match valid. |
| TUN-11 | Loss of tuned/permission, unexpected RF, high reflected power or inconsistent peer status revokes permissions, records reason and latches critical fault. |
| TUN-12 | Stop exciter permission first, then wait for independent RF absence before changing tuner controls; never force a change on timeout. |
| TUN-13 | Fault acknowledgement explicit, with cause cleared, RF absent, request released, healthy inputs; return DISARMED, not READY. No auto retune, rearm or retry. |
| TUN-14 | Session timeout, host restart, peer boot ID change and stale/malformed data do not restore permissives; monotonic clock and bounded frames. |
| TUN-15 | No direct MCU connection to unverified signal levels, antenna terminals or RF path; independent fail-safe inhibit required; factory safety retained. |
| TUN-16 | Expose telemetry with units, age, validity, source and calibration ID; invalid/uncalibrated results cannot be used for permissions. |
| TUN-17 | Optional tuner RS-232 is research-only until electrical levels, protocol, revision and side effects verified; no guessed command bytes or network endpoint. |
| TUN-18 | RX scan readiness distinct from TX readiness. Receive bypass and prior tune evidence never imply current RF readiness. |
| TUN-19 | No operational frequency list, automated sounding, RF content, autonomous carrier or live station interaction in M1. |
| TUN-20 | Independent power-loss, stuck-output, RF immunity, cable break and E-stop behavior qualified before field release; software alone not adequate. |

## States

DISARMED: both permissions false; no automatic power cycling. RX_ONLY: monitor receiving, no TX. PREPARE: inhibited, validate profile/peer and fresh RF absence. TUNE_WINDOW: synthetic bounded low-power permission only when approved fixture permits; no transmitter action; close on timeout, over-limit or operator cancellation. MATCH_PENDING: permissions false; wait for independent RF cessation, valid context and match evidence, safe observed controls. READY: verified context and explicit arm, no carrier action; only synthetic operating permissive when peer conditions hold. STOPPING: drop both permissions immediately; preserve control state while RF true/unknown. FAULT: latched inhibit, explicit acknowledgement only. Default physical profile remains unverified and denies both permissions. A synthetic profile may exercise otherwise-blocked paths; test traces must label simulation.

## Telemetry and context

Use integer Hz (optional synthetic only), ms, mV, mA, mW, temperature m°C and fixed units. Context is opaque generation plus antenna revision and current receive-bypass condition; changing any generation invalidates the match. No actual channel plan. Track TUNED, gray PTT OUT, brown PTT input observation, supply status, independent RF-presence detector, forward/reflected RF, match evidence, peer PA state, hold/reset commanded and observed, interlocks and faults. Unknown null; each observation has age, validity, source and calibration where appropriate. PEP and mean power distinct; SWR valid only for simultaneous calibrated forward/reflected samples above noise floor with 0 <= reflected < forward. A typical tuning time is not an acceptance timeout; tune timeout and settled status require evidence. Match criteria during low-power test and freshness are TBD.
