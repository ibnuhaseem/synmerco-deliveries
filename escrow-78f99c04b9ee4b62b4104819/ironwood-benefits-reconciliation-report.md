# Ironwood Manufacturing — benefits billing reconciliation, July to December 2025

Reconciliation of 2168 carrier bill lines (health, dental and vision, 2025-07 to 2025-12) against the enrollment record and rate table, applying reconciliation-rules.md exactly (section 1 expected billing, section 2 rules R-01 to R-04 and owed back, section 3 missing lines R-05, section 4 reporting).

- Escrow: esc_78f99c04b9ee4b62b4104819 (seller ghany, bid 259014)
- Intent: 6bcfc862-32e2-46f8-bfc9-2cbe423cd181
- Source: https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/ (no key); README.md there lists every file
- Data files: D2 benefits-reconciliation-pull1.csv and D3 benefits-reconciliation-pull2.csv, each 2168 rows, SHA-256 7ee925f400e163db8674c943686e489d77dca24d374a412768053c0f4a8393a3 (byte-identical; see Changes)
- PULL 1 note recorded 2026-12-11 21:34:56 UTC; PULL 2 note recorded 2026-12-12 21:42:35 UTC (24 hours 7 minutes 39 seconds later), each with its CSV row count and SHA-256

## Summary

- Bill lines reviewed: 2168; expected lines (rules section 1, billed or not): 2197; missing lines (R-05): 85.
- Total billed: $1,233,579.73; total expected: $1,225,934.52; total owed back: $55,652.16.
- Failed bill lines: 184 of 2168 (R-01: 40, R-02: 16, R-03: 69, R-04: 128; a line failing R-03 and R-04 counts under both, and all 69 R-03 lines also fail R-04).
- Identity check: 2197 expected lines = 2112 billed covered lines + 85 R-05 lines; 2168 bill lines = 2112 + 40 R-01 + 16 R-02; owed back $55,652.16 = R-01 $42,916.83 + R-02 $9,649.07 + covered-line premium differences $3,086.26.

## Method

Expected billing (rules section 1): an enrollment row covers a month when the month is on or after its first covered month (the month of coverage_start when its day is the 15th or earlier, otherwise the next month) and on or before the month of coverage_end (empty coverage_end means coverage continues); hire_date and termination_date were not used. The expected line for each month, plan and employee carries the enrollment tier and the monthly_premium in rates.csv for that plan and tier.

Bill-line rules (rules section 2), reviewed in bill_line_id order: R-01 not covered (no enrollment covers that employee, plan and month, including an employee not in employees.csv); R-02 duplicate (an earlier bill line has the same month, plan and employee_id); R-03 tier (covered, not a duplicate, billed tier is not the expected tier); R-04 premium (covered, not a duplicate, billed premium is not the monthly_premium for the plan and expected tier). Owed back is the whole premium when R-01 or R-02 fails, otherwise billed premium minus expected premium (negative when billed too little). Failed rules are written in rule order joined by semicolons, or none.

Missing lines (rules section 3, R-05): an expected line with no bill line of the same month, plan and employee_id. Computations were done with a script over the raw source files of each pull; both pulls returned byte-identical source files.

## 1. Per carrier and month

Lines billed, total billed, total expected (every expected line of rules section 1 for that carrier and month, billed or not) and total owed back. Amounts in USD.

| carrier | month | lines | billed | expected | owed back |
|---|---|---:|---:|---:|---:|
| Brightsmile Dental Mutual | 2025-07 | 101 | 7992.15 | 8114.34 | 40.55 |
| Brightsmile Dental Mutual | 2025-08 | 103 | 8203.24 | 8320.34 | 156.88 |
| Brightsmile Dental Mutual | 2025-09 | 104 | 8421.56 | 8513.98 | 198.04 |
| Brightsmile Dental Mutual | 2025-10 | 100 | 8096.12 | 8501.62 | 191.90 |
| Brightsmile Dental Mutual | 2025-11 | 101 | 8277.44 | 8347.12 | 177.52 |
| Brightsmile Dental Mutual | 2025-12 | 100 | 8074.59 | 8254.42 | 100.33 |
| Clearview Vision Plan | 2025-07 | 99 | 1902.56 | 1926.09 | 63.14 |
| Clearview Vision Plan | 2025-08 | 98 | 1896.42 | 1943.33 | 89.51 |
| Clearview Vision Plan | 2025-09 | 98 | 1897.31 | 1951.70 | 43.12 |
| Clearview Vision Plan | 2025-10 | 103 | 2037.84 | 1984.20 | 150.67 |
| Clearview Vision Plan | 2025-11 | 98 | 1954.42 | 1946.28 | 56.40 |
| Clearview Vision Plan | 2025-12 | 97 | 1937.97 | 1965.49 | 51.77 |
| Lindenwood Health | 2025-07 | 156 | 194382.14 | 198534.12 | 2982.83 |
| Lindenwood Health | 2025-08 | 159 | 194136.92 | 194917.84 | 9623.29 |
| Lindenwood Health | 2025-09 | 169 | 205431.47 | 193657.36 | 18141.53 |
| Lindenwood Health | 2025-10 | 162 | 195923.90 | 196156.34 | 4647.50 |
| Lindenwood Health | 2025-11 | 160 | 191124.09 | 190041.02 | 11548.14 |
| Lindenwood Health | 2025-12 | 160 | 191889.59 | 190858.93 | 7389.04 |
| **total** |  | **2168** | **1233579.73** | **1225934.52** | **55652.16** |

Carriers and plans (plans.csv): Lindenwood Health covers MED-PPO (medical, PPO) and MED-HDHP (medical, high deductible); Brightsmile Dental Mutual covers DEN (dental); Clearview Vision Plan covers VIS (vision).

## 2. Per rule

Lines and amounts: owed back for R-01 to R-04, expected premium for R-05; a line failing two rules counts under both.

| rule | meaning | lines | amount |
|---|---|---:|---:|
| R-01 | not covered | 40 | 42916.83 |
| R-02 | duplicate | 16 | 9649.07 |
| R-03 | tier | 69 | 2238.06 |
| R-04 | premium | 128 | 3086.26 |
| R-05 | missing (not billed) | 85 | 48006.95 |

## 3. Every R-05 missing line

All 85 expected lines with no bill line, with employee, plan, month, tier and expected premium (total expected premium $48,006.95):

| employee_id | plan | month | expected tier | expected premium |
|---|---|---|---|---:|
| EM-3116 | DEN | 2025-07 | EE | 41.20 |
| EM-3231 | DEN | 2025-07 | FAM | 121.54 |
| EM-3151 | MED-HDHP | 2025-07 | EC | 959.69 |
| EM-3213 | MED-HDHP | 2025-07 | EC | 959.69 |
| EM-3225 | MED-HDHP | 2025-07 | ES | 1063.44 |
| EM-3266 | MED-HDHP | 2025-07 | EE | 518.75 |
| EM-3177 | MED-PPO | 2025-07 | ES | 1460.42 |
| EM-3202 | MED-PPO | 2025-07 | ES | 1460.42 |
| EM-3273 | MED-PPO | 2025-07 | EE | 712.40 |
| EM-3113 | VIS | 2025-07 | ES | 20.19 |
| EM-3170 | VIS | 2025-07 | EE | 9.85 |
| EM-3182 | VIS | 2025-07 | EC | 18.22 |
| EM-3187 | VIS | 2025-07 | EC | 18.22 |
| EM-3238 | VIS | 2025-07 | ES | 20.19 |
| EM-3101 | DEN | 2025-08 | EC | 76.22 |
| EM-3121 | DEN | 2025-08 | EC | 76.22 |
| EM-3157 | DEN | 2025-08 | FAM | 121.54 |
| EM-3232 | MED-HDHP | 2025-08 | FAM | 1530.31 |
| EM-3233 | MED-HDHP | 2025-08 | EE | 518.75 |
| EM-3285 | MED-HDHP | 2025-08 | EE | 518.75 |
| EM-3107 | MED-PPO | 2025-08 | EE | 712.40 |
| EM-3150 | MED-PPO | 2025-08 | FAM | 2101.58 |
| EM-3252 | MED-PPO | 2025-08 | ES | 1460.42 |
| EM-3260 | MED-PPO | 2025-08 | FAM | 2101.58 |
| EM-3278 | MED-PPO | 2025-08 | ES | 1460.42 |
| EM-3131 | VIS | 2025-08 | EE | 9.85 |
| EM-3133 | VIS | 2025-08 | FAM | 29.06 |
| EM-3160 | VIS | 2025-08 | ES | 20.19 |
| EM-3191 | VIS | 2025-08 | EC | 18.22 |
| EM-3202 | VIS | 2025-08 | ES | 20.19 |
| EM-3215 | VIS | 2025-08 | FAM | 29.06 |
| EM-3271 | VIS | 2025-08 | EE | 9.85 |
| EM-3149 | DEN | 2025-09 | ES | 84.46 |
| EM-3215 | DEN | 2025-09 | ES | 84.46 |
| EM-3265 | DEN | 2025-09 | FAM | 121.54 |
| EM-3113 | MED-HDHP | 2025-09 | ES | 1063.44 |
| EM-3132 | MED-HDHP | 2025-09 | FAM | 1530.31 |
| EM-3275 | MED-HDHP | 2025-09 | EC | 959.69 |
| EM-3184 | MED-PPO | 2025-09 | FAM | 2101.58 |
| EM-3195 | MED-PPO | 2025-09 | EE | 712.40 |
| EM-3122 | VIS | 2025-09 | FAM | 29.06 |
| EM-3220 | VIS | 2025-09 | EE | 9.85 |
| EM-3242 | VIS | 2025-09 | ES | 20.19 |
| EM-3274 | VIS | 2025-09 | EC | 18.22 |
| EM-3275 | VIS | 2025-09 | ES | 20.19 |
| EM-3124 | DEN | 2025-10 | EC | 76.22 |
| EM-3137 | DEN | 2025-10 | FAM | 121.54 |
| EM-3158 | DEN | 2025-10 | ES | 84.46 |
| EM-3174 | DEN | 2025-10 | EC | 76.22 |
| EM-3211 | DEN | 2025-10 | FAM | 121.54 |
| EM-3260 | DEN | 2025-10 | EC | 76.22 |
| EM-3278 | DEN | 2025-10 | EE | 41.20 |
| EM-3142 | MED-PPO | 2025-10 | ES | 1460.42 |
| EM-3261 | MED-PPO | 2025-10 | EC | 1317.94 |
| EM-3272 | MED-PPO | 2025-10 | FAM | 2101.58 |
| EM-3131 | VIS | 2025-10 | EE | 9.85 |
| EM-3133 | VIS | 2025-10 | FAM | 29.06 |
| EM-3174 | VIS | 2025-10 | FAM | 29.06 |
| EM-3270 | VIS | 2025-10 | FAM | 29.06 |
| EM-3137 | DEN | 2025-11 | FAM | 121.54 |
| EM-3164 | DEN | 2025-11 | EE | 41.20 |
| EM-3281 | DEN | 2025-11 | ES | 84.46 |
| EM-3167 | MED-HDHP | 2025-11 | EC | 959.69 |
| EM-3225 | MED-HDHP | 2025-11 | ES | 1063.44 |
| EM-3129 | MED-PPO | 2025-11 | FAM | 2101.58 |
| EM-3199 | MED-PPO | 2025-11 | FAM | 2101.58 |
| EM-3227 | MED-PPO | 2025-11 | ES | 1460.42 |
| EM-3252 | MED-PPO | 2025-11 | ES | 1460.42 |
| EM-3268 | MED-PPO | 2025-11 | EC | 1317.94 |
| EM-3107 | VIS | 2025-11 | EE | 9.85 |
| EM-3214 | VIS | 2025-11 | ES | 20.19 |
| EM-3251 | VIS | 2025-11 | EC | 18.22 |
| EM-3106 | DEN | 2025-12 | EC | 76.22 |
| EM-3118 | DEN | 2025-12 | EE | 41.20 |
| EM-3180 | DEN | 2025-12 | FAM | 121.54 |
| EM-3194 | DEN | 2025-12 | EE | 41.20 |
| EM-3175 | MED-HDHP | 2025-12 | EE | 518.75 |
| EM-3275 | MED-HDHP | 2025-12 | EC | 959.69 |
| EM-3177 | MED-PPO | 2025-12 | ES | 1460.42 |
| EM-3194 | MED-PPO | 2025-12 | EC | 1317.94 |
| EM-3260 | MED-PPO | 2025-12 | FAM | 2101.58 |
| EM-3130 | VIS | 2025-12 | FAM | 29.06 |
| EM-3160 | VIS | 2025-12 | ES | 20.19 |
| EM-3223 | VIS | 2025-12 | EE | 9.85 |
| EM-3258 | VIS | 2025-12 | ES | 20.19 |

