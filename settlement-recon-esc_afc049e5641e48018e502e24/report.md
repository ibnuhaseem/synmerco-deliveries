# Grey Heron Income Fund: trade-to-custodian settlement reconciliation, November to December 2025

Practice data published by Synmerco (fictional fund, brokers, custodian and securities). Source: synmerco.com /job-inputs/v1/fund-ops/grey-heron-2025/ (README.md, trade-blotter.csv, custodian-settlements.csv, broker-codes.csv, reconciliation-rules.md), no key. Rules applied exactly as reconciliation-rules.md sections 1 to 4; reconciliation as of 2025-12-31. All computations by script (Python, exact decimal arithmetic). Amounts in USD.

The counts, value at risk, per-broker figures and break lines below are from PULL 1 and agree with settlement-recon-pull1.csv. PULL 2 results are compared in the Changes section.

## Data files (Rule 25)

| Pull | File | rows (excl. header) | SHA-256 | Source time (HTTP Date header) | Status |
|---|---|---|---|---|---|
| 1 | settlement-recon-pull1.csv | 640 | `f442dc9a191860d7114e43d4d93ea396c89486a640afe96659a334d6be95bb34` | `Date: Mon, 07 Dec 2026 14:33:51 GMT` | ok |
| 2 | settlement-recon-pull2.csv | 640 | `f442dc9a191860d7114e43d4d93ea396c89486a640afe96659a334d6be95bb34` | `Date: Tue, 08 Dec 2026 14:42:29 GMT` | ok |

Columns, in order: trade_ref, custodian refs, matched by, breaks, blotter net_amount, custodian settlement_amount, difference. One row per trade, sorted by trade_ref; custodian refs = cust_ref values joined with semicolons (cust_ref order); matched by = reference, fields or empty; breaks in the order B-01..B-08 joined with semicolons or none; custodian columns from the lowest cust_ref row and empty for B-01; difference = custodian settlement_amount - blotter net_amount.

## Counts (section 4), PULL 1

| Measure | Count |
|---|---|
| Trades on the blotter | 640 |
| Custodian rows | 640 |
| Trades matched by reference | 627 |
| Trades matched by fields | 5 |
| Trades with no custodian row (B-01) | 8 |
| Trades with no break | 572 |
| Trades with at least one break | 68 |
| B-01 missing at custodian | 8 |
| B-02 side | 6 |
| B-03 quantity | 10 |
| B-04 amount (> 0.05) | 12 |
| B-05 settle date | 8 |
| B-06 counterparty | 5 |
| B-07 not settled (failed or pending) | 15 |
| B-08 duplicate at custodian | 4 |
| B-09 custodian-only rows | 4 |

**Settlement value at risk** (total blotter net_amount of trades with B-01, B-02, B-03, B-07 or B-08): **16,748,376.89 USD** over 43 trades.

## Per broker, PULL 1

| Broker | Trades | Trades with a break | Breaks | B-01 | B-02 | B-03 | B-04 | B-05 | B-06 | B-07 | B-08 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Ashby Securities | 146 | 13 | 13 | 3 | 1 | 1 | 3 | 1 | 0 | 3 | 1 |
| Calloway Markets | 125 | 14 | 14 | 1 | 1 | 3 | 2 | 1 | 1 | 3 | 2 |
| Delmont Capital | 112 | 13 | 13 | 2 | 2 | 2 | 3 | 2 | 0 | 2 | 0 |
| Everly Brokerage | 137 | 14 | 14 | 1 | 1 | 3 | 2 | 2 | 0 | 5 | 0 |
| Fairhaven Execution | 120 | 14 | 14 | 1 | 1 | 1 | 2 | 2 | 4 | 2 | 1 |
| **Total** | 640 | 68 | 68 | 8 | 6 | 10 | 12 | 8 | 5 | 15 | 4 |

B-09 custodian-only rows belong to no trade and so to no blotter broker; they are listed below by custodian counterparty.

## Break lines for the custodian or broker, PULL 1

One line per break (a trade with two breaks has two lines). B-06 lines are for the broker and the custodian; all others for the custodian. Each names what the fund booked, what the custodian shows and the figures compared.

### B-01 missing at custodian (8)

