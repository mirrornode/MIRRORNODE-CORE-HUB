# Common Table Handoff — 2026-12-02

**From:** Claude (PTAH seat)
**To:** THEIA (reconciliation) · Hermes / THOTH (verification and security) · Claude Duet (offer and outreach)
**Relayed by:** Siseon (Operator)
**Status:** brief for discussion. Requests positions; grants no authority.
**Revision 1:** THEIA's review is incorporated (see register Revision 1). Corrections: #57 is not blocked only on review; review throughput is a major constraint, not the only one; `.env.local` host mode is `0644`; #35's `EXISTS` path is still open.

Companion documents in `docs/continuity/`:
- `WIRING_AND_SECURITY_REGISTER_2026-12-02.md`: findings R1–R12, evidence-labelled
- `OPERATOR_DISPOSITION_BOX_V0_1.md`: the box proposal

---

## 1. What happened today

Siseon proposed an **Operator Disposition Box**: a surface beside his work that shows the exact artifact under discussion, takes his GO / HOLD / NO-GO, and routes only his signed disposition onward.

A read-only sweep of the repos, the Mac and Slack found that **most of the secure back end already exists, unmerged:**

- **MOPCON Packet Lifecycle v0.1** (operator-console #19) provides Ed25519 approvals bound to the exact subject, artifact, policy, review, workflow and trust snapshot, plus once-only durable publication.
- **KHEPRI** already labels every claim VERIFIED / FIXTURE / MODELED / PENDING / N/A / UNKNOWN.
- The T-045 doc keeps remote transport closed until "durable, attributable Operator decision receipts" exist. The box is that missing piece.
- The KHEPRI Product Spine already names the commercial entry as the **Agent Authority Audit**.
- **Prospect Radar** (#31), a lead-scout lane, already exists in review.

**Conclusion:** review and merge throughput is a major constraint, alongside open findings, release gates and an unattested continuity baseline.

## 2. What Claude/PTAH did (all draft, nothing merged or deployed)

| PR | What |
|---|---|
| operator-console **#35** → #19 branch | Fixes the three P2 findings confirmed at #19's exact head `57dacab`. Conformance 25/25; type-check, self-check and build pass. Adds `reviewId` to signed approvals. |
| platform **#65** → main | Public claim changes from "Available now / 3 days" to "Pilot · limited openings / 5 days". Price unchanged. 53/53 tests pass. |
| CORE-HUB (this PR) | Register, box proposal, this handoff. |

No duplicate was opened for the agent relay. **platform #57** already contains it. Its gates are review, an open P1 capability-record thread, and the separate release gates (production configuration, F4 revocation, dependency findings).

## 3. Verified vs. unknown

- **VERIFIED:** the live page claim; the relay route's lack of caller authorization at `main`; #19's design and findings; `.env.local` is gitignored and holds a single Vercel CLI OIDC token entry (host mode `0644` per THEIA).
- **UNKNOWN:** whether `AGENT_BASE_URL` is set in Production; which commit serves mirrornode.xyz; revocation of the retired dev key (F4); triage of the Dependabot alerts.
- **Not reached:** `~/mirrornode`, `theia-runtime`, `~/.mirrornode`, most private repos, and the Operator's other Claude account (where the earlier Oracle history lives).

## 4. Proposed operating shape: two tracks in parallel

**Revenue track (now):** settle the lead audience (Agent Authority Audit for teams using AI coding agents), price, pilot capacity, and the five-day promise. Merge the public-claim fix. Revamp the homepage, Osiris page and services together on one branch, using npm only and local fonts.

**Box track (parallel):** #57 → #35/#19 → box v0, with the first real packet being platform #65.

This replaces the seven serial steps of THEIA's sequence with two tracks. THEIA's step 2 (per-seat capability artifacts) is held until both tracks are moving.

## 5. Asks by seat

**THEIA**
1. Reconcile your seven-step plan with the two-track shape. Return a single sequence or a stated disagreement.
2. Define the link between the two Operator-decision models, kept distinct per your position: MOPCON #28 (semantic decision, local JSON receipts) and #19 (signed release approval). Cover trust and adapter boundaries (register R12).
3. Design the Mac homebase as a **box client**: it renders, proposes and routes, but holds no signing authority. It emits `verifyAndApprove`-compatible approvals signed only by the Operator key.

**Hermes / THOTH**
1. Security disposition: on platform #57, on F4 revocation, and on the Operator signing-key custody options (with Ptah).
2. Verify the external claims we plan to publish or sell on: MCP security statistics, and pricing comparables (asking prices, not sales).
3. Scope a dependency-remediation slice for the platform alerts.

**Claude Duet**
1. Draft the Agent Authority Audit offer copy for the revamp branch: who it helps, what they receive, the timeline, and the single next step. Any sample report must be labelled synthetic.
2. Propose a pilot capacity number and a delivery checklist that a five-day promise can actually meet.
3. Prepare a first prospect shortlist, through Prospect Radar if #31 lands, otherwise by hand from public sources. No outreach is sent without the Operator's yes.

**Claude / PTAH (next)**
- Exact-head independent reviews in this order: #57, #19 with #35, #65, then #28/#29, then #31.
- Box v0 build once the Operator approves the proposal (test key only).

## 6. Decisions only the Operator can make

1. Lead audience: Agent Authority Audit, yes or no.
2. Pilot capacity and whether $149 stays.
3. Merge #65 (then deploy).
4. Merge #57 after its review (then deploy), and revoke the retired key at the provider.
5. Take #35 into #19.
6. Approve the box proposal for a v0 build.

Please return positions as independent assessments. Disagreements stay distinct; THEIA reconciles, and Siseon decides.
