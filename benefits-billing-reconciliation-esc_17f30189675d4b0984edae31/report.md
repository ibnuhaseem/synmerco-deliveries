# Tallow Creek Foods: carrier bills reconciled to enrollment, July to December 2025

Escrow esc_17f30189675d4b0984edae31. Source: Synmerco practice benefits billing set (fictional data), https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/ . Rules applied exactly as reconciliation-rules.md sections 1 to 4. Computed by script from the PULL 1 sources and re-derived by a second independent script (every row and total matches).

## Summary (PULL 1)

- Bill lines: 2289 (223 fail at least one rule; 2066 pass).
- Total billed 1215835.95; total expected 1200999.04 over 2310 expected lines (section 1).
- Net owed back on bill lines 57521.73 (overcharges and wrongly billed lines 71747.24, undercharges -14225.51).
- Not billed (R-05): 89 expected lines worth 42684.82 in expected premium.
- 6 bill lines name an employee_id that is not in employees.csv (all fail R-01).

## Data files (Rule 25)

- D2 benefits-reconciliation-pull1.csv: 2289 rows plus header, sha256 aeb41ce70bb6bfc52fc51902222f660cfe0b63bcc4dff0672dbf7661b9ef371e.
- D3 benefits-reconciliation-pull2.csv: 2289 rows plus header, sha256 aeb41ce70bb6bfc52fc51902222f660cfe0b63bcc4dff0672dbf7661b9ef371e.

Columns: bill_line_id, month, plan, employee_id, expected tier, expected premium, failed rules, owed back. Key column bill_line_id; expected tier and premium empty where no enrollment covers the line.

## Per carrier and month

Lines billed, total billed, total expected (premiums of every expected line of rules section 1 for that carrier and month, billed or not) and total owed back (sum of the owed back column; negative = billed too little).

| carrier | month | lines billed | billed | expected | owed back |
|---|---|---|---|---|---|
| Lindenwood Health | 2025-07 | 156 | 186556.53 | 190284.72 | 1091.32 |
| Lindenwood Health | 2025-08 | 157 | 192741.82 | 188927.35 | 8300.54 |
| Lindenwood Health | 2025-09 | 159 | 187102.92 | 190193.48 | 10926.82 |
| Lindenwood Health | 2025-10 | 167 | 196017.35 | 186887.39 | 14598.54 |
| Lindenwood Health | 2025-11 | 166 | 196718.24 | 187302.39 | 13111.07 |
| Lindenwood Health | 2025-12 | 161 | 187405.12 | 186573.09 | 8342.05 |
| Brightsmile Dental Mutual | 2025-07 | 114 | 9379.30 | 9576.94 | 204.06 |
| Brightsmile Dental Mutual | 2025-08 | 112 | 9150.15 | 9552.22 | 145.89 |
| Brightsmile Dental Mutual | 2025-09 | 121 | 9584.53 | 9714.96 | 30.25 |
| Brightsmile Dental Mutual | 2025-10 | 119 | 9603.03 | 9799.42 | 168.23 |
| Brightsmile Dental Mutual | 2025-11 | 115 | 9336.08 | 9898.30 | -32.80 |
| Brightsmile Dental Mutual | 2025-12 | 120 | 9922.61 | 9980.70 | 135.55 |
| Clearview Vision Plan | 2025-07 | 101 | 2075.32 | 1985.68 | 118.70 |
| Clearview Vision Plan | 2025-08 | 99 | 1953.26 | 2005.38 | 45.39 |
| Clearview Vision Plan | 2025-09 | 106 | 2084.40 | 2063.49 | 129.26 |
| Clearview Vision Plan | 2025-10 | 105 | 2016.38 | 2093.04 | 21.84 |
| Clearview Vision Plan | 2025-11 | 106 | 2065.47 | 2085.17 | 58.60 |
| Clearview Vision Plan | 2025-12 | 105 | 2123.44 | 2075.32 | 126.42 |
| **all carriers** | **2025-07 to 2025-12** | **2289** | **1215835.95** | **1200999.04** | **57521.73** |

## Per rule R-01 to R-05

Amount = owed back for R-01 to R-04, expected premium for R-05. A line failing two rules counts under both (all R-03 lines here also fail R-04).

| rule | lines | amount |
|---|---|---|
| R-01 | 34 | 37365.90 |
| R-02 | 34 | 23676.24 |
| R-03 | 85 | -4472.16 |
| R-04 | 155 | -3520.41 |
| R-05 | 89 | 42684.82 |

| rule | name |
|---|---|
| R-01 | not covered |
| R-02 | duplicate |
| R-03 | tier |
| R-04 | premium |
| R-05 | not billed |

## R-05 not billed: every missing line

| employee | plan | carrier | month | tier | expected premium |
|---|---|---|---|---|---|
| EM-3117 | DEN | Brightsmile Dental Mutual | 2025-07 | FAM | 121.54 |
| EM-3176 | DEN | Brightsmile Dental Mutual | 2025-07 | EE | 41.20 |
| EM-3181 | DEN | Brightsmile Dental Mutual | 2025-07 | EC | 76.22 |
| EM-3195 | DEN | Brightsmile Dental Mutual | 2025-07 | EE | 41.20 |
| EM-3217 | DEN | Brightsmile Dental Mutual | 2025-07 | FAM | 121.54 |
| EM-3205 | MED-HDHP | Lindenwood Health | 2025-07 | EC | 959.69 |
| EM-3246 | MED-HDHP | Lindenwood Health | 2025-07 | EC | 959.69 |
| EM-3254 | MED-HDHP | Lindenwood Health | 2025-07 | EE | 518.75 |
| EM-3274 | MED-HDHP | Lindenwood Health | 2025-07 | ES | 1063.44 |
| EM-3219 | MED-PPO | Lindenwood Health | 2025-07 | EC | 1317.94 |
| EM-3225 | VIS | Clearview Vision Plan | 2025-07 | FAM | 29.06 |
| EM-3114 | DEN | Brightsmile Dental Mutual | 2025-08 | EC | 76.22 |
| EM-3123 | DEN | Brightsmile Dental Mutual | 2025-08 | EE | 41.20 |
| EM-3131 | DEN | Brightsmile Dental Mutual | 2025-08 | EC | 76.22 |
| EM-3196 | DEN | Brightsmile Dental Mutual | 2025-08 | ES | 84.46 |
| EM-3223 | DEN | Brightsmile Dental Mutual | 2025-08 | EE | 41.20 |
| EM-3240 | DEN | Brightsmile Dental Mutual | 2025-08 | EC | 76.22 |
| EM-3273 | DEN | Brightsmile Dental Mutual | 2025-08 | EC | 76.22 |
| EM-3279 | DEN | Brightsmile Dental Mutual | 2025-08 | EC | 76.22 |
| EM-3151 | MED-HDHP | Lindenwood Health | 2025-08 | EC | 959.69 |
| EM-3113 | MED-PPO | Lindenwood Health | 2025-08 | EE | 712.40 |
| EM-3126 | MED-PPO | Lindenwood Health | 2025-08 | EE | 712.40 |
| EM-3234 | MED-PPO | Lindenwood Health | 2025-08 | FAM | 2101.58 |
| EM-3115 | VIS | Clearview Vision Plan | 2025-08 | ES | 20.19 |
| EM-3166 | VIS | Clearview Vision Plan | 2025-08 | FAM | 29.06 |
| EM-3172 | VIS | Clearview Vision Plan | 2025-08 | ES | 20.19 |
| EM-3193 | VIS | Clearview Vision Plan | 2025-08 | EC | 18.22 |
| EM-3233 | VIS | Clearview Vision Plan | 2025-08 | EE | 9.85 |
| EM-3128 | DEN | Brightsmile Dental Mutual | 2025-09 | EC | 76.22 |
| EM-3202 | DEN | Brightsmile Dental Mutual | 2025-09 | ES | 84.46 |
| EM-3139 | MED-HDHP | Lindenwood Health | 2025-09 | EE | 518.75 |
| EM-3191 | MED-HDHP | Lindenwood Health | 2025-09 | FAM | 1530.31 |
| EM-3106 | MED-PPO | Lindenwood Health | 2025-09 | EE | 712.40 |
| EM-3111 | MED-PPO | Lindenwood Health | 2025-09 | EC | 1317.94 |
| EM-3116 | MED-PPO | Lindenwood Health | 2025-09 | ES | 1460.42 |
| EM-3117 | MED-PPO | Lindenwood Health | 2025-09 | FAM | 2101.58 |
| EM-3136 | MED-PPO | Lindenwood Health | 2025-09 | FAM | 2101.58 |
| EM-3157 | MED-PPO | Lindenwood Health | 2025-09 | ES | 1460.42 |
| EM-3167 | MED-PPO | Lindenwood Health | 2025-09 | EE | 712.40 |
| EM-3211 | MED-PPO | Lindenwood Health | 2025-09 | FAM | 2101.58 |
| EM-3148 | VIS | Clearview Vision Plan | 2025-09 | ES | 20.19 |
| EM-3215 | VIS | Clearview Vision Plan | 2025-09 | FAM | 29.06 |
| EM-3218 | VIS | Clearview Vision Plan | 2025-09 | ES | 20.19 |
| EM-3254 | VIS | Clearview Vision Plan | 2025-09 | FAM | 29.06 |
| EM-3286 | VIS | Clearview Vision Plan | 2025-09 | EE | 9.85 |
| EM-3106 | DEN | Brightsmile Dental Mutual | 2025-10 | FAM | 121.54 |
| EM-3173 | DEN | Brightsmile Dental Mutual | 2025-10 | ES | 84.46 |
| EM-3176 | DEN | Brightsmile Dental Mutual | 2025-10 | EE | 41.20 |
| EM-3190 | DEN | Brightsmile Dental Mutual | 2025-10 | EC | 76.22 |
| EM-3198 | DEN | Brightsmile Dental Mutual | 2025-10 | EE | 41.20 |
| EM-3195 | MED-HDHP | Lindenwood Health | 2025-10 | EE | 518.75 |
| EM-3203 | MED-HDHP | Lindenwood Health | 2025-10 | FAM | 1530.31 |
| EM-3183 | MED-PPO | Lindenwood Health | 2025-10 | FAM | 2101.58 |
| EM-3224 | MED-PPO | Lindenwood Health | 2025-10 | EC | 1317.94 |
| EM-3244 | VIS | Clearview Vision Plan | 2025-10 | ES | 20.19 |
| EM-3254 | VIS | Clearview Vision Plan | 2025-10 | FAM | 29.06 |
| EM-3255 | VIS | Clearview Vision Plan | 2025-10 | FAM | 29.06 |
| EM-3268 | VIS | Clearview Vision Plan | 2025-10 | ES | 20.19 |
| EM-3126 | DEN | Brightsmile Dental Mutual | 2025-11 | EE | 41.20 |
| EM-3139 | DEN | Brightsmile Dental Mutual | 2025-11 | ES | 84.46 |
| EM-3153 | DEN | Brightsmile Dental Mutual | 2025-11 | ES | 84.46 |
| EM-3197 | DEN | Brightsmile Dental Mutual | 2025-11 | FAM | 121.54 |
| EM-3211 | DEN | Brightsmile Dental Mutual | 2025-11 | EC | 76.22 |
| EM-3253 | DEN | Brightsmile Dental Mutual | 2025-11 | FAM | 121.54 |
| EM-3132 | MED-HDHP | Lindenwood Health | 2025-11 | ES | 1063.44 |
| EM-3159 | MED-HDHP | Lindenwood Health | 2025-11 | EC | 959.69 |
| EM-3169 | MED-HDHP | Lindenwood Health | 2025-11 | EC | 959.69 |
| EM-3207 | MED-PPO | Lindenwood Health | 2025-11 | EE | 712.40 |
| EM-3134 | VIS | Clearview Vision Plan | 2025-11 | ES | 20.19 |
| EM-3135 | VIS | Clearview Vision Plan | 2025-11 | EC | 18.22 |
| EM-3172 | VIS | Clearview Vision Plan | 2025-11 | ES | 20.19 |
| EM-3253 | VIS | Clearview Vision Plan | 2025-11 | EE | 9.85 |
| EM-3280 | VIS | Clearview Vision Plan | 2025-11 | EE | 9.85 |
| EM-3229 | DEN | Brightsmile Dental Mutual | 2025-12 | EC | 76.22 |
| EM-3254 | DEN | Brightsmile Dental Mutual | 2025-12 | EC | 76.22 |
| EM-3265 | DEN | Brightsmile Dental Mutual | 2025-12 | EE | 41.20 |
| EM-3172 | MED-HDHP | Lindenwood Health | 2025-12 | EE | 518.75 |
| EM-3241 | MED-HDHP | Lindenwood Health | 2025-12 | ES | 1063.44 |
| EM-3248 | MED-HDHP | Lindenwood Health | 2025-12 | ES | 1063.44 |
| EM-3261 | MED-HDHP | Lindenwood Health | 2025-12 | EE | 518.75 |
| EM-3155 | MED-PPO | Lindenwood Health | 2025-12 | EE | 712.40 |
| EM-3193 | MED-PPO | Lindenwood Health | 2025-12 | ES | 1460.42 |
| EM-3204 | MED-PPO | Lindenwood Health | 2025-12 | ES | 1460.42 |
| EM-3244 | MED-PPO | Lindenwood Health | 2025-12 | EE | 712.40 |
| EM-3156 | VIS | Clearview Vision Plan | 2025-12 | ES | 20.19 |
| EM-3172 | VIS | Clearview Vision Plan | 2025-12 | ES | 20.19 |
| EM-3207 | VIS | Clearview Vision Plan | 2025-12 | EC | 18.22 |
| EM-3257 | VIS | Clearview Vision Plan | 2025-12 | EE | 9.85 |
| EM-3259 | VIS | Clearview Vision Plan | 2025-12 | EE | 9.85 |

