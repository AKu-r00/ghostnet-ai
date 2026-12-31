# SOC observability and CTI pipeline

## Current state vs history

Redis Pub/Sub decouples agents and supports current state. It does not inherently guarantee delivery or historical persistence. VM1 exposes aggregates through FastAPI. A custom Redis-to-Elasticsearch shipper subscribes to selected event topics and persists records; a separate backfill restored 296 historical documents across the reported 09/07–15/07 period. Elasticsearch supports time-series panels, and Grafana Infinity reads current REST aggregates.

| Component | Documented purpose |
|---|---|
| Redis | Structured event bus and current state |
| FastAPI | Current risk, posture, MFA, health, CTI, mutation, honeypot and geography views |
| Elasticsearch | Historical event index, typed documents |
| Custom shipper | Selected event topics to historical index |
| Backfill | Historical state recovery with original timestamps |
| Grafana | One combined dashboard, 17 panels reported |

The prior notes report nine SOC API validations at HTTP 200; they also list a country aggregation route. This does not establish a total count of nine routes in the whole API (a separate technical inventory mentions 13 total endpoints).

The final dashboard evolved from 10 to 14 to 17 panels. Re-importing the same UID can replace the previous dashboard, and an overly short time window can hide historical records. Actual dashboard JSON is not attached.

## CTI and MITRE

The profiler aggregates observations into source profiles. Fingerprints and behaviors are supporting signals, not proof of a real-world person's identity. A fixed mapping from observed interaction categories to MITRE ATT&CK technology labels is deterministic and auditable, with no LLM in the classification path.

The reported output was 9 technique IDs, 4 tactics and 26 occurrences. These are mapped observations, not proof that a credential dump, persistence mechanism or C2 communication successfully executed. See [aggregates](../evidence/mitre_aggregates.csv). Raw commands, IP addresses, geolocation records and captured credentials are not duplicated.

![Observability pipeline](../diagrams/04-observability.png)
