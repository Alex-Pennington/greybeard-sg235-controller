# Standing coding-agent directives

- Read HANDOFF.md and all docs before changes. Use requirement IDs and trace tests to them. Distinguish documented claims (D), proposed requirements (P), measured (M), unknown (U). No invented measurements or unverified electrical defaults.
- Work on a feature branch from main; M1 only unless separately authorized. No merge/tag/deploy without owner approval. Report commit, actual tests, results, limitations, decisions and reproducible commands.
- M1 is deterministic host-only simulation: synthetic observations, fake monotonic clock, mock HAL, stdin/stdout; no serial port discovery, GPIO, network services, station, tuner, amplifier, test stand or RF access. No firmware flashing.
- Do not generate a carrier, command a transceiver, initiate RF, automate sounding or record communications content. Model external requests as synthetic inputs only. No automatic fault reset, retune, rearm or power cycle. Native safety circuitry stays intact.
- Unknown, stale, contradictory, disconnected or unverified signals never count as ready. Separate commanded, requested and observed state. Do not treat TUNED, PTT OUT, HOLD command or a cached match as proof of safe RF power. Independent hardware inhibits are mandatory before physical commissioning.
- Never change reset/hold/power while RF is present or unknown. Do not infer RF absence from PTT. Do not assume software solves power-loss or relay failures. Stop and record conflicts, rather than guess hardware wiring or timing.
- Keep repository free of station frequencies, actual identifiers, credentials, payloads and private records. Minimal dependencies, bounded inputs, explicit units, deterministic tests. Do not modify companion repo without separate authorization.