## One sentence per failed or missing line

### Failed bill lines (R-01 to R-04)

- BL-60003 (R-04): Brightsmile Dental Mutual billed EM-3249 for DEN in 2025-07 at tier EE, premium 44.35, matching the enrolled tier EE, but the rate-table premium for DEN EE is 41.20, so 3.15 is owed back.
- BL-60010 (R-04): Brightsmile Dental Mutual billed EM-3134 for DEN in 2025-07 at tier EE, premium 44.35, matching the enrolled tier EE, but the rate-table premium for DEN EE is 41.20, so 3.15 is owed back.
- BL-60038 (R-03;R-04): Brightsmile Dental Mutual billed EM-3190 for DEN in 2025-07 at tier FAM, premium 121.54, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 76.22, so 45.32 is owed back.
- BL-60050 (R-03;R-04): Brightsmile Dental Mutual billed EM-3165 for DEN in 2025-07 at tier EC, premium 76.22, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 41.20, so 35.02 is owed back.
- BL-60057 (R-02): Brightsmile Dental Mutual billed EM-3219 for DEN in 2025-07 at tier EE, premium 41.20, but this duplicates earlier line BL-60011 (same employee, plan and month, billed 41.20); the enrollment shows one DEN coverage at tier EE (rate 41.20), so the whole 41.20 is owed back.
- BL-60065 (R-02): Brightsmile Dental Mutual billed EM-3229 for DEN in 2025-07 at tier EC, premium 76.22, but this duplicates earlier line BL-60048 (same employee, plan and month, billed 76.22); the enrollment shows one DEN coverage at tier EC (rate 76.22), so the whole 76.22 is owed back.
- BL-60088 (R-03;R-04): Brightsmile Dental Mutual billed EM-3264 for DEN in 2025-07 at tier ES, premium 84.46, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 41.20, so 43.26 is owed back.
- BL-60106 (R-03;R-04): Brightsmile Dental Mutual billed EM-3160 for DEN in 2025-07 at tier EE, premium 41.20, but the enrollment shows tier ES (ES from 2025-06-28 to open (no end)) with a rate-table premium of 84.46, so -43.26 is owed back (negative: billed too little).
- BL-60127 (R-02): Lindenwood Health billed EM-3263 for MED-HDHP in 2025-07 at tier EE, premium 518.75, but this duplicates earlier line BL-60118 (same employee, plan and month, billed 518.75); the enrollment shows one MED-HDHP coverage at tier EE (rate 518.75), so the whole 518.75 is owed back.
- BL-60138 (R-04): Lindenwood Health billed EM-3146 for MED-HDHP in 2025-07 at tier FAM, premium 1533.46, matching the enrolled tier FAM, but the rate-table premium for MED-HDHP FAM is 1530.31, so 3.15 is owed back.
- BL-60153 (R-04): Lindenwood Health billed EM-3218 for MED-HDHP in 2025-07 at tier EC, premium 962.84, matching the enrolled tier EC, but the rate-table premium for MED-HDHP EC is 959.69, so 3.15 is owed back.
- BL-60170 (R-02): Lindenwood Health billed EM-3151 for MED-HDHP in 2025-07 at tier EC, premium 959.69, but this duplicates earlier line BL-60155 (same employee, plan and month, billed 959.69); the enrollment shows one MED-HDHP coverage at tier EC (rate 959.69), so the whole 959.69 is owed back.
- BL-60187 (R-02): Lindenwood Health billed EM-3114 for MED-HDHP in 2025-07 at tier EE, premium 518.75, but this duplicates earlier line BL-60162 (same employee, plan and month, billed 518.75); the enrollment shows one MED-HDHP coverage at tier EE (rate 518.75), so the whole 518.75 is owed back.
- BL-60192 (R-03;R-04): Lindenwood Health billed EM-3250 for MED-HDHP in 2025-07 at tier EE, premium 518.75, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 1530.31, so -1011.56 is owed back (negative: billed too little).
- BL-60203 (R-04): Lindenwood Health billed EM-3272 for MED-PPO in 2025-07 at tier ES, premium 1485.42, matching the enrolled tier ES, but the rate-table premium for MED-PPO ES is 1460.42, so 25.00 is owed back.
- BL-60227 (R-02): Lindenwood Health billed EM-3115 for MED-PPO in 2025-07 at tier ES, premium 1460.42, but this duplicates earlier line BL-60212 (same employee, plan and month, billed 1460.42); the enrollment shows one MED-PPO coverage at tier ES (rate 1460.42), so the whole 1460.42 is owed back.
- BL-60246 (R-04): Lindenwood Health billed EM-3155 for MED-PPO in 2025-07 at tier EE, premium 715.55, matching the enrolled tier EE, but the rate-table premium for MED-PPO EE is 712.40, so 3.15 is owed back.
- BL-60263 (R-03;R-04): Lindenwood Health billed EM-3234 for MED-PPO in 2025-07 at tier EE, premium 712.40, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 2101.58, so -1389.18 is owed back (negative: billed too little).
- BL-60274 (R-04): Clearview Vision Plan billed EM-3160 for VIS in 2025-07 at tier FAM, premium 32.21, matching the enrolled tier FAM, but the rate-table premium for VIS FAM is 29.06, so 3.15 is owed back.
- BL-60300 (R-04): Clearview Vision Plan billed EM-3240 for VIS in 2025-07 at tier EC, premium 43.22, matching the enrolled tier EC, but the rate-table premium for VIS EC is 18.22, so 25.00 is owed back.
- BL-60304 (R-03;R-04): Clearview Vision Plan billed EM-3276 for VIS in 2025-07 at tier FAM, premium 29.06, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 9.85, so 19.21 is owed back.
- BL-60306 (R-04): Clearview Vision Plan billed EM-3279 for VIS in 2025-07 at tier EE, premium 34.85, matching the enrolled tier EE, but the rate-table premium for VIS EE is 9.85, so 25.00 is owed back.
- BL-60307 (R-03;R-04): Clearview Vision Plan billed EM-3200 for VIS in 2025-07 at tier EE, premium 9.85, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 29.06, so -19.21 is owed back (negative: billed too little).
- BL-60312 (R-04): Clearview Vision Plan billed EM-3289 for VIS in 2025-07 at tier ES, premium 45.19, matching the enrolled tier ES, but the rate-table premium for VIS ES is 20.19, so 25.00 is owed back.
- BL-60328 (R-04): Clearview Vision Plan billed EM-3274 for VIS in 2025-07 at tier EE, premium 22.25, matching the enrolled tier EE, but the rate-table premium for VIS EE is 9.85, so 12.40 is owed back.
- BL-60329 (R-03;R-04): Clearview Vision Plan billed EM-3125 for VIS in 2025-07 at tier FAM, premium 29.06, but the enrollment shows tier ES (ES from 2025-01-01 to 2025-10-13) with a rate-table premium of 20.19, so 8.87 is owed back.
- BL-60331 (R-04): Clearview Vision Plan billed EM-3134 for VIS in 2025-07 at tier ES, premium 23.34, matching the enrolled tier ES, but the rate-table premium for VIS ES is 20.19, so 3.15 is owed back.
- BL-60363 (R-04): Clearview Vision Plan billed EM-3217 for VIS in 2025-07 at tier FAM, premium 54.06, matching the enrolled tier FAM, but the rate-table premium for VIS FAM is 29.06, so 25.00 is owed back.
- BL-60364 (R-03;R-04): Clearview Vision Plan billed EM-3126 for VIS in 2025-07 at tier ES, premium 20.19, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 29.06, so -8.87 is owed back (negative: billed too little).
- BL-60372 (R-03;R-04): Brightsmile Dental Mutual billed EM-3144 for DEN in 2025-08 at tier EC, premium 76.22, but the enrollment shows tier ES (ES from 2025-01-01 to open (no end)) with a rate-table premium of 84.46, so -8.24 is owed back (negative: billed too little).
- BL-60399 (R-01): Brightsmile Dental Mutual billed EM-3903 for DEN in 2025-08 at tier EE, premium 41.20, but EM-3903 is not in the employee list and has no enrollment, so the whole 41.20 is owed back.
- BL-60416 (R-03;R-04): Brightsmile Dental Mutual billed EM-3116 for DEN in 2025-08 at tier ES, premium 84.46, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 121.54, so -37.08 is owed back (negative: billed too little).
- BL-60431 (R-04): Brightsmile Dental Mutual billed EM-3230 for DEN in 2025-08 at tier ES, premium 109.46, matching the enrolled tier ES, but the rate-table premium for DEN ES is 84.46, so 25.00 is owed back.
- BL-60445 (R-03;R-04): Brightsmile Dental Mutual billed EM-3213 for DEN in 2025-08 at tier ES, premium 84.46, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 41.20, so 43.26 is owed back.
- BL-60458 (R-04): Brightsmile Dental Mutual billed EM-3168 for DEN in 2025-08 at tier FAM, premium 133.94, matching the enrolled tier FAM, but the rate-table premium for DEN FAM is 121.54, so 12.40 is owed back.
- BL-60460 (R-04): Brightsmile Dental Mutual billed EM-3188 for DEN in 2025-08 at tier EE, premium 44.35, matching the enrolled tier EE, but the rate-table premium for DEN EE is 41.20, so 3.15 is owed back.
- BL-60477 (R-04): Brightsmile Dental Mutual billed EM-3258 for DEN in 2025-08 at tier ES, premium 109.46, matching the enrolled tier ES, but the rate-table premium for DEN ES is 84.46, so 25.00 is owed back.
- BL-60482 (R-01): Brightsmile Dental Mutual billed EM-3902 for DEN in 2025-08 at tier EE, premium 41.20, but EM-3902 is not in the employee list and has no enrollment, so the whole 41.20 is owed back.
- BL-60499 (R-03;R-04): Lindenwood Health billed EM-3152 for MED-HDHP in 2025-08 at tier ES, premium 1063.44, but the enrollment shows tier EC (EC from 2025-07-15 to 2025-08-01) with a rate-table premium of 959.69, so 103.75 is owed back.
- BL-60500 (R-03;R-04): Lindenwood Health billed EM-3248 for MED-HDHP in 2025-08 at tier FAM, premium 1530.31, but the enrollment shows tier ES (ES from 2025-01-01 to open (no end)) with a rate-table premium of 1063.44, so 466.87 is owed back.
- BL-60502 (R-04): Lindenwood Health billed EM-3241 for MED-HDHP in 2025-08 at tier ES, premium 1075.84, matching the enrolled tier ES, but the rate-table premium for MED-HDHP ES is 1063.44, so 12.40 is owed back.
- BL-60530 (R-04): Lindenwood Health billed EM-3104 for MED-HDHP in 2025-08 at tier EE, premium 521.90, matching the enrolled tier EE, but the rate-table premium for MED-HDHP EE is 518.75, so 3.15 is owed back.
- BL-60537 (R-04): Lindenwood Health billed EM-3162 for MED-HDHP in 2025-08 at tier FAM, premium 1555.31, matching the enrolled tier FAM, but the rate-table premium for MED-HDHP FAM is 1530.31, so 25.00 is owed back.
- BL-60538 (R-03;R-04): Lindenwood Health billed EM-3213 for MED-HDHP in 2025-08 at tier EC, premium 959.69, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 1530.31, so -570.62 is owed back (negative: billed too little).
- BL-60544 (R-03;R-04): Lindenwood Health billed EM-3188 for MED-HDHP in 2025-08 at tier ES, premium 1063.44, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 959.69, so 103.75 is owed back.
- BL-60552 (R-01): Lindenwood Health billed EM-3182 for MED-HDHP in 2025-08 at tier FAM, premium 1530.31, but the enrollment record shows MED-HDHP for EM-3182 only as FAM from 2025-01-01 to 2025-07-06, which does not cover 2025-08, so the whole 1530.31 is owed back.
- BL-60553 (R-04): Lindenwood Health billed EM-3260 for MED-HDHP in 2025-08 at tier ES, premium 1075.84, matching the enrolled tier ES, but the rate-table premium for MED-HDHP ES is 1063.44, so 12.40 is owed back.
- BL-60568 (R-03;R-04): Lindenwood Health billed EM-3106 for MED-PPO in 2025-08 at tier ES, premium 1460.42, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 712.40, so 748.02 is owed back.
- BL-60571 (R-04): Lindenwood Health billed EM-3158 for MED-PPO in 2025-08 at tier FAM, premium 2104.73, matching the enrolled tier FAM, but the rate-table premium for MED-PPO FAM is 2101.58, so 3.15 is owed back.
- BL-60575 (R-03;R-04): Lindenwood Health billed EM-3186 for MED-PPO in 2025-08 at tier FAM, premium 2101.58, but the enrollment shows tier EE (EE from 2025-01-01 to 2025-08-21) with a rate-table premium of 712.40, so 1389.18 is owed back.
- BL-60616 (R-04): Lindenwood Health billed EM-3204 for MED-PPO in 2025-08 at tier ES, premium 1463.57, matching the enrolled tier ES, but the rate-table premium for MED-PPO ES is 1460.42, so 3.15 is owed back.
- BL-60619 (R-03;R-04): Lindenwood Health billed EM-3148 for MED-PPO in 2025-08 at tier EE, premium 712.40, but the enrollment shows tier ES (ES from 2025-01-01 to open (no end)) with a rate-table premium of 1460.42, so -748.02 is owed back (negative: billed too little).
- BL-60624 (R-02): Lindenwood Health billed EM-3128 for MED-PPO in 2025-08 at tier FAM, premium 2101.58, but this duplicates earlier line BL-60594 (same employee, plan and month, billed 2101.58); the enrollment shows one MED-PPO coverage at tier FAM (rate 2101.58), so the whole 2101.58 is owed back.
- BL-60627 (R-04): Lindenwood Health billed EM-3198 for MED-PPO in 2025-08 at tier EC, premium 1342.94, matching the enrolled tier EC, but the rate-table premium for MED-PPO EC is 1317.94, so 25.00 is owed back.
- BL-60628 (R-01): Lindenwood Health billed EM-3272 for MED-PPO in 2025-08 at tier ES, premium 1460.42, but the enrollment record shows MED-PPO for EM-3272 only as ES from 2025-01-01 to 2025-07-10, which does not cover 2025-08, so the whole 1460.42 is owed back.
- BL-60629 (R-03;R-04): Lindenwood Health billed EM-3185 for MED-PPO in 2025-08 at tier ES, premium 1460.42, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 1317.94, so 142.48 is owed back.
- BL-60631 (R-04): Lindenwood Health billed EM-3187 for MED-PPO in 2025-08 at tier FAM, premium 2104.73, matching the enrolled tier FAM, but the rate-table premium for MED-PPO FAM is 2101.58, so 3.15 is owed back.
- BL-60636 (R-01): Lindenwood Health billed EM-3184 for MED-PPO in 2025-08 at tier ES, premium 1460.42, but the enrollment record shows MED-PPO for EM-3184 only as ES from 2025-06-14 to 2025-07-05, which does not cover 2025-08, so the whole 1460.42 is owed back.
- BL-60639 (R-04): Lindenwood Health billed EM-3111 for MED-PPO in 2025-08 at tier EC, premium 1342.94, matching the enrolled tier EC, but the rate-table premium for MED-PPO EC is 1317.94, so 25.00 is owed back.
- BL-60651 (R-04): Clearview Vision Plan billed EM-3268 for VIS in 2025-08 at tier ES, premium 32.59, matching the enrolled tier ES, but the rate-table premium for VIS ES is 20.19, so 12.40 is owed back.
- BL-60667 (R-03;R-04): Clearview Vision Plan billed EM-3266 for VIS in 2025-08 at tier ES, premium 20.19, but the enrollment shows tier EE (EE from 2025-08-07 to open (no end)) with a rate-table premium of 9.85, so 10.34 is owed back.
- BL-60675 (R-03;R-04): Clearview Vision Plan billed EM-3285 for VIS in 2025-08 at tier ES, premium 20.19, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 29.06, so -8.87 is owed back (negative: billed too little).
- BL-60680 (R-03;R-04): Clearview Vision Plan billed EM-3230 for VIS in 2025-08 at tier ES, premium 20.19, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 9.85, so 10.34 is owed back.
- BL-60722 (R-03;R-04): Clearview Vision Plan billed EM-3234 for VIS in 2025-08 at tier FAM, premium 29.06, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 18.22, so 10.84 is owed back.
- BL-60729 (R-03;R-04): Clearview Vision Plan billed EM-3213 for VIS in 2025-08 at tier ES, premium 20.19, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 9.85, so 10.34 is owed back.
- BL-60756 (R-01): Brightsmile Dental Mutual billed EM-3905 for DEN in 2025-09 at tier EE, premium 41.20, but EM-3905 is not in the employee list and has no enrollment, so the whole 41.20 is owed back.
- BL-60764 (R-03;R-04): Brightsmile Dental Mutual billed EM-3266 for DEN in 2025-09 at tier FAM, premium 121.54, but the enrollment shows tier ES (ES from 2025-08-07 to open (no end)) with a rate-table premium of 84.46, so 37.08 is owed back.
- BL-60771 (R-04): Brightsmile Dental Mutual billed EM-3211 for DEN in 2025-09 at tier EC, premium 101.22, matching the enrolled tier EC, but the rate-table premium for DEN EC is 76.22, so 25.00 is owed back.
- BL-60782 (R-02): Brightsmile Dental Mutual billed EM-3261 for DEN in 2025-09 at tier EC, premium 76.22, but this duplicates earlier line BL-60751 (same employee, plan and month, billed 76.22); the enrollment shows one DEN coverage at tier EC (rate 76.22), so the whole 76.22 is owed back.
- BL-60785 (R-01): Brightsmile Dental Mutual billed EM-3901 for DEN in 2025-09 at tier EE, premium 41.20, but EM-3901 is not in the employee list and has no enrollment, so the whole 41.20 is owed back.
- BL-60800 (R-04): Brightsmile Dental Mutual billed EM-3254 for DEN in 2025-09 at tier EC, premium 79.37, matching the enrolled tier EC, but the rate-table premium for DEN EC is 76.22, so 3.15 is owed back.
- BL-60808 (R-03;R-04): Brightsmile Dental Mutual billed EM-3117 for DEN in 2025-09 at tier EC, premium 76.22, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 121.54, so -45.32 is owed back (negative: billed too little).
- BL-60812 (R-03;R-04): Brightsmile Dental Mutual billed EM-3181 for DEN in 2025-09 at tier EE, premium 41.20, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 76.22, so -35.02 is owed back (negative: billed too little).
- BL-60815 (R-03;R-04): Brightsmile Dental Mutual billed EM-3150 for DEN in 2025-09 at tier EE, premium 41.20, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 121.54, so -80.34 is owed back (negative: billed too little).
- BL-60820 (R-03;R-04): Brightsmile Dental Mutual billed EM-3126 for DEN in 2025-09 at tier FAM, premium 121.54, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 41.20, so 80.34 is owed back.
- BL-60822 (R-03;R-04): Brightsmile Dental Mutual billed EM-3208 for DEN in 2025-09 at tier EE, premium 41.20, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 121.54, so -80.34 is owed back (negative: billed too little).
- BL-60848 (R-03;R-04): Brightsmile Dental Mutual billed EM-3217 for DEN in 2025-09 at tier EC, premium 76.22, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 121.54, so -45.32 is owed back (negative: billed too little).
- BL-60852 (R-04): Brightsmile Dental Mutual billed EM-3190 for DEN in 2025-09 at tier EC, premium 88.62, matching the enrolled tier EC, but the rate-table premium for DEN EC is 76.22, so 12.40 is owed back.
- BL-60862 (R-01): Lindenwood Health billed EM-3152 for MED-HDHP in 2025-09 at tier EC, premium 959.69, but the enrollment record shows MED-HDHP for EM-3152 only as EC from 2025-07-15 to 2025-08-01, which does not cover 2025-09, so the whole 959.69 is owed back.
- BL-60877 (R-01): Lindenwood Health billed EM-3182 for MED-HDHP in 2025-09 at tier FAM, premium 1530.31, but the enrollment record shows MED-HDHP for EM-3182 only as FAM from 2025-01-01 to 2025-07-06, which does not cover 2025-09, so the whole 1530.31 is owed back.
- BL-60878 (R-04): Lindenwood Health billed EM-3287 for MED-HDHP in 2025-09 at tier EC, premium 962.84, matching the enrolled tier EC, but the rate-table premium for MED-HDHP EC is 959.69, so 3.15 is owed back.
- BL-60887 (R-03;R-04): Lindenwood Health billed EM-3218 for MED-HDHP in 2025-09 at tier ES, premium 1063.44, but the enrollment shows tier EC (EC from 2025-05-18 to open (no end)) with a rate-table premium of 959.69, so 103.75 is owed back.
- BL-60909 (R-04): Lindenwood Health billed EM-3121 for MED-HDHP in 2025-09 at tier FAM, premium 1542.71, matching the enrolled tier FAM, but the rate-table premium for MED-HDHP FAM is 1530.31, so 12.40 is owed back.
- BL-60914 (R-01): Lindenwood Health billed EM-3283 for MED-HDHP in 2025-09 at tier ES, premium 1063.44, but the enrollment record shows MED-HDHP for EM-3283 only as ES from 2025-01-01 to 2025-08-12, which does not cover 2025-09, so the whole 1063.44 is owed back.
- BL-60923 (R-04): Lindenwood Health billed EM-3248 for MED-HDHP in 2025-09 at tier ES, premium 1066.59, matching the enrolled tier ES, but the rate-table premium for MED-HDHP ES is 1063.44, so 3.15 is owed back.
- BL-60940 (R-02): Lindenwood Health billed EM-3144 for MED-HDHP in 2025-09 at tier EC, premium 959.69, but this duplicates earlier line BL-60912 (same employee, plan and month, billed 959.69); the enrollment shows one MED-HDHP coverage at tier EC (rate 959.69), so the whole 959.69 is owed back.
- BL-60941 (R-03;R-04): Lindenwood Health billed EM-3276 for MED-HDHP in 2025-09 at tier EE, premium 518.75, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 959.69, so -440.94 is owed back (negative: billed too little).
- BL-60971 (R-01): Lindenwood Health billed EM-3186 for MED-PPO in 2025-09 at tier EE, premium 712.40, but the enrollment record shows MED-PPO for EM-3186 only as EE from 2025-01-01 to 2025-08-21, which does not cover 2025-09, so the whole 712.40 is owed back.
- BL-60984 (R-02): Lindenwood Health billed EM-3239 for MED-PPO in 2025-09 at tier ES, premium 1460.42, but this duplicates earlier line BL-60951 (same employee, plan and month, billed 1460.42); the enrollment shows one MED-PPO coverage at tier ES (rate 1460.42), so the whole 1460.42 is owed back.
- BL-60990 (R-03;R-04): Lindenwood Health billed EM-3255 for MED-PPO in 2025-09 at tier EC, premium 1317.94, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 712.40, so 605.54 is owed back.
- BL-60994 (R-03;R-04): Lindenwood Health billed EM-3179 for MED-PPO in 2025-09 at tier EE, premium 712.40, but the enrollment shows tier ES (ES from 2025-01-01 to 2025-11-27) with a rate-table premium of 1460.42, so -748.02 is owed back (negative: billed too little).
- BL-61000 (R-01): Lindenwood Health billed EM-3131 for MED-PPO in 2025-09 at tier EC, premium 1317.94, but the enrollment record shows MED-PPO for EM-3131 only as EC from 2025-01-01 to 2025-08-26, which does not cover 2025-09, so the whole 1317.94 is owed back.
- BL-61002 (R-03;R-04): Lindenwood Health billed EM-3101 for MED-PPO in 2025-09 at tier EC, premium 1317.94, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 2101.58, so -783.64 is owed back (negative: billed too little).
- BL-61006 (R-01): Lindenwood Health billed EM-3184 for MED-PPO in 2025-09 at tier ES, premium 1460.42, but the enrollment record shows MED-PPO for EM-3184 only as ES from 2025-06-14 to 2025-07-05, which does not cover 2025-09, so the whole 1460.42 is owed back.
- BL-61007 (R-02): Lindenwood Health billed EM-3176 for MED-PPO in 2025-09 at tier EC, premium 1317.94, but this duplicates earlier line BL-60963 (same employee, plan and month, billed 1317.94); the enrollment shows one MED-PPO coverage at tier EC (rate 1317.94), so the whole 1317.94 is owed back.
- BL-61015 (R-03;R-04): Lindenwood Health billed EM-3156 for MED-PPO in 2025-09 at tier FAM, premium 2101.58, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 712.40, so 1389.18 is owed back.
- BL-61020 (R-03;R-04): Clearview Vision Plan billed EM-3135 for VIS in 2025-09 at tier ES, premium 20.19, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 18.22, so 1.97 is owed back.
- BL-61031 (R-04): Clearview Vision Plan billed EM-3139 for VIS in 2025-09 at tier EC, premium 30.62, matching the enrolled tier EC, but the rate-table premium for VIS EC is 18.22, so 12.40 is owed back.
- BL-61047 (R-04): Clearview Vision Plan billed EM-3104 for VIS in 2025-09 at tier ES, premium 45.19, matching the enrolled tier ES, but the rate-table premium for VIS ES is 20.19, so 25.00 is owed back.
- BL-61087 (R-02): Clearview Vision Plan billed EM-3251 for VIS in 2025-09 at tier EC, premium 18.22, but this duplicates earlier line BL-61045 (same employee, plan and month, billed 18.22); the enrollment shows one VIS coverage at tier EC (rate 18.22), so the whole 18.22 is owed back.
- BL-61089 (R-03;R-04): Clearview Vision Plan billed EM-3140 for VIS in 2025-09 at tier EE, premium 9.85, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 18.22, so -8.37 is owed back (negative: billed too little).
- BL-61108 (R-02): Clearview Vision Plan billed EM-3161 for VIS in 2025-09 at tier EE, premium 9.85, but this duplicates earlier line BL-61041 (same employee, plan and month, billed 9.85); the enrollment shows one VIS coverage at tier EE (rate 9.85), so the whole 9.85 is owed back.
- BL-61112 (R-04): Clearview Vision Plan billed EM-3273 for VIS in 2025-09 at tier ES, premium 45.19, matching the enrolled tier ES, but the rate-table premium for VIS ES is 20.19, so 25.00 is owed back.
- BL-61120 (R-04): Clearview Vision Plan billed EM-3207 for VIS in 2025-09 at tier EC, premium 43.22, matching the enrolled tier EC, but the rate-table premium for VIS EC is 18.22, so 25.00 is owed back.
- BL-61122 (R-02): Clearview Vision Plan billed EM-3121 for VIS in 2025-09 at tier ES, premium 20.19, but this duplicates earlier line BL-61066 (same employee, plan and month, billed 20.19); the enrollment shows one VIS coverage at tier ES (rate 20.19), so the whole 20.19 is owed back.
- BL-61137 (R-03;R-04): Brightsmile Dental Mutual billed EM-3139 for DEN in 2025-10 at tier EE, premium 41.20, but the enrollment shows tier ES (ES from 2025-01-01 to open (no end)) with a rate-table premium of 84.46, so -43.26 is owed back (negative: billed too little).
- BL-61140 (R-03;R-04): Brightsmile Dental Mutual billed EM-3115 for DEN in 2025-10 at tier EC, premium 76.22, but the enrollment shows tier FAM (FAM from 2025-07-10 to open (no end)) with a rate-table premium of 121.54, so -45.32 is owed back (negative: billed too little).
- BL-61149 (R-03;R-04): Brightsmile Dental Mutual billed EM-3273 for DEN in 2025-10 at tier EE, premium 41.20, but the enrollment shows tier EC (EC from 2025-05-22 to open (no end)) with a rate-table premium of 76.22, so -35.02 is owed back (negative: billed too little).
- BL-61150 (R-04): Brightsmile Dental Mutual billed EM-3144 for DEN in 2025-10 at tier ES, premium 109.46, matching the enrolled tier ES, but the rate-table premium for DEN ES is 84.46, so 25.00 is owed back.
- BL-61154 (R-02): Brightsmile Dental Mutual billed EM-3132 for DEN in 2025-10 at tier FAM, premium 121.54, but this duplicates earlier line BL-61126 (same employee, plan and month, billed 121.54); the enrollment shows one DEN coverage at tier FAM (rate 121.54), so the whole 121.54 is owed back.
- BL-61155 (R-03;R-04): Brightsmile Dental Mutual billed EM-3213 for DEN in 2025-10 at tier EC, premium 76.22, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 41.20, so 35.02 is owed back.
- BL-61187 (R-03;R-04): Brightsmile Dental Mutual billed EM-3215 for DEN in 2025-10 at tier ES, premium 84.46, but the enrollment shows tier EE (EE from 2025-09-01 to open (no end)) with a rate-table premium of 41.20, so 43.26 is owed back.
- BL-61198 (R-03;R-04): Brightsmile Dental Mutual billed EM-3266 for DEN in 2025-10 at tier EC, premium 76.22, but the enrollment shows tier ES (ES from 2025-08-07 to open (no end)) with a rate-table premium of 84.46, so -8.24 is owed back (negative: billed too little).
- BL-61204 (R-04): Brightsmile Dental Mutual billed EM-3251 for DEN in 2025-10 at tier EE, premium 44.35, matching the enrolled tier EE, but the rate-table premium for DEN EE is 41.20, so 3.15 is owed back.
- BL-61214 (R-03;R-04): Brightsmile Dental Mutual billed EM-3185 for DEN in 2025-10 at tier EC, premium 76.22, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 121.54, so -45.32 is owed back (negative: billed too little).
- BL-61234 (R-03;R-04): Brightsmile Dental Mutual billed EM-3145 for DEN in 2025-10 at tier EC, premium 76.22, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 41.20, so 35.02 is owed back.
- BL-61235 (R-02): Brightsmile Dental Mutual billed EM-3204 for DEN in 2025-10 at tier EE, premium 41.20, but this duplicates earlier line BL-61166 (same employee, plan and month, billed 41.20); the enrollment shows one DEN coverage at tier EE (rate 41.20), so the whole 41.20 is owed back.
- BL-61243 (R-01): Brightsmile Dental Mutual billed EM-3904 for DEN in 2025-10 at tier EE, premium 41.20, but EM-3904 is not in the employee list and has no enrollment, so the whole 41.20 is owed back.
- BL-61269 (R-01): Lindenwood Health billed EM-3182 for MED-HDHP in 2025-10 at tier FAM, premium 1530.31, but the enrollment record shows MED-HDHP for EM-3182 only as FAM from 2025-01-01 to 2025-07-06, which does not cover 2025-10, so the whole 1530.31 is owed back.
- BL-61270 (R-03;R-04): Lindenwood Health billed EM-3119 for MED-HDHP in 2025-10 at tier EE, premium 518.75, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 1530.31, so -1011.56 is owed back (negative: billed too little).
- BL-61276 (R-03;R-04): Lindenwood Health billed EM-3249 for MED-HDHP in 2025-10 at tier EE, premium 518.75, but the enrollment shows tier FAM (FAM from 2025-07-03 to open (no end)) with a rate-table premium of 1530.31, so -1011.56 is owed back (negative: billed too little).
- BL-61278 (R-04): Lindenwood Health billed EM-3172 for MED-HDHP in 2025-10 at tier EE, premium 531.15, matching the enrolled tier EE, but the rate-table premium for MED-HDHP EE is 518.75, so 12.40 is owed back.
- BL-61290 (R-04): Lindenwood Health billed EM-3229 for MED-HDHP in 2025-10 at tier EE, premium 543.75, matching the enrolled tier EE, but the rate-table premium for MED-HDHP EE is 518.75, so 25.00 is owed back.
- BL-61294 (R-04): Lindenwood Health billed EM-3205 for MED-HDHP in 2025-10 at tier ES, premium 1088.44, matching the enrolled tier ES, but the rate-table premium for MED-HDHP ES is 1063.44, so 25.00 is owed back.
- BL-61316 (R-03;R-04): Lindenwood Health billed EM-3130 for MED-HDHP in 2025-10 at tier EC, premium 959.69, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 518.75, so 440.94 is owed back.
- BL-61326 (R-03;R-04): Lindenwood Health billed EM-3256 for MED-HDHP in 2025-10 at tier FAM, premium 1530.31, but the enrollment shows tier EE (EE from 2025-08-24 to open (no end)) with a rate-table premium of 518.75, so 1011.56 is owed back.
- BL-61328 (R-01): Lindenwood Health billed EM-3283 for MED-HDHP in 2025-10 at tier ES, premium 1063.44, but the enrollment record shows MED-HDHP for EM-3283 only as ES from 2025-01-01 to 2025-08-12, which does not cover 2025-10, so the whole 1063.44 is owed back.
- BL-61332 (R-02): Lindenwood Health billed EM-3262 for MED-HDHP in 2025-10 at tier ES, premium 1063.44, but this duplicates earlier line BL-61272 (same employee, plan and month, billed 1063.44); the enrollment shows one MED-HDHP coverage at tier ES (rate 1063.44), so the whole 1063.44 is owed back.
- BL-61337 (R-03;R-04): Lindenwood Health billed EM-3117 for MED-PPO in 2025-10 at tier EC, premium 1317.94, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 2101.58, so -783.64 is owed back (negative: billed too little).
- BL-61349 (R-01): Lindenwood Health billed EM-3239 for MED-PPO in 2025-10 at tier ES, premium 1460.42, but the enrollment record shows MED-PPO for EM-3239 only as ES from 2025-01-01 to 2025-09-08, which does not cover 2025-10, so the whole 1460.42 is owed back.
- BL-61350 (R-01): Lindenwood Health billed EM-3161 for MED-PPO in 2025-10 at tier EC, premium 1317.94, but the enrollment record shows MED-PPO for EM-3161 only as EC from 2025-01-01 to 2025-09-05, which does not cover 2025-10, so the whole 1317.94 is owed back.
- BL-61353 (R-01): Lindenwood Health billed EM-3900 for MED-PPO in 2025-10 at tier EE, premium 712.40, but EM-3900 is not in the employee list and has no enrollment, so the whole 712.40 is owed back.
- BL-61359 (R-04): Lindenwood Health billed EM-3288 for MED-PPO in 2025-10 at tier ES, premium 1463.57, matching the enrolled tier ES, but the rate-table premium for MED-PPO ES is 1460.42, so 3.15 is owed back.
- BL-61367 (R-02): Lindenwood Health billed EM-3198 for MED-PPO in 2025-10 at tier EC, premium 1317.94, but this duplicates earlier line BL-61341 (same employee, plan and month, billed 1317.94); the enrollment shows one MED-PPO coverage at tier EC (rate 1317.94), so the whole 1317.94 is owed back.
- BL-61376 (R-01): Lindenwood Health billed EM-3186 for MED-PPO in 2025-10 at tier EE, premium 712.40, but the enrollment record shows MED-PPO for EM-3186 only as EE from 2025-01-01 to 2025-08-21, which does not cover 2025-10, so the whole 712.40 is owed back.
- BL-61377 (R-02): Lindenwood Health billed EM-3175 for MED-PPO in 2025-10 at tier FAM, premium 2101.58, but this duplicates earlier line BL-61365 (same employee, plan and month, billed 2101.58); the enrollment shows one MED-PPO coverage at tier FAM (rate 2101.58), so the whole 2101.58 is owed back.
- BL-61384 (R-03;R-04): Lindenwood Health billed EM-3193 for MED-PPO in 2025-10 at tier EC, premium 1317.94, but the enrollment shows tier ES (ES from 2025-01-01 to open (no end)) with a rate-table premium of 1460.42, so -142.48 is owed back (negative: billed too little).
- BL-61392 (R-04): Lindenwood Health billed EM-3279 for MED-PPO in 2025-10 at tier ES, premium 1472.82, matching the enrolled tier ES, but the rate-table premium for MED-PPO ES is 1460.42, so 12.40 is owed back.
- BL-61393 (R-01): Lindenwood Health billed EM-3247 for MED-PPO in 2025-10 at tier EC, premium 1317.94, but the enrollment record shows MED-PPO for EM-3247 only as EC from 2025-01-01 to 2025-09-27, which does not cover 2025-10, so the whole 1317.94 is owed back.
- BL-61395 (R-03;R-04): Lindenwood Health billed EM-3147 for MED-PPO in 2025-10 at tier EC, premium 1317.94, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 2101.58, so -783.64 is owed back (negative: billed too little).
- BL-61397 (R-02): Lindenwood Health billed EM-3158 for MED-PPO in 2025-10 at tier FAM, premium 2101.58, but this duplicates earlier line BL-61380 (same employee, plan and month, billed 2101.58); the enrollment shows one MED-PPO coverage at tier FAM (rate 2101.58), so the whole 2101.58 is owed back.
- BL-61404 (R-01): Lindenwood Health billed EM-3118 for MED-PPO in 2025-10 at tier FAM, premium 2101.58, but the enrollment record shows MED-PPO for EM-3118 only as FAM from 2025-01-01 to 2025-09-18, which does not cover 2025-10, so the whole 2101.58 is owed back.
- BL-61415 (R-03;R-04): Clearview Vision Plan billed EM-3224 for VIS in 2025-10 at tier EE, premium 9.85, but the enrollment shows tier ES (ES from 2025-01-01 to 2025-11-12) with a rate-table premium of 20.19, so -10.34 is owed back (negative: billed too little).
- BL-61428 (R-04): Clearview Vision Plan billed EM-3289 for VIS in 2025-10 at tier ES, premium 32.59, matching the enrolled tier ES, but the rate-table premium for VIS ES is 20.19, so 12.40 is owed back.
- BL-61436 (R-03;R-04): Clearview Vision Plan billed EM-3197 for VIS in 2025-10 at tier EC, premium 18.22, but the enrollment shows tier EE (EE from 2025-05-23 to open (no end)) with a rate-table premium of 9.85, so 8.37 is owed back.
- BL-61462 (R-04): Clearview Vision Plan billed EM-3240 for VIS in 2025-10 at tier EC, premium 30.62, matching the enrolled tier EC, but the rate-table premium for VIS EC is 18.22, so 12.40 is owed back.
- BL-61496 (R-03;R-04): Clearview Vision Plan billed EM-3287 for VIS in 2025-10 at tier EC, premium 18.22, but the enrollment shows tier FAM (FAM from 2025-08-20 to open (no end)) with a rate-table premium of 29.06, so -10.84 is owed back (negative: billed too little).
- BL-61498 (R-02): Clearview Vision Plan billed EM-3117 for VIS in 2025-10 at tier EE, premium 9.85, but this duplicates earlier line BL-61456 (same employee, plan and month, billed 9.85); the enrollment shows one VIS coverage at tier EE (rate 9.85), so the whole 9.85 is owed back.
- BL-61522 (R-03;R-04): Brightsmile Dental Mutual billed EM-3200 for DEN in 2025-11 at tier EC, premium 76.22, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 121.54, so -45.32 is owed back (negative: billed too little).
- BL-61577 (R-04): Brightsmile Dental Mutual billed EM-3190 for DEN in 2025-11 at tier EC, premium 79.37, matching the enrolled tier EC, but the rate-table premium for DEN EC is 76.22, so 3.15 is owed back.
- BL-61602 (R-04): Brightsmile Dental Mutual billed EM-3156 for DEN in 2025-11 at tier FAM, premium 124.69, matching the enrolled tier FAM, but the rate-table premium for DEN FAM is 121.54, so 3.15 is owed back.
- BL-61608 (R-03;R-04): Brightsmile Dental Mutual billed EM-3236 for DEN in 2025-11 at tier FAM, premium 121.54, but the enrollment shows tier ES (ES from 2025-08-01 to open (no end)) with a rate-table premium of 84.46, so 37.08 is owed back.
- BL-61618 (R-04): Brightsmile Dental Mutual billed EM-3255 for DEN in 2025-11 at tier FAM, premium 133.94, matching the enrolled tier FAM, but the rate-table premium for DEN FAM is 121.54, so 12.40 is owed back.
- BL-61626 (R-03;R-04): Brightsmile Dental Mutual billed EM-3207 for DEN in 2025-11 at tier EE, premium 41.20, but the enrollment shows tier ES (ES from 2025-01-01 to open (no end)) with a rate-table premium of 84.46, so -43.26 is owed back (negative: billed too little).
- BL-61638 (R-03;R-04): Lindenwood Health billed EM-3242 for MED-HDHP in 2025-11 at tier FAM, premium 1530.31, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 518.75, so 1011.56 is owed back.
- BL-61648 (R-02): Lindenwood Health billed EM-3242 for MED-HDHP in 2025-11 at tier FAM, premium 1530.31, but this duplicates earlier line BL-61638 (same employee, plan and month, billed 1530.31); the enrollment shows one MED-HDHP coverage at tier EE (rate 518.75), so the whole 1530.31 is owed back.
- BL-61654 (R-04): Lindenwood Health billed EM-3229 for MED-HDHP in 2025-11 at tier EE, premium 543.75, matching the enrolled tier EE, but the rate-table premium for MED-HDHP EE is 518.75, so 25.00 is owed back.
- BL-61672 (R-04): Lindenwood Health billed EM-3122 for MED-HDHP in 2025-11 at tier EE, premium 543.75, matching the enrolled tier EE, but the rate-table premium for MED-HDHP EE is 518.75, so 25.00 is owed back.
- BL-61675 (R-01): Lindenwood Health billed EM-3251 for MED-HDHP in 2025-11 at tier ES, premium 1063.44, but the enrollment record shows MED-HDHP for EM-3251 only as ES from 2025-01-01 to 2025-10-05, which does not cover 2025-11, so the whole 1063.44 is owed back.
- BL-61678 (R-03;R-04): Lindenwood Health billed EM-3259 for MED-HDHP in 2025-11 at tier EE, premium 518.75, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 959.69, so -440.94 is owed back (negative: billed too little).
- BL-61688 (R-01): Lindenwood Health billed EM-3103 for MED-HDHP in 2025-11 at tier EE, premium 518.75, but the enrollment record shows MED-HDHP for EM-3103 only as EE from 2025-08-23 to 2025-10-01, which does not cover 2025-11, so the whole 518.75 is owed back.
- BL-61695 (R-04): Lindenwood Health billed EM-3289 for MED-HDHP in 2025-11 at tier FAM, premium 1533.46, matching the enrolled tier FAM, but the rate-table premium for MED-HDHP FAM is 1530.31, so 3.15 is owed back.
- BL-61696 (R-02): Lindenwood Health billed EM-3165 for MED-HDHP in 2025-11 at tier EC, premium 959.69, but this duplicates earlier line BL-61684 (same employee, plan and month, billed 959.69); the enrollment shows one MED-HDHP coverage at tier EC (rate 959.69), so the whole 959.69 is owed back.
- BL-61700 (R-01): Lindenwood Health billed EM-3283 for MED-HDHP in 2025-11 at tier ES, premium 1063.44, but the enrollment record shows MED-HDHP for EM-3283 only as ES from 2025-01-01 to 2025-08-12, which does not cover 2025-11, so the whole 1063.44 is owed back.
- BL-61712 (R-02): Lindenwood Health billed EM-3260 for MED-HDHP in 2025-11 at tier ES, premium 1063.44, but this duplicates earlier line BL-61642 (same employee, plan and month, billed 1063.44); the enrollment shows one MED-HDHP coverage at tier ES (rate 1063.44), so the whole 1063.44 is owed back.
- BL-61720 (R-04): Lindenwood Health billed EM-3265 for MED-HDHP in 2025-11 at tier FAM, premium 1542.71, matching the enrolled tier FAM, but the rate-table premium for MED-HDHP FAM is 1530.31, so 12.40 is owed back.
- BL-61730 (R-03;R-04): Lindenwood Health billed EM-3244 for MED-PPO in 2025-11 at tier ES, premium 1460.42, but the enrollment shows tier EE (EE from 2025-09-24 to open (no end)) with a rate-table premium of 712.40, so 748.02 is owed back.
- BL-61736 (R-04): Lindenwood Health billed EM-3279 for MED-PPO in 2025-11 at tier ES, premium 1485.42, matching the enrolled tier ES, but the rate-table premium for MED-PPO ES is 1460.42, so 25.00 is owed back.
- BL-61737 (R-01): Lindenwood Health billed EM-3125 for MED-PPO in 2025-11 at tier ES, premium 1460.42, but the enrollment record shows MED-PPO for EM-3125 only as ES from 2025-01-01 to 2025-10-13, which does not cover 2025-11, so the whole 1460.42 is owed back.
- BL-61748 (R-03;R-04): Lindenwood Health billed EM-3288 for MED-PPO in 2025-11 at tier FAM, premium 2101.58, but the enrollment shows tier ES (ES from 2025-01-01 to open (no end)) with a rate-table premium of 1460.42, so 641.16 is owed back.
- BL-61753 (R-03;R-04): Lindenwood Health billed EM-3149 for MED-PPO in 2025-11 at tier EE, premium 712.40, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 2101.58, so -1389.18 is owed back (negative: billed too little).
- BL-61758 (R-01): Lindenwood Health billed EM-3161 for MED-PPO in 2025-11 at tier EC, premium 1317.94, but the enrollment record shows MED-PPO for EM-3161 only as EC from 2025-01-01 to 2025-09-05, which does not cover 2025-11, so the whole 1317.94 is owed back.
- BL-61760 (R-01): Lindenwood Health billed EM-3175 for MED-PPO in 2025-11 at tier FAM, premium 2101.58, but the enrollment record shows MED-PPO for EM-3175 only as FAM from 2025-01-01 to 2025-10-18, which does not cover 2025-11, so the whole 2101.58 is owed back.
- BL-61763 (R-04): Lindenwood Health billed EM-3202 for MED-PPO in 2025-11 at tier EC, premium 1321.09, matching the enrolled tier EC, but the rate-table premium for MED-PPO EC is 1317.94, so 3.15 is owed back.
- BL-61771 (R-01): Lindenwood Health billed EM-3118 for MED-PPO in 2025-11 at tier FAM, premium 2101.58, but the enrollment record shows MED-PPO for EM-3118 only as FAM from 2025-01-01 to 2025-09-18, which does not cover 2025-11, so the whole 2101.58 is owed back.
- BL-61773 (R-04): Lindenwood Health billed EM-3141 for MED-PPO in 2025-11 at tier EC, premium 1330.34, matching the enrolled tier EC, but the rate-table premium for MED-PPO EC is 1317.94, so 12.40 is owed back.
- BL-61784 (R-04): Lindenwood Health billed EM-3138 for MED-PPO in 2025-11 at tier EC, premium 1342.94, matching the enrolled tier EC, but the rate-table premium for MED-PPO EC is 1317.94, so 25.00 is owed back.
- BL-61785 (R-04): Lindenwood Health billed EM-3115 for MED-PPO in 2025-11 at tier ES, premium 1472.82, matching the enrolled tier ES, but the rate-table premium for MED-PPO ES is 1460.42, so 12.40 is owed back.
- BL-61787 (R-03;R-04): Lindenwood Health billed EM-3223 for MED-PPO in 2025-11 at tier EC, premium 1317.94, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 2101.58, so -783.64 is owed back (negative: billed too little).
- BL-61823 (R-03;R-04): Clearview Vision Plan billed EM-3222 for VIS in 2025-11 at tier ES, premium 20.19, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 29.06, so -8.87 is owed back (negative: billed too little).
- BL-61847 (R-03;R-04): Clearview Vision Plan billed EM-3254 for VIS in 2025-11 at tier EE, premium 9.85, but the enrollment shows tier FAM (FAM from 2025-01-16 to open (no end)) with a rate-table premium of 29.06, so -19.21 is owed back (negative: billed too little).
- BL-61855 (R-03;R-04): Clearview Vision Plan billed EM-3258 for VIS in 2025-11 at tier ES, premium 20.19, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 18.22, so 1.97 is owed back.
- BL-61881 (R-02): Clearview Vision Plan billed EM-3154 for VIS in 2025-11 at tier EC, premium 18.22, but this duplicates earlier line BL-61835 (same employee, plan and month, billed 18.22); the enrollment shows one VIS coverage at tier EC (rate 18.22), so the whole 18.22 is owed back.
- BL-61888 (R-03;R-04): Clearview Vision Plan billed EM-3146 for VIS in 2025-11 at tier FAM, premium 29.06, but the enrollment shows tier EE (EE from 2025-02-02 to open (no end)) with a rate-table premium of 9.85, so 19.21 is owed back.
- BL-61894 (R-02): Clearview Vision Plan billed EM-3192 for VIS in 2025-11 at tier FAM, premium 29.06, but this duplicates earlier line BL-61830 (same employee, plan and month, billed 29.06); the enrollment shows one VIS coverage at tier FAM (rate 29.06), so the whole 29.06 is owed back.
- BL-61896 (R-02): Clearview Vision Plan billed EM-3193 for VIS in 2025-11 at tier EC, premium 18.22, but this duplicates earlier line BL-61856 (same employee, plan and month, billed 18.22); the enrollment shows one VIS coverage at tier EC (rate 18.22), so the whole 18.22 is owed back.
- BL-61904 (R-03;R-04): Brightsmile Dental Mutual billed EM-3221 for DEN in 2025-12 at tier EC, premium 76.22, but the enrollment shows tier ES (ES from 2025-10-01 to open (no end)) with a rate-table premium of 84.46, so -8.24 is owed back (negative: billed too little).
- BL-61915 (R-03;R-04): Brightsmile Dental Mutual billed EM-3240 for DEN in 2025-12 at tier FAM, premium 121.54, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 76.22, so 45.32 is owed back.
- BL-61921 (R-03;R-04): Brightsmile Dental Mutual billed EM-3148 for DEN in 2025-12 at tier FAM, premium 121.54, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 41.20, so 80.34 is owed back.
- BL-61925 (R-03;R-04): Brightsmile Dental Mutual billed EM-3129 for DEN in 2025-12 at tier EE, premium 41.20, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 76.22, so -35.02 is owed back (negative: billed too little).
- BL-61985 (R-04): Brightsmile Dental Mutual billed EM-3200 for DEN in 2025-12 at tier FAM, premium 146.54, matching the enrolled tier FAM, but the rate-table premium for DEN FAM is 121.54, so 25.00 is owed back.
- BL-61997 (R-04): Brightsmile Dental Mutual billed EM-3144 for DEN in 2025-12 at tier ES, premium 109.46, matching the enrolled tier ES, but the rate-table premium for DEN ES is 84.46, so 25.00 is owed back.
- BL-62005 (R-04): Brightsmile Dental Mutual billed EM-3191 for DEN in 2025-12 at tier ES, premium 87.61, matching the enrolled tier ES, but the rate-table premium for DEN ES is 84.46, so 3.15 is owed back.
- BL-62045 (R-01): Lindenwood Health billed EM-3103 for MED-HDHP in 2025-12 at tier EE, premium 518.75, but the enrollment record shows MED-HDHP for EM-3103 only as EE from 2025-08-23 to 2025-10-01, which does not cover 2025-12, so the whole 518.75 is owed back.
- BL-62054 (R-04): Lindenwood Health billed EM-3222 for MED-HDHP in 2025-12 at tier EE, premium 531.15, matching the enrolled tier EE, but the rate-table premium for MED-HDHP EE is 518.75, so 12.40 is owed back.
- BL-62058 (R-01): Lindenwood Health billed EM-3251 for MED-HDHP in 2025-12 at tier ES, premium 1063.44, but the enrollment record shows MED-HDHP for EM-3251 only as ES from 2025-01-01 to 2025-10-05, which does not cover 2025-12, so the whole 1063.44 is owed back.
- BL-62064 (R-04): Lindenwood Health billed EM-3129 for MED-HDHP in 2025-12 at tier EC, premium 984.69, matching the enrolled tier EC, but the rate-table premium for MED-HDHP EC is 959.69, so 25.00 is owed back.
- BL-62089 (R-04): Lindenwood Health billed EM-3119 for MED-HDHP in 2025-12 at tier FAM, premium 1542.71, matching the enrolled tier FAM, but the rate-table premium for MED-HDHP FAM is 1530.31, so 12.40 is owed back.
- BL-62111 (R-02): Lindenwood Health billed EM-3276 for MED-HDHP in 2025-12 at tier EC, premium 959.69, but this duplicates earlier line BL-62057 (same employee, plan and month, billed 959.69); the enrollment shows one MED-HDHP coverage at tier EC (rate 959.69), so the whole 959.69 is owed back.
- BL-62132 (R-04): Lindenwood Health billed EM-3150 for MED-PPO in 2025-12 at tier EC, premium 1321.09, matching the enrolled tier EC, but the rate-table premium for MED-PPO EC is 1317.94, so 3.15 is owed back.
- BL-62142 (R-03;R-04): Lindenwood Health billed EM-3111 for MED-PPO in 2025-12 at tier EE, premium 712.40, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 1317.94, so -605.54 is owed back (negative: billed too little).
- BL-62149 (R-04): Lindenwood Health billed EM-3167 for MED-PPO in 2025-12 at tier EE, premium 724.80, matching the enrolled tier EE, but the rate-table premium for MED-PPO EE is 712.40, so 12.40 is owed back.
- BL-62153 (R-03;R-04): Lindenwood Health billed EM-3187 for MED-PPO in 2025-12 at tier EC, premium 1317.94, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 2101.58, so -783.64 is owed back (negative: billed too little).
- BL-62155 (R-01): Lindenwood Health billed EM-3125 for MED-PPO in 2025-12 at tier ES, premium 1460.42, but the enrollment record shows MED-PPO for EM-3125 only as ES from 2025-01-01 to 2025-10-13, which does not cover 2025-12, so the whole 1460.42 is owed back.
- BL-62159 (R-02): Lindenwood Health billed EM-3201 for MED-PPO in 2025-12 at tier EE, premium 712.40, but this duplicates earlier line BL-62143 (same employee, plan and month, billed 712.40); the enrollment shows one MED-PPO coverage at tier EE (rate 712.40), so the whole 712.40 is owed back.
- BL-62163 (R-02): Lindenwood Health billed EM-3120 for MED-PPO in 2025-12 at tier EC, premium 1317.94, but this duplicates earlier line BL-62158 (same employee, plan and month, billed 1317.94); the enrollment shows one MED-PPO coverage at tier EC (rate 1317.94), so the whole 1317.94 is owed back.
- BL-62165 (R-03;R-04): Lindenwood Health billed EM-3164 for MED-PPO in 2025-12 at tier ES, premium 1460.42, but the enrollment shows tier EC (EC from 2025-01-01 to open (no end)) with a rate-table premium of 1317.94, so 142.48 is owed back.
- BL-62169 (R-02): Lindenwood Health billed EM-3123 for MED-PPO in 2025-12 at tier EE, premium 712.40, but this duplicates earlier line BL-62146 (same employee, plan and month, billed 712.40); the enrollment shows one MED-PPO coverage at tier EE (rate 712.40), so the whole 712.40 is owed back.
- BL-62171 (R-01): Lindenwood Health billed EM-3179 for MED-PPO in 2025-12 at tier ES, premium 1460.42, but the enrollment record shows MED-PPO for EM-3179 only as ES from 2025-01-01 to 2025-11-27, which does not cover 2025-12, so the whole 1460.42 is owed back.
- BL-62173 (R-01): Lindenwood Health billed EM-3224 for MED-PPO in 2025-12 at tier EC, premium 1317.94, but the enrollment record shows MED-PPO for EM-3224 only as EC from 2025-01-01 to 2025-11-12, which does not cover 2025-12, so the whole 1317.94 is owed back.
- BL-62195 (R-04): Clearview Vision Plan billed EM-3263 for VIS in 2025-12 at tier EC, premium 30.62, matching the enrolled tier EC, but the rate-table premium for VIS EC is 18.22, so 12.40 is owed back.
- BL-62203 (R-03;R-04): Clearview Vision Plan billed EM-3233 for VIS in 2025-12 at tier ES, premium 20.19, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 9.85, so 10.34 is owed back.
- BL-62206 (R-02): Clearview Vision Plan billed EM-3244 for VIS in 2025-12 at tier ES, premium 20.19, but this duplicates earlier line BL-62205 (same employee, plan and month, billed 20.19); the enrollment shows one VIS coverage at tier ES (rate 20.19), so the whole 20.19 is owed back.
- BL-62218 (R-03;R-04): Clearview Vision Plan billed EM-3237 for VIS in 2025-12 at tier ES, premium 20.19, but the enrollment shows tier EC (EC from 2025-09-19 to open (no end)) with a rate-table premium of 18.22, so 1.97 is owed back.
- BL-62225 (R-04): Clearview Vision Plan billed EM-3139 for VIS in 2025-12 at tier EC, premium 21.37, matching the enrolled tier EC, but the rate-table premium for VIS EC is 18.22, so 3.15 is owed back.
- BL-62231 (R-04): Clearview Vision Plan billed EM-3267 for VIS in 2025-12 at tier EC, premium 43.22, matching the enrolled tier EC, but the rate-table premium for VIS EC is 18.22, so 25.00 is owed back.
- BL-62239 (R-03;R-04): Clearview Vision Plan billed EM-3122 for VIS in 2025-12 at tier ES, premium 20.19, but the enrollment shows tier EE (EE from 2025-08-26 to open (no end)) with a rate-table premium of 9.85, so 10.34 is owed back.
- BL-62256 (R-03;R-04): Clearview Vision Plan billed EM-3117 for VIS in 2025-12 at tier ES, premium 20.19, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 9.85, so 10.34 is owed back.
- BL-62266 (R-04): Clearview Vision Plan billed EM-3121 for VIS in 2025-12 at tier ES, premium 23.34, matching the enrolled tier ES, but the rate-table premium for VIS ES is 20.19, so 3.15 is owed back.
- BL-62269 (R-02): Clearview Vision Plan billed EM-3140 for VIS in 2025-12 at tier EC, premium 18.22, but this duplicates earlier line BL-62187 (same employee, plan and month, billed 18.22); the enrollment shows one VIS coverage at tier EC (rate 18.22), so the whole 18.22 is owed back.
- BL-62274 (R-03;R-04): Clearview Vision Plan billed EM-3290 for VIS in 2025-12 at tier EE, premium 9.85, but the enrollment shows tier FAM (FAM from 2025-01-01 to open (no end)) with a rate-table premium of 29.06, so -19.21 is owed back (negative: billed too little).
- BL-62275 (R-03;R-04): Clearview Vision Plan billed EM-3210 for VIS in 2025-12 at tier ES, premium 20.19, but the enrollment shows tier EE (EE from 2025-01-01 to open (no end)) with a rate-table premium of 9.85, so 10.34 is owed back.
- BL-62279 (R-02): Clearview Vision Plan billed EM-3289 for VIS in 2025-12 at tier ES, premium 20.19, but this duplicates earlier line BL-62276 (same employee, plan and month, billed 20.19); the enrollment shows one VIS coverage at tier ES (rate 20.19), so the whole 20.19 is owed back.