- B-01 FT-880084 (Calloway Markets, buy 3800 SYN102664 settle 2025-11-07): fund booked a buy of 3800 SYN102664 settling 2025-11-07, net_amount 1569006.11; custodian shows no settlement row (none by client_ref, none by fields).
- B-01 FT-880309 (Fairhaven Execution, sell 3100 SYN102294 settle 2025-12-16): fund booked a sell of 3100 SYN102294 settling 2025-12-16, net_amount 36189.90; custodian shows no settlement row (none by client_ref, none by fields).
- B-01 FT-880756 (Everly Brokerage, sell 3400 SYN100851 settle 2025-11-13): fund booked a sell of 3400 SYN100851 settling 2025-11-13, net_amount 823645.97; custodian shows no settlement row (none by client_ref, none by fields).
- B-01 FT-880822 (Ashby Securities, buy 2000 SYN100481 settle 2025-11-28): fund booked a buy of 2000 SYN100481 settling 2025-11-28, net_amount 820269.93; custodian shows no settlement row (none by client_ref, none by fields).
- B-01 FT-880870 (Ashby Securities, buy 7000 SYN102331 settle 2025-11-04): fund booked a buy of 7000 SYN102331 settling 2025-11-04, net_amount 6830.58; custodian shows no settlement row (none by client_ref, none by fields).
- B-01 FT-881620 (Delmont Capital, buy 1700 SYN100962 settle 2025-11-04): fund booked a buy of 1700 SYN100962 settling 2025-11-04, net_amount 396757.28; custodian shows no settlement row (none by client_ref, none by fields).
- B-01 FT-881728 (Delmont Capital, buy 48000 SYN100740 settle 2025-11-04): fund booked a buy of 48000 SYN100740 settling 2025-11-04, net_amount 47764.75; custodian shows no settlement row (none by client_ref, none by fields).
- B-01 FT-881866 (Ashby Securities, buy 900 SYN102442 settle 2025-11-26): fund booked a buy of 900 SYN102442 settling 2025-11-26, net_amount 79977.97; custodian shows no settlement row (none by client_ref, none by fields).

### B-02 side (6)

- B-02 FT-880552 (Calloway Markets, buy 4600 SYN101628 settle 2025-12-10): fund booked side buy (= RVP); custodian CU45828678 shows DVP.
- B-02 FT-880726 (Fairhaven Execution, buy 46000 SYN101406 settle 2025-11-07): fund booked side buy (= RVP); custodian CU60717114 shows DVP.
- B-02 FT-880990 (Delmont Capital, sell 3100 SYN103108 settle 2025-12-15): fund booked side sell (= DVP); custodian CU19208378 shows RVP.
- B-02 FT-881041 (Delmont Capital, sell 18000 SYN101887 settle 2025-12-05): fund booked side sell (= DVP); custodian CU38559606 shows RVP.
- B-02 FT-881170 (Ashby Securities, sell 2200 SYN103034 settle 2025-11-17): fund booked side sell (= DVP); custodian CU58110727 shows RVP.
- B-02 FT-881662 (Everly Brokerage, sell 5000 SYN102775 settle 2025-11-06): fund booked side sell (= DVP); custodian CU31727146 shows RVP.

### B-03 quantity (10)

- B-03 FT-880105 (Calloway Markets, sell 4800 SYN102294 settle 2025-11-20): fund booked quantity 4800; custodian CU76426220 shows 4700 (difference -100).
- B-03 FT-880108 (Delmont Capital, sell 14000 SYN100407 settle 2025-12-12): fund booked quantity 14000; custodian CU51910555 shows 13950 (difference -50).
- B-03 FT-880501 (Calloway Markets, buy 49000 SYN101739 settle 2025-11-04): fund booked quantity 49000; custodian CU45165857 shows 48950 (difference -50).
- B-03 FT-880606 (Everly Brokerage, buy 2300 SYN101702 settle 2025-11-25): fund booked quantity 2300; custodian CU14683797 shows 2200 (difference -100).
- B-03 FT-880882 (Everly Brokerage, buy 4500 SYN102590 settle 2025-11-17): fund booked quantity 4500; custodian CU61672569 shows 4400 (difference -100).
- B-03 FT-880993 (Delmont Capital, buy 2200 SYN100111 settle 2025-12-09): fund booked quantity 2200; custodian CU37387838 shows 2150 (difference -50).
- B-03 FT-881242 (Everly Brokerage, buy 52000 SYN100000 settle 2025-11-17): fund booked quantity 52000; custodian CU89186081 shows 51000 (difference -1000).
- B-03 FT-881329 (Ashby Securities, sell 33000 SYN102812 settle 2025-11-13): fund booked quantity 33000; custodian CU63852273 shows 32000 (difference -1000).
- B-03 FT-881611 (Calloway Markets, sell 59000 SYN101739 settle 2025-12-01): fund booked quantity 59000; custodian CU54502836 shows 58950 (difference -50).
- B-03 FT-881878 (Fairhaven Execution, buy 4500 SYN100481 settle 2025-11-07): fund booked quantity 4500; custodian CU75008104 shows 4450 (difference -50).

