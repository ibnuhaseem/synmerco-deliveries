# The Treasury's daily cash since 1 October 2026: balance, biggest deposits and withdrawals, three pulls

The daily cash sheet a rates or public-finance analyst keeps. Source: Treasury Fiscal Data, Daily Treasury Statement (host api.fiscaldata.treasury.gov, no key), endpoint /services/api/fiscal_service/v1/accounting/dts/. Three timed pulls about 24 hours apart. Amounts are as returned by the source, in the units the source states (the Daily Treasury Statement is stated in millions of dollars).

## Executive summary

From the last good pull (PULL 3, source time `Date: Sun, 06 Dec 2026 01:43:59 GMT`), the report covers 43 reporting days of the Treasury General Account, from 2026-10-01 to 2026-12-03 (amounts in millions of dollars, as the source states). The closing balance moved from 893,699.00 on 2026-10-01 to 888,126.00 on 2026-12-03, a change of -5,573.00 (-0.62%). The lowest closing balance was 871,181.00 on 2026-10-02 and the highest 1,052,530.00 on 2026-10-27. Among named categories, the largest deposit category over the period was Public Debt Cash Issues (Table IIIB) (6,795,205.00) and the largest withdrawal category was Public Debt Cash Redemp. (Table IIIB) (6,231,833.00). The three pulls hold 7560 rows (PULL 1), 7740 rows (PULL 2), 7740 rows (PULL 3); the Changes sections below show what differed between them.

## Pulls, raw total-counts and data files

| Pull | Status | Source time (HTTP Date header of first response) | Raw total-count request 1 | Raw total-count request 2 | CSV | rows (excl. header) | SHA-256 |
|---|---|---|---|---|---|---|---|
| PULL 1 | good | `Date: Fri, 04 Dec 2026 01:28:38 GMT` | 168 | 7560 | dts-cash-pull1.csv | 7560 | ae4950f1ba3a7d7507ea409ee775f99504530570ec74dde5f277b72b9e6dfd4c |
| PULL 2 | good | `Date: Sat, 05 Dec 2026 01:34:25 GMT` | 172 | 7740 | dts-cash-pull2.csv | 7740 | a574e70c47ecf78c0448130300a3b2ddc7fee7f22ca98a416cd37dbb2406c4f2 |
| PULL 3 | good | `Date: Sun, 06 Dec 2026 01:43:59 GMT` | 172 | 7740 | dts-cash-pull3.csv | 7740 | a574e70c47ecf78c0448130300a3b2ddc7fee7f22ca98a416cd37dbb2406c4f2 |

Data files (Rule 25), one row per request 2 row returned, sorted by record_date, transaction_type, then src_line_nbr as a number; values as returned (the source writes missing values as the text `null`); key = record_date, transaction_type, transaction_catg and src_line_nbr together; columns: record_date, transaction_type, transaction_catg, src_line_nbr, transaction_catg_desc, transaction_today_amt, transaction_mtd_amt, transaction_fytd_amt.

```synmerco-data
ae4950f1ba3a7d7507ea409ee775f99504530570ec74dde5f277b72b9e6dfd4c dts-cash-pull1.csv
a574e70c47ecf78c0448130300a3b2ddc7fee7f22ca98a416cd37dbb2406c4f2 dts-cash-pull2.csv
a574e70c47ecf78c0448130300a3b2ddc7fee7f22ca98a416cd37dbb2406c4f2 dts-cash-pull3.csv
```

## Rules applied

- Request 1: `operating_cash_balance`; request 2: `deposits_withdrawals_operating_cash`; both with `filter=record_date:gte:2026-10-01`, `page[size]=100`, paged with `page[number]` until all `total-count` rows are held. Each pull repeats both.
- Closing balance per record_date: the request 1 row whose account_type contains `Closing Balance`; the amount is its `open_today_bal`, as returned.
- Top 10 and weekly nets: sum of `transaction_today_amt` per transaction_catg (Deposits and Withdrawals rows) over all days, leaving out rows whose transaction_catg contains `Total` and rows with a null amount; ties are broken by transaction_catg (ascending). Weeks run Monday to Sunday; the first week starts Thursday 2026-10-01. Weekly net = Deposits sum less Withdrawals sum.
- Note on the `null` category: the source labels one row per day and type with transaction_catg `null` (src_line_nbr 80 for Deposits, 182 for Withdrawals). In PULL 3 its amount equals request 1's `Total TGA Deposits (Table II)` / `Total TGA Withdrawals (Table II) (-)` for the same day on 86 of 86 such rows, so it is the source's own daily total. The TASK's rule only leaves out catg values containing `Total`, so the tables marked (TASK rule) include it, and a second table without it is given for readability.
- Figures: 2 decimals, half away from zero, from unrounded values. Changes columns: transaction_today_amt, transaction_mtd_amt, transaction_fytd_amt.