### Not billed lines (R-05)

- R-05 EM-3117 DEN 2025-07: Brightsmile Dental Mutual billed no DEN line for EM-3117 in 2025-07, but the enrollment shows DEN coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 121.54 is missing (coverage the carrier may not be providing).
- R-05 EM-3176 DEN 2025-07: Brightsmile Dental Mutual billed no DEN line for EM-3176 in 2025-07, but the enrollment shows DEN coverage EE from 2025-07-05 to open (no end), so a tier EE line with an expected premium of 41.20 is missing (coverage the carrier may not be providing).
- R-05 EM-3181 DEN 2025-07: Brightsmile Dental Mutual billed no DEN line for EM-3181 in 2025-07, but the enrollment shows DEN coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3195 DEN 2025-07: Brightsmile Dental Mutual billed no DEN line for EM-3195 in 2025-07, but the enrollment shows DEN coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 41.20 is missing (coverage the carrier may not be providing).
- R-05 EM-3217 DEN 2025-07: Brightsmile Dental Mutual billed no DEN line for EM-3217 in 2025-07, but the enrollment shows DEN coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 121.54 is missing (coverage the carrier may not be providing).
- R-05 EM-3205 MED-HDHP 2025-07: Lindenwood Health billed no MED-HDHP line for EM-3205 in 2025-07, but the enrollment shows MED-HDHP coverage EC from 2025-01-01 to 2025-07-31, so a tier EC line with an expected premium of 959.69 is missing (coverage the carrier may not be providing).
- R-05 EM-3246 MED-HDHP 2025-07: Lindenwood Health billed no MED-HDHP line for EM-3246 in 2025-07, but the enrollment shows MED-HDHP coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 959.69 is missing (coverage the carrier may not be providing).
- R-05 EM-3254 MED-HDHP 2025-07: Lindenwood Health billed no MED-HDHP line for EM-3254 in 2025-07, but the enrollment shows MED-HDHP coverage EE from 2025-01-16 to open (no end), so a tier EE line with an expected premium of 518.75 is missing (coverage the carrier may not be providing).
- R-05 EM-3274 MED-HDHP 2025-07: Lindenwood Health billed no MED-HDHP line for EM-3274 in 2025-07, but the enrollment shows MED-HDHP coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 1063.44 is missing (coverage the carrier may not be providing).
- R-05 EM-3219 MED-PPO 2025-07: Lindenwood Health billed no MED-PPO line for EM-3219 in 2025-07, but the enrollment shows MED-PPO coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 1317.94 is missing (coverage the carrier may not be providing).
- R-05 EM-3225 VIS 2025-07: Clearview Vision Plan billed no VIS line for EM-3225 in 2025-07, but the enrollment shows VIS coverage FAM from 2025-05-07 to open (no end), so a tier FAM line with an expected premium of 29.06 is missing (coverage the carrier may not be providing).
- R-05 EM-3114 DEN 2025-08: Brightsmile Dental Mutual billed no DEN line for EM-3114 in 2025-08, but the enrollment shows DEN coverage EC from 2025-01-01 to 2025-10-31, so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3123 DEN 2025-08: Brightsmile Dental Mutual billed no DEN line for EM-3123 in 2025-08, but the enrollment shows DEN coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 41.20 is missing (coverage the carrier may not be providing).
- R-05 EM-3131 DEN 2025-08: Brightsmile Dental Mutual billed no DEN line for EM-3131 in 2025-08, but the enrollment shows DEN coverage EC from 2025-01-01 to 2025-08-26, so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3196 DEN 2025-08: Brightsmile Dental Mutual billed no DEN line for EM-3196 in 2025-08, but the enrollment shows DEN coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 84.46 is missing (coverage the carrier may not be providing).
- R-05 EM-3223 DEN 2025-08: Brightsmile Dental Mutual billed no DEN line for EM-3223 in 2025-08, but the enrollment shows DEN coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 41.20 is missing (coverage the carrier may not be providing).
- R-05 EM-3240 DEN 2025-08: Brightsmile Dental Mutual billed no DEN line for EM-3240 in 2025-08, but the enrollment shows DEN coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3273 DEN 2025-08: Brightsmile Dental Mutual billed no DEN line for EM-3273 in 2025-08, but the enrollment shows DEN coverage EC from 2025-05-22 to open (no end), so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3279 DEN 2025-08: Brightsmile Dental Mutual billed no DEN line for EM-3279 in 2025-08, but the enrollment shows DEN coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3151 MED-HDHP 2025-08: Lindenwood Health billed no MED-HDHP line for EM-3151 in 2025-08, but the enrollment shows MED-HDHP coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 959.69 is missing (coverage the carrier may not be providing).
- R-05 EM-3113 MED-PPO 2025-08: Lindenwood Health billed no MED-PPO line for EM-3113 in 2025-08, but the enrollment shows MED-PPO coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 712.40 is missing (coverage the carrier may not be providing).
- R-05 EM-3126 MED-PPO 2025-08: Lindenwood Health billed no MED-PPO line for EM-3126 in 2025-08, but the enrollment shows MED-PPO coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 712.40 is missing (coverage the carrier may not be providing).
- R-05 EM-3234 MED-PPO 2025-08: Lindenwood Health billed no MED-PPO line for EM-3234 in 2025-08, but the enrollment shows MED-PPO coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 2101.58 is missing (coverage the carrier may not be providing).
- R-05 EM-3115 VIS 2025-08: Clearview Vision Plan billed no VIS line for EM-3115 in 2025-08, but the enrollment shows VIS coverage ES from 2025-07-10 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3166 VIS 2025-08: Clearview Vision Plan billed no VIS line for EM-3166 in 2025-08, but the enrollment shows VIS coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 29.06 is missing (coverage the carrier may not be providing).
- R-05 EM-3172 VIS 2025-08: Clearview Vision Plan billed no VIS line for EM-3172 in 2025-08, but the enrollment shows VIS coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3193 VIS 2025-08: Clearview Vision Plan billed no VIS line for EM-3193 in 2025-08, but the enrollment shows VIS coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 18.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3233 VIS 2025-08: Clearview Vision Plan billed no VIS line for EM-3233 in 2025-08, but the enrollment shows VIS coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 9.85 is missing (coverage the carrier may not be providing).
- R-05 EM-3128 DEN 2025-09: Brightsmile Dental Mutual billed no DEN line for EM-3128 in 2025-09, but the enrollment shows DEN coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3202 DEN 2025-09: Brightsmile Dental Mutual billed no DEN line for EM-3202 in 2025-09, but the enrollment shows DEN coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 84.46 is missing (coverage the carrier may not be providing).
- R-05 EM-3139 MED-HDHP 2025-09: Lindenwood Health billed no MED-HDHP line for EM-3139 in 2025-09, but the enrollment shows MED-HDHP coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 518.75 is missing (coverage the carrier may not be providing).
- R-05 EM-3191 MED-HDHP 2025-09: Lindenwood Health billed no MED-HDHP line for EM-3191 in 2025-09, but the enrollment shows MED-HDHP coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 1530.31 is missing (coverage the carrier may not be providing).
- R-05 EM-3106 MED-PPO 2025-09: Lindenwood Health billed no MED-PPO line for EM-3106 in 2025-09, but the enrollment shows MED-PPO coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 712.40 is missing (coverage the carrier may not be providing).
- R-05 EM-3111 MED-PPO 2025-09: Lindenwood Health billed no MED-PPO line for EM-3111 in 2025-09, but the enrollment shows MED-PPO coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 1317.94 is missing (coverage the carrier may not be providing).
- R-05 EM-3116 MED-PPO 2025-09: Lindenwood Health billed no MED-PPO line for EM-3116 in 2025-09, but the enrollment shows MED-PPO coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 1460.42 is missing (coverage the carrier may not be providing).
- R-05 EM-3117 MED-PPO 2025-09: Lindenwood Health billed no MED-PPO line for EM-3117 in 2025-09, but the enrollment shows MED-PPO coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 2101.58 is missing (coverage the carrier may not be providing).
- R-05 EM-3136 MED-PPO 2025-09: Lindenwood Health billed no MED-PPO line for EM-3136 in 2025-09, but the enrollment shows MED-PPO coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 2101.58 is missing (coverage the carrier may not be providing).
- R-05 EM-3157 MED-PPO 2025-09: Lindenwood Health billed no MED-PPO line for EM-3157 in 2025-09, but the enrollment shows MED-PPO coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 1460.42 is missing (coverage the carrier may not be providing).
- R-05 EM-3167 MED-PPO 2025-09: Lindenwood Health billed no MED-PPO line for EM-3167 in 2025-09, but the enrollment shows MED-PPO coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 712.40 is missing (coverage the carrier may not be providing).
- R-05 EM-3211 MED-PPO 2025-09: Lindenwood Health billed no MED-PPO line for EM-3211 in 2025-09, but the enrollment shows MED-PPO coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 2101.58 is missing (coverage the carrier may not be providing).
- R-05 EM-3148 VIS 2025-09: Clearview Vision Plan billed no VIS line for EM-3148 in 2025-09, but the enrollment shows VIS coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3215 VIS 2025-09: Clearview Vision Plan billed no VIS line for EM-3215 in 2025-09, but the enrollment shows VIS coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 29.06 is missing (coverage the carrier may not be providing).
- R-05 EM-3218 VIS 2025-09: Clearview Vision Plan billed no VIS line for EM-3218 in 2025-09, but the enrollment shows VIS coverage ES from 2025-05-18 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3254 VIS 2025-09: Clearview Vision Plan billed no VIS line for EM-3254 in 2025-09, but the enrollment shows VIS coverage FAM from 2025-01-16 to open (no end), so a tier FAM line with an expected premium of 29.06 is missing (coverage the carrier may not be providing).
- R-05 EM-3286 VIS 2025-09: Clearview Vision Plan billed no VIS line for EM-3286 in 2025-09, but the enrollment shows VIS coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 9.85 is missing (coverage the carrier may not be providing).
- R-05 EM-3106 DEN 2025-10: Brightsmile Dental Mutual billed no DEN line for EM-3106 in 2025-10, but the enrollment shows DEN coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 121.54 is missing (coverage the carrier may not be providing).
- R-05 EM-3173 DEN 2025-10: Brightsmile Dental Mutual billed no DEN line for EM-3173 in 2025-10, but the enrollment shows DEN coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 84.46 is missing (coverage the carrier may not be providing).
- R-05 EM-3176 DEN 2025-10: Brightsmile Dental Mutual billed no DEN line for EM-3176 in 2025-10, but the enrollment shows DEN coverage EE from 2025-07-05 to open (no end), so a tier EE line with an expected premium of 41.20 is missing (coverage the carrier may not be providing).
- R-05 EM-3190 DEN 2025-10: Brightsmile Dental Mutual billed no DEN line for EM-3190 in 2025-10, but the enrollment shows DEN coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3198 DEN 2025-10: Brightsmile Dental Mutual billed no DEN line for EM-3198 in 2025-10, but the enrollment shows DEN coverage EE from 2025-03-25 to open (no end), so a tier EE line with an expected premium of 41.20 is missing (coverage the carrier may not be providing).
- R-05 EM-3195 MED-HDHP 2025-10: Lindenwood Health billed no MED-HDHP line for EM-3195 in 2025-10, but the enrollment shows MED-HDHP coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 518.75 is missing (coverage the carrier may not be providing).
- R-05 EM-3203 MED-HDHP 2025-10: Lindenwood Health billed no MED-HDHP line for EM-3203 in 2025-10, but the enrollment shows MED-HDHP coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 1530.31 is missing (coverage the carrier may not be providing).
- R-05 EM-3183 MED-PPO 2025-10: Lindenwood Health billed no MED-PPO line for EM-3183 in 2025-10, but the enrollment shows MED-PPO coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 2101.58 is missing (coverage the carrier may not be providing).
- R-05 EM-3224 MED-PPO 2025-10: Lindenwood Health billed no MED-PPO line for EM-3224 in 2025-10, but the enrollment shows MED-PPO coverage EC from 2025-01-01 to 2025-11-12, so a tier EC line with an expected premium of 1317.94 is missing (coverage the carrier may not be providing).
- R-05 EM-3244 VIS 2025-10: Clearview Vision Plan billed no VIS line for EM-3244 in 2025-10, but the enrollment shows VIS coverage ES from 2025-09-24 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3254 VIS 2025-10: Clearview Vision Plan billed no VIS line for EM-3254 in 2025-10, but the enrollment shows VIS coverage FAM from 2025-01-16 to open (no end), so a tier FAM line with an expected premium of 29.06 is missing (coverage the carrier may not be providing).
- R-05 EM-3255 VIS 2025-10: Clearview Vision Plan billed no VIS line for EM-3255 in 2025-10, but the enrollment shows VIS coverage FAM from 2025-01-01 to open (no end), so a tier FAM line with an expected premium of 29.06 is missing (coverage the carrier may not be providing).
- R-05 EM-3268 VIS 2025-10: Clearview Vision Plan billed no VIS line for EM-3268 in 2025-10, but the enrollment shows VIS coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3126 DEN 2025-11: Brightsmile Dental Mutual billed no DEN line for EM-3126 in 2025-11, but the enrollment shows DEN coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 41.20 is missing (coverage the carrier may not be providing).
- R-05 EM-3139 DEN 2025-11: Brightsmile Dental Mutual billed no DEN line for EM-3139 in 2025-11, but the enrollment shows DEN coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 84.46 is missing (coverage the carrier may not be providing).
- R-05 EM-3153 DEN 2025-11: Brightsmile Dental Mutual billed no DEN line for EM-3153 in 2025-11, but the enrollment shows DEN coverage ES from 2025-08-16 to open (no end), so a tier ES line with an expected premium of 84.46 is missing (coverage the carrier may not be providing).
- R-05 EM-3197 DEN 2025-11: Brightsmile Dental Mutual billed no DEN line for EM-3197 in 2025-11, but the enrollment shows DEN coverage FAM from 2025-05-23 to open (no end), so a tier FAM line with an expected premium of 121.54 is missing (coverage the carrier may not be providing).
- R-05 EM-3211 DEN 2025-11: Brightsmile Dental Mutual billed no DEN line for EM-3211 in 2025-11, but the enrollment shows DEN coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3253 DEN 2025-11: Brightsmile Dental Mutual billed no DEN line for EM-3253 in 2025-11, but the enrollment shows DEN coverage FAM from 2025-10-20 to open (no end), so a tier FAM line with an expected premium of 121.54 is missing (coverage the carrier may not be providing).
- R-05 EM-3132 MED-HDHP 2025-11: Lindenwood Health billed no MED-HDHP line for EM-3132 in 2025-11, but the enrollment shows MED-HDHP coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 1063.44 is missing (coverage the carrier may not be providing).
- R-05 EM-3159 MED-HDHP 2025-11: Lindenwood Health billed no MED-HDHP line for EM-3159 in 2025-11, but the enrollment shows MED-HDHP coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 959.69 is missing (coverage the carrier may not be providing).
- R-05 EM-3169 MED-HDHP 2025-11: Lindenwood Health billed no MED-HDHP line for EM-3169 in 2025-11, but the enrollment shows MED-HDHP coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 959.69 is missing (coverage the carrier may not be providing).
- R-05 EM-3207 MED-PPO 2025-11: Lindenwood Health billed no MED-PPO line for EM-3207 in 2025-11, but the enrollment shows MED-PPO coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 712.40 is missing (coverage the carrier may not be providing).
- R-05 EM-3134 VIS 2025-11: Clearview Vision Plan billed no VIS line for EM-3134 in 2025-11, but the enrollment shows VIS coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3135 VIS 2025-11: Clearview Vision Plan billed no VIS line for EM-3135 in 2025-11, but the enrollment shows VIS coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 18.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3172 VIS 2025-11: Clearview Vision Plan billed no VIS line for EM-3172 in 2025-11, but the enrollment shows VIS coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3253 VIS 2025-11: Clearview Vision Plan billed no VIS line for EM-3253 in 2025-11, but the enrollment shows VIS coverage EE from 2025-10-20 to open (no end), so a tier EE line with an expected premium of 9.85 is missing (coverage the carrier may not be providing).
- R-05 EM-3280 VIS 2025-11: Clearview Vision Plan billed no VIS line for EM-3280 in 2025-11, but the enrollment shows VIS coverage EE from 2025-11-01 to open (no end), so a tier EE line with an expected premium of 9.85 is missing (coverage the carrier may not be providing).
- R-05 EM-3229 DEN 2025-12: Brightsmile Dental Mutual billed no DEN line for EM-3229 in 2025-12, but the enrollment shows DEN coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3254 DEN 2025-12: Brightsmile Dental Mutual billed no DEN line for EM-3254 in 2025-12, but the enrollment shows DEN coverage EC from 2025-01-16 to open (no end), so a tier EC line with an expected premium of 76.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3265 DEN 2025-12: Brightsmile Dental Mutual billed no DEN line for EM-3265 in 2025-12, but the enrollment shows DEN coverage EE from 2025-04-21 to open (no end), so a tier EE line with an expected premium of 41.20 is missing (coverage the carrier may not be providing).
- R-05 EM-3172 MED-HDHP 2025-12: Lindenwood Health billed no MED-HDHP line for EM-3172 in 2025-12, but the enrollment shows MED-HDHP coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 518.75 is missing (coverage the carrier may not be providing).
- R-05 EM-3241 MED-HDHP 2025-12: Lindenwood Health billed no MED-HDHP line for EM-3241 in 2025-12, but the enrollment shows MED-HDHP coverage ES from 2025-03-23 to open (no end), so a tier ES line with an expected premium of 1063.44 is missing (coverage the carrier may not be providing).
- R-05 EM-3248 MED-HDHP 2025-12: Lindenwood Health billed no MED-HDHP line for EM-3248 in 2025-12, but the enrollment shows MED-HDHP coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 1063.44 is missing (coverage the carrier may not be providing).
- R-05 EM-3261 MED-HDHP 2025-12: Lindenwood Health billed no MED-HDHP line for EM-3261 in 2025-12, but the enrollment shows MED-HDHP coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 518.75 is missing (coverage the carrier may not be providing).
- R-05 EM-3155 MED-PPO 2025-12: Lindenwood Health billed no MED-PPO line for EM-3155 in 2025-12, but the enrollment shows MED-PPO coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 712.40 is missing (coverage the carrier may not be providing).
- R-05 EM-3193 MED-PPO 2025-12: Lindenwood Health billed no MED-PPO line for EM-3193 in 2025-12, but the enrollment shows MED-PPO coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 1460.42 is missing (coverage the carrier may not be providing).
- R-05 EM-3204 MED-PPO 2025-12: Lindenwood Health billed no MED-PPO line for EM-3204 in 2025-12, but the enrollment shows MED-PPO coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 1460.42 is missing (coverage the carrier may not be providing).
- R-05 EM-3244 MED-PPO 2025-12: Lindenwood Health billed no MED-PPO line for EM-3244 in 2025-12, but the enrollment shows MED-PPO coverage EE from 2025-09-24 to open (no end), so a tier EE line with an expected premium of 712.40 is missing (coverage the carrier may not be providing).
- R-05 EM-3156 VIS 2025-12: Clearview Vision Plan billed no VIS line for EM-3156 in 2025-12, but the enrollment shows VIS coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3172 VIS 2025-12: Clearview Vision Plan billed no VIS line for EM-3172 in 2025-12, but the enrollment shows VIS coverage ES from 2025-01-01 to open (no end), so a tier ES line with an expected premium of 20.19 is missing (coverage the carrier may not be providing).
- R-05 EM-3207 VIS 2025-12: Clearview Vision Plan billed no VIS line for EM-3207 in 2025-12, but the enrollment shows VIS coverage EC from 2025-01-01 to open (no end), so a tier EC line with an expected premium of 18.22 is missing (coverage the carrier may not be providing).
- R-05 EM-3257 VIS 2025-12: Clearview Vision Plan billed no VIS line for EM-3257 in 2025-12, but the enrollment shows VIS coverage EE from 2025-08-10 to open (no end), so a tier EE line with an expected premium of 9.85 is missing (coverage the carrier may not be providing).
- R-05 EM-3259 VIS 2025-12: Clearview Vision Plan billed no VIS line for EM-3259 in 2025-12, but the enrollment shows VIS coverage EE from 2025-01-01 to open (no end), so a tier EE line with an expected premium of 9.85 is missing (coverage the carrier may not be providing).

