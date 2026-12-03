# Greybeard SG-235 Controller

External supervisory controller for the SGC SG-235 Smartuner, companion to [Greybeard SG-500](https://github.com/Alex-Pennington/greybeard-sg500-controller). Revision 0.1, 2026-12-03. Documentation-first; no firmware, approved wiring, or qualified hardware yet. Arduino Nano is a candidate, not an identified board. Existing SG-500 relay channels are already allocated; assume separate tuner controller.

The factory tuner retains its matching algorithm. This controller observes its state, exposes SmartLock-style controls and reports conservative readiness. It does not generate RF, initiate a tune carrier, key a transmitter, or authorize high power independently. M1 is synthetic host simulation only. Physical work requires explicit owner approval.

Start with [AGENTS](AGENTS.md), [HANDOFF](HANDOFF.md), [specification](docs/SPECIFICATION.md), [hardware](docs/HARDWARE.md), [integration](docs/INTEGRATION.md), [protocol](docs/PROTOCOL.md), [roadmap](docs/ROADMAP.md), [verification](docs/VERIFICATION.md), [risks](docs/RISKS.md), [decisions](docs/DECISIONS.md), [references](docs/REFERENCES.md) and [bench record](docs/BENCH_RECORD.md).

Do not commit unit identifiers, station plans, communications content or private profiles. No license selected yet. No third-party manuals redistributed.