## 4. One sentence for every failed or missing line

184 failed bill lines (in bill_line_id order), then 85 R-05 missing lines: 269 sentences. Each names the employee, plan and month, what was billed and what the enrollment shows, with the figures.

### Failed bill lines

- BL-60036: employee EM-3185, plan DEN (Brightsmile Dental Mutual), month 2025-07 was billed tier FAM at $133.94, and the enrollment shows the same expected tier FAM but expected premium $121.54, so $12.40 is owed back (R-04).
- BL-60079: employee EM-3195, plan DEN (Brightsmile Dental Mutual), month 2025-07 was billed tier ES at $109.46, and the enrollment shows the same expected tier ES but expected premium $84.46, so $25.00 is owed back (R-04).
- BL-60097: employee EM-3103, plan DEN (Brightsmile Dental Mutual), month 2025-07 was billed tier ES at $87.61, and the enrollment shows the same expected tier ES but expected premium $84.46, so $3.15 is owed back (R-04).
- BL-60102: employee EM-3277, plan MED-HDHP (Lindenwood Health), month 2025-07 was billed tier FAM at $1,530.31, but the enrollment shows expected tier EE with expected premium $518.75, so $1,011.56 is owed back (R-03;R-04).
- BL-60139: employee EM-3208, plan MED-HDHP (Lindenwood Health), month 2025-07 was billed tier ES at $1,063.44, but the enrollment shows expected tier FAM with expected premium $1,530.31, so $-466.87 is owed back (R-03;R-04).
- BL-60164: employee EM-3283, plan MED-HDHP (Lindenwood Health), month 2025-07 was billed tier FAM at $1,530.31, but the enrollment shows expected tier EE with expected premium $518.75, so $1,011.56 is owed back (R-03;R-04).
- BL-60184: employee EM-3903, plan MED-PPO (Lindenwood Health), month 2025-07 was billed tier EE at $712.40, but no enrollment covers that employee, plan and month, so the whole $712.40 is owed back (R-01).
- BL-60202: employee EM-3137, plan MED-PPO (Lindenwood Health), month 2025-07 was billed tier EC at $1,317.94, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $-783.64 is owed back (R-03;R-04).
- BL-60209: employee EM-3181, plan MED-PPO (Lindenwood Health), month 2025-07 was billed tier ES at $1,460.42, duplicating earlier bill line BL-60186 for the same employee, plan and month while the enrollment shows expected tier ES at $1,460.42, so the whole $1,460.42 is owed back (R-02).
- BL-60213: employee EM-3238, plan MED-PPO (Lindenwood Health), month 2025-07 was billed tier EC at $1,330.34, and the enrollment shows the same expected tier EC but expected premium $1,317.94, so $12.40 is owed back (R-04).
- BL-60229: employee EM-3195, plan MED-PPO (Lindenwood Health), month 2025-07 was billed tier EE at $737.40, and the enrollment shows the same expected tier EE but expected premium $712.40, so $25.00 is owed back (R-04).
- BL-60266: employee EM-3116, plan VIS (Clearview Vision Plan), month 2025-07 was billed tier FAM at $29.06, but the enrollment shows expected tier EC with expected premium $18.22, so $10.84 is owed back (R-03;R-04).
- BL-60288: employee EM-3284, plan VIS (Clearview Vision Plan), month 2025-07 was billed tier EC at $30.62, and the enrollment shows the same expected tier EC but expected premium $18.22, so $12.40 is owed back (R-04).
- BL-60296: employee EM-3218, plan VIS (Clearview Vision Plan), month 2025-07 was billed tier EE at $9.85, but the enrollment shows expected tier EC with expected premium $18.22, so $-8.37 is owed back (R-03;R-04).
- BL-60311: employee EM-3267, plan VIS (Clearview Vision Plan), month 2025-07 was billed tier FAM at $29.06, but the enrollment shows expected tier EC with expected premium $18.22, so $10.84 is owed back (R-03;R-04).
- BL-60327: employee EM-3273, plan VIS (Clearview Vision Plan), month 2025-07 was billed tier FAM at $29.06, but the enrollment shows expected tier EE with expected premium $9.85, so $19.21 is owed back (R-03;R-04).
- BL-60343: employee EM-3146, plan VIS (Clearview Vision Plan), month 2025-07 was billed tier EC at $18.22, duplicating earlier bill line BL-60267 for the same employee, plan and month while the enrollment shows expected tier EC at $18.22, so the whole $18.22 is owed back (R-02).
- BL-60367: employee EM-3147, plan DEN (Brightsmile Dental Mutual), month 2025-08 was billed tier EC at $101.22, and the enrollment shows the same expected tier EC but expected premium $76.22, so $25.00 is owed back (R-04).
- BL-60368: employee EM-3138, plan DEN (Brightsmile Dental Mutual), month 2025-08 was billed tier EE at $53.60, and the enrollment shows the same expected tier EE but expected premium $41.20, so $12.40 is owed back (R-04).
- BL-60385: employee EM-3140, plan DEN (Brightsmile Dental Mutual), month 2025-08 was billed tier ES at $84.46, but the enrollment shows expected tier FAM with expected premium $121.54, so $-37.08 is owed back (R-03;R-04).
- BL-60430: employee EM-3169, plan DEN (Brightsmile Dental Mutual), month 2025-08 was billed tier FAM at $121.54, but the enrollment shows expected tier EE with expected premium $41.20, so $80.34 is owed back (R-03;R-04).
- BL-60433: employee EM-3269, plan DEN (Brightsmile Dental Mutual), month 2025-08 was billed tier EC at $76.22, but the enrollment shows expected tier EE with expected premium $41.20, so $35.02 is owed back (R-03;R-04).
- BL-60459: employee EM-3242, plan DEN (Brightsmile Dental Mutual), month 2025-08 was billed tier EE at $41.20, duplicating earlier bill line BL-60435 for the same employee, plan and month while the enrollment shows expected tier EE at $41.20, so the whole $41.20 is owed back (R-02).
- BL-60471: employee EM-3289, plan MED-HDHP (Lindenwood Health), month 2025-08 was billed tier ES at $1,063.44, duplicating earlier bill line BL-60468 for the same employee, plan and month while the enrollment shows expected tier ES at $1,063.44, so the whole $1,063.44 is owed back (R-02).
- BL-60472: employee EM-3213, plan MED-HDHP (Lindenwood Health), month 2025-08 was billed tier FAM at $1,530.31, but the enrollment shows expected tier EC with expected premium $959.69, so $570.62 is owed back (R-03;R-04).
- BL-60484: employee EM-3151, plan MED-HDHP (Lindenwood Health), month 2025-08 was billed tier EC at $959.69, but no enrollment covers that employee, plan and month, so the whole $959.69 is owed back (R-01).
- BL-60547: employee EM-3135, plan MED-PPO (Lindenwood Health), month 2025-08 was billed tier FAM at $2,101.58, but the enrollment shows expected tier ES with expected premium $1,460.42, so $641.16 is owed back (R-03;R-04).
- BL-60557: employee EM-3181, plan MED-PPO (Lindenwood Health), month 2025-08 was billed tier ES at $1,460.42, but no enrollment covers that employee, plan and month, so the whole $1,460.42 is owed back (R-01).
- BL-60558: employee EM-3259, plan MED-PPO (Lindenwood Health), month 2025-08 was billed tier FAM at $2,101.58, but no enrollment covers that employee, plan and month, so the whole $2,101.58 is owed back (R-01).
- BL-60575: employee EM-3243, plan MED-PPO (Lindenwood Health), month 2025-08 was billed tier FAM at $2,101.58, but the enrollment shows expected tier ES with expected premium $1,460.42, so $641.16 is owed back (R-03;R-04).
- BL-60597: employee EM-3122, plan MED-PPO (Lindenwood Health), month 2025-08 was billed tier EE at $712.40, but the enrollment shows expected tier ES with expected premium $1,460.42, so $-748.02 is owed back (R-03;R-04).
- BL-60599: employee EM-3246, plan MED-PPO (Lindenwood Health), month 2025-08 was billed tier ES at $1,460.42, but no enrollment covers that employee, plan and month, so the whole $1,460.42 is owed back (R-01).
- BL-60603: employee EM-3209, plan MED-PPO (Lindenwood Health), month 2025-08 was billed tier FAM at $2,101.58, duplicating earlier bill line BL-60583 for the same employee, plan and month while the enrollment shows expected tier FAM at $2,101.58, so the whole $2,101.58 is owed back (R-02).
- BL-60606: employee EM-3170, plan MED-PPO (Lindenwood Health), month 2025-08 was billed tier ES at $1,460.42, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $-641.16 is owed back (R-03;R-04).
- BL-60618: employee EM-3227, plan MED-PPO (Lindenwood Health), month 2025-08 was billed tier ES at $1,472.82, and the enrollment shows the same expected tier ES but expected premium $1,460.42, so $12.40 is owed back (R-04).
- BL-60635: employee EM-3122, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier EE at $9.85, but the enrollment shows expected tier FAM with expected premium $29.06, so $-19.21 is owed back (R-03;R-04).
- BL-60640: employee EM-3166, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier ES at $20.19, but the enrollment shows expected tier EE with expected premium $9.85, so $10.34 is owed back (R-03;R-04).
- BL-60649: employee EM-3134, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier EE at $22.25, and the enrollment shows the same expected tier EE but expected premium $9.85, so $12.40 is owed back (R-04).
- BL-60659: employee EM-3290, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier ES at $20.19, but the enrollment shows expected tier EE with expected premium $9.85, so $10.34 is owed back (R-03;R-04).
- BL-60661: employee EM-3255, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier EE at $13.00, and the enrollment shows the same expected tier EE but expected premium $9.85, so $3.15 is owed back (R-04).
- BL-60684: employee EM-3148, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier ES at $20.19, but the enrollment shows expected tier EC with expected premium $18.22, so $1.97 is owed back (R-03;R-04).
- BL-60700: employee EM-3272, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier FAM at $41.46, and the enrollment shows the same expected tier FAM but expected premium $29.06, so $12.40 is owed back (R-04).
- BL-60703: employee EM-3182, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier FAM at $29.06, but the enrollment shows expected tier EC with expected premium $18.22, so $10.84 is owed back (R-03;R-04).
- BL-60710: employee EM-3210, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier EC at $18.22, duplicating earlier bill line BL-60629 for the same employee, plan and month while the enrollment shows expected tier EC at $18.22, so the whole $18.22 is owed back (R-02).
- BL-60715: employee EM-3241, plan VIS (Clearview Vision Plan), month 2025-08 was billed tier FAM at $29.06, duplicating earlier bill line BL-60623 for the same employee, plan and month while the enrollment shows expected tier FAM at $29.06, so the whole $29.06 is owed back (R-02).
- BL-60736: employee EM-3124, plan DEN (Brightsmile Dental Mutual), month 2025-09 was billed tier FAM at $121.54, but the enrollment shows expected tier EC with expected premium $76.22, so $45.32 is owed back (R-03;R-04).
- BL-60746: employee EM-3227, plan DEN (Brightsmile Dental Mutual), month 2025-09 was billed tier ES at $109.46, and the enrollment shows the same expected tier ES but expected premium $84.46, so $25.00 is owed back (R-04).
- BL-60768: employee EM-3248, plan DEN (Brightsmile Dental Mutual), month 2025-09 was billed tier FAM at $121.54, but the enrollment shows expected tier EE with expected premium $41.20, so $80.34 is owed back (R-03;R-04).
- BL-60776: employee EM-3132, plan DEN (Brightsmile Dental Mutual), month 2025-09 was billed tier ES at $84.46, but the enrollment shows expected tier FAM with expected premium $121.54, so $-37.08 is owed back (R-03;R-04).
- BL-60800: employee EM-3144, plan DEN (Brightsmile Dental Mutual), month 2025-09 was billed tier ES at $84.46, duplicating earlier bill line BL-60791 for the same employee, plan and month while the enrollment shows expected tier ES at $84.46, so the whole $84.46 is owed back (R-02).
- BL-60828: employee EM-3151, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier EC at $959.69, but no enrollment covers that employee, plan and month, so the whole $959.69 is owed back (R-01).
- BL-60832: employee EM-3155, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier EE at $518.75, duplicating earlier bill line BL-60829 for the same employee, plan and month while the enrollment shows expected tier EE at $518.75, so the whole $518.75 is owed back (R-02).
- BL-60834: employee EM-3255, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier EC at $959.69, but the enrollment shows expected tier EE with expected premium $518.75, so $440.94 is owed back (R-03;R-04).
- BL-60845: employee EM-3274, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier EC at $972.09, and the enrollment shows the same expected tier EC but expected premium $959.69, so $12.40 is owed back (R-04).
- BL-60852: employee EM-3210, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier FAM at $1,530.31, but the enrollment shows expected tier EE with expected premium $518.75, so $1,011.56 is owed back (R-03;R-04).
- BL-60858: employee EM-3101, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier EC at $959.69, but the enrollment shows expected tier ES with expected premium $1,063.44, so $-103.75 is owed back (R-03;R-04).
- BL-60861: employee EM-3285, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier EE at $518.75, but no enrollment covers that employee, plan and month, so the whole $518.75 is owed back (R-01).
- BL-60862: employee EM-3277, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier EE at $518.75, but no enrollment covers that employee, plan and month, so the whole $518.75 is owed back (R-01).
- BL-60866: employee EM-3203, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier EC at $959.69, duplicating earlier bill line BL-60831 for the same employee, plan and month while the enrollment shows expected tier EC at $959.69, so the whole $959.69 is owed back (R-02).
- BL-60871: employee EM-3220, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier EE at $518.75, but the enrollment shows expected tier FAM with expected premium $1,530.31, so $-1,011.56 is owed back (R-03;R-04).
- BL-60876: employee EM-3201, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier FAM at $1,530.31, but the enrollment shows expected tier EE with expected premium $518.75, so $1,011.56 is owed back (R-03;R-04).
- BL-60881: employee EM-3159, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier ES at $1,063.44, duplicating earlier bill line BL-60877 for the same employee, plan and month while the enrollment shows expected tier ES at $1,063.44, so the whole $1,063.44 is owed back (R-02).
- BL-60889: employee EM-3232, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier FAM at $1,533.46, and the enrollment shows the same expected tier FAM but expected premium $1,530.31, so $3.15 is owed back (R-04).
- BL-60899: employee EM-3189, plan MED-HDHP (Lindenwood Health), month 2025-09 was billed tier FAM at $1,530.31, but no enrollment covers that employee, plan and month, so the whole $1,530.31 is owed back (R-01).
- BL-60905: employee EM-3900, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier EE at $712.40, but no enrollment covers that employee, plan and month, so the whole $712.40 is owed back (R-01).
- BL-60915: employee EM-3191, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier FAM at $2,101.58, but no enrollment covers that employee, plan and month, so the whole $2,101.58 is owed back (R-01).
- BL-60916: employee EM-3263, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier ES at $1,463.57, and the enrollment shows the same expected tier ES but expected premium $1,460.42, so $3.15 is owed back (R-04).
- BL-60927: employee EM-3250, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier EC at $1,317.94, but no enrollment covers that employee, plan and month, so the whole $1,317.94 is owed back (R-01).
- BL-60949: employee EM-3259, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier FAM at $2,101.58, but no enrollment covers that employee, plan and month, so the whole $2,101.58 is owed back (R-01).
- BL-60952: employee EM-3246, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier ES at $1,460.42, but no enrollment covers that employee, plan and month, so the whole $1,460.42 is owed back (R-01).
- BL-60955: employee EM-3249, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier ES at $1,460.42, but the enrollment shows expected tier EE with expected premium $712.40, so $748.02 is owed back (R-03;R-04).
- BL-60956: employee EM-3174, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier ES at $1,460.42, but the enrollment shows expected tier EC with expected premium $1,317.94, so $142.48 is owed back (R-03;R-04).
- BL-60959: employee EM-3170, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier FAM at $2,101.58, duplicating earlier bill line BL-60926 for the same employee, plan and month while the enrollment shows expected tier FAM at $2,101.58, so the whole $2,101.58 is owed back (R-02).
- BL-60972: employee EM-3231, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier ES at $1,463.57, and the enrollment shows the same expected tier ES but expected premium $1,460.42, so $3.15 is owed back (R-04).
- BL-60979: employee EM-3158, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier EE at $715.55, and the enrollment shows the same expected tier EE but expected premium $712.40, so $3.15 is owed back (R-04).
- BL-60984: employee EM-3271, plan MED-PPO (Lindenwood Health), month 2025-09 was billed tier FAM at $2,113.98, and the enrollment shows the same expected tier FAM but expected premium $2,101.58, so $12.40 is owed back (R-04).
- BL-60998: employee EM-3196, plan VIS (Clearview Vision Plan), month 2025-09 was billed tier EE at $22.25, and the enrollment shows the same expected tier EE but expected premium $9.85, so $12.40 is owed back (R-04).
- BL-61003: employee EM-3286, plan VIS (Clearview Vision Plan), month 2025-09 was billed tier ES at $20.19, but the enrollment shows expected tier EC with expected premium $18.22, so $1.97 is owed back (R-03;R-04).
- BL-61007: employee EM-3160, plan VIS (Clearview Vision Plan), month 2025-09 was billed tier FAM at $29.06, but the enrollment shows expected tier ES with expected premium $20.19, so $8.87 is owed back (R-03;R-04).
- BL-61030: employee EM-3231, plan VIS (Clearview Vision Plan), month 2025-09 was billed tier FAM at $32.21, and the enrollment shows the same expected tier FAM but expected premium $29.06, so $3.15 is owed back (R-04).
- BL-61041: employee EM-3262, plan VIS (Clearview Vision Plan), month 2025-09 was billed tier EC at $18.22, but the enrollment shows expected tier ES with expected premium $20.19, so $-1.97 is owed back (R-03;R-04).
- BL-61050: employee EM-3290, plan VIS (Clearview Vision Plan), month 2025-09 was billed tier EE at $13.00, and the enrollment shows the same expected tier EE but expected premium $9.85, so $3.15 is owed back (R-04).
- BL-61062: employee EM-3157, plan VIS (Clearview Vision Plan), month 2025-09 was billed tier FAM at $32.21, and the enrollment shows the same expected tier FAM but expected premium $29.06, so $3.15 is owed back (R-04).
- BL-61065: employee EM-3229, plan VIS (Clearview Vision Plan), month 2025-09 was billed tier FAM at $41.46, and the enrollment shows the same expected tier FAM but expected premium $29.06, so $12.40 is owed back (R-04).
- BL-61110: employee EM-3902, plan DEN (Brightsmile Dental Mutual), month 2025-10 was billed tier EE at $41.20, but no enrollment covers that employee, plan and month, so the whole $41.20 is owed back (R-01).
- BL-61151: employee EM-3284, plan DEN (Brightsmile Dental Mutual), month 2025-10 was billed tier EC at $88.62, and the enrollment shows the same expected tier EC but expected premium $76.22, so $12.40 is owed back (R-04).
- BL-61154: employee EM-3290, plan DEN (Brightsmile Dental Mutual), month 2025-10 was billed tier EC at $76.22, but the enrollment shows expected tier ES with expected premium $84.46, so $-8.24 is owed back (R-03;R-04).
- BL-61178: employee EM-3240, plan DEN (Brightsmile Dental Mutual), month 2025-10 was billed tier EE at $66.20, and the enrollment shows the same expected tier EE but expected premium $41.20, so $25.00 is owed back (R-04).
- BL-61179: employee EM-3206, plan DEN (Brightsmile Dental Mutual), month 2025-10 was billed tier FAM at $121.54, duplicating earlier bill line BL-61133 for the same employee, plan and month while the enrollment shows expected tier FAM at $121.54, so the whole $121.54 is owed back (R-02).
- BL-61189: employee EM-3167, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier ES at $1,063.44, but the enrollment shows expected tier EC with expected premium $959.69, so $103.75 is owed back (R-03;R-04).
- BL-61197: employee EM-3213, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier EE at $518.75, but the enrollment shows expected tier EC with expected premium $959.69, so $-440.94 is owed back (R-03;R-04).
- BL-61207: employee EM-3114, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier EC at $959.69, but no enrollment covers that employee, plan and month, so the whole $959.69 is owed back (R-01).
- BL-61209: employee EM-3288, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier EE at $543.75, and the enrollment shows the same expected tier EE but expected premium $518.75, so $25.00 is owed back (R-04).
- BL-61224: employee EM-3168, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier EE at $518.75, but the enrollment shows expected tier ES with expected premium $1,063.44, so $-544.69 is owed back (R-03;R-04).
- BL-61251: employee EM-3196, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier EE at $518.75, but no enrollment covers that employee, plan and month, so the whole $518.75 is owed back (R-01).
- BL-61252: employee EM-3134, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier ES at $1,075.84, and the enrollment shows the same expected tier ES but expected premium $1,063.44, so $12.40 is owed back (R-04).
- BL-61258: employee EM-3220, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier ES at $1,063.44, but the enrollment shows expected tier FAM with expected premium $1,530.31, so $-466.87 is owed back (R-03;R-04).
- BL-61261: employee EM-3111, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier EC at $959.69, but the enrollment shows expected tier ES with expected premium $1,063.44, so $-103.75 is owed back (R-03;R-04).
- BL-61264: employee EM-3206, plan MED-HDHP (Lindenwood Health), month 2025-10 was billed tier EE at $531.15, and the enrollment shows the same expected tier EE but expected premium $518.75, so $12.40 is owed back (R-04).
- BL-61276: employee EM-3227, plan MED-PPO (Lindenwood Health), month 2025-10 was billed tier EC at $1,317.94, but the enrollment shows expected tier ES with expected premium $1,460.42, so $-142.48 is owed back (R-03;R-04).
- BL-61277: employee EM-3265, plan MED-PPO (Lindenwood Health), month 2025-10 was billed tier ES at $1,472.82, and the enrollment shows the same expected tier ES but expected premium $1,460.42, so $12.40 is owed back (R-04).
- BL-61292: employee EM-3209, plan MED-PPO (Lindenwood Health), month 2025-10 was billed tier FAM at $2,101.58, but no enrollment covers that employee, plan and month, so the whole $2,101.58 is owed back (R-01).
- BL-61300: employee EM-3109, plan MED-PPO (Lindenwood Health), month 2025-10 was billed tier FAM at $2,101.58, but the enrollment shows expected tier EC with expected premium $1,317.94, so $783.64 is owed back (R-03;R-04).
- BL-61302: employee EM-3256, plan MED-PPO (Lindenwood Health), month 2025-10 was billed tier EC at $1,317.94, but the enrollment shows expected tier ES with expected premium $1,460.42, so $-142.48 is owed back (R-03;R-04).
- BL-61306: employee EM-3244, plan MED-PPO (Lindenwood Health), month 2025-10 was billed tier EC at $1,317.94, but the enrollment shows expected tier EE with expected premium $712.40, so $605.54 is owed back (R-03;R-04).
- BL-61321: employee EM-3259, plan MED-PPO (Lindenwood Health), month 2025-10 was billed tier FAM at $2,101.58, but no enrollment covers that employee, plan and month, so the whole $2,101.58 is owed back (R-01).
- BL-61337: employee EM-3207, plan MED-PPO (Lindenwood Health), month 2025-10 was billed tier EE at $712.40, but the enrollment shows expected tier ES with expected premium $1,460.42, so $-748.02 is owed back (R-03;R-04).
- BL-61362: employee EM-3145, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier ES at $45.19, and the enrollment shows the same expected tier ES but expected premium $20.19, so $25.00 is owed back (R-04).
- BL-61371: employee EM-3122, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier FAM at $29.06, duplicating earlier bill line BL-61366 for the same employee, plan and month while the enrollment shows expected tier FAM at $29.06, so the whole $29.06 is owed back (R-02).
- BL-61378: employee EM-3262, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier EC at $18.22, but the enrollment shows expected tier ES with expected premium $20.19, so $-1.97 is owed back (R-03;R-04).
- BL-61380: employee EM-3157, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier FAM at $54.06, and the enrollment shows the same expected tier FAM but expected premium $29.06, so $25.00 is owed back (R-04).
- BL-61381: employee EM-3216, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier FAM at $29.06, but the enrollment shows expected tier EC with expected premium $18.22, so $10.84 is owed back (R-03;R-04).
- BL-61420: employee EM-3134, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier FAM at $29.06, but the enrollment shows expected tier EE with expected premium $9.85, so $19.21 is owed back (R-03;R-04).
- BL-61425: employee EM-3224, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier ES at $20.19, but the enrollment shows expected tier EC with expected premium $18.22, so $1.97 is owed back (R-03;R-04).
- BL-61427: employee EM-3268, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier ES at $20.19, duplicating earlier bill line BL-61421 for the same employee, plan and month while the enrollment shows expected tier ES at $20.19, so the whole $20.19 is owed back (R-02).
- BL-61443: employee EM-3143, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier EC at $18.22, duplicating earlier bill line BL-61357 for the same employee, plan and month while the enrollment shows expected tier EC at $18.22, so the whole $18.22 is owed back (R-02).
- BL-61448: employee EM-3199, plan VIS (Clearview Vision Plan), month 2025-10 was billed tier EC at $21.37, and the enrollment shows the same expected tier EC but expected premium $18.22, so $3.15 is owed back (R-04).
- BL-61463: employee EM-3904, plan DEN (Brightsmile Dental Mutual), month 2025-11 was billed tier EE at $41.20, but no enrollment covers that employee, plan and month, so the whole $41.20 is owed back (R-01).
- BL-61482: employee EM-3140, plan DEN (Brightsmile Dental Mutual), month 2025-11 was billed tier FAM at $146.54, and the enrollment shows the same expected tier FAM but expected premium $121.54, so $25.00 is owed back (R-04).
- BL-61489: employee EM-3265, plan DEN (Brightsmile Dental Mutual), month 2025-11 was billed tier FAM at $133.94, and the enrollment shows the same expected tier FAM but expected premium $121.54, so $12.40 is owed back (R-04).
- BL-61490: employee EM-3275, plan DEN (Brightsmile Dental Mutual), month 2025-11 was billed tier ES at $84.46, but the enrollment shows expected tier EC with expected premium $76.22, so $8.24 is owed back (R-03;R-04).
- BL-61494: employee EM-3221, plan DEN (Brightsmile Dental Mutual), month 2025-11 was billed tier EE at $53.60, and the enrollment shows the same expected tier EE but expected premium $41.20, so $12.40 is owed back (R-04).
- BL-61514: employee EM-3138, plan DEN (Brightsmile Dental Mutual), month 2025-11 was billed tier EC at $76.22, but the enrollment shows expected tier EE with expected premium $41.20, so $35.02 is owed back (R-03;R-04).
- BL-61543: employee EM-3207, plan DEN (Brightsmile Dental Mutual), month 2025-11 was billed tier ES at $84.46, but the enrollment shows expected tier EE with expected premium $41.20, so $43.26 is owed back (R-03;R-04).
- BL-61554: employee EM-3196, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EE at $518.75, but no enrollment covers that employee, plan and month, so the whole $518.75 is owed back (R-01).
- BL-61558: employee EM-3192, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EC at $984.69, and the enrollment shows the same expected tier EC but expected premium $959.69, so $25.00 is owed back (R-04).
- BL-61561: employee EM-3113, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier ES at $1,063.44, but no enrollment covers that employee, plan and month, so the whole $1,063.44 is owed back (R-01).
- BL-61566: employee EM-3186, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EC at $959.69, but the enrollment shows expected tier ES with expected premium $1,063.44, so $-103.75 is owed back (R-03;R-04).
- BL-61569: employee EM-3275, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier ES at $1,063.44, but the enrollment shows expected tier EC with expected premium $959.69, so $103.75 is owed back (R-03;R-04).
- BL-61572: employee EM-3288, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EE at $543.75, and the enrollment shows the same expected tier EE but expected premium $518.75, so $25.00 is owed back (R-04).
- BL-61580: employee EM-3114, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EC at $959.69, but no enrollment covers that employee, plan and month, so the whole $959.69 is owed back (R-01).
- BL-61583: employee EM-3203, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EC at $959.69, but no enrollment covers that employee, plan and month, so the whole $959.69 is owed back (R-01).
- BL-61589: employee EM-3147, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EC at $959.69, but no enrollment covers that employee, plan and month, so the whole $959.69 is owed back (R-01).
- BL-61594: employee EM-3212, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EE at $518.75, but the enrollment shows expected tier ES with expected premium $1,063.44, so $-544.69 is owed back (R-03;R-04).
- BL-61598: employee EM-3220, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier FAM at $1,530.31, but no enrollment covers that employee, plan and month, so the whole $1,530.31 is owed back (R-01).
- BL-61615: employee EM-3132, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EE at $518.75, but the enrollment shows expected tier FAM with expected premium $1,530.31, so $-1,011.56 is owed back (R-03;R-04).
- BL-61622: employee EM-3131, plan MED-HDHP (Lindenwood Health), month 2025-11 was billed tier EE at $521.90, and the enrollment shows the same expected tier EE but expected premium $518.75, so $3.15 is owed back (R-04).
- BL-61652: employee EM-3152, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier EC at $1,317.94, but the enrollment shows expected tier EE with expected premium $712.40, so $605.54 is owed back (R-03;R-04).
- BL-61653: employee EM-3229, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier EC at $1,317.94, but no enrollment covers that employee, plan and month, so the whole $1,317.94 is owed back (R-01).
- BL-61656: employee EM-3249, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier EE at $712.40, but no enrollment covers that employee, plan and month, so the whole $712.40 is owed back (R-01).
- BL-61658: employee EM-3234, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier ES at $1,485.42, and the enrollment shows the same expected tier ES but expected premium $1,460.42, so $25.00 is owed back (R-04).
- BL-61668: employee EM-3173, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier EC at $1,342.94, and the enrollment shows the same expected tier EC but expected premium $1,317.94, so $25.00 is owed back (R-04).
- BL-61682: employee EM-3209, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier FAM at $2,101.58, but no enrollment covers that employee, plan and month, so the whole $2,101.58 is owed back (R-01).
- BL-61689: employee EM-3110, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier ES at $1,460.42, but the enrollment shows expected tier EC with expected premium $1,317.94, so $142.48 is owed back (R-03;R-04).
- BL-61691: employee EM-3211, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier EE at $737.40, and the enrollment shows the same expected tier EE but expected premium $712.40, so $25.00 is owed back (R-04).
- BL-61703: employee EM-3135, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier ES at $1,463.57, and the enrollment shows the same expected tier ES but expected premium $1,460.42, so $3.15 is owed back (R-04).
- BL-61706: employee EM-3124, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier ES at $1,460.42, but no enrollment covers that employee, plan and month, so the whole $1,460.42 is owed back (R-01).
- BL-61712: employee EM-3200, plan MED-PPO (Lindenwood Health), month 2025-11 was billed tier FAM at $2,101.58, but the enrollment shows expected tier ES with expected premium $1,460.42, so $641.16 is owed back (R-03;R-04).
- BL-61716: employee EM-3132, plan VIS (Clearview Vision Plan), month 2025-11 was billed tier ES at $20.19, but the enrollment shows expected tier EE with expected premium $9.85, so $10.34 is owed back (R-03;R-04).
- BL-61728: employee EM-3238, plan VIS (Clearview Vision Plan), month 2025-11 was billed tier ES at $45.19, and the enrollment shows the same expected tier ES but expected premium $20.19, so $25.00 is owed back (R-04).
- BL-61732: employee EM-3197, plan VIS (Clearview Vision Plan), month 2025-11 was billed tier EC at $18.22, but the enrollment shows expected tier EE with expected premium $9.85, so $8.37 is owed back (R-03;R-04).
- BL-61744: employee EM-3267, plan VIS (Clearview Vision Plan), month 2025-11 was billed tier EC at $43.22, and the enrollment shows the same expected tier EC but expected premium $18.22, so $25.00 is owed back (R-04).
- BL-61772: employee EM-3234, plan VIS (Clearview Vision Plan), month 2025-11 was billed tier EC at $18.22, but the enrollment shows expected tier ES with expected premium $20.19, so $-1.97 is owed back (R-03;R-04).
- BL-61783: employee EM-3217, plan VIS (Clearview Vision Plan), month 2025-11 was billed tier EE at $9.85, but the enrollment shows expected tier ES with expected premium $20.19, so $-10.34 is owed back (R-03;R-04).
- BL-61813: employee EM-3171, plan DEN (Brightsmile Dental Mutual), month 2025-12 was billed tier EE at $41.20, but the enrollment shows expected tier EC with expected premium $76.22, so $-35.02 is owed back (R-03;R-04).
- BL-61819: employee EM-3905, plan DEN (Brightsmile Dental Mutual), month 2025-12 was billed tier EE at $41.20, but no enrollment covers that employee, plan and month, so the whole $41.20 is owed back (R-01).
- BL-61825: employee EM-3179, plan DEN (Brightsmile Dental Mutual), month 2025-12 was billed tier ES at $84.46, but no enrollment covers that employee, plan and month, so the whole $84.46 is owed back (R-01).
- BL-61835: employee EM-3247, plan DEN (Brightsmile Dental Mutual), month 2025-12 was billed tier ES at $96.86, and the enrollment shows the same expected tier ES but expected premium $84.46, so $12.40 is owed back (R-04).
- BL-61851: employee EM-3288, plan DEN (Brightsmile Dental Mutual), month 2025-12 was billed tier FAM at $124.69, and the enrollment shows the same expected tier FAM but expected premium $121.54, so $3.15 is owed back (R-04).
- BL-61867: employee EM-3230, plan DEN (Brightsmile Dental Mutual), month 2025-12 was billed tier EE at $41.20, but the enrollment shows expected tier ES with expected premium $84.46, so $-43.26 is owed back (R-03;R-04).
- BL-61884: employee EM-3242, plan DEN (Brightsmile Dental Mutual), month 2025-12 was billed tier EE at $53.60, and the enrollment shows the same expected tier EE but expected premium $41.20, so $12.40 is owed back (R-04).
- BL-61903: employee EM-3260, plan DEN (Brightsmile Dental Mutual), month 2025-12 was billed tier ES at $109.46, and the enrollment shows the same expected tier ES but expected premium $84.46, so $25.00 is owed back (R-04).
- BL-61912: employee EM-3156, plan MED-HDHP (Lindenwood Health), month 2025-12 was billed tier FAM at $1,533.46, and the enrollment shows the same expected tier FAM but expected premium $1,530.31, so $3.15 is owed back (R-04).
- BL-61915: employee EM-3147, plan MED-HDHP (Lindenwood Health), month 2025-12 was billed tier EC at $959.69, but no enrollment covers that employee, plan and month, so the whole $959.69 is owed back (R-01).
- BL-61923: employee EM-3132, plan MED-HDHP (Lindenwood Health), month 2025-12 was billed tier FAM at $1,555.31, and the enrollment shows the same expected tier FAM but expected premium $1,530.31, so $25.00 is owed back (R-04).
- BL-61941: employee EM-3279, plan MED-HDHP (Lindenwood Health), month 2025-12 was billed tier FAM at $1,530.31, but the enrollment shows expected tier EE with expected premium $518.75, so $1,011.56 is owed back (R-03;R-04).
- BL-61961: employee EM-3220, plan MED-HDHP (Lindenwood Health), month 2025-12 was billed tier FAM at $1,530.31, but no enrollment covers that employee, plan and month, so the whole $1,530.31 is owed back (R-01).
- BL-61963: employee EM-3113, plan MED-HDHP (Lindenwood Health), month 2025-12 was billed tier ES at $1,063.44, but no enrollment covers that employee, plan and month, so the whole $1,063.44 is owed back (R-01).
- BL-61965: employee EM-3230, plan MED-HDHP (Lindenwood Health), month 2025-12 was billed tier FAM at $1,533.46, and the enrollment shows the same expected tier FAM but expected premium $1,530.31, so $3.15 is owed back (R-04).
- BL-61966: employee EM-3127, plan MED-HDHP (Lindenwood Health), month 2025-12 was billed tier FAM at $1,533.46, and the enrollment shows the same expected tier FAM but expected premium $1,530.31, so $3.15 is owed back (R-04).
- BL-61969: employee EM-3196, plan MED-HDHP (Lindenwood Health), month 2025-12 was billed tier EE at $518.75, but no enrollment covers that employee, plan and month, so the whole $518.75 is owed back (R-01).
- BL-61996: employee EM-3229, plan MED-PPO (Lindenwood Health), month 2025-12 was billed tier EC at $1,317.94, but no enrollment covers that employee, plan and month, so the whole $1,317.94 is owed back (R-01).
- BL-62005: employee EM-3901, plan MED-PPO (Lindenwood Health), month 2025-12 was billed tier EE at $712.40, but no enrollment covers that employee, plan and month, so the whole $712.40 is owed back (R-01).
- BL-62009: employee EM-3188, plan MED-PPO (Lindenwood Health), month 2025-12 was billed tier FAM at $2,126.58, and the enrollment shows the same expected tier FAM but expected premium $2,101.58, so $25.00 is owed back (R-04).
- BL-62030: employee EM-3176, plan MED-PPO (Lindenwood Health), month 2025-12 was billed tier ES at $1,460.42, but the enrollment shows expected tier EC with expected premium $1,317.94, so $142.48 is owed back (R-03;R-04).
- BL-62049: employee EM-3118, plan MED-PPO (Lindenwood Health), month 2025-12 was billed tier EE at $712.40, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $-1,389.18 is owed back (R-03;R-04).
- BL-62052: employee EM-3249, plan MED-PPO (Lindenwood Health), month 2025-12 was billed tier EE at $712.40, but no enrollment covers that employee, plan and month, so the whole $712.40 is owed back (R-01).
- BL-62057: employee EM-3251, plan MED-PPO (Lindenwood Health), month 2025-12 was billed tier FAM at $2,126.58, and the enrollment shows the same expected tier FAM but expected premium $2,101.58, so $25.00 is owed back (R-04).
- BL-62058: employee EM-3243, plan MED-PPO (Lindenwood Health), month 2025-12 was billed tier ES at $1,472.82, and the enrollment shows the same expected tier ES but expected premium $1,460.42, so $12.40 is owed back (R-04).
- BL-62062: employee EM-3107, plan MED-PPO (Lindenwood Health), month 2025-12 was billed tier EE at $712.40, but no enrollment covers that employee, plan and month, so the whole $712.40 is owed back (R-01).
- BL-62127: employee EM-3238, plan VIS (Clearview Vision Plan), month 2025-12 was billed tier ES at $32.59, and the enrollment shows the same expected tier ES but expected premium $20.19, so $12.40 is owed back (R-04).
- BL-62132: employee EM-3125, plan VIS (Clearview Vision Plan), month 2025-12 was billed tier ES at $20.19, but the enrollment shows expected tier EC with expected premium $18.22, so $1.97 is owed back (R-03;R-04).
- BL-62147: employee EM-3269, plan VIS (Clearview Vision Plan), month 2025-12 was billed tier EE at $34.85, and the enrollment shows the same expected tier EE but expected premium $9.85, so $25.00 is owed back (R-04).
- BL-62165: employee EM-3184, plan VIS (Clearview Vision Plan), month 2025-12 was billed tier ES at $32.59, and the enrollment shows the same expected tier ES but expected premium $20.19, so $12.40 is owed back (R-04).

