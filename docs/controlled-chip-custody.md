# Controlled-chip custody and release
Reference architecture v1.0 • Design specification • Applies to sales and leases

## Assurance objective
For every in-scope movement, an independent reviewer should be able to reconstruct which hardware moved, the permitted end user and site, what was actually observed, and who authorized each consequential decision. The system must expose missing evidence and support a wrongfully identified party in correcting the record. Its boundary extends from enrollment through verified retirement, including maintenance, replacement, transit and changes of operator. A change of title alone never closes a custody case.

## Architecture and control boundaries

| Component | Responsibility | Independent check |
|---|---|---|
| Asset registry | Enroll accelerators and chassis separately. Record serials, available hardware-backed identifiers, parent-child relationships and replacement history. | A separate inventory team compares physical samples with the registry in both directions. Unknown stock opens a case. |
| Compliance authority | Version the classification, applicable restrictions, license or other authorization, quantity, dates, site, end user and permitted use. Record source documents, signer and effective interval. | Qualified review resolves ambiguity. Business staff cannot issue legal clearance. |
| Release service | Evaluate the exact shipment manifest against current policy, authorization and open holds. Produce a short-lived, single-use dispatch permit bound to manifest and site. | The warehouse validates and consumes the permit at handoff. A shipper cannot issue its own permit. |
| Custody participants | Dispatch clerk, carrier and receiving site sign separate statements describing what each observed. Site receipt identifies installed units or records unopened packaging as such. | Reconcile receipts with periodic independent physical inventory and risk-based inspections. A network address alone cannot establish location or operator. |
| Independent evidence custodian | Retain signed events, source evidence, policy versions and periodic externally witnessed log checkpoints under separate administrative and key control. | An auditor can independently verify signatures, sequence continuity, inclusion and source availability. Test retrieval and restoration. |
| Case and remedy service | Route exceptions to a named reviewer with a deadline, escalation and documented disposition. Provide a channel outside vendor management to submit evidence or contest identity. | Independent second review for contested findings and overrides. Record reviewer conflicts, appeals and downstream corrections. |

## Decision logic
1. **Before dispatch.** Require enrolled and available units, validated recipient authority, an affirmative and current legal basis, manifest match, sufficient unreserved entitlement, functioning audit capture and no applicable hold. Unknown or conflicting inputs create a hold. In one transaction reserve units and authorized quantity, pin policy and evidence versions, and queue the signed decision for durable delivery. Reject duplicate requests with different content. Return the original result for identical retries.
2. **At the physical gate.** Confirm the evidence custodian acknowledged the release decision. Recheck expiry, revocation, holds and manifest. Atomically consume the permit once. If systems go offline before validation, hold the physical release. If a crash occurs after permit consumption, mark dispatch unconfirmed and reconcile with physical evidence before reissuing anything.
3. **After dispatch.** Track custody separately from legal authorization. Valid states include awaiting receipt, carrier delivery reported, site custody verified as of observation time, custody unresolved, and retirement verified. Every expectation has a due time and case owner. A late receipt appends evidence and triggers reassessment. No timeout automatically presumes diversion or guilt.
4. **At every change.** Reauthorize covered changes in site, use, recipient or configuration before the next controlled release. A replacement accelerator inherits no prior serial's evidence. Preserve removal, installation and return records. Time-limit the validity of prior observations. An overdue inspection creates uncertainty; it does not rewrite history.
5. **On exception.** Scope a hold to affected units, authorization or shipments with a documented dependency. Require independent approvals for operational exceptions, with scope, expiry, reason and evidence. No internal override can supply a missing legal authorization. Restoring service or changing a rule never silently clears a hold.

## Minimum event and evidence contract
Each event carries a unique ID, asset and transfer IDs, event type, observation time and time uncertainty, ingestion time, source, signing credential and role, signer-organization affiliation at the time, claimed fact, observation method, evidence reference and digest, policy version, decision, reason, and related or superseded event IDs. Separate reported identity from verified identity and signing credential from human attribution. Link raw inputs to derived findings. Preserve the exact warning text, delivery and acknowledgement events separately. A click alone cannot prove understanding.

Store source evidence encrypted with retention and legal-hold controls. Use signed, append-only events, locked retention and externally witnessed checkpoints. Log key enrollment, revocation, log outages, access, deletion after retention, software releases, policy changes and administrator actions. Separate evidence access from signing and release authority. Log collection should minimize personal information; restrict precise site and identity details to authorized reviewers. Provide redacted evidence extracts for affected parties with a means to challenge them. No public ledger of identities or locations is required.

## Failure tests for implementation acceptance

| Injected condition | Required observable result |
|---|---|
| Carrier scans crate; receiver never inspects contents | Carrier delivery recorded; unit custody unresolved; overdue case escalates. |
| Two dispatches race for one unit or the final licensed quantity | At most one reservation and one consumable permit. |
| Authorization revoked after permit issuance | Gate rejects dispatch. Preserve issuance and later rejection. |
| Unregistered board is found inside a registered chassis | Discrepancy at board level; chassis identity cannot clear it. |
| Tracker offline or a site address disagrees with physical inspection | Preserve both observations and their times; require corroboration. |
| Administrator alters an earlier decision or suppresses an alert | Independent checkpoint or missing expected receipt exposes inconsistency within a configured audit interval. Independently test that escalation actually arrives. |
| Executive asks to release on expired authorization | Hold persists; record request, authority, response and any attempted policy change. |
| Account holder disputes a signature after credential theft | Preserve signature and revocation timeline; reopen attribution and independently assess corroboration. |
| Wrong recipient is named and supplies contrary evidence | Independent review appends disposition; downstream systems acknowledge correction. |
| Dispatch bypasses the electronic gate entirely | Independent floor-to-register count and inventory variance trigger investigation. Detection is bounded by inspection coverage and timing. |
| Vendor and receiver copy a common false source | Shared provenance is visible; copied statements do not count as independent corroboration. |
| Evidence service loses connectivity | New releases wait; physical custody and evidence recovery are reconciled before operation resumes. |

## Verification and operating limits
Before pilot use, assign named owners, backup reviewers, inspection coverage, retention periods, maximum receipt delays and escalation deadlines by route and risk. Exercise every failure case with synthetic inventory, including restoration from backup and delivery of a corrected finding. Measure unauthorized test releases, duplicate permits, unmatched physical inventory, time to detect missing events, incorrect holds, correction propagation and successful independent reconstruction. Require zero unauthorized releases in the defined acceptance suite. This is a bounded test result, never a claim of zero real-world risk.

For independent review, export a signed manifest covering the original evidence, custody events, policy snapshots, approvals, warnings, overrides, gaps and contrary evidence, with signature-verification material and redaction history. An auditor should reproduce the historical decision using its original inputs, then separately assess whether those inputs were accurate and legally sufficient.

The design depends on trustworthy enrollment, genuinely independent observers, functioning physical controls and access to inspection sites. Collusion across all observers, compromised roots of trust, inaccessible premises and undetected off-system movements remain residual risks. Export counsel must validate policy for the actual item, destination, end user and dates. Criminal referral and charging are human decisions under applicable law. This specification makes no factual finding about any company or individual.

Design references: [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), particularly AC-5, AU-5, AU-9, AU-10 and CM-8. [50 U.S.C. § 4819](https://uscode.house.gov/usc/t50/s4819/) addresses prohibited conduct and penalties. The controls above are design recommendations.
