# Measurements — freelancer-contract-review v0.1.0 (sample)

Re-verified 2026-11-17: no dated claims; playbook.yaml unchanged.
Tests 15/15 green.

All numbers below were measured on 2026-11-11 on this machine
(Python 3.12, stdlib only). Nothing here is estimated or copied
from another product's page.

## Tests

- Command: `python3 -m unittest tests.test_contract_scan -v`
- Result: **15 tests, 15 passed, 0 failed**, in 0.883s.
- Each test drives the real CLI through `subprocess` against the
  sample contracts. One real bug was found and fixed during the
  run: a sentence wrapping across two lines was missed by
  per-line matching (MOD-ONE-SIDED did not fire). Detection now
  flattens line breaks; the quote stays a real source line.
  A count error was also fixed: the skill has 12 pattern rules,
  not 13 as first written.

## Sample scans (real CLI output)

- Safe contract: **0 findings**, exit 0.
- Abusive contract: **17 findings — 7 walk-away, 10 fixable**,
  exit 1. Every pattern finding carries a verbatim quote from
  the contract (test asserts each quote is a substring).
  Full output saved as `samples/sample-report.md`.
- Generated NDA (`nda --output`): scans clean with `--type nda`,
  0 findings, exit 0.

## Lane (GitHub API, live 2026-11-11)

- Incumbent `zubair-trabzada/ai-legal-claude`: 1,825 stars,
  no licence, updated 2026-11-10. 14 skills + 5 parallel agents.
- `agent skill legal contract` search: total_count = 30.
  Next entries: 25★, 8★, 4★, 0★.
- Demand numbers (vendor surveys, see research-notes.md):
  68% of 2,000 freelancers signed without fully understanding
  a contract; 52% asked to work for free, 51% not paid on time.

## Cost

- The skill itself: $0. No server, no API key, no network call.
  The contract file never leaves the machine.
