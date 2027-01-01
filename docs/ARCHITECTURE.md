# Architecture and workspace

Updated 1 January 2027 | 0.14.8 DEV2 development architecture, not a production deployment specification.

## Local operations model

```mermaid
flowchart LR
  SIM["MSFS + aircraft add-on"] --> BR["Simulator bridge / signal adapters"]
  BR --> ID["Aircraft identity + normalized state"]
  ID --> PH["Phase conductor"]
  ID --> SNAP["Live snapshot"]
  PH --> SNAP
  SNAP --> UI["Dashboard / Systems / Twin / Map"]
  SNAP --> REC["Flight recorder / review"]
  SNAP --> OBS["OBS browser overlays"]
  PLAN["SimBrief / manual draft"] --> WORK["Versioned workspace records"]
  WORK --> DISP["Dispatch / Fleet / Maintenance"]
  WORK --> LOAD["Load & Cargo"]
  ID --> LOAD
  CH["User-authorized reference providers"] --> CHARTS["Charts"]
```

The prototype uses a Python local service, browser UI and local persistent records. Bridge adapters consume simulator data; aircraft recognition maps supported types to profiles; a state layer and phase controller derive operational context. Live views consume snapshots. The recorder preserves evidence independently of presentation. Local plan, fleet and defect records must not be silently substituted for the active simulator flight.

### Important design contracts

- **Identity:** aircraft type, title, tail, active flight and selected Fleet registration are distinct fields. Unknown or conflicting data must remain visibly unknown; preview artwork is not proof of type recognition.
- **Freshness:** transport connection alone is not proof of live telemetry. Page and overlay consumers must show stale/unavailable states rather than quietly treating old data as current.
- **State:** physical aircraft signals, inferred phases and manually declared milestones are separate observations. Engine running does not imply propeller rotation or taxi readiness.
- **Planning:** reviewed flight-plan targets remain separate from measured aircraft values. Releases are versioned simulator workflow records, not an authority to dispatch.
- **Load control:** normalized units, explicit airframe basis and known station distribution; no inferred DOW, guessed CG or automatic substitution of OEW. Calculations are advisory and read-only.
- **Presentation:** the twin and map share live context but have independent rendering paths. OBS visual updates require direct visual verification.
- **Recovery:** reconnecting must retain the original flight, indicate gaps and require an intentional plan change.
- **References:** chart, airport, weather and aircraft datasets need separately documented source, revision, applicability and permissions.

## Module acceptance coverage

Dashboard, Dispatch, Load & Cargo, Systems, Twin, Fleet, Maintenance, Map, Charts and its assets, turnaround, Overlay Studio, Recorder, Settings and Support must all be checked. Test navigation, loading/empty/stale/error states, visual consistency, keyboard operation and diagnostic exports at typical desktop resolutions. A module not used on a flight is unknown or not applicable, not an automatic pass.

Automatic voice, dispatch PTT and PA/FS2Crew coordination remain planned. Boeing 737 NG is a research track, separate from validated ATR capabilities.
