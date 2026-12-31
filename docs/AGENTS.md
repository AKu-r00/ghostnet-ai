# Agent and component inventory

The technical notes report 19 agents/components across four VM roles. This table reconciles the 11 documented VM1 names with the explicitly mapped VM2–VM4 components; it is an architectural inventory, not a running-process census.

| VM | Agent/component | Responsibility | Evidence status |
|---|---|---|---|
| Brain | Risk Engine | Weighted global and per-source scores; state ownership, API | Complete code described in prior archive; current code not attached |
| Brain | Prediction Agent | Isolation Forest, network-window feature analysis | Code described; exact training implementation not independently reviewed |
| Brain | Behavioral Agent | Auth-log parsing and baseline analysis | V1 described; enriched UEBA not recovered |
| Brain | Fingerprinting Agent | Passive TLS JA3 correlation via Zeek | Code described |
| Brain | Attacker Profiler | CTI profile aggregation | Code described |
| Brain | Adaptive MFA | Experimental risk-linked authentication policy | Code described; real MFA enforcement not established |
| Brain | Global Score Agent | Overall posture from threat and health | Code described |
| Brain | Self-Healing Agent | Service health and bounded recovery | Code described |
| Brain | Audit PRO | Report generation / CTI narration | Partial or absent in available archive |
| Brain | Zeek | Network telemetry source | Configuration not recovered |
| Brain | ES Shipper | Custom event collection for Elasticsearch | Deployment reported; source not attached |
| Defense | Mutation Controller | Cost/benefit/entropy decisions | Code described |
| Defense | Adaptive Deception | Adaptive lure strategy; synthetic content generation | Code described |
| Defense | Health Reporter (VM2) | Service health telemetry | Partial or absent |
| Target | Mutation Executor | Apply approved decoy changes locally | Code described |
| Target | Deception Agent | Honeytoken observations | Partial fragment described |
| Target | Redirect Agent | Controlled movement of suspicious lab traffic into isolated deception | Code described; current config not attached |
| Target | Health Reporter (VM3) | Target service health telemetry | Partial or absent |
| Honeypot | Honeypot Agent | Normalize Cowrie interaction telemetry | Code described |

Cowrie itself is a service on VM4. Its LLM integration/patch is documented as a separate critical component; do not count it as a verified twentieth custom agent. A Response Agent was mentioned in the private inventory but was partial/absent and not reliably mapped.

Infrastructure services such as Redis, Elasticsearch and Grafana support the agents but are not counted as separate custom AI agents.
