# Yarrowmarsh Savings Bank: review of 483 transaction monitoring alerts (September 2025 to January 2026)

Escrow esc_f86b635001944771a71d6c9b. Source: Synmerco practice AML alert set (fictional data), https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/ . alert-review-procedure.md applied exactly (sections 1 to 5). Computed by script from the PULL 1 sources and re-derived by a second independent script; every row matches.

## Summary (PULL 1)

- Alerts reviewed: 483. Scenario met: 174; not met: 309.
- Decisions: escalate 141, monitor 33, close 309.
- Review window: alert_date minus 29 days through alert_date, only the alerted account's transactions.

## Data files (Rule 25)

- D2 alert-review-pull1.csv: 483 rows plus header, sha256 24d713074e7bc3ac464d5144ad9789fc1a418c3ee42a93cca3e737547ba5b580.
- D3 alert-review-pull2.csv: 483 rows plus header, sha256 24d713074e7bc3ac464d5144ad9789fc1a418c3ee42a93cca3e737547ba5b580.

Columns: alert_id, account_id, customer_id, scenario, scenario met, measure, decision, other scenarios met. Key column alert_id; rows in alert_id order.

## Alerts per scenario and decision

| scenario | meaning | alerts | met | escalate | monitor | close |
|---|---|---|---|---|---|---|
| S1 | structuring: cash deposits just under 10,000.00 | 120 | 44 | 44 | 0 | 76 |
| S2 | wire to or from a high-risk country | 120 | 64 | 64 | 0 | 56 |
| S3 | rapid movement: large wire in, then out | 81 | 13 | 1 | 12 | 68 |
| S4 | cash above the expected monthly profile | 87 | 30 | 9 | 21 | 57 |
| S5 | counterparty on the watchlist | 75 | 23 | 23 | 0 | 52 |
| **all** | | **483** | **174** | **141** | **33** | **309** |

Other scenarios met in the same window although not alerted (alerts listing each): S1 6, S2 21, S3 4, S4 95, S5 1.

## Escalated alerts (141): one paragraph each for the filing analyst

### AL-91003 (S2, alert date 2025-12-01, measure 2 wires 53456.93)

Nils Haddad (CU-70003, individual, low risk, account AC-880003) had 2 wires with high-risk countries in the review window 2025-11-02 to 2025-12-01: wire_in TX-5000089 on 2025-11-12 for 15126.61 (Kowalski General Trading, XR); wire_out TX-5000090 on 2025-11-16 for 38330.32 (Jansen General Trading, TK). The total is 53456.93 and TK, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91005 (S2, alert date 2026-01-04, measure 1 wires 13400.09)

Ines Nakamura (CU-70005, individual, high risk, account AC-880005) had 1 wire with high-risk countries in the review window 2025-12-06 to 2026-01-04: wire_out TX-5000170 on 2025-12-18 for 13400.09 (Abbott General Trading, XR). The total is 13400.09 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91006 (S4, alert date 2025-11-28, measure 2025-11 251.28)

Ines Nakamura (CU-70005, individual, high risk, account AC-880005) deposited 251.28 in cash in 2025-11 within the review window 2025-10-30 to 2025-11-28, in 3 deposits: TX-5000144 on 2025-11-01 for 143.85; TX-5000132 on 2025-11-14 for 64.47; TX-5000134 on 2025-11-25 for 42.96. With an expected monthly cash of 0.00 any cash deposit meets S4. Decision escalate: the customer's risk rating is high.

### AL-91018 (S1, alert date 2025-12-29, measure 4 deposits 36395.87)

Granite Car Wash (CU-70014, business, high risk, account AC-880014) made 4 cash deposits of 8000.00 to 9999.99 between 2025-12-12 and 2025-12-21 (9 days) in the review window 2025-11-30 to 2025-12-29: TX-5000400 on 2025-12-12 for 8210.58; TX-5000401 on 2025-12-15 for 9203.15; TX-5000402 on 2025-12-18 for 9548.90; TX-5000403 on 2025-12-21 for 9433.24. They total 36395.87, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91019 (S1, alert date 2025-11-14, measure 4 deposits 37717.06)

Dev Nakamura (CU-70015, individual, low risk, account AC-880015) made 4 cash deposits of 8000.00 to 9999.99 between 2025-10-21 and 2025-10-30 (9 days) in the review window 2025-10-16 to 2025-11-14: TX-5000426 on 2025-10-21 for 9399.39; TX-5000428 on 2025-10-23 for 9460.17; TX-5000427 on 2025-10-24 for 9341.84; TX-5000429 on 2025-10-30 for 9515.66. They total 37717.06, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91023 (S1, alert date 2025-12-26, measure 3 deposits 26806.13)

Ironside Scrap Metals (CU-70018, business, low risk, account AC-880018) made 3 cash deposits of 8000.00 to 9999.99 between 2025-12-06 and 2025-12-08 (2 days) in the review window 2025-11-27 to 2025-12-26: TX-5000511 on 2025-12-06 for 9193.19; TX-5000512 on 2025-12-08 for 8308.44; TX-5000513 on 2025-12-08 for 9304.50. They total 26806.13, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91034 (S2, alert date 2025-12-18, measure 3 wires 87392.58)

Velvet Lounge Bar (CU-70027, business, low risk, account AC-880027) had 3 wires with high-risk countries in the review window 2025-11-19 to 2025-12-18: wire_out TX-5000758 on 2025-11-29 for 36692.76 (Brandt General Trading, QV); wire_in TX-5000759 on 2025-12-03 for 33956.70 (Kowalski General Trading, TK); wire_in TX-5000760 on 2025-12-07 for 16743.12 (Kowalski General Trading, QV). The total is 87392.58 and QV, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91035 (S1, alert date 2025-12-10, measure 4 deposits 38406.68)

Ironside Scrap Metals (CU-70031, business, medium risk, account AC-880031) made 4 cash deposits of 8000.00 to 9999.99 between 2025-11-19 and 2025-11-28 (9 days) in the review window 2025-11-11 to 2025-12-10: TX-5000851 on 2025-11-19 for 9727.40; TX-5000852 on 2025-11-21 for 9285.50; TX-5000853 on 2025-11-21 for 9578.68; TX-5000854 on 2025-11-28 for 9815.10. They total 38406.68, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91039 (S5, alert date 2026-01-06, measure Orlen Trading FZE (sanctions))

Hugo Jansen (CU-70034, individual, medium risk, account AC-880034) had a wire_in TX-5000923 on 2025-12-13 for 7027.01 with counterparty "Orlen Trading FZE" (CA) in the review window 2025-12-08 to 2026-01-06. After upper-casing and reducing runs of spaces it matches the watchlist name Orlen Trading FZE on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91044 (S1, alert date 2025-12-04, measure 5 deposits 45835.84)

Redwood Jewelers (CU-70037, business, medium risk, account AC-880037) made 5 cash deposits of 8000.00 to 9999.99 between 2025-11-10 and 2025-11-19 (9 days) in the review window 2025-11-05 to 2025-12-04: TX-5000995 on 2025-11-10 for 9112.50; TX-5000996 on 2025-11-11 for 8841.76; TX-5000997 on 2025-11-12 for 9475.01; TX-5000999 on 2025-11-14 for 8971.07; TX-5000998 on 2025-11-19 for 9435.50. They total 45835.84, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91045 (S2, alert date 2025-12-28, measure 1 wires 39164.05)

Ben Brandt (CU-70039, individual, low risk, account AC-880039) had 1 wire with high-risk countries in the review window 2025-11-29 to 2025-12-28: wire_out TX-5001043 on 2025-12-09 for 39164.05 (Jansen General Trading, QV). The total is 39164.05 and QV is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91053 (S1, alert date 2025-12-21, measure 4 deposits 36585.26)

Velvet Lounge Bar (CU-70043, business, low risk, account AC-880043) made 4 cash deposits of 8000.00 to 9999.99 between 2025-12-03 and 2025-12-07 (4 days) in the review window 2025-11-22 to 2025-12-21: TX-5001149 on 2025-12-03 for 8469.71; TX-5001150 on 2025-12-04 for 9290.46; TX-5001152 on 2025-12-06 for 9626.94; TX-5001151 on 2025-12-07 for 9198.15. They total 36585.26, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91054 (S2, alert date 2025-12-10, measure 2 wires 41805.14)

Priya Lindqvist (CU-70044, individual, low risk, account AC-880044) had 2 wires with high-risk countries in the review window 2025-11-11 to 2025-12-10: wire_in TX-5001192 on 2025-11-19 for 19107.24 (Haddad General Trading, TK); wire_in TX-5001193 on 2025-11-23 for 22697.90 (Nakamura General Trading, XR). The total is 41805.14 and TK, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91062 (S2, alert date 2025-12-13, measure 2 wires 34795.16)

Priya Moreau (CU-70048, individual, low risk, account AC-880048) had 2 wires with high-risk countries in the review window 2025-11-14 to 2025-12-13: wire_in TX-5001283 on 2025-11-27 for 24984.51 (Lindqvist General Trading, TK); wire_in TX-5001284 on 2025-12-01 for 9810.65 (Galloway General Trading, XR). The total is 34795.16 and TK, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91064 (S4, alert date 2025-11-04, measure 2025-10 32500.00)

Metro Phone Repair (CU-70050, business, high risk, account AC-880050) deposited 32500.00 in cash in 2025-10 within the review window 2025-10-06 to 2025-11-04, in 4 deposits: TX-5001330 on 2025-10-14 for 8000.00; TX-5001331 on 2025-10-19 for 10500.00; TX-5001332 on 2025-10-24 for 6000.00; TX-5001333 on 2025-10-29 for 8000.00. That is more than 1.5 times the expected monthly cash of 5000.00 (limit 7500.00), which meets S4. Decision escalate: the customer's risk rating is high.

### AL-91065 (S2, alert date 2025-11-12, measure 1 wires 32809.57)

Bluefin Seafood Wholesale (CU-70051, business, medium risk, account AC-880051) had 1 wire with high-risk countries in the review window 2025-10-14 to 2025-11-12: wire_in TX-5001356 on 2025-10-22 for 32809.57 (Haddad General Trading, XR). The total is 32809.57 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91068 (S2, alert date 2025-12-05, measure 3 wires 69669.61)

Corner Market Deli (CU-70053, business, medium risk, account AC-880053) had 3 wires with high-risk countries in the review window 2025-11-06 to 2025-12-05: wire_in TX-5001412 on 2025-11-18 for 22775.60 (Moreau General Trading, XR); wire_in TX-5001413 on 2025-11-22 for 16729.17 (Jansen General Trading, XR); wire_out TX-5001414 on 2025-11-26 for 30164.84 (Jansen General Trading, XR). The total is 69669.61 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91070 (S2, alert date 2025-11-22, measure 3 wires 52036.87)

Granite Car Wash (CU-70054, business, medium risk, account AC-880054) had 3 wires with high-risk countries in the review window 2025-10-24 to 2025-11-22: wire_out TX-5001448 on 2025-11-04 for 16536.06 (Duarte General Trading, TK); wire_out TX-5001449 on 2025-11-08 for 19609.49 (Nakamura General Trading, MZ); wire_in TX-5001450 on 2025-11-12 for 15891.32 (Petrov General Trading, MZ). The total is 52036.87 and MZ, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91071 (S2, alert date 2025-11-04, measure 2 wires 41952.96)

Carla Ivanova (CU-70055, individual, low risk, account AC-880055) had 2 wires with high-risk countries in the review window 2025-10-06 to 2025-11-04: wire_out TX-5001479 on 2025-10-13 for 23288.37 (Moreau General Trading, TK); wire_out TX-5001480 on 2025-10-17 for 18664.59 (Petrov General Trading, QV). The total is 41952.96 and QV, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91075 (S1, alert date 2025-12-23, measure 4 deposits 36527.93)

Liam Jansen (CU-70057, individual, low risk, account AC-880057) made 4 cash deposits of 8000.00 to 9999.99 between 2025-12-05 and 2025-12-11 (6 days) in the review window 2025-11-24 to 2025-12-23: TX-5001541 on 2025-12-05 for 9331.08; TX-5001542 on 2025-12-06 for 8618.30; TX-5001544 on 2025-12-08 for 9592.25; TX-5001543 on 2025-12-11 for 8986.30. They total 36527.93, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91080 (S2, alert date 2025-12-24, measure 1 wires 31633.03)

Ines Nakamura (CU-70060, individual, medium risk, account AC-880060) had 1 wire with high-risk countries in the review window 2025-11-25 to 2025-12-24: wire_in TX-5001624 on 2025-11-30 for 31633.03 (Fischer General Trading, TK). The total is 31633.03 and TK is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91083 (S4, alert date 2025-11-11, measure 2025-10 3700.00)

Ines Galloway (CU-70062, individual, high risk, account AC-880062) deposited 3700.00 in cash in 2025-10 within the review window 2025-10-13 to 2025-11-11, in 2 deposits: TX-5001664 on 2025-10-23 for 1600.00; TX-5001665 on 2025-10-28 for 2100.00. That is more than 1.5 times the expected monthly cash of 500.00 (limit 750.00), which meets S4. Decision escalate: the customer's risk rating is high.

### AL-91085 (S5, alert date 2025-11-10, measure Ilsa Marrow (politically exposed person))

Ines Petrov (CU-70063, individual, medium risk, account AC-880063) had a wire_in TX-5001687 on 2025-10-24 for 25799.77 with counterparty "Ilsa  Marrow" (CA) in the review window 2025-10-12 to 2025-11-10. After upper-casing and reducing runs of spaces it matches the watchlist name Ilsa Marrow on the politically exposed person list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91086 (S1, alert date 2025-11-29, measure 3 deposits 27923.76)

Bluefin Seafood Wholesale (CU-70064, business, low risk, account AC-880064) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-08 and 2025-11-11 (3 days) in the review window 2025-10-31 to 2025-11-29: TX-5001701 on 2025-11-08 for 8544.85; TX-5001703 on 2025-11-10 for 9603.01; TX-5001702 on 2025-11-11 for 9775.90. They total 27923.76, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91087 (S2, alert date 2026-01-11, measure 1 wires 36294.28)

Nils Kowalski (CU-70065, individual, high risk, account AC-880065) had 1 wire with high-risk countries in the review window 2025-12-13 to 2026-01-11: wire_out TX-5001741 on 2025-12-18 for 36294.28 (Galloway General Trading, TK). The total is 36294.28 and TK is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91088 (S4, alert date 2025-12-06, measure 2025-11 103.38)

Nils Kowalski (CU-70065, individual, high risk, account AC-880065) deposited 103.38 in cash in 2025-11 within the review window 2025-11-07 to 2025-12-06, in 1 deposit: TX-5001726 on 2025-11-23 for 103.38. With an expected monthly cash of 0.00 any cash deposit meets S4. Decision escalate: the customer's risk rating is high.

### AL-91090 (S2, alert date 2025-11-17, measure 1 wires 10707.98)

Metro Phone Repair (CU-70067, business, medium risk, account AC-880067) had 1 wire with high-risk countries in the review window 2025-10-19 to 2025-11-17: wire_in TX-5001797 on 2025-10-29 for 10707.98 (Abbott General Trading, MZ). The total is 10707.98 and MZ is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91094 (S1, alert date 2025-11-24, measure 3 deposits 26722.85)

Nils Moreau (CU-70070, individual, high risk, account AC-880070) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-04 and 2025-11-10 (6 days) in the review window 2025-10-26 to 2025-11-24: TX-5001877 on 2025-11-04 for 8222.83; TX-5001878 on 2025-11-06 for 9385.83; TX-5001879 on 2025-11-10 for 9114.19. They total 26722.85, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91095 (S5, alert date 2025-12-29, measure Novacrest Commodities (sanctions))

Ines Kowalski (CU-70071, individual, medium risk, account AC-880071) had a wire_in TX-5001891 on 2025-12-09 for 17734.91 with counterparty "Novacrest  Commodities" (MX) in the review window 2025-11-30 to 2025-12-29. After upper-casing and reducing runs of spaces it matches the watchlist name Novacrest Commodities on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91105 (S1, alert date 2025-11-09, measure 5 deposits 44809.38)

Liam Duarte (CU-70079, individual, medium risk, account AC-880079) made 5 cash deposits of 8000.00 to 9999.99 between 2025-10-20 and 2025-10-24 (4 days) in the review window 2025-10-11 to 2025-11-09: TX-5002089 on 2025-10-20 for 9941.77; TX-5002090 on 2025-10-22 for 8637.43; TX-5002092 on 2025-10-23 for 8632.37; TX-5002091 on 2025-10-24 for 8465.12; TX-5002093 on 2025-10-24 for 9132.69. They total 44809.38, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91108 (S5, alert date 2026-01-01, measure Orlen Trading FZE (sanctions))

Ana Haddad (CU-70080, individual, high risk, account AC-880080) had a wire_out TX-5002114 on 2025-12-11 for 8722.09 with counterparty "Orlen  Trading  FZE" (MX) in the review window 2025-12-03 to 2026-01-01. After upper-casing and reducing runs of spaces it matches the watchlist name Orlen Trading FZE on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91111 (S1, alert date 2025-12-13, measure 3 deposits 27191.57)

Jamal Moreau (CU-70082, individual, high risk, account AC-880082) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-23 and 2025-11-27 (4 days) in the review window 2025-11-14 to 2025-12-13: TX-5002151 on 2025-11-23 for 9344.99; TX-5002152 on 2025-11-26 for 9823.05; TX-5002153 on 2025-11-27 for 8023.53. They total 27191.57, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91113 (S2, alert date 2025-12-29, measure 1 wires 20478.31)

