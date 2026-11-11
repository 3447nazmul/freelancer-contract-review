# Review notes — Freelancer Contract Review v0.1.0 (adversarial review, 2026-11-11)

Reviewer role: find what would make this skill fail in real use, before
it ships. Every point below was checked against the research notes
and the built files; fixes are recorded, not just noted.

## 1. The quote rule is the product — and the hardest part

Claim: "every finding carries a verbatim quote." Risk: a pattern
that matches across a line break produces a quote nobody can find
in the contract. Fix applied: matching runs per line, and the quote
is always the exact source line (trimmed, never reworded). Test:
every finding's quote must be a substring of the contract file.
Fixed during testing: a sentence wrapping across two lines was
missed by per-line matching, so detection now flattens line
breaks while the quote stays a real source line.

## 2. Pattern rules lie by omission

A keyword rule can only see what it knows. "Net-90" is caught;
"payable in 3 months" is not. "Unlimited revisions" is caught;
"revisions until the client is satisfied" is not. Fix applied:
the report says plainly which checks ran (rules list + missing
clauses) and that a clean scan is "no flags found by these
checks", never "this contract is safe". False confidence is
worse than a missed flag.

## 3. Missing-clause checks false-fire on short contracts

A one-page LOI has no liability cap because it is not that kind
of document. Fix applied: missing-clause findings are severity
"fixable" (never "walk-away"), and the report groups them
separately from found red flags. The user reads them as a
checklist, not a verdict.

## 4. Jurisdiction

All defaults are US-flavoured (work-for-hire 9 categories,
NY $800 / CA $250 written-contract thresholds, 1.5%/month late
fee). Fix applied: every one of those numbers is labelled with
its jurisdiction in the docs, and the README says the defaults
do not apply everywhere. A freelancer in Dhaka is not in
California — the skill must never pretend otherwise.

## 5. "Not legal advice" must be unavoidable

A disclaimer buried in the README does not protect anyone.
Fix applied: the boundary appears on all four surfaces —
SKILL.md header, CLI `--help` epilogue, every text/JSON report
header, and the NDA template itself. The NDA template also
removes the dangerous defaults (narrow confidentiality,
2-year limit, portfolio carve-out, no non-compete smuggled in).

## 6. Privacy

A contract is the most private document a freelancer holds.
Fix applied: the tool reads a local file only, makes no network
call, writes nothing except the report the user asked for, and
the docs say so. The abusive-contract sample is invented text,
not a real client's paper.

## 7. The incumbent is a pack, not a single tool

ai-legal-claude (1,825★) is 14 skills + 5 agents. We cannot
out-feature it and should not try. Our edge, written into the
README: one small local skill, one job, every flag quoted and
explained in plain language. If a future version adds a model
call, it must stay optional and off by default.

## 8. What v1.0.0 still needs

- A second abusive fixture (NDA with a hidden non-compete) and
  a real-world-style MSA fixture.
- Per-jurisdiction playbooks (BD / UK / EU) behind a flag —
  US defaults must not be the only set.
- A `redline` mode that drafts the one-sentence fix as a
  track-changes suggestion instead of only describing it.
- False-positive measurement: run the scanner over 20+ real
  public freelance templates and record the flag rate.
