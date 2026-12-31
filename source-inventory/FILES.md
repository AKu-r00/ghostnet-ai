# Source inventory and recovery checklist

The prior documentation refers to a copy of the four VM source directories on the user's PC. Those local archives are not accessible here. Recover original bytes from that backup (read-only) rather than reimplementing or editing the old project.

| Artifact | Expected source / location | Current state |
|---|---|---|
| Risk Engine / risk_engine_bus.py | VM1 project | Described; exact source not attached |
| Prediction, Fingerprinting, Profiler, MFA, Global Score, Self-Healing | VM1 project | Full code described in prior archive; not attached here |
| Behavioral v1 / enriched UEBA | VM1 project | Enriched version not in recovered transcript |
| Mutation Controller / Adaptive Deception | VM2 project | Full source described; not attached |
| Redirect / Mutation Executor / Deception | VM3 project | Deception fragment; full current configurations missing |
| Health Reporters / Response / Audit PRO | VM roles per documentation | Partial or absent in available context |
| Cowrie / Honeypot Agent / protocol-layer LLM patch | VM4 | Critical patch missing or partial; verify and review before release |
| backfill_es.py / es_shipper.py | VM1 | Code named; original bytes not attached |
| Final dashboard JSON (17 panels) | Original Grafana export | Not attached |
| Redis / Elasticsearch exports | Original backup | Not attached; do not publish raw sensitive data |
| NSG/VNet and service definitions | Original cloud backup | Not attached; redact sensitive details |
| README, architecture PDF, master/code document | Named by historical notes | Original files not recovered in accessible storage |

The README, diagrams and aggregate evidence in this archive are new public-facing documentation built from the verified sources. No executable code was fabricated. Preserve the original project unchanged.
