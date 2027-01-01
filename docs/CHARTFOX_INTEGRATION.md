# ChartFox integration status and review

**AERION AURORA · Updated 1 January 2027**  
Status: ChartFox approved AERION's developer API application on 2 October 2026. A development Charts workflow exists in the reviewed build. Live authenticated behavior, coverage, permitted display method and distribution conditions require verification.

## Product and purpose

AERION AURORA is a locally running flight-simulation operations companion developed by Dereck Aubrey G. Rolle. Chart access would connect a user-selected departure, destination or alternate airport to airport, ground, departure, arrival and approach briefing material in the workspace.

The September 2026 proposal preceded the API application approval. Use remains subject to [ChartFox API terms](https://chartfox.org/legal/api-terms) and publisher permissions. December review identified a Charts workflow with airport search, result pages and document selection, but did not exercise a live ChartFox session. Application approval is not an endorsement or confirmation of a production integration.

## Intended user experience

1. Import a SimBrief plan or choose an airport manually.
2. Open Charts and complete the provider's approved authorization if necessary.
3. Browse available chart categories and open a selected chart through an authorized viewing or linking method.
4. Identify missing coverage, expired authorization and failed requests clearly; changing airports must not leave a prior plate visible as if current.

All retrieval is tied to user actions. No bulk chart collection, mirror or redistribution is proposed. Coverage depends on the airport and publisher.

## Authentication and permissions to agree

The local prototype dashboard runs at `http://127.0.0.1:8765`. This is not a public product URL or registered OAuth callback. Public product overview: https://github.com/1aerion2-cloud/-AERION-AURORA .

- Confirm the approved application configuration in the developer portal before distribution.
- Which authentication flow, redirect format and scopes are supported?
- What permissions cover airport chart discovery and viewing?
- Is embedded viewing permitted or should the application link externally?
- What request, caching, retention, publisher and attribution requirements apply?
- Are test access and public/commercial distribution subject to separate approval?

No provider endpoints, scopes, confidential secrets or commercial terms are assumed. Before broader release, verify the sanctioned live workflow, permissions and data handling, including expired authorization and unavailable coverage.

A structured airport/runway database, radio frequencies, ILS/course and wind calculations are separate research topics. ChartFox is not assumed to supply them or permit extraction from charts.

Simulation only. All providers and chart publishers retain their respective rights. See [data handling](DATA_HANDLING.md).
