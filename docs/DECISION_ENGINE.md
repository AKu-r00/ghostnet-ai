# Deterministic risk, ML and moving target defense

## Risk Engine

The architecture uses a single-writer scoring component. Sensors submit event types and confidence; a deterministic weighted aggregation maps evidence to a bounded global and per-source risk state. Trusted signals can reduce risk rather than every signal increasing it. Decay helps prevent a transient event from permanently locking the lab into an elevated posture.

Conceptually:

```text
bounded risk = clamp(previous risk + weighted evidence - decay)
```

The private configuration's exact response weights and cutoffs are not reproduced in the public artifact. Their original implementation must be verified before adapting the defense to another environment.

## Isolation Forest and behavior

Isolation Forest is an unsupervised anomaly-detection method. The prior project notes describe a synthetic normal-traffic bootstrap, periodic features based on connection volume, unique sources/ports and failure rates, and a prediction signal combined with other evidence. The exact training routine, a held-out evaluation set, precision and recall were not recovered. Do not label this "verified zero-day detection."

Behavioral V1 parses authentication-event patterns. An enriched UEBA variant with Haversine/impossible travel, per-user contextual baselines, geolocation cache and Trip Mode is documented but no complete source was recovered. It remains a reported extension, not a reproduced feature.

## Passive fingerprinting

Zeek-derived JA3 provides a TLS client fingerprint. It can support correlation across observed network sources; it is not a unique or immutable attacker identity. Shared clients and deliberately altered TLS behavior limit attribution confidence. Correlation requires supporting telemetry.

## Adaptive Cost-Entropy Mutation

The Mutation Controller evaluates cost, defensive benefit and entropy of the changing decoy surface. It aims to avoid unnecessary repeated changes and reduce the value of stale reconnaissance. The Mutation Executor applies selected changes in the local decoy plane while the management network stays stable.

The prior notes distinguish **deception** (placing believable synthetic traps) from **MTD** (changing the decoy surface). The 205 archived decisions are reported to contain decoy-port rotation only; other described changes are not backed by the available decision history. The design is inspired by game-theoretic trade-offs; no formal equilibrium proof was provided.

**LLMs are not used to decide critical risk or grant infrastructure authority.** Their documented role is generating synthetic deception content, with deterministic controls responsible for policy.