## Daily closing balance (PULL 3)

| record_date | closing balance, $ millions (open_today_bal of the Closing Balance row) |
|---|---|
| 2026-10-01 | 893,699.00 |
| 2026-10-02 | 871,181.00 |
| 2026-10-05 | 883,335.00 |
| 2026-10-06 | 885,414.00 |
| 2026-10-07 | 885,783.00 |
| 2026-10-08 | 887,469.00 |
| 2026-10-09 | 872,526.00 |
| 2026-10-13 | 920,214.00 |
| 2026-10-14 | 885,823.00 |
| 2026-10-15 | 934,690.00 |
| 2026-10-16 | 948,492.00 |
| 2026-10-19 | 965,045.00 |
| 2026-10-20 | 973,653.00 |
| 2026-10-21 | 945,153.00 |
| 2026-10-22 | 961,759.00 |
| 2026-10-23 | 982,489.00 |
| 2026-10-26 | 1,020,700.00 |
| 2026-10-27 | 1,052,530.00 |
| 2026-10-28 | 1,015,632.00 |
| 2026-10-29 | 1,040,236.00 |
| 2026-10-30 | 951,593.00 |
| 2026-11-02 | 930,757.00 |
| 2026-11-03 | 938,208.00 |
| 2026-11-04 | 936,248.00 |
| 2026-11-05 | 922,752.00 |
| 2026-11-06 | 910,313.00 |
| 2026-11-09 | 922,633.00 |
| 2026-11-10 | 912,134.00 |
| 2026-11-12 | 933,127.00 |
| 2026-11-13 | 924,618.00 |
| 2026-11-16 | 895,774.00 |
| 2026-11-17 | 921,222.00 |
| 2026-11-18 | 892,310.00 |
| 2026-11-19 | 891,223.00 |
| 2026-11-20 | 880,764.00 |
| 2026-11-23 | 898,796.00 |
| 2026-11-24 | 958,390.00 |
| 2026-11-25 | 923,563.00 |
| 2026-11-27 | 965,602.00 |
| 2026-11-30 | 1,031,763.00 |
| 2026-12-01 | 942,107.00 |
| 2026-12-02 | 944,665.00 |
| 2026-12-03 | 888,126.00 |

- Lowest day: 2026-10-02, 871,181.00
- Highest day: 2026-10-27, 1,052,530.00
- Change first to last day (2026-10-01 to 2026-12-03): -5,573.00, -0.62%

## Top 10 deposits categories by summed transaction_today_amt (TASK rule, PULL 3)

| rank | transaction_catg | sum of transaction_today_amt | days counted |
|---|---|---|---|
| 1 | null | 7,728,816.00 | 43 |
| 2 | Public Debt Cash Issues (Table IIIB) | 6,795,205.00 | 43 |
| 3 | Taxes - Withheld Individual/FICA | 622,617.00 | 43 |
| 4 | DHS - Customs Duties, Taxes, and Fees | 55,071.00 | 43 |
| 5 | Taxes - Non Withheld Ind/SECA Electronic | 50,953.00 | 43 |
| 6 | Taxes - Corporate Income | 27,722.00 | 43 |
| 7 | Taxes - Non Withheld Ind/SECA Other | 20,028.00 | 43 |
| 8 | United States Postal Service (USPS) | 18,749.00 | 43 |
| 9 | Federal Retirement Thrift Savings Plan | 16,611.00 | 43 |
| 10 | Taxes - Miscellaneous Excise | 14,504.00 | 43 |

### Top 10 deposits categories without the `null` daily-total row (PULL 3)

| rank | transaction_catg | sum of transaction_today_amt | days counted |
|---|---|---|---|
| 1 | Public Debt Cash Issues (Table IIIB) | 6,795,205.00 | 43 |
| 2 | Taxes - Withheld Individual/FICA | 622,617.00 | 43 |
| 3 | DHS - Customs Duties, Taxes, and Fees | 55,071.00 | 43 |
| 4 | Taxes - Non Withheld Ind/SECA Electronic | 50,953.00 | 43 |
| 5 | Taxes - Corporate Income | 27,722.00 | 43 |
| 6 | Taxes - Non Withheld Ind/SECA Other | 20,028.00 | 43 |
| 7 | United States Postal Service (USPS) | 18,749.00 | 43 |
| 8 | Federal Retirement Thrift Savings Plan | 16,611.00 | 43 |
| 9 | Taxes - Miscellaneous Excise | 14,504.00 | 43 |
| 10 | HHS - Medicare Premiums | 13,511.00 | 43 |

