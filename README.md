# GhostNet AI

**Adaptive cyber defense, intelligent deception, Moving Target Defense and threat intelligence on a four-VM Azure lab.**

![Azure](https://img.shields.io/badge/Azure-4%20VMs-0078D4?logo=microsoftazure&logoColor=white)
![Python](https://img.shields.io/badge/Python-Distributed%20agents-3776AB?logo=python&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Event%20bus-DC382D?logo=redis&logoColor=white)
![ML](https://img.shields.io/badge/ML-Isolation%20Forest-F7931E)
![Cowrie](https://img.shields.io/badge/Cowrie-Intelligent%20deception-715B88)
![Grafana](https://img.shields.io/badge/Grafana-SOC-F46800?logo=grafana&logoColor=white)

[Architecture](#architecture) · [Detection](#detection-and-risk) · [MTD](#moving-target-defense) · [Smart honeypot](#intelligent-honeypot--cowrie--azure-openai) · [SOC](#soc-and-threat-intelligence) · [Results](#validation-and-recorded-results) · [Documentation](#documentation)

## Why I built this

Conventional monitoring can tell an operator that something suspicious happened. GhostNet explores how a lab can also adapt its defensive posture, observe interactions with synthetic decoys, and feed the resulting intelligence back into its detection system.

The project combines distributed telemetry, **deterministic risk scoring**, machine-learning signals, adaptive defense and intelligent deception. Its objective is a continuous defensive feedback loop, with a stable management plane and isolated decoy environment.

| 4 Azure VMs | 19 documented components | 17 SOC panels |
|---|---|---|
| Brain, Defense, Target, Honeypot | Detection, scoring, orchestration, CTI and health | Current and historical views |

> **Repository scope:** technical documentation of the original experimental project. Original agent source, cloud exports and raw logs are not included. Archived results are identified as such; the exact Cowrie–LLM integration is a partially recovered design, not an independently verified runtime feature.

## Architecture

![Four-VM Azure architecture](diagrams/01-azure-architecture.png)

| VM | Plane | Role |
|---|---|---|
| **VM1 — Brain** | State, analysis and observability | Redis, risk, prediction, behavioral analysis, TLS fingerprint correlation, CTI, health, API and SOC |
| **VM2 — Defense** | Defensive decision orchestration | Mutation Controller, Adaptive Deception, health reporting |
| **VM3 — Target** | Protected experimental data plane | Lab services, honeytokens, local defense and health reporting |
| **VM4 — Honeypot** | Isolated deceptive simulation | Cowrie, Honeypot Agent, CTI observations, documented hybrid LLM response concept |

The project is described as an Azure Ubuntu environment using VNet segmentation and NSGs. The stable management plane remains separate from the changing decoy surface. The archived configuration records three Standard_B2ms and one B1ms VM, without a recovered mapping from SKU to role.

See [Azure infrastructure and data flow](docs/ARCHITECTURE.md).

## How the components work together

![Detection, decisions and feedback](diagrams/02-decision-loop.png)

GhostNet uses a shared event model rather than making every agent call every other agent:

1. Sensors provide structured network, authentication, deception and health observations.
2. Redis carries current state and events between distributed components.
3. The Risk Engine incorporates evidence from behavioral and ML signals.
4. Deterministic defensive policy evaluates whether the lab's defensive posture should change.
5. Isolated deception produces further observations; CTI aggregates them for future analysis.
6. The API and history collector expose results to the SOC.

### Agent and service inventory

| Group | Components | Function |
|---|---|---|
| Detection | Prediction Agent, Behavioral Agent, Fingerprinting Agent, Zeek | Network and authentication signals, anomaly detection and correlation |
| Decision | Risk Engine, Global Score Agent, Adaptive MFA | Risk state, overall posture and experimental authentication policy |
| Adaptation | Mutation Controller, Mutation Executor, Adaptive Deception | Controlled defense and synthetic deception |
| Deception telemetry | Deception Agent, Honeypot Agent, Redirect Agent | Observations around lab deception and controlled isolation boundaries |
| Intelligence and audit | Attacker Profiler, Audit PRO | Structured CTI and documented reporting concept |
| Reliability | Self-Healing Agent, VM2 Health Reporter, VM3 Health Reporter | Health telemetry and bounded recovery |
| History | ES Shipper | Persistence of selected bus observations for historical analysis |

These 19 names are reconciled from the project inventory. Redis, Cowrie, Elasticsearch, FastAPI and Grafana are supporting infrastructure, not additional custom agents. The full [component register](docs/AGENTS.md) maps names to VM roles and notes which original artifacts are missing.

## Detection and risk

**Isolation Forest.** The prediction layer learns patterns of typical network-window features and flags statistically unusual observations. The original design describes a synthetic normal-traffic bootstrap and periodic feature windows; it does not establish a measured detection rate or held-out model evaluation.

**Behavioral analysis.** Authentication-event patterns generate additional context. The enriched UEBA extension is described in the notes, but a complete source artifact is missing.

**Passive TLS fingerprinting.** Zeek-derived JA3 is treated as one signal for correlation. A common fingerprint is not a unique identification of a person or device.

**Risk Engine.** A deterministic, bounded score combines weighted observations and confidence, trusted signals and decay. Per-source and global scores provide useful views of the lab's current posture. Negative evidence can lower risk. Unlike an LLM, deterministic aggregation makes policy decisions auditable.

| Method | What it adds | What it cannot prove alone |
|---|---|---|
| Isolation Forest | Anomaly signal | Actual compromise |
| Behavioral analysis | Auth-context signal | Malicious intent |
| JA3 | Passive client fingerprint correlation | Unique attacker identity |
| Honeytoken interaction | High-signal deception observation | Successful privilege escalation |
| Risk aggregation | Consistent decision state | Production-quality risk calibration |

## Moving Target Defense

The original project explores adaptive cost-entropy mutation: defensive changes are evaluated in terms of expected benefit, disruption/cost and diversity of the decoy surface. Instead of continuously changing the real management network, the architecture confines changes to the controlled experimental surface. This makes stale observations less useful while avoiding unnecessary operational churn.

The Mutation Controller is responsible for decision logic; the local Mutation Executor applies approved defensive changes. The archived history records 205 mutation decisions, limited to decoy-port rotation in the available summary. Other proposed mutation types are not asserted to have run.

[Risk engine, ML and MTD details](docs/DECISION_ENGINE.md)

## Intelligent honeypot — Cowrie + Azure OpenAI

This is a central aspect of GhostNet: deception is not just a collection of static fake files. It is designed to produce richer observations and return them to the defensive intelligence loop.

![Intelligent honeypot architecture](diagrams/03-intelligent-honeypot.png)

### Three complementary deception layers

| Layer | Role |
|---|---|
| **Static honeytokens** | Synthetic bait offers high-signal observations when accessed unexpectedly. |
| **Adaptive Deception** | An agent selects synthetic lure content according to the observed risk/profile. LLM-assisted content generation is documented. |
| **Interactive Cowrie** | An isolated simulated SSH environment maintains interaction state, presents fictional content and emits behavioral telemetry. |

### The AI component

The original technical notes describe an Azure OpenAI integration concept within Cowrie's protocol layer, using a hybrid of local simulation and generated fictional responses. Separately, the Adaptive Deception agent uses LLM-assisted content generation. These roles are not equivalent: one concerns synthetic content selection, the other simulated interaction.

**The LLM is not the authority for risk, network policy or infrastructure access.** Its intended output is fictional data within the deceptive environment. It must not run an actual shell, access real business secrets, invoke unrestricted external tools or alter production systems.

The exact Cowrie protocol-layer patch was only partially recovered. Consequently, its final implementation, latency, model version and validation remain unverified. The public architecture does not present an invented working integration.

### Intelligence feedback

Interaction observations from the honeypot are normalized by its agent, then grouped by the CTI profiler. Deterministic ATT&CK mapping turns observed behaviors into readable labels. Correlated CTI signals can support the risk layer, while operators inspect current and historical observations in Grafana.

See [smart honeypot design, recovery status and required safeguards](docs/INTELLIGENT_HONEYPOT.md).

## SOC and threat intelligence

![Current-state and historical observability](diagrams/04-observability.png)

GhostNet separates current-state visibility from durable event history:

| Technology | Responsibility |
|---|---|
| Redis | Current state and distributed events |
| FastAPI | Current risk, posture, health, MFA, CTI, mutation and honeypot aggregates |
| Custom ES Shipper | Collect and persist selected events |
| Elasticsearch | Historical typed records and time-series queries |
| Grafana Infinity | Current REST data |
| Grafana Elasticsearch data source | Historical time-series panels |

Redis Pub/Sub is not a durable event store on its own; the collector complements it with historical indexing. The archived project records a backfill of historical events and successive dashboard revisions reaching 17 panels. This architecture uses Elasticsearch, a custom collector and Grafana — not a conventional ELK installation.

MITRE ATT&CK tags are produced through deterministic mappings over observations. A technique label is not proof that an attack succeeded or that an observed source is a real-world identity.

[Observability and CTI](docs/OBSERVABILITY.md) · [MITRE aggregate evidence](evidence/mitre_aggregates.csv)

## Validation and recorded results

| Archived metric | Recorded outcome |
|---|---:|
| VMs | 4 |
| Agents/components | 19 |
| Grafana panels | 17 |
| Source profiles | 36 |
| Geolocated IPs / countries | 35 / 13 |
| MITRE techniques / tactics / occurrences | 9 / 4 / 26 |
| Mutation decisions | 205 |
| Historical backfill | 296 records over six days |
| SOC API validation | 9/9 reported HTTP 200 |
| Cowrie LLM integration | Design described; exact patch/runtime not verified |

The figures come from archived project documents, not a new runtime verification. The [evidence CSV](evidence/recorded_metrics.csv) gives numeric aggregates and the [validation register](docs/VALIDATION.md) explains their provenance and limits.

## Engineering decisions and security boundaries

| Decision | Rationale |
|---|---|
| Four VM roles | Separate state, decisions, target services and simulated deception |
| Redis event bus | Decouple agents and avoid unnecessary direct dependencies |
| Deterministic risk authority | Produce auditable decisions independent of generated content |
| Combine multiple signal types | Avoid treating anomalies or fingerprints as proof |
| Cost-entropy defensive mutation | Balance adaptability against disruption |
| Isolate Cowrie | Collect observations without access to real assets |
| Combine current and historical SOC views | Separate immediate posture from retrospective analysis |

Required safeguards for a reviewed deployment include isolation and egress control, least privilege, protected management, reliable state reconciliation, and bounded fictional LLM responses. Production efficacy, false-positive rates, MFA enforcement, model resilience and compliance are not established by the available evidence.

[Design decisions](docs/DESIGN_DECISIONS.md) · [Security model](docs/SECURITY.md)

## Documentation

| If you want to… | Start here |
|---|---|
| Understand the Azure infrastructure and VM boundaries | [Architecture](docs/ARCHITECTURE.md) |
| Discover each individual component | [Agent inventory](docs/AGENTS.md) |
| Understand risk scoring, ML and adaptive defense | [Decision engine](docs/DECISION_ENGINE.md) |
| Understand the critical intelligent honeypot | [Cowrie and LLM](docs/INTELLIGENT_HONEYPOT.md) |
| Inspect SOC and threat intelligence flows | [Observability](docs/OBSERVABILITY.md) |
| Understand the trade-offs and risks | [Design rationale](docs/DESIGN_DECISIONS.md) · [Security](docs/SECURITY.md) |
| Evaluate historical results | [Validation](docs/VALIDATION.md) · [Evidence index](evidence/README.md) |
| Identify missing source files | [Source inventory](source-inventory/FILES.md) |

```text
.
├── README.md
├── docs/                 # Infrastructure, agents, detection, deception, SOC
├── diagrams/             # PNG schematics and editable Graphviz sources
├── evidence/             # Recorded aggregate results, with qualifications
└── source-inventory/    # Original artifacts to recover
```

## Author

**Mahdi KAJJAR** · Cybersecurity engineering, EMSI Casablanca

Skills demonstrated: cloud security architecture, distributed systems, ML-assisted detection, defensive deception, threat intelligence, security observability and resilient service design.

The original source, sensitive operational data and cloud credentials are not included. Review ownership and publication permissions before adding original internship-related artifacts.
