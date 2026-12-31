# Security-critical design and release boundaries

## Defensive controls documented

- Stable management plane, separated from the changed decoy surface.
- Azure NSG restrictions for administration.
- VM4 isolation; no real business data in deception assets.
- Risk Engine as deterministic source of truth for policy decisions.
- Controlled mutation to avoid repeated unnecessary changes.
- Management traffic exclusion from defensive redirection; stateful rule bookkeeping.
- Reversible risk and defensive action design.
- Service health, bounded recovery, and operator review of failures.

## Known caveats and residual risks

- Privileged firewall changes and distributed state need reliable reconciliation. The archive reports a mismatch between the controller's remembered state and externally modified firewall rules.
- A transparent redirect mechanism is a defensive concept; do not deploy it on networks outside your authorization.
- An isolated honeypot is not a security boundary simply because it is called isolated; enforce egress restriction, access controls and separation from production and management resources.
- A generative deception component introduces privacy, prompt-injection, cost and output-integrity concerns. See [honeypot boundaries](INTELLIGENT_HONEYPOT.md).
- Behavioral baselines, fingerprint correlation and risk scoring need independent validation.
- Adaptive MFA is an experimental policy signal; actual authenticators and production integration are unverified.
- An API returning an empty list on error can mask partial failure; service health and failure reporting matter.
- Archived numbers do not establish production performance, a measured false-positive rate, PCI DSS compliance or production readiness.

## Publication boundary

The public package is intentionally a defensive architectural case study. Keep original private transcripts, live cloud addresses/NSG rules, detailed privileged rule configuration, API secrets, raw access credentials, raw commands and raw visitor data outside GitHub. Review source ownership and employer permission for internship-related material before publishing. No cloud migration, live deployment or configuration modification was performed for this package.
