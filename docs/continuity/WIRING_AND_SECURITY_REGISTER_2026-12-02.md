# Wiring and Security Register — 2026-12-02

**Prepared by:** Claude (PTAH seat), under Operator-granted operational discretion, 2026-12-02
**Status:** working register. Records observations and prepared fixes. It grants no authority and clears no gate.
**Evidence labels:** VERIFIED (observed directly today) · REPORTED (stated by another seat or document, not re-observed) · UNKNOWN (could not be established)

Every fix below is a draft PR or a recommendation. Nothing was merged, deployed, revoked, or reconfigured.

**Revision 1 (2026-12-02, after THEIA review):** corrected R2, R5, R7, R8 and R12; added R13. THEIA's corrections are accepted except where noted.

---

## Summary

| ID | Item | State | Prepared fix | Needs |
|---|---|---|---|---|
| R1 | Public "Available now" + 3-day claim exceeds fulfillment state | VERIFIED | platform **#65** (draft) | Operator merge/deploy decision |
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

### R1 — Public claim exceeds fulfillment state
- **Observed:** mirrornode.xyz shows Osiris Audit v1 under "Available now", `$149 · one-time`, target delivery three business days.
- **Conflict:** Gate B (controlled live purchase and fulfillment rehearsal) is not confirmed passed. Internal commercial preparation set five business days.
- **Prepared:** `mirrornode/mirrornode-platform#65` changes the label to "Pilot · limited openings" and the delivery time to five business days in all four places (hero, lane card, offer page, intake success). Price and payment logic are unchanged. Local: 53/53 tests and a build pass. Remote CI (build, test, lint, CodeQL, contract compliance; 9 checks) passed at the PR head.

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
- **Exact head reviewed:** `57dacab0575cc14e7d44a9e22d23d2e7d04a621c`. Remote CI `validate` passed. 22/22 conformance cases pass locally.
- **Confirmed findings at that head:** (1) `review.id` not bound into the signed approval; (2) durable `publishedAt` not bound to finalization time; (3) receipt `reason` kept as a mutable reference.
- **Prepared:** `#35` (draft, base = #19 branch, head `7bb15bf`) fixes all three and adds three regression cases: 25/25, type-check, `mopcon:check`, build, and a mutation check all pass. These are local results: PR Validation only triggers on PRs to `main`, so #35 has no remote CI until it folds into #19.
- **Contract change:** signed approvals now include `reviewId`.
- **Open:** 32 review threads on #19 have no recorded disposition.
- **Open (THEIA):** in #35, the idempotent `EXISTS` path still accepts a stored `publishedAt` without comparing it to anything. The new-finalization path is covered. Keep this finding open until a reviewer accepts the boundary, or the code and evidence cover it. **Update:** #35 now bounds the stored time (not after trusted now; before approval expiry for normal publication), at 26/26. A substitution *inside* the window remains possible, so the finding stays open pending reviewer acceptance or adapter evidence (PR #21).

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

### R13 — Continuity baseline (REPORTED by THEIA)
- The continuity verifier reports 80 source checks passing, but `control_trust` is `NOT_ATTESTED`, and the local continuity state stops at Nov 27.
- Reconcile the continuity register to current PR heads before treating this register as a baseline.

---

## Proposed review lane (priority order)

1. platform **#57**: closes the live exposure in R2
2. operator-console **#35 → #19**: the box's signing backend
3. platform **#65**: the public claim (small)
4. operator-console **#28 / #29**: decision model and disposition panel (after R12)
5. operator-console **#31**: Prospect Radar, the lead scout

Claude/PTAH will provide independent exact-head reviews in this order on request. A review is not a merge.