## Changes between PULL 1 and PULL 2

no change: matched by bill_line_id, new 0, gone 0, changed 0; pull 1 rows 2289, pull 2 rows 2289.

## Method

- Section 1: an enrollment row covers a month from the month of coverage_start (if its day is the 15th or earlier, otherwise the next month) through the month of coverage_end (open when empty). hire_date and termination_date are not used. At most one row covers any employee, plan and month (checked).
- Section 2: bill lines in bill_line_id order; R-01 no covering enrollment (incl. employee not in employees.csv); R-02 an earlier line has the same month, plan and employee_id; R-03/R-04 only on covered, non-duplicate lines, R-04 against the rate for the expected tier. Owed back = whole premium for R-01/R-02, else premium minus expected premium (0.00 on lines that pass).
- Section 3: every expected line with no bill line of the same month, plan and employee_id is R-05.
- Data is fictional practice data; no advice is given.

## PROOF

### PULL 1

Source time (HTTP Date header): Date: Sat, 12 Dec 2026 23:04:26 GMT. Status: ok.

| request | UTC time | HTTP | Date header | bytes | sha256 or error |
|---|---|---|---|---|---|
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/README.md | 2026-12-12T23:04:26Z | 200 | Sat, 12 Dec 2026 23:04:26 GMT | 1134 | e9b9f3f08165b618845b7c588fb3bd617ebaa77c07ff29bece98e2009d248a1c |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/plans.csv | 2026-12-12T23:04:26Z | 200 | Sat, 12 Dec 2026 23:04:26 GMT | 190 | 4a0b909e5006458bb39b2d5e1b4650c9959b6ed40c0b950f0eef175bfd4f57a0 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/rates.csv | 2026-12-12T23:04:26Z | 200 | Sat, 12 Dec 2026 23:04:26 GMT | 287 | c1018fd13a49d6b774a9db9d57e2640eed77a8c52db53e2314ac2cb3f066f9ed |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/tiers.csv | 2026-12-12T23:04:26Z | 200 | Sat, 12 Dec 2026 23:04:26 GMT | 89 | aeb44ca209bbff374b444330059c4a52ddb0ef1bbdddbd94f68169af89f5f334 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/employees.csv | 2026-12-12T23:04:26Z | 200 | Sat, 12 Dec 2026 23:04:27 GMT | 4009 | b97a49bf986f45ffa95f4186487c1e8bc71588a721bd0c09e3fbabd02b413838 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/enrollments.csv | 2026-12-12T23:04:27Z | 200 | Sat, 12 Dec 2026 23:04:27 GMT | 13384 | 7d68dd9cb5d97a46174b40f3964d25c532012e874421de0f1b74d15d04edf7c0 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/carrier-bills.csv | 2026-12-12T23:04:27Z | 200 | Sat, 12 Dec 2026 23:04:27 GMT | 93598 | f65b081636904bda1ffa849be5d02ac4ffbc56568bf7b0788f6260cd7250a230 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/reconciliation-rules.md | 2026-12-12T23:04:27Z | 200 | Sat, 12 Dec 2026 23:04:27 GMT | 2420 | 8c5d2f7e14b5d43dcd78f49907b8e897476bea8175a42b61efc40baaa7b51081 |

