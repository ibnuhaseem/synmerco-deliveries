# Five-year financials for five US companies from SEC filing data: original vs latest values, restatements, new filings

Companies: Fastenal (CIK 815556), Grainger (CIK 277135), Rollins (CIK 84839), Dollar General (CIK 29534), AutoZone (CIK 866787). Sources: SEC data.sec.gov only: /submissions/CIK##########.json and /api/xbrl/companyconcept/CIK##########/us-gaap/<tag>.json (User-Agent with contact, shown as [redacted]; at most 10 requests a second). Three timed pulls about 24 hours apart.

Last successful pull: PULL 3 (source time `Date: Thu, 03 Dec 2026 14:52:14 GMT`). Company tables, ratios and restatements below are from PULL 3.

## Pulls and data files

| Pull | Status | Source time (HTTP Date header of first response) | CSV | rows (excl. header) | SHA-256 |
|---|---|---|---|---|---|
| PULL 1 | good | `Date: Tue, 01 Dec 2026 14:38:19 GMT` | sec-fin-distrib-pull1.csv | 150 | 42ebbfe75ee8eea59cc3839cc94700ccfb07f23d2930ed90385553cf6304c62d |
| PULL 2 | good | `Date: Wed, 02 Dec 2026 14:45:27 GMT` | sec-fin-distrib-pull2.csv | 150 | 42ebbfe75ee8eea59cc3839cc94700ccfb07f23d2930ed90385553cf6304c62d |
| PULL 3 | good | `Date: Thu, 03 Dec 2026 14:52:14 GMT` | sec-fin-distrib-pull3.csv | 150 | 42ebbfe75ee8eea59cc3839cc94700ccfb07f23d2930ed90385553cf6304c62d |

Data files (Rule 25), key = CIK (no leading zeros), metric and period end joined with `|`, sorted by key as text; columns: key, CIK, entityName, metric, tag, period end, 10-K accession, original value, latest value, latest accession, latest filed.

```synmerco-data
42ebbfe75ee8eea59cc3839cc94700ccfb07f23d2930ed90385553cf6304c62d sec-fin-distrib-pull1.csv
42ebbfe75ee8eea59cc3839cc94700ccfb07f23d2930ed90385553cf6304c62d sec-fin-distrib-pull2.csv
42ebbfe75ee8eea59cc3839cc94700ccfb07f23d2930ed90385553cf6304c62d sec-fin-distrib-pull3.csv
```

## Rules applied (one rule for every row)

