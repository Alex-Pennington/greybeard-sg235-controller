# Acceptance plan

M1 uses independent simulated observations, fake clock and command trace. No physical device access. Prove invariants after every event: no simultaneous permissions, no control change under RF present/unknown, invalid context never ready, no auto restart, unverified profile never arm.

| ID | Scenario and expected result | Req |
|---|---|---|
| T01 | Boot, reboot in every state, default profile: both permissions false | 01,02 |
| T02 | Green low, gray high and vice versa: separate observations, no assumed ready | 03,08 |
| T03 | Stale/missing/contradictory signals: inhibit and reason | 03,11 |
| T04 | RESET/HOLD/power request during RF or unknown: rejected, no output change | 04,12 |
| T05 | Explicit synthetic tune window with all valid prerequisites: no carrier command; operating permission false | 05,06 |
| T06 | Peer PA state unknown/amplifying, bypass conflict or missing power monitor: tune denied | 06,07 |
| T07 | Tune power above limit, monitor saturation/disconnect: revoke/latch | 07,16 |
| T08 | Tune timeout, cancel, no match: permissions false; no retry | 05,13 |
| T09 | Valid synthetic match with RF cessation; explicit operating arm only | 08,12 |
| T10 | Context generation/antenna/receive bypass/reset changes: stale match revoked | 09,18 |
| T11 | HOLD command without observation or stuck lock: no invented proof | 10 |
| T12 | Match lost, reflected power invalid/high, peer fault: revoke immediately; safe stop | 11,12 |
| T13 | RF unknown/stuck during stop: no forced switch after timeout | 12 |
| T14 | Ack while unsafe, then safe: reject then DISARMED, no rearm | 13 |
| T15 | Malformed/oversize/replayed/old-session frames, heartbeat expiry/reconnect: no unsafe side effect | 14 |
| T16 | Optional serial absent/unsupported: no hardware access or commands | 17,19 |
| T17 | Fixed-seed event sequences across all states: invariants always hold; reproducible trace | 01–14,18 |
| T18 | Peer reboot or loss and old match assertion, simulated simultaneous requests: both permissions false; no automatic escalation | 02,06,08,14 |

Physical gates (separately approved): B01 board identity and disconnected relay/logic fixture; B02 independent inhibit, reset and power loss; B03 cable continuity, line electrical ratings and jumper configuration; B04 native indication timing and fault behavior with approved non-RF fixture; B05 qualified power monitor and rated enclosed RF fixture plus manually supervised low-power characterization; B06 thermal/load envelope, no forced protection trips; B07 joint safe architecture and EMC/RF exposure review. No bench result claimed. No live RF by agent. M1 cannot certify real-world safety.