## Top 10 withdrawals categories by summed transaction_today_amt (TASK rule, PULL 3)

| rank | transaction_catg | sum of transaction_today_amt | days counted |
|---|---|---|---|
| 1 | null | 7,824,738.00 | 43 |
| 2 | Public Debt Cash Redemp. (Table IIIB) | 6,231,833.00 | 43 |
| 3 | SSA - Benefits Payments | 281,093.00 | 43 |
| 4 | Interest on Treasury Securities | 159,368.00 | 43 |
| 5 | HHS - Federal Supple Med Insr Trust Fund | 139,937.00 | 43 |
| 6 | HHS - Grants to States for Medicaid | 127,590.00 | 43 |
| 7 | HHS - Federal Hospital Insr Trust Fund | 99,701.00 | 43 |
| 8 | Dept of Defense (DoD) - misc | 98,273.00 | 43 |
| 9 | VA - Benefits | 59,800.00 | 43 |
| 10 | HHS - Medicare Prescription Drugs | 57,225.00 | 43 |

### Top 10 withdrawals categories without the `null` daily-total row (PULL 3)

| rank | transaction_catg | sum of transaction_today_amt | days counted |
|---|---|---|---|
| 1 | Public Debt Cash Redemp. (Table IIIB) | 6,231,833.00 | 43 |
| 2 | SSA - Benefits Payments | 281,093.00 | 43 |
| 3 | Interest on Treasury Securities | 159,368.00 | 43 |
| 4 | HHS - Federal Supple Med Insr Trust Fund | 139,937.00 | 43 |
| 5 | HHS - Grants to States for Medicaid | 127,590.00 | 43 |
| 6 | HHS - Federal Hospital Insr Trust Fund | 99,701.00 | 43 |
| 7 | Dept of Defense (DoD) - misc | 98,273.00 | 43 |
| 8 | VA - Benefits | 59,800.00 | 43 |
| 9 | HHS - Medicare Prescription Drugs | 57,225.00 | 43 |
| 10 | Federal Salaries (EFT) | 40,827.00 | 43 |

## Weekly net (TASK rule): Deposits less Withdrawals per Monday-to-Sunday week (PULL 3)

| week | first day with data | last day with data | Deposits sum | Withdrawals sum | net |
|---|---|---|---|---|---|
| 2026-10-01 to 2026-10-04 | 2026-10-01 | 2026-10-02 | 788,137.00 | 1,013,858.00 | -225,721.00 |
| 2026-10-05 to 2026-10-11 | 2026-10-05 | 2026-10-09 | 1,331,224.00 | 1,328,527.00 | 2,697.00 |
| 2026-10-12 to 2026-10-18 | 2026-10-13 | 2026-10-16 | 1,713,897.00 | 1,561,961.00 | 151,936.00 |
| 2026-10-19 to 2026-10-25 | 2026-10-19 | 2026-10-23 | 1,450,322.00 | 1,382,333.00 | 67,989.00 |
| 2026-10-26 to 2026-11-01 | 2026-10-26 | 2026-10-30 | 1,611,061.00 | 1,672,844.00 | -61,783.00 |
| 2026-11-02 to 2026-11-08 | 2026-11-02 | 2026-11-06 | 1,917,895.00 | 2,000,459.00 | -82,564.00 |
| 2026-11-09 to 2026-11-15 | 2026-11-09 | 2026-11-13 | 1,408,818.00 | 1,380,215.00 | 28,603.00 |
| 2026-11-16 to 2026-11-22 | 2026-11-16 | 2026-11-20 | 1,760,586.00 | 1,848,302.00 | -87,716.00 |
| 2026-11-23 to 2026-11-29 | 2026-11-23 | 2026-11-27 | 1,629,444.00 | 1,459,763.00 | 169,681.00 |
| 2026-11-30 to 2026-12-06 | 2026-11-30 | 2026-12-03 | 1,846,219.00 | 2,001,175.00 | -154,956.00 |

## Weekly net without the `null` daily-total rows: Deposits less Withdrawals per Monday-to-Sunday week (PULL 3)

