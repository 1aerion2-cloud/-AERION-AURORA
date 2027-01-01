# Development status and roadmap

Updated 1 January 2027 | Current reviewed build: 0.14.8 DEV2 ATR Twin Refresh. **Internal validation, not public beta.** No committed release date.

## Where we are

| Workstream | Development status |
| --- | --- |
| Local workspace, telemetry, phase and recorder | Implemented prototype; live regression and continuity testing required |
| ATR family / Digital Twin | AT76 primary; AT46 profile and visual support developed, cross-variant live acceptance pending |
| Dispatch / Fleet / Maintenance | Local records and manual review workflows; verify versioning, identity and issue history |
| Load & Cargo | DEV2 calculator and live comparison paths; actual configuration, envelope and fuel-moment verification pending |
| Systems / turnaround | Signal and phase logic present; taxi readiness and boarding/hotel interaction open |
| Map / OBS | Development views; independent live updates and recovery need re-test |
| Charts | Developer API application approved 2 October 2026; development workflow inspected; live access and permitted use still require verification |
| Runway context | Reference geometry present; broader airport directory, ILS/course and wind calculations proposed, with data quality checks |
| Settings / Support | Build, transport, rescan and diagnosis paths; test alongside main modules |
| Voice / PA / dispatcher communications | Planned, not eligible for acceptance |
| 737 NG | Research only |

## Roadmap by acceptance gate

### Gate 1 — Stabilize 0.14.8 internal testing
- Exact build lineage and reproducible regression evidence.
- Correct premature taxi readiness and identity/unknown-type behavior.
- Reconcile both variants' load configurations and live comparison.
- Validate automatic departure, altitude capture, recovery and boarding.
- Validate map, OBS, connection, continuity and shutdown on the actual simulator.
- Review every module including Charts/assets, Fleet, Maintenance, Settings and Support.

### Gate 2 — Beta candidate
- Repeat failures on fixed builds with evidence; no unresolved blocker in the claimed supported workflow.
- Consistent workspace navigation, status/error states and visual accessibility.
- Clear supported aircraft/add-on matrix, install/update/rollback instructions, sanitized diagnostics, bug-report process and data handling.
- Validate external integration permissions, data rights and distribution boundaries. Keep planned features outside advertised beta scope.

### Gate 3 — Limited beta and iteration
- Chosen testers, repeatable scenarios, feedback triage and release notes.
- Measure reliability across multiple aircraft, flights and reconnect scenarios; retain a rollback route.
- Decide which features are suitable for broader distribution only after evidence supports them.

### Gate 4 — Expansion
- Structured airport/runway reference and wind context; separate from chart permissions.
- More robust turnaround events, original operational overlays, optional voice/dispatch workflow.
- Boeing 737 NG adapter and profile development after source verification and stable ATR foundations.

This is a sequence of proposed acceptance gates, not a calendar commitment. See [validation](VALIDATION.md) and [development history](../CHANGELOG.md).
