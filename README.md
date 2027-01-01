# AERION AURORA

### Flight Simulation Operations Intelligence
**Operate Like an Airline.**

AERION is an independently developed airline operations companion for flight simulation. It brings dispatch preparation, load control, live aircraft and systems monitoring, turnaround awareness, mapping, broadcast overlays and post-flight review into a single local operations workspace.

The goal is to simulate the **entire airline operation, not just the cockpit**, with less switching between disconnected tools. Development begins with regional airline operations in Microsoft Flight Simulator 2020, particularly the ATR family in the Bahamas and Caribbean.

> **Development status:** 0.14.8 DEV2 — internal simulator validation (ATR Twin Refresh, 31 December 2026). Not a public beta or released application.
>
> **Simulation only.** Never use AERION for real-world navigation, dispatch, weight and balance, maintenance or aircraft operation.

## The operations workspace

| Module | Purpose |
| --- | --- |
| Dashboard & Flight | Live flight context, operational phase, state and milestones |
| Dispatch | SimBrief import, manual review, draft/release and amendment history |
| Load & Cargo | Aircraft-specific simulator payload distribution, mass, CG and comparison with live values |
| Systems & Digital Twin | ATR variant recognition, doors, lights, gear, power, engines, props and hotel-mode indications |
| Fleet | Airframe records and registration-linked operational history |
| Maintenance | Software and simulated-aircraft observations, work notes and follow-up |
| Map & runway context | Live tracking, route progress and advisory runway context |
| Charts | User-driven airport chart discovery and viewing workflow; API application approved, live validation pending |
| Turnaround | Boarding and ground-service awareness, including GSX-related workflows |
| Overlay Studio | Browser-based OBS presentation separate from the main workspace |
| Recorder & review | Telemetry, flight events, continuity and regression evidence |
| Settings & Support | Connection state, discovery, rescan and diagnostic collection |

ChartFox approved AERION's developer API application on 2 October 2026. Live authenticated access, coverage, permitted display and broader distribution still require verification against provider terms.

These are development capabilities. Reliability depends on the build, aircraft, installed add-on and signal availability; not all have passed live acceptance. Automatic dispatch voice/PA is a future feature.

## Aircraft and compatibility

- **ATR 72-600 (AT76):** primary flight-test platform.
- **ATR 42-600 (AT46):** development profile, aircraft identification, shorter side-view twin and load-control reference; live cross-variant validation remains required.
- **Boeing 737 NG:** research and data intake only. Not a supported or tested aircraft family yet.
- Other aircraft are not claimed as supported merely because basic simulator telemetry is available.

A local service receives simulator data through bridge adapters and serves a browser workspace on the user's computer. The development address is `http://127.0.0.1:8765` (loopback only; not a public product URL or OAuth callback).

## Recent development

The 0.14.8 DEV2 line extends earlier flight-test work with a dedicated Load & Cargo workflow, explicit aircraft-family recognition, improved ATR artwork and lighting treatment, and clearer separation of the flight callsign from the twin. The December engineering review also established a more disciplined test and software-serviceability framework.

Offline checks for the reviewed Twin Refresh archive recorded **311 Python tests, 12 load-control checks and 17 twin assertions passing**. This is not proof of live simulator, external integration or OBS reliability. The next milestone is repeatable ground and flight validation on both ATR variants, especially load configuration, taxi readiness, phase transitions and continuity.

- [Development status and roadmap](docs/STATUS_AND_ROADMAP.md)
- [Version and milestone history](CHANGELOG.md)
- [Architecture and module overview](docs/ARCHITECTURE.md)
- [Engineering findings and acceptance plan](docs/VALIDATION.md)
- [AERION equipment and software serviceability framework](docs/SERVICEABILITY.md)
- [Aircraft data and research boundaries](docs/AIRCRAFT_DATA.md)
- [ChartFox integration and permissions](docs/CHARTFOX_INTEGRATION.md)
- [Data handling and security](docs/DATA_HANDLING.md)

## Demonstrations

Earlier development flight-test recordings:

- [Flight-test stream 1](https://www.youtube.com/watch?v=Y26e11WAUqU)
- [Flight-test stream 2](https://www.youtube.com/watch?v=S85aNV5ZgLw)

These recordings document development, not a finished or approved release.

## Project ownership and contact

**Project creator:** Dereck Aubrey G. Rolle  
**GitHub:** [1aerion2-cloud](https://github.com/1aerion2-cloud)  
**Feedback:** [Open a repository issue](https://github.com/1aerion2-cloud/-AERION-AURORA/issues) with the build, aircraft and reproducible observation. Do not post personal records, raw logs or credentials.

This public repository is the product and development overview; it does not distribute application source, binaries or third-party technical publications. No open-source license or redistribution permission is implied. AERION is independent; references to Microsoft Flight Simulator, FSUIPC, SimBrief, ChartFox, GSX, FS2Crew, OBS and aircraft manufacturers do not imply endorsement, partnership or approval.

*Updated 1 January 2027.*