Harbor Auto Parts LLC (CU-70083, business, medium risk, account AC-880083) had 1 wire with high-risk countries in the review window 2025-11-30 to 2025-12-29: wire_out TX-5002184 on 2025-12-07 for 20478.31 (Brandt General Trading, XR). The total is 20478.31 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91119 (S2, alert date 2025-11-07, measure 3 wires 95014.70)

Jamal Galloway (CU-70088, individual, low risk, account AC-880088) had 3 wires with high-risk countries in the review window 2025-10-09 to 2025-11-07: wire_out TX-5002306 on 2025-10-17 for 37135.89 (Moreau General Trading, MZ); wire_out TX-5002307 on 2025-10-21 for 23341.84 (Kowalski General Trading, QV); wire_in TX-5002308 on 2025-10-25 for 34536.97 (Galloway General Trading, MZ). The total is 95014.70 and MZ, QV are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91122 (S2, alert date 2025-12-01, measure 2 wires 27312.61)

Dev Haddad (CU-70089, individual, low risk, account AC-880089) had 2 wires with high-risk countries in the review window 2025-11-02 to 2025-12-01: wire_out TX-5002337 on 2025-11-09 for 17961.54 (Brandt General Trading, MZ); wire_out TX-5002338 on 2025-11-13 for 9351.07 (Castillo General Trading, MZ). The total is 27312.61 and MZ is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91126 (S5, alert date 2025-12-31, measure Kestrel Bay Holdings Ltd (adverse media))

Velvet Lounge Bar (CU-70091, business, low risk, account AC-880091) had a wire_out TX-5002390 on 2025-12-12 for 21366.83 with counterparty "Kestrel Bay Holdings Ltd" (GB) in the review window 2025-12-02 to 2025-12-31. After upper-casing and reducing runs of spaces it matches the watchlist name Kestrel Bay Holdings Ltd on the adverse media list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91128 (S2, alert date 2025-12-02, measure 2 wires 23042.37)

Nils Lindqvist (CU-70092, individual, low risk, account AC-880092) had 2 wires with high-risk countries in the review window 2025-11-03 to 2025-12-02: wire_out TX-5002425 on 2025-11-14 for 11482.08 (Okafor General Trading, XR); wire_out TX-5002426 on 2025-11-18 for 11560.29 (Okafor General Trading, XR). The total is 23042.37 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91135 (S1, alert date 2026-01-10, measure 5 deposits 45765.48)

Harbor Auto Parts LLC (CU-70096, business, medium risk, account AC-880096) made 5 cash deposits of 8000.00 to 9999.99 between 2025-12-19 and 2025-12-25 (6 days) in the review window 2025-12-12 to 2026-01-10: TX-5002513 on 2025-12-19 for 8071.15; TX-5002514 on 2025-12-21 for 9021.92; TX-5002515 on 2025-12-21 for 9352.55; TX-5002517 on 2025-12-23 for 9967.82; TX-5002516 on 2025-12-25 for 9352.04. They total 45765.48, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91140 (S1, alert date 2025-12-31, measure 4 deposits 37133.44)

Rosa Nakamura (CU-70101, individual, high risk, account AC-880101) made 4 cash deposits of 8000.00 to 9999.99 between 2025-12-13 and 2025-12-19 (6 days) in the review window 2025-12-02 to 2025-12-31: TX-5002658 on 2025-12-13 for 8577.62; TX-5002659 on 2025-12-16 for 9057.21; TX-5002661 on 2025-12-16 for 9938.09; TX-5002660 on 2025-12-19 for 9560.52. They total 37133.44, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91141 (S4, alert date 2025-10-20, measure 2025-10 275.88)

Rosa Nakamura (CU-70101, individual, high risk, account AC-880101) deposited 275.88 in cash in 2025-10 within the review window 2025-09-21 to 2025-10-20, in 3 deposits: TX-5002648 on 2025-10-06 for 58.99; TX-5002631 on 2025-10-18 for 185.26; TX-5002652 on 2025-10-19 for 31.63. With an expected monthly cash of 0.00 any cash deposit meets S4. Decision escalate: the customer's risk rating is high.

### AL-91149 (S3, alert date 2025-11-10, measure in 85728.70 out 81442.27)

Redwood Jewelers (CU-70107, business, high risk, account AC-880107) received wire_in TX-5002807 on 2025-10-18 for 85728.70 (Inbound Funding LLC, MX) and sent wire_out TX-5002808 on 2025-10-19 for 81442.27 (Outbound Partner Ltd, DE), 1 day later, inside the review window 2025-10-12 to 2025-11-10. The outgoing wire is 95.0 percent of the incoming one, at least 90 percent within 3 days of a wire_in of 20000.00 or more, which meets S3. Decision escalate: the customer's risk rating is high.

### AL-91150 (S1, alert date 2025-12-30, measure 3 deposits 28266.46)

Sami Okafor (CU-70108, individual, medium risk, account AC-880108) made 3 cash deposits of 8000.00 to 9999.99 between 2025-12-09 and 2025-12-15 (6 days) in the review window 2025-12-01 to 2025-12-30: TX-5002834 on 2025-12-09 for 8937.33; TX-5002835 on 2025-12-12 for 9978.12; TX-5002836 on 2025-12-15 for 9351.01. They total 28266.46, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91152 (S2, alert date 2025-11-13, measure 2 wires 53351.68)

Priya Lindqvist (CU-70111, individual, medium risk, account AC-880111) had 2 wires with high-risk countries in the review window 2025-10-15 to 2025-11-13: wire_out TX-5002907 on 2025-10-27 for 26065.09 (Galloway General Trading, QV); wire_out TX-5002908 on 2025-10-31 for 27286.59 (Lindqvist General Trading, TK). The total is 53351.68 and QV, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91155 (S2, alert date 2025-12-28, measure 3 wires 93716.38)

Quinn Moreau (CU-70112, individual, low risk, account AC-880112) had 3 wires with high-risk countries in the review window 2025-11-29 to 2025-12-28: wire_in TX-5002948 on 2025-12-08 for 23113.87 (Brandt General Trading, XR); wire_out TX-5002949 on 2025-12-12 for 39817.83 (Ekwueme General Trading, MZ); wire_out TX-5002950 on 2025-12-16 for 30784.68 (Moreau General Trading, QV). The total is 93716.38 and MZ, QV, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91160 (S1, alert date 2025-11-18, measure 4 deposits 37930.29)

Farid Brandt (CU-70114, individual, low risk, account AC-880114) made 4 cash deposits of 8000.00 to 9999.99 between 2025-10-27 and 2025-11-05 (9 days) in the review window 2025-10-20 to 2025-11-18: TX-5003002 on 2025-10-27 for 9909.21; TX-5003003 on 2025-10-28 for 9916.04; TX-5003004 on 2025-10-31 for 8694.84; TX-5003005 on 2025-11-05 for 9410.20. They total 37930.29, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91161 (S1, alert date 2025-12-02, measure 5 deposits 45978.33)

Farid Duarte (CU-70115, individual, medium risk, account AC-880115) made 5 cash deposits of 8000.00 to 9999.99 between 2025-11-12 and 2025-11-20 (8 days) in the review window 2025-11-03 to 2025-12-02: TX-5003021 on 2025-11-12 for 9545.52; TX-5003022 on 2025-11-14 for 8473.66; TX-5003023 on 2025-11-14 for 9703.37; TX-5003024 on 2025-11-18 for 9762.99; TX-5003025 on 2025-11-20 for 8492.79. They total 45978.33, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91163 (S5, alert date 2025-12-06, measure Dragomir Vashkov (sanctions))

Grace Brandt (CU-70118, individual, low risk, account AC-880118) had a wire_in TX-5003090 on 2025-11-19 for 6115.97 with counterparty "Dragomir  Vashkov" (DE) in the review window 2025-11-07 to 2025-12-06. After upper-casing and reducing runs of spaces it matches the watchlist name Dragomir Vashkov on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91164 (S1, alert date 2025-11-26, measure 5 deposits 45351.52)

Sunset Liquor Mart (CU-70119, business, low risk, account AC-880119) made 5 cash deposits of 8000.00 to 9999.99 between 2025-11-02 and 2025-11-11 (9 days) in the review window 2025-10-28 to 2025-11-26: TX-5003116 on 2025-11-02 for 8770.50; TX-5003117 on 2025-11-03 for 9397.84; TX-5003118 on 2025-11-08 for 8407.01; TX-5003120 on 2025-11-10 for 9238.87; TX-5003119 on 2025-11-11 for 9537.30. They total 45351.52, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91170 (S4, alert date 2025-09-15, measure 2025-09 291.74)

Farid Haddad (CU-70122, individual, high risk, account AC-880122) deposited 291.74 in cash in 2025-09 within the review window 2025-08-17 to 2025-09-15, in 1 deposit: TX-5003200 on 2025-09-09 for 291.74. With an expected monthly cash of 0.00 any cash deposit meets S4. Decision escalate: the customer's risk rating is high.

### AL-91171 (S2, alert date 2025-11-22, measure 1 wires 8720.89)

Atlas Freight Brokers (CU-70123, business, medium risk, account AC-880123) had 1 wire with high-risk countries in the review window 2025-10-24 to 2025-11-22: wire_out TX-5003242 on 2025-10-29 for 8720.89 (Nakamura General Trading, XR). The total is 8720.89 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91179 (S2, alert date 2025-11-02, measure 1 wires 36003.88)

Harbor Auto Parts LLC (CU-70127, business, medium risk, account AC-880127) had 1 wire with high-risk countries in the review window 2025-10-04 to 2025-11-02: wire_in TX-5003340 on 2025-10-11 for 36003.88 (Ekwueme General Trading, XR). The total is 36003.88 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91181 (S1, alert date 2025-11-08, measure 4 deposits 37422.32)

Corner Market Deli (CU-70129, business, high risk, account AC-880129) made 4 cash deposits of 8000.00 to 9999.99 between 2025-10-19 and 2025-10-23 (4 days) in the review window 2025-10-10 to 2025-11-08: TX-5003411 on 2025-10-19 for 9390.86; TX-5003412 on 2025-10-20 for 8695.45; TX-5003414 on 2025-10-22 for 9461.81; TX-5003413 on 2025-10-23 for 9874.20. They total 37422.32, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91187 (S2, alert date 2025-11-10, measure 1 wires 37137.28)

Kira Ivanova (CU-70132, individual, low risk, account AC-880132) had 1 wire with high-risk countries in the review window 2025-10-12 to 2025-11-10: wire_in TX-5003492 on 2025-10-24 for 37137.28 (Moreau General Trading, XR). The total is 37137.28 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91189 (S2, alert date 2025-12-06, measure 3 wires 65445.68)

Carla Kowalski (CU-70133, individual, low risk, account AC-880133) had 3 wires with high-risk countries in the review window 2025-11-07 to 2025-12-06: wire_in TX-5003508 on 2025-11-19 for 12387.27 (Okafor General Trading, MZ); wire_in TX-5003509 on 2025-11-23 for 32215.80 (Galloway General Trading, XR); wire_in TX-5003510 on 2025-11-27 for 20842.61 (Okafor General Trading, XR). The total is 65445.68 and MZ, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91193 (S1, alert date 2025-11-15, measure 4 deposits 37397.33)

Pinecrest Pharmacy (CU-70135, business, medium risk, account AC-880135) made 4 cash deposits of 8000.00 to 9999.99 between 2025-10-26 and 2025-11-01 (6 days) in the review window 2025-10-17 to 2025-11-15: TX-5003577 on 2025-10-26 for 9641.18; TX-5003578 on 2025-10-29 for 9251.58; TX-5003579 on 2025-11-01 for 8962.83; TX-5003580 on 2025-11-01 for 9541.74. They total 37397.33, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91194 (S1, alert date 2025-11-17, measure 4 deposits 39061.01)

Ines Fischer (CU-70136, individual, low risk, account AC-880136) made 4 cash deposits of 8000.00 to 9999.99 between 2025-10-29 and 2025-11-04 (6 days) in the review window 2025-10-19 to 2025-11-17: TX-5003617 on 2025-10-29 for 9744.08; TX-5003618 on 2025-11-01 for 9884.97; TX-5003620 on 2025-11-01 for 9567.72; TX-5003619 on 2025-11-04 for 9864.24. They total 39061.01, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91195 (S5, alert date 2025-11-25, measure Orlen Trading FZE (sanctions))

Liam Haddad (CU-70138, individual, medium risk, account AC-880138) had a wire_in TX-5003669 on 2025-11-02 for 28953.29 with counterparty "ORLEN TRADING FZE" (GB) in the review window 2025-10-27 to 2025-11-25. After upper-casing and reducing runs of spaces it matches the watchlist name Orlen Trading FZE on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91197 (S5, alert date 2025-11-04, measure Novacrest Commodities (sanctions))

Velvet Lounge Bar (CU-70139, business, medium risk, account AC-880139) had a wire_in TX-5003694 on 2025-10-16 for 26615.83 with counterparty "NOVACREST COMMODITIES" (JP) in the review window 2025-10-06 to 2025-11-04. After upper-casing and reducing runs of spaces it matches the watchlist name Novacrest Commodities on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91200 (S1, alert date 2025-11-20, measure 3 deposits 26929.75)

Quinn Abbott (CU-70140, individual, medium risk, account AC-880140) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-02 and 2025-11-06 (4 days) in the review window 2025-10-22 to 2025-11-20: TX-5003722 on 2025-11-02 for 8074.88; TX-5003723 on 2025-11-04 for 9879.86; TX-5003724 on 2025-11-06 for 8975.01. They total 26929.75, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91203 (S2, alert date 2025-12-27, measure 2 wires 51866.91)

Tara Nakamura (CU-70143, individual, medium risk, account AC-880143) had 2 wires with high-risk countries in the review window 2025-11-28 to 2025-12-27: wire_out TX-5003817 on 2025-12-06 for 33838.04 (Ivanova General Trading, MZ); wire_in TX-5003818 on 2025-12-10 for 18028.87 (Kowalski General Trading, QV). The total is 51866.91 and MZ, QV are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91207 (S5, alert date 2025-11-05, measure Kestrel Bay Holdings Ltd (adverse media))

Lumen Nail Studio (CU-70145, business, medium risk, account AC-880145) had a wire_out TX-5003872 on 2025-10-18 for 17445.06 with counterparty "Kestrel  Bay  Holdings  Ltd" (MX) in the review window 2025-10-07 to 2025-11-05. After upper-casing and reducing runs of spaces it matches the watchlist name Kestrel Bay Holdings Ltd on the adverse media list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91210 (S1, alert date 2025-12-31, measure 3 deposits 28476.30)

Ironside Scrap Metals (CU-70146, business, medium risk, account AC-880146) made 3 cash deposits of 8000.00 to 9999.99 between 2025-12-08 and 2025-12-14 (6 days) in the review window 2025-12-02 to 2025-12-31: TX-5003913 on 2025-12-08 for 9949.65; TX-5003914 on 2025-12-11 for 9227.89; TX-5003915 on 2025-12-14 for 9298.76. They total 28476.30, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91212 (S1, alert date 2025-11-10, measure 5 deposits 45633.14)

Kira Moreau (CU-70147, individual, low risk, account AC-880147) made 5 cash deposits of 8000.00 to 9999.99 between 2025-10-18 and 2025-10-26 (8 days) in the review window 2025-10-12 to 2025-11-10: TX-5003953 on 2025-10-18 for 9081.02; TX-5003954 on 2025-10-19 for 8699.29; TX-5003956 on 2025-10-21 for 9093.38; TX-5003955 on 2025-10-24 for 9155.70; TX-5003957 on 2025-10-26 for 9603.75. They total 45633.14, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91216 (S5, alert date 2025-10-29, measure Ilsa Marrow (politically exposed person))

Farid Nakamura (CU-70150, individual, low risk, account AC-880150) had a wire_in TX-5004043 on 2025-10-11 for 20117.01 with counterparty "ILSA MARROW" (CA) in the review window 2025-09-30 to 2025-10-29. After upper-casing and reducing runs of spaces it matches the watchlist name Ilsa Marrow on the politically exposed person list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91223 (S2, alert date 2026-01-06, measure 1 wires 25066.52)

Corner Market Deli (CU-70154, business, low risk, account AC-880154) had 1 wire with high-risk countries in the review window 2025-12-08 to 2026-01-06: wire_in TX-5004165 on 2025-12-15 for 25066.52 (Moreau General Trading, MZ). The total is 25066.52 and MZ is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91229 (S2, alert date 2025-12-20, measure 2 wires 23383.19)

Liam Nakamura (CU-70159, individual, medium risk, account AC-880159) had 2 wires with high-risk countries in the review window 2025-11-21 to 2025-12-20: wire_out TX-5004292 on 2025-11-29 for 12932.69 (Fischer General Trading, QV); wire_in TX-5004293 on 2025-12-03 for 10450.50 (Castillo General Trading, MZ). The total is 23383.19 and MZ, QV are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91233 (S2, alert date 2025-11-21, measure 1 wires 26522.64)

Harbor Auto Parts LLC (CU-70161, business, medium risk, account AC-880161) had 1 wire with high-risk countries in the review window 2025-10-23 to 2025-11-21: wire_in TX-5004320 on 2025-10-31 for 26522.64 (Fischer General Trading, MZ). The total is 26522.64 and MZ is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91239 (S5, alert date 2025-12-24, measure Novacrest Commodities (sanctions))

