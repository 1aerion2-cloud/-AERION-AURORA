# Aircraft profiles, source governance and research

Updated 1 January 2027. Simulation research only; this is not an approved aircraft data source.

## Aircraft scope

| Family | Current position |
| --- | --- |
| ATR 72-600 (AT76) | Primary simulator test aircraft; reference profile and twin under refinement |
| ATR 42-600 (AT46) | Variant-specific profile, shorter side drawing and load-control reference under validation |
| Boeing 737 NG | Initial reference acquisition and architecture research; no claim of working adapter, twin or validated load control |

Aircraft identification, configuration and visual artwork are separate layers. Shared front artwork or system logic does not imply that the side geometry, capacity, limits or station model are interchangeable.

## Load and configuration principles

The calculator uses explicitly normalized mass units and station moments. Dry operating mass and dry CG belong to the actual simulator airframe configuration; operating items and checked bags must appear once. Planned weights must not replace measured ones. Cabin count, cargo station arms and limits, fuel quantity/moment behavior, structural options and applicable envelope must be tied to the same configuration.

Existing reference documents demonstrate different cabin layouts and index conventions. The current envelope digitization and fixed fuel-arm model are estimates, not certified data. No extrapolation or real-world decision is supported. AERION does not command aircraft loading.

## Research intake

December research covers ATR weight and balance, 600-series systems, software equipment/serviceability concepts, turnaround event models and initial 737 NG references. Research remains separate from implemented/validated capabilities.

Remaining needs include applicable authorized ATR WBM/GHM and actual simulator station mapping; known dry weight/CG and fuel moments; matching reference layout and test cases; full applicable aircraft documentation through authorized channels; and vendor-authorized 737 SDK/telemetry and configuration data before development acceptance.

Use source title, publisher, revision/date, applicability, permissions and checksum where possible. Keep proprietary manuals, vendor SDKs, chart images, third-party artwork and raw research archives out of the public repository and distributed builds unless redistribution is explicitly authorized.

## Public reference starting points

- [Microsoft Flight Simulator 2020 SimConnect SDK](https://docs.flightsimulator.com/html/Programming_Tools/SimConnect/SimConnect_SDK.htm)
- [SimBrief API documentation](https://beta.docs.navigraph.com/simbrief/using-the-api)
- [OurAirports data](https://ourairports.com/data/)
- [FAA digital terminal procedures](https://www.faa.gov/air_traffic/flight_info/aeronav/digital_products/dtpp/)
- [Aviation Weather Center API](https://aviationweather.gov/data/api/)
- [EUROCONTROL A-CDM implementation manual](https://www.eurocontrol.int/sites/default/files/publication/files/airport-cdm-manual-2017.PDF)

Links are research references, not a statement of current coverage, contractual integration permission or datasets bundled with AERION. Verify terms, revisions and data quality before implementation or distribution.
