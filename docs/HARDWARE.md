# Hardware interface control — not an approved wiring guide

## Published baseline (S1 §2, p16)

1.8–30 MHz standard; 1.6–1.8 extension conditional on antenna/ground and reduced power (350 W continuous at 1.7 MHz, 250 W at 1.6 MHz). 3–500 W PEP input, 45–55 ohm input, typical matched VSWR <1.4:1. p4 tuning ceiling 100 W. 13.6 V nominal, 10.5–15 V operating, 0.9 A average, -35 to +70 C, 16 x 12 x 3 in ABS case, 8 lb. Typical initial <2 s, recurrent <10 ms; 170 memories per §1.3. p16 antenna minimum 50 ft for 3–30 MHz or 300 ft for 1.8–30 MHz; antenna/counterpoise and high-voltage installation review necessary. p11 and brochure p86 use 5 W rather than 3 W minimum; brochure p83 lists 1.4 A rather than 0.9 A. Use measured minimum and peak DC current, no guaranteed tune power based on lower bound. 500 W PEP is not an established continuous digital rating across every load.

## Cable identification (S1 p4, p44)

| Color | Function | Direction relative to tuner | Evidence/unknown |
|---|---|---|---|
| Red | DC feed | input | nominal 13.6 V; SmartLock red shares supply in diagram |
| Black | DC return | common | verify continuity with control returns |
| Gray | PTT OUT | output | ~5 V during tune, low when key conditions met; current/drive type unknown |
| Brown | PTT IN | input | active-low per §9.7; voltage/current unknown |
| Blue | RESET | input | SmartLock momentary control, electrical behavior/pulse width TBD |
| White | HOLD | input | SmartLock lock control, polarity/drive verification TBD |
| Green | TUNED | output | low when tuned; pull-up/drive/current unknown |
| Black/yellow | SmartLock return | common | verify reference |
| Yellow | RS232 label | unknown | exact function and electrical level TBD |
| Purple | serial RX | input | levels/protocol TBD |
| Orange | serial TX | output | levels/protocol TBD |
| Black/white | serial return | common | verify reference |

Verify physical cable and board revision, any color variations, power-up and open/disconnected signal behavior. No direct Nano connection. Candidate isolated dry contacts for RESET/HOLD/PTT IN only after polarity and current verified; optically isolated/high-impedance conditioned TUNED and PTT OUT; independent controller supply; separate fused tuner supply; candidate isolated switched low-current supply for service only, not auto-reset. RS-232 transceiver/isolation if verified; do not assume TTL. External RF detector and rated directional coupler, DC and temperature sensors as later options. Preserve weather seals; no internal probe with RF or power applied. No exposed antenna terminal during operation. Qualified installation, grounding, lightning, RF exposure and electrical protection review.

## Jumper-dependent behavior

JP1 tuning memory use; JP2 receive bypass; JP3 PTT OUT hold governed by PTT IN vs RF (>5 W) after match (S1 §§9.5–9.7). Manual headings/numbering inconsistent; verify actual board markings, state and behavior. SmartLock lock/reset sequence can change memory-use mode; no automatic sequence, no hidden side effects. Gray is not unconditional TUNED. Green may remain asserted from an old match; verify loss/reacquisition and receive behavior. No guaranteed feedback of actual matching-network relay positions. Five internal LEDs are service-only, not external telemetry. Serial protocol and command semantics unknown.

## Candidate resource budget

Independent Nano (classic AVR assumed), 3 isolated control outputs RESET/HOLD/PTT IN, optional fourth service power switch, two isolated native status inputs, independent safety chain and RF-presence input, USB serial to host, optional analog/temperature expansion. No GPIO pin assignment yet. Do not share the SG-500 eight allocated relays without a new resource and safety review. A dedicated fail-safe hardware inhibit must work through reboot, brownout, stuck relay and cable disconnect. Determine reset defaults, voltage/current limits, cable lengths, signal conditioning, EMI immunity and power-loss effects before schematic approval.