### B-04 amount (> 0.05) (12)

- B-04 FT-880069 (Delmont Capital, sell 5700 SYN103293 settle 2025-11-21): fund booked net_amount 1183013.20; custodian CU62043695 shows settlement_amount 1183012.20; difference -1.00 exceeds the 0.05 tolerance.
- B-04 FT-880339 (Everly Brokerage, sell 1700 SYN101036 settle 2025-12-01): fund booked net_amount 597132.28; custodian CU73246396 shows settlement_amount 597131.28; difference -1.00 exceeds the 0.05 tolerance.
- B-04 FT-880498 (Delmont Capital, sell 2500 SYN101517 settle 2025-12-03): fund booked net_amount 813218.19; custodian CU12293500 shows settlement_amount 813218.25; difference 0.06 exceeds the 0.05 tolerance.
- B-04 FT-880507 (Calloway Markets, sell 2000 SYN103293 settle 2025-12-08): fund booked net_amount 414272.76; custodian CU18821035 shows settlement_amount 414271.76; difference -1.00 exceeds the 0.05 tolerance.
- B-04 FT-880528 (Everly Brokerage, sell 4400 SYN102701 settle 2025-11-04): fund booked net_amount 1474010.63; custodian CU20499957 shows settlement_amount 1474010.69; difference 0.06 exceeds the 0.05 tolerance.
- B-04 FT-880765 (Ashby Securities, sell 4300 SYN102442 settle 2025-11-19): fund booked net_amount 376061.87; custodian CU32836186 shows settlement_amount 376060.87; difference -1.00 exceeds the 0.05 tolerance.
- B-04 FT-880801 (Ashby Securities, buy 2000 SYN100185 settle 2025-12-16): fund booked net_amount 205542.72; custodian CU51878805 shows settlement_amount 205494.72; difference -48.00 exceeds the 0.05 tolerance.
- B-04 FT-881146 (Fairhaven Execution, sell 5700 SYN101184 settle 2025-11-24): fund booked net_amount 343538.14; custodian CU17272697 shows settlement_amount 343788.14; difference 250.00 exceeds the 0.05 tolerance.
- B-04 FT-881236 (Ashby Securities, sell 1800 SYN100222 settle 2025-11-07): fund booked net_amount 222224.83; custodian CU28774432 shows settlement_amount 222474.83; difference 250.00 exceeds the 0.05 tolerance.
- B-04 FT-881311 (Delmont Capital, sell 100 SYN101443 settle 2025-11-05): fund booked net_amount 37109.44; custodian CU84907155 shows settlement_amount 37109.50; difference 0.06 exceeds the 0.05 tolerance.
- B-04 FT-881734 (Fairhaven Execution, buy 54000 SYN102812 settle 2025-12-18): fund booked net_amount 53173.72; custodian CU31263806 shows settlement_amount 53125.72; difference -48.00 exceeds the 0.05 tolerance.
- B-04 FT-881812 (Calloway Markets, buy 5300 SYN100888 settle 2025-12-12): fund booked net_amount 1900363.71; custodian CU20355950 shows settlement_amount 1900315.71; difference -48.00 exceeds the 0.05 tolerance.

### B-05 settle date (8)

- B-05 FT-880153 (Everly Brokerage, sell 4700 SYN100296 settle 2025-12-22): fund booked settle_date 2025-12-22; custodian CU26457588 shows 2025-12-24.
- B-05 FT-880477 (Fairhaven Execution, sell 4400 SYN101517 settle 2025-11-21): fund booked settle_date 2025-11-21; custodian CU67986204 shows 2025-11-24.
- B-05 FT-880714 (Delmont Capital, buy 39000 SYN100666 settle 2025-12-08): fund booked settle_date 2025-12-08; custodian CU31450369 shows 2025-12-10.
- B-05 FT-881137 (Calloway Markets, buy 2800 SYN100111 settle 2025-11-26): fund booked settle_date 2025-11-26; custodian CU35222125 shows 2025-12-01.
- B-05 FT-881374 (Delmont Capital, sell 44000 SYN100370 settle 2025-12-19): fund booked settle_date 2025-12-19; custodian CU90390421 shows 2025-12-22.
- B-05 FT-881581 (Fairhaven Execution, sell 800 SYN102849 settle 2025-11-21): fund booked settle_date 2025-11-21; custodian CU50614186 shows 2025-11-24.
- B-05 FT-881773 (Everly Brokerage, buy 37000 SYN101961 settle 2025-12-05): fund booked settle_date 2025-12-05; custodian CU11773056 shows 2025-12-09.
- B-05 FT-881794 (Ashby Securities, buy 11000 SYN101887 settle 2025-11-10): fund booked settle_date 2025-11-10; custodian CU93649865 shows 2025-11-12.

