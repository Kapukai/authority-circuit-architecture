# Kapukai Governance Lab: Deterministic Institutional Verification, Source-Bound Consent, and the 4-Node Tetrahedral Authority Architecture

**Version:** 0.4-DRAFT | **Architect:** Christine Kanoelehua Hillier | **Steward:** Kapukai Governance Lab (kapukai.org)
**Licenses:** Apache License 2.0 (Software/Specs) & CERN-OHL-P v2 (Hardware)

## Abstract
This paper specifies a deterministic, fail-closed governance control plane uniting four modular layers: **ACA** (Identity-Blinded Intake), **Authority Cell** (Isolated 4-Node Tetrahedral Verification), **KES** (Cryptographic Evidence & State Binding), and **KAPU** (Human-Protection Kernel & Quarantine). Anchoring authority in revocable **Source-Bound Consent**, stripping five routing variables (*Role, Name, Classification, Location, Jurisdiction*), enforcing **4-of-4 unanimous verification**, and governing reviewers via a closed-loop **Demonstrated Competence Control Loop** eliminates forced consent and prevents institutional capture.

## 1. Problem Statement & Five Control Variables
Unstructured institutions collapse into an identity-driven social layer exploiting five variables:
1. **Role Identity:** Official immunity & selective screening (*NorCal Tea Party Patriots v. IRS*, 2017).
2. **Name Identity:** Misbound warrants & biometric records (*Rogan v. Los Angeles*, 1987; *Williams v. Detroit*, 2024).
3. **Classification Identity:** Unverified status labels (*Diaz Ortiz v. Garland*, 2022; *Zynda v. Arwood*, 93% MiDAS error rate).
4. **Location Routing:** Geographic service diversion & zoning abuse (*Kennedy v. City of Zanesville*, 2008).
5. **Jurisdiction Routing:** Forum shopping & in-house agency tribunals (*SEC v. Jarkesy*, 2024; *Axon v. FTC*, 2023).

## 2. Core Invariant: Source-Bound Consent (`KAPU-003`)
Authority originates solely from explicit, scoped, revocable consent of the sovereign human source. Silence, administrative delay, or unverified labels MUST NOT manufacture consent.

## 3. Mathematical Foundations: 4-Node Tetrahedral Gate (`ACA-020`)
* **BFT Lower Bound (`n = 3f + 1`):** Lamport, Shostak, & Pease (1982) prove **n = 4** is the minimum to tolerate f = 1 faulty node.
* **Self-Dual 3D Simplex:** Four equidistant vertices form a regular tetrahedron (sp3 diamond lattice vs. 2D planar sp2 graphene), eliminating hierarchy.
* **Empirical IRR & Unanimity:** Bootstrapping studies (Snell, 2015, *PLOS ONE*) show Fleiss kappa variance stabilizes at **4-5 reviewers**. Requiring **4-of-4 unanimity** on binary checks drops false-positive risk to `0.01%` at `p=0.90` (`<1 in 1,000,000` at `p=0.97`), routing any split (`3-1` or `2-2`) to KAPU Quarantine.

## 4. Control Stack & Demonstrated Competence Loop (`KES-030`)
* **04. ACA (`ACA-015`):** Verifies consent and strips *Role, Name, Classification, Location, Jurisdiction*.
* **03. Authority Cell (`ACA-020`):** 4 isolated reviewers commit independent binary assertion hashes.
* **02. KES (`KES-030`):** Append-only ledger running **Sense (Canary Fault Injection) -> Visualize (Fleiss kappa / Gwet AC1) -> Immutable Memory -> Feedback/Recalibrate**.
* **01. KAPU (`KAPU-003`):** Fail-closed Quarantine halting action on splits and enforcing 7-point Remedy Closure.

## 5. Anti-Capture Licensing
Software and specs are permanently open under **Apache 2.0**; hardware under **CERN-OHL-P v2**; zero paywalls under W3C/IETF open-standards rules.