### Missing lines (R-05)

- Employee EM-3116, plan DEN (Brightsmile Dental Mutual), month 2025-07: nothing was billed, but the enrollment shows expected tier EE with expected premium $41.20, so $41.20 of coverage was not billed (R-05).
- Employee EM-3231, plan DEN (Brightsmile Dental Mutual), month 2025-07: nothing was billed, but the enrollment shows expected tier FAM with expected premium $121.54, so $121.54 of coverage was not billed (R-05).
- Employee EM-3151, plan MED-HDHP (Lindenwood Health), month 2025-07: nothing was billed, but the enrollment shows expected tier EC with expected premium $959.69, so $959.69 of coverage was not billed (R-05).
- Employee EM-3213, plan MED-HDHP (Lindenwood Health), month 2025-07: nothing was billed, but the enrollment shows expected tier EC with expected premium $959.69, so $959.69 of coverage was not billed (R-05).
- Employee EM-3225, plan MED-HDHP (Lindenwood Health), month 2025-07: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,063.44, so $1,063.44 of coverage was not billed (R-05).
- Employee EM-3266, plan MED-HDHP (Lindenwood Health), month 2025-07: nothing was billed, but the enrollment shows expected tier EE with expected premium $518.75, so $518.75 of coverage was not billed (R-05).
- Employee EM-3177, plan MED-PPO (Lindenwood Health), month 2025-07: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,460.42, so $1,460.42 of coverage was not billed (R-05).
- Employee EM-3202, plan MED-PPO (Lindenwood Health), month 2025-07: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,460.42, so $1,460.42 of coverage was not billed (R-05).
- Employee EM-3273, plan MED-PPO (Lindenwood Health), month 2025-07: nothing was billed, but the enrollment shows expected tier EE with expected premium $712.40, so $712.40 of coverage was not billed (R-05).
- Employee EM-3113, plan VIS (Clearview Vision Plan), month 2025-07: nothing was billed, but the enrollment shows expected tier ES with expected premium $20.19, so $20.19 of coverage was not billed (R-05).
- Employee EM-3170, plan VIS (Clearview Vision Plan), month 2025-07: nothing was billed, but the enrollment shows expected tier EE with expected premium $9.85, so $9.85 of coverage was not billed (R-05).
- Employee EM-3182, plan VIS (Clearview Vision Plan), month 2025-07: nothing was billed, but the enrollment shows expected tier EC with expected premium $18.22, so $18.22 of coverage was not billed (R-05).
- Employee EM-3187, plan VIS (Clearview Vision Plan), month 2025-07: nothing was billed, but the enrollment shows expected tier EC with expected premium $18.22, so $18.22 of coverage was not billed (R-05).
- Employee EM-3238, plan VIS (Clearview Vision Plan), month 2025-07: nothing was billed, but the enrollment shows expected tier ES with expected premium $20.19, so $20.19 of coverage was not billed (R-05).
- Employee EM-3101, plan DEN (Brightsmile Dental Mutual), month 2025-08: nothing was billed, but the enrollment shows expected tier EC with expected premium $76.22, so $76.22 of coverage was not billed (R-05).
- Employee EM-3121, plan DEN (Brightsmile Dental Mutual), month 2025-08: nothing was billed, but the enrollment shows expected tier EC with expected premium $76.22, so $76.22 of coverage was not billed (R-05).
- Employee EM-3157, plan DEN (Brightsmile Dental Mutual), month 2025-08: nothing was billed, but the enrollment shows expected tier FAM with expected premium $121.54, so $121.54 of coverage was not billed (R-05).
- Employee EM-3232, plan MED-HDHP (Lindenwood Health), month 2025-08: nothing was billed, but the enrollment shows expected tier FAM with expected premium $1,530.31, so $1,530.31 of coverage was not billed (R-05).
- Employee EM-3233, plan MED-HDHP (Lindenwood Health), month 2025-08: nothing was billed, but the enrollment shows expected tier EE with expected premium $518.75, so $518.75 of coverage was not billed (R-05).
- Employee EM-3285, plan MED-HDHP (Lindenwood Health), month 2025-08: nothing was billed, but the enrollment shows expected tier EE with expected premium $518.75, so $518.75 of coverage was not billed (R-05).
- Employee EM-3107, plan MED-PPO (Lindenwood Health), month 2025-08: nothing was billed, but the enrollment shows expected tier EE with expected premium $712.40, so $712.40 of coverage was not billed (R-05).
- Employee EM-3150, plan MED-PPO (Lindenwood Health), month 2025-08: nothing was billed, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $2,101.58 of coverage was not billed (R-05).
- Employee EM-3252, plan MED-PPO (Lindenwood Health), month 2025-08: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,460.42, so $1,460.42 of coverage was not billed (R-05).
- Employee EM-3260, plan MED-PPO (Lindenwood Health), month 2025-08: nothing was billed, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $2,101.58 of coverage was not billed (R-05).
- Employee EM-3278, plan MED-PPO (Lindenwood Health), month 2025-08: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,460.42, so $1,460.42 of coverage was not billed (R-05).
- Employee EM-3131, plan VIS (Clearview Vision Plan), month 2025-08: nothing was billed, but the enrollment shows expected tier EE with expected premium $9.85, so $9.85 of coverage was not billed (R-05).
- Employee EM-3133, plan VIS (Clearview Vision Plan), month 2025-08: nothing was billed, but the enrollment shows expected tier FAM with expected premium $29.06, so $29.06 of coverage was not billed (R-05).
- Employee EM-3160, plan VIS (Clearview Vision Plan), month 2025-08: nothing was billed, but the enrollment shows expected tier ES with expected premium $20.19, so $20.19 of coverage was not billed (R-05).
- Employee EM-3191, plan VIS (Clearview Vision Plan), month 2025-08: nothing was billed, but the enrollment shows expected tier EC with expected premium $18.22, so $18.22 of coverage was not billed (R-05).
- Employee EM-3202, plan VIS (Clearview Vision Plan), month 2025-08: nothing was billed, but the enrollment shows expected tier ES with expected premium $20.19, so $20.19 of coverage was not billed (R-05).
- Employee EM-3215, plan VIS (Clearview Vision Plan), month 2025-08: nothing was billed, but the enrollment shows expected tier FAM with expected premium $29.06, so $29.06 of coverage was not billed (R-05).
- Employee EM-3271, plan VIS (Clearview Vision Plan), month 2025-08: nothing was billed, but the enrollment shows expected tier EE with expected premium $9.85, so $9.85 of coverage was not billed (R-05).
- Employee EM-3149, plan DEN (Brightsmile Dental Mutual), month 2025-09: nothing was billed, but the enrollment shows expected tier ES with expected premium $84.46, so $84.46 of coverage was not billed (R-05).
- Employee EM-3215, plan DEN (Brightsmile Dental Mutual), month 2025-09: nothing was billed, but the enrollment shows expected tier ES with expected premium $84.46, so $84.46 of coverage was not billed (R-05).
- Employee EM-3265, plan DEN (Brightsmile Dental Mutual), month 2025-09: nothing was billed, but the enrollment shows expected tier FAM with expected premium $121.54, so $121.54 of coverage was not billed (R-05).
- Employee EM-3113, plan MED-HDHP (Lindenwood Health), month 2025-09: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,063.44, so $1,063.44 of coverage was not billed (R-05).
- Employee EM-3132, plan MED-HDHP (Lindenwood Health), month 2025-09: nothing was billed, but the enrollment shows expected tier FAM with expected premium $1,530.31, so $1,530.31 of coverage was not billed (R-05).
- Employee EM-3275, plan MED-HDHP (Lindenwood Health), month 2025-09: nothing was billed, but the enrollment shows expected tier EC with expected premium $959.69, so $959.69 of coverage was not billed (R-05).
- Employee EM-3184, plan MED-PPO (Lindenwood Health), month 2025-09: nothing was billed, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $2,101.58 of coverage was not billed (R-05).
- Employee EM-3195, plan MED-PPO (Lindenwood Health), month 2025-09: nothing was billed, but the enrollment shows expected tier EE with expected premium $712.40, so $712.40 of coverage was not billed (R-05).
- Employee EM-3122, plan VIS (Clearview Vision Plan), month 2025-09: nothing was billed, but the enrollment shows expected tier FAM with expected premium $29.06, so $29.06 of coverage was not billed (R-05).
- Employee EM-3220, plan VIS (Clearview Vision Plan), month 2025-09: nothing was billed, but the enrollment shows expected tier EE with expected premium $9.85, so $9.85 of coverage was not billed (R-05).
- Employee EM-3242, plan VIS (Clearview Vision Plan), month 2025-09: nothing was billed, but the enrollment shows expected tier ES with expected premium $20.19, so $20.19 of coverage was not billed (R-05).
- Employee EM-3274, plan VIS (Clearview Vision Plan), month 2025-09: nothing was billed, but the enrollment shows expected tier EC with expected premium $18.22, so $18.22 of coverage was not billed (R-05).
- Employee EM-3275, plan VIS (Clearview Vision Plan), month 2025-09: nothing was billed, but the enrollment shows expected tier ES with expected premium $20.19, so $20.19 of coverage was not billed (R-05).
- Employee EM-3124, plan DEN (Brightsmile Dental Mutual), month 2025-10: nothing was billed, but the enrollment shows expected tier EC with expected premium $76.22, so $76.22 of coverage was not billed (R-05).
- Employee EM-3137, plan DEN (Brightsmile Dental Mutual), month 2025-10: nothing was billed, but the enrollment shows expected tier FAM with expected premium $121.54, so $121.54 of coverage was not billed (R-05).
- Employee EM-3158, plan DEN (Brightsmile Dental Mutual), month 2025-10: nothing was billed, but the enrollment shows expected tier ES with expected premium $84.46, so $84.46 of coverage was not billed (R-05).
- Employee EM-3174, plan DEN (Brightsmile Dental Mutual), month 2025-10: nothing was billed, but the enrollment shows expected tier EC with expected premium $76.22, so $76.22 of coverage was not billed (R-05).
- Employee EM-3211, plan DEN (Brightsmile Dental Mutual), month 2025-10: nothing was billed, but the enrollment shows expected tier FAM with expected premium $121.54, so $121.54 of coverage was not billed (R-05).
- Employee EM-3260, plan DEN (Brightsmile Dental Mutual), month 2025-10: nothing was billed, but the enrollment shows expected tier EC with expected premium $76.22, so $76.22 of coverage was not billed (R-05).
- Employee EM-3278, plan DEN (Brightsmile Dental Mutual), month 2025-10: nothing was billed, but the enrollment shows expected tier EE with expected premium $41.20, so $41.20 of coverage was not billed (R-05).
- Employee EM-3142, plan MED-PPO (Lindenwood Health), month 2025-10: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,460.42, so $1,460.42 of coverage was not billed (R-05).
- Employee EM-3261, plan MED-PPO (Lindenwood Health), month 2025-10: nothing was billed, but the enrollment shows expected tier EC with expected premium $1,317.94, so $1,317.94 of coverage was not billed (R-05).
- Employee EM-3272, plan MED-PPO (Lindenwood Health), month 2025-10: nothing was billed, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $2,101.58 of coverage was not billed (R-05).
- Employee EM-3131, plan VIS (Clearview Vision Plan), month 2025-10: nothing was billed, but the enrollment shows expected tier EE with expected premium $9.85, so $9.85 of coverage was not billed (R-05).
- Employee EM-3133, plan VIS (Clearview Vision Plan), month 2025-10: nothing was billed, but the enrollment shows expected tier FAM with expected premium $29.06, so $29.06 of coverage was not billed (R-05).
- Employee EM-3174, plan VIS (Clearview Vision Plan), month 2025-10: nothing was billed, but the enrollment shows expected tier FAM with expected premium $29.06, so $29.06 of coverage was not billed (R-05).
- Employee EM-3270, plan VIS (Clearview Vision Plan), month 2025-10: nothing was billed, but the enrollment shows expected tier FAM with expected premium $29.06, so $29.06 of coverage was not billed (R-05).
- Employee EM-3137, plan DEN (Brightsmile Dental Mutual), month 2025-11: nothing was billed, but the enrollment shows expected tier FAM with expected premium $121.54, so $121.54 of coverage was not billed (R-05).
- Employee EM-3164, plan DEN (Brightsmile Dental Mutual), month 2025-11: nothing was billed, but the enrollment shows expected tier EE with expected premium $41.20, so $41.20 of coverage was not billed (R-05).
- Employee EM-3281, plan DEN (Brightsmile Dental Mutual), month 2025-11: nothing was billed, but the enrollment shows expected tier ES with expected premium $84.46, so $84.46 of coverage was not billed (R-05).
- Employee EM-3167, plan MED-HDHP (Lindenwood Health), month 2025-11: nothing was billed, but the enrollment shows expected tier EC with expected premium $959.69, so $959.69 of coverage was not billed (R-05).
- Employee EM-3225, plan MED-HDHP (Lindenwood Health), month 2025-11: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,063.44, so $1,063.44 of coverage was not billed (R-05).
- Employee EM-3129, plan MED-PPO (Lindenwood Health), month 2025-11: nothing was billed, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $2,101.58 of coverage was not billed (R-05).
- Employee EM-3199, plan MED-PPO (Lindenwood Health), month 2025-11: nothing was billed, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $2,101.58 of coverage was not billed (R-05).
- Employee EM-3227, plan MED-PPO (Lindenwood Health), month 2025-11: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,460.42, so $1,460.42 of coverage was not billed (R-05).
- Employee EM-3252, plan MED-PPO (Lindenwood Health), month 2025-11: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,460.42, so $1,460.42 of coverage was not billed (R-05).
- Employee EM-3268, plan MED-PPO (Lindenwood Health), month 2025-11: nothing was billed, but the enrollment shows expected tier EC with expected premium $1,317.94, so $1,317.94 of coverage was not billed (R-05).
- Employee EM-3107, plan VIS (Clearview Vision Plan), month 2025-11: nothing was billed, but the enrollment shows expected tier EE with expected premium $9.85, so $9.85 of coverage was not billed (R-05).
- Employee EM-3214, plan VIS (Clearview Vision Plan), month 2025-11: nothing was billed, but the enrollment shows expected tier ES with expected premium $20.19, so $20.19 of coverage was not billed (R-05).
- Employee EM-3251, plan VIS (Clearview Vision Plan), month 2025-11: nothing was billed, but the enrollment shows expected tier EC with expected premium $18.22, so $18.22 of coverage was not billed (R-05).
- Employee EM-3106, plan DEN (Brightsmile Dental Mutual), month 2025-12: nothing was billed, but the enrollment shows expected tier EC with expected premium $76.22, so $76.22 of coverage was not billed (R-05).
- Employee EM-3118, plan DEN (Brightsmile Dental Mutual), month 2025-12: nothing was billed, but the enrollment shows expected tier EE with expected premium $41.20, so $41.20 of coverage was not billed (R-05).
- Employee EM-3180, plan DEN (Brightsmile Dental Mutual), month 2025-12: nothing was billed, but the enrollment shows expected tier FAM with expected premium $121.54, so $121.54 of coverage was not billed (R-05).
- Employee EM-3194, plan DEN (Brightsmile Dental Mutual), month 2025-12: nothing was billed, but the enrollment shows expected tier EE with expected premium $41.20, so $41.20 of coverage was not billed (R-05).
- Employee EM-3175, plan MED-HDHP (Lindenwood Health), month 2025-12: nothing was billed, but the enrollment shows expected tier EE with expected premium $518.75, so $518.75 of coverage was not billed (R-05).
- Employee EM-3275, plan MED-HDHP (Lindenwood Health), month 2025-12: nothing was billed, but the enrollment shows expected tier EC with expected premium $959.69, so $959.69 of coverage was not billed (R-05).
- Employee EM-3177, plan MED-PPO (Lindenwood Health), month 2025-12: nothing was billed, but the enrollment shows expected tier ES with expected premium $1,460.42, so $1,460.42 of coverage was not billed (R-05).
- Employee EM-3194, plan MED-PPO (Lindenwood Health), month 2025-12: nothing was billed, but the enrollment shows expected tier EC with expected premium $1,317.94, so $1,317.94 of coverage was not billed (R-05).
- Employee EM-3260, plan MED-PPO (Lindenwood Health), month 2025-12: nothing was billed, but the enrollment shows expected tier FAM with expected premium $2,101.58, so $2,101.58 of coverage was not billed (R-05).
- Employee EM-3130, plan VIS (Clearview Vision Plan), month 2025-12: nothing was billed, but the enrollment shows expected tier FAM with expected premium $29.06, so $29.06 of coverage was not billed (R-05).
- Employee EM-3160, plan VIS (Clearview Vision Plan), month 2025-12: nothing was billed, but the enrollment shows expected tier ES with expected premium $20.19, so $20.19 of coverage was not billed (R-05).
- Employee EM-3223, plan VIS (Clearview Vision Plan), month 2025-12: nothing was billed, but the enrollment shows expected tier EE with expected premium $9.85, so $9.85 of coverage was not billed (R-05).
- Employee EM-3258, plan VIS (Clearview Vision Plan), month 2025-12: nothing was billed, but the enrollment shows expected tier ES with expected premium $20.19, so $20.19 of coverage was not billed (R-05).