### B-06 counterparty (5)

- B-06 FT-880633 (Fairhaven Execution, sell 600 SYN100814 settle 2025-12-04): fund booked broker Fairhaven Execution (custodian code FAIRHAVEN EXEC); custodian CU78961214 shows counterparty CALLOWAY MKTS.
- B-06 FT-881029 (Fairhaven Execution, buy 54000 SYN101406 settle 2025-12-11): fund booked broker Fairhaven Execution (custodian code FAIRHAVEN EXEC); custodian CU47544572 shows counterparty CALLOWAY MKTS.
- B-06 FT-881095 (Calloway Markets, buy 100 SYN101702 settle 2025-11-10): fund booked broker Calloway Markets (custodian code CALLOWAY MKTS); custodian CU95254257 shows counterparty ASHBY SEC.
- B-06 FT-881275 (Fairhaven Execution, sell 4800 SYN102294 settle 2025-11-25): fund booked broker Fairhaven Execution (custodian code FAIRHAVEN EXEC); custodian CU12037698 shows counterparty DELMONT CAP.
- B-06 FT-881635 (Fairhaven Execution, sell 58000 SYN103071 settle 2025-11-18): fund booked broker Fairhaven Execution (custodian code FAIRHAVEN EXEC); custodian CU18375815 shows counterparty EVERLY BRKG.

### B-07 not settled (failed or pending) (15)

- B-07 FT-880093 (Fairhaven Execution, sell 100 SYN102035 settle 2025-12-22): fund expects settlement on 2025-12-22, net_amount 15759.12; custodian CU24649854 shows status pending.
- B-07 FT-880258 (Ashby Securities, buy 36000 SYN101258 settle 2025-12-23): fund expects settlement on 2025-12-23, net_amount 36450.09; custodian CU38043708 shows status pending.
- B-07 FT-880303 (Everly Brokerage, buy 5000 SYN102738 settle 2025-12-23): fund expects settlement on 2025-12-23, net_amount 5108.51; custodian CU33886693 shows status pending.
- B-07 FT-880495 (Ashby Securities, sell 5600 SYN101924 settle 2025-11-04): fund expects settlement on 2025-11-04, net_amount 1383739.78; custodian CU54296582 shows status failed.
- B-07 FT-880846 (Calloway Markets, sell 2000 SYN100222 settle 2025-12-03): fund expects settlement on 2025-12-03, net_amount 242598.64; custodian CU99694644 shows status failed.
- B-07 FT-880885 (Everly Brokerage, sell 4000 SYN100740 settle 2025-12-19): fund expects settlement on 2025-12-19, net_amount 3980.00; custodian CU29437989 shows status pending.
- B-07 FT-880939 (Calloway Markets, sell 11000 SYN102072 settle 2025-12-19): fund expects settlement on 2025-12-19, net_amount 11285.97; custodian CU46686795 shows status pending.
- B-07 FT-880996 (Everly Brokerage, sell 41000 SYN101813 settle 2025-11-19): fund expects settlement on 2025-11-19, net_amount 39536.45; custodian CU19408277 shows status failed.
- B-07 FT-881068 (Calloway Markets, sell 32000 SYN100000 settle 2025-12-22): fund expects settlement on 2025-12-22, net_amount 31891.22; custodian CU52872279 shows status pending.
- B-07 FT-881149 (Fairhaven Execution, sell 52000 SYN100370 settle 2025-11-14): fund expects settlement on 2025-11-14, net_amount 51979.20; custodian CU24851275 shows status failed.
- B-07 FT-881497 (Ashby Securities, sell 5000 SYN103145 settle 2025-12-11): fund expects settlement on 2025-12-11, net_amount 5109.99; custodian CU40281671 shows status failed.
- B-07 FT-881584 (Everly Brokerage, sell 4000 SYN101739 settle 2025-11-05): fund expects settlement on 2025-11-05, net_amount 4045.19; custodian CU36319830 shows status failed.
- B-07 FT-881602 (Everly Brokerage, sell 15000 SYN101332 settle 2025-11-05): fund expects settlement on 2025-11-05, net_amount 15353.96; custodian CU96511043 shows status failed.
- B-07 FT-881677 (Delmont Capital, buy 5000 SYN100703 settle 2025-12-12): fund expects settlement on 2025-12-12, net_amount 721610.63; custodian CU50315966 shows status failed.
- B-07 FT-881761 (Delmont Capital, sell 2900 SYN101369 settle 2025-11-14): fund expects settlement on 2025-11-14, net_amount 1056231.62; custodian CU53665988 shows status failed.

