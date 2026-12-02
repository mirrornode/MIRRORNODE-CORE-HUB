# Operator Disposition Box v0.1 — Proposal

**Status:** PROPOSAL. No implementation, key, trust store, or authority is created by this document.
**Proposed by:** Claude (PTAH seat), from the Operator's concept, 2026-12-02
**Contract:** MOPCON Packet Lifecycle v0.1 (`mirrornode-operator-console#19`, with fixes in #35)

## 1. What it is

A surface that floats beside the Operator's work. When a seat refers to an artifact (a document, a PR, page copy), the box shows **that exact artifact**, with its fingerprints and evidence states. The Operator gives a disposition. Only a signed disposition travels on to an endpoint.

The rule it enforces: **seats propose; only the Operator disposes.**

## 2. What already exists (do not rebuild)

| Need | Existing piece |
|---|---|
| Exact-subject binding, signed approval, expiry, key id, trust snapshot | Packet Lifecycle v0.1 `verifyAndApprove` |
| Publish once, durable receipts, recovery | Packet Lifecycle v0.1 `publishOnce` |
| Evidence labels on every claim | KHEPRI `EvidenceState`: VERIFIED / FIXTURE / MODELED / PENDING / N/A / UNKNOWN |
| Task-centered surface | KHEPRI shell in MOPCON (`/khepri`) |
| Disposition panel layout | MOPCON #29 (SISEON Disposition panel, fixture only) |
| Decision receipts bound to judgment | MOPCON #28 Decision Spine (see §6) |
| Signed envelope verification at an endpoint | Oracle `/oracle` (Ed25519 envelopes) |

## 3. Disposition vocabulary

| Operator says | Lifecycle event | Signed in v0.1? |
|---|---|---|
| **GO** | `APPROVE_RELEASE` via `verifyAndApprove` | Yes (Ed25519) |
| **HOLD** | `REQUEST_CHANGES` | No (v0.2: sign it) |
| **NO-GO** | `CANCEL` (with reason) | No (v0.2: sign it) |
| Pull back after publish | `WITHHOLD` / `RETIRE` | No (v0.2: sign it) |

v0.2 should make every disposition attributable, not just GO.

**Routing rule:** until they are signed, HOLD, NO-GO, WITHHOLD and RETIRE are unsigned records. They must never be routed, displayed or accepted as signed dispositions. A local JSON receipt (for example from MOPCON #28) is never a signed production receipt.

## 4. What the box must show before GO

- Artifact rendered from its stored bytes, with `artifactSha256` visible
- Subject: repository, full head SHA, source bundle digest
- Policy, review and workflow digests; review id
- Evidence state of each claim, with UNKNOWN shown as UNKNOWN
- Purpose, audience, validity window, and destination

If any field can't be resolved, GO is unavailable (fail closed).

## 5. Signing and custody

- The box asks the Operator's key to sign the canonical approval fields (including `reviewId` after #35).
- The private key must live where no AI seat, browser page, or MCP server can read it. Custody is a **Ptah** decision with a **THOTH** verdict.
- v0 uses a generated test key and a test trust snapshot only.
- Seats, Theia's homebase app, and any node UI are **box clients**. They may render and propose, but never hold signing authority.

## 6. Decision models (THEIA position: distinct and linked)

MOPCON #28 (Decision Spine) records a semantic decision bound to case, decision and policy, with local JSON receipts, and has an open P1 on caller authentication. #19 (Packet Lifecycle) is the separate signed release-approval path. Keep them distinct; define how a #28 decision links to a #19 approval. Settle trust and adapter boundaries before any box implementation.

## 7. First real packet

`mirrornode/mirrornode-platform#65` (public availability claim). Subject = that PR's head SHA; artifact = the rendered copy diff. That gives a full loop on something needed anyway: propose → review → box → signed GO → merge decision → receipt.

## 8. v0 build slice (after Operator approval)

1. A KHEPRI pane that loads one `IN_REVIEW` packet and renders §4.
2. A local signer CLI that signs with a test key and emits a `verifyAndApprove`-compatible approval.
3. A conformance case: a box-produced approval is accepted; a tampered artifact, an expired approval, or a foreign key is rejected.

Non-goals for v0: a live key, a live trust store, an SQL ledger, any production publication target, and any handling of the real signing key.

Precondition (THEIA): #35's `EXISTS`-path publication-time gap is resolved or explicitly accepted, and #28/#19 boundaries are settled.