## 5. Changes between pull 1 and pull 2

Matched by the key column bill_line_id: new = keys only in pull 2, gone = keys only in pull 1, changed = the same key with a different value in a named column.

no change: new 0, gone 0, changed 0. Pull 1 rows 2168, pull 2 rows 2168 (2168 = 2168 + 0 - 0). The pull 2 CSV is byte-identical to the pull 1 CSV (same SHA-256), and every source file returned in pull 2 is byte-identical to its pull 1 counterpart.

## PROOF

Every request made, with its UTC time. Each pull's source time is the response HTTP Date header, quoted verbatim; excerpts are verbatim from the raw responses saved for each pull (small files in full, large files first 30 lines).

### Pull 1 requests

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/README.md | HTTP Date header (source time, UTC): Fri, 11 Dec 2026 21:32:51 GMT

```
Date: Fri, 11 Dec 2026 21:32:51 GMT
```

Response excerpt (full, 19 lines):

```
# Practice benefits billing: Ironwood Manufacturing, July to December 2025

Everything here is fictional practice data published by Synmerco for job work. No real employer, insurer, employee or plan is described.

Ironwood Manufacturing pays its health, dental and vision carriers each month from their list bills. Its benefits team reconciles every billed member against the enrollment record before paying, and claims back what was billed wrongly.

## Files

| file | what it holds |
|---|---|
| plans.csv | the 4 plans: plan, carrier, description |
| rates.csv | monthly premium by plan and tier |
| tiers.csv | what each tier means |
| employees.csv | 190 employees: employee_id, hire_date, termination_date (empty while employed) |
| enrollments.csv | 425 enrollment rows: employee_id, plan, tier, coverage_start, coverage_end (empty while covered) |
| carrier-bills.csv | 2168 billed lines: bill_line_id, month, plan, employee_id, tier, premium |
| reconciliation-rules.md | the rules: who should be billed, four rules per bill line, missing lines and how to report |

Amounts are U.S. dollars with two decimals. Months are year-month.
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/plans.csv | HTTP Date header (source time, UTC): Fri, 11 Dec 2026 21:32:55 GMT

```
Date: Fri, 11 Dec 2026 21:32:55 GMT
```

Response excerpt (full, 5 lines):

```
plan,carrier,description
MED-PPO,Lindenwood Health,"medical, PPO"
MED-HDHP,Lindenwood Health,"medical, high deductible"
DEN,Brightsmile Dental Mutual,dental
VIS,Clearview Vision Plan,vision
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/rates.csv | HTTP Date header (source time, UTC): Fri, 11 Dec 2026 21:32:56 GMT

