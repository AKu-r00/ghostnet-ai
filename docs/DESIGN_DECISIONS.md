# Design decisions and engineering trade-offs

| Problem | Project design | Trade-off / remaining validation |
|---|---|---|
| Distributed sensors should not depend on one another directly | Shared event bus and central state | Pub/Sub is not intrinsically a durable queue; history collector supplements it |
| Weak observations may be noisy | Fuse behavioral, ML, passive fingerprint and deception evidence | Needs independent calibration against relevant datasets |
| Generative output is probabilistic | Deterministic risk authority remains separate from synthetic content generation | Guardrails for model output still require verification |
| Defense changes may cause disruption | Cost-entropy evaluation and stable management boundaries | Archived decisions only establish decoy-port rotation |
| Deception telemetry should improve analysis | Normalize observations into CTI and deterministic ATT&CK categories | Mapping is evidence about observed behavior, not proof of successful execution |
| Simulated interaction can be richer than a static lure | Cowrie and an Azure OpenAI-assisted design | Exact protocol-layer patch is missing; simulated output must never confer real infrastructure access |
| A dashboard should show both now and before | Combine API current state and Elasticsearch history | Collector coverage and failure detection need validation |
| Health failures may silently weaken visibility | Health reporters and bounded recovery | Restarts, state reconciliation and failure scenarios require stronger reproduction evidence |

## Reading one defensive event

A sensor's observation becomes structured evidence. The Risk Engine aggregates it with context rather than accepting any single signal as truth. A deterministic policy determines the appropriate defensive posture; the synthetic deception plane provides additional observations without giving the language model decision authority. The operator can then inspect both current aggregates and the historical record.

## Boundaries

These are design choices reported in a lab prototype. They require source recovery, permission review and independent evaluation before any runtime release. Read [security boundaries](SECURITY.md), [smart honeypot](INTELLIGENT_HONEYPOT.md), and [validation](VALIDATION.md).
