# Incident note: store revenue pipeline

**Your name:** Max Murphy **Date:** 03/12/2026

## Summary

The store revenue report was wrong in several ways. I fixed the faults across the extract, transform and load files.
The table now matches finance's figures (£60,797.86 from 14,414 payments, 6 rows, each with a target) and stays the same
when the pipeline is run twice.

## Faults found

### Fault 1

- **Symptom:** "Since the rerun, every figure in the table is double what it was yesterday."
- **Root cause:** `pipeline/load.py`, `load_table()`. `to_sql` used `if_exists="append"`, so every run added its rows on
  top of the old table instead of replacing it.
- **Fix:** set `if_exists="replace"`
- **Prevention:** Run the pipeline twice and check if the rows are the same both times.

### Fault 2

- **Symptom:** "The report says there were no payments for unreturned rentals in any month."
- **Root cause:** `pipeline/transform.py`, `clean_payments()`. `dropna()` removes any row with a missing value, and
  unreturned rentals have no `return_date`, so those rows were deleted.
- **Fix:** only drop rows missing the columns the report needs:
  `dropna(subset=["payment_id", "amount", "payment_date", "store_id"])`.
- **Prevention:** `test_clean_payments_keeps_unreturned_rentals`: a payment with no return date has to be flagged
  unreturned.

### Fault 3

- **Symptom:** "April is about £3,000 below what our tills recorded."
- **Root cause:** `pipeline/extract.py`, `extract_payments()`. `payment_date <= ':end` does not include the last day of
  the month.
- **Fix:** changed it to `payment_date < CAST(:end AS date) + 1`, the same as `checks.py`, aswell as fixing it similarly
  in the offline code.
- **Prevention:** Filter timestamps with `>= start` and `< the day after the end`, never `<= end date`. Check the latest
  extracted payment is on the last day.

### Fault 4

- **Symptom:** "The report doesn't show a single target."
- **Root cause:** `pipeline/transform.py`, `clean_targets()`. Finance writes dates as dd/mm/yyyy, but `pd.to_datetime`
  read them as mm/dd/yyyy, so 01/03/2007 became 3 January. Every target landed in January and none matched.
- **Fix:** `pd.to_datetime(targets["month_start"], format="%d/%m/%Y")`.
- **Prevention:** `test_clean_targets_reads_dates_day_first`. Always give a `format=` for dates when importing.

### Fault 5

- **Symptom:** after fixing fault 4, store 2 still had no target for February or March.
- **Root cause:** `pipeline/transform.py`, `clean_targets()`. The regex `Store (\d)` only matches exactly "Store" + a
  space + one digit, so `store 2` and `STORE-02` gave no store ID.
- **Fix:** changed the regex to `(?i)store\D*(\d+)`, which ignores case, skips any separator and takes all the digits.
- **Prevention:** `test_clean_targets_reads_every_store_format`. Check no target comes out without a store ID.

### Fault 6

- **Symptom:** "We resubmitted store 2's April target on 10 April. The later submission replaces the earlier one." After
  fault 4 was fixed, store 2 April showed up twice and the totals were too high.
- **Root cause:** `pipeline/transform.py`, `clean_targets()`. Nothing removed the older submission, so store 2 April had
  two targets, and the merge in `add_targets()` made two rows and counted that revenue twice.
- **Fix:** sort by `submitted` and keep only the last target for each store and month.
- **Prevention:** `test_clean_targets_keeps_only_the_latest_submission`. Add `validate="many_to_one"` to the merge in
  `add_targets()` so duplicate targets cause an error.

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line from `pytest`.

```
Connected to PostgreSQL.
Extracted 14414 payments and 7 target rows
 store_id      month  revenue  payments  unreturned  target_gbp  pct_of_target
        1 2007-02-01  4136.19       981           0        4000          103.4
        2 2007-02-01  4215.65      1035           0        4100          102.8
        1 2007-03-01 11826.23      2777           0       12000           98.6
        2 2007-03-01 12060.33      2867           1       11800          102.2
        1 2007-04-01 14423.39      3361           0       14000          103.0
        2 2007-04-01 14136.07      3393           0       14500           97.5
Loaded 6 rows into mm_store_monthly_revenue
Loaded: £60,797.86 from 14,414 payments
Source: £60,797.86 from 14,414 payments
Totals match the source: True
```
```
tests\test_transform.py ........     
```

## Anything still open

- Why does `run_pipeline.py` print `Totals match the source: False` after the bad data is loaded rather than stopping the load?
- If they resubmit a target on the same day, which one counts?
- `app.py` needs updating and fixing.