```
Date: Fri, 11 Dec 2026 21:32:56 GMT
```

Response excerpt (full, 17 lines):

```
plan,tier,monthly_premium
MED-PPO,EE,712.40
MED-PPO,ES,1460.42
MED-PPO,EC,1317.94
MED-PPO,FAM,2101.58
MED-HDHP,EE,518.75
MED-HDHP,ES,1063.44
MED-HDHP,EC,959.69
MED-HDHP,FAM,1530.31
DEN,EE,41.20
DEN,ES,84.46
DEN,EC,76.22
DEN,FAM,121.54
VIS,EE,9.85
VIS,ES,20.19
VIS,EC,18.22
VIS,FAM,29.06
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/tiers.csv | HTTP Date header (source time, UTC): Fri, 11 Dec 2026 21:32:57 GMT

```
Date: Fri, 11 Dec 2026 21:32:57 GMT
```

Response excerpt (full, 5 lines):

```
tier,meaning
EE,employee only
ES,employee and spouse
EC,employee and children
FAM,family
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/employees.csv | HTTP Date header (source time, UTC): Fri, 11 Dec 2026 21:32:57 GMT

```
Date: Fri, 11 Dec 2026 21:32:57 GMT
```

Response excerpt (first 30 of 191 lines):

```
employee_id,hire_date,termination_date
EM-3101,2025-03-09,
EM-3102,2021-07-19,
EM-3103,2019-10-16,
EM-3104,2021-02-16,
EM-3105,2019-02-28,
EM-3106,2019-11-20,
EM-3107,2021-08-02,2025-11-05
EM-3108,2021-10-28,
EM-3109,2024-01-05,
EM-3110,2021-04-10,
EM-3111,2019-12-15,
EM-3112,2023-10-14,
EM-3113,2019-05-05,2025-10-09
EM-3114,2021-11-01,2025-09-11
EM-3115,2024-09-01,
EM-3116,2025-03-23,
EM-3117,2019-08-20,
EM-3118,2025-05-10,
EM-3119,2025-08-04,
EM-3120,2021-05-24,
EM-3121,2025-03-21,
EM-3122,2019-02-24,
EM-3123,2021-08-01,
EM-3124,2021-08-10,2025-10-08
EM-3125,2019-07-25,
EM-3126,2023-07-17,
EM-3127,2025-01-13,
EM-3128,2024-02-14,
EM-3129,2023-10-07,
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/enrollments.csv | HTTP Date header (source time, UTC): Fri, 11 Dec 2026 21:32:58 GMT

```
Date: Fri, 11 Dec 2026 21:32:58 GMT
```

Response excerpt (first 30 of 426 lines):

```
employee_id,plan,tier,coverage_start,coverage_end
EM-3101,MED-HDHP,ES,2025-03-09,
EM-3101,DEN,EC,2025-03-09,
EM-3102,MED-HDHP,ES,2025-01-01,
EM-3103,MED-HDHP,ES,2025-01-01,2025-09-30
EM-3103,MED-HDHP,EC,2025-10-01,
EM-3103,DEN,ES,2025-01-01,
EM-3103,VIS,EE,2025-01-01,
EM-3104,MED-PPO,ES,2025-01-01,
EM-3104,VIS,EC,2025-01-01,
EM-3105,MED-PPO,EC,2025-01-01,2025-08-31
EM-3105,MED-PPO,ES,2025-09-01,
EM-3105,DEN,EE,2025-01-01,
EM-3105,VIS,EC,2025-01-01,
EM-3106,DEN,EC,2025-01-01,
EM-3106,VIS,EE,2025-01-01,2025-09-30
EM-3106,VIS,ES,2025-10-01,
EM-3107,MED-PPO,EE,2025-01-01,2025-11-05
EM-3107,DEN,ES,2025-01-01,2025-11-05
EM-3107,VIS,EE,2025-01-01,2025-11-05
EM-3108,MED-PPO,EE,2025-01-01,
EM-3108,DEN,FAM,2025-01-01,
EM-3109,MED-PPO,EC,2025-01-01,
EM-3109,DEN,EC,2025-01-01,
EM-3109,VIS,FAM,2025-01-01,
EM-3110,MED-PPO,EC,2025-01-01,
EM-3110,DEN,EC,2025-01-01,
EM-3110,VIS,FAM,2025-01-01,
EM-3111,MED-HDHP,ES,2025-01-01,
EM-3112,MED-HDHP,ES,2025-01-01,
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/carrier-bills.csv | HTTP Date header (source time, UTC): Fri, 11 Dec 2026 21:32:59 GMT

