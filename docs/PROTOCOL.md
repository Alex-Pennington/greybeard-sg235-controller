# Protocol v1 draft — host simulator only

ASCII JSON lines, 512-byte maximum excluding newline, no physical serial or network adapter. Required envelope `v:1`, `id` nonnegative integer, `op`; session-bound commands require `boot_id`. Responses `v,id,ok,state,reason,boot_id`; snapshots include requested, commanded, observed, valid/age, context generation, fault latch, tune_permission, operating_permission and simulation:true. Use null for unknown. Reject malformed/oversize/duplicate keys, unsupported versions, unknown fields, wrong types, wrong session without side effects. Duplicate identical IDs return cached result without side effects; conflicting or older-than-cache IDs rejected. Bounded cache. A valid heartbeat refreshes liveness only; invalid frames never do. No reconnect/reboot restoration.

| op | extra fields | effect (synthetic) |
|---|---|---|
| hello | none | version/capabilities/boot ID |
| status | none | full snapshot |
| heartbeat | boot_id | liveness only |
| context | boot_id, generation | invalidate previous match and revoke permissions; no frequency command |
| set_hold | boot_id, asserted | guarded intent, no assumed feedback |
| reset | boot_id | guarded tuner reset request; not fault acknowledgement |
| open_tune_window | boot_id | evaluate explicit operator request and prerequisites; no carrier command |
| close_tune_window | boot_id | revoke tune permission, enter safe stop if needed |
| arm | boot_id | explicit operating arm subject to match and peer validity |
| disarm | boot_id | revoke permissions; safe stop |
| acknowledge | boot_id | explicit fault acknowledgement; DISARMED on success |

Mock clock, sensor/context injection and peer stubs are in-process test-only APIs, never exposed as real hardware commands. Reasons: OK, BAD_FRAME, BAD_STATE, UNVERIFIED_PROFILE, INTERLOCK_OPEN, PEER_STALE, CONTEXT_CHANGED, MATCH_UNKNOWN, RF_UNKNOWN, RF_PRESENT, POWER_INVALID, POWER_LIMIT, TIMEOUT, FAULT_LATCHED, REPLAY, VERSION_UNSUPPORTED, INTEGRATION_BLOCKED. M1 test fixture values clearly marked synthetic. No actual station IDs, frequencies or communications payloads. Real tuner RS-232 entirely separate from this proposed controller protocol.
