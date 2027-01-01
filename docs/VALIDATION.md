# Engineering findings and simulator acceptance

**Status:** development review, 1 January 2027. Simulator only. Findings summarize the December review; this public overview is not the full internal engineering manual or a defect closure record.

## Evidence recorded

The reviewed ATR Twin Refresh package recorded 311 passing Python tests, 12 passing JavaScript load-control checks and 17 passing twin assertions. Targeted tests overlap the full suite and should not be added to the total. Browser checks used controlled synthetic data and a test harness serving the actual artwork. No live simulator, external SimBrief release, live ChartFox session or OBS program feed participated in those offline results.

## Open priorities

| Area | Evidence / limitation | Next acceptance check |
| --- | --- | --- |
| Taxi readiness | Offline test reproduced readiness with taxi light off or unavailable; missing door data can also be ambiguous | Both ATR variants: stable engines, fresh positive taxi light, explicit applicable doors closed; unknown signal withholds cue |
| Aircraft identity | Historical AT46 recognition and geometry disagreed; different records may refer to different flights | Switch AT46 → AT76 → AT46; match model, side view, tail and load profile; clear stale inputs or overrides |
| OFP import | Unknown aircraft type may permit target transfer despite missing matching identity | Matching, mismatched and blank type tests with known/unknown units; prevent silent transfer for unconfirmed type |
| Load control | AT76 reference cabin models differ; CG envelope and fuel moment are approximations | Reconcile actual sim cabin, DOW, dry CG, compartments and at least three fuel states with payload fixed; record signed deltas |
| Departure | Manual Line Up has been needed in earlier tests; automatic roll requires independent verification | Backtrack, align and depart without override; compare roll onset, 70 KIAS, groundspeed and climb separately; manual override as separate trial |
| Phase transitions | Earlier descent/level-off flicker and inconsistent selected-altitude behavior | Intermediate level-off and recapture with actual selected altitude, vertical speed and timestamps |
| Recovery | User observed touchdown followed by go-around; offline fixtures cannot establish pilot intent | Compare sustained post-touchdown climb with a bounce; one coherent recovery, no spurious cruise |
| Turnaround | Boarding/GSX and hotel-mode interaction require live evidence | Log event, door and movement separately; compare baggage and passenger-service sequencing |
| Twin visuals | Updated artwork, screen blending and toolbar badge; synthetic view showed unresolved background/clipping concern | Compare both variants, all views, paint, each light group, combined glow and OBS at desktop resolutions |
| Map & OBS | Previous overlay stalls despite working main map | Verify actual program view and advancing positions during pan, hide/show, refresh and reconnect |
| Connection & recorder | Prior freeze/reconnect problems; session continuity critical | Controlled link loss and recovery, visible gaps, unchanged flight ID, intentional plan switch and shutdown |
| Charts, Fleet, Maintenance, Settings & Support | Present development workflows; ChartFox API application approved, live integration not yet verified | Change chart airport, reopen records, test conflicting revisions, rescan, report generation and sanitized export |

## Repeatable simulator validation sequence

1. Record exact build/archive edition and digest locally, sim/add-on version, UTC, flight identifier, type and tail. Preserve rollback build.
2. Ground-check both variants when available: identity, load targets, CG/weight reconciliation, independent engine/prop states, hotel mode, doors, lights, boarding and taxi cue.
3. Complete a sector in each variant in any roster order. Record automatic and manual interventions separately. Review departure, level-off, arrival and shutdown.
4. Compare map and OBS visually; exercise Charts and supporting modules. Use a disposable session for interrupted-connection and conflicting-plan tests.
5. Retain sanitized evidence, expected and actual results, status, fallback and retest build. Record **PASS / FAIL / BLOCKED / UNKNOWN / TENTATIVE**; only repeatable passes close earlier failures. Unknowns are not counted as passes.

Wrong aircraft identity, mixed flight history, stale telemetry, or an unverified load basis block the affected acceptance decision. A successful calculation or browser test cannot establish live serviceability.

See [serviceability framework](SERVICEABILITY.md), [data boundaries](AIRCRAFT_DATA.md) and [roadmap](STATUS_AND_ROADMAP.md).