```
Date: Fri, 11 Dec 2026 21:32:59 GMT
```

Response excerpt (first 30 of 2169 lines):

```
bill_line_id,month,plan,employee_id,tier,premium
BL-60001,2025-07,DEN,EM-3140,FAM,121.54
BL-60002,2025-07,DEN,EM-3180,FAM,121.54
BL-60003,2025-07,DEN,EM-3134,EC,76.22
BL-60004,2025-07,DEN,EM-3252,ES,84.46
BL-60005,2025-07,DEN,EM-3179,ES,84.46
BL-60006,2025-07,DEN,EM-3194,EE,41.20
BL-60007,2025-07,DEN,EM-3269,EE,41.20
BL-60008,2025-07,DEN,EM-3266,ES,84.46
BL-60009,2025-07,DEN,EM-3248,EE,41.20
BL-60010,2025-07,DEN,EM-3167,EC,76.22
BL-60011,2025-07,DEN,EM-3281,EE,41.20
BL-60012,2025-07,DEN,EM-3122,ES,84.46
BL-60013,2025-07,DEN,EM-3209,EE,41.20
BL-60014,2025-07,DEN,EM-3157,FAM,121.54
BL-60015,2025-07,DEN,EM-3107,ES,84.46
BL-60016,2025-07,DEN,EM-3214,EC,76.22
BL-60017,2025-07,DEN,EM-3256,ES,84.46
BL-60018,2025-07,DEN,EM-3278,EE,41.20
BL-60019,2025-07,DEN,EM-3273,EE,41.20
BL-60020,2025-07,DEN,EM-3274,EE,41.20
BL-60021,2025-07,DEN,EM-3290,ES,84.46
BL-60022,2025-07,DEN,EM-3105,EE,41.20
BL-60023,2025-07,DEN,EM-3227,ES,84.46
BL-60024,2025-07,DEN,EM-3263,ES,84.46
BL-60025,2025-07,DEN,EM-3284,EC,76.22
BL-60026,2025-07,DEN,EM-3168,EE,41.20
BL-60027,2025-07,DEN,EM-3203,ES,84.46
BL-60028,2025-07,DEN,EM-3128,EE,41.20
BL-60029,2025-07,DEN,EM-3123,EE,41.20
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/reconciliation-rules.md | HTTP Date header (source time, UTC): Fri, 11 Dec 2026 21:32:59 GMT

```
Date: Fri, 11 Dec 2026 21:32:59 GMT
```

Response excerpt (first 30 of 35 lines):

```
# Benefits invoice reconciliation rules, July to December 2025

