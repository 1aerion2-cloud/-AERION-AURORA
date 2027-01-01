# Data handling and security

Updated 1 January 2027. Development design and review notes, **not a final privacy policy or an independent security audit**.

## Local workspace and export

The prototype uses a locally hosted browser workspace. It consumes simulator state, may import a user-selected flight plan, and stores workspace and flight-review records locally. Actual retention and storage locations must be verified for the distributed build. Do not assume all connected provider requests stay on the machine.

- Keep active flight, selected Fleet record and editable Dispatch plan distinct.
- Make timestamps, data freshness, units and unknown fields explicit.
- Before sharing diagnostic archives, review flight IDs, registration, usernames, paths, logs, screenshots, connection metadata, tokens and personal identifiers; share only necessary sanitized evidence.
- Keep credentials, license keys, session material and private configuration out of repositories, exported reports and OBS browser sources.
- Separate public overview and authorized reproducible test summaries from private source, logs and research. Do not upload proprietary manuals, paid charts, datasets without redistribution rights or third-party aircraft artwork.

## Provider access (including ChartFox)

ChartFox approved the developer API application on 2 October 2026. API use remains subject to the provider's [terms](https://chartfox.org/legal/api-terms). Application approval does not independently verify the live implementation.

- Request only the permissions needed for the user-selected workflow.
- Use the provider-approved sign-in; do not collect provider passwords in AERION.
- Do not distribute confidential client secrets in desktop code or browser assets.
- Use only an agreed redirect and authorization flow; the local workspace address is not a registered callback.
- Verify appropriate protected token storage, disconnect and credential removal and revocation.
- Follow applicable attribution, requests, permitted viewing and caching restrictions. Avoid bulk downloading or mirroring.
- Show authorization expiry, unavailable data and stale data explicitly.

Before broader release, document actual collected fields, storage and retention, third-party recipients, opt-out/deletion, privacy contact and security review. Verify the resulting notice against actual implementation. No production integration approval or legal compliance claim is made here.

For ChartFox review, see [integration proposal](CHARTFOX_INTEGRATION.md).