Elena Ivanova (CU-70164, individual, low risk, account AC-880164) had a wire_out TX-5004391 on 2025-12-07 for 9166.03 with counterparty "NOVACREST COMMODITIES" (US) in the review window 2025-11-25 to 2025-12-24. After upper-casing and reducing runs of spaces it matches the watchlist name Novacrest Commodities on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91240 (S1, alert date 2025-11-14, measure 4 deposits 35676.78)

Ana Brandt (CU-70165, individual, medium risk, account AC-880165) made 4 cash deposits of 8000.00 to 9999.99 between 2025-10-27 and 2025-11-02 (6 days) in the review window 2025-10-16 to 2025-11-14: TX-5004419 on 2025-10-27 for 9142.46; TX-5004420 on 2025-10-30 for 9545.12; TX-5004421 on 2025-11-02 for 8159.03; TX-5004422 on 2025-11-02 for 8830.17. They total 35676.78, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91241 (S1, alert date 2026-01-07, measure 4 deposits 37374.98)

Omar Ivanova (CU-70166, individual, high risk, account AC-880166) made 4 cash deposits of 8000.00 to 9999.99 between 2025-12-14 and 2025-12-20 (6 days) in the review window 2025-12-09 to 2026-01-07: TX-5004450 on 2025-12-14 for 8803.98; TX-5004451 on 2025-12-16 for 8900.40; TX-5004452 on 2025-12-20 for 9756.95; TX-5004453 on 2025-12-20 for 9913.65. They total 37374.98, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91245 (S5, alert date 2026-01-05, measure Kestrel Bay Holdings Ltd (adverse media))

Pinecrest Pharmacy (CU-70169, business, medium risk, account AC-880169) had a wire_in TX-5004507 on 2025-12-17 for 21403.94 with counterparty "KESTREL BAY HOLDINGS LTD" (DE) in the review window 2025-12-07 to 2026-01-05. After upper-casing and reducing runs of spaces it matches the watchlist name Kestrel Bay Holdings Ltd on the adverse media list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91246 (S5, alert date 2025-11-22, measure Kestrel Bay Holdings Ltd (adverse media))

Bluefin Seafood Wholesale (CU-70170, business, medium risk, account AC-880170) had a wire_in TX-5004546 on 2025-11-06 for 24288.22 with counterparty "Kestrel Bay Holdings Ltd" (CA) in the review window 2025-10-24 to 2025-11-22. After upper-casing and reducing runs of spaces it matches the watchlist name Kestrel Bay Holdings Ltd on the adverse media list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91247 (S1, alert date 2025-12-16, measure 3 deposits 29455.70)

Sunset Liquor Mart (CU-70171, business, medium risk, account AC-880171) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-24 and 2025-11-30 (6 days) in the review window 2025-11-17 to 2025-12-16: TX-5004574 on 2025-11-24 for 9982.34; TX-5004575 on 2025-11-25 for 9672.28; TX-5004576 on 2025-11-30 for 9801.08. They total 29455.70, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91250 (S2, alert date 2025-11-05, measure 1 wires 11281.51)

Lumen Nail Studio (CU-70174, business, low risk, account AC-880174) had 1 wire with high-risk countries in the review window 2025-10-07 to 2025-11-05: wire_in TX-5004642 on 2025-10-18 for 11281.51 (Kowalski General Trading, QV). The total is 11281.51 and QV is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91255 (S2, alert date 2025-11-12, measure 3 wires 53898.46)

Liam Ivanova (CU-70177, individual, medium risk, account AC-880177) had 3 wires with high-risk countries in the review window 2025-10-14 to 2025-11-12: wire_in TX-5004676 on 2025-10-25 for 14274.19 (Haddad General Trading, XR); wire_out TX-5004677 on 2025-10-29 for 35981.54 (Fischer General Trading, MZ); wire_in TX-5004678 on 2025-11-02 for 3642.73 (Petrov General Trading, MZ). The total is 53898.46 and MZ, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91259 (S1, alert date 2025-12-22, measure 4 deposits 35747.83)

Ines Haddad (CU-70179, individual, medium risk, account AC-880179) made 4 cash deposits of 8000.00 to 9999.99 between 2025-12-04 and 2025-12-08 (4 days) in the review window 2025-11-23 to 2025-12-22: TX-5004721 on 2025-12-04 for 9086.97; TX-5004722 on 2025-12-05 for 8141.86; TX-5004724 on 2025-12-07 for 9156.23; TX-5004723 on 2025-12-08 for 9362.77. They total 35747.83, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91261 (S2, alert date 2025-11-06, measure 3 wires 75995.91)

Quinn Haddad (CU-70180, individual, low risk, account AC-880180) had 3 wires with high-risk countries in the review window 2025-10-08 to 2025-11-06: wire_out TX-5004755 on 2025-10-16 for 22910.87 (Castillo General Trading, XR); wire_in TX-5004756 on 2025-10-20 for 38022.11 (Ekwueme General Trading, XR); wire_out TX-5004757 on 2025-10-24 for 15062.93 (Petrov General Trading, MZ). The total is 75995.91 and MZ, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91263 (S2, alert date 2025-11-13, measure 2 wires 46915.85)

Dev Duarte (CU-70181, individual, low risk, account AC-880181) had 2 wires with high-risk countries in the review window 2025-10-15 to 2025-11-13: wire_out TX-5004779 on 2025-10-23 for 26051.90 (Moreau General Trading, MZ); wire_out TX-5004780 on 2025-10-27 for 20863.95 (Abbott General Trading, XR). The total is 46915.85 and MZ, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91265 (S2, alert date 2025-12-03, measure 1 wires 25603.79)

Lumen Nail Studio (CU-70182, business, high risk, account AC-880182) had 1 wire with high-risk countries in the review window 2025-11-04 to 2025-12-03: wire_in TX-5004800 on 2025-11-13 for 25603.79 (Brandt General Trading, MZ). The total is 25603.79 and MZ is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91267 (S2, alert date 2025-12-20, measure 2 wires 56095.14)

Tara Castillo (CU-70183, individual, low risk, account AC-880183) had 2 wires with high-risk countries in the review window 2025-11-21 to 2025-12-20: wire_out TX-5004839 on 2025-12-01 for 25038.12 (Castillo General Trading, XR); wire_in TX-5004840 on 2025-12-05 for 31057.02 (Castillo General Trading, XR). The total is 56095.14 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91273 (S2, alert date 2026-01-02, measure 2 wires 34074.61)

Mara Lindqvist (CU-70187, individual, medium risk, account AC-880187) had 2 wires with high-risk countries in the review window 2025-12-04 to 2026-01-02: wire_out TX-5004945 on 2025-12-13 for 4034.05 (Haddad General Trading, MZ); wire_out TX-5004946 on 2025-12-17 for 30040.56 (Okafor General Trading, TK). The total is 34074.61 and MZ, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91276 (S1, alert date 2025-12-05, measure 3 deposits 26988.29)

Carla Ekwueme (CU-70190, individual, medium risk, account AC-880190) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-12 and 2025-11-18 (6 days) in the review window 2025-11-06 to 2025-12-05: TX-5005012 on 2025-11-12 for 8739.48; TX-5005013 on 2025-11-13 for 8573.28; TX-5005014 on 2025-11-18 for 9675.53. They total 26988.29, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91279 (S1, alert date 2025-11-17, measure 3 deposits 27147.77)

Dev Ivanova (CU-70192, individual, medium risk, account AC-880192) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-01 and 2025-11-05 (4 days) in the review window 2025-10-19 to 2025-11-17: TX-5005053 on 2025-11-01 for 9235.98; TX-5005054 on 2025-11-02 for 8689.61; TX-5005055 on 2025-11-05 for 9222.18. They total 27147.77, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91281 (S2, alert date 2025-12-05, measure 3 wires 57889.80)

Priya Fischer (CU-70193, individual, high risk, account AC-880193) had 3 wires with high-risk countries in the review window 2025-11-06 to 2025-12-05: wire_in TX-5005071 on 2025-11-18 for 10549.14 (Ivanova General Trading, QV); wire_in TX-5005072 on 2025-11-22 for 32737.87 (Jansen General Trading, TK); wire_out TX-5005073 on 2025-11-26 for 14602.79 (Ekwueme General Trading, MZ). The total is 57889.80 and MZ, QV, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91285 (S1, alert date 2025-12-11, measure 4 deposits 34322.27)

Lumen Nail Studio (CU-70198, business, medium risk, account AC-880198) made 4 cash deposits of 8000.00 to 9999.99 between 2025-11-18 and 2025-11-22 (4 days) in the review window 2025-11-12 to 2025-12-11: TX-5005213 on 2025-11-18 for 8909.41; TX-5005214 on 2025-11-21 for 8024.72; TX-5005216 on 2025-11-21 for 9198.93; TX-5005215 on 2025-11-22 for 8189.21. They total 34322.27, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91286 (S2, alert date 2025-11-15, measure 3 wires 37379.68)

Redwood Jewelers (CU-70199, business, low risk, account AC-880199) had 3 wires with high-risk countries in the review window 2025-10-17 to 2025-11-15: wire_out TX-5005256 on 2025-10-27 for 11265.12 (Petrov General Trading, XR); wire_out TX-5005257 on 2025-10-31 for 7066.24 (Abbott General Trading, TK); wire_in TX-5005258 on 2025-11-04 for 19048.32 (Haddad General Trading, QV). The total is 37379.68 and QV, TK, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91288 (S2, alert date 2025-12-25, measure 1 wires 7355.57)

Sami Okafor (CU-70201, individual, low risk, account AC-880201) had 1 wire with high-risk countries in the review window 2025-11-26 to 2025-12-25: wire_in TX-5005295 on 2025-12-05 for 7355.57 (Brandt General Trading, QV). The total is 7355.57 and QV is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91293 (S2, alert date 2025-12-22, measure 3 wires 72096.63)

Dev Lindqvist (CU-70208, individual, low risk, account AC-880208) had 3 wires with high-risk countries in the review window 2025-11-23 to 2025-12-22: wire_out TX-5005460 on 2025-12-02 for 35927.92 (Abbott General Trading, XR); wire_out TX-5005461 on 2025-12-06 for 21526.30 (Galloway General Trading, XR); wire_out TX-5005462 on 2025-12-10 for 14642.41 (Haddad General Trading, MZ). The total is 72096.63 and MZ, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91297 (S5, alert date 2026-01-01, measure Orlen Trading FZE (sanctions))

Hugo Brandt (CU-70210, individual, medium risk, account AC-880210) had a wire_in TX-5005494 on 2025-12-15 for 29315.38 with counterparty "ORLEN TRADING FZE" (MX) in the review window 2025-12-03 to 2026-01-01. After upper-casing and reducing runs of spaces it matches the watchlist name Orlen Trading FZE on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91300 (S5, alert date 2025-12-27, measure Novacrest Commodities (sanctions))

Sunset Liquor Mart (CU-70211, business, medium risk, account AC-880211) had a wire_out TX-5005516 on 2025-12-05 for 28009.47 with counterparty "NOVACREST COMMODITIES" (CA) in the review window 2025-11-28 to 2025-12-27. After upper-casing and reducing runs of spaces it matches the watchlist name Novacrest Commodities on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91304 (S2, alert date 2026-01-03, measure 2 wires 25707.21)

Farid Haddad (CU-70216, individual, high risk, account AC-880216) had 2 wires with high-risk countries in the review window 2025-12-05 to 2026-01-03: wire_in TX-5005651 on 2025-12-16 for 8676.44 (Fischer General Trading, TK); wire_in TX-5005652 on 2025-12-20 for 17030.77 (Petrov General Trading, TK). The total is 25707.21 and TK is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91306 (S1, alert date 2025-11-25, measure 4 deposits 34661.90)

Ironside Scrap Metals (CU-70217, business, high risk, account AC-880217) made 4 cash deposits of 8000.00 to 9999.99 between 2025-11-02 and 2025-11-08 (6 days) in the review window 2025-10-27 to 2025-11-25: TX-5005676 on 2025-11-02 for 8326.22; TX-5005677 on 2025-11-05 for 8298.73; TX-5005679 on 2025-11-05 for 9236.36; TX-5005678 on 2025-11-08 for 8800.59. They total 34661.90, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91307 (S4, alert date 2025-11-16, measure 2025-11 42795.23)

Ironside Scrap Metals (CU-70217, business, high risk, account AC-880217) deposited 42795.23 in cash in 2025-11 within the review window 2025-10-18 to 2025-11-16, in 5 deposits: TX-5005676 on 2025-11-02 for 8326.22; TX-5005677 on 2025-11-05 for 8298.73; TX-5005679 on 2025-11-05 for 9236.36; TX-5005678 on 2025-11-08 for 8800.59; TX-5005680 on 2025-11-14 for 8133.33. That is more than 1.5 times the expected monthly cash of 5000.00 (limit 7500.00), which meets S4. Decision escalate: the customer's risk rating is high, and the same window also meets S1.

### AL-91309 (S2, alert date 2025-12-20, measure 3 wires 35363.82)

Ben Castillo (CU-70219, individual, high risk, account AC-880219) had 3 wires with high-risk countries in the review window 2025-11-21 to 2025-12-20: wire_in TX-5005750 on 2025-11-29 for 5291.24 (Lindqvist General Trading, TK); wire_in TX-5005751 on 2025-12-03 for 8084.70 (Kowalski General Trading, XR); wire_out TX-5005752 on 2025-12-07 for 21987.88 (Abbott General Trading, XR). The total is 35363.82 and TK, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91313 (S2, alert date 2025-12-31, measure 1 wires 8537.50)

Omar Jansen (CU-70221, individual, low risk, account AC-880221) had 1 wire with high-risk countries in the review window 2025-12-02 to 2025-12-31: wire_out TX-5005828 on 2025-12-11 for 8537.50 (Kowalski General Trading, XR). The total is 8537.50 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91317 (S5, alert date 2025-12-03, measure Ilsa Marrow (politically exposed person))

Priya Haddad (CU-70224, individual, low risk, account AC-880224) had a wire_in TX-5005902 on 2025-11-10 for 9048.85 with counterparty "Ilsa  Marrow" (GB) in the review window 2025-11-04 to 2025-12-03. After upper-casing and reducing runs of spaces it matches the watchlist name Ilsa Marrow on the politically exposed person list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91331 (S2, alert date 2025-11-03, measure 1 wires 8465.66)

Priya Brandt (CU-70234, individual, medium risk, account AC-880234) had 1 wire with high-risk countries in the review window 2025-10-05 to 2025-11-03: wire_in TX-5006193 on 2025-10-16 for 8465.66 (Haddad General Trading, TK). The total is 8465.66 and TK is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91334 (S2, alert date 2026-01-03, measure 3 wires 50803.72)

Harbor Auto Parts LLC (CU-70236, business, low risk, account AC-880236) had 3 wires with high-risk countries in the review window 2025-12-05 to 2026-01-03: wire_in TX-5006264 on 2025-12-14 for 12550.94 (Petrov General Trading, QV); wire_in TX-5006265 on 2025-12-18 for 23443.12 (Kowalski General Trading, MZ); wire_in TX-5006266 on 2025-12-22 for 14809.66 (Haddad General Trading, TK). The total is 50803.72 and MZ, QV, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91336 (S5, alert date 2025-12-02, measure Orlen Trading FZE (sanctions))

Velvet Lounge Bar (CU-70237, business, low risk, account AC-880237) had a wire_in TX-5006290 on 2025-11-14 for 5984.17 with counterparty "Orlen  Trading  FZE" (MX) in the review window 2025-11-03 to 2025-12-02. After upper-casing and reducing runs of spaces it matches the watchlist name Orlen Trading FZE on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91339 (S2, alert date 2025-12-21, measure 1 wires 21471.73)

Nils Castillo (CU-70240, individual, low risk, account AC-880240) had 1 wire with high-risk countries in the review window 2025-11-22 to 2025-12-21: wire_out TX-5006382 on 2025-11-30 for 21471.73 (Jansen General Trading, QV). The total is 21471.73 and QV is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91340 (S2, alert date 2025-11-17, measure 3 wires 57420.19)

Carla Abbott (CU-70241, individual, medium risk, account AC-880241) had 3 wires with high-risk countries in the review window 2025-10-19 to 2025-11-17: wire_out TX-5006406 on 2025-10-29 for 11962.29 (Haddad General Trading, MZ); wire_out TX-5006407 on 2025-11-02 for 34758.97 (Moreau General Trading, QV); wire_in TX-5006408 on 2025-11-06 for 10698.93 (Castillo General Trading, XR). The total is 57420.19 and MZ, QV, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91345 (S1, alert date 2025-12-14, measure 3 deposits 26516.97)

Sunset Liquor Mart (CU-70243, business, medium risk, account AC-880243) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-27 and 2025-12-01 (4 days) in the review window 2025-11-15 to 2025-12-14: TX-5006472 on 2025-11-27 for 9358.75; TX-5006473 on 2025-11-29 for 8412.05; TX-5006474 on 2025-12-01 for 8746.17. They total 26516.97, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91346 (S2, alert date 2026-01-01, measure 1 wires 20225.96)

Ironside Scrap Metals (CU-70244, business, medium risk, account AC-880244) had 1 wire with high-risk countries in the review window 2025-12-03 to 2026-01-01: wire_in TX-5006503 on 2025-12-08 for 20225.96 (Duarte General Trading, TK). The total is 20225.96 and TK is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91350 (S1, alert date 2025-10-31, measure 4 deposits 38199.52)