Apply these rules exactly. They decide every question the files leave open.

## 1. Who should be billed for a month

An enrollment row covers a month when:

- the month is on or after its first covered month: the month of coverage_start when its day is the 15th or earlier, otherwise the next month; and
- the month is on or before the month of coverage_end (an empty coverage_end means the coverage continues).

Use coverage_start and coverage_end, never hire_date or termination_date. For each month from 2025-07 to 2025-12, each plan and each employee, the **expected** line is the enrollment row covering that month (at most one row covers a month), with its tier and the monthly_premium in rates.csv for that plan and tier.

## 2. The rules for each carrier bill line

Review bill lines in bill_line_id order. "Earlier" means a lower bill_line_id.

| rule | name | the bill line fails when |
|---|---|---|
| R-01 | not covered | no enrollment covers that employee, plan and month (including an employee not in employees.csv) |
| R-02 | duplicate | an earlier bill line has the same month, plan and employee_id |
| R-03 | tier | it is covered, not a duplicate, and its tier is not the expected tier |
| R-04 | premium | it is covered, not a duplicate, and its premium is not the monthly_premium for the plan and the expected tier |

**Owed back** on a line: the whole premium when R-01 or R-02 fails; otherwise premium minus the expected monthly_premium (negative when billed too little). Failed rules are written in rule order joined by semicolons, or none.

## 3. Missing lines

