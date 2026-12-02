# Wiring and Security Register — 2026-12-02

**Prepared by:** Claude (PTAH seat), under Operator-granted operational discretion, 2026-12-02
**Status:** working register. Records observations and prepared fixes. It grants no authority and clears no gate.
**Evidence labels:** VERIFIED (observed directly today) · REPORTED (stated by another seat or document, not re-observed) · UNKNOWN (could not be established)

Every fix below is a draft PR or a recommendation. Nothing was merged, deployed, revoked, or reconfigured.

**Revision 2 (2026-12-02, after Siseon's capacity disposition and exact-head reconciliation):** updates R1 and R5 to current draft heads, records the five-place decision, and distinguishes draft code from an enforced capacity gate. R13 is verified as a local verifier result, while the baseline remains unattested.

---

## Summary

| ID | Item | State | Prepared fix | Needs |
|---|---|---|---|---|
| R1 | Public availability claim and five-place pilot capacity | VERIFIED at draft head; atomic enforcement incomplete | platform **#65** (draft) | Complete cap and waitlist path; independent review; separate merge/deploy decision |
| R2 | Public `/api/agent` relay and event route lack caller authorization | VERIFIED (code at `main`) | platform **#57** (existing, open since Oct) | Review, open P1 capability-record thread, release gates (R3, R4, production config), then Operator merge |
| R3 | Retired development key: provider-side revocation (F4) | UNKNOWN | none (provider action) | Operator revokes at provider; THOTH records disposition |
| R4 | Dependency vulnerabilities on platform default branch | REPORTED | none yet | Separate reviewed remediation slice |
| R5 | Packet Lifecycle v0.1 (MOPCON #19) exact-head findings | VERIFIED | operator-console **#35** (draft → #19 branch) | Operator decision on #35 and #19 |
| R6 | Mac checkout of lifecycle branch is stale | VERIFIED | none (local) | `git fetch` before running locally |
| R7 | `.env.local` in nested platform copy inside `~/mirrornode-operator-console` | Host mode reported 0644 (THEIA) | none | Operator `chmod 600`; optional cleanup |
| R8 | Large review/merge backlog | VERIFIED counts | review lane (below) | Operator priority order |
| R9 | Which commit serves mirrornode.xyz | UNKNOWN | none | Check Vercel dashboard |
| R10 | Dual npm + pnpm lockfiles in platform | REPORTED (THEIA) | none yet | Pick npm; remove pnpm lock in a reviewed slice |
| R11 | Operator signing-key custody | Open decision | none | Ptah key authority + THOTH verdict |
| R12 | Two Operator-decision models | VERIFIED (both exist) | none yet | Keep distinct and linked (THEIA); trust/adapter boundaries |
| R13 | Continuity baseline not attested | REPORTED (THEIA) | none | Reconcile continuity to current heads |

---

## Detail

### R1 — Public offer and five-place pilot capacity
- **Base-source claim:** the main branch at base `e9845f9` shows Osiris Audit v1 as “Available now,” with a three-business-day target. Gate B (controlled purchase and fulfillment rehearsal) remains unconfirmed; the five-business-day promise is the prepared commercial target.
- **Operator disposition (2026-12-02):** five pilot places; use an atomic checkout cap. Use the support-mailbox route for the waitlist only after that mailbox is verified. This selects a design direction; it does not authorize production changes.
- **Current draft:** platform **#65**, head `d869ff9f5907e5388e0dc45f072b12e329c29586`, open/draft, base `e9845f9`. Price remains displayed as $149; current pricing/tier research and the decision whether $149 stays are still open.
- **Verified implementation gap at this head:** `lib/osiris-audit/pilot.ts` has a source-configured count of five and a `reserving | waitlist` switch, but `app/api/checkout/route.ts` creates a Stripe session without atomically claiming or checking a slot. The page's claim that checkout “reserves one” is not yet true. The current code depends on a manual switch after the fifth sale and cannot prevent overlapping or additional checkout sessions. Waitlist mode is a `mailto` link, with an empty default address; it is not a recorded queue. The UI fails closed when that address is empty.
- **Required draft work:** durable transactional reservation of one of five places, a bounded unpaid hold tied to Stripe session expiry, idempotent completion/release handling in the signed webhook, and a waitlist handoff gated on mailbox verification. Do not run the migration or deploy it under this draft.
- **Checks:** the PR body reports 57/57 local tests plus lint, type-check and build on Node 22.23.5; these results were not independently rerun here, and the repo declares Node 20.x. At 2026-12-02 05:16 PT, GitHub showed 7/9 check-runs successful; `ci/build` and `Vercel Agent Review` were still in progress. No merge or deployment occurred.

### R2 — Unauthenticated agent relay
- **Observed at `main` (`e9845f9`):** `app/api/agent/route.ts` forwards any validated `{agent, prompt}` body to `AGENT_BASE_URL/agent` with no caller authentication.
- **Exposure:** depends on whether `AGENT_BASE_URL` is set in Production. **UNKNOWN**: listing project env vars returned 403 for the Vercel connector.
- **Existing fix:** `#57` "Contain public integration routes…" returns bounded 503s without forwarding, removes public event submission, rejects the retired dev key at startup, and uses byte-based constant-time bearer comparison. Head `3fec902`, mergeable state `blocked` (needs a qualifying review).
- **Correction:** #57 is **not** blocked only on review. It also carries an open P1 thread asking for a CORE-HUB record of the capability removal (draft CORE-HUB #65), and release gates remain separate: production configuration, F4 revocation (R3) and dependency findings (R4).
- **Recommendation:** treat #57 as the highest-priority review, with its P1 thread and release gates in scope. No duplicate PR was opened.

### R3 — Retired key revocation
- #57 records historical credential revocation (F4) as UNKNOWN/open. Rejecting the key in code does not revoke it at the provider.
- **Action:** the Operator rotates or revokes it at the provider, then THOTH records the disposition. Do not paste the value anywhere.

### R4 — Dependencies
- The Oct 6 note in #57 reports a default-branch Dependabot snapshot of 52 alerts (7 critical, 23 high, 21 moderate, 1 low). GitHub still flagged Dependabot alerts on push today. They are untriaged.
- **Recommendation:** one separate, reviewed remediation slice, so it can't silently alter authority-boundary PRs.

### R5 — Packet Lifecycle v0.1 (`mirrornode-operator-console#19`)
- **Exact #19 head reviewed:** `57dacab0575cc14e7d44a9e22d23d2e7d04a621c`. Its PR description still lists an older head; use the live head field. Remote validation passed at this head.
- **Confirmed findings at that head:** (1) `review.id` was not bound into signed approval; (2) durable `publishedAt` was not bound to finalization time; (3) receipt `reason` retained a caller-mutable value.
- **Prepared #35:** open/draft on the #19 branch at `de54af8490e1aae095aedd63a20875dc9b9d9af7`. It binds `reviewId`, validates reason values, binds publication time on fresh finalization, and bounds the timestamp on the idempotent `EXISTS` path.
- **Residual boundary:** on `EXISTS`, an adapter can still substitute another publication time inside the allowed window. The PR keeps this open pending reviewer acceptance or durable-adapter evidence (provider work in #21).
- **Validation:** #35's PR body reports 26/26 conformance cases, mutation check, type-check, MOPCON self-check, build and clean diff at Node 22.23.5. These are local claims, not independently rerun here. There are no remote CI runs for this head; its workflow is configured for PRs to `main`.
- **Review state:** #19 has 32 review threads total, including three current unresolved findings at the reviewed head. #35 is not an approval of #19; separate independent review and Operator decisions remain required.

### R6 — Stale local checkout
- `~/mirrornode-operator-console` is on `feat/mopcon-packet-lifecycle-v0-1` at `a017b30` (7 tests). The remote head is `57dacab` (22 tests). Anyone running locally sees an older engine.

### R7 — `.env.local`
- Path: `~/mirrornode-operator-console/mirrornode-platform/.env.local`, inside a nested, separate git checkout of the platform repo.
- Gitignored (`.env*`) and untracked. **Mode correction:** read through the session's VM mount, it showed `600`. THEIA, reading on the host, observed `0644`. The host value is authoritative, so treat it as `0644`. It holds a single `VERCEL_OIDC_TOKEN` written by the Vercel CLI on Aug 29. Only key names were read, never values.
- Recommend the Operator run `chmod 600` on it (a permission change, so explicitly his). The nested duplicate checkout is itself a source of confusion; recommend moving it out of the MOPCON folder.

### R8 — Review backlog
- `mirrornode-operator-console`: 17 open PRs (16 before today's #35), including #19 Packet Lifecycle, #28 Decision Spine, #29 Operator control loop (with a SISEON Disposition panel), and #31 Prospect Radar.
- `mirrornode-platform`: 11 open PRs (10 before today's #65), including #57 containment and #56 schema reconciliation.
- A Nov 14 Slack audit (REPORTED) counted 62 open PRs across 15 repos.
- Much of the capability needed for the next phase already exists in review. Review throughput is **a** major constraint, not the only one: open findings, P1 threads, release gates and the continuity baseline (R13) also hold work back. Counts alone don't show which PRs are review-ready.

### R9 — Production commit
- The GitHub deployments API shows the last Production deployment record at `f47b237` (Aug 16). `main` is at `e9845f9` (Sep 11). This may be a stale record; the commit serving mirrornode.xyz is UNKNOWN.

### R11 — Signing-key custody
- The disposition box needs an Operator Ed25519 key that no AI seat can reach. The options (macOS Keychain, Secure Enclave, hardware key) are a **Ptah key-authority** decision with a **THOTH** security verdict. Until then, test keys only.

### R12 — Two decision models
- MOPCON #28 (Decision Spine) records Operator receipts keyed by `caseId + decisionBinding`. MOPCON #19 (Packet Lifecycle) records Ed25519-signed release approvals.
- **THEIA position (accepted):** keep the two distinct and linked. #28 records a semantic decision bound to case, decision and policy; its receipts are local JSON, **not** cryptographic signatures. #28 also has an open P1 thread asking that callers be authenticated before Operator authority is recorded. #19 is the separate signed release-approval path, and it does not by itself authorize a merge or deploy.
- Settle #28/#19 trust and adapter boundaries before any box implementation.

### R13 — Continuity baseline (VERIFIED local verifier result; baseline still unattested)
- THEIA ran the local continuity verifier: 80 source checks passed; `control_trust` returned `NOT_ATTESTED`.
- The local `STATE.json` and journal stop at 2026-11-27. The verifier result is not live-control attestation and does not affirm a current system baseline.
- This revision aligns draft register observations with current PR heads. It does not update the local `STATE.json`, establish a new control manifest, or promote this working register to canon.

---

## Proposed review lane (priority order)

1. platform **#57**: closes the live exposure in R2
2. operator-console **#35 → #19**: the box's signing backend
3. platform **#65**: the public claim (small)
4. operator-console **#28 / #29**: decision model and disposition panel (after R12)
5. operator-console **#31**: Prospect Radar, the lead scout

Claude/PTAH will provide independent exact-head reviews in this order on request. A review is not a merge.
