# Research notes — Freelancer Contract Review (2026-11-11)

## Dossier baseline (Task #23, 2026-11-10)

- Spec: plain-language contract risk scan (clause flags for non-lawyers),
  NDA drafting, compliance checklist for freelancers and SMBs.
- Lane: 30 repos for `agent skill legal contract`; effectively one real
  entry. Feasibility high (clause-pattern scripts + plain-language
  templates). Star potential low–medium; the incumbent's star count
  is the realistic ceiling reference for this niche.
- Risks carried from the dossier: must carry a "not a lawyer / not
  legal advice" boundary; jurisdiction differences limit generality.

## Lane, re-verified live (GitHub API, 2026-11-11)

- `zubair-trabzada/ai-legal-claude`: **1,825 stars** (dossier said
  1,824 — one more star since), no licence field, updated
  2026-11-10. Description: "AI Legal Assistant skill for Claude
  Code. Contract review, risk analysis, NDA generation, compliance
  auditing, negotiation strategy, and PDF reports — 14 skills,
  5 parallel agents."
- `agent skill legal contract` search: **total_count = 30**, matching
  the dossier. Next entries: 25★, 8★, 4★, 0★ — no second real
  contender. The lane is still one-player thin.
- Why this matters for design: the incumbent is a 14-skill pack
  with parallel agents. Our edge is the opposite: ONE small,
  single-purpose, plain-file skill a freelancer can run locally
  without an account, and read the reason for every flag.

## Demand (fresh sources, 2026-11-11)

- A 2025 survey of 2,000 freelancers: **68% had accepted a contract
  without fully understanding every clause** (contractrev.com,
  11 Aug 2026).
- Skynova survey of 615 freelancers: the two most reported client
  problems are being asked to work for free (52%) and not being
  paid on time (51%) — the exact outcomes the payment clauses
  write into paper (raoura.com, 2026).
- Law is catching up: New York's Freelance Isn't Free Act (2024)
  and California's Freelance Worker Protection Act (2025) require
  written contracts for engagements over $800 and $250
  respectively (gettti.me, 15 Mar 2026). More written contracts
  means more contracts that need a plain-language read.

## The 12 red flags (raoura.com, 2026 — best taxonomy found)

1. Payment at the client's sole discretion — "as determined by
   Client in its sole discretion." Fix: payment triggers on
   delivery, not on approval feelings.
2. Vague payment timing — no date, no trigger. Fix: "due within
   14 days of delivery of the milestone's listed deliverables."
3. IP transfers before money — ownership passes "upon delivery."
   Fix: transfers "upon receipt of final payment in full."
4. Term-wide IP grab — assigns all IP "created during the term."
   Fix: limit to deliverables created for this project + carve-out
   for pre-existing tools, templates, know-how.
5. Work-made-for-hire written to grab everything — "whether or
   not related to the services." Same fix as (4).
6. Blanket confidentiality — no portfolio use allowed.
7. Unlimited revisions — no cap, no fee for extra rounds.
8. Unilateral modification — client can change terms any time.
9. No kill fee — project cancelled, nothing owed.
10. One-sided exit — client may terminate "at any time without
    further obligation." Fix: 14–30 days notice + kill fee +
    payment for work completed.
11. Over-broad non-compete — wide geography, long duration,
    unrelated work.
12. Naked indemnity — freelancer indemnifies the client without
    a cap or a fault trigger. Fix: cap at fees paid, fault only.

Severity rule from the same source: 4 of the 12 (discretionary
payment, term-wide IP grabs, non-competes, naked indemnity) are
walk-away clauses unless rewritten; the other 8 are fixable with
one or two sentences. (contractrev.com's 9-flag list and
redflagscan.io's 5-flag list agree on the same top items: IP,
net-60/90 payment, no kill fee, one-sided termination,
non-compete.)

## The 8 essential clauses (gettti.me, 2026)

Every freelance contract needs: scope of work, payment terms,
IP ownership, kill fee, revision limits, timeline protections,
liability caps, termination terms. Standard numbers that recur
across sources: deposit 25–50% before work, non-refundable;
late fee 1.5% per month after 30 days; net-30 standard,
net-60 frustrating, net-90 a red flag; kill fee 25–50% of
remaining value; termination notice 14–30 days.

## Tools already out there (2026)

- Agreements.ai (ex-Legaliser): free plan — 3 documents, 5,000
  analysis words/month, 5 e-signatures/month, 50 templates;
  paid from $20/mo.
- LegalValidate.ai: 3 free deep analyses/month, no card.
- ContractRev NDA checker: 0–100 risk score, clause-by-clause
  findings, track-changes DOCX; free 3 reviews; Pro $9.99/mo.
- Spellbook, LegalOn, Robin AI, Lawgeex: Word add-ins / playbook
  tools for law firms and in-house teams ($5–200+/review).
- ClauseClear (Oct 2026, Hacktoberfest): local Gemma 3 1B via
  Ollama — contract never leaves the machine; every finding must
  carry a verbatim quote, or it is marked `review`. Bundled
  abusive agreement: 90-day payment, IP whether paid or not,
  12-month worldwide exclusivity, terminate-anytime-without
  paying, uncapped late fees, unlimited revisions.
- The pattern: free tiers are capped (3 docs/month) or cloud
  uploads; the local/private angle is still open — and it is
  exactly what a plain-file, zero-dependency skill can own.

## Design implications for the sample

1. Local + private by default: read a .txt/.md contract from disk;
   never upload it anywhere. Say so in the UI, the CLI, and the
   report — ClauseClear's privacy rule is the right one.
2. Every finding carries a verbatim quote from the contract.
   A flag without a quote is a guess, not a finding.
3. Rules, not a model: pattern checks for the 12 flags + the 8
   missing-clause checks, each with severity (walk-away vs fixable)
   and a one-sentence ask.
4. Plain language throughout: the user is a freelancer, not a
   lawyer. Every flag explains what it costs in practice.
5. "Not legal advice" boundary on every surface (SKILL.md, CLI
   help, report header, NDA template). Jurisdiction caveat in the
   README: US defaults (work-for-hire 9 categories, NY/CA
   thresholds) are labelled as such.
6. NDA generator: one plain-English mutual NDA template with the
   dangerous defaults removed (narrow confidentiality, portfolio
   carve-out, 2-year limit, no non-compete smuggled in).

## Sources

- Dossier: ~/workspace/dev-agent-team/deep-research/market-research-skill-ideas-2026-11-10.md (Rank 5, §2.1.2, §6)
- https://www.contractrev.com/blog/freelance-contract-red-flags
- https://www.redflagscan.io/blog/5-contract-red-flags-freelancers
- https://www.gettti.me/blog/freelance-contracts-101-clauses-you-should-never-skip
- https://www.raoura.com/blog/freelance-contract-red-flags
- https://www.contractguard-ai.com/resources/5-hidden-red-flags-freelance-contracts
- https://www.aitoolspro.tech/blog/free-ai-contract-summarizers-freelancers
- https://www.contractrev.com/blog/best-nda-review-software
- https://www.robotshelp.me/ai-contract-review-software/
- https://dev.to/eusebiosimango/clauseclear-gemma-3-1b-flags-the-risky-clauses-in-your-client-contract-privately-1507
- GitHub API: api.github.com/repos/zubair-trabzada/ai-legal-claude,
  api.github.com/search/repositories?q=agent+skill+legal+contract