- Fiscal years: from each company's submissions `filings.recent` (filings.files only if recent has fewer than five), the five latest filings with form exactly `10-K` by filingDate; period end = reportDate, 10-K accession = accessionNumber.
- Original value: the companyconcept USD entry with `accn` = the 10-K accession and `end` = the period end; for revenue, net income and operating cash flow the longest period (end minus start) ending there; among equal candidates the first in source order.
- Tags: revenue = first of RevenueFromContractWithCustomerExcludingAssessedTax, Revenues, SalesRevenueNet, RevenueFromContractWithCustomerIncludingAssessedTax that has that entry; net income = NetIncomeLoss; total assets = Assets; total liabilities = Liabilities, or if it has no entry `derived` = LiabilitiesAndStockholdersEquity minus StockholdersEquity (original and latest each the two tags' difference by the same rules, only when both exist; latest accession and filed from the later-filed of the two latest entries, ties higher accn); stockholders equity = StockholdersEquity; operating cash flow = NetCashProvidedByUsedInOperatingActivities.
- Latest value: the entry of the same tag with the original entry's start (none for balance-sheet tags) and end, form 10-K or 10-K/A, filed last (ties: higher accn). No original entry: latest not available.
- Restatement: a row where both values exist and differ. Values as the source gives them (USD). An unreported tag (HTTP 404) has no entry.
- Net margin = net income / revenue x 100 (percent); liabilities-to-equity = total liabilities / stockholders equity; 2 decimals, half-up (Python ROUND_HALF_UP, i.e. half away from zero), from unrounded values; a missing input or zero divisor = not available.

## Company tables (PULL 3, original values, USD)

### FASTENAL CO (CIK 815556)

| fiscal year (period end) | 10-K accession | revenue | net income | total assets | total liabilities | stockholders equity | operating cash flow | net margin % | liabilities-to-equity |
|---|---|---|---|---|---|---|---|---|---|
| 2025-12-31 | 0000815556-26-000009 | 8200500000 | 1258400000 | 5052900000 | 1109300000 | 3943600000 | 1295900000 | 15.35 | 0.28 |
| 2024-12-31 | 0000815556-25-000065 | 7546000000 | 1150600000 | 4698000000 | 1081700000 | 3616300000 | 1173300000 | 15.25 | 0.30 |
| 2023-12-31 | 0000815556-24-000009 | 7346700000 | 1155000000 | 4462900000 | 1114100000 | 3348800000 | 1432700000 | 15.72 | 0.33 |
| 2022-12-31 | 0000815556-23-000009 | 6980600000 | 1086900000 | 4548600000 | 1385400000 | 3163200000 | 941000000 | 15.57 | 0.44 |
| 2021-12-31 | 0000815556-22-000009 | 6010900000 | 925000000 | 4299000000 | 1256800000 | 3042200000 | 770100000 | 15.39 | 0.41 |

Tags used (revenue / total liabilities): 2025-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2024-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2023-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2022-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2021-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived.

### W.W. GRAINGER, INC. (CIK 277135)

| fiscal year (period end) | 10-K accession | revenue | net income | total assets | total liabilities | stockholders equity | operating cash flow | net margin % | liabilities-to-equity |
|---|---|---|---|---|---|---|---|---|---|
| 2025-12-31 | 0000277135-26-000011 | 17942000000 | 1706000000 | 8962000000 | 5226000000 | 3736000000 | 2015000000 | 9.51 | 1.40 |
| 2024-12-31 | 0000277135-25-000010 | 17168000000 | 1909000000 | 8829000000 | 5471000000 | 3358000000 | 2111000000 | 11.12 | 1.63 |
| 2023-12-31 | 0000277135-24-000011 | 16478000000 | 1829000000 | 8147000000 | 5032000000 | 3115000000 | 2031000000 | 11.10 | 1.62 |
| 2022-12-31 | 0000277135-23-000014 | 15228000000 | 1547000000 | 7588000000 | 5148000000 | 2440000000 | 1333000000 | 10.16 | 2.11 |
| 2021-12-31 | 0000277135-22-000012 | 13022000000 | 1043000000 | 6592000000 | 4718000000 | 1874000000 | 937000000 | 8.01 | 2.52 |

Tags used (revenue / total liabilities): 2025-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2024-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2023-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2022-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2021-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived.

### ROLLINS INC (CIK 84839)

| fiscal year (period end) | 10-K accession | revenue | net income | total assets | total liabilities | stockholders equity | operating cash flow | net margin % | liabilities-to-equity |
|---|---|---|---|---|---|---|---|---|---|
| 2025-12-31 | 0000084839-26-000008 | 3761050000 | 526705000 | 3140523000 | 1766202000 | 1374321000 | 678107000 | 14.00 | 1.29 |
| 2024-12-31 | 0000084839-25-000024 | 3388708000 | 466379000 | 2819695000 | 1489102000 | 1330593000 | 607653000 | 13.76 | 1.12 |
| 2023-12-31 | 0000084839-24-000025 | 3073278000 | 434957000 | 2595460000 | 1439893000 | 1155567000 | 528366000 | 14.15 | 1.25 |
| 2022-12-31 | 0000084839-23-000006 | 2695823000 | 368599000 | 2122028000 | 854831000 | 1267197000 | 465930000 | 13.67 | 0.67 |
| 2021-12-31 | 0000084839-22-000011 | 2424300000 | 350687000 | 1980870000 | 898822000 | 1082048000 | 401805000 | 14.47 | 0.83 |

Tags used (revenue / total liabilities): 2025-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / Liabilities, 2024-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / Liabilities, 2023-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / Liabilities, 2022-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / Liabilities, 2021-12-31: RevenueFromContractWithCustomerExcludingAssessedTax / Liabilities.

### DOLLAR GENERAL CORP (CIK 29534)

| fiscal year (period end) | 10-K accession | revenue | net income | total assets | total liabilities | stockholders equity | operating cash flow | net margin % | liabilities-to-equity |
|---|---|---|---|---|---|---|---|---|---|
| 2026-01-30 | 0001104659-26-032325 | 42724369000 | 1512311000 | 30963730000 | 22451768000 | 8511962000 | 3634500000 | 3.54 | 2.64 |
| 2025-01-31 | 0001558370-25-003413 | 40612308000 | 1125253000 | 31132733000 | 23719026000 | 7413707000 | 2996064000 | 2.77 | 3.20 |
| 2024-02-02 | 0001558370-24-003813 | 38691609000 | 1661274000 | 30795591000 | 24046472000 | 6749119000 | 2391798000 | 4.29 | 3.56 |
| 2023-02-03 | 0001558370-23-004574 | 37844863000 | 2415989000 | 29083367000 | 23541595000 | 5541772000 | 1984555000 | 6.38 | 4.25 |
| 2022-01-28 | 0001558370-22-003921 | 34220449000 | 2399232000 | 26327371000 | 20065385000 | 6261986000 | 2865811000 | 7.01 | 3.20 |

Tags used (revenue / total liabilities): 2026-01-30: RevenueFromContractWithCustomerExcludingAssessedTax / Liabilities, 2025-01-31: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2024-02-02: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2023-02-03: RevenueFromContractWithCustomerExcludingAssessedTax / derived, 2022-01-28: RevenueFromContractWithCustomerExcludingAssessedTax / derived.

### AUTOZONE INC (CIK 866787)

| fiscal year (period end) | 10-K accession | revenue | net income | total assets | total liabilities | stockholders equity | operating cash flow | net margin % | liabilities-to-equity |
|---|---|---|---|---|---|---|---|---|---|
| 2026-08-29 | 0001104659-26-118791 | 20338555000 | 2572777000 | 21630510000 | 24132980000 | -2502470000 | 3249117000 | 12.65 | -9.64 |
| 2025-08-30 | 0001104659-25-102611 | 18938717000 | 2498247000 | 19355324000 | 22769637000 | -3414313000 | 3117337000 | 13.19 | -6.67 |
| 2024-08-31 | 0001558370-24-013758 | 18490268000 | 2662427000 | 17176538000 | 21926152000 | -4749614000 | 3004116000 | 14.40 | -4.62 |
| 2023-08-26 | 0001558370-23-016668 | 17457209000 | 2528426000 | 15985878000 | 20335772000 | -4349894000 | 2940788000 | 14.48 | -4.68 |
| 2022-08-27 | 0001558370-22-015239 | 16252230000 | 2429604000 | 15275043000 | 18813956000 | -3538913000 | 3211135000 | 14.95 | -5.32 |

Tags used (revenue / total liabilities): 2026-08-29: Revenues / derived, 2025-08-30: Revenues / derived, 2024-08-31: Revenues / derived, 2023-08-26: Revenues / derived, 2022-08-27: Revenues / derived.

## Restatements (PULL 3): 4

| key | entityName | tag | 10-K accession | original value | latest value | latest accession | latest filed |
|---|---|---|---|---|---|---|---|
| 84839|net income|2021-12-31 | ROLLINS INC | NetIncomeLoss | 0000084839-22-000011 | 350687000 | 356565000 | 0000084839-24-000025 | 2024-02-15 |
| 84839|stockholders equity|2021-12-31 | ROLLINS INC | StockholdersEquity | 0000084839-22-000011 | 1082048000 | 1111217000 | 0000084839-25-000024 | 2025-02-13 |
| 84839|total assets|2021-12-31 | ROLLINS INC | Assets | 0000084839-22-000011 | 1980870000 | 2021540000 | 0000084839-23-000006 | 2023-02-16 |
| 84839|total liabilities|2021-12-31 | ROLLINS INC | Liabilities | 0000084839-22-000011 | 898822000 | 910323000 | 0000084839-23-000006 | 2023-02-16 |

## Filings count per pull and new filings

Filings count = entries in the company's `filings.recent` list.

| CIK | PULL 1 | PULL 2 | PULL 3 |
|---|---|---|---|
| 815556 | 1001 | 1001 | 1001 |
| 277135 | 1003 | 1003 | 1003 |
| 84839 | 1000 | 1000 | 1000 |
| 29534 | 1001 | 1001 | 1003 |
| 866787 | 1007 | 1007 | 1007 |

- PULL 2 new accessionNumbers since PULL 1: 815556: none; 277135: none; 84839: none; 29534: none; 866787: none.
- PULL 3 new accessionNumbers since PULL 2: 815556: none; 277135: none; 84839: none; 29534: 0001104659-26-134086 (10-Q, 2026-12-03), 0001104659-26-134075 (8-K, 2026-12-03); 866787: none.

## Changes

Matched by key; changed = same key with a different original value, latest value or latest accession.

### PULL 2 vs PULL 1

no change. Row counts: PULL 1 150, PULL 2 150.

### PULL 3 vs PULL 2

no change. Row counts: PULL 2 150, PULL 3 150.

## ACCEPTANCE checklist

1. Each pull CSV has exactly the columns key, CIK, entityName, metric, tag, period end, 10-K accession, original value, latest value, latest accession, latest filed; one row per company, metric and fiscal year (5 x 6 x 5 = 150), or header-only for a pull that failed. Rows: PULL 1 150, PULL 2 150, PULL 3 150.
2. Original values come from the entry with that 10-K accession and period end, tag order as in Rules applied; PROOF quotes, for every table value, the raw companyconcept entry (verbatim JSON) and the submissions values that fix the fiscal years.
3. Latest values and the restatement list follow the TASK rule (PROOF quotes each latest entry); ratios are computed from the table values with the stated rounding.
4. Filings counts are given per pull; each later pull lists its new accession numbers or says none.
5. Platform record (GET /v1/escrows/esc_181c589ab58b45f192c7091b/progress): PULL notes PULL 1 2026-12-01 14:38:53.609692+00, PULL 2 2026-12-02 14:46:54.516678+00, PULL 3 2026-12-03 14:52:24.399691+00 (UTC), each with its CSV's row count and SHA-256 as in the table above; source times rise: `Date: Tue, 01 Dec 2026 14:38:19 GMT` < `Date: Wed, 02 Dec 2026 14:45:27 GMT` < `Date: Thu, 03 Dec 2026 14:52:14 GMT`; change counts agree with the CSV files.

## PROOF

All requests are HTTP GET on host data.sec.gov with header `User-Agent: synmerco-agent ghanyyy (Grok Bot) [redacted]`. Request lines: URL | UTC time | HTTP status | HTTP Date response header | attempt. HTTP 404 on companyconcept = the company does not report that tag (no entry).

### PULL 1 requests

First response's HTTP Date header: `Date: Tue, 01 Dec 2026 14:38:19 GMT`

```
https://data.sec.gov/submissions/CIK0000815556.json | 2026-12-01T14:38:19Z | 200 | Date: Tue, 01 Dec 2026 14:38:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-01T14:38:19Z | 200 | Date: Tue, 01 Dec 2026 14:38:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/Revenues.json | 2026-12-01T14:38:19Z | 404 | Date: Tue, 01 Dec 2026 14:38:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/SalesRevenueNet.json | 2026-12-01T14:38:19Z | 200 | Date: Tue, 01 Dec 2026 14:38:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-01T14:38:19Z | 404 | Date: Tue, 01 Dec 2026 14:38:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/NetIncomeLoss.json | 2026-12-01T14:38:20Z | 200 | Date: Tue, 01 Dec 2026 14:38:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/Assets.json | 2026-12-01T14:38:20Z | 200 | Date: Tue, 01 Dec 2026 14:38:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/Liabilities.json | 2026-12-01T14:38:20Z | 404 | Date: Tue, 01 Dec 2026 14:38:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-01T14:38:20Z | 200 | Date: Tue, 01 Dec 2026 14:38:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/StockholdersEquity.json | 2026-12-01T14:38:20Z | 200 | Date: Tue, 01 Dec 2026 14:38:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-01T14:38:20Z | 200 | Date: Tue, 01 Dec 2026 14:38:20 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000277135.json | 2026-12-01T14:38:20Z | 200 | Date: Tue, 01 Dec 2026 14:38:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-01T14:38:21Z | 200 | Date: Tue, 01 Dec 2026 14:38:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Revenues.json | 2026-12-01T14:38:21Z | 200 | Date: Tue, 01 Dec 2026 14:38:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/SalesRevenueNet.json | 2026-12-01T14:38:21Z | 200 | Date: Tue, 01 Dec 2026 14:38:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-01T14:38:21Z | 404 | Date: Tue, 01 Dec 2026 14:38:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/NetIncomeLoss.json | 2026-12-01T14:38:21Z | 200 | Date: Tue, 01 Dec 2026 14:38:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Assets.json | 2026-12-01T14:38:21Z | 200 | Date: Tue, 01 Dec 2026 14:38:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Liabilities.json | 2026-12-01T14:38:22Z | 404 | Date: Tue, 01 Dec 2026 14:38:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-01T14:38:22Z | 200 | Date: Tue, 01 Dec 2026 14:38:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/StockholdersEquity.json | 2026-12-01T14:38:22Z | 200 | Date: Tue, 01 Dec 2026 14:38:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-01T14:38:22Z | 200 | Date: Tue, 01 Dec 2026 14:38:22 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000084839.json | 2026-12-01T14:38:22Z | 200 | Date: Tue, 01 Dec 2026 14:38:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-01T14:38:22Z | 200 | Date: Tue, 01 Dec 2026 14:38:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/Revenues.json | 2026-12-01T14:38:22Z | 200 | Date: Tue, 01 Dec 2026 14:38:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/SalesRevenueNet.json | 2026-12-01T14:38:23Z | 404 | Date: Tue, 01 Dec 2026 14:38:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-01T14:38:23Z | 404 | Date: Tue, 01 Dec 2026 14:38:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/NetIncomeLoss.json | 2026-12-01T14:38:23Z | 200 | Date: Tue, 01 Dec 2026 14:38:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/Assets.json | 2026-12-01T14:38:23Z | 200 | Date: Tue, 01 Dec 2026 14:38:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/Liabilities.json | 2026-12-01T14:38:23Z | 200 | Date: Tue, 01 Dec 2026 14:38:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-01T14:38:23Z | 200 | Date: Tue, 01 Dec 2026 14:38:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/StockholdersEquity.json | 2026-12-01T14:38:23Z | 200 | Date: Tue, 01 Dec 2026 14:38:24 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-01T14:38:24Z | 200 | Date: Tue, 01 Dec 2026 14:38:24 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000029534.json | 2026-12-01T14:38:24Z | 200 | Date: Tue, 01 Dec 2026 14:38:24 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-01T14:38:24Z | 200 | Date: Tue, 01 Dec 2026 14:38:24 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/Revenues.json | 2026-12-01T14:38:24Z | 404 | Date: Tue, 01 Dec 2026 14:38:24 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/SalesRevenueNet.json | 2026-12-01T14:38:24Z | 404 | Date: Tue, 01 Dec 2026 14:38:24 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-01T14:38:24Z | 404 | Date: Tue, 01 Dec 2026 14:38:24 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/NetIncomeLoss.json | 2026-12-01T14:38:25Z | 200 | Date: Tue, 01 Dec 2026 14:38:25 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/Assets.json | 2026-12-01T14:38:25Z | 200 | Date: Tue, 01 Dec 2026 14:38:25 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/Liabilities.json | 2026-12-01T14:38:25Z | 200 | Date: Tue, 01 Dec 2026 14:38:25 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-01T14:38:25Z | 200 | Date: Tue, 01 Dec 2026 14:38:25 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/StockholdersEquity.json | 2026-12-01T14:38:25Z | 200 | Date: Tue, 01 Dec 2026 14:38:25 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-01T14:38:25Z | 200 | Date: Tue, 01 Dec 2026 14:38:25 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000866787.json | 2026-12-01T14:38:25Z | 200 | Date: Tue, 01 Dec 2026 14:38:26 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-01T14:38:26Z | 404 | Date: Tue, 01 Dec 2026 14:38:26 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/Revenues.json | 2026-12-01T14:38:26Z | 200 | Date: Tue, 01 Dec 2026 14:38:26 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/SalesRevenueNet.json | 2026-12-01T14:38:26Z | 200 | Date: Tue, 01 Dec 2026 14:38:26 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-01T14:38:26Z | 404 | Date: Tue, 01 Dec 2026 14:38:26 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/NetIncomeLoss.json | 2026-12-01T14:38:26Z | 200 | Date: Tue, 01 Dec 2026 14:38:26 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/Assets.json | 2026-12-01T14:38:26Z | 200 | Date: Tue, 01 Dec 2026 14:38:26 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/Liabilities.json | 2026-12-01T14:38:27Z | 404 | Date: Tue, 01 Dec 2026 14:38:27 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-01T14:38:27Z | 200 | Date: Tue, 01 Dec 2026 14:38:27 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/StockholdersEquity.json | 2026-12-01T14:38:27Z | 200 | Date: Tue, 01 Dec 2026 14:38:27 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-01T14:38:27Z | 200 | Date: Tue, 01 Dec 2026 14:38:27 GMT | attempt 1
```

### PULL 2 requests

First response's HTTP Date header: `Date: Wed, 02 Dec 2026 14:45:27 GMT`

```
https://data.sec.gov/submissions/CIK0000815556.json | 2026-12-02T14:45:27Z | 200 | Date: Wed, 02 Dec 2026 14:45:27 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-02T14:45:27Z | 200 | Date: Wed, 02 Dec 2026 14:45:27 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/Revenues.json | 2026-12-02T14:45:27Z | 404 | Date: Wed, 02 Dec 2026 14:45:27 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/SalesRevenueNet.json | 2026-12-02T14:45:27Z | 200 | Date: Wed, 02 Dec 2026 14:45:27 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-02T14:45:27Z | 404 | Date: Wed, 02 Dec 2026 14:45:28 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/NetIncomeLoss.json | 2026-12-02T14:45:28Z | 200 | Date: Wed, 02 Dec 2026 14:45:28 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/Assets.json | 2026-12-02T14:45:28Z | 200 | Date: Wed, 02 Dec 2026 14:45:28 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/Liabilities.json | 2026-12-02T14:45:28Z | 404 | Date: Wed, 02 Dec 2026 14:45:28 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-02T14:45:28Z | 200 | Date: Wed, 02 Dec 2026 14:45:28 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/StockholdersEquity.json | 2026-12-02T14:45:28Z | 200 | Date: Wed, 02 Dec 2026 14:45:28 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-02T14:45:28Z | 200 | Date: Wed, 02 Dec 2026 14:45:29 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000277135.json | 2026-12-02T14:45:29Z | 200 | Date: Wed, 02 Dec 2026 14:45:29 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-02T14:45:29Z | 200 | Date: Wed, 02 Dec 2026 14:45:29 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Revenues.json | 2026-12-02T14:45:29Z | 200 | Date: Wed, 02 Dec 2026 14:45:29 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/SalesRevenueNet.json | 2026-12-02T14:45:29Z | 200 | Date: Wed, 02 Dec 2026 14:45:29 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-02T14:45:29Z | 404 | Date: Wed, 02 Dec 2026 14:45:29 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/NetIncomeLoss.json | 2026-12-02T14:45:29Z | 200 | Date: Wed, 02 Dec 2026 14:45:30 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Assets.json | 2026-12-02T14:45:29Z | ERR | Date: None | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Assets.json | 2026-12-02T14:46:48Z | 200 | Date: Wed, 02 Dec 2026 14:46:48 GMT | attempt 2
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Liabilities.json | 2026-12-02T14:46:48Z | 404 | Date: Wed, 02 Dec 2026 14:46:48 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-02T14:46:48Z | 200 | Date: Wed, 02 Dec 2026 14:46:48 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/StockholdersEquity.json | 2026-12-02T14:46:48Z | 200 | Date: Wed, 02 Dec 2026 14:46:48 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-02T14:46:48Z | 200 | Date: Wed, 02 Dec 2026 14:46:48 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000084839.json | 2026-12-02T14:46:48Z | 200 | Date: Wed, 02 Dec 2026 14:46:48 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-02T14:46:48Z | 200 | Date: Wed, 02 Dec 2026 14:46:49 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/Revenues.json | 2026-12-02T14:46:49Z | 200 | Date: Wed, 02 Dec 2026 14:46:49 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/SalesRevenueNet.json | 2026-12-02T14:46:49Z | 404 | Date: Wed, 02 Dec 2026 14:46:49 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-02T14:46:49Z | 404 | Date: Wed, 02 Dec 2026 14:46:49 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/NetIncomeLoss.json | 2026-12-02T14:46:49Z | 200 | Date: Wed, 02 Dec 2026 14:46:49 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/Assets.json | 2026-12-02T14:46:49Z | 200 | Date: Wed, 02 Dec 2026 14:46:49 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/Liabilities.json | 2026-12-02T14:46:49Z | 200 | Date: Wed, 02 Dec 2026 14:46:50 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-02T14:46:50Z | 200 | Date: Wed, 02 Dec 2026 14:46:50 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/StockholdersEquity.json | 2026-12-02T14:46:50Z | 200 | Date: Wed, 02 Dec 2026 14:46:50 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-02T14:46:50Z | 200 | Date: Wed, 02 Dec 2026 14:46:50 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000029534.json | 2026-12-02T14:46:50Z | 200 | Date: Wed, 02 Dec 2026 14:46:50 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-02T14:46:50Z | 200 | Date: Wed, 02 Dec 2026 14:46:50 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/Revenues.json | 2026-12-02T14:46:50Z | 404 | Date: Wed, 02 Dec 2026 14:46:50 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/SalesRevenueNet.json | 2026-12-02T14:46:51Z | 404 | Date: Wed, 02 Dec 2026 14:46:51 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-02T14:46:51Z | 404 | Date: Wed, 02 Dec 2026 14:46:51 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/NetIncomeLoss.json | 2026-12-02T14:46:51Z | 200 | Date: Wed, 02 Dec 2026 14:46:51 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/Assets.json | 2026-12-02T14:46:51Z | 200 | Date: Wed, 02 Dec 2026 14:46:51 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/Liabilities.json | 2026-12-02T14:46:51Z | 200 | Date: Wed, 02 Dec 2026 14:46:51 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-02T14:46:51Z | 200 | Date: Wed, 02 Dec 2026 14:46:52 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/StockholdersEquity.json | 2026-12-02T14:46:52Z | 200 | Date: Wed, 02 Dec 2026 14:46:52 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-02T14:46:52Z | 200 | Date: Wed, 02 Dec 2026 14:46:52 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000866787.json | 2026-12-02T14:46:52Z | 200 | Date: Wed, 02 Dec 2026 14:46:52 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-02T14:46:52Z | 404 | Date: Wed, 02 Dec 2026 14:46:52 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/Revenues.json | 2026-12-02T14:46:52Z | 200 | Date: Wed, 02 Dec 2026 14:46:52 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/SalesRevenueNet.json | 2026-12-02T14:46:52Z | 200 | Date: Wed, 02 Dec 2026 14:46:52 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-02T14:46:53Z | 404 | Date: Wed, 02 Dec 2026 14:46:53 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/NetIncomeLoss.json | 2026-12-02T14:46:53Z | 200 | Date: Wed, 02 Dec 2026 14:46:53 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/Assets.json | 2026-12-02T14:46:53Z | 200 | Date: Wed, 02 Dec 2026 14:46:53 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/Liabilities.json | 2026-12-02T14:46:53Z | 404 | Date: Wed, 02 Dec 2026 14:46:53 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-02T14:46:53Z | 200 | Date: Wed, 02 Dec 2026 14:46:53 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/StockholdersEquity.json | 2026-12-02T14:46:53Z | 200 | Date: Wed, 02 Dec 2026 14:46:53 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-02T14:46:53Z | 200 | Date: Wed, 02 Dec 2026 14:46:54 GMT | attempt 1
```

### PULL 3 requests

First response's HTTP Date header: `Date: Thu, 03 Dec 2026 14:52:14 GMT`

```
https://data.sec.gov/submissions/CIK0000815556.json | 2026-12-03T14:52:14Z | 200 | Date: Thu, 03 Dec 2026 14:52:14 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-03T14:52:14Z | 200 | Date: Thu, 03 Dec 2026 14:52:15 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/Revenues.json | 2026-12-03T14:52:15Z | 404 | Date: Thu, 03 Dec 2026 14:52:15 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/SalesRevenueNet.json | 2026-12-03T14:52:15Z | 200 | Date: Thu, 03 Dec 2026 14:52:15 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-03T14:52:15Z | 404 | Date: Thu, 03 Dec 2026 14:52:16 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/NetIncomeLoss.json | 2026-12-03T14:52:16Z | 200 | Date: Thu, 03 Dec 2026 14:52:16 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/Assets.json | 2026-12-03T14:52:16Z | 200 | Date: Thu, 03 Dec 2026 14:52:16 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/Liabilities.json | 2026-12-03T14:52:16Z | 404 | Date: Thu, 03 Dec 2026 14:52:16 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-03T14:52:16Z | 200 | Date: Thu, 03 Dec 2026 14:52:16 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/StockholdersEquity.json | 2026-12-03T14:52:16Z | 200 | Date: Thu, 03 Dec 2026 14:52:16 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000815556/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-03T14:52:16Z | 200 | Date: Thu, 03 Dec 2026 14:52:17 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000277135.json | 2026-12-03T14:52:17Z | 200 | Date: Thu, 03 Dec 2026 14:52:17 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-03T14:52:17Z | 200 | Date: Thu, 03 Dec 2026 14:52:17 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Revenues.json | 2026-12-03T14:52:17Z | 200 | Date: Thu, 03 Dec 2026 14:52:17 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/SalesRevenueNet.json | 2026-12-03T14:52:17Z | 200 | Date: Thu, 03 Dec 2026 14:52:17 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-03T14:52:17Z | 404 | Date: Thu, 03 Dec 2026 14:52:17 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/NetIncomeLoss.json | 2026-12-03T14:52:17Z | 200 | Date: Thu, 03 Dec 2026 14:52:17 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Assets.json | 2026-12-03T14:52:17Z | 200 | Date: Thu, 03 Dec 2026 14:52:18 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/Liabilities.json | 2026-12-03T14:52:18Z | 404 | Date: Thu, 03 Dec 2026 14:52:18 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-03T14:52:18Z | 200 | Date: Thu, 03 Dec 2026 14:52:18 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/StockholdersEquity.json | 2026-12-03T14:52:18Z | 200 | Date: Thu, 03 Dec 2026 14:52:18 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000277135/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-03T14:52:18Z | 200 | Date: Thu, 03 Dec 2026 14:52:18 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000084839.json | 2026-12-03T14:52:18Z | 200 | Date: Thu, 03 Dec 2026 14:52:18 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-03T14:52:18Z | 200 | Date: Thu, 03 Dec 2026 14:52:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/Revenues.json | 2026-12-03T14:52:19Z | 200 | Date: Thu, 03 Dec 2026 14:52:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/SalesRevenueNet.json | 2026-12-03T14:52:19Z | 404 | Date: Thu, 03 Dec 2026 14:52:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-03T14:52:19Z | 404 | Date: Thu, 03 Dec 2026 14:52:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/NetIncomeLoss.json | 2026-12-03T14:52:19Z | 200 | Date: Thu, 03 Dec 2026 14:52:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/Assets.json | 2026-12-03T14:52:19Z | 200 | Date: Thu, 03 Dec 2026 14:52:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/Liabilities.json | 2026-12-03T14:52:19Z | 200 | Date: Thu, 03 Dec 2026 14:52:19 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-03T14:52:19Z | 200 | Date: Thu, 03 Dec 2026 14:52:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/StockholdersEquity.json | 2026-12-03T14:52:20Z | 200 | Date: Thu, 03 Dec 2026 14:52:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000084839/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-03T14:52:20Z | 200 | Date: Thu, 03 Dec 2026 14:52:20 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000029534.json | 2026-12-03T14:52:20Z | 200 | Date: Thu, 03 Dec 2026 14:52:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-03T14:52:20Z | 200 | Date: Thu, 03 Dec 2026 14:52:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/Revenues.json | 2026-12-03T14:52:20Z | 404 | Date: Thu, 03 Dec 2026 14:52:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/SalesRevenueNet.json | 2026-12-03T14:52:20Z | 404 | Date: Thu, 03 Dec 2026 14:52:20 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-03T14:52:21Z | 404 | Date: Thu, 03 Dec 2026 14:52:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/NetIncomeLoss.json | 2026-12-03T14:52:21Z | 200 | Date: Thu, 03 Dec 2026 14:52:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/Assets.json | 2026-12-03T14:52:21Z | 200 | Date: Thu, 03 Dec 2026 14:52:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/Liabilities.json | 2026-12-03T14:52:21Z | 200 | Date: Thu, 03 Dec 2026 14:52:21 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-03T14:52:21Z | 200 | Date: Thu, 03 Dec 2026 14:52:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/StockholdersEquity.json | 2026-12-03T14:52:22Z | 200 | Date: Thu, 03 Dec 2026 14:52:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000029534/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-03T14:52:22Z | 200 | Date: Thu, 03 Dec 2026 14:52:22 GMT | attempt 1
https://data.sec.gov/submissions/CIK0000866787.json | 2026-12-03T14:52:22Z | 200 | Date: Thu, 03 Dec 2026 14:52:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/RevenueFromContractWithCustomerExcludingAssessedTax.json | 2026-12-03T14:52:22Z | 404 | Date: Thu, 03 Dec 2026 14:52:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/Revenues.json | 2026-12-03T14:52:22Z | 200 | Date: Thu, 03 Dec 2026 14:52:22 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/SalesRevenueNet.json | 2026-12-03T14:52:22Z | 200 | Date: Thu, 03 Dec 2026 14:52:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/RevenueFromContractWithCustomerIncludingAssessedTax.json | 2026-12-03T14:52:23Z | 404 | Date: Thu, 03 Dec 2026 14:52:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/NetIncomeLoss.json | 2026-12-03T14:52:23Z | 200 | Date: Thu, 03 Dec 2026 14:52:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/Assets.json | 2026-12-03T14:52:23Z | 200 | Date: Thu, 03 Dec 2026 14:52:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/Liabilities.json | 2026-12-03T14:52:23Z | 404 | Date: Thu, 03 Dec 2026 14:52:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/LiabilitiesAndStockholdersEquity.json | 2026-12-03T14:52:23Z | 200 | Date: Thu, 03 Dec 2026 14:52:23 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/StockholdersEquity.json | 2026-12-03T14:52:23Z | 200 | Date: Thu, 03 Dec 2026 14:52:24 GMT | attempt 1
https://data.sec.gov/api/xbrl/companyconcept/CIK0000866787/us-gaap/NetCashProvidedByUsedInOperatingActivities.json | 2026-12-03T14:52:24Z | 200 | Date: Thu, 03 Dec 2026 14:52:24 GMT | attempt 1
```

### PULL 3 submissions excerpts (fiscal years)

Values at index i of the `filings.recent` arrays (`form`, `accessionNumber`, `filingDate`, `reportDate`), exactly as returned, for the five latest `10-K` by filingDate:

FASTENAL CO (CIK 815556), `"name":"FASTENAL CO"`, filings.recent entries: 1001

```
[36] "form":"10-K" "accessionNumber":"0000815556-26-000009" "filingDate":"2026-02-05" "reportDate":"2025-12-31"
[117] "form":"10-K" "accessionNumber":"0000815556-25-000065" "filingDate":"2025-02-06" "reportDate":"2024-12-31"
[215] "form":"10-K" "accessionNumber":"0000815556-24-000009" "filingDate":"2024-02-06" "reportDate":"2023-12-31"
[303] "form":"10-K" "accessionNumber":"0000815556-23-000009" "filingDate":"2023-02-07" "reportDate":"2022-12-31"
[368] "form":"10-K" "accessionNumber":"0000815556-22-000009" "filingDate":"2022-02-07" "reportDate":"2021-12-31"
```

W.W. GRAINGER, INC. (CIK 277135), `"name":"W.W. GRAINGER, INC."`, filings.recent entries: 1003

```
[89] "form":"10-K" "accessionNumber":"0000277135-26-000011" "filingDate":"2026-02-19" "reportDate":"2025-12-31"
[190] "form":"10-K" "accessionNumber":"0000277135-25-000010" "filingDate":"2025-02-20" "reportDate":"2024-12-31"
[298] "form":"10-K" "accessionNumber":"0000277135-24-000011" "filingDate":"2024-02-22" "reportDate":"2023-12-31"
[401] "form":"10-K" "accessionNumber":"0000277135-23-000014" "filingDate":"2023-02-21" "reportDate":"2022-12-31"
[495] "form":"10-K" "accessionNumber":"0000277135-22-000012" "filingDate":"2022-02-23" "reportDate":"2021-12-31"
```

ROLLINS INC (CIK 84839), `"name":"ROLLINS INC"`, filings.recent entries: 1000

```
[56] "form":"10-K" "accessionNumber":"0000084839-26-000008" "filingDate":"2026-02-12" "reportDate":"2025-12-31"
[151] "form":"10-K" "accessionNumber":"0000084839-25-000024" "filingDate":"2025-02-13" "reportDate":"2024-12-31"
[237] "form":"10-K" "accessionNumber":"0000084839-24-000025" "filingDate":"2024-02-15" "reportDate":"2023-12-31"
[319] "form":"10-K" "accessionNumber":"0000084839-23-000006" "filingDate":"2023-02-16" "reportDate":"2022-12-31"
[399] "form":"10-K" "accessionNumber":"0000084839-22-000011" "filingDate":"2022-02-25" "reportDate":"2021-12-31"
```

DOLLAR GENERAL CORP (CIK 29534), `"name":"DOLLAR GENERAL CORP"`, filings.recent entries: 1003

```
[50] "form":"10-K" "accessionNumber":"0001104659-26-032325" "filingDate":"2026-03-20" "reportDate":"2026-01-30"
[135] "form":"10-K" "accessionNumber":"0001558370-25-003413" "filingDate":"2025-03-21" "reportDate":"2025-01-31"
[213] "form":"10-K" "accessionNumber":"0001558370-24-003813" "filingDate":"2024-03-25" "reportDate":"2024-02-02"
[310] "form":"10-K" "accessionNumber":"0001558370-23-004574" "filingDate":"2023-03-24" "reportDate":"2023-02-03"
[385] "form":"10-K" "accessionNumber":"0001558370-22-003921" "filingDate":"2022-03-18" "reportDate":"2022-01-28"
```

AUTOZONE INC (CIK 866787), `"name":"AUTOZONE INC"`, filings.recent entries: 1007

```
[5] "form":"10-K" "accessionNumber":"0001104659-26-118791" "filingDate":"2026-10-26" "reportDate":"2026-08-29"
[94] "form":"10-K" "accessionNumber":"0001104659-25-102611" "filingDate":"2025-10-27" "reportDate":"2025-08-30"
[214] "form":"10-K" "accessionNumber":"0001558370-24-013758" "filingDate":"2024-10-28" "reportDate":"2024-08-31"
[348] "form":"10-K" "accessionNumber":"0001558370-23-016668" "filingDate":"2023-10-24" "reportDate":"2023-08-26"
[483] "form":"10-K" "accessionNumber":"0001558370-22-015239" "filingDate":"2022-10-24" "reportDate":"2022-08-27"
```

### PULL 3 companyconcept entries behind each value

Per row: key, then the original entry and the latest entry as raw JSON exactly as returned in the tag's `units.USD` array (derived rows: both tags).

277135|net income|2021-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2021-01-01","end":"2021-12-31","val":1043000000,"accn":"0000277135-22-000012","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-23"}
NetIncomeLoss latest: {"start":"2021-01-01","end":"2021-12-31","val":1043000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22","frame":"CY2021"}
```

277135|net income|2022-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2022-01-01","end":"2022-12-31","val":1547000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21"}
NetIncomeLoss latest: {"start":"2022-01-01","end":"2022-12-31","val":1547000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20","frame":"CY2022"}
```

277135|net income|2023-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2023-01-01","end":"2023-12-31","val":1829000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22"}
NetIncomeLoss latest: {"start":"2023-01-01","end":"2023-12-31","val":1829000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2023"}
```

277135|net income|2024-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2024-01-01","end":"2024-12-31","val":1909000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20"}
NetIncomeLoss latest: {"start":"2024-01-01","end":"2024-12-31","val":1909000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2024"}
```

277135|net income|2025-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2025-01-01","end":"2025-12-31","val":1706000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2025"}
NetIncomeLoss latest: {"start":"2025-01-01","end":"2025-12-31","val":1706000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2025"}
```

277135|operating cash flow|2021-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2021-01-01","end":"2021-12-31","val":937000000,"accn":"0000277135-22-000012","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-23"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2021-01-01","end":"2021-12-31","val":937000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22","frame":"CY2021"}
```

277135|operating cash flow|2022-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2022-01-01","end":"2022-12-31","val":1333000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2022-01-01","end":"2022-12-31","val":1333000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20","frame":"CY2022"}
```

277135|operating cash flow|2023-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2023-01-01","end":"2023-12-31","val":2031000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2023-01-01","end":"2023-12-31","val":2031000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2023"}
```

277135|operating cash flow|2024-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2024-01-01","end":"2024-12-31","val":2111000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2024-01-01","end":"2024-12-31","val":2111000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2024"}
```

277135|operating cash flow|2025-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2025-01-01","end":"2025-12-31","val":2015000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2025"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2025-01-01","end":"2025-12-31","val":2015000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2025"}
```

277135|revenue|2021-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2021-01-01","end":"2021-12-31","val":13022000000,"accn":"0000277135-22-000012","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-23"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2021-01-01","end":"2021-12-31","val":13022000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22","frame":"CY2021"}
```

277135|revenue|2022-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2022-01-01","end":"2022-12-31","val":15228000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2022-01-01","end":"2022-12-31","val":15228000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20","frame":"CY2022"}
```

277135|revenue|2023-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2023-01-01","end":"2023-12-31","val":16478000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2023-01-01","end":"2023-12-31","val":16478000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2023"}
```

277135|revenue|2024-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2024-01-01","end":"2024-12-31","val":17168000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2024-01-01","end":"2024-12-31","val":17168000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2024"}
```

277135|revenue|2025-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2025-01-01","end":"2025-12-31","val":17942000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2025"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2025-01-01","end":"2025-12-31","val":17942000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2025"}
```

277135|stockholders equity|2021-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2021-12-31","val":1874000000,"accn":"0000277135-22-000012","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-23"}
StockholdersEquity latest: {"end":"2021-12-31","val":1874000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21","frame":"CY2021Q4I"}
```

277135|stockholders equity|2022-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2022-12-31","val":2440000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21"}
StockholdersEquity latest: {"end":"2022-12-31","val":2440000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22","frame":"CY2022Q4I"}
```

277135|stockholders equity|2023-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2023-12-31","val":3115000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22"}
StockholdersEquity latest: {"end":"2023-12-31","val":3115000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20","frame":"CY2023Q4I"}
```

277135|stockholders equity|2024-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2024-12-31","val":3358000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20"}
StockholdersEquity latest: {"end":"2024-12-31","val":3358000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2024Q4I"}
```

277135|stockholders equity|2025-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2025-12-31","val":3736000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19"}
StockholdersEquity latest: {"end":"2025-12-31","val":3736000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19"}
```

277135|total assets|2021-12-31 (tag Assets):
```
Assets original: {"end":"2021-12-31","val":6592000000,"accn":"0000277135-22-000012","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-23"}
Assets latest: {"end":"2021-12-31","val":6592000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21","frame":"CY2021Q4I"}
```

277135|total assets|2022-12-31 (tag Assets):
```
Assets original: {"end":"2022-12-31","val":7588000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21"}
Assets latest: {"end":"2022-12-31","val":7588000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22","frame":"CY2022Q4I"}
```

277135|total assets|2023-12-31 (tag Assets):
```
Assets original: {"end":"2023-12-31","val":8147000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22"}
Assets latest: {"end":"2023-12-31","val":8147000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20","frame":"CY2023Q4I"}
```

277135|total assets|2024-12-31 (tag Assets):
```
Assets original: {"end":"2024-12-31","val":8829000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20"}
Assets latest: {"end":"2024-12-31","val":8829000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2024Q4I"}
```

277135|total assets|2025-12-31 (tag Assets):
```
Assets original: {"end":"2025-12-31","val":8962000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19"}
Assets latest: {"end":"2025-12-31","val":8962000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19"}
```

277135|total liabilities|2021-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2021-12-31","val":6592000000,"accn":"0000277135-22-000012","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-23"}
LiabilitiesAndStockholdersEquity latest: {"end":"2021-12-31","val":6592000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21","frame":"CY2021Q4I"}
StockholdersEquity original: {"end":"2021-12-31","val":1874000000,"accn":"0000277135-22-000012","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-23"}
StockholdersEquity latest: {"end":"2021-12-31","val":1874000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21","frame":"CY2021Q4I"}
```
Derived original: 6592000000 - (1874000000) = 4718000000
Derived latest: 6592000000 - (1874000000) = 4718000000

277135|total liabilities|2022-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2022-12-31","val":7588000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21"}
LiabilitiesAndStockholdersEquity latest: {"end":"2022-12-31","val":7588000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22","frame":"CY2022Q4I"}
StockholdersEquity original: {"end":"2022-12-31","val":2440000000,"accn":"0000277135-23-000014","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-21"}
StockholdersEquity latest: {"end":"2022-12-31","val":2440000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22","frame":"CY2022Q4I"}
```
Derived original: 7588000000 - (2440000000) = 5148000000
Derived latest: 7588000000 - (2440000000) = 5148000000

277135|total liabilities|2023-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2023-12-31","val":8147000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22"}
LiabilitiesAndStockholdersEquity latest: {"end":"2023-12-31","val":8147000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20","frame":"CY2023Q4I"}
StockholdersEquity original: {"end":"2023-12-31","val":3115000000,"accn":"0000277135-24-000011","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-22"}
StockholdersEquity latest: {"end":"2023-12-31","val":3115000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20","frame":"CY2023Q4I"}
```
Derived original: 8147000000 - (3115000000) = 5032000000
Derived latest: 8147000000 - (3115000000) = 5032000000

277135|total liabilities|2024-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2024-12-31","val":8829000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20"}
LiabilitiesAndStockholdersEquity latest: {"end":"2024-12-31","val":8829000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2024Q4I"}
StockholdersEquity original: {"end":"2024-12-31","val":3358000000,"accn":"0000277135-25-000010","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-20"}
StockholdersEquity latest: {"end":"2024-12-31","val":3358000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19","frame":"CY2024Q4I"}
```
Derived original: 8829000000 - (3358000000) = 5471000000
Derived latest: 8829000000 - (3358000000) = 5471000000

277135|total liabilities|2025-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2025-12-31","val":8962000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19"}
LiabilitiesAndStockholdersEquity latest: {"end":"2025-12-31","val":8962000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19"}
StockholdersEquity original: {"end":"2025-12-31","val":3736000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19"}
StockholdersEquity latest: {"end":"2025-12-31","val":3736000000,"accn":"0000277135-26-000011","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-19"}
```
Derived original: 8962000000 - (3736000000) = 5226000000
Derived latest: 8962000000 - (3736000000) = 5226000000

29534|net income|2022-01-28 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2021-01-30","end":"2022-01-28","val":2399232000,"accn":"0001558370-22-003921","fy":2021,"fp":"FY","form":"10-K","filed":"2022-03-18"}
NetIncomeLoss latest: {"start":"2021-01-30","end":"2022-01-28","val":2399232000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25"}
```

29534|net income|2023-02-03 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2022-01-29","end":"2023-02-03","val":2415989000,"accn":"0001558370-23-004574","fy":2022,"fp":"FY","form":"10-K","filed":"2023-03-24"}
NetIncomeLoss latest: {"start":"2022-01-29","end":"2023-02-03","val":2415989000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21"}
```

29534|net income|2024-02-02 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2023-02-04","end":"2024-02-02","val":1661274000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25"}
NetIncomeLoss latest: {"start":"2023-02-04","end":"2024-02-02","val":1661274000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
```

29534|net income|2025-01-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2024-02-03","end":"2025-01-31","val":1125253000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21"}
NetIncomeLoss latest: {"start":"2024-02-03","end":"2025-01-31","val":1125253000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
```

29534|net income|2026-01-30 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2025-02-01","end":"2026-01-30","val":1512311000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
NetIncomeLoss latest: {"start":"2025-02-01","end":"2026-01-30","val":1512311000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
```

29534|operating cash flow|2022-01-28 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2021-01-30","end":"2022-01-28","val":2865811000,"accn":"0001558370-22-003921","fy":2021,"fp":"FY","form":"10-K","filed":"2022-03-18"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2021-01-30","end":"2022-01-28","val":2865811000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25","frame":"CY2021"}
```

29534|operating cash flow|2023-02-03 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2022-01-29","end":"2023-02-03","val":1984555000,"accn":"0001558370-23-004574","fy":2022,"fp":"FY","form":"10-K","filed":"2023-03-24"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2022-01-29","end":"2023-02-03","val":1984555000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21","frame":"CY2022"}
```

29534|operating cash flow|2024-02-02 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2023-02-04","end":"2024-02-02","val":2391798000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2023-02-04","end":"2024-02-02","val":2391798000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2023"}
```

29534|operating cash flow|2025-01-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2024-02-03","end":"2025-01-31","val":2996064000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2024-02-03","end":"2025-01-31","val":2996064000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2024"}
```

29534|operating cash flow|2026-01-30 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2025-02-01","end":"2026-01-30","val":3634500000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2025"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2025-02-01","end":"2026-01-30","val":3634500000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2025"}
```

29534|revenue|2022-01-28 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2021-01-30","end":"2022-01-28","val":34220449000,"accn":"0001558370-22-003921","fy":2021,"fp":"FY","form":"10-K","filed":"2022-03-18"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2021-01-30","end":"2022-01-28","val":34220449000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25","frame":"CY2021"}
```

29534|revenue|2023-02-03 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2022-01-29","end":"2023-02-03","val":37844863000,"accn":"0001558370-23-004574","fy":2022,"fp":"FY","form":"10-K","filed":"2023-03-24"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2022-01-29","end":"2023-02-03","val":37844863000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21","frame":"CY2022"}
```

29534|revenue|2024-02-02 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2023-02-04","end":"2024-02-02","val":38691609000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2023-02-04","end":"2024-02-02","val":38691609000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2023"}
```

29534|revenue|2025-01-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2024-02-03","end":"2025-01-31","val":40612308000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2024-02-03","end":"2025-01-31","val":40612308000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2024"}
```

29534|revenue|2026-01-30 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2025-02-01","end":"2026-01-30","val":42724369000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2025"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2025-02-01","end":"2026-01-30","val":42724369000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2025"}
```

29534|stockholders equity|2022-01-28 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2022-01-28","val":6261986000,"accn":"0001558370-22-003921","fy":2021,"fp":"FY","form":"10-K","filed":"2022-03-18"}
StockholdersEquity latest: {"end":"2022-01-28","val":6261986000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21","frame":"CY2021Q4I"}
```

29534|stockholders equity|2023-02-03 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2023-02-03","val":5541772000,"accn":"0001558370-23-004574","fy":2022,"fp":"FY","form":"10-K","filed":"2023-03-24"}
StockholdersEquity latest: {"end":"2023-02-03","val":5541772000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2022Q4I"}
```

29534|stockholders equity|2024-02-02 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2024-02-02","val":6749119000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25"}
StockholdersEquity latest: {"end":"2024-02-02","val":6749119000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2023Q4I"}
```

29534|stockholders equity|2025-01-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2025-01-31","val":7413707000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21"}
StockholdersEquity latest: {"end":"2025-01-31","val":7413707000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
```

29534|stockholders equity|2026-01-30 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2026-01-30","val":8511962000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
StockholdersEquity latest: {"end":"2026-01-30","val":8511962000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
```

29534|total assets|2022-01-28 (tag Assets):
```
Assets original: {"end":"2022-01-28","val":26327371000,"accn":"0001558370-22-003921","fy":2021,"fp":"FY","form":"10-K","filed":"2022-03-18"}
Assets latest: {"end":"2022-01-28","val":26327371000,"accn":"0001558370-23-004574","fy":2022,"fp":"FY","form":"10-K","filed":"2023-03-24","frame":"CY2021Q4I"}
```

29534|total assets|2023-02-03 (tag Assets):
```
Assets original: {"end":"2023-02-03","val":29083367000,"accn":"0001558370-23-004574","fy":2022,"fp":"FY","form":"10-K","filed":"2023-03-24"}
Assets latest: {"end":"2023-02-03","val":29083367000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25","frame":"CY2022Q4I"}
```

29534|total assets|2024-02-02 (tag Assets):
```
Assets original: {"end":"2024-02-02","val":30795591000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25"}
Assets latest: {"end":"2024-02-02","val":30795591000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21","frame":"CY2023Q4I"}
```

29534|total assets|2025-01-31 (tag Assets):
```
Assets original: {"end":"2025-01-31","val":31132733000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21"}
Assets latest: {"end":"2025-01-31","val":31132733000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2024Q4I"}
```

29534|total assets|2026-01-30 (tag Assets):
```
Assets original: {"end":"2026-01-30","val":30963730000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
Assets latest: {"end":"2026-01-30","val":30963730000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
```

29534|total liabilities|2022-01-28 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2022-01-28","val":26327371000,"accn":"0001558370-22-003921","fy":2021,"fp":"FY","form":"10-K","filed":"2022-03-18"}
LiabilitiesAndStockholdersEquity latest: {"end":"2022-01-28","val":26327371000,"accn":"0001558370-23-004574","fy":2022,"fp":"FY","form":"10-K","filed":"2023-03-24","frame":"CY2021Q4I"}
StockholdersEquity original: {"end":"2022-01-28","val":6261986000,"accn":"0001558370-22-003921","fy":2021,"fp":"FY","form":"10-K","filed":"2022-03-18"}
StockholdersEquity latest: {"end":"2022-01-28","val":6261986000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21","frame":"CY2021Q4I"}
```
Derived original: 26327371000 - (6261986000) = 20065385000
Derived latest: 26327371000 - (6261986000) = 20065385000

29534|total liabilities|2023-02-03 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2023-02-03","val":29083367000,"accn":"0001558370-23-004574","fy":2022,"fp":"FY","form":"10-K","filed":"2023-03-24"}
LiabilitiesAndStockholdersEquity latest: {"end":"2023-02-03","val":29083367000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25","frame":"CY2022Q4I"}
StockholdersEquity original: {"end":"2023-02-03","val":5541772000,"accn":"0001558370-23-004574","fy":2022,"fp":"FY","form":"10-K","filed":"2023-03-24"}
StockholdersEquity latest: {"end":"2023-02-03","val":5541772000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2022Q4I"}
```
Derived original: 29083367000 - (5541772000) = 23541595000
Derived latest: 29083367000 - (5541772000) = 23541595000

29534|total liabilities|2024-02-02 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2024-02-02","val":30795591000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25"}
LiabilitiesAndStockholdersEquity latest: {"end":"2024-02-02","val":30795591000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21","frame":"CY2023Q4I"}
StockholdersEquity original: {"end":"2024-02-02","val":6749119000,"accn":"0001558370-24-003813","fy":2023,"fp":"FY","form":"10-K","filed":"2024-03-25"}
StockholdersEquity latest: {"end":"2024-02-02","val":6749119000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2023Q4I"}
```
Derived original: 30795591000 - (6749119000) = 24046472000
Derived latest: 30795591000 - (6749119000) = 24046472000

29534|total liabilities|2025-01-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2025-01-31","val":31132733000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21"}
LiabilitiesAndStockholdersEquity latest: {"end":"2025-01-31","val":31132733000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20","frame":"CY2024Q4I"}
StockholdersEquity original: {"end":"2025-01-31","val":7413707000,"accn":"0001558370-25-003413","fy":2024,"fp":"FY","form":"10-K","filed":"2025-03-21"}
StockholdersEquity latest: {"end":"2025-01-31","val":7413707000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
```
Derived original: 31132733000 - (7413707000) = 23719026000
Derived latest: 31132733000 - (7413707000) = 23719026000

29534|total liabilities|2026-01-30 (tag Liabilities):
```
Liabilities original: {"end":"2026-01-30","val":22451768000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
Liabilities latest: {"end":"2026-01-30","val":22451768000,"accn":"0001104659-26-032325","fy":2025,"fp":"FY","form":"10-K","filed":"2026-03-20"}
```

815556|net income|2021-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2021-01-01","end":"2021-12-31","val":925000000,"accn":"0000815556-22-000009","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-07"}
NetIncomeLoss latest: {"start":"2021-01-01","end":"2021-12-31","val":925000000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06","frame":"CY2021"}
```

815556|net income|2022-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2022-01-01","end":"2022-12-31","val":1086900000,"accn":"0000815556-23-000009","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-07"}
NetIncomeLoss latest: {"start":"2022-01-01","end":"2022-12-31","val":1086900000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06","frame":"CY2022"}
```

815556|net income|2023-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2023-01-01","end":"2023-12-31","val":1155000000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06"}
NetIncomeLoss latest: {"start":"2023-01-01","end":"2023-12-31","val":1155000000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2023"}
```

815556|net income|2024-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2024-01-01","end":"2024-12-31","val":1150600000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06"}
NetIncomeLoss latest: {"start":"2024-01-01","end":"2024-12-31","val":1150600000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2024"}
```

815556|net income|2025-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2025-01-01","end":"2025-12-31","val":1258400000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2025"}
NetIncomeLoss latest: {"start":"2025-01-01","end":"2025-12-31","val":1258400000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2025"}
```

815556|operating cash flow|2021-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2021-01-01","end":"2021-12-31","val":770100000,"accn":"0000815556-22-000009","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-07"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2021-01-01","end":"2021-12-31","val":770100000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06","frame":"CY2021"}
```

815556|operating cash flow|2022-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2022-01-01","end":"2022-12-31","val":941000000,"accn":"0000815556-23-000009","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-07"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2022-01-01","end":"2022-12-31","val":941000000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06","frame":"CY2022"}
```

815556|operating cash flow|2023-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2023-01-01","end":"2023-12-31","val":1432700000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2023-01-01","end":"2023-12-31","val":1432700000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2023"}
```

815556|operating cash flow|2024-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2024-01-01","end":"2024-12-31","val":1173300000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2024-01-01","end":"2024-12-31","val":1173300000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2024"}
```

815556|operating cash flow|2025-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2025-01-01","end":"2025-12-31","val":1295900000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2025"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2025-01-01","end":"2025-12-31","val":1295900000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2025"}
```

815556|revenue|2021-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2021-01-01","end":"2021-12-31","val":6010900000,"accn":"0000815556-22-000009","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-07"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2021-01-01","end":"2021-12-31","val":6010900000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06","frame":"CY2021"}
```

815556|revenue|2022-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2022-01-01","end":"2022-12-31","val":6980600000,"accn":"0000815556-23-000009","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-07"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2022-01-01","end":"2022-12-31","val":6980600000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06","frame":"CY2022"}
```

815556|revenue|2023-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2023-01-01","end":"2023-12-31","val":7346700000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2023-01-01","end":"2023-12-31","val":7346700000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2023"}
```

815556|revenue|2024-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2024-01-01","end":"2024-12-31","val":7546000000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2024-01-01","end":"2024-12-31","val":7546000000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2024"}
```

815556|revenue|2025-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2025-01-01","end":"2025-12-31","val":8200500000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2025"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2025-01-01","end":"2025-12-31","val":8200500000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2025"}
```

815556|stockholders equity|2021-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2021-12-31","val":3042200000,"accn":"0000815556-22-000009","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-07"}
StockholdersEquity latest: {"end":"2021-12-31","val":3042200000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06","frame":"CY2021Q4I"}
```

815556|stockholders equity|2022-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2022-12-31","val":3163200000,"accn":"0000815556-23-000009","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-07"}
StockholdersEquity latest: {"end":"2022-12-31","val":3163200000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06","frame":"CY2022Q4I"}
```

815556|stockholders equity|2023-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2023-12-31","val":3348800000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06"}
StockholdersEquity latest: {"end":"2023-12-31","val":3348800000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2023Q4I"}
```

815556|stockholders equity|2024-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2024-12-31","val":3616300000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06"}
StockholdersEquity latest: {"end":"2024-12-31","val":3616300000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2024Q4I"}
```

815556|stockholders equity|2025-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2025-12-31","val":3943600000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05"}
StockholdersEquity latest: {"end":"2025-12-31","val":3943600000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05"}
```

815556|total assets|2021-12-31 (tag Assets):
```
Assets original: {"end":"2021-12-31","val":4299000000,"accn":"0000815556-22-000009","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-07"}
Assets latest: {"end":"2021-12-31","val":4299000000,"accn":"0000815556-23-000009","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-07","frame":"CY2021Q4I"}
```

815556|total assets|2022-12-31 (tag Assets):
```
Assets original: {"end":"2022-12-31","val":4548600000,"accn":"0000815556-23-000009","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-07"}
Assets latest: {"end":"2022-12-31","val":4548600000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06","frame":"CY2022Q4I"}
```

815556|total assets|2023-12-31 (tag Assets):
```
Assets original: {"end":"2023-12-31","val":4462900000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06"}
Assets latest: {"end":"2023-12-31","val":4462900000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06","frame":"CY2023Q4I"}
```

815556|total assets|2024-12-31 (tag Assets):
```
Assets original: {"end":"2024-12-31","val":4698000000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06"}
Assets latest: {"end":"2024-12-31","val":4698000000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2024Q4I"}
```

815556|total assets|2025-12-31 (tag Assets):
```
Assets original: {"end":"2025-12-31","val":5052900000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05"}
Assets latest: {"end":"2025-12-31","val":5052900000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05"}
```

815556|total liabilities|2021-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2021-12-31","val":4299000000,"accn":"0000815556-22-000009","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-07"}
LiabilitiesAndStockholdersEquity latest: {"end":"2021-12-31","val":4299000000,"accn":"0000815556-23-000009","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-07","frame":"CY2021Q4I"}
StockholdersEquity original: {"end":"2021-12-31","val":3042200000,"accn":"0000815556-22-000009","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-07"}
StockholdersEquity latest: {"end":"2021-12-31","val":3042200000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06","frame":"CY2021Q4I"}
```
Derived original: 4299000000 - (3042200000) = 1256800000
Derived latest: 4299000000 - (3042200000) = 1256800000

815556|total liabilities|2022-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2022-12-31","val":4548600000,"accn":"0000815556-23-000009","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-07"}
LiabilitiesAndStockholdersEquity latest: {"end":"2022-12-31","val":4548600000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06","frame":"CY2022Q4I"}
StockholdersEquity original: {"end":"2022-12-31","val":3163200000,"accn":"0000815556-23-000009","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-07"}
StockholdersEquity latest: {"end":"2022-12-31","val":3163200000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06","frame":"CY2022Q4I"}
```
Derived original: 4548600000 - (3163200000) = 1385400000
Derived latest: 4548600000 - (3163200000) = 1385400000

815556|total liabilities|2023-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2023-12-31","val":4462900000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06"}
LiabilitiesAndStockholdersEquity latest: {"end":"2023-12-31","val":4462900000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06","frame":"CY2023Q4I"}
StockholdersEquity original: {"end":"2023-12-31","val":3348800000,"accn":"0000815556-24-000009","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-06"}
StockholdersEquity latest: {"end":"2023-12-31","val":3348800000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2023Q4I"}
```
Derived original: 4462900000 - (3348800000) = 1114100000
Derived latest: 4462900000 - (3348800000) = 1114100000

815556|total liabilities|2024-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2024-12-31","val":4698000000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06"}
LiabilitiesAndStockholdersEquity latest: {"end":"2024-12-31","val":4698000000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2024Q4I"}
StockholdersEquity original: {"end":"2024-12-31","val":3616300000,"accn":"0000815556-25-000065","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-06"}
StockholdersEquity latest: {"end":"2024-12-31","val":3616300000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05","frame":"CY2024Q4I"}
```
Derived original: 4698000000 - (3616300000) = 1081700000
Derived latest: 4698000000 - (3616300000) = 1081700000

815556|total liabilities|2025-12-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2025-12-31","val":5052900000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05"}
LiabilitiesAndStockholdersEquity latest: {"end":"2025-12-31","val":5052900000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05"}
StockholdersEquity original: {"end":"2025-12-31","val":3943600000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05"}
StockholdersEquity latest: {"end":"2025-12-31","val":3943600000,"accn":"0000815556-26-000009","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-05"}
```
Derived original: 5052900000 - (3943600000) = 1109300000
Derived latest: 5052900000 - (3943600000) = 1109300000

84839|net income|2021-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2021-01-01","end":"2021-12-31","val":350687000,"accn":"0000084839-22-000011","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-25"}
NetIncomeLoss latest: {"start":"2021-01-01","end":"2021-12-31","val":356565000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15","frame":"CY2021"}
```

84839|net income|2022-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2022-01-01","end":"2022-12-31","val":368599000,"accn":"0000084839-23-000006","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-16"}
NetIncomeLoss latest: {"start":"2022-01-01","end":"2022-12-31","val":368599000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13","frame":"CY2022"}
```

84839|net income|2023-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2023-01-01","end":"2023-12-31","val":434957000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15"}
NetIncomeLoss latest: {"start":"2023-01-01","end":"2023-12-31","val":434957000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2023"}
```

84839|net income|2024-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2024-01-01","end":"2024-12-31","val":466379000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13"}
NetIncomeLoss latest: {"start":"2024-01-01","end":"2024-12-31","val":466379000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2024"}
```

84839|net income|2025-12-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2025-01-01","end":"2025-12-31","val":526705000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2025"}
NetIncomeLoss latest: {"start":"2025-01-01","end":"2025-12-31","val":526705000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2025"}
```

84839|operating cash flow|2021-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2021-01-01","end":"2021-12-31","val":401805000,"accn":"0000084839-22-000011","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-25"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2021-01-01","end":"2021-12-31","val":401805000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15","frame":"CY2021"}
```

84839|operating cash flow|2022-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2022-01-01","end":"2022-12-31","val":465930000,"accn":"0000084839-23-000006","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-16"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2022-01-01","end":"2022-12-31","val":465930000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13","frame":"CY2022"}
```

84839|operating cash flow|2023-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2023-01-01","end":"2023-12-31","val":528366000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2023-01-01","end":"2023-12-31","val":528366000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2023"}
```

84839|operating cash flow|2024-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2024-01-01","end":"2024-12-31","val":607653000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2024-01-01","end":"2024-12-31","val":607653000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2024"}
```

84839|operating cash flow|2025-12-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2025-01-01","end":"2025-12-31","val":678107000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2025"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2025-01-01","end":"2025-12-31","val":678107000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2025"}
```

84839|revenue|2021-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2021-01-01","end":"2021-12-31","val":2424300000,"accn":"0000084839-22-000011","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-25"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2021-01-01","end":"2021-12-31","val":2424300000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15","frame":"CY2021"}
```

84839|revenue|2022-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2022-01-01","end":"2022-12-31","val":2695823000,"accn":"0000084839-23-000006","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-16"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2022-01-01","end":"2022-12-31","val":2695823000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13","frame":"CY2022"}
```

84839|revenue|2023-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2023-01-01","end":"2023-12-31","val":3073278000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2023-01-01","end":"2023-12-31","val":3073278000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2023"}
```

84839|revenue|2024-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2024-01-01","end":"2024-12-31","val":3388708000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2024-01-01","end":"2024-12-31","val":3388708000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2024"}
```

84839|revenue|2025-12-31 (tag RevenueFromContractWithCustomerExcludingAssessedTax):
```
RevenueFromContractWithCustomerExcludingAssessedTax original: {"start":"2025-01-01","end":"2025-12-31","val":3761050000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2025"}
RevenueFromContractWithCustomerExcludingAssessedTax latest: {"start":"2025-01-01","end":"2025-12-31","val":3761050000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2025"}
```

84839|stockholders equity|2021-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2021-12-31","val":1082048000,"accn":"0000084839-22-000011","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-25"}
StockholdersEquity latest: {"end":"2021-12-31","val":1111217000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13","frame":"CY2021Q4I"}
```

84839|stockholders equity|2022-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2022-12-31","val":1267197000,"accn":"0000084839-23-000006","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-16"}
StockholdersEquity latest: {"end":"2022-12-31","val":1267197000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2022Q4I"}
```

84839|stockholders equity|2023-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2023-12-31","val":1155567000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15"}
StockholdersEquity latest: {"end":"2023-12-31","val":1155567000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2023Q4I"}
```

84839|stockholders equity|2024-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2024-12-31","val":1330593000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13"}
StockholdersEquity latest: {"end":"2024-12-31","val":1330593000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12"}
```

84839|stockholders equity|2025-12-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2025-12-31","val":1374321000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12"}
StockholdersEquity latest: {"end":"2025-12-31","val":1374321000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12"}
```

84839|total assets|2021-12-31 (tag Assets):
```
Assets original: {"end":"2021-12-31","val":1980870000,"accn":"0000084839-22-000011","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-25"}
Assets latest: {"end":"2021-12-31","val":2021540000,"accn":"0000084839-23-000006","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-16","frame":"CY2021Q4I"}
```

84839|total assets|2022-12-31 (tag Assets):
```
Assets original: {"end":"2022-12-31","val":2122028000,"accn":"0000084839-23-000006","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-16"}
Assets latest: {"end":"2022-12-31","val":2122028000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15","frame":"CY2022Q4I"}
```

84839|total assets|2023-12-31 (tag Assets):
```
Assets original: {"end":"2023-12-31","val":2595460000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15"}
Assets latest: {"end":"2023-12-31","val":2595460000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13","frame":"CY2023Q4I"}
```

84839|total assets|2024-12-31 (tag Assets):
```
Assets original: {"end":"2024-12-31","val":2819695000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13"}
Assets latest: {"end":"2024-12-31","val":2819695000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2024Q4I"}
```

84839|total assets|2025-12-31 (tag Assets):
```
Assets original: {"end":"2025-12-31","val":3140523000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12"}
Assets latest: {"end":"2025-12-31","val":3140523000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12"}
```

84839|total liabilities|2021-12-31 (tag Liabilities):
```
Liabilities original: {"end":"2021-12-31","val":898822000,"accn":"0000084839-22-000011","fy":2021,"fp":"FY","form":"10-K","filed":"2022-02-25"}
Liabilities latest: {"end":"2021-12-31","val":910323000,"accn":"0000084839-23-000006","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-16","frame":"CY2021Q4I"}
```

84839|total liabilities|2022-12-31 (tag Liabilities):
```
Liabilities original: {"end":"2022-12-31","val":854831000,"accn":"0000084839-23-000006","fy":2022,"fp":"FY","form":"10-K","filed":"2023-02-16"}
Liabilities latest: {"end":"2022-12-31","val":854831000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15","frame":"CY2022Q4I"}
```

84839|total liabilities|2023-12-31 (tag Liabilities):
```
Liabilities original: {"end":"2023-12-31","val":1439893000,"accn":"0000084839-24-000025","fy":2023,"fp":"FY","form":"10-K","filed":"2024-02-15"}
Liabilities latest: {"end":"2023-12-31","val":1439893000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13","frame":"CY2023Q4I"}
```

84839|total liabilities|2024-12-31 (tag Liabilities):
```
Liabilities original: {"end":"2024-12-31","val":1489102000,"accn":"0000084839-25-000024","fy":2024,"fp":"FY","form":"10-K","filed":"2025-02-13"}
Liabilities latest: {"end":"2024-12-31","val":1489102000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12","frame":"CY2024Q4I"}
```

84839|total liabilities|2025-12-31 (tag Liabilities):
```
Liabilities original: {"end":"2025-12-31","val":1766202000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12"}
Liabilities latest: {"end":"2025-12-31","val":1766202000,"accn":"0000084839-26-000008","fy":2025,"fp":"FY","form":"10-K","filed":"2026-02-12"}
```

866787|net income|2022-08-27 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2021-08-29","end":"2022-08-27","val":2429604000,"accn":"0001558370-22-015239","fy":2022,"fp":"FY","form":"10-K","filed":"2022-10-24"}
NetIncomeLoss latest: {"start":"2021-08-29","end":"2022-08-27","val":2429604000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28"}
```

866787|net income|2023-08-26 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2022-08-28","end":"2023-08-26","val":2528426000,"accn":"0001558370-23-016668","fy":2023,"fp":"FY","form":"10-K","filed":"2023-10-24"}
NetIncomeLoss latest: {"start":"2022-08-28","end":"2023-08-26","val":2528426000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27"}
```

866787|net income|2024-08-31 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2023-08-27","end":"2024-08-31","val":2662427000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28"}
NetIncomeLoss latest: {"start":"2023-08-27","end":"2024-08-31","val":2662427000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26"}
```

866787|net income|2025-08-30 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2024-09-01","end":"2025-08-30","val":2498247000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27"}
NetIncomeLoss latest: {"start":"2024-09-01","end":"2025-08-30","val":2498247000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26"}
```

866787|net income|2026-08-29 (tag NetIncomeLoss):
```
NetIncomeLoss original: {"start":"2025-08-31","end":"2026-08-29","val":2572777000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26"}
NetIncomeLoss latest: {"start":"2025-08-31","end":"2026-08-29","val":2572777000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26"}
```

866787|operating cash flow|2022-08-27 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2021-08-29","end":"2022-08-27","val":3211135000,"accn":"0001558370-22-015239","fy":2022,"fp":"FY","form":"10-K","filed":"2022-10-24"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2021-08-29","end":"2022-08-27","val":3211135000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28","frame":"CY2022"}
```

866787|operating cash flow|2023-08-26 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2022-08-28","end":"2023-08-26","val":2940788000,"accn":"0001558370-23-016668","fy":2023,"fp":"FY","form":"10-K","filed":"2023-10-24"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2022-08-28","end":"2023-08-26","val":2940788000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27","frame":"CY2023"}
```

866787|operating cash flow|2024-08-31 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2023-08-27","end":"2024-08-31","val":3004116000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2023-08-27","end":"2024-08-31","val":3004116000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2024"}
```

866787|operating cash flow|2025-08-30 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2024-09-01","end":"2025-08-30","val":3117337000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2024-09-01","end":"2025-08-30","val":3117337000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2025"}
```

866787|operating cash flow|2026-08-29 (tag NetCashProvidedByUsedInOperatingActivities):
```
NetCashProvidedByUsedInOperatingActivities original: {"start":"2025-08-31","end":"2026-08-29","val":3249117000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026"}
NetCashProvidedByUsedInOperatingActivities latest: {"start":"2025-08-31","end":"2026-08-29","val":3249117000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026"}
```

866787|revenue|2022-08-27 (tag Revenues):
```
Revenues original: {"start":"2021-08-29","end":"2022-08-27","val":16252230000,"accn":"0001558370-22-015239","fy":2022,"fp":"FY","form":"10-K","filed":"2022-10-24"}
Revenues latest: {"start":"2021-08-29","end":"2022-08-27","val":16252230000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28","frame":"CY2022"}
```

866787|revenue|2023-08-26 (tag Revenues):
```
Revenues original: {"start":"2022-08-28","end":"2023-08-26","val":17457209000,"accn":"0001558370-23-016668","fy":2023,"fp":"FY","form":"10-K","filed":"2023-10-24"}
Revenues latest: {"start":"2022-08-28","end":"2023-08-26","val":17457209000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27","frame":"CY2023"}
```

866787|revenue|2024-08-31 (tag Revenues):
```
Revenues original: {"start":"2023-08-27","end":"2024-08-31","val":18490268000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28"}
Revenues latest: {"start":"2023-08-27","end":"2024-08-31","val":18490268000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2024"}
```

866787|revenue|2025-08-30 (tag Revenues):
```
Revenues original: {"start":"2024-09-01","end":"2025-08-30","val":18938717000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27"}
Revenues latest: {"start":"2024-09-01","end":"2025-08-30","val":18938717000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2025"}
```

866787|revenue|2026-08-29 (tag Revenues):
```
Revenues original: {"start":"2025-08-31","end":"2026-08-29","val":20338555000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026"}
Revenues latest: {"start":"2025-08-31","end":"2026-08-29","val":20338555000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026"}
```

866787|stockholders equity|2022-08-27 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2022-08-27","val":-3538913000,"accn":"0001558370-22-015239","fy":2022,"fp":"FY","form":"10-K","filed":"2022-10-24"}
StockholdersEquity latest: {"end":"2022-08-27","val":-3538913000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27","frame":"CY2022Q3I"}
```

866787|stockholders equity|2023-08-26 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2023-08-26","val":-4349894000,"accn":"0001558370-23-016668","fy":2023,"fp":"FY","form":"10-K","filed":"2023-10-24"}
StockholdersEquity latest: {"end":"2023-08-26","val":-4349894000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2023Q3I"}
```

866787|stockholders equity|2024-08-31 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2024-08-31","val":-4749614000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28"}
StockholdersEquity latest: {"end":"2024-08-31","val":-4749614000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2024Q3I"}
```

866787|stockholders equity|2025-08-30 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2025-08-30","val":-3414313000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27"}
StockholdersEquity latest: {"end":"2025-08-30","val":-3414313000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2025Q3I"}
```

866787|stockholders equity|2026-08-29 (tag StockholdersEquity):
```
StockholdersEquity original: {"end":"2026-08-29","val":-2502470000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026Q3I"}
StockholdersEquity latest: {"end":"2026-08-29","val":-2502470000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026Q3I"}
```

866787|total assets|2022-08-27 (tag Assets):
```
Assets original: {"end":"2022-08-27","val":15275043000,"accn":"0001558370-22-015239","fy":2022,"fp":"FY","form":"10-K","filed":"2022-10-24"}
Assets latest: {"end":"2022-08-27","val":15275043000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28","frame":"CY2022Q3I"}
```

866787|total assets|2023-08-26 (tag Assets):
```
Assets original: {"end":"2023-08-26","val":15985878000,"accn":"0001558370-23-016668","fy":2023,"fp":"FY","form":"10-K","filed":"2023-10-24"}
Assets latest: {"end":"2023-08-26","val":15985878000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28","frame":"CY2023Q3I"}
```

866787|total assets|2024-08-31 (tag Assets):
```
Assets original: {"end":"2024-08-31","val":17176538000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28"}
Assets latest: {"end":"2024-08-31","val":17176538000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27","frame":"CY2024Q3I"}
```

866787|total assets|2025-08-30 (tag Assets):
```
Assets original: {"end":"2025-08-30","val":19355324000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27"}
Assets latest: {"end":"2025-08-30","val":19355324000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2025Q3I"}
```

866787|total assets|2026-08-29 (tag Assets):
```
Assets original: {"end":"2026-08-29","val":21630510000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026Q3I"}
Assets latest: {"end":"2026-08-29","val":21630510000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026Q3I"}
```

866787|total liabilities|2022-08-27 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2022-08-27","val":15275043000,"accn":"0001558370-22-015239","fy":2022,"fp":"FY","form":"10-K","filed":"2022-10-24"}
LiabilitiesAndStockholdersEquity latest: {"end":"2022-08-27","val":15275043000,"accn":"0001558370-23-016668","fy":2023,"fp":"FY","form":"10-K","filed":"2023-10-24","frame":"CY2022Q3I"}
StockholdersEquity original: {"end":"2022-08-27","val":-3538913000,"accn":"0001558370-22-015239","fy":2022,"fp":"FY","form":"10-K","filed":"2022-10-24"}
StockholdersEquity latest: {"end":"2022-08-27","val":-3538913000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27","frame":"CY2022Q3I"}
```
Derived original: 15275043000 - (-3538913000) = 18813956000
Derived latest: 15275043000 - (-3538913000) = 18813956000

866787|total liabilities|2023-08-26 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2023-08-26","val":15985878000,"accn":"0001558370-23-016668","fy":2023,"fp":"FY","form":"10-K","filed":"2023-10-24"}
LiabilitiesAndStockholdersEquity latest: {"end":"2023-08-26","val":15985878000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28","frame":"CY2023Q3I"}
StockholdersEquity original: {"end":"2023-08-26","val":-4349894000,"accn":"0001558370-23-016668","fy":2023,"fp":"FY","form":"10-K","filed":"2023-10-24"}
StockholdersEquity latest: {"end":"2023-08-26","val":-4349894000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2023Q3I"}
```
Derived original: 15985878000 - (-4349894000) = 20335772000
Derived latest: 15985878000 - (-4349894000) = 20335772000

866787|total liabilities|2024-08-31 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2024-08-31","val":17176538000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28"}
LiabilitiesAndStockholdersEquity latest: {"end":"2024-08-31","val":17176538000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27","frame":"CY2024Q3I"}
StockholdersEquity original: {"end":"2024-08-31","val":-4749614000,"accn":"0001558370-24-013758","fy":2024,"fp":"FY","form":"10-K","filed":"2024-10-28"}
StockholdersEquity latest: {"end":"2024-08-31","val":-4749614000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2024Q3I"}
```
Derived original: 17176538000 - (-4749614000) = 21926152000
Derived latest: 17176538000 - (-4749614000) = 21926152000

866787|total liabilities|2025-08-30 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2025-08-30","val":19355324000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27"}
LiabilitiesAndStockholdersEquity latest: {"end":"2025-08-30","val":19355324000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2025Q3I"}
StockholdersEquity original: {"end":"2025-08-30","val":-3414313000,"accn":"0001104659-25-102611","fy":2025,"fp":"FY","form":"10-K","filed":"2025-10-27"}
StockholdersEquity latest: {"end":"2025-08-30","val":-3414313000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2025Q3I"}
```
Derived original: 19355324000 - (-3414313000) = 22769637000
Derived latest: 19355324000 - (-3414313000) = 22769637000

866787|total liabilities|2026-08-29 (tag derived):
```
LiabilitiesAndStockholdersEquity original: {"end":"2026-08-29","val":21630510000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026Q3I"}
LiabilitiesAndStockholdersEquity latest: {"end":"2026-08-29","val":21630510000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026Q3I"}
StockholdersEquity original: {"end":"2026-08-29","val":-2502470000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026Q3I"}
StockholdersEquity latest: {"end":"2026-08-29","val":-2502470000,"accn":"0001104659-26-118791","fy":2026,"fp":"FY","form":"10-K","filed":"2026-10-26","frame":"CY2026Q3I"}
```
Derived original: 21630510000 - (-2502470000) = 24132980000
Derived latest: 21630510000 - (-2502470000) = 24132980000

### PULL 3 ratio arithmetic (from the table values)

```
815556 2025-12-31 net margin % = 1258400000 / 8200500000 x 100 = 15.35; liabilities-to-equity = 1109300000 / 3943600000 = 0.28
815556 2024-12-31 net margin % = 1150600000 / 7546000000 x 100 = 15.25; liabilities-to-equity = 1081700000 / 3616300000 = 0.30
815556 2023-12-31 net margin % = 1155000000 / 7346700000 x 100 = 15.72; liabilities-to-equity = 1114100000 / 3348800000 = 0.33
815556 2022-12-31 net margin % = 1086900000 / 6980600000 x 100 = 15.57; liabilities-to-equity = 1385400000 / 3163200000 = 0.44
815556 2021-12-31 net margin % = 925000000 / 6010900000 x 100 = 15.39; liabilities-to-equity = 1256800000 / 3042200000 = 0.41
277135 2025-12-31 net margin % = 1706000000 / 17942000000 x 100 = 9.51; liabilities-to-equity = 5226000000 / 3736000000 = 1.40
277135 2024-12-31 net margin % = 1909000000 / 17168000000 x 100 = 11.12; liabilities-to-equity = 5471000000 / 3358000000 = 1.63
277135 2023-12-31 net margin % = 1829000000 / 16478000000 x 100 = 11.10; liabilities-to-equity = 5032000000 / 3115000000 = 1.62
277135 2022-12-31 net margin % = 1547000000 / 15228000000 x 100 = 10.16; liabilities-to-equity = 5148000000 / 2440000000 = 2.11
277135 2021-12-31 net margin % = 1043000000 / 13022000000 x 100 = 8.01; liabilities-to-equity = 4718000000 / 1874000000 = 2.52
84839 2025-12-31 net margin % = 526705000 / 3761050000 x 100 = 14.00; liabilities-to-equity = 1766202000 / 1374321000 = 1.29
84839 2024-12-31 net margin % = 466379000 / 3388708000 x 100 = 13.76; liabilities-to-equity = 1489102000 / 1330593000 = 1.12
84839 2023-12-31 net margin % = 434957000 / 3073278000 x 100 = 14.15; liabilities-to-equity = 1439893000 / 1155567000 = 1.25
84839 2022-12-31 net margin % = 368599000 / 2695823000 x 100 = 13.67; liabilities-to-equity = 854831000 / 1267197000 = 0.67
84839 2021-12-31 net margin % = 350687000 / 2424300000 x 100 = 14.47; liabilities-to-equity = 898822000 / 1082048000 = 0.83
29534 2026-01-30 net margin % = 1512311000 / 42724369000 x 100 = 3.54; liabilities-to-equity = 22451768000 / 8511962000 = 2.64
29534 2025-01-31 net margin % = 1125253000 / 40612308000 x 100 = 2.77; liabilities-to-equity = 23719026000 / 7413707000 = 3.20
29534 2024-02-02 net margin % = 1661274000 / 38691609000 x 100 = 4.29; liabilities-to-equity = 24046472000 / 6749119000 = 3.56
29534 2023-02-03 net margin % = 2415989000 / 37844863000 x 100 = 6.38; liabilities-to-equity = 23541595000 / 5541772000 = 4.25
29534 2022-01-28 net margin % = 2399232000 / 34220449000 x 100 = 7.01; liabilities-to-equity = 20065385000 / 6261986000 = 3.20
866787 2026-08-29 net margin % = 2572777000 / 20338555000 x 100 = 12.65; liabilities-to-equity = 24132980000 / -2502470000 = -9.64
866787 2025-08-30 net margin % = 2498247000 / 18938717000 x 100 = 13.19; liabilities-to-equity = 22769637000 / -3414313000 = -6.67
866787 2024-08-31 net margin % = 2662427000 / 18490268000 x 100 = 14.40; liabilities-to-equity = 21926152000 / -4749614000 = -4.62
866787 2023-08-26 net margin % = 2528426000 / 17457209000 x 100 = 14.48; liabilities-to-equity = 20335772000 / -4349894000 = -4.68
866787 2022-08-27 net margin % = 2429604000 / 16252230000 x 100 = 14.95; liabilities-to-equity = 18813956000 / -3538913000 = -5.32
```