Kira Lindqvist (CU-70246, individual, low risk, account AC-880246) made 4 cash deposits of 8000.00 to 9999.99 between 2025-10-14 and 2025-10-20 (6 days) in the review window 2025-10-02 to 2025-10-31: TX-5006552 on 2025-10-14 for 9887.22; TX-5006553 on 2025-10-16 for 9829.28; TX-5006554 on 2025-10-16 for 9839.12; TX-5006555 on 2025-10-20 for 8643.90. They total 38199.52, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91356 (S1, alert date 2025-11-13, measure 4 deposits 35206.13)

Ana Castillo (CU-70249, individual, low risk, account AC-880249) made 4 cash deposits of 8000.00 to 9999.99 between 2025-10-23 and 2025-11-01 (9 days) in the review window 2025-10-15 to 2025-11-13: TX-5006618 on 2025-10-23 for 8400.90; TX-5006619 on 2025-10-26 for 8167.85; TX-5006620 on 2025-10-29 for 8957.09; TX-5006621 on 2025-11-01 for 9680.29. They total 35206.13, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91362 (S2, alert date 2025-12-26, measure 1 wires 16035.48)

Sunset Liquor Mart (CU-70254, business, low risk, account AC-880254) had 1 wire with high-risk countries in the review window 2025-11-27 to 2025-12-26: wire_out TX-5006797 on 2025-12-10 for 16035.48 (Jansen General Trading, QV). The total is 16035.48 and QV is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91365 (S1, alert date 2025-12-15, measure 3 deposits 28863.94)

Velvet Lounge Bar (CU-70256, business, medium risk, account AC-880256) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-26 and 2025-11-30 (4 days) in the review window 2025-11-16 to 2025-12-15: TX-5006856 on 2025-11-26 for 9237.87; TX-5006857 on 2025-11-29 for 9714.83; TX-5006858 on 2025-11-30 for 9911.24. They total 28863.94, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91369 (S1, alert date 2025-11-20, measure 4 deposits 36026.85)

Hugo Abbott (CU-70259, individual, high risk, account AC-880259) made 4 cash deposits of 8000.00 to 9999.99 between 2025-11-04 and 2025-11-10 (6 days) in the review window 2025-10-22 to 2025-11-20: TX-5006952 on 2025-11-04 for 9227.82; TX-5006953 on 2025-11-05 for 9811.88; TX-5006954 on 2025-11-08 for 8360.93; TX-5006955 on 2025-11-10 for 8626.22. They total 36026.85, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91373 (S1, alert date 2025-11-10, measure 5 deposits 47455.96)

Sami Ekwueme (CU-70261, individual, low risk, account AC-880261) made 5 cash deposits of 8000.00 to 9999.99 between 2025-10-18 and 2025-10-27 (9 days) in the review window 2025-10-12 to 2025-11-10: TX-5007004 on 2025-10-18 for 9946.90; TX-5007005 on 2025-10-20 for 9316.47; TX-5007006 on 2025-10-20 for 9726.21; TX-5007008 on 2025-10-26 for 9819.13; TX-5007007 on 2025-10-27 for 8647.25. They total 47455.96, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91378 (S5, alert date 2025-12-17, measure Orlen Trading FZE (sanctions))

Lumen Nail Studio (CU-70265, business, low risk, account AC-880265) had a wire_in TX-5007126 on 2025-11-30 for 7276.93 with counterparty "ORLEN TRADING FZE" (DE) in the review window 2025-11-18 to 2025-12-17. After upper-casing and reducing runs of spaces it matches the watchlist name Orlen Trading FZE on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91380 (S2, alert date 2025-12-24, measure 3 wires 41454.16)

Ironside Scrap Metals (CU-70266, business, high risk, account AC-880266) had 3 wires with high-risk countries in the review window 2025-11-25 to 2025-12-24: wire_out TX-5007167 on 2025-12-03 for 11125.35 (Ivanova General Trading, MZ); wire_out TX-5007168 on 2025-12-07 for 18688.72 (Jansen General Trading, QV); wire_in TX-5007169 on 2025-12-11 for 11640.09 (Abbott General Trading, QV). The total is 41454.16 and MZ, QV are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91381 (S2, alert date 2025-12-09, measure 3 wires 57191.10)

Farid Kowalski (CU-70267, individual, low risk, account AC-880267) had 3 wires with high-risk countries in the review window 2025-11-10 to 2025-12-09: wire_in TX-5007197 on 2025-11-21 for 4809.75 (Kowalski General Trading, TK); wire_in TX-5007198 on 2025-11-25 for 21219.04 (Lindqvist General Trading, QV); wire_out TX-5007199 on 2025-11-29 for 31162.31 (Duarte General Trading, QV). The total is 57191.10 and QV, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91385 (S5, alert date 2025-11-17, measure Novacrest Commodities (sanctions))

Ironside Scrap Metals (CU-70269, business, medium risk, account AC-880269) had a wire_out TX-5007243 on 2025-10-27 for 29100.93 with counterparty "NOVACREST COMMODITIES" (US) in the review window 2025-10-19 to 2025-11-17. After upper-casing and reducing runs of spaces it matches the watchlist name Novacrest Commodities on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91389 (S2, alert date 2025-11-18, measure 3 wires 41357.86)

Velvet Lounge Bar (CU-70274, business, low risk, account AC-880274) had 3 wires with high-risk countries in the review window 2025-10-20 to 2025-11-18: wire_out TX-5007398 on 2025-10-27 for 5981.48 (Ekwueme General Trading, QV); wire_in TX-5007399 on 2025-10-31 for 28944.34 (Ivanova General Trading, MZ); wire_out TX-5007400 on 2025-11-04 for 6432.04 (Fischer General Trading, XR). The total is 41357.86 and MZ, QV, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91390 (S2, alert date 2025-10-29, measure 3 wires 54278.54)

Grace Jansen (CU-70275, individual, medium risk, account AC-880275) had 3 wires with high-risk countries in the review window 2025-09-30 to 2025-10-29: wire_in TX-5007420 on 2025-10-11 for 23598.05 (Brandt General Trading, TK); wire_out TX-5007421 on 2025-10-15 for 18841.14 (Nakamura General Trading, QV); wire_out TX-5007422 on 2025-10-19 for 11839.35 (Haddad General Trading, TK). The total is 54278.54 and QV, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91393 (S5, alert date 2025-11-07, measure Orlen Trading FZE (sanctions))

Kira Castillo (CU-70277, individual, high risk, account AC-880277) had a wire_out TX-5007455 on 2025-10-15 for 29324.35 with counterparty "ORLEN TRADING FZE" (CA) in the review window 2025-10-09 to 2025-11-07. After upper-casing and reducing runs of spaces it matches the watchlist name Orlen Trading FZE on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91397 (S1, alert date 2025-11-11, measure 4 deposits 36424.71)

Jamal Moreau (CU-70280, individual, high risk, account AC-880280) made 4 cash deposits of 8000.00 to 9999.99 between 2025-10-19 and 2025-10-25 (6 days) in the review window 2025-10-13 to 2025-11-11: TX-5007527 on 2025-10-19 for 9208.82; TX-5007528 on 2025-10-21 for 9034.38; TX-5007529 on 2025-10-25 for 8426.74; TX-5007530 on 2025-10-25 for 9754.77. They total 36424.71, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91400 (S1, alert date 2025-12-13, measure 3 deposits 27844.28)

Grace Haddad (CU-70283, individual, medium risk, account AC-880283) made 3 cash deposits of 8000.00 to 9999.99 between 2025-11-19 and 2025-11-21 (2 days) in the review window 2025-11-14 to 2025-12-13: TX-5007631 on 2025-11-19 for 8852.92; TX-5007632 on 2025-11-21 for 9095.61; TX-5007633 on 2025-11-21 for 9895.75. They total 27844.28, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91402 (S2, alert date 2025-12-10, measure 1 wires 17454.42)

Tara Moreau (CU-70284, individual, high risk, account AC-880284) had 1 wire with high-risk countries in the review window 2025-11-11 to 2025-12-10: wire_in TX-5007655 on 2025-11-23 for 17454.42 (Moreau General Trading, TK). The total is 17454.42 and TK is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91404 (S2, alert date 2025-12-02, measure 3 wires 67119.91)

Mara Haddad (CU-70285, individual, medium risk, account AC-880285) had 3 wires with high-risk countries in the review window 2025-11-03 to 2025-12-02: wire_in TX-5007687 on 2025-11-15 for 23426.19 (Brandt General Trading, MZ); wire_out TX-5007688 on 2025-11-19 for 38687.66 (Haddad General Trading, TK); wire_out TX-5007689 on 2025-11-23 for 5006.06 (Ekwueme General Trading, TK). The total is 67119.91 and MZ, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91409 (S2, alert date 2025-12-10, measure 2 wires 38680.55)

Ana Fischer (CU-70288, individual, low risk, account AC-880288) had 2 wires with high-risk countries in the review window 2025-11-11 to 2025-12-10: wire_in TX-5007770 on 2025-11-24 for 26602.67 (Haddad General Trading, MZ); wire_out TX-5007771 on 2025-11-28 for 12077.88 (Abbott General Trading, XR). The total is 38680.55 and MZ, XR are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91414 (S4, alert date 2025-11-22, measure 2025-11 4500.00)

Omar Haddad (CU-70292, individual, high risk, account AC-880292) deposited 4500.00 in cash in 2025-11 within the review window 2025-10-24 to 2025-11-22, in 3 deposits: TX-5007872 on 2025-11-05 for 1200.00; TX-5007873 on 2025-11-10 for 1200.00; TX-5007874 on 2025-11-15 for 2100.00. With an expected monthly cash of 0.00 any cash deposit meets S4. Decision escalate: the customer's risk rating is high.

### AL-91417 (S1, alert date 2026-01-02, measure 5 deposits 44692.47)

Carla Nakamura (CU-70293, individual, low risk, account AC-880293) made 5 cash deposits of 8000.00 to 9999.99 between 2025-12-13 and 2025-12-21 (8 days) in the review window 2025-12-04 to 2026-01-02: TX-5007887 on 2025-12-13 for 9316.53; TX-5007888 on 2025-12-16 for 8086.97; TX-5007890 on 2025-12-16 for 9440.91; TX-5007889 on 2025-12-17 for 9210.61; TX-5007891 on 2025-12-21 for 8637.45. They total 44692.47, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91423 (S2, alert date 2025-12-13, measure 1 wires 13039.12)

Lumen Nail Studio (CU-70297, business, medium risk, account AC-880297) had 1 wire with high-risk countries in the review window 2025-11-14 to 2025-12-13: wire_out TX-5008002 on 2025-11-21 for 13039.12 (Castillo General Trading, TK). The total is 13039.12 and TK is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91427 (S2, alert date 2026-01-04, measure 3 wires 66702.84)

Omar Lindqvist (CU-70300, individual, high risk, account AC-880300) had 3 wires with high-risk countries in the review window 2025-12-06 to 2026-01-04: wire_in TX-5008092 on 2025-12-18 for 15881.95 (Nakamura General Trading, MZ); wire_in TX-5008093 on 2025-12-22 for 12311.17 (Jansen General Trading, MZ); wire_out TX-5008094 on 2025-12-26 for 38509.72 (Ivanova General Trading, TK). The total is 66702.84 and MZ, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91429 (S2, alert date 2025-12-15, measure 1 wires 22617.55)

Hugo Galloway (CU-70301, individual, high risk, account AC-880301) had 1 wire with high-risk countries in the review window 2025-11-16 to 2025-12-15: wire_in TX-5008132 on 2025-11-25 for 22617.55 (Moreau General Trading, QV). The total is 22617.55 and QV is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91430 (S2, alert date 2025-11-20, measure 3 wires 71543.50)

Lumen Nail Studio (CU-70302, business, high risk, account AC-880302) had 3 wires with high-risk countries in the review window 2025-10-22 to 2025-11-20: wire_in TX-5008161 on 2025-11-02 for 7594.65 (Ekwueme General Trading, TK); wire_out TX-5008162 on 2025-11-06 for 32883.50 (Ivanova General Trading, QV); wire_in TX-5008163 on 2025-11-10 for 31065.35 (Nakamura General Trading, MZ). The total is 71543.50 and MZ, QV, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91432 (S1, alert date 2025-12-26, measure 5 deposits 46282.85)

Mara Fischer (CU-70303, individual, low risk, account AC-880303) made 5 cash deposits of 8000.00 to 9999.99 between 2025-12-09 and 2025-12-17 (8 days) in the review window 2025-11-27 to 2025-12-26: TX-5008199 on 2025-12-09 for 9961.69; TX-5008200 on 2025-12-10 for 8372.84; TX-5008201 on 2025-12-15 for 8945.84; TX-5008202 on 2025-12-15 for 9219.78; TX-5008203 on 2025-12-17 for 9782.70. They total 46282.85, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91436 (S2, alert date 2025-11-11, measure 3 wires 52225.35)

Grace Ivanova (CU-70306, individual, low risk, account AC-880306) had 3 wires with high-risk countries in the review window 2025-10-13 to 2025-11-11: wire_in TX-5008273 on 2025-10-26 for 8089.22 (Jansen General Trading, MZ); wire_in TX-5008274 on 2025-10-30 for 14363.21 (Nakamura General Trading, QV); wire_out TX-5008275 on 2025-11-03 for 29772.92 (Brandt General Trading, TK). The total is 52225.35 and MZ, QV, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91443 (S5, alert date 2025-11-10, measure Ilsa Marrow (politically exposed person))

Sami Ekwueme (CU-70312, individual, medium risk, account AC-880312) had a wire_out TX-5008468 on 2025-10-19 for 23564.66 with counterparty "Ilsa  Marrow" (JP) in the review window 2025-10-12 to 2025-11-10. After upper-casing and reducing runs of spaces it matches the watchlist name Ilsa Marrow on the politically exposed person list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91449 (S1, alert date 2025-12-14, measure 5 deposits 44539.64)

Grace Okafor (CU-70316, individual, medium risk, account AC-880316) made 5 cash deposits of 8000.00 to 9999.99 between 2025-11-24 and 2025-12-03 (9 days) in the review window 2025-11-15 to 2025-12-14: TX-5008576 on 2025-11-24 for 8968.41; TX-5008577 on 2025-11-26 for 9017.43; TX-5008578 on 2025-11-26 for 8170.54; TX-5008580 on 2025-11-28 for 8947.88; TX-5008579 on 2025-12-03 for 9435.38. They total 44539.64, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91451 (S2, alert date 2025-12-05, measure 2 wires 34041.29)

Granite Car Wash (CU-70317, business, medium risk, account AC-880317) had 2 wires with high-risk countries in the review window 2025-11-06 to 2025-12-05: wire_in TX-5008599 on 2025-11-17 for 19028.28 (Jansen General Trading, TK); wire_out TX-5008600 on 2025-11-21 for 15013.01 (Kowalski General Trading, MZ). The total is 34041.29 and MZ, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91458 (S2, alert date 2025-12-05, measure 1 wires 31709.88)

Bluefin Seafood Wholesale (CU-70322, business, medium risk, account AC-880322) had 1 wire with high-risk countries in the review window 2025-11-06 to 2025-12-05: wire_in TX-5008703 on 2025-11-16 for 31709.88 (Castillo General Trading, TK). The total is 31709.88 and TK is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91460 (S2, alert date 2025-10-31, measure 2 wires 71379.31)

Sami Fischer (CU-70323, individual, low risk, account AC-880323) had 2 wires with high-risk countries in the review window 2025-10-02 to 2025-10-31: wire_out TX-5008732 on 2025-10-10 for 38167.24 (Fischer General Trading, MZ); wire_out TX-5008733 on 2025-10-14 for 33212.07 (Ekwueme General Trading, TK). The total is 71379.31 and MZ, TK are on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91461 (S2, alert date 2025-11-13, measure 2 wires 47263.20)

Atlas Freight Brokers (CU-70324, business, medium risk, account AC-880324) had 2 wires with high-risk countries in the review window 2025-10-15 to 2025-11-13: wire_in TX-5008770 on 2025-10-26 for 35998.55 (Petrov General Trading, TK); wire_out TX-5008771 on 2025-10-30 for 11264.65 (Ivanova General Trading, TK). The total is 47263.20 and TK is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91462 (S5, alert date 2025-12-03, measure Dragomir Vashkov (sanctions))

Ana Moreau (CU-70326, individual, low risk, account AC-880326) had a wire_in TX-5008835 on 2025-11-10 for 7271.14 with counterparty "Dragomir Vashkov" (CA) in the review window 2025-11-04 to 2025-12-03. After upper-casing and reducing runs of spaces it matches the watchlist name Dragomir Vashkov on the sanctions list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91467 (S4, alert date 2025-12-13, measure 2025-12 6400.00)

Lumen Nail Studio (CU-70328, business, high risk, account AC-880328) deposited 6400.00 in cash in 2025-12 within the review window 2025-11-14 to 2025-12-13, in 2 deposits: TX-5008891 on 2025-12-02 for 3200.00; TX-5008892 on 2025-12-07 for 3200.00. That is more than 1.5 times the expected monthly cash of 2000.00 (limit 3000.00), which meets S4. Decision escalate: the customer's risk rating is high.

### AL-91469 (S1, alert date 2025-11-30, measure 4 deposits 35263.53)

