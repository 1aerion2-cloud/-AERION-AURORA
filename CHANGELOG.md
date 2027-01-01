# Development history

This is a retrospective milestone record, not a public release list. Dates reflect documented development activity; exact build lineage and archive hashes should accompany internal test evidence. The same runtime version can identify different archive editions.

| Build / period | Development focus | Evidence / status |
| --- | --- | --- |
| 0.14.0 · September 2026 | Early ATR 72 flight testing of the local operations workspace | Prototype |
| 0.14.1f-test.1 · September | Surface intelligence and departure workflow polish | Test iteration |
| 0.14.3-test.1 · October | Live data and icon integration | Test iteration |
| 0.14.6 series · October–November | Phase detection, map and overlay startup, reconnection, ATR twin and shutdown behavior | Flight-test findings informed subsequent refinements |
| 0.14.7 RC2 · November–December | ATR family preview, load calculator groundwork, model code/livery updates and go-around observation | AT46 identification and correct artwork switching still required verification |
| 0.14.8 DEV1 · December | Family resolver and model-code identity work | Development baseline |
| 0.14.8 DEV2 Load Control · 30 December | Dedicated Load & Cargo module, unit-normalized OFP targets, mass/moment/CG calculation, read-only comparison, vector paint | Offline calculation and workspace checks passed; live acceptance pending |
| 0.14.8 DEV2 ATR Twin Refresh · 31 December | Updated ATR family vector layers, light blending, callsign placement and visual review | Latest reviewed archive; controlled browser and offline checks, live validation pending |
| 31 December engineering review | AEL, software MEL, engineering test findings, source and configuration gaps | Initial internal review; proposed restrictions are not approved operational rules |

## Current development priorities

Correct premature taxi readiness; reconcile aircraft identity and configuration across pages; validate load and fuel comparison; verify automatic takeoff roll, level-offs and post-touchdown recovery; re-test OBS and reconnection; complete all-module UI and support review.

See [roadmap](docs/STATUS_AND_ROADMAP.md) and [validation plan](docs/VALIDATION.md). No public release date is committed.