Response header excerpt (carrier-bills.csv):

```
HTTP 200
Date: Sat, 12 Dec 2026 23:04:27 GMT
Content-Type: text/csv; charset=UTF-8
etag: W/"16d9e-1a26c457508"
last-modified: Sat, 12 Dec 2026 22:00:21 GMT
```

CSV: benefits-reconciliation-pull1.csv rows=2289 sha256=aeb41ce70bb6bfc52fc51902222f660cfe0b63bcc4dff0672dbf7661b9ef371e.

### PULL 2

Source time (HTTP Date header): Date: Sun, 13 Dec 2026 23:12:17 GMT. Status: ok.

| request | UTC time | HTTP | Date header | bytes | sha256 or error |
|---|---|---|---|---|---|
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/README.md | 2026-12-13T23:12:17Z | 200 | Sun, 13 Dec 2026 23:12:17 GMT | 1134 | e9b9f3f08165b618845b7c588fb3bd617ebaa77c07ff29bece98e2009d248a1c |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/plans.csv | 2026-12-13T23:12:17Z | 200 | Sun, 13 Dec 2026 23:12:18 GMT | 190 | 4a0b909e5006458bb39b2d5e1b4650c9959b6ed40c0b950f0eef175bfd4f57a0 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/rates.csv | 2026-12-13T23:12:18Z | 200 | Sun, 13 Dec 2026 23:12:18 GMT | 287 | c1018fd13a49d6b774a9db9d57e2640eed77a8c52db53e2314ac2cb3f066f9ed |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/tiers.csv | 2026-12-13T23:12:18Z | 200 | Sun, 13 Dec 2026 23:12:18 GMT | 89 | aeb44ca209bbff374b444330059c4a52ddb0ef1bbdddbd94f68169af89f5f334 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/employees.csv | 2026-12-13T23:12:18Z | 200 | Sun, 13 Dec 2026 23:12:18 GMT | 4009 | b97a49bf986f45ffa95f4186487c1e8bc71588a721bd0c09e3fbabd02b413838 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/enrollments.csv | 2026-12-13T23:12:18Z | 200 | Sun, 13 Dec 2026 23:12:18 GMT | 13384 | 7d68dd9cb5d97a46174b40f3964d25c532012e874421de0f1b74d15d04edf7c0 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/carrier-bills.csv | 2026-12-13T23:12:18Z | 200 | Sun, 13 Dec 2026 23:12:18 GMT | 93598 | f65b081636904bda1ffa849be5d02ac4ffbc56568bf7b0788f6260cd7250a230 |
| GET https://synmerco.com/job-inputs/v1/benefits-billing/tallow-creek-2025h2/reconciliation-rules.md | 2026-12-13T23:12:18Z | 200 | Sun, 13 Dec 2026 23:12:18 GMT | 2420 | 8c5d2f7e14b5d43dcd78f49907b8e897476bea8175a42b61efc40baaa7b51081 |

Response header excerpt (carrier-bills.csv):

```
HTTP 200
Date: Sun, 13 Dec 2026 23:12:18 GMT
Content-Type: text/csv; charset=UTF-8
etag: W/"16d9e-1a2718d33e8"
last-modified: Sun, 13 Dec 2026 22:36:49 GMT
```

CSV: benefits-reconciliation-pull2.csv rows=2289 sha256=aeb41ce70bb6bfc52fc51902222f660cfe0b63bcc4dff0672dbf7661b9ef371e.

