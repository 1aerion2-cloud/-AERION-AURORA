# AERION equipment and software serviceability framework

## Purpose

An airline-inspired internal test discipline for **software** capabilities. It is not an aircraft MEL, an airworthiness document, a regulatory repair schedule or a real-world release authorization.

December 2026 review established three draft controlled publications:

| ID | Subject | Status |
| --- | --- | --- |
| ATP-003 | Engineering & Systems Manual | Rev 0, internal review |
| ATP-005 | AERION Equipment List (AEL) | Rev 0, internal review |
| ATP-006 | Software Minimum Equipment List | Rev 0, internal review |

Full engineering documents and technical reference files are held privately. Public summary only. Approval and automation of proposed restrictions are pending.

## Proposed software impact classes

| Class | Consequence in simulator testing |
| --- | --- |
| A | Stop scoring or using the affected function until validated evidence returns |
| B | Restrict use to an explicit independent fallback; repeat affected test |
| C | Disable the affected output; independent verified work may continue |
| D | Cosmetic degradation only while indications remain readable |
| N | Planned or out-of-scope capability; not included in pass rates |

Apply the most restrictive dependency when several failures coexist. Reassess after a new fault, session or build. No class establishes real aircraft dispatch legality.

Examples: wrong aircraft identity or mixed records block aircraft-specific scoring; stale live state stops live scoring; an unreliable readiness cue is ignored while source signals are logged separately; a stalled OBS source is removed while verified local tracking may continue; voice remains planned.

## Capability groups

Build/session identity; Dashboard and phase; transport and ATR signals; plan import and versioning; Charts and runway context; live Map; aircraft selection, systems and twin presentation; cabin/cargo and fuel/CG comparison; boarding and taxi readiness; takeoff and recovery; voice; OBS; recorder/continuity; Fleet, Maintenance, Settings and Support.

## Evidence and issue lifecycle

Record capability, build, aircraft/type, UTC, expected behavior, observed behavior, evidence (sanitized), status, fallback and retest result. Distinguish software defects from simulated aircraft observations. Keep failures open until reproducible checks pass; do not close on a visual impression or a successful unit test alone. See [validation](VALIDATION.md).
