# Governance, Open-Standards Pledge, and Non-Capture Policy

## Mission
The Authority Circuit Architecture (ACA) is maintained as an open technical standard for operationalizing transparent, verifiable, accountable public decision systems under the stewardship of **Kapukai Governance Lab**, founded by **Christine Kanoelehua Hillier** (primary copyright holder; **Kihei Light Holdings LLC** designated holding entity upon reinstatement).

## Principles
- Decisions should be observable.
- Authority should be verifiable.
- Remedy should be operational.
- Standards should be openly published.
- Implementations should remain interoperable.
- Anyone may build compatible implementations.

## Irrevocable Open-Standard & Zero-Paywall Pledge
All specifications, JSON schemas, test vectors, evaluators, and protocols (**KAPU**, **KES**, **Authority Cell**, **ACA**) are permanently open under **Apache License 2.0** (see `LICENSE.md`) and **CERN-OHL-P v2** (see `LICENSE-HARDWARE`). Following W3C and IETF open-standards principles, no funder, donor, government agency, or commercial vendor may acquire exclusive rights, place the specification behind a paywall, or charge royalties to implement the standard.

## Mandatory Conformance Invariants
Implementations claiming **Kapukai / ACA Conformance** MUST preserve:
1. **Source-Bound Consent (`KAPU-003`):** Explicit, revocable source consent; silence never manufactures consent.
2. **Five-Variable Identity Blinding (`ACA-015`):** Strip *Role, Name, Classification, Location, and Jurisdiction* metadata prior to review.
3. **4-Node Tetrahedral Unanimity (`ACA-020`):** 4 isolated reviewers under strict 4-of-4 unanimous agreement; splits route to Quarantine.
4. **Demonstrated Competence Telemetry (`KES-030`):** Blind canary fault injection, IRR tracking (Fleiss' κ / Gwet's AC₁), and append-only KES logs.
5. **Verifiable Remedy Closure:** Quarantined records preserve auditable remediation pathways.

## Decision Making
Major changes are proposed through Issues and Pull Requests. The project aims for rough consensus supported by reproducible evidence and deterministic test-vector validation.

## Standards Process
New standards progress through:
- Working Draft
- Public Review
- Candidate Standard
- Stable Standard

Reference implementations and deterministic test vectors (`test-vectors/`) accompany normative releases.