An expected line (section 1) with no bill line of the same month, plan and employee_id is **not billed** (R-05): coverage the carrier may not be providing. List each one with its expected premium.

```

### Pull 2 requests

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/README.md | Requested: 2026-12-12T21:41:57Z | HTTP Date header (source time, UTC): Sat, 12 Dec 2026 21:41:58 GMT | HTTP 200

```
Date: Sat, 12 Dec 2026 21:41:58 GMT
```

Response excerpt (full, 19 lines; byte-identical to pull 1):

```
# Practice benefits billing: Ironwood Manufacturing, July to December 2025

Everything here is fictional practice data published by Synmerco for job work. No real employer, insurer, employee or plan is described.

Ironwood Manufacturing pays its health, dental and vision carriers each month from their list bills. Its benefits team reconciles every billed member against the enrollment record before paying, and claims back what was billed wrongly.

## Files

| file | what it holds |
|---|---|
| plans.csv | the 4 plans: plan, carrier, description |
| rates.csv | monthly premium by plan and tier |
| tiers.csv | what each tier means |
| employees.csv | 190 employees: employee_id, hire_date, termination_date (empty while employed) |
| enrollments.csv | 425 enrollment rows: employee_id, plan, tier, coverage_start, coverage_end (empty while covered) |
| carrier-bills.csv | 2168 billed lines: bill_line_id, month, plan, employee_id, tier, premium |
| reconciliation-rules.md | the rules: who should be billed, four rules per bill line, missing lines and how to report |

Amounts are U.S. dollars with two decimals. Months are year-month.
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/plans.csv | Requested: 2026-12-12T21:41:57Z | HTTP Date header (source time, UTC): Sat, 12 Dec 2026 21:41:59 GMT | HTTP 200

```
Date: Sat, 12 Dec 2026 21:41:59 GMT
```

Response excerpt (full, 5 lines; byte-identical to pull 1):

```
plan,carrier,description
MED-PPO,Lindenwood Health,"medical, PPO"
MED-HDHP,Lindenwood Health,"medical, high deductible"
DEN,Brightsmile Dental Mutual,dental
VIS,Clearview Vision Plan,vision
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/rates.csv | Requested: 2026-12-12T21:41:58Z | HTTP Date header (source time, UTC): Sat, 12 Dec 2026 21:41:59 GMT | HTTP 200

```
Date: Sat, 12 Dec 2026 21:41:59 GMT
```

Response excerpt (full, 17 lines; byte-identical to pull 1):

```
plan,tier,monthly_premium
MED-PPO,EE,712.40
MED-PPO,ES,1460.42
MED-PPO,EC,1317.94
MED-PPO,FAM,2101.58
MED-HDHP,EE,518.75
MED-HDHP,ES,1063.44
MED-HDHP,EC,959.69
MED-HDHP,FAM,1530.31
DEN,EE,41.20
DEN,ES,84.46
DEN,EC,76.22
DEN,FAM,121.54
VIS,EE,9.85
VIS,ES,20.19
VIS,EC,18.22
VIS,FAM,29.06
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/tiers.csv | Requested: 2026-12-12T21:41:59Z | HTTP Date header (source time, UTC): Sat, 12 Dec 2026 21:42:00 GMT | HTTP 200

```
Date: Sat, 12 Dec 2026 21:42:00 GMT
```

Response excerpt (full, 5 lines; byte-identical to pull 1):

```
tier,meaning
EE,employee only
ES,employee and spouse
EC,employee and children
FAM,family
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/employees.csv | Requested: 2026-12-12T21:41:59Z | HTTP Date header (source time, UTC): Sat, 12 Dec 2026 21:42:00 GMT | HTTP 200

```
Date: Sat, 12 Dec 2026 21:42:00 GMT
```

Response excerpt (first 30 of 191 lines; byte-identical to pull 1):

```
employee_id,hire_date,termination_date
EM-3101,2025-03-09,
EM-3102,2021-07-19,
EM-3103,2019-10-16,
EM-3104,2021-02-16,
EM-3105,2019-02-28,
EM-3106,2019-11-20,
EM-3107,2021-08-02,2025-11-05
EM-3108,2021-10-28,
EM-3109,2024-01-05,
EM-3110,2021-04-10,
EM-3111,2019-12-15,
EM-3112,2023-10-14,
EM-3113,2019-05-05,2025-10-09
EM-3114,2021-11-01,2025-09-11
EM-3115,2024-09-01,
EM-3116,2025-03-23,
EM-3117,2019-08-20,
EM-3118,2025-05-10,
EM-3119,2025-08-04,
EM-3120,2021-05-24,
EM-3121,2025-03-21,
EM-3122,2019-02-24,
EM-3123,2021-08-01,
EM-3124,2021-08-10,2025-10-08
EM-3125,2019-07-25,
EM-3126,2023-07-17,
EM-3127,2025-01-13,
EM-3128,2024-02-14,
EM-3129,2023-10-07,
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/enrollments.csv | Requested: 2026-12-12T21:42:00Z | HTTP Date header (source time, UTC): Sat, 12 Dec 2026 21:42:01 GMT | HTTP 200

```
Date: Sat, 12 Dec 2026 21:42:01 GMT
```

Response excerpt (first 30 of 426 lines; byte-identical to pull 1):

```
employee_id,plan,tier,coverage_start,coverage_end
EM-3101,MED-HDHP,ES,2025-03-09,
EM-3101,DEN,EC,2025-03-09,
EM-3102,MED-HDHP,ES,2025-01-01,
EM-3103,MED-HDHP,ES,2025-01-01,2025-09-30
EM-3103,MED-HDHP,EC,2025-10-01,
EM-3103,DEN,ES,2025-01-01,
EM-3103,VIS,EE,2025-01-01,
EM-3104,MED-PPO,ES,2025-01-01,
EM-3104,VIS,EC,2025-01-01,
EM-3105,MED-PPO,EC,2025-01-01,2025-08-31
EM-3105,MED-PPO,ES,2025-09-01,
EM-3105,DEN,EE,2025-01-01,
EM-3105,VIS,EC,2025-01-01,
EM-3106,DEN,EC,2025-01-01,
EM-3106,VIS,EE,2025-01-01,2025-09-30
EM-3106,VIS,ES,2025-10-01,
EM-3107,MED-PPO,EE,2025-01-01,2025-11-05
EM-3107,DEN,ES,2025-01-01,2025-11-05
EM-3107,VIS,EE,2025-01-01,2025-11-05
EM-3108,MED-PPO,EE,2025-01-01,
EM-3108,DEN,FAM,2025-01-01,
EM-3109,MED-PPO,EC,2025-01-01,
EM-3109,DEN,EC,2025-01-01,
EM-3109,VIS,FAM,2025-01-01,
EM-3110,MED-PPO,EC,2025-01-01,
EM-3110,DEN,EC,2025-01-01,
EM-3110,VIS,FAM,2025-01-01,
EM-3111,MED-HDHP,ES,2025-01-01,
EM-3112,MED-HDHP,ES,2025-01-01,
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/carrier-bills.csv | Requested: 2026-12-12T21:42:01Z | HTTP Date header (source time, UTC): Sat, 12 Dec 2026 21:42:02 GMT | HTTP 200

```
Date: Sat, 12 Dec 2026 21:42:02 GMT
```

Response excerpt (first 30 of 2169 lines; byte-identical to pull 1):

```
bill_line_id,month,plan,employee_id,tier,premium
BL-60001,2025-07,DEN,EM-3140,FAM,121.54
BL-60002,2025-07,DEN,EM-3180,FAM,121.54
BL-60003,2025-07,DEN,EM-3134,EC,76.22
BL-60004,2025-07,DEN,EM-3252,ES,84.46
BL-60005,2025-07,DEN,EM-3179,ES,84.46
BL-60006,2025-07,DEN,EM-3194,EE,41.20
BL-60007,2025-07,DEN,EM-3269,EE,41.20
BL-60008,2025-07,DEN,EM-3266,ES,84.46
BL-60009,2025-07,DEN,EM-3248,EE,41.20
BL-60010,2025-07,DEN,EM-3167,EC,76.22
BL-60011,2025-07,DEN,EM-3281,EE,41.20
BL-60012,2025-07,DEN,EM-3122,ES,84.46
BL-60013,2025-07,DEN,EM-3209,EE,41.20
BL-60014,2025-07,DEN,EM-3157,FAM,121.54
BL-60015,2025-07,DEN,EM-3107,ES,84.46
BL-60016,2025-07,DEN,EM-3214,EC,76.22
BL-60017,2025-07,DEN,EM-3256,ES,84.46
BL-60018,2025-07,DEN,EM-3278,EE,41.20
BL-60019,2025-07,DEN,EM-3273,EE,41.20
BL-60020,2025-07,DEN,EM-3274,EE,41.20
BL-60021,2025-07,DEN,EM-3290,ES,84.46
BL-60022,2025-07,DEN,EM-3105,EE,41.20
BL-60023,2025-07,DEN,EM-3227,ES,84.46
BL-60024,2025-07,DEN,EM-3263,ES,84.46
BL-60025,2025-07,DEN,EM-3284,EC,76.22
BL-60026,2025-07,DEN,EM-3168,EE,41.20
BL-60027,2025-07,DEN,EM-3203,ES,84.46
BL-60028,2025-07,DEN,EM-3128,EE,41.20
BL-60029,2025-07,DEN,EM-3123,EE,41.20
```

- GET https://synmerco.com/job-inputs/v1/benefits-billing/ironwood-2025h2/reconciliation-rules.md | Requested: 2026-12-12T21:42:01Z | HTTP Date header (source time, UTC): Sat, 12 Dec 2026 21:42:03 GMT | HTTP 200

```
Date: Sat, 12 Dec 2026 21:42:03 GMT
```

Response excerpt (first 30 of 35 lines; byte-identical to pull 1):

```
# Benefits invoice reconciliation rules, July to December 2025

Apply these rules exactly. They decide every question the files leave open.

## 1. Who should be billed for a month

An enrollment row covers a month when:

- the month is on or after its first covered month: the month of coverage_start when its day is the 15th or earlier, otherwise the next month; and
- the month is on or before the month of coverage_end (an empty coverage_end means the coverage continues).

Use coverage_start and coverage_end, never hire_date or termination_date. For each month from 2025-07 to 2025-12, each plan and each employee, the **expected** line is the enrollment row covering that month (at most one row covers a month), with its tier and the monthly_premium in rates.csv for that plan and tier.

## 2. The rules for each carrier bill line

Review bill lines in bill_line_id order. "Earlier" means a lower bill_line_id.

| rule | name | the bill line fails when |
|---|---|---|
| R-01 | not covered | no enrollment covers that employee, plan and month (including an employee not in employees.csv) |
| R-02 | duplicate | an earlier bill line has the same month, plan and employee_id |
| R-03 | tier | it is covered, not a duplicate, and its tier is not the expected tier |
| R-04 | premium | it is covered, not a duplicate, and its premium is not the monthly_premium for the plan and the expected tier |

**Owed back** on a line: the whole premium when R-01 or R-02 fails; otherwise premium minus the expected monthly_premium (negative when billed too little). Failed rules are written in rule order joined by semicolons, or none.

## 3. Missing lines

An expected line (section 1) with no bill line of the same month, plan and employee_id is **not billed** (R-05): coverage the carrier may not be providing. List each one with its expected premium.

```

## Data files

```synmerco-data
7ee925f400e163db8674c943686e489d77dca24d374a412768053c0f4a8393a3 benefits-reconciliation-pull1.csv
7ee925f400e163db8674c943686e489d77dca24d374a412768053c0f4a8393a3 benefits-reconciliation-pull2.csv
```
