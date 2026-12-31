# Azure architecture

## Infrastructure

The available documentation describes a four-VM Azure Ubuntu lab using VNet segmentation, NSGs and a stable management subnet. Archived size summary: three Standard_B2ms and one B1ms. The exact SKU-to-VM association was not retrieved, so none is asserted. The deployment region is described as Denmark East in technical notes; subscription details, IPs and access rules are omitted from this public case study.

| VM | Compute and software role | Trust boundary |
|---|---|---|
| VM1 / Brain | Redis, Python agents, Risk Engine/FastAPI, ML, CTI, Elasticsearch, Grafana | Central state/decision plane; restricted management access |
| VM2 / Defense | Mutation Controller, Adaptive Deception, Health Reporter | Control and recommendation plane; does not expose business data |
| VM3 / Target | Protected lab services, sensors, local mutation and redirection | Experimental data plane; separates decoy activity from management |
| VM4 / Honeypot | Cowrie and Honeypot Agent; associated LLM-assisted deception design | Isolated lab deception plane, synthetic data only; no real service secrets |

The four roles were distributed to preserve separation between collection, centralized reasoning, local enforcement and deception. The management network is intended to remain stable when the decoy surface changes. The real cloud topology was not re-exported; diagrams show logical relationships, not NSG or route rules.

## Data flows

- Sensors submit structured signals to the Redis bus on VM1.
- Risk Engine correlates and updates risk state (single writer for the risk score).
- Decision agents consume the state and publish bounded defense/deception decisions.
- Local defense components operate on the target/decoy plane.
- The isolated honeypot produces interaction telemetry. Profiling normalizes it into CTI.
- FastAPI exposes current aggregates; the custom shipper persists selected events in Elasticsearch; Grafana consumes both.

See [architecture diagram](../diagrams/01-azure-architecture.png) and [decision flow](../diagrams/02-decision-loop.png).
