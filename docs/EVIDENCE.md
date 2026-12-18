# Evidence

This file lets a reviewer check that the pipeline runs on its own, without taking my word for it. Everything here uses synthetic data.

## What each claim rests on

| Claim | Evidence | How to check it |
|---|---|---|
| Tests and lint pass | The CI badge in the README and the [CI workflow runs](https://github.com/reginaldooo/license-compliance-pipeline/actions/workflows/ci.yml) | Run `uv run pytest` and `uv run ruff check .` |
| Each rule's precision and recall is measured on six data scenarios | [`reports/eval_report.md`](https://github.com/reginaldooo/license-compliance-pipeline/blob/main/reports/eval_report.md), rebuilt on every CI run | Run `uv run python -m license_pipeline.evaluate` |
| Each scheduled run uses a different scenario and records its own quality score | `scenario`, `alert_precision`, `alert_recall`, `dq_*` and `match_*` columns in `pipeline_run_log`, and a table on each Actions run page | Open a run, then its Summary tab |
| It runs unattended on a schedule | The table below, built from the [Daily digest workflow runs](https://github.com/reginaldooo/license-compliance-pipeline/actions/workflows/daily-digest.yml) | Open any run link. Rows marked `scheduled` started by cron, `manual` ones were started by hand |
| Results land in BigQuery | The `pipeline_run_log` table has one row per run with row counts, issue count, and status | Query it in the BigQuery console |
| The digest email arrives | The Paris digest of 2026-12-03 in [`docs/evidence/`](https://github.com/reginaldooo/license-compliance-pipeline/tree/main/docs/evidence), added by hand with personal addresses blacked out. Notes below | Open the image file |

## Digest email, Paris, 2026-12-03

![Paris digest email for 2026-12-03](evidence/digest-email-paris-2026-12-03.png)

| What the email shows | What to take from it |
|---|---|
| Subject `[License digest] Paris 2026-12-03: 12 high, 31 alerts` | The count covers the Paris site only. 12 of the 31 alerts are high severity |
| Ten rows, all high: six `installs_over_entitlement`, four `renewal_30` | The digest lists the top 10 by rank. The other 21 alerts are counted but not listed |
| Examples such as 1,642 installs against 1,373 seats entitled, and a notice deadline in 13 days | Each row is one alert with the numbers behind it, so a reader can act without opening a dashboard |
| `Org-wide: 637 seats unused for more than 90 days. Data quality: 67 open issues.` | Idle seats are org-wide because seats carry no site. Data quality issues are counted for the whole run |
| `Data scenario today: borderline.` | Each day runs one of six scenarios, so the email tells the reader how hard the day's data was |
| Footer `All data is synthetic and generated for a portfolio project.` | Product names are real vendors, but the contracts, owners, and counts are generated |

Notes on this screenshot:

- It was taken by hand from the inbox. The sender and recipient addresses are blacked out, and nothing else was edited.
- It shows the email arrives and is readable. It came from the run of 2026-12-03 08:35 UTC, which the table below lists as `scheduled`, so cron started it and nobody triggered it by hand. That table keeps only 7 days, so this link will age out.
- Dates in the table follow the run date. A notice deadline is the renewal date minus `notice_days`, so a renewal on 2027-03-25 can have its deadline in 22 days.

## Recent runs (last 7 days)

This table is rewritten by a workflow after each digest run. Runs older than 7 days are dropped on purpose.

<!-- runs:start -->
18 runs in the last 7 days: 18 scheduled, 0 manual; 18 succeeded, 0 failed.

| Run time (UTC) | Trigger | Result | Link |
|---|---|---|---|
| 2026-12-18 14:50 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/50319721491) |
| 2026-12-18 13:32 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/50305866343) |
| 2026-12-18 07:51 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/50251632830) |
| 2026-12-17 14:58 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/50082303470) |
| 2026-12-17 13:55 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/50069205826) |
| 2026-12-17 08:09 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/50007251508) |
| 2026-12-16 18:48 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/49876281978) |
| 2026-12-16 17:43 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/49862643783) |
| 2026-12-16 13:15 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/49805334983) |
| 2026-12-16 03:37 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/49711527039) |
| 2026-12-16 02:44 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/49704119194) |
| 2026-12-15 21:20 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/49650137688) |
| 2026-12-15 04:51 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/49466383473) |
| 2026-12-15 03:03 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/49451938624) |
| 2026-12-14 16:58 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/49341750191) |
| 2026-12-12 01:22 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/48912309087) |
| 2026-12-12 00:04 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/48902938048) |
| 2026-12-11 17:45 | scheduled | success | [run](https://github.com/reginaldooo/license-compliance-pipeline/actions/runs/48839789395) |
<!-- runs:end -->

## Limits of this evidence

| Limit | Why it matters |
|---|---|
| Only the last 7 days are kept | GitHub deletes old run logs automatically. The table is trimmed to match, so the history is not a long-term record |
| Only `scheduled` rows show unattended operation | `manual` rows were started by hand to test or demo |
| The data is synthetic | No real users, contracts, or savings exist. Nothing here shows adoption |
| Precision and recall come from injected cases | Labels follow the written rule definitions, so 100% shows the rules match their definitions, including boundary cases. It does not show they would hold on real data. Mismatches that do appear are in product-name matching |
| BigQuery runs on the free sandbox | Tables expire after 60 days and are refreshed by each daily run |
| This is not production monitoring | There is no on-call, alert routing, or retry beyond the GitHub failure email |