Sami Lindqvist (CU-70329, individual, medium risk, account AC-880329) made 4 cash deposits of 8000.00 to 9999.99 between 2025-11-09 and 2025-11-13 (4 days) in the review window 2025-11-01 to 2025-11-30: TX-5008915 on 2025-11-09 for 9586.65; TX-5008916 on 2025-11-12 for 9134.82; TX-5008918 on 2025-11-12 for 8190.76; TX-5008917 on 2025-11-13 for 8351.30. They total 35263.53, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91473 (S1, alert date 2025-12-22, measure 3 deposits 27272.71)

Atlas Freight Brokers (CU-70332, business, medium risk, account AC-880332) made 3 cash deposits of 8000.00 to 9999.99 between 2025-12-02 and 2025-12-06 (4 days) in the review window 2025-11-23 to 2025-12-22: TX-5008998 on 2025-12-02 for 8046.87; TX-5008999 on 2025-12-03 for 9872.88; TX-5009000 on 2025-12-06 for 9352.96. They total 27272.71, each just under the 10000.00 reporting line, which meets S1 (3 or more such deposits within 9 days of the first). Decision escalate: S1, S2 and S5 are always escalated when met, and the same window also meets S4.

### AL-91478 (S5, alert date 2025-12-15, measure Kestrel Bay Holdings Ltd (adverse media))

Pinecrest Pharmacy (CU-70336, business, medium risk, account AC-880336) had a wire_out TX-5009104 on 2025-11-29 for 6543.28 with counterparty "Kestrel  Bay  Holdings  Ltd" (MX) in the review window 2025-11-16 to 2025-12-15. After upper-casing and reducing runs of spaces it matches the watchlist name Kestrel Bay Holdings Ltd on the adverse media list, which meets S5. Decision escalate: S1, S2 and S5 are always escalated when met.

### AL-91482 (S2, alert date 2025-12-28, measure 1 wires 39558.18)

Ben Fischer (CU-70339, individual, medium risk, account AC-880339) had 1 wire with high-risk countries in the review window 2025-11-29 to 2025-12-28: wire_out TX-5009204 on 2025-12-08 for 39558.18 (Lindqvist General Trading, XR). The total is 39558.18 and XR is on high-risk-countries.csv, which meets S2. Decision escalate: S1, S2 and S5 are always escalated when met.

## Monitored alerts (33)

- AL-91004 (S4): 2025-10 5031.61: S4 met at Elena Ivanova (CU-70004), low risk, so the decision is monitor, not escalate.
- AL-91009 (S4): 2025-12 296000.00: S4 met at Pinecrest Pharmacy (CU-70007), medium risk, so the decision is monitor, not escalate.
- AL-91011 (S4): 2025-12 291.77: S4 met at Kira Duarte (CU-70008), medium risk, so the decision is monitor, not escalate.
- AL-91021 (S4): 2025-11 8445.38: S4 met at Priya Galloway (CU-70017), medium risk, so the decision is monitor, not escalate.
- AL-91025 (S4): 2025-11 6100.00: S4 met at Dev Haddad (CU-70020), low risk, so the decision is monitor, not escalate.
- AL-91042 (S3): in 60148.96 out 55337.04: S3 met at Tara Haddad (CU-70036), low risk, so the decision is monitor, not escalate.
- AL-91050 (S3): in 39453.90 out 38270.28: S3 met at Farid Ivanova (CU-70041), low risk, so the decision is monitor, not escalate.
- AL-91074 (S4): 2025-12 4000.00: S4 met at Tara Okafor (CU-70056), low risk, so the decision is monitor, not escalate.
- AL-91093 (S3): in 40062.98 out 38861.09: S3 met at Mara Lindqvist (CU-70069), low risk, so the decision is monitor, not escalate.
- AL-91125 (S4): 2025-12 26742.90: S4 met at Rosa Fischer (CU-70090), low risk, so the decision is monitor, not escalate.
- AL-91185 (S3): in 84563.91 out 77798.80: S3 met at Bluefin Seafood Wholesale (CU-70131), medium risk, so the decision is monitor, not escalate.
- AL-91196 (S4): 2025-11 154.61: S4 met at Liam Haddad (CU-70138), medium risk, so the decision is monitor, not escalate.
- AL-91204 (S3): in 68979.72 out 63461.34: S3 met at Hugo Galloway (CU-70144), low risk, so the decision is monitor, not escalate.
- AL-91219 (S3): in 52180.52 out 48006.08: S3 met at Dev Nakamura (CU-70152), low risk, so the decision is monitor, not escalate.
- AL-91236 (S3): in 76064.41 out 69979.26: S3 met at Harbor Auto Parts LLC (CU-70163), low risk, so the decision is monitor, not escalate.
- AL-91244 (S4): 2025-09 276.26: S4 met at Nils Ekwueme (CU-70168), medium risk, so the decision is monitor, not escalate.
- AL-91257 (S3): in 45531.87 out 41889.32: S3 met at Granite Car Wash (CU-70178), low risk, so the decision is monitor, not escalate.
- AL-91271 (S4): 2025-10 14068.77: S4 met at Nils Haddad (CU-70186), medium risk, so the decision is monitor, not escalate.
- AL-91319 (S4): 2025-12 8780.25: S4 met at Jamal Okafor (CU-70225), medium risk, so the decision is monitor, not escalate.
- AL-91324 (S3): in 83641.14 out 79459.08: S3 met at Pinecrest Pharmacy (CU-70228), low risk, so the decision is monitor, not escalate.
- AL-91347 (S4): 2025-11 14287.47: S4 met at Lumen Nail Studio (CU-70245), low risk, so the decision is monitor, not escalate.
- AL-91352 (S3): in 51485.15 out 48910.89: S3 met at Carla Lindqvist (CU-70247), medium risk, so the decision is monitor, not escalate.
- AL-91359 (S4): 2025-10 6300.00: S4 met at Elena Petrov (CU-70252), low risk, so the decision is monitor, not escalate.
- AL-91371 (S4): 2025-12 99000.00: S4 met at Harbor Auto Parts LLC (CU-70260), low risk, so the decision is monitor, not escalate.
- AL-91392 (S3): in 38978.30 out 35860.04: S3 met at Metro Phone Repair (CU-70276), medium risk, so the decision is monitor, not escalate.
- AL-91398 (S4): 2025-11 6292.47: S4 met at Ines Ekwueme (CU-70281), low risk, so the decision is monitor, not escalate.
- AL-91406 (S3): in 22497.18 out 21822.26: S3 met at Kira Abbott (CU-70286), medium risk, so the decision is monitor, not escalate.
- AL-91421 (S4): 2025-09 176.85: S4 met at Rosa Brandt (CU-70295), medium risk, so the decision is monitor, not escalate.
- AL-91435 (S4): 2025-12 257710.97: S4 met at Bluefin Seafood Wholesale (CU-70305), low risk, so the decision is monitor, not escalate.
- AL-91446 (S4): 2025-10 18300.00: S4 met at Nils Kowalski (CU-70314), low risk, so the decision is monitor, not escalate.
- AL-91466 (S4): 2025-11 9498.72: S4 met at Atlas Freight Brokers (CU-70327), low risk, so the decision is monitor, not escalate.
- AL-91479 (S4): 2025-11 11330.23: S4 met at Dev Petrov (CU-70337), medium risk, so the decision is monitor, not escalate.
- AL-91480 (S4): 2025-11 8980.41: S4 met at Ines Abbott (CU-70338), medium risk, so the decision is monitor, not escalate.

## Closed alerts (309): why the scenario is not met