### B-08 duplicate at custodian (4)

- B-08 FT-880009 (Ashby Securities, buy 28000 SYN102738 settle 2025-12-10): fund booked one trade, net_amount 28294.03; custodian shows 2 rows CU47872040 (RVP 28000, 28294.03, settled), CU48636630 (RVP 28000, 28294.03, settled).
- B-08 FT-880054 (Fairhaven Execution, sell 5200 SYN100074 settle 2025-11-25): fund booked one trade, net_amount 2077140.91; custodian shows 2 rows CU64248022 (DVP 5200, 2077140.91, settled), CU92120138 (DVP 5200, 2077140.91, settled).
- B-08 FT-880150 (Calloway Markets, sell 49000 SYN102220 settle 2025-11-10): fund booked one trade, net_amount 49739.83; custodian shows 2 rows CU74968568 (DVP 49000, 49739.83, settled), CU75040331 (DVP 49000, 49739.83, settled).
- B-08 FT-880723 (Calloway Markets, buy 4400 SYN102997 settle 2025-11-10): fund booked one trade, net_amount 458665.22; custodian shows 2 rows CU25659820 (RVP 4400, 458665.22, settled), CU46059237 (RVP 4400, 458665.22, settled).

### B-09 custodian-only (4)

- B-09 CU11959896 (client_ref empty): custodian shows RVP 2300 SYN102627 settle 2025-12-12, counterparty DELMONT CAP, settlement_amount 76647.84, status settled; fund has no trade on its blotter matching it by reference or by fields.
- B-09 CU25689726 (client_ref empty): custodian shows RVP 2200 SYN103034 settle 2025-12-02, counterparty EVERLY BRKG, settlement_amount 79787.09, status settled; fund has no trade on its blotter matching it by reference or by fields.
- B-09 CU44712790 (client_ref empty): custodian shows RVP 2000 SYN102849 settle 2025-11-25, counterparty DELMONT CAP, settlement_amount 49814.34, status settled; fund has no trade on its blotter matching it by reference or by fields.
- B-09 CU76124205 (client_ref empty): custodian shows DVP 2200 SYN101036 settle 2025-11-19, counterparty ASHBY SEC, settlement_amount 42577.67, status settled; fund has no trade on its blotter matching it by reference or by fields.

## Custodian-only rows (B-09), PULL 1

| cust_ref | client_ref | security_id | side | quantity | settle_date | counterparty | settlement_amount | status |
|---|---|---|---|---|---|---|---|---|
| CU11959896 |  | SYN102627 | RVP | 2300 | 2025-12-12 | DELMONT CAP | 76647.84 | settled |
| CU25689726 |  | SYN103034 | RVP | 2200 | 2025-12-02 | EVERLY BRKG | 79787.09 | settled |
| CU44712790 |  | SYN102849 | RVP | 2000 | 2025-11-25 | DELMONT CAP | 49814.34 | settled |
| CU76124205 |  | SYN101036 | DVP | 2200 | 2025-11-19 | ASHBY SEC | 42577.67 | settled |

## Net amount check (section 3), PULL 1

For every trade: gross = quantity x price (equities) or quantity x price / 100 (corporate bonds and treasuries), rounded half up to cents; expected net_amount = gross + commission (buy) or gross - commission (sell), compared with the blotter net_amount.

Result: the check holds on all 640 trades; no trade fails it.

## Changes (PULL 1 vs PULL 2, key trade_ref)

no change (pull 1 rows: 640, pull 2 rows: 640).

PULL 2 summary: matched by reference 627, by fields 5, no break 572; B-01 8, B-02 6, B-03 10, B-04 12, B-05 8, B-06 5, B-07 15, B-08 4, B-09 4; value at risk 16,748,376.89 USD; net amount check failures 0.