| week | first day with data | last day with data | Deposits sum | Withdrawals sum | net |
|---|---|---|---|---|---|
| 2026-10-01 to 2026-10-04 | 2026-10-01 | 2026-10-02 | 394,070.00 | 506,928.00 | -112,858.00 |
| 2026-10-05 to 2026-10-11 | 2026-10-05 | 2026-10-09 | 665,610.00 | 664,257.00 | 1,353.00 |
| 2026-10-12 to 2026-10-18 | 2026-10-13 | 2026-10-16 | 856,948.00 | 780,978.00 | 75,970.00 |
| 2026-10-19 to 2026-10-25 | 2026-10-19 | 2026-10-23 | 725,158.00 | 691,165.00 | 33,993.00 |
| 2026-10-26 to 2026-11-01 | 2026-10-26 | 2026-10-30 | 805,531.00 | 836,417.00 | -30,886.00 |
| 2026-11-02 to 2026-11-08 | 2026-11-02 | 2026-11-06 | 958,944.00 | 1,000,228.00 | -41,284.00 |
| 2026-11-09 to 2026-11-15 | 2026-11-09 | 2026-11-13 | 704,409.00 | 690,111.00 | 14,298.00 |
| 2026-11-16 to 2026-11-22 | 2026-11-16 | 2026-11-20 | 880,289.00 | 924,150.00 | -43,861.00 |
| 2026-11-23 to 2026-11-29 | 2026-11-23 | 2026-11-27 | 814,720.00 | 729,876.00 | 84,844.00 |
| 2026-11-30 to 2026-12-06 | 2026-11-30 | 2026-12-03 | 923,108.00 | 1,000,589.00 | -77,481.00 |

## Changes

### PULL 2 vs PULL 1

new 180, gone 0, changed 0; PULL 1 has 7560 rows, PULL 2 has 7740 rows (7560 + 180 - 0 = 7740).

new keys: 180 rows on record_date 2026-12-03 (1 day(s)); all are in dts-cash-pull2.csv.

### PULL 3 vs PULL 2

no change (PULL 2: 7740 rows, PULL 3: 7740 rows).

## ACCEPTANCE

1. Each pull's PROOF quotes both raw total-counts, and that pull's CSV holds one row per request 2 row returned: see the pulls table and PROOF (rows held equals total-count for every good pull).
2. The three CSV files are attached as Rule 25 data files with exactly the listed columns (header-only only for a pull that failed as the TASK allows).
3. Top 10 lists, weekly nets, daily balance table, low, high and change are computed from the CSV and request 1 rows of the last good pull; the latest day's raw request 1 rows are quoted in PROOF.
4. The platform record holds a PULL 1: note and each later PULL note at least 24 hours after the one before, each with its CSV's row count and SHA-256; each good pull's source time is later than the previous one's.

## PROOF

