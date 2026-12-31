# Critical component: Cowrie and AI-assisted cyber deception

The project is not just an Isolation Forest detector. Its distinguishing architecture is the closed defensive feedback loop between detection, adaptive deception, an isolated honeypot and CTI.

![Logical honeypot design](../diagrams/03-intelligent-honeypot.png)

## Three deception layers

| Layer | Role |
|---|---|
| Static honeytokens | Synthetic files or other bait with no expected legitimate use; access produces a high-signal event. |
| Adaptive deception | Strategy agent selects depth/type of synthetic lure from an observed risk/profile. LLM-assisted content generation is reported. |
| Interactive Cowrie honeypot | Simulated SSH environment that observes interactions and emits telemetry, without access to actual protected data. |

## Cowrie + Azure OpenAI

The prior technical documents describe a hybrid design:
- Cowrie maintains the simulated session and standard local responses.
- Azure OpenAI is intended to enrich synthetic responses/content when local simulation is insufficient.
- The notes mention an integration in Cowrie's protocol layer, but record that the actual patch was not fully recovered.
- Activity is normalized by the Honeypot Agent and profiled as CTI; deterministic mappings generate ATT&CK tags; signals return to the Risk Engine.

This is **not** a remote execution environment controlled by an LLM. The public design makes no claim that the LLM can issue actual commands or access a real shell.

## Security-critical boundary

A honeypot's interaction content is untrusted input. The proposed public boundary for the LLM-assisted layer is to constrain it to simulated outputs and synthetic data: no tools, no host command execution, no real credentials, no arbitrary outbound requests, no unrestricted access to Redis or production services. Treat model output as untrusted display data. Apply rate limits, budget controls and an allowlist of safe fictional response types; return local fallback responses if the model fails or produces invalid content.

These constraints are **recommended safeguards for a reviewed deployment**; the supplied documents do not prove that each was implemented. Never treat a lure's apparent interaction with a shell as authorization to run real commands.

## Evidence status

- Cowrie and the Honeypot Agent: documented as part of the architecture; CTI counts and MITRE mapping reported.
- Azure OpenAI content generation inside Adaptive Deception: documented.
- Cowrie protocol-layer integration: described as a partial or missing artifact; not reproduced or verified from code.
- Exact LLM model versions, failure modes, latency, prompt-injection resistance and deployment safety: not verified.

Recover the original patch from the isolated VM and review it before publishing or executing it. Raw visitor credentials and session commands are excluded from the portfolio. This document deliberately provides no operational manipulation or traffic-redirection commands.