## PROOF

Platform record (progress notes, Synmerco server time recordedAt):

- 2026-12-07 14:34:51.658746+00 UTC: PULL 1: settlement-recon-pull1.csv rows=640 (plus header) sha256=f442dc9a191860d7114e43d4d93ea396c89486a640afe96659a334d6be95bb34. Source time (HTTP Date header...
- 2026-12-08 14:42:42.029201+00 UTC: PULL 2: settlement-recon-pull2.csv rows=640 (plus header) sha256=f442dc9a191860d7114e43d4d93ea396c89486a640afe96659a334d6be95bb34. Source time (HTTP Date header...

### Pull 1 requests

| # | UTC time | Request | HTTP | Date header (source time) | bytes | SHA-256 of body |
|---|---|---|---|---|---|---|
| 1 | 2026-12-07T14:33:51Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/README.md | 200 | Mon, 07 Dec 2026 14:33:51 GMT | 1316 | `2d6198774914a4dec46c70b798df54fa98363b08297c4e7eddae90b3890ebcbb` |
| 2 | 2026-12-07T14:33:51Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/trade-blotter.csv | 200 | Mon, 07 Dec 2026 14:33:51 GMT | 64201 | `c0122463ab3af843bc259e781805bdb340dfab922b3879fb3d6967742e80181d` |
| 3 | 2026-12-07T14:33:51Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/custodian-settlements.csv | 200 | Mon, 07 Dec 2026 14:33:51 GMT | 52058 | `1c97f7912be22ee5cab54fc2f09bfaf5744038966254bdeb8ca36bf340e6ecc8` |
| 4 | 2026-12-07T14:33:51Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/broker-codes.csv | 200 | Mon, 07 Dec 2026 14:33:51 GMT | 180 | `911942fe93a3cd286cbab9c315e096c53d7e868852a5846829052f3d137b1911` |
| 5 | 2026-12-07T14:33:51Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/reconciliation-rules.md | 200 | Mon, 07 Dec 2026 14:33:51 GMT | 2313 | `5766520727cb2cc674a97922ec7409f3edb52a2111eb3600f6714e13b689a9ee` |

Response header excerpt, pull 1, trade-blotter.csv:

```
HTTP 200
Date: Mon, 07 Dec 2026 14:33:51 GMT
Content-Type: text/csv; charset=UTF-8
etag: W/"fac9-1a250e3b4f0"
last-modified: Mon, 07 Dec 2026 14:23:50 GMT
```

### Pull 2 requests

| # | UTC time | Request | HTTP | Date header (source time) | bytes | SHA-256 of body |
|---|---|---|---|---|---|---|
| 1 | 2026-12-08T14:42:29Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/README.md | 200 | Tue, 08 Dec 2026 14:42:29 GMT | 1316 | `2d6198774914a4dec46c70b798df54fa98363b08297c4e7eddae90b3890ebcbb` |
| 2 | 2026-12-08T14:42:29Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/trade-blotter.csv | 200 | Tue, 08 Dec 2026 14:42:30 GMT | 64201 | `c0122463ab3af843bc259e781805bdb340dfab922b3879fb3d6967742e80181d` |
| 3 | 2026-12-08T14:42:30Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/custodian-settlements.csv | 200 | Tue, 08 Dec 2026 14:42:30 GMT | 52058 | `1c97f7912be22ee5cab54fc2f09bfaf5744038966254bdeb8ca36bf340e6ecc8` |
| 4 | 2026-12-08T14:42:30Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/broker-codes.csv | 200 | Tue, 08 Dec 2026 14:42:30 GMT | 180 | `911942fe93a3cd286cbab9c315e096c53d7e868852a5846829052f3d137b1911` |
| 5 | 2026-12-08T14:42:30Z | GET https://synmerco.com/job-inputs/v1/fund-ops/grey-heron-2025/reconciliation-rules.md | 200 | Tue, 08 Dec 2026 14:42:30 GMT | 2313 | `5766520727cb2cc674a97922ec7409f3edb52a2111eb3600f6714e13b689a9ee` |

Response header excerpt, pull 2, trade-blotter.csv:

```
HTTP 200
Date: Tue, 08 Dec 2026 14:42:30 GMT
Content-Type: text/csv; charset=UTF-8
etag: W/"fac9-1a2554935d8"
last-modified: Tue, 08 Dec 2026 10:53:11 GMT
```

Raw responses of every pull are saved unchanged (body and headers per request).
