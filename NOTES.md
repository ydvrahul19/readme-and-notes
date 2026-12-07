# NOTES

Run: `pip install -r requirements.txt && python run.py` (~25 s, full rebuild). Tests: `python -m pytest -q` (34).
Independent check: `python verify/independent_check.py`. Answers are also in `output/answers/*.csv`.

## Answers (valuation date 2026-06-30)

**Q1 – earned premium / exposures by state and month, Jan–Jun 2026** (from `calendar_earned_days`; exposures = earned days / 365)

| State | Month | Earned premium | Earned exposures |
|---|---|---:|---:|
| AZ | 2026-01 | 140,970.79 | 628.5945 |
| AZ | 2026-02 | 131,400.36 | 582.6740 |
| AZ | 2026-03 | 148,252.57 | 659.2301 |
| AZ | 2026-04 | 150,048.76 | 666.3260 |
| AZ | 2026-05 | 160,422.08 | 713.3151 |
| AZ | 2026-06 | 157,678.76 | 701.2274 |
| TX | 2026-01 | 396,692.33 | 1,689.3315 |
| TX | 2026-02 | 368,989.67 | 1,567.4082 |
| TX | 2026-03 | 419,314.18 | 1,782.8712 |
| TX | 2026-04 | 419,178.35 | 1,786.3288 |
| TX | 2026-05 | 447,681.41 | 1,906.7890 |
| TX | 2026-06 | 447,958.57 | 1,909.1123 |

Jan–Jun total: 3,388,587.82 earned premium, 14,593.21 exposures.

**Q2 – invalidated transactions: 543** across 489 policy terms (of 8,543): 529 endorsements, 13 cancellations, 1 new business.
Full list (policy number, term, transaction_id): `output/answers/q2_invalidated_transactions.csv`.

**Q3 – reconciliation** (`output/answers/q3_reconciliation*.csv`)

| | PVC | calendar_earned_days | diff |
|---|---:|---:|---:|
| Earned days | 10,788,175 | 10,788,175 | 0 |
| Rows (= sum of earned_days of valid PVC rows) | 10,788,175 | 10,788,175 | 0 |
| Earned premium | 6,838,834.32 | 6,838,834.55 | +0.23 |
| Earned premium, calendar re-priced without the 5-dp rounding | 6,838,834.32 | 6,838,834.32 | 0.00 |

The +0.23 is only the 5-decimal rounding of the daily rate (bound ±0.000005 × 10.8M days ≈ 54; actual is far inside it). Removing the rounding gives an exact match, so rounding is the only difference. The pipeline fails the run if days/rows differ or the gap leaves that bound.

## Data-quality issues (full detail with row counts: `output/data_quality_report.csv`)

| Issue | Handling |
|---|---|
| State in mixed case (446 rows) | trim + upper |
| VINs with whitespace / lower case (1,405); same vehicle_id under several spellings (1,199) | trim + upper → one VIN per vehicle_id; matters because `pvc_id` hashes the VIN |
| Exact duplicate coverage rows (2,845); no conflicting premiums for the same key | `DISTINCT`; otherwise premium double-counts and the PVC grain breaks |
| Legacy coverage code MEDPM (10,996 rows) | mapped to MED via config; no vehicle carries both |
| Fee rows, `vehicle_id = 0` (21,570: POLFEE, SR22) | excluded, not vehicle premium |
| Quotes with no coverage rows (2,654) and transactions effective after 2026-06-30 (277: 217 renewals, 44 cancel notices, 15 reinstatements, 1 endorsement) | excluded, recorded with a reason in `stg_transaction_exclusions` |
| Backdated transactions (3,570) and same-term effective-date ties (30 rows in 15 ties) | kept; Rule 1 handles backdating, ties ordered by submit time, then `transaction_id` as a last-resort tie-break |
| Duplicate transaction ids, bad dates, orphans | checked, none found (parsing is strict so a bad value fails the run instead of becoming NULL) |

## How I checked the numbers
- 19 staging, 9 timeline, 9 PVC and 8 calendar validations run on every build and fail loudly (uniqueness, no overlap of earning periods, earned days ≤ term, each pvc_id has exactly `earned_days` calendar rows, nothing after 2026-06-30).
- `verify/independent_check.py` re-derives everything from the raw CSVs with pandas and plain loops (no shared SQL): the 543 invalid ids match exactly, earned premium matches PVC to 4 dp, and all 12 Q1 cells match (max premium diff 0.03, only rounding).
- Spec Examples 1 and 2 are unit tests; the other tests use a small fixture containing every known quirk.

## Assumptions / questions for the business
- A reinstatement counts as "directly following a cancel notice" over all staged transactions in the term (not just premium-bearing ones). 614 of 951 reinstatements are therefore non-premium-bearing. Worth confirming.
- Transactions effective after the valuation date are dropped before Rule 1, so a future-dated entry cannot invalidate anything.
- 13 cancellations and 1 new business (AZP-900006) are invalidated. A backdated change overtaking a new business or a cancellation is unusual; I'd ask whether that is a real policy event or an entry error.
- `next_transaction_effective_date` is NULL for invalid and non-premium-bearing rows (matches Example 1, txn B).
- Reinstatement rule is insensitive to the reading of "directly follows": counting quotes and future-dated rows in the ordering gives the same 614 / 337 split.
- Policy-level fees are excluded from earned premium as specified; ask whether they should be earned elsewhere.
- Feb-29 birthdays count as Mar 1 in non-leap years (8 insureds). Written premium per year uses the actual term length (181–184 days).

## Production thinking
**Incremental.** The unit of recomputation is the policy term (carrier, policy_number, renewal_term), because Rules 1–3 only look inside a term. Each run: take transactions with `submitted_at` (or load time) after the last watermark, collect their terms, rebuild timeline → PVC → calendar for those terms only, and replace those terms atomically (MERGE or delete+insert, calendar partitioned by term/month). Everything else is untouched.

**Why backdating makes it tricky.** A new row can invalidate older transactions and change the next-effective date of earlier valid rows, so it rewrites history: you can't append by date, and past months' earned premium can change (restatements; downstream needs to know). The same applies to late-arriving vehicle/coverage rows, since a snapshot can show up after its header. Also, the valuation date moves every day, so every in-force term earns more even with no new transactions: the as-of date has to be a parameter and open terms re-extended each run, not only changed ones. To be safe, key the watermark on load time (not effective date) and reprocess a short lookback window.

**Checks in the pipeline.** Keep the current validations and add: freshness and row-count drift vs the previous run; invalid-rate and earned-premium-by-month drift alerts; premium conservation (written vs earned ≤ written); calendar-to-PVC reconciliation each run; unique/not-null/accepted-values on keys and codes; and one golden test that an incremental run on the same input equals a full rebuild (idempotency).

## AI use
I used Claude (chat) as a pair programmer: to plan the steps, draft the SQL and Python, and write tests. I read and ran each step, and cross-checked results with the independent pandas implementation. I can explain every line and decision in the review call.
