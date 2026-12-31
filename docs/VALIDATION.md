# Recorded results and evidence

The available sources are the archived project conversation summary, detailed technical inventory and personal interview preparation document. They report these historical observations. No Azure VM, dashboard, model or raw Redis/Elasticsearch dump was accessible in the packaging environment. These are documentation-backed outcomes, not new measurements.

| Metric | Recorded value | Qualification |
|---|---:|---|
| Azure VMs | 4 | Architectural inventory |
| Agents/components | 19 | Documented, not a process inventory taken today |
| SOC API validation | 9/9 HTTP 200 | Reported in conversation; raw response logs missing |
| Panels | 17 | Dashboard v3 reported; JSON/screenshot absent |
| CTI profiles | 36 | Reported aggregate |
| Geolocated IPs | 35 | Raw entries not published |
| Countries | 13 | Reported aggregate |
| ATT&CK | 9 techniques, 4 tactics, 26 occurrences | Mapped observations; no proof of successful adversary execution |
| Mutation decisions | 205 | Decoy-port rotation recorded; other actions described but not proven |
| Backfill | 296 historical docs | Source reports 09/07–15/07 and six days of history |
| Cowrie LLM | Design described | Exact patch/runtime not independently verified |

The [data table](../evidence/recorded_metrics.csv) and [MITRE aggregate](../evidence/mitre_aggregates.csv) are reconstructed from the archived numerical statements; they are **not raw runtime exports**. The original documentation reports a 10-second refresh interval for the dashboard; no measured latency or throughput benchmark is supplied.

## Claims explicitly not made

- Zero false positives or guaranteed zero-day detection.
- Successful compromise, persistence, credential dumping or C2 solely because a command mapped to ATT&CK.
- Validation of the enriched UEBA source or the Cowrie LLM patch.
- Full production-grade MFA/authorization.
- Certified PCI DSS compliance.

## Provenance

- GhostNet_Conversation.md: sections 1–5, 8–12 (private source; not duplicated).
- GhostNet_Techniques_Completes.md: sections 1–16 (private source; not duplicated).
- Fiche_Entretien_02_GhostNet_AI.pdf: personal interview preparation, sections on architecture, execution and results (not duplicated).