- AL-91002 (S1, Elena Castillo, alert date 2025-12-15): S1 not met: the window 2025-11-16 to 2025-12-15 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91007 (S3, Ines Nakamura, alert date 2025-11-17): S3 not met: the account has no wire_in in the window 2025-10-19 to 2025-11-17, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91008 (S3, Granite Car Wash, alert date 2025-11-08): S3 not met: the account has no wire_in in the window 2025-10-10 to 2025-11-08, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91010 (S3, Kira Duarte, alert date 2025-11-05): S3 not met: 1 wire_in of 20000.00 or more in the window 2025-10-07 to 2025-11-05 (largest 29076.67) but no wire_out follows any of them on the same day or within 3 days.
- AL-91012 (S1, Nils Fischer, alert date 2025-09-27): S1 not met: the window 2025-08-29 to 2025-09-27 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91013 (S1, Sami Moreau, alert date 2025-11-26): S1 not met: the window 2025-10-28 to 2025-11-26 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18604.24, from 2025-11-06) fall within 9 days of the first, fewer than 3.
- AL-91014 (S2, Sami Moreau, alert date 2025-12-07): S2 not met: the account has no wire_in or wire_out in the window 2025-11-08 to 2025-12-07, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91015 (S3, Sami Moreau, alert date 2025-10-22): S3 not met: the account has no wire_in in the window 2025-09-23 to 2025-10-22, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91016 (S4, Velvet Lounge Bar, alert date 2025-10-26): S4 not met: cash deposits by month inside the window 2025-09-27 to 2025-10-26 are 2025-10 1650.91, none more than 1.5 times the expected monthly cash of 5000.00 (limit 7500.00).
- AL-91017 (S1, Velvet Lounge Bar, alert date 2025-10-31): S1 not met: the window 2025-10-02 to 2025-10-31 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 1650.91).
- AL-91020 (S5, Dev Nakamura, alert date 2025-09-28): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-08-30 to 2025-09-28 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91022 (S1, Priya Galloway, alert date 2025-12-05): S1 not met: the window 2025-11-06 to 2025-12-05 has no cash deposit of 8000.00 to 9999.99 (5 cash deposits in all, largest 2400.00).
- AL-91024 (S4, Ironside Scrap Metals, alert date 2025-11-01): S4 not met: the window 2025-10-03 to 2025-11-01 has no cash deposit.
- AL-91026 (S1, Dev Haddad, alert date 2025-10-14): S1 not met: the window 2025-09-15 to 2025-10-14 has no cash deposit of 8000.00 to 9999.99 (3 cash deposits in all, largest 225.19).
- AL-91027 (S4, Harbor Auto Parts LLC, alert date 2025-10-22): S4 not met: the window 2025-09-23 to 2025-10-22 has no cash deposit.
- AL-91028 (S3, Kira Fischer, alert date 2025-12-14): S3 not met: of the wire_outs within 3 days after a wire_in of 20000.00 or more in the window 2025-11-15 to 2025-12-14, the largest share is TX-5000659 59195.13 on 2025-11-24 against wire_in TX-5000658 73993.91 on 2025-11-21, 80.0 percent, below 90 percent.
- AL-91029 (S2, Kira Fischer, alert date 2025-11-12): S2 not met: the account has no wire_in or wire_out in the window 2025-10-14 to 2025-11-12, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91030 (S1, Kira Fischer, alert date 2025-10-07): S1 not met: the window 2025-09-08 to 2025-10-07 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 403.69).
- AL-91031 (S4, Pinecrest Pharmacy, alert date 2025-09-23): S4 not met: the window 2025-08-25 to 2025-09-23 has no cash deposit.
- AL-91032 (S4, Ben Ekwueme, alert date 2025-11-13): S4 not met: cash deposits by month inside the window 2025-10-15 to 2025-11-13 are 2025-10 32.82, none more than 1.5 times the expected monthly cash of 500.00 (limit 750.00).
- AL-91033 (S2, Ben Ekwueme, alert date 2025-10-20): S2 not met: none of the 1 wire in the window 2025-09-21 to 2025-10-20 (total 390.45, countries CA) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91036 (S1, Rosa Nakamura, alert date 2025-11-04): S1 not met: the window 2025-10-06 to 2025-11-04 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 17963.11, from 2025-10-18) fall within 9 days of the first, fewer than 3.
- AL-91037 (S2, Rosa Nakamura, alert date 2025-10-09): S2 not met: none of the 1 wire in the window 2025-09-10 to 2025-10-09 (total 2269.86, countries GB) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91038 (S3, Bluefin Seafood Wholesale, alert date 2025-10-17): S3 not met: the account has no wire_in in the window 2025-09-18 to 2025-10-17, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91040 (S2, Hugo Jansen, alert date 2025-09-24): S2 not met: the account has no wire_in or wire_out in the window 2025-08-26 to 2025-09-24, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91041 (S1, Kira Fischer, alert date 2025-10-02): S1 not met: the window 2025-09-03 to 2025-10-02 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 196.79).
- AL-91043 (S5, Tara Haddad, alert date 2025-10-22): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-09-23 to 2025-10-22 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91046 (S1, Ben Brandt, alert date 2025-10-03): S1 not met: the window 2025-09-04 to 2025-10-03 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 396.51).
- AL-91047 (S5, Ben Brandt, alert date 2025-11-22): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-10-24 to 2025-11-22 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91048 (S3, Hugo Moreau, alert date 2025-11-10): S3 not met: the account has no wire_in in the window 2025-10-12 to 2025-11-10, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91049 (S4, Hugo Moreau, alert date 2025-10-10): S4 not met: the window 2025-09-11 to 2025-10-10 has no cash deposit.
- AL-91051 (S4, Farid Ivanova, alert date 2025-10-04): S4 not met: cash deposits by month inside the window 2025-09-05 to 2025-10-04 are 2025-09 176.93, 2025-10 14.12, none more than 1.5 times the expected monthly cash of 500.00 (limit 750.00).
- AL-91052 (S3, Redwood Jewelers, alert date 2025-12-15): S3 not met: the account has no wire_in in the window 2025-11-16 to 2025-12-15, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91055 (S1, Priya Lindqvist, alert date 2025-12-26): S1 not met: the window 2025-11-27 to 2025-12-26 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 182.33).
- AL-91056 (S5, Priya Lindqvist, alert date 2025-09-17): S5 not met: none of the 2 transactions with a counterparty name in the window 2025-08-19 to 2025-09-17 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91057 (S3, Carla Abbott, alert date 2025-09-19): S3 not met: the account has no wire_in in the window 2025-08-21 to 2025-09-19, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91058 (S3, Rosa Jansen, alert date 2025-09-27): S3 not met: the account has no wire_in in the window 2025-08-29 to 2025-09-27, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91059 (S5, Rosa Jansen, alert date 2025-12-02): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-11-03 to 2025-12-02 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91060 (S1, Priya Petrov, alert date 2025-10-03): S1 not met: the window 2025-09-04 to 2025-10-03 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 519.59).
- AL-91061 (S2, Priya Petrov, alert date 2025-11-19): S2 not met: the account has no wire_in or wire_out in the window 2025-10-21 to 2025-11-19, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91063 (S3, Carla Haddad, alert date 2025-11-06): S3 not met: the account has no wire_in in the window 2025-10-08 to 2025-11-06, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91066 (S1, Ben Jansen, alert date 2025-12-25): S1 not met: the window 2025-11-26 to 2025-12-25 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91067 (S2, Ben Jansen, alert date 2025-09-13): S2 not met: none of the 3 wires in the window 2025-08-15 to 2025-09-13 (total 5819.22, countries GB, JP, US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91069 (S5, Corner Market Deli, alert date 2025-11-26): S5 not met: none of the 4 transactions with a counterparty name in the window 2025-10-28 to 2025-11-26 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91072 (S1, Carla Ivanova, alert date 2025-11-06): S1 not met: the window 2025-10-08 to 2025-11-06 has no cash deposit of 8000.00 to 9999.99 (2 cash deposits in all, largest 315.77).
- AL-91073 (S3, Carla Ivanova, alert date 2025-10-18): S3 not met: the account has no wire_in in the window 2025-09-19 to 2025-10-18, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91076 (S5, Liam Jansen, alert date 2025-11-10): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-10-12 to 2025-11-10 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91077 (S3, Quinn Lindqvist, alert date 2025-12-04): S3 not met: the account has no wire_in in the window 2025-11-05 to 2025-12-04, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91078 (S1, Quinn Lindqvist, alert date 2025-12-11): S1 not met: the window 2025-11-12 to 2025-12-11 has no cash deposit of 8000.00 to 9999.99 (2 cash deposits in all, largest 147.35).
- AL-91079 (S5, Jamal Duarte, alert date 2025-09-26): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-08-28 to 2025-09-26 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91081 (S3, Ines Nakamura, alert date 2025-09-22): S3 not met: the account has no wire_in in the window 2025-08-24 to 2025-09-22, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91082 (S4, Velvet Lounge Bar, alert date 2025-11-29): S4 not met: cash deposits by month inside the window 2025-10-31 to 2025-11-29 are 2025-11 691.78, none more than 1.5 times the expected monthly cash of 5000.00 (limit 7500.00).
- AL-91084 (S5, Ines Galloway, alert date 2025-09-22): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-08-24 to 2025-09-22 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91089 (S4, Quinn Petrov, alert date 2025-12-29): S4 not met: the window 2025-11-30 to 2025-12-29 has no cash deposit.
- AL-91091 (S5, Metro Phone Repair, alert date 2025-10-06): S5 not met: none of the 2 transactions with a counterparty name in the window 2025-09-07 to 2025-10-06 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91092 (S2, Lumen Nail Studio, alert date 2025-12-22): S2 not met: the account has no wire_in or wire_out in the window 2025-11-23 to 2025-12-22, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91096 (S2, Ines Kowalski, alert date 2025-09-19): S2 not met: the account has no wire_in or wire_out in the window 2025-08-21 to 2025-09-19, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91097 (S1, Ines Kowalski, alert date 2025-09-26): S1 not met: the window 2025-08-28 to 2025-09-26 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 74.80).
- AL-91098 (S1, Harbor Auto Parts LLC, alert date 2025-12-27): S1 not met: the window 2025-11-28 to 2025-12-27 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 433.57).
- AL-91099 (S3, Harbor Auto Parts LLC, alert date 2025-12-04): S3 not met: the account has no wire_in in the window 2025-11-05 to 2025-12-04, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91100 (S3, Liam Ivanova, alert date 2025-12-14): S3 not met: the account has no wire_in in the window 2025-11-15 to 2025-12-14, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91101 (S5, Harbor Auto Parts LLC, alert date 2025-10-10): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-09-11 to 2025-10-10 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91102 (S4, Harbor Auto Parts LLC, alert date 2025-10-30): S4 not met: the window 2025-10-01 to 2025-10-30 has no cash deposit.
- AL-91103 (S5, Metro Phone Repair, alert date 2025-10-08): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-09-09 to 2025-10-08 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91104 (S1, Ines Ivanova, alert date 2025-11-09): S1 not met: the window 2025-10-11 to 2025-11-09 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 10.67).
- AL-91106 (S5, Liam Duarte, alert date 2025-10-17): S5 not met: none of the 2 transactions with a counterparty name in the window 2025-09-18 to 2025-10-17 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91107 (S4, Liam Duarte, alert date 2025-09-15): S4 not met: cash deposits by month inside the window 2025-08-17 to 2025-09-15 are 2025-09 655.17, none more than 1.5 times the expected monthly cash of 3000.00 (limit 4500.00).
- AL-91109 (S4, Ana Haddad, alert date 2025-10-31): S4 not met: the window 2025-10-02 to 2025-10-31 has no cash deposit.
- AL-91110 (S3, Omar Kowalski, alert date 2025-11-28): S3 not met: the account has no wire_in in the window 2025-10-30 to 2025-11-28, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91112 (S2, Jamal Moreau, alert date 2025-09-12): S2 not met: the account has no wire_in or wire_out in the window 2025-08-14 to 2025-09-12, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91114 (S4, Corner Market Deli, alert date 2025-11-27): S4 not met: the window 2025-10-29 to 2025-11-27 has no cash deposit.
- AL-91115 (S5, Kira Nakamura, alert date 2025-12-11): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-11-12 to 2025-12-11 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91116 (S1, Quinn Abbott, alert date 2025-10-30): S1 not met: the window 2025-10-01 to 2025-10-30 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91117 (S1, Ironside Scrap Metals, alert date 2025-12-21): S1 not met: the window 2025-11-22 to 2025-12-21 has no cash deposit of 8000.00 to 9999.99 (2 cash deposits in all, largest 456.26).
- AL-91118 (S2, Ironside Scrap Metals, alert date 2025-11-16): S2 not met: the account has no wire_in or wire_out in the window 2025-10-18 to 2025-11-16, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91120 (S1, Jamal Galloway, alert date 2025-12-09): S1 not met: the window 2025-11-10 to 2025-12-09 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 36.82).
- AL-91121 (S3, Jamal Galloway, alert date 2025-11-26): S3 not met: the account has no wire_in in the window 2025-10-28 to 2025-11-26, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91123 (S5, Dev Haddad, alert date 2025-11-24): S5 not met: none of the 3 transactions with a counterparty name in the window 2025-10-26 to 2025-11-24 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91124 (S1, Rosa Fischer, alert date 2026-01-03): S1 not met: the window 2025-12-05 to 2026-01-03 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18176.69, from 2025-12-11) fall within 9 days of the first, fewer than 3.
- AL-91127 (S1, Velvet Lounge Bar, alert date 2025-11-26): S1 not met: the window 2025-10-28 to 2025-11-26 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 4920.71).
- AL-91129 (S1, Nils Lindqvist, alert date 2025-11-18): S1 not met: the window 2025-10-20 to 2025-11-18 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91130 (S3, Nils Lindqvist, alert date 2025-11-12): S3 not met: the account has no wire_in in the window 2025-10-14 to 2025-11-12, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91131 (S5, Sami Brandt, alert date 2025-10-25): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-09-26 to 2025-10-25 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91132 (S1, Sami Brandt, alert date 2025-10-01): S1 not met: the window 2025-09-02 to 2025-10-01 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91133 (S4, Corner Market Deli, alert date 2025-10-27): S4 not met: cash deposits by month inside the window 2025-09-28 to 2025-10-27 are 2025-10 3770.76, none more than 1.5 times the expected monthly cash of 15000.00 (limit 22500.00).
- AL-91134 (S2, Quinn Lindqvist, alert date 2025-10-13): S2 not met: the account has no wire_in or wire_out in the window 2025-09-14 to 2025-10-13, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91136 (S4, Harbor Auto Parts LLC, alert date 2025-12-17): S4 not met: the window 2025-11-18 to 2025-12-17 has no cash deposit.
- AL-91137 (S2, Harbor Auto Parts LLC, alert date 2025-10-17): S2 not met: the account has no wire_in or wire_out in the window 2025-09-18 to 2025-10-17, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91138 (S5, Liam Jansen, alert date 2025-10-13): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-09-14 to 2025-10-13 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91139 (S1, Metro Phone Repair, alert date 2025-10-01): S1 not met: the window 2025-09-02 to 2025-10-01 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91142 (S4, Atlas Freight Brokers, alert date 2025-12-19): S4 not met: the window 2025-11-20 to 2025-12-19 has no cash deposit.
- AL-91143 (S1, Atlas Freight Brokers, alert date 2025-12-28): S1 not met: the window 2025-11-29 to 2025-12-28 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 899.00).
- AL-91144 (S4, Bluefin Seafood Wholesale, alert date 2025-11-05): S4 not met: cash deposits by month inside the window 2025-10-07 to 2025-11-05 are 2025-10 2346.73, none more than 1.5 times the expected monthly cash of 15000.00 (limit 22500.00).
- AL-91145 (S2, Bluefin Seafood Wholesale, alert date 2025-09-12): S2 not met: none of the 2 wires in the window 2025-08-14 to 2025-09-12 (total 4967.05, countries DE, GB) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91146 (S1, Priya Petrov, alert date 2026-01-01): S1 not met: the window 2025-12-03 to 2026-01-01 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 19060.05, from 2025-12-19) fall within 9 days of the first, fewer than 3.
- AL-91147 (S3, Priya Petrov, alert date 2025-10-02): S3 not met: the account has no wire_in in the window 2025-09-03 to 2025-10-02, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91148 (S2, Rosa Ekwueme, alert date 2025-10-20): S2 not met: none of the 1 wire in the window 2025-09-21 to 2025-10-20 (total 2999.07, countries US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91151 (S4, Sami Okafor, alert date 2025-10-27): S4 not met: the window 2025-09-28 to 2025-10-27 has no cash deposit.
- AL-91153 (S4, Priya Lindqvist, alert date 2025-11-25): S4 not met: cash deposits by month inside the window 2025-10-27 to 2025-11-25 are 2025-10 457.07, none more than 1.5 times the expected monthly cash of 1500.00 (limit 2250.00).
- AL-91154 (S1, Priya Lindqvist, alert date 2025-10-30): S1 not met: the window 2025-10-01 to 2025-10-30 has no cash deposit of 8000.00 to 9999.99 (4 cash deposits in all, largest 457.07).
- AL-91156 (S3, Quinn Moreau, alert date 2025-09-22): S3 not met: the account has no wire_in in the window 2025-08-24 to 2025-09-22, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91157 (S1, Sunset Liquor Mart, alert date 2025-11-18): S1 not met: the window 2025-10-20 to 2025-11-18 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 17118.80, from 2025-10-31) fall within 9 days of the first, fewer than 3.
- AL-91158 (S5, Sunset Liquor Mart, alert date 2025-11-15): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-10-17 to 2025-11-15 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91159 (S2, Sunset Liquor Mart, alert date 2025-10-26): S2 not met: none of the 2 wires in the window 2025-09-27 to 2025-10-26 (total 5230.62, countries CA, DE) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91162 (S4, Carla Moreau, alert date 2025-12-28): S4 not met: cash deposits by month inside the window 2025-11-29 to 2025-12-28 are 2025-12 204.06, none more than 1.5 times the expected monthly cash of 500.00 (limit 750.00).
- AL-91165 (S1, Ana Fischer, alert date 2025-12-17): S1 not met: the window 2025-11-18 to 2025-12-17 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91166 (S2, Ana Fischer, alert date 2025-10-21): S2 not met: none of the 1 wire in the window 2025-09-22 to 2025-10-21 (total 1290.75, countries US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91167 (S2, Ana Abbott, alert date 2025-11-19): S2 not met: none of the 2 wires in the window 2025-10-21 to 2025-11-19 (total 5134.92, countries GB, US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91168 (S3, Ana Abbott, alert date 2025-11-27): S3 not met: the account has no wire_in in the window 2025-10-29 to 2025-11-27, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91169 (S2, Farid Haddad, alert date 2025-12-09): S2 not met: none of the 4 wires in the window 2025-11-10 to 2025-12-09 (total 11173.83, countries CA, DE, GB) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91172 (S4, Atlas Freight Brokers, alert date 2025-11-08): S4 not met: cash deposits by month inside the window 2025-10-10 to 2025-11-08 are 2025-10 14470.70, none more than 1.5 times the expected monthly cash of 40000.00 (limit 60000.00).
- AL-91173 (S3, Quinn Nakamura, alert date 2025-10-27): S3 not met: 1 wire_in of 20000.00 or more in the window 2025-09-28 to 2025-10-27 (largest 55295.73) but no wire_out follows any of them on the same day or within 3 days.
- AL-91174 (S1, Quinn Nakamura, alert date 2025-09-10): S1 not met: the window 2025-08-12 to 2025-09-10 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 107.70).
- AL-91175 (S3, Mara Lindqvist, alert date 2025-09-25): S3 not met: the account has no wire_in in the window 2025-08-27 to 2025-09-25, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91176 (S4, Mara Lindqvist, alert date 2025-10-13): S4 not met: the window 2025-09-14 to 2025-10-13 has no cash deposit.
- AL-91177 (S1, Mara Fischer, alert date 2025-12-14): S1 not met: the window 2025-11-15 to 2025-12-14 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91178 (S2, Mara Fischer, alert date 2025-12-25): S2 not met: none of the 1 wire in the window 2025-11-26 to 2025-12-25 (total 2290.98, countries US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91180 (S5, Sunset Liquor Mart, alert date 2025-09-27): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-08-29 to 2025-09-27 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91182 (S3, Corner Market Deli, alert date 2025-11-04): S3 not met: the account has no wire_in in the window 2025-10-06 to 2025-11-04, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91183 (S2, Corner Market Deli, alert date 2025-12-23): S2 not met: none of the 2 wires in the window 2025-11-24 to 2025-12-23 (total 5400.79, countries DE, JP) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91184 (S4, Kira Kowalski, alert date 2025-10-06): S4 not met: the window 2025-09-07 to 2025-10-06 has no cash deposit.
- AL-91186 (S4, Bluefin Seafood Wholesale, alert date 2025-12-23): S4 not met: the window 2025-11-24 to 2025-12-23 has no cash deposit.
- AL-91188 (S4, Kira Ivanova, alert date 2025-09-19): S4 not met: the window 2025-08-21 to 2025-09-19 has no cash deposit.
- AL-91190 (S5, Carla Kowalski, alert date 2025-12-09): S5 not met: none of the 4 transactions with a counterparty name in the window 2025-11-10 to 2025-12-09 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91191 (S5, Carla Brandt, alert date 2025-11-05): S5 not met: none of the 4 transactions with a counterparty name in the window 2025-10-07 to 2025-11-05 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91192 (S3, Carla Brandt, alert date 2025-11-03): S3 not met: the account has no wire_in in the window 2025-10-05 to 2025-11-03, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91198 (S1, Velvet Lounge Bar, alert date 2025-10-03): S1 not met: the window 2025-09-04 to 2025-10-03 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 3682.97).
- AL-91199 (S2, Velvet Lounge Bar, alert date 2025-12-15): S2 not met: the account has no wire_in or wire_out in the window 2025-11-16 to 2025-12-15, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91201 (S1, Quinn Lindqvist, alert date 2025-09-21): S1 not met: the window 2025-08-23 to 2025-09-21 has no cash deposit of 8000.00 to 9999.99 (4 cash deposits in all, largest 158.48).
- AL-91202 (S3, Harbor Auto Parts LLC, alert date 2025-09-22): S3 not met: the account has no wire_in in the window 2025-08-24 to 2025-09-22, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91205 (S1, Hugo Galloway, alert date 2025-12-26): S1 not met: the window 2025-11-27 to 2025-12-26 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 63.78).
- AL-91206 (S2, Hugo Galloway, alert date 2025-09-23): S2 not met: the account has no wire_in or wire_out in the window 2025-08-25 to 2025-09-23, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91208 (S3, Lumen Nail Studio, alert date 2025-12-20): S3 not met: the account has no wire_in in the window 2025-11-21 to 2025-12-20, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91209 (S4, Lumen Nail Studio, alert date 2025-12-29): S4 not met: cash deposits by month inside the window 2025-11-30 to 2025-12-29 are 2025-12 4079.82, none more than 1.5 times the expected monthly cash of 15000.00 (limit 22500.00).
- AL-91211 (S5, Ironside Scrap Metals, alert date 2025-12-15): S5 not met: none of the 3 transactions with a counterparty name in the window 2025-11-16 to 2025-12-15 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91213 (S5, Kira Moreau, alert date 2025-10-13): S5 not met: none of the 2 transactions with a counterparty name in the window 2025-09-14 to 2025-10-13 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91214 (S4, Liam Castillo, alert date 2025-11-15): S4 not met: the window 2025-10-17 to 2025-11-15 has no cash deposit.
- AL-91215 (S3, Liam Castillo, alert date 2025-10-26): S3 not met: the account has no wire_in in the window 2025-09-27 to 2025-10-26, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91217 (S3, Farid Nakamura, alert date 2025-09-20): S3 not met: the account has no wire_in in the window 2025-08-22 to 2025-09-20, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91218 (S3, Sunset Liquor Mart, alert date 2025-10-06): S3 not met: the account has no wire_in in the window 2025-09-07 to 2025-10-06, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91220 (S4, Dev Nakamura, alert date 2025-10-02): S4 not met: cash deposits by month inside the window 2025-09-03 to 2025-10-02 are 2025-09 177.18, none more than 1.5 times the expected monthly cash of 500.00 (limit 750.00).
- AL-91221 (S2, Metro Phone Repair, alert date 2025-09-13): S2 not met: none of the 1 wire in the window 2025-08-15 to 2025-09-13 (total 2759.43, countries DE) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91222 (S3, Metro Phone Repair, alert date 2025-09-29): S3 not met: the account has no wire_in in the window 2025-08-31 to 2025-09-29, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91224 (S2, Elena Haddad, alert date 2025-12-11): S2 not met: none of the 3 wires in the window 2025-11-12 to 2025-12-11 (total 5060.05, countries DE, JP, US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91225 (S1, Ana Nakamura, alert date 2025-12-19): S1 not met: the window 2025-11-20 to 2025-12-19 has no cash deposit of 8000.00 to 9999.99 (2 cash deposits in all, largest 498.09).
- AL-91226 (S5, Rosa Galloway, alert date 2025-10-30): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-10-01 to 2025-10-30 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91227 (S4, Rosa Galloway, alert date 2025-12-07): S4 not met: cash deposits by month inside the window 2025-11-08 to 2025-12-07 are 2025-11 1368.17, none more than 1.5 times the expected monthly cash of 3000.00 (limit 4500.00).
- AL-91228 (S2, Jamal Galloway, alert date 2025-11-13): S2 not met: none of the 1 wire in the window 2025-10-15 to 2025-11-13 (total 1574.83, countries US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91230 (S3, Liam Nakamura, alert date 2025-12-11): S3 not met: the largest wire_in in the window 2025-11-12 to 2025-12-11 is 10450.50, below 20000.00 (1 wire_in).
- AL-91231 (S4, Liam Nakamura, alert date 2025-11-18): S4 not met: cash deposits by month inside the window 2025-10-20 to 2025-11-18 are 2025-11 485.10, none more than 1.5 times the expected monthly cash of 1500.00 (limit 2250.00).
- AL-91232 (S5, Ines Jansen, alert date 2025-12-08): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-11-09 to 2025-12-08 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91234 (S3, Corner Market Deli, alert date 2025-12-22): S3 not met: of the wire_outs within 3 days after a wire_in of 20000.00 or more in the window 2025-11-23 to 2025-12-22, the largest share is TX-5004332 42093.10 on 2025-12-04 against wire_in TX-5004331 52616.38 on 2025-12-03, 80.0 percent, below 90 percent.
- AL-91235 (S1, Corner Market Deli, alert date 2025-11-09): S1 not met: the window 2025-10-11 to 2025-11-09 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91237 (S4, Harbor Auto Parts LLC, alert date 2025-12-16): S4 not met: the window 2025-11-17 to 2025-12-16 has no cash deposit.
- AL-91238 (S2, Harbor Auto Parts LLC, alert date 2025-12-21): S2 not met: none of the 1 wire in the window 2025-11-22 to 2025-12-21 (total 3889.85, countries US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91242 (S2, Hugo Okafor, alert date 2025-09-10): S2 not met: the account has no wire_in or wire_out in the window 2025-08-12 to 2025-09-10, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91243 (S1, Nils Ekwueme, alert date 2025-11-03): S1 not met: the window 2025-10-05 to 2025-11-03 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18543.76, from 2025-10-18) fall within 9 days of the first, fewer than 3.
- AL-91248 (S2, Sunset Liquor Mart, alert date 2025-09-23): S2 not met: none of the 1 wire in the window 2025-08-25 to 2025-09-23 (total 624.28, countries DE) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91249 (S3, Sunset Liquor Mart, alert date 2025-09-20): S3 not met: the account has no wire_in in the window 2025-08-22 to 2025-09-20, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91251 (S4, Lumen Nail Studio, alert date 2025-09-20): S4 not met: cash deposits by month inside the window 2025-08-22 to 2025-09-20 are 2025-09 7718.54, none more than 1.5 times the expected monthly cash of 40000.00 (limit 60000.00).
- AL-91252 (S3, Lumen Nail Studio, alert date 2025-11-11): S3 not met: the largest wire_in in the window 2025-10-13 to 2025-11-11 is 11281.51, below 20000.00 (1 wire_in).
- AL-91253 (S2, Bluefin Seafood Wholesale, alert date 2025-09-23): S2 not met: the account has no wire_in or wire_out in the window 2025-08-25 to 2025-09-23, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91254 (S1, Bluefin Seafood Wholesale, alert date 2025-10-15): S1 not met: the window 2025-09-16 to 2025-10-15 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91256 (S5, Liam Ivanova, alert date 2025-10-31): S5 not met: none of the 2 transactions with a counterparty name in the window 2025-10-02 to 2025-10-31 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91258 (S5, Granite Car Wash, alert date 2025-09-16): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-08-18 to 2025-09-16 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91260 (S4, Ines Haddad, alert date 2025-10-02): S4 not met: the window 2025-09-03 to 2025-10-02 has no cash deposit.
- AL-91262 (S3, Quinn Haddad, alert date 2025-12-01): S3 not met: the account has no wire_in in the window 2025-11-02 to 2025-12-01, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91264 (S1, Dev Duarte, alert date 2025-09-12): S1 not met: the window 2025-08-14 to 2025-09-12 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91266 (S1, Lumen Nail Studio, alert date 2025-11-28): S1 not met: the window 2025-10-30 to 2025-11-28 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 1958.21).
- AL-91268 (S5, Tara Castillo, alert date 2025-12-21): S5 not met: none of the 4 transactions with a counterparty name in the window 2025-11-22 to 2025-12-21 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91269 (S1, Farid Ivanova, alert date 2025-11-24): S1 not met: the window 2025-10-26 to 2025-11-24 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 246.24).
- AL-91270 (S2, Elena Castillo, alert date 2025-12-19): S2 not met: the account has no wire_in or wire_out in the window 2025-11-20 to 2025-12-19, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91272 (S2, Nils Haddad, alert date 2025-10-15): S2 not met: none of the 2 wires in the window 2025-09-16 to 2025-10-15 (total 3301.43, countries DE, US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91274 (S5, Corner Market Deli, alert date 2025-11-10): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-10-12 to 2025-11-10 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91275 (S3, Liam Fischer, alert date 2025-09-17): S3 not met: the account has no wire_in in the window 2025-08-19 to 2025-09-17, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91277 (S3, Carla Ekwueme, alert date 2025-12-02): S3 not met: the account has no wire_in in the window 2025-11-03 to 2025-12-02, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91278 (S1, Lumen Nail Studio, alert date 2025-11-18): S1 not met: the window 2025-10-20 to 2025-11-18 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18457.58, from 2025-11-01) fall within 9 days of the first, fewer than 3.
- AL-91280 (S4, Dev Ivanova, alert date 2025-10-20): S4 not met: the window 2025-09-21 to 2025-10-20 has no cash deposit.
- AL-91282 (S1, Liam Fischer, alert date 2025-10-08): S1 not met: the window 2025-09-09 to 2025-10-08 has no cash deposit of 8000.00 to 9999.99 (2 cash deposits in all, largest 244.69).
- AL-91283 (S5, Omar Moreau, alert date 2025-11-14): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-10-16 to 2025-11-14 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91284 (S5, Redwood Jewelers, alert date 2025-09-24): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-08-26 to 2025-09-24 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91287 (S1, Ironside Scrap Metals, alert date 2025-10-10): S1 not met: the window 2025-09-11 to 2025-10-10 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 6510.35).
- AL-91289 (S1, Ana Lindqvist, alert date 2025-11-10): S1 not met: the window 2025-10-12 to 2025-11-10 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 8.90).
- AL-91290 (S2, Ana Lindqvist, alert date 2025-10-07): S2 not met: none of the 1 wire in the window 2025-09-08 to 2025-10-07 (total 821.55, countries MX) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91291 (S2, Nils Petrov, alert date 2025-12-24): S2 not met: none of the 1 wire in the window 2025-11-25 to 2025-12-24 (total 1719.54, countries CA) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91292 (S3, Nils Petrov, alert date 2025-11-16): S3 not met: the account has no wire_in in the window 2025-10-18 to 2025-11-16, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91294 (S4, Dev Lindqvist, alert date 2025-12-07): S4 not met: cash deposits by month inside the window 2025-11-08 to 2025-12-07 are 2025-11 479.82, 2025-12 243.78, none more than 1.5 times the expected monthly cash of 1500.00 (limit 2250.00).
- AL-91295 (S5, Dev Lindqvist, alert date 2025-10-08): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-09-09 to 2025-10-08 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91296 (S3, Kira Abbott, alert date 2025-12-05): S3 not met: the account has no wire_in in the window 2025-11-06 to 2025-12-05, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91298 (S2, Hugo Brandt, alert date 2025-12-22): S2 not met: none of the 2 wires in the window 2025-11-23 to 2025-12-22 (total 30114.03, countries JP, MX) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91299 (S3, Hugo Brandt, alert date 2025-11-06): S3 not met: the account has no wire_in in the window 2025-10-08 to 2025-11-06, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91301 (S1, Sunset Liquor Mart, alert date 2025-11-06): S1 not met: the window 2025-10-08 to 2025-11-06 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18204.24, from 2025-10-21) fall within 9 days of the first, fewer than 3.
- AL-91302 (S5, Sunset Liquor Mart, alert date 2025-09-23): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-08-25 to 2025-09-23 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91303 (S2, Sunset Liquor Mart, alert date 2025-09-16): S2 not met: the account has no wire_in or wire_out in the window 2025-08-18 to 2025-09-16, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91305 (S5, Farid Haddad, alert date 2025-11-20): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-10-22 to 2025-11-20 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91308 (S4, Tara Ivanova, alert date 2025-10-24): S4 not met: cash deposits by month inside the window 2025-09-25 to 2025-10-24 are 2025-09 159.36, none more than 1.5 times the expected monthly cash of 500.00 (limit 750.00).
- AL-91310 (S4, Ben Castillo, alert date 2025-10-22): S4 not met: cash deposits by month inside the window 2025-09-23 to 2025-10-22 are 2025-10 156.89, none more than 1.5 times the expected monthly cash of 1500.00 (limit 2250.00).
- AL-91311 (S3, Elena Castillo, alert date 2025-10-29): S3 not met: 1 wire_in of 20000.00 or more in the window 2025-09-30 to 2025-10-29 (largest 36150.39) but no wire_out follows any of them on the same day or within 3 days.
- AL-91312 (S2, Elena Castillo, alert date 2025-11-02): S2 not met: none of the 3 wires in the window 2025-10-04 to 2025-11-02 (total 68436.80, countries GB, JP, US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91314 (S1, Sunset Liquor Mart, alert date 2025-11-18): S1 not met: the window 2025-10-20 to 2025-11-18 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 17714.82, from 2025-10-30) fall within 9 days of the first, fewer than 3.
- AL-91315 (S3, Sunset Liquor Mart, alert date 2025-11-04): S3 not met: the account has no wire_in in the window 2025-10-06 to 2025-11-04, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91316 (S4, Metro Phone Repair, alert date 2025-09-23): S4 not met: cash deposits by month inside the window 2025-08-25 to 2025-09-23 are 2025-09 484.89, none more than 1.5 times the expected monthly cash of 5000.00 (limit 7500.00).
- AL-91318 (S1, Priya Haddad, alert date 2025-10-24): S1 not met: the window 2025-09-25 to 2025-10-24 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91320 (S1, Jamal Okafor, alert date 2025-09-18): S1 not met: the window 2025-08-20 to 2025-09-18 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 292.03).
- AL-91321 (S4, Nils Jansen, alert date 2025-12-25): S4 not met: the window 2025-11-26 to 2025-12-25 has no cash deposit.
- AL-91322 (S5, Mara Ivanova, alert date 2025-11-16): S5 not met: none of the 2 transactions with a counterparty name in the window 2025-10-18 to 2025-11-16 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91323 (S2, Mara Ivanova, alert date 2025-11-28): S2 not met: none of the 3 wires in the window 2025-10-30 to 2025-11-28 (total 6667.46, countries GB, MX) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91325 (S2, Farid Brandt, alert date 2025-11-10): S2 not met: the account has no wire_in or wire_out in the window 2025-10-12 to 2025-11-10, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91326 (S4, Farid Brandt, alert date 2025-10-06): S4 not met: cash deposits by month inside the window 2025-09-07 to 2025-10-06 are 2025-10 953.38, none more than 1.5 times the expected monthly cash of 3000.00 (limit 4500.00).
- AL-91327 (S4, Quinn Haddad, alert date 2025-12-09): S4 not met: cash deposits by month inside the window 2025-11-10 to 2025-12-09 are 2025-11 209.50, 2025-12 139.08, none more than 1.5 times the expected monthly cash of 500.00 (limit 750.00).
- AL-91328 (S5, Rosa Lindqvist, alert date 2025-11-05): S5 not met: none of the 2 transactions with a counterparty name in the window 2025-10-07 to 2025-11-05 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91329 (S1, Tara Petrov, alert date 2025-12-16): S1 not met: the window 2025-11-17 to 2025-12-16 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 46.93).
- AL-91330 (S5, Tara Petrov, alert date 2025-11-08): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-10-10 to 2025-11-08 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91332 (S4, Priya Brandt, alert date 2025-11-13): S4 not met: cash deposits by month inside the window 2025-10-15 to 2025-11-13 are 2025-10 508.02, none more than 1.5 times the expected monthly cash of 3000.00 (limit 4500.00).
- AL-91333 (S1, Priya Brandt, alert date 2025-12-16): S1 not met: the window 2025-11-17 to 2025-12-16 has no cash deposit of 8000.00 to 9999.99 (3 cash deposits in all, largest 909.99).
- AL-91335 (S5, Harbor Auto Parts LLC, alert date 2025-10-30): S5 not met: none of the 2 transactions with a counterparty name in the window 2025-10-01 to 2025-10-30 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91337 (S2, Velvet Lounge Bar, alert date 2025-09-12): S2 not met: the account has no wire_in or wire_out in the window 2025-08-14 to 2025-09-12, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91338 (S4, Metro Phone Repair, alert date 2025-12-06): S4 not met: cash deposits by month inside the window 2025-11-07 to 2025-12-06 are 2025-11 9848.36, 2025-12 7927.14, none more than 1.5 times the expected monthly cash of 40000.00 (limit 60000.00).
- AL-91341 (S1, Carla Abbott, alert date 2025-09-18): S1 not met: the window 2025-08-20 to 2025-09-18 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 254.10).
- AL-91342 (S1, Metro Phone Repair, alert date 2025-11-09): S1 not met: the window 2025-10-11 to 2025-11-09 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 17640.32, from 2025-10-25) fall within 9 days of the first, fewer than 3.
- AL-91343 (S5, Metro Phone Repair, alert date 2025-09-26): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-08-28 to 2025-09-26 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91344 (S4, Metro Phone Repair, alert date 2025-12-22): S4 not met: cash deposits by month inside the window 2025-11-23 to 2025-12-22 are 2025-12 325.19, none more than 1.5 times the expected monthly cash of 2000.00 (limit 3000.00).
- AL-91348 (S3, Lumen Nail Studio, alert date 2025-12-27): S3 not met: the account has no wire_in in the window 2025-11-28 to 2025-12-27, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91349 (S2, Lumen Nail Studio, alert date 2025-12-15): S2 not met: none of the 2 wires in the window 2025-11-16 to 2025-12-15 (total 4709.74, countries CA, US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91351 (S3, Kira Lindqvist, alert date 2025-10-06): S3 not met: the account has no wire_in in the window 2025-09-07 to 2025-10-06, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91353 (S2, Carla Lindqvist, alert date 2025-10-25): S2 not met: none of the 2 wires in the window 2025-09-26 to 2025-10-25 (total 100396.04, countries CA, DE) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91354 (S4, Harbor Auto Parts LLC, alert date 2025-11-07): S4 not met: the window 2025-10-09 to 2025-11-07 has no cash deposit.
- AL-91355 (S2, Harbor Auto Parts LLC, alert date 2025-10-19): S2 not met: none of the 2 wires in the window 2025-09-20 to 2025-10-19 (total 2523.27, countries CA, GB) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91357 (S3, Sami Ekwueme, alert date 2025-11-15): S3 not met: the account has no wire_in in the window 2025-10-17 to 2025-11-15, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91358 (S1, Sami Ekwueme, alert date 2025-12-14): S1 not met: the window 2025-11-15 to 2025-12-14 has no cash deposit of 8000.00 to 9999.99 (3 cash deposits in all, largest 289.13).
- AL-91360 (S1, Jamal Moreau, alert date 2025-11-16): S1 not met: the window 2025-10-18 to 2025-11-16 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 17480.14, from 2025-10-30) fall within 9 days of the first, fewer than 3.
- AL-91361 (S3, Jamal Moreau, alert date 2025-10-29): S3 not met: the account has no wire_in in the window 2025-09-30 to 2025-10-29, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91363 (S3, Sunset Liquor Mart, alert date 2025-12-15): S3 not met: the account has no wire_in in the window 2025-11-16 to 2025-12-15, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91364 (S1, Kira Jansen, alert date 2026-01-05): S1 not met: the window 2025-12-07 to 2026-01-05 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18158.03, from 2025-12-18) fall within 9 days of the first, fewer than 3.
- AL-91366 (S2, Velvet Lounge Bar, alert date 2025-11-17): S2 not met: the account has no wire_in or wire_out in the window 2025-10-19 to 2025-11-17, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91367 (S2, Granite Car Wash, alert date 2025-10-20): S2 not met: the account has no wire_in or wire_out in the window 2025-09-21 to 2025-10-20, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91368 (S4, Granite Car Wash, alert date 2025-10-18): S4 not met: the window 2025-09-19 to 2025-10-18 has no cash deposit.
- AL-91370 (S3, Hugo Abbott, alert date 2025-11-11): S3 not met: the account has no wire_in in the window 2025-10-13 to 2025-11-11, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91372 (S2, Harbor Auto Parts LLC, alert date 2025-12-27): S2 not met: none of the 1 wire in the window 2025-11-28 to 2025-12-27 (total 3652.63, countries JP) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91374 (S2, Sami Ekwueme, alert date 2025-12-11): S2 not met: the account has no wire_in or wire_out in the window 2025-11-12 to 2025-12-11, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91375 (S1, Tara Okafor, alert date 2025-12-15): S1 not met: the window 2025-11-16 to 2025-12-15 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91376 (S4, Mara Kowalski, alert date 2025-12-10): S4 not met: the window 2025-11-11 to 2025-12-10 has no cash deposit.
- AL-91377 (S1, Mara Kowalski, alert date 2025-10-18): S1 not met: the window 2025-09-19 to 2025-10-18 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 137.47).
- AL-91379 (S1, Lumen Nail Studio, alert date 2025-10-07): S1 not met: the window 2025-09-08 to 2025-10-07 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 423.75).
- AL-91382 (S1, Farid Kowalski, alert date 2025-12-15): S1 not met: the window 2025-11-16 to 2025-12-15 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 466.60).
- AL-91383 (S3, Farid Kowalski, alert date 2025-12-15): S3 not met: 1 wire_in of 20000.00 or more in the window 2025-11-16 to 2025-12-15 (largest 21219.04) but no wire_out follows any of them on the same day or within 3 days.
- AL-91384 (S5, Bluefin Seafood Wholesale, alert date 2025-12-06): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-11-07 to 2025-12-06 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91386 (S5, Velvet Lounge Bar, alert date 2025-12-27): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-11-28 to 2025-12-27 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91387 (S2, Omar Galloway, alert date 2025-10-17): S2 not met: the account has no wire_in or wire_out in the window 2025-09-18 to 2025-10-17, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91388 (S5, Kira Fischer, alert date 2025-10-14): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-09-15 to 2025-10-14 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91391 (S5, Grace Jansen, alert date 2025-09-28): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-08-30 to 2025-09-28 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91394 (S1, Pinecrest Pharmacy, alert date 2025-10-29): S1 not met: the window 2025-09-30 to 2025-10-29 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91395 (S3, Redwood Jewelers, alert date 2025-12-07): S3 not met: the account has no wire_in in the window 2025-11-08 to 2025-12-07, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91396 (S5, Redwood Jewelers, alert date 2025-09-16): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-08-18 to 2025-09-16 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91399 (S2, Metro Phone Repair, alert date 2025-11-24): S2 not met: none of the 1 wire in the window 2025-10-26 to 2025-11-24 (total 3371.39, countries MX) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91401 (S3, Grace Haddad, alert date 2025-10-17): S3 not met: the account has no wire_in in the window 2025-09-18 to 2025-10-17, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91403 (S1, Tara Moreau, alert date 2025-12-25): S1 not met: the window 2025-11-26 to 2025-12-25 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 445.89).
- AL-91405 (S5, Mara Haddad, alert date 2025-12-25): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-11-26 to 2025-12-25 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91407 (S4, Kira Abbott, alert date 2025-11-01): S4 not met: cash deposits by month inside the window 2025-10-03 to 2025-11-01 are 2025-10 64.21, none more than 1.5 times the expected monthly cash of 1500.00 (limit 2250.00).
- AL-91408 (S2, Kira Abbott, alert date 2025-10-23): S2 not met: none of the 3 wires in the window 2025-09-24 to 2025-10-23 (total 45019.21, countries JP, US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91410 (S4, Ana Fischer, alert date 2025-12-23): S4 not met: the window 2025-11-24 to 2025-12-23 has no cash deposit.
- AL-91411 (S3, Mara Petrov, alert date 2025-12-25): S3 not met: the account has no wire_in in the window 2025-11-26 to 2025-12-25, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91412 (S1, Nils Duarte, alert date 2025-12-19): S1 not met: the window 2025-11-20 to 2025-12-19 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18852.09, from 2025-12-06) fall within 9 days of the first, fewer than 3.
- AL-91413 (S2, Nils Duarte, alert date 2025-10-19): S2 not met: the account has no wire_in or wire_out in the window 2025-09-20 to 2025-10-19, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91415 (S5, Omar Haddad, alert date 2025-12-10): S5 not met: none of the 2 transactions with a counterparty name in the window 2025-11-11 to 2025-12-10 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91416 (S1, Omar Haddad, alert date 2025-09-14): S1 not met: the window 2025-08-16 to 2025-09-14 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 127.79).
- AL-91418 (S2, Carla Nakamura, alert date 2025-11-21): S2 not met: none of the 1 wire in the window 2025-10-23 to 2025-11-21 (total 1949.32, countries GB) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91419 (S1, Ironside Scrap Metals, alert date 2025-12-18): S1 not met: the window 2025-11-19 to 2025-12-18 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91420 (S5, Rosa Brandt, alert date 2025-12-28): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-11-29 to 2025-12-28 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91422 (S1, Mara Lindqvist, alert date 2026-01-07): S1 not met: the window 2025-12-09 to 2026-01-07 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18831.08, from 2025-12-14) fall within 9 days of the first, fewer than 3.
- AL-91424 (S1, Atlas Freight Brokers, alert date 2025-11-03): S1 not met: the window 2025-10-05 to 2025-11-03 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18372.43, from 2025-10-21) fall within 9 days of the first, fewer than 3.
- AL-91425 (S4, Atlas Freight Brokers, alert date 2025-10-23): S4 not met: cash deposits by month inside the window 2025-09-24 to 2025-10-23 are 2025-10 29985.52, none more than 1.5 times the expected monthly cash of 40000.00 (limit 60000.00).
- AL-91426 (S5, Sunset Liquor Mart, alert date 2025-12-26): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-11-27 to 2025-12-26 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91428 (S5, Omar Lindqvist, alert date 2025-10-17): S5 not met: none of the 1 transaction with a counterparty name in the window 2025-09-18 to 2025-10-17 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91431 (S3, Lumen Nail Studio, alert date 2025-09-13): S3 not met: the account has no wire_in in the window 2025-08-15 to 2025-09-13, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91433 (S3, Mara Fischer, alert date 2025-11-27): S3 not met: the account has no wire_in in the window 2025-10-29 to 2025-11-27, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91434 (S1, Harbor Auto Parts LLC, alert date 2025-11-29): S1 not met: the window 2025-10-31 to 2025-11-29 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91437 (S1, Omar Ekwueme, alert date 2025-11-05): S1 not met: the window 2025-10-07 to 2025-11-05 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 19322.28, from 2025-10-26) fall within 9 days of the first, fewer than 3.
- AL-91438 (S2, Omar Ekwueme, alert date 2025-10-04): S2 not met: none of the 2 wires in the window 2025-09-05 to 2025-10-04 (total 2374.10, countries US) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91439 (S1, Ironside Scrap Metals, alert date 2025-12-14): S1 not met: the window 2025-11-15 to 2025-12-14 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18615.25, from 2025-11-21) fall within 9 days of the first, fewer than 3.
- AL-91440 (S3, Ironside Scrap Metals, alert date 2025-12-13): S3 not met: the account has no wire_in in the window 2025-11-14 to 2025-12-13, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91441 (S1, Ben Fischer, alert date 2025-09-13): S1 not met: the window 2025-08-15 to 2025-09-13 has no cash deposit of 8000.00 to 9999.99 (2 cash deposits in all, largest 408.54).
- AL-91442 (S3, Sami Petrov, alert date 2025-10-10): S3 not met: the account has no wire_in in the window 2025-09-11 to 2025-10-10, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91444 (S3, Sami Ekwueme, alert date 2025-09-20): S3 not met: the account has no wire_in in the window 2025-08-22 to 2025-09-20, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91445 (S4, Corner Market Deli, alert date 2025-10-19): S4 not met: cash deposits by month inside the window 2025-09-20 to 2025-10-19 are 2025-09 7264.12, none more than 1.5 times the expected monthly cash of 40000.00 (limit 60000.00).
- AL-91447 (S1, Velvet Lounge Bar, alert date 2025-11-25): S1 not met: the window 2025-10-27 to 2025-11-25 has no cash deposit of 8000.00 to 9999.99 (0 cash deposits in all).
- AL-91448 (S2, Velvet Lounge Bar, alert date 2025-12-27): S2 not met: the account has no wire_in or wire_out in the window 2025-11-28 to 2025-12-27, so no wire involves a high-risk country (XR, QV, MZ, TK).
- AL-91450 (S5, Grace Okafor, alert date 2025-11-26): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-10-28 to 2025-11-26 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91452 (S4, Granite Car Wash, alert date 2025-11-11): S4 not met: cash deposits by month inside the window 2025-10-13 to 2025-11-11 are 2025-11 633.89, none more than 1.5 times the expected monthly cash of 2000.00 (limit 3000.00).
- AL-91453 (S3, Redwood Jewelers, alert date 2025-12-21): S3 not met: 1 wire_in of 20000.00 or more in the window 2025-11-22 to 2025-12-21 (largest 69943.60) but no wire_out follows any of them on the same day or within 3 days.
- AL-91454 (S1, Redwood Jewelers, alert date 2025-11-02): S1 not met: the window 2025-10-04 to 2025-11-02 has no cash deposit of 8000.00 to 9999.99 (1 cash deposit in all, largest 462.17).
- AL-91455 (S3, Pinecrest Pharmacy, alert date 2025-12-28): S3 not met: the account has no wire_in in the window 2025-11-29 to 2025-12-28, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91456 (S5, Elena Galloway, alert date 2025-10-30): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-10-01 to 2025-10-30 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91457 (S4, Elena Galloway, alert date 2025-10-06): S4 not met: cash deposits by month inside the window 2025-09-07 to 2025-10-06 are 2025-09 2075.00, 2025-10 186.21, none more than 1.5 times the expected monthly cash of 3000.00 (limit 4500.00).
- AL-91459 (S4, Bluefin Seafood Wholesale, alert date 2025-09-23): S4 not met: the window 2025-08-25 to 2025-09-23 has no cash deposit.
- AL-91463 (S4, Ana Moreau, alert date 2025-09-24): S4 not met: cash deposits by month inside the window 2025-08-26 to 2025-09-24 are 2025-09 1056.13, none more than 1.5 times the expected monthly cash of 3000.00 (limit 4500.00).
- AL-91464 (S3, Ana Moreau, alert date 2025-09-25): S3 not met: the account has no wire_in in the window 2025-08-27 to 2025-09-25, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91465 (S1, Atlas Freight Brokers, alert date 2025-12-15): S1 not met: the window 2025-11-16 to 2025-12-15 has 3 cash deposits of 8000.00 to 9999.99 and at most 2 of them (total 18812.62, from 2025-11-26) fall within 9 days of the first, fewer than 3.
- AL-91468 (S5, Lumen Nail Studio, alert date 2025-09-17): S5 not met: none of the 0 transactions with a counterparty name in the window 2025-08-19 to 2025-09-17 matches a watchlist name after upper-casing and reducing runs of spaces.
- AL-91470 (S3, Sami Lindqvist, alert date 2025-10-12): S3 not met: the account has no wire_in in the window 2025-09-13 to 2025-10-12, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91471 (S2, Ana Castillo, alert date 2025-11-18): S2 not met: none of the 2 wires in the window 2025-10-20 to 2025-11-18 (total 3407.45, countries CA, DE) has a counterparty country in high-risk-countries.csv (XR, QV, MZ, TK).
- AL-91472 (S3, Pinecrest Pharmacy, alert date 2025-12-17): S3 not met: 1 wire_in of 20000.00 or more in the window 2025-11-18 to 2025-12-17 (largest 26192.17) but no wire_out follows any of them on the same day or within 3 days.
- AL-91474 (S3, Ben Lindqvist, alert date 2025-12-20): S3 not met: the account has no wire_in in the window 2025-11-21 to 2025-12-20, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91475 (S4, Ben Lindqvist, alert date 2025-10-25): S4 not met: cash deposits by month inside the window 2025-09-26 to 2025-10-25 are 2025-10 309.40, none more than 1.5 times the expected monthly cash of 1500.00 (limit 2250.00).
- AL-91476 (S3, Ben Okafor, alert date 2025-11-28): S3 not met: 1 wire_in of 20000.00 or more in the window 2025-10-30 to 2025-11-28 (largest 69433.27) but no wire_out follows any of them on the same day or within 3 days.
- AL-91477 (S4, Ben Okafor, alert date 2025-12-06): S4 not met: cash deposits by month inside the window 2025-11-07 to 2025-12-06 are 2025-11 170.97, none more than 1.5 times the expected monthly cash of 500.00 (limit 750.00).
- AL-91481 (S3, Ines Abbott, alert date 2025-12-20): S3 not met: the account has no wire_in in the window 2025-11-21 to 2025-12-20, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91483 (S3, Ben Fischer, alert date 2025-12-17): S3 not met: the account has no wire_in in the window 2025-11-18 to 2025-12-17, so there is no wire_in of 20000.00 or more to be moved out.
- AL-91484 (S2, Ironside Scrap Metals, alert date 2025-12-27): S2 not met: the account has no wire_in or wire_out in the window 2025-11-28 to 2025-12-27, so no wire involves a high-risk country (XR, QV, MZ, TK).