User-Agent contact shown as [redacted]. Each request is one line: full request, UTC time, HTTP status (paged requests list their pages; every page's URL differs only in `page[number]`).

### PULL 1

Raw total-counts: request 1 = 168, request 2 = 7560; rows held: request 1 = 168, request 2 = 7560; CSV rows = 7560; sha256 ae4950f1ba3a7d7507ea409ee775f99504530570ec74dde5f277b72b9e6dfd4c.

Source time (first response): `Date: Fri, 04 Dec 2026 01:28:38 GMT`

```
Request 1: GET https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/dts/operating_cash_balance?filter=record_date:gte:2026-10-01&page[size]=100&page[number]=1 (page[number] 1 to 2, 2 pages) UTC 2026-12-04T01:28:38Z to 2026-12-04T01:28:38Z HTTP 200
Request 2: GET https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/dts/deposits_withdrawals_operating_cash?filter=record_date:gte:2026-10-01&page[size]=100&page[number]=1 (page[number] 1 to 76, 76 pages) UTC 2026-12-04T01:28:38Z to 2026-12-04T01:29:00Z HTTP 200
```

Per page (request, page, UTC time, HTTP status, attempt):

```
R1 p1 2026-12-04T01:28:38Z 200 a1
R1 p2 2026-12-04T01:28:38Z 200 a1
R2 p1 2026-12-04T01:28:38Z 200 a1
R2 p2 2026-12-04T01:28:38Z 200 a1
R2 p3 2026-12-04T01:28:39Z 200 a1
R2 p4 2026-12-04T01:28:39Z 200 a1
R2 p5 2026-12-04T01:28:39Z 200 a1
R2 p6 2026-12-04T01:28:40Z 200 a1
R2 p7 2026-12-04T01:28:40Z 200 a1
R2 p8 2026-12-04T01:28:40Z 200 a1
R2 p9 2026-12-04T01:28:40Z 200 a1
R2 p10 2026-12-04T01:28:41Z 200 a1
R2 p11 2026-12-04T01:28:41Z 200 a1
R2 p12 2026-12-04T01:28:41Z 200 a1
R2 p13 2026-12-04T01:28:41Z 200 a1
R2 p14 2026-12-04T01:28:42Z 200 a1
R2 p15 2026-12-04T01:28:42Z 200 a1
R2 p16 2026-12-04T01:28:43Z 200 a1
R2 p17 2026-12-04T01:28:43Z 200 a1
R2 p18 2026-12-04T01:28:43Z 200 a1
R2 p19 2026-12-04T01:28:44Z 200 a1
R2 p20 2026-12-04T01:28:44Z 200 a1
R2 p21 2026-12-04T01:28:44Z 200 a1
R2 p22 2026-12-04T01:28:44Z 200 a1
R2 p23 2026-12-04T01:28:45Z 200 a1
R2 p24 2026-12-04T01:28:45Z 200 a1
R2 p25 2026-12-04T01:28:45Z 200 a1
R2 p26 2026-12-04T01:28:45Z 200 a1
R2 p27 2026-12-04T01:28:45Z 200 a1
R2 p28 2026-12-04T01:28:46Z 200 a1
R2 p29 2026-12-04T01:28:46Z 200 a1
R2 p30 2026-12-04T01:28:46Z 200 a1
R2 p31 2026-12-04T01:28:47Z 200 a1
R2 p32 2026-12-04T01:28:47Z 200 a1
R2 p33 2026-12-04T01:28:47Z 200 a1
R2 p34 2026-12-04T01:28:47Z 200 a1
R2 p35 2026-12-04T01:28:48Z 200 a1
R2 p36 2026-12-04T01:28:48Z 200 a1
R2 p37 2026-12-04T01:28:48Z 200 a1
R2 p38 2026-12-04T01:28:48Z 200 a1
R2 p39 2026-12-04T01:28:49Z 200 a1
R2 p40 2026-12-04T01:28:49Z 200 a1
R2 p41 2026-12-04T01:28:50Z 200 a1
R2 p42 2026-12-04T01:28:50Z 200 a1
R2 p43 2026-12-04T01:28:50Z 200 a1
R2 p44 2026-12-04T01:28:51Z 200 a1
R2 p45 2026-12-04T01:28:51Z 200 a1
R2 p46 2026-12-04T01:28:51Z 200 a1
R2 p47 2026-12-04T01:28:52Z 200 a1
R2 p48 2026-12-04T01:28:52Z 200 a1
R2 p49 2026-12-04T01:28:52Z 200 a1
R2 p50 2026-12-04T01:28:52Z 200 a1
R2 p51 2026-12-04T01:28:53Z 200 a1
R2 p52 2026-12-04T01:28:53Z 200 a1
R2 p53 2026-12-04T01:28:53Z 200 a1
R2 p54 2026-12-04T01:28:54Z 200 a1
R2 p55 2026-12-04T01:28:54Z 200 a1
R2 p56 2026-12-04T01:28:54Z 200 a1
R2 p57 2026-12-04T01:28:54Z 200 a1
R2 p58 2026-12-04T01:28:55Z 200 a1
R2 p59 2026-12-04T01:28:55Z 200 a1
R2 p60 2026-12-04T01:28:55Z 200 a1
R2 p61 2026-12-04T01:28:56Z 200 a1
R2 p62 2026-12-04T01:28:56Z 200 a1
R2 p63 2026-12-04T01:28:56Z 200 a1
R2 p64 2026-12-04T01:28:56Z 200 a1
R2 p65 2026-12-04T01:28:57Z 200 a1
R2 p66 2026-12-04T01:28:57Z 200 a1
R2 p67 2026-12-04T01:28:57Z 200 a1
R2 p68 2026-12-04T01:28:57Z 200 a1
R2 p69 2026-12-04T01:28:58Z 200 a1
R2 p70 2026-12-04T01:28:58Z 200 a1
R2 p71 2026-12-04T01:28:58Z 200 a1
R2 p72 2026-12-04T01:28:59Z 200 a1
R2 p73 2026-12-04T01:28:59Z 200 a1
R2 p74 2026-12-04T01:28:59Z 200 a1
R2 p75 2026-12-04T01:28:59Z 200 a1
R2 p76 2026-12-04T01:29:00Z 200 a1
```

### PULL 2

Raw total-counts: request 1 = 172, request 2 = 7740; rows held: request 1 = 172, request 2 = 7740; CSV rows = 7740; sha256 a574e70c47ecf78c0448130300a3b2ddc7fee7f22ca98a416cd37dbb2406c4f2.

Source time (first response): `Date: Sat, 05 Dec 2026 01:34:25 GMT`

```
Request 1: GET https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/dts/operating_cash_balance?filter=record_date:gte:2026-10-01&page[size]=100&page[number]=1 (page[number] 1 to 2, 2 pages) UTC 2026-12-05T01:34:25Z to 2026-12-05T01:34:25Z HTTP 200
Request 2: GET https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/dts/deposits_withdrawals_operating_cash?filter=record_date:gte:2026-10-01&page[size]=100&page[number]=1 (page[number] 1 to 78, 78 pages) UTC 2026-12-05T01:34:26Z to 2026-12-05T01:34:46Z HTTP 200
```

Per page (request, page, UTC time, HTTP status, attempt):

```
R1 p1 2026-12-05T01:34:25Z 200 a1
R1 p2 2026-12-05T01:34:25Z 200 a1
R2 p1 2026-12-05T01:34:26Z 200 a1
R2 p2 2026-12-05T01:34:26Z 200 a1
R2 p3 2026-12-05T01:34:26Z 200 a1
R2 p4 2026-12-05T01:34:26Z 200 a1
R2 p5 2026-12-05T01:34:27Z 200 a1
R2 p6 2026-12-05T01:34:27Z 200 a1
R2 p7 2026-12-05T01:34:27Z 200 a1
R2 p8 2026-12-05T01:34:27Z 200 a1
R2 p9 2026-12-05T01:34:28Z 200 a1
R2 p10 2026-12-05T01:34:28Z 200 a1
R2 p11 2026-12-05T01:34:28Z 200 a1
R2 p12 2026-12-05T01:34:28Z 200 a1
R2 p13 2026-12-05T01:34:28Z 200 a1
R2 p14 2026-12-05T01:34:29Z 200 a1
R2 p15 2026-12-05T01:34:29Z 200 a1
R2 p16 2026-12-05T01:34:29Z 200 a1
R2 p17 2026-12-05T01:34:29Z 200 a1
R2 p18 2026-12-05T01:34:30Z 200 a1
R2 p19 2026-12-05T01:34:30Z 200 a1
R2 p20 2026-12-05T01:34:30Z 200 a1
R2 p21 2026-12-05T01:34:31Z 200 a1
R2 p22 2026-12-05T01:34:31Z 200 a1
R2 p23 2026-12-05T01:34:31Z 200 a1
R2 p24 2026-12-05T01:34:31Z 200 a1
R2 p25 2026-12-05T01:34:32Z 200 a1
R2 p26 2026-12-05T01:34:32Z 200 a1
R2 p27 2026-12-05T01:34:32Z 200 a1
R2 p28 2026-12-05T01:34:33Z 200 a1
R2 p29 2026-12-05T01:34:33Z 200 a1
R2 p30 2026-12-05T01:34:33Z 200 a1
R2 p31 2026-12-05T01:34:33Z 200 a1
R2 p32 2026-12-05T01:34:34Z 200 a1
R2 p33 2026-12-05T01:34:34Z 200 a1
R2 p34 2026-12-05T01:34:34Z 200 a1
R2 p35 2026-12-05T01:34:34Z 200 a1
R2 p36 2026-12-05T01:34:35Z 200 a1
R2 p37 2026-12-05T01:34:35Z 200 a1
R2 p38 2026-12-05T01:34:35Z 200 a1
R2 p39 2026-12-05T01:34:35Z 200 a1
R2 p40 2026-12-05T01:34:36Z 200 a1
R2 p41 2026-12-05T01:34:36Z 200 a1
R2 p42 2026-12-05T01:34:36Z 200 a1
R2 p43 2026-12-05T01:34:36Z 200 a1
R2 p44 2026-12-05T01:34:37Z 200 a1
R2 p45 2026-12-05T01:34:37Z 200 a1
R2 p46 2026-12-05T01:34:37Z 200 a1
R2 p47 2026-12-05T01:34:37Z 200 a1
R2 p48 2026-12-05T01:34:38Z 200 a1
R2 p49 2026-12-05T01:34:38Z 200 a1
R2 p50 2026-12-05T01:34:38Z 200 a1
R2 p51 2026-12-05T01:34:39Z 200 a1
R2 p52 2026-12-05T01:34:39Z 200 a1
R2 p53 2026-12-05T01:34:39Z 200 a1
R2 p54 2026-12-05T01:34:39Z 200 a1
R2 p55 2026-12-05T01:34:40Z 200 a1
R2 p56 2026-12-05T01:34:40Z 200 a1
R2 p57 2026-12-05T01:34:40Z 200 a1
R2 p58 2026-12-05T01:34:41Z 200 a1
R2 p59 2026-12-05T01:34:41Z 200 a1
R2 p60 2026-12-05T01:34:41Z 200 a1
R2 p61 2026-12-05T01:34:42Z 200 a1
R2 p62 2026-12-05T01:34:42Z 200 a1
R2 p63 2026-12-05T01:34:42Z 200 a1
R2 p64 2026-12-05T01:34:42Z 200 a1
R2 p65 2026-12-05T01:34:43Z 200 a1
R2 p66 2026-12-05T01:34:43Z 200 a1
R2 p67 2026-12-05T01:34:43Z 200 a1
R2 p68 2026-12-05T01:34:43Z 200 a1
R2 p69 2026-12-05T01:34:44Z 200 a1
R2 p70 2026-12-05T01:34:44Z 200 a1
R2 p71 2026-12-05T01:34:44Z 200 a1
R2 p72 2026-12-05T01:34:44Z 200 a1
R2 p73 2026-12-05T01:34:45Z 200 a1
R2 p74 2026-12-05T01:34:45Z 200 a1
R2 p75 2026-12-05T01:34:45Z 200 a1
R2 p76 2026-12-05T01:34:45Z 200 a1
R2 p77 2026-12-05T01:34:46Z 200 a1
R2 p78 2026-12-05T01:34:46Z 200 a1
```

### PULL 3

Raw total-counts: request 1 = 172, request 2 = 7740; rows held: request 1 = 172, request 2 = 7740; CSV rows = 7740; sha256 a574e70c47ecf78c0448130300a3b2ddc7fee7f22ca98a416cd37dbb2406c4f2.

Source time (first response): `Date: Sun, 06 Dec 2026 01:43:59 GMT`

```
Request 1: GET https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/dts/operating_cash_balance?filter=record_date:gte:2026-10-01&page[size]=100&page[number]=1 (page[number] 1 to 2, 2 pages) UTC 2026-12-06T01:43:58Z to 2026-12-06T01:43:59Z HTTP 200
Request 2: GET https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/dts/deposits_withdrawals_operating_cash?filter=record_date:gte:2026-10-01&page[size]=100&page[number]=1 (page[number] 1 to 78, 78 pages) UTC 2026-12-06T01:43:59Z to 2026-12-06T01:44:19Z HTTP 200
```

Per page (request, page, UTC time, HTTP status, attempt):

```
R1 p1 2026-12-06T01:43:58Z 200 a1
R1 p2 2026-12-06T01:43:59Z 200 a1
R2 p1 2026-12-06T01:43:59Z 200 a1
R2 p2 2026-12-06T01:43:59Z 200 a1
R2 p3 2026-12-06T01:43:59Z 200 a1
R2 p4 2026-12-06T01:43:59Z 200 a1
R2 p5 2026-12-06T01:44:00Z 200 a1
R2 p6 2026-12-06T01:44:00Z 200 a1
R2 p7 2026-12-06T01:44:00Z 200 a1
R2 p8 2026-12-06T01:44:00Z 200 a1
R2 p9 2026-12-06T01:44:01Z 200 a1
R2 p10 2026-12-06T01:44:01Z 200 a1
R2 p11 2026-12-06T01:44:01Z 200 a1
R2 p12 2026-12-06T01:44:02Z 200 a1
R2 p13 2026-12-06T01:44:02Z 200 a1
R2 p14 2026-12-06T01:44:02Z 200 a1
R2 p15 2026-12-06T01:44:02Z 200 a1
R2 p16 2026-12-06T01:44:02Z 200 a1
R2 p17 2026-12-06T01:44:03Z 200 a1
R2 p18 2026-12-06T01:44:03Z 200 a1
R2 p19 2026-12-06T01:44:03Z 200 a1
R2 p20 2026-12-06T01:44:04Z 200 a1
R2 p21 2026-12-06T01:44:04Z 200 a1
R2 p22 2026-12-06T01:44:04Z 200 a1
R2 p23 2026-12-06T01:44:04Z 200 a1
R2 p24 2026-12-06T01:44:05Z 200 a1
R2 p25 2026-12-06T01:44:05Z 200 a1
R2 p26 2026-12-06T01:44:05Z 200 a1
R2 p27 2026-12-06T01:44:05Z 200 a1
R2 p28 2026-12-06T01:44:06Z 200 a1
R2 p29 2026-12-06T01:44:06Z 200 a1
R2 p30 2026-12-06T01:44:06Z 200 a1
R2 p31 2026-12-06T01:44:06Z 200 a1
R2 p32 2026-12-06T01:44:07Z 200 a1
R2 p33 2026-12-06T01:44:07Z 200 a1
R2 p34 2026-12-06T01:44:07Z 200 a1
R2 p35 2026-12-06T01:44:07Z 200 a1
R2 p36 2026-12-06T01:44:07Z 200 a1
R2 p37 2026-12-06T01:44:08Z 200 a1
R2 p38 2026-12-06T01:44:08Z 200 a1
R2 p39 2026-12-06T01:44:08Z 200 a1
R2 p40 2026-12-06T01:44:08Z 200 a1
R2 p41 2026-12-06T01:44:09Z 200 a1
R2 p42 2026-12-06T01:44:09Z 200 a1
R2 p43 2026-12-06T01:44:09Z 200 a1
R2 p44 2026-12-06T01:44:09Z 200 a1
R2 p45 2026-12-06T01:44:09Z 200 a1
R2 p46 2026-12-06T01:44:10Z 200 a1
R2 p47 2026-12-06T01:44:10Z 200 a1
R2 p48 2026-12-06T01:44:10Z 200 a1
R2 p49 2026-12-06T01:44:11Z 200 a1
R2 p50 2026-12-06T01:44:11Z 200 a1
R2 p51 2026-12-06T01:44:11Z 200 a1
R2 p52 2026-12-06T01:44:11Z 200 a1
R2 p53 2026-12-06T01:44:12Z 200 a1
R2 p54 2026-12-06T01:44:12Z 200 a1
R2 p55 2026-12-06T01:44:13Z 200 a1
R2 p56 2026-12-06T01:44:13Z 200 a1
R2 p57 2026-12-06T01:44:13Z 200 a1
R2 p58 2026-12-06T01:44:13Z 200 a1
R2 p59 2026-12-06T01:44:14Z 200 a1
R2 p60 2026-12-06T01:44:14Z 200 a1
R2 p61 2026-12-06T01:44:14Z 200 a1
R2 p62 2026-12-06T01:44:14Z 200 a1
R2 p63 2026-12-06T01:44:15Z 200 a1
R2 p64 2026-12-06T01:44:15Z 200 a1
R2 p65 2026-12-06T01:44:15Z 200 a1
R2 p66 2026-12-06T01:44:15Z 200 a1
R2 p67 2026-12-06T01:44:16Z 200 a1
R2 p68 2026-12-06T01:44:16Z 200 a1
R2 p69 2026-12-06T01:44:16Z 200 a1
R2 p70 2026-12-06T01:44:16Z 200 a1
R2 p71 2026-12-06T01:44:17Z 200 a1
R2 p72 2026-12-06T01:44:17Z 200 a1
R2 p73 2026-12-06T01:44:17Z 200 a1
R2 p74 2026-12-06T01:44:18Z 200 a1
R2 p75 2026-12-06T01:44:18Z 200 a1
R2 p76 2026-12-06T01:44:18Z 200 a1
R2 p77 2026-12-06T01:44:19Z 200 a1
R2 p78 2026-12-06T01:44:19Z 200 a1
```

### PULL 3 raw request 1 rows of the latest day (2026-12-03), as returned

```
{"record_date":"2026-12-03","account_type":"Treasury General Account (TGA) Opening Balance","close_today_bal":"null","open_today_bal":"944665","open_month_bal":"1031763","open_fiscal_year_bal":"984046","table_nbr":"I","table_nm":"Operating Cash Balance","sub_table_name":"Cash Balance Details","src_line_nbr":"1","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"12","record_calendar_day":"03"}
{"record_date":"2026-12-03","account_type":"Total TGA Deposits (Table II)","close_today_bal":"null","open_today_bal":"291779","open_month_bal":"649322","open_fiscal_year_bal":"7728766","table_nbr":"I","table_nm":"Operating Cash Balance","sub_table_name":"Cash Balance Details","src_line_nbr":"2","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"12","record_calendar_day":"03"}
{"record_date":"2026-12-03","account_type":"Total TGA Withdrawals (Table II) (-)","close_today_bal":"null","open_today_bal":"348317","open_month_bal":"792958","open_fiscal_year_bal":"7824685","table_nbr":"I","table_nm":"Operating Cash Balance","sub_table_name":"Cash Balance Details","src_line_nbr":"3","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"12","record_calendar_day":"03"}
{"record_date":"2026-12-03","account_type":"Treasury General Account (TGA) Closing Balance","close_today_bal":"null","open_today_bal":"888126","open_month_bal":"888126","open_fiscal_year_bal":"888126","table_nbr":"I","table_nm":"Operating Cash Balance","sub_table_name":"Cash Balance Details","src_line_nbr":"4","record_fiscal_year":"2027","record_fiscal_quarter":"1","record_calendar_year":"2026","record_calendar_quarter":"4","record_calendar_month":"12","record_calendar_day":"03"}
```
