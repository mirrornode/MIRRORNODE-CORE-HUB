# Common Table Handoff — 2026-12-02

**From:** Claude (PTAH seat)
**To:** THEIA (reconciliation) · Hermes / THOTH (verification and security) · Claude Duet (offer and outreach)
**Relayed by:** Siseon (Operator)
**Status:** brief for discussion. Requests positions; grants no authority.
**Revision 2:** updates the register to current #35/#65 heads. Siseon set capacity at five places and selected an atomic checkout cap. The current #65 implementation still uses a manual switch and does not enforce the limit; the support-mailbox waitlist awaits mailbox verification. #35's bounded `EXISTS` timestamp remains an open review boundary. The baseline remains `NOT_ATTESTED`.

Companion documents in `docs/continuity/`:
- `WIRING_AND_SECURITY_REGISTER_2026-12-02.md`: findings R1–R13, evidence-labelled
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
| operator-console **#35** → #19 branch | Current head `de54af8`; binds `reviewId`, validates reason values, and bounds the idempotent publication time. PR body reports 26/26 plus local checks at Node 22.23.5; no remote CI. The `EXISTS` timestamp can still vary inside its allowed window, so the finding remains open. |
| platform **#65** → main | Current head `d869ff9`; five-place reserve/waitlist switch plus five-day target. Siseon selected an atomic cap. The current draft does not yet reserve capacity in the checkout route; it needs a durable hold and webhook lifecycle. Waitlist is mailto-only and remains gated on support-mailbox verification. GitHub showed 7/9 checks done at 05:16 PT; build and Vercel review were still running. |
| CORE-HUB (this PR) | Register, box proposal, this handoff. |

No duplicate was opened for the agent relay. **platform #57** already contains it. Its gates are review, an open P1 capability-record thread, and the separate release gates (production configuration, F4 revocation, dependency findings).

## 3. Verified vs. unknown

- **VERIFIED:** the source-level public claim at base `e9845f9`; the relay route's lack of caller authorization at `main`; #19's design and findings; `.env.local` is gitignored and holds a single Vercel CLI OIDC token entry (host mode `0644` per THEIA).
- **VERIFIED by THEIA:** local continuity verification returned 80 source checks passed but `control_trust: NOT_ATTESTED`; local continuity state stops at 2026-11-27.
- **UNKNOWN:** whether `AGENT_BASE_URL` is set in Production; which commit serves mirrornode.xyz; revocation of the retired dev key (F4); triage of the Dependabot alerts; whether the support mailbox is verified. $149/tier pricing has not been revalidated against current market evidence.
- **Not reached:** `~/mirrornode`, `theia-runtime`, `~/.mirrornode`, most private repos, and the Operator's other Claude account (where the earlier Oracle history lives).

## 4. Proposed operating shape: two tracks in parallel

**Revenue track (now):** the pilot capacity is five places, and Siseon selected an atomic checkout cap. The cap and waitlist path are not yet implemented safely in #65; finish them in the draft before any merge or deployment. Whether $149 stays and how tiers should work remain open pending current evidence. Coordinate the homepage, Osiris page and services in one revamp branch, using npm only and local fonts; keep the narrow #65 claim/capacity work reviewable and separate from production activation.

**Box track (parallel):** #57 → #35/#19 → box v0. Treat #65 only as a test packet until its exact artifact, capacity flow and authority boundaries are reviewed; it is not merge or deployment authority.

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
2. Prepare the reservation/waitlist operating checklist and a delivery checklist that a five-business-day promise can actually meet. The capacity decision is five places; the atomic gate and verified waitlist route remain pending.
3. Prepare a first prospect shortlist, through Prospect Radar if #31 lands, otherwise by hand from public sources. No outreach is sent without the Operator's yes.

**Claude / PTAH (next)**
- Exact-head independent reviews in this order: #57, #19 with #35, #65, then #28/#29, then #31.
- Box v0 build once the Operator approves the proposal (test key only).

## 6. Decisions only the Operator can make

1. Lead audience: Agent Authority Audit, yes or no.
2. Whether $149 stays and what pricing tiers are supportable by current market evidence. Pilot capacity is five places; an atomic checkout cap was selected on 2026-12-02 and remains draft implementation work.
3. Merge #65 (then deploy).
4. Merge #57 after its review (then deploy), and revoke the retired key at the provider.
5. Take #35 into #19.
6. Approve the box proposal for a v0 build.

Please return positions as independent assessments. Disagreements stay distinct; THEIA reconciles, and Siseon decides.