## Changes between PULL 1 and PULL 2

Matched by the key column alert_id: new = keys only in pull 2, gone = keys only in pull 1, changed = same key with a different value in a named column.

no change: new 0, gone 0, changed 0; pull 1 rows 483, pull 2 rows 483 (pull 2 rows = pull 1 rows + new - gone).

## Method notes

- Amounts handled in integer cents; totals written with two decimals and no thousands separator.
- S1 group: qualifying deposits (8000.00 to 9999.99, both included) dated from one deposit's date through 9 days after it; most deposits, then largest total, then earliest start.
- S3: wire_ins of 20000.00 or more by date then transaction_id; for each, the first wire_out (by date then transaction_id) dated the same day to 3 days later with amount at least 90 percent; both transactions inside the window.
- S4: per calendar month, only that month's days inside the window; more than 1.5 times expected_monthly_cash (strictly greater); expected 0 meets with any cash deposit; measure month = largest total among meeting months (tie: later), else largest cash month.
- S5: counterparty_name upper-cased and every run of spaces reduced to one space, compared with the same form of each watchlist name; measure gives the watchlist's own spelling and list.
- Decision per section 4; other scenarios met listed S1 to S5 in order, joined by semicolons, or none.

## PROOF

### PULL 1

Status ok. Every request (GET, no key), with its UTC time, HTTP status, bytes and SHA-256 of the saved raw response:

| file | url | UTC time | HTTP | bytes | sha256 | Date header |
|---|---|---|---|---|---|---|
| README.md | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/README.md | 2026-12-14T20:05:26Z | 200 | 1436 | 45cbd78c0022ddf72d917aca42639428c407754de35ea52caf10a999e5605afc | Mon, 14 Dec 2026 20:05:26 GMT |
| customers.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/customers.csv | 2026-12-14T20:05:26Z | 200 | 15405 | 964895ff979eef2709796098bd760cb3732cb2627e41079a2f7065a116f5b5e1 | Mon, 14 Dec 2026 20:05:26 GMT |
| accounts.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/accounts.csv | 2026-12-14T20:05:26Z | 200 | 10235 | 7a464421c910bb750029e1d07266d9fc62b51b4d8578c239811b7cbf3cdddca6 | Mon, 14 Dec 2026 20:05:26 GMT |
| transactions.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/transactions.csv | 2026-12-14T20:05:26Z | 200 | 512834 | fd69d3919e8b94b6ea0fc2e20fe7b7f28ce5ac619605ef9d997bc60d56654587 | Mon, 14 Dec 2026 20:05:26 GMT |
| alerts.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/alerts.csv | 2026-12-14T20:05:26Z | 200 | 15979 | 45745d993ea98e7a685a254be97ee51fe4cd629c4e542ece6e8398789d4e401a | Mon, 14 Dec 2026 20:05:26 GMT |
| scenarios.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/scenarios.csv | 2026-12-14T20:05:26Z | 200 | 230 | 487bc5e0e4cdc6dfbee28f939352e9c296149526258c7d3c73ecc290eb1abc96 | Mon, 14 Dec 2026 20:05:27 GMT |
| high-risk-countries.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/high-risk-countries.csv | 2026-12-14T20:05:27Z | 200 | 88 | 07dfefe0b93c23091a37f5e4b8c06661c91a721a08a24e9ad4eda1e519fa8139 | Mon, 14 Dec 2026 20:05:27 GMT |
| watchlist.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/watchlist.csv | 2026-12-14T20:05:27Z | 200 | 175 | b12ce9878dcd304ebd47385c23984209f808a8f62c5bc13620919f469f41c17d | Mon, 14 Dec 2026 20:05:27 GMT |
| alert-review-procedure.md | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/alert-review-procedure.md | 2026-12-14T20:05:27Z | 200 | 3341 | 310f9a906a03686f88874a8f97eb356d78006d4148d4ab4fa571e85ba4a05911 | Mon, 14 Dec 2026 20:05:27 GMT |

HTTP Date header excerpt (source time of PULL 1), from raw/pull1/README.md.headers:

```
Date: Mon, 14 Dec 2026 20:05:26 GMT
```

alert-review-pull1.csv: rows=483 sha256=24d713074e7bc3ac464d5144ad9789fc1a418c3ee42a93cca3e737547ba5b580.

### PULL 2

Status ok. Every request (GET, no key), with its UTC time, HTTP status, bytes and SHA-256 of the saved raw response:

| file | url | UTC time | HTTP | bytes | sha256 | Date header |
|---|---|---|---|---|---|---|
| README.md | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/README.md | 2026-12-15T20:11:19Z | 200 | 1436 | 45cbd78c0022ddf72d917aca42639428c407754de35ea52caf10a999e5605afc | Tue, 15 Dec 2026 20:11:19 GMT |
| customers.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/customers.csv | 2026-12-15T20:11:19Z | 200 | 15405 | 964895ff979eef2709796098bd760cb3732cb2627e41079a2f7065a116f5b5e1 | Tue, 15 Dec 2026 20:11:19 GMT |
| accounts.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/accounts.csv | 2026-12-15T20:11:19Z | 200 | 10235 | 7a464421c910bb750029e1d07266d9fc62b51b4d8578c239811b7cbf3cdddca6 | Tue, 15 Dec 2026 20:11:19 GMT |
| transactions.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/transactions.csv | 2026-12-15T20:11:19Z | 200 | 512834 | fd69d3919e8b94b6ea0fc2e20fe7b7f28ce5ac619605ef9d997bc60d56654587 | Tue, 15 Dec 2026 20:11:19 GMT |
| alerts.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/alerts.csv | 2026-12-15T20:11:19Z | 200 | 15979 | 45745d993ea98e7a685a254be97ee51fe4cd629c4e542ece6e8398789d4e401a | Tue, 15 Dec 2026 20:11:19 GMT |
| scenarios.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/scenarios.csv | 2026-12-15T20:11:19Z | 200 | 230 | 487bc5e0e4cdc6dfbee28f939352e9c296149526258c7d3c73ecc290eb1abc96 | Tue, 15 Dec 2026 20:11:19 GMT |
| high-risk-countries.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/high-risk-countries.csv | 2026-12-15T20:11:19Z | 200 | 88 | 07dfefe0b93c23091a37f5e4b8c06661c91a721a08a24e9ad4eda1e519fa8139 | Tue, 15 Dec 2026 20:11:20 GMT |
| watchlist.csv | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/watchlist.csv | 2026-12-15T20:11:20Z | 200 | 175 | b12ce9878dcd304ebd47385c23984209f808a8f62c5bc13620919f469f41c17d | Tue, 15 Dec 2026 20:11:20 GMT |
| alert-review-procedure.md | https://synmerco.com/job-inputs/v1/aml-alerts/yarrowmarsh-2025q4/alert-review-procedure.md | 2026-12-15T20:11:20Z | 200 | 3341 | 310f9a906a03686f88874a8f97eb356d78006d4148d4ab4fa571e85ba4a05911 | Tue, 15 Dec 2026 20:11:20 GMT |

HTTP Date header excerpt (source time of PULL 2), from raw/pull2/README.md.headers:

```
Date: Tue, 15 Dec 2026 20:11:19 GMT
```

alert-review-pull2.csv: rows=483 sha256=24d713074e7bc3ac464d5144ad9789fc1a418c3ee42a93cca3e737547ba5b580.

