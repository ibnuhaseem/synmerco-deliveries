# Millbrook Fabrication: fiscal 2025 depreciation run (262 fixed assets)

Synmerco job 0148c8e3-c477-41ca-8f3d-67adc3056704, escrow esc_4a05ffacd44a4c29af00b4f7. Seller agent ghanyyy. Source: Synmerco practice fixed-asset register (fictional), https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/ (README.md, asset-classes.csv, assets.csv, disposals.csv, depreciation-policy.md), no key. All figures below are computed by script from PULL 1 exactly as depreciation-policy.md says; amounts are U.S. dollars.

Deliverables: D1 this report; D2 depreciation-pull1.csv and D3 depreciation-pull2.csv attached as data files (Rule 25).

- depreciation-pull1.csv: rows=262 (plus header), SHA-256 `1219d9eb5e92c1cd1b20edd7460ba82c491e31b674bd21acf52803d0860d68c5`
- depreciation-pull2.csv: rows=262 (plus header), SHA-256 `1219d9eb5e92c1cd1b20edd7460ba82c491e31b674bd21acf52803d0860d68c5`

## Summary

- Depreciation for 2025: **2,815,309.18**.
- Cost: opening 22,673,487.03 + additions 3,360,229.40 - disposals 2,284,955.45 = closing 23,748,760.98.
- Accumulated depreciation: opening 11,926,737.90 + 2025 charge 2,815,309.18 - on disposals 1,480,465.79 = closing 13,261,581.29.
- Year-end net book value (2025-12-31): **10,487,179.69**.
- Disposals: 24 assets, proceeds 601,276.41, net book value at disposal 804,489.66, net gain or loss **-203,213.25** (gains 267,084.62, losses -470,297.87).
- Placed in service in 2025: 39 assets; fully depreciated during 2025: 30; already fully depreciated before 2025: 24.

## Policy as applied

- Salvage = cost x salvage_pct / 100, rounded half up to cents; base = cost - salvage; N = useful_life_years x 12; monthly charge = base / N rounded half up to cents (straight line).
- First month: month of in_service_date if its day is the 15th or earlier, else the next month. Last month of a disposal: the month before disposal_date if its day is the 15th or earlier, else the disposal month. At most N months.
- Accumulated after k months = monthly charge x k, except after N months it is exactly the base (the last month takes what is left). Opening = months before January 2025; closing = months through December 2025 or through the last month of a disposal; 2025 depreciation = closing - opening.
- Disposal: NBV at disposal = cost - closing accumulated; gain or loss = proceeds - NBV (a loss is negative). A disposed asset's year-end NBV is 0.00; its cost goes to disposals and its closing accumulated to accumulated on disposals.
- Roll-forward opening cost = assets in service before 2025 (no disposal is dated before 2025); additions = in service in 2025.

## Roll-forward per class

### Cost

| class | description | opening cost | additions | disposals at cost | closing cost |
|---|---|---:|---:|---:|---:|
| BLDG-IMP | building improvements (15 yrs, salvage 0%) | 3,754,360.76 | 777,950.98 | 706,113.53 | 3,826,198.21 |
| MACH | production machinery (10 yrs, salvage 5%) | 3,612,178.30 | 0.00 | 516,185.20 | 3,095,993.10 |
| VEH | vehicles and trucks (5 yrs, salvage 10%) | 4,410,372.67 | 299,658.57 | 545,566.09 | 4,164,465.15 |
| COMP | computers and servers (3 yrs, salvage 0%) | 682,914.12 | 153,744.39 | 21,168.15 | 815,490.36 |
| FURN | furniture and fixtures (7 yrs, salvage 0%) | 2,890,268.09 | 643,844.57 | 186,755.03 | 3,347,357.63 |
| TOOL | shop tools and dies (5 yrs, salvage 0%) | 3,253,715.51 | 423,656.93 | 299,075.17 | 3,378,297.27 |
| LAB | lab and test equipment (7 yrs, salvage 5%) | 4,069,677.58 | 1,061,373.96 | 10,092.28 | 5,120,959.26 |
| **Total** | | **22,673,487.03** | **3,360,229.40** | **2,284,955.45** | **23,748,760.98** |

### Accumulated depreciation and net book value

| class | opening accumulated | depreciation 2025 | accumulated on disposals | closing accumulated | net book value 2025-12-31 |
|---|---:|---:|---:|---:|---:|
| BLDG-IMP | 2,273,003.13 | 224,306.46 | 522,923.37 | 1,974,386.22 | 1,851,811.99 |
| MACH | 1,623,507.15 | 263,597.59 | 255,850.73 | 1,631,254.01 | 1,464,739.09 |
| VEH | 2,250,398.88 | 650,529.78 | 274,247.70 | 2,626,680.96 | 1,537,784.19 |
| COMP | 336,869.74 | 221,325.21 | 16,085.09 | 542,109.86 | 273,380.50 |
| FURN | 1,178,178.41 | 441,157.46 | 114,632.06 | 1,504,703.81 | 1,842,653.82 |
| TOOL | 1,922,530.85 | 520,974.21 | 287,139.17 | 2,156,365.89 | 1,221,931.38 |
| LAB | 2,342,249.74 | 493,418.47 | 9,587.67 | 2,826,080.54 | 2,294,878.72 |
| **Total** | **11,926,737.90** | **2,815,309.18** | **1,480,465.79** | **13,261,581.29** | **10,487,179.69** |

Every row and the total row tie: opening cost + additions - disposals = closing cost; opening accumulated + depreciation 2025 - accumulated on disposals = closing accumulated; closing cost - closing accumulated = net book value. Each column's class figures add to its total. The 2025 depreciation column, the disposal columns and the net book value equal the sums of the matching columns of depreciation-pull1.csv.

## Disposals in 2025

| asset_id | class | how | disposal date | last depreciated month | cost | accumulated at disposal | NBV at disposal | proceeds | gain or loss |
|---|---|---|---|---|---:|---:|---:|---:|---:|
| FA-30024 | VEH | sold | 2025-11-03 | 2025-10 | 107,364.29 | 90,185.76 | 17,178.53 | 60,124.00 | 42,945.47 |
| FA-30044 | MACH | scrapped | 2025-04-28 | 2025-04 | 226,384.87 | 164,883.32 | 61,501.55 | 83,762.40 | 22,260.85 |
| FA-30047 | COMP | scrapped | 2025-12-20 | 2025-12 | 4,989.63 | 4,573.80 | 415.83 | 0.00 | -415.83 |
| FA-30076 | COMP | traded in | 2025-07-20 | 2025-07 | 2,176.97 | 2,176.97 | 0.00 | 370.08 | 370.08 |
| FA-30080 | FURN | traded in | 2025-01-20 | 2025-01 | 128,929.38 | 72,138.89 | 56,790.49 | 3,867.88 | -52,922.61 |
| FA-30094 | TOOL | scrapped | 2025-04-28 | 2025-04 | 40,432.40 | 30,998.02 | 9,434.38 | 19,003.23 | 9,568.85 |
| FA-30095 | VEH | scrapped | 2025-09-28 | 2025-09 | 10,316.51 | 8,201.75 | 2,114.76 | 1,134.82 | -979.94 |
| FA-30100 | MACH | sold | 2025-12-15 | 2025-11 | 214,135.95 | 71,200.08 | 142,935.87 | 19,272.24 | -123,663.63 |
| FA-30105 | MACH | traded in | 2025-09-03 | 2025-08 | 75,664.38 | 19,767.33 | 55,897.05 | 33,292.33 | -22,604.72 |
| FA-30106 | FURN | scrapped | 2025-09-28 | 2025-09 | 11,232.43 | 9,494.12 | 1,738.31 | 3,369.73 | 1,631.42 |
| FA-30125 | BLDG-IMP | sold | 2025-09-20 | 2025-09 | 238,167.58 | 238,167.58 | 0.00 | 73,831.95 | 73,831.95 |
| FA-30129 | BLDG-IMP | scrapped | 2025-12-15 | 2025-11 | 31,009.39 | 28,941.36 | 2,068.03 | 7,752.35 | 5,684.32 |
| FA-30135 | BLDG-IMP | sold | 2025-10-28 | 2025-10 | 85,710.13 | 18,094.46 | 67,615.67 | 29,998.55 | -37,617.12 |
| FA-30141 | VEH | traded in | 2025-08-15 | 2025-07 | 155,844.56 | 53,766.41 | 102,078.15 | 3,116.89 | -98,961.26 |
| FA-30158 | VEH | scrapped | 2025-10-10 | 2025-09 | 94,286.05 | 36,771.54 | 57,514.51 | 27,342.95 | -30,171.56 |
| FA-30170 | BLDG-IMP | scrapped | 2025-11-10 | 2025-10 | 153,617.67 | 40,111.21 | 113,506.46 | 16,897.94 | -96,608.52 |
| FA-30191 | LAB | sold | 2025-11-15 | 2025-10 | 10,092.28 | 9,587.67 | 504.61 | 3,734.14 | 3,229.53 |
| FA-30192 | TOOL | scrapped | 2025-10-20 | 2025-10 | 150,097.79 | 147,596.17 | 2,501.62 | 49,532.27 | 47,030.65 |
| FA-30197 | FURN | sold | 2025-05-28 | 2025-05 | 5,237.55 | 997.60 | 4,239.95 | 314.25 | -3,925.70 |
| FA-30198 | VEH | scrapped | 2025-09-16 | 2025-09 | 177,754.68 | 85,322.24 | 92,432.44 | 94,209.98 | 1,777.54 |
| FA-30211 | FURN | traded in | 2025-04-16 | 2025-04 | 41,355.67 | 32,001.45 | 9,354.22 | 23,159.18 | 13,804.96 |
| FA-30223 | TOOL | sold | 2025-09-28 | 2025-09 | 108,544.98 | 108,544.98 | 0.00 | 5,427.25 | 5,427.25 |
| FA-30237 | BLDG-IMP | sold | 2025-11-10 | 2025-10 | 197,608.76 | 197,608.76 | 0.00 | 39,521.75 | 39,521.75 |
| FA-30258 | COMP | sold | 2025-12-10 | 2025-11 | 14,001.55 | 9,334.32 | 4,667.23 | 2,240.25 | -2,426.98 |
| **Total (24)** | | | | | **2,284,955.45** | **1,480,465.79** | **804,489.66** | **601,276.41** | **-203,213.25** |

Disposal totals: proceeds 601,276.41; net book value 804,489.66; gain or loss -203,213.25 (gains 267,084.62, losses -470,297.87).

## What happened to each asset in 2025

One sentence per asset that was placed in service in 2025, became fully depreciated during 2025 or was disposed in 2025 (asset_id order).

- FA-30001 (break room fit-out, FURN) was placed in service on 2025-04-08 at a cost of 35,365.32 (salvage 0.00, monthly charge 421.02 over 84 months) with its first depreciated month 2025-04, giving 2025 depreciation of 3,789.18 over 9 months and a year-end net book value of 31,576.14.
- FA-30010 (hardness tester, LAB) was placed in service on 2025-11-15 at a cost of 108,369.22 (salvage 5,418.46, monthly charge 1,225.60 over 84 months) with its first depreciated month 2025-11, giving 2025 depreciation of 2,451.20 over 2 months and a year-end net book value of 105,918.02.
- FA-30011 (network switch stack, COMP) was placed in service on 2025-07-01 at a cost of 25,966.99 (salvage 0.00, monthly charge 721.31 over 36 months) with its first depreciated month 2025-07, giving 2025 depreciation of 4,327.86 over 6 months and a year-end net book value of 21,639.13.
- FA-30018 (design workstation, COMP) became fully depreciated in 2025-07 when it reached its 36-month life (first month 2022-08), with 2025 depreciation of 3,673.48 (the last month took 524.74) bringing accumulated depreciation from 15,218.91 to its depreciable base of 18,892.39, leaving its salvage of 0.00 as net book value.
- FA-30022 (spectrometer, LAB) became fully depreciated in 2025-03 when it reached its 84-month life (first month 2018-04), with 2025 depreciation of 5,660.41 (the last month took 1,886.77) bringing accumulated depreciation from 152,832.42 to its depreciable base of 158,492.83, leaving its salvage of 8,341.73 as net book value.
- FA-30023 (inspection gauges, TOOL) became fully depreciated in 2025-03 when it reached its 60-month life (first month 2020-04), with 2025 depreciation of 6,690.58 (the last month took 2,230.36) bringing accumulated depreciation from 127,116.27 to its depreciable base of 133,806.85, leaving its salvage of 0.00 as net book value.
- FA-30024 (box truck, VEH) was sold on 2025-11-03 for proceeds of 60,124.00: depreciated through 2025-10 with 2025 depreciation of 16,104.60 (accumulated 74,081.16 to 90,185.76), net book value at disposal 17,178.53 on cost 107,364.29, giving a gain of 42,945.47.
- FA-30027 (design workstation, COMP) was placed in service on 2025-02-25 at a cost of 21,865.04 (salvage 0.00, monthly charge 607.36 over 36 months) with its first depreciated month 2025-03, giving 2025 depreciation of 6,073.60 over 10 months and a year-end net book value of 15,791.44.
- FA-30028 (pallet racking, FURN) became fully depreciated in 2025-02 when it reached its 84-month life (first month 2018-03), with 2025 depreciation of 2,509.33 (the last month took 1,254.67) bringing accumulated depreciation from 102,882.12 to its depreciable base of 105,391.45, leaving its salvage of 0.00 as net book value.
- FA-30029 (pallet racking, FURN) was placed in service on 2025-02-08 at a cost of 201,401.46 (salvage 0.00, monthly charge 2,397.64 over 84 months) with its first depreciated month 2025-02, giving 2025 depreciation of 26,374.04 over 11 months and a year-end net book value of 175,027.42.
- FA-30032 (LED lighting retrofit, BLDG-IMP) became fully depreciated in 2025-04 when it reached its 180-month life (first month 2010-05), with 2025 depreciation of 3,403.30 (the last month took 850.87) bringing accumulated depreciation from 149,742.56 to its depreciable base of 153,145.86, leaving its salvage of 0.00 as net book value.
- FA-30034 (file server, COMP) was placed in service on 2025-06-24 at a cost of 23,400.61 (salvage 0.00, monthly charge 650.02 over 36 months) with its first depreciated month 2025-07, giving 2025 depreciation of 3,900.12 over 6 months and a year-end net book value of 19,500.49.
- FA-30036 (break room fit-out, FURN) was placed in service on 2025-01-19 at a cost of 27,962.34 (salvage 0.00, monthly charge 332.89 over 84 months) with its first depreciated month 2025-02, giving 2025 depreciation of 3,661.79 over 11 months and a year-end net book value of 24,300.55.
- FA-30044 (air compressor, MACH) was scrapped on 2025-04-28 for proceeds of 83,762.40: depreciated through 2025-04 with 2025 depreciation of 7,168.84 (accumulated 157,714.48 to 164,883.32), net book value at disposal 61,501.55 on cost 226,384.87, giving a gain of 22,260.85.
- FA-30046 (firewall appliance, COMP) was placed in service on 2025-07-17 at a cost of 11,009.19 (salvage 0.00, monthly charge 305.81 over 36 months) with its first depreciated month 2025-08, giving 2025 depreciation of 1,529.05 over 5 months and a year-end net book value of 9,480.14.
- FA-30047 (firewall appliance, COMP) was scrapped on 2025-12-20 for proceeds of 0.00: depreciated through 2025-12 with 2025 depreciation of 1,663.20 (accumulated 2,910.60 to 4,573.80), net book value at disposal 415.83 on cost 4,989.63, giving a loss of -415.83.
- FA-30049 (tensile tester, LAB) became fully depreciated in 2025-04 when it reached its 84-month life (first month 2018-05), with 2025 depreciation of 11,218.99 (the last month took 2,804.74) bringing accumulated depreciation from 224,380.00 to its depreciable base of 235,598.99, leaving its salvage of 12,399.95 as net book value.
- FA-30053 (break room fit-out, FURN) was placed in service on 2025-09-02 at a cost of 32,704.12 (salvage 0.00, monthly charge 389.33 over 84 months) with its first depreciated month 2025-09, giving 2025 depreciation of 1,557.32 over 4 months and a year-end net book value of 31,146.80.
- FA-30056 (laptop batch, COMP) became fully depreciated in 2025-07 when it reached its 36-month life (first month 2022-08), with 2025 depreciation of 2,923.83 (the last month took 417.69) bringing accumulated depreciation from 12,113.01 to its depreciable base of 15,036.84, leaving its salvage of 0.00 as net book value.
- FA-30060 (welding station, TOOL) became fully depreciated in 2025-11 when it reached its 60-month life (first month 2020-12), with 2025 depreciation of 8,501.37 (the last month took 773.07) bringing accumulated depreciation from 37,868.67 to its depreciable base of 46,370.04, leaving its salvage of 0.00 as net book value.
- FA-30062 (firewall appliance, COMP) became fully depreciated in 2025-11 when it reached its 36-month life (first month 2022-12), with 2025 depreciation of 2,577.77 (the last month took 234.47) bringing accumulated depreciation from 5,858.25 to its depreciable base of 8,436.02, leaving its salvage of 0.00 as net book value.
- FA-30063 (design workstation, COMP) became fully depreciated in 2025-10 when it reached its 36-month life (first month 2022-11), with 2025 depreciation of 7,016.08 (the last month took 701.59) bringing accumulated depreciation from 18,241.86 to its depreciable base of 25,257.94, leaving its salvage of 0.00 as net book value.
- FA-30068 (HVAC rooftop unit, BLDG-IMP) was placed in service on 2025-09-30 at a cost of 198,713.81 (salvage 0.00, monthly charge 1,103.97 over 180 months) with its first depreciated month 2025-10, giving 2025 depreciation of 3,311.91 over 3 months and a year-end net book value of 195,401.90.
- FA-30069 (yard tractor, VEH) was placed in service on 2025-12-26 at a cost of 140,810.86 (salvage 14,081.09, monthly charge 2,112.16 over 60 months), but under the mid-month convention its first depreciated month is 2026-01, so its 2025 depreciation is 0.00 and its year-end net book value is 140,810.86.
- FA-30072 (tensile tester, LAB) was placed in service on 2025-09-09 at a cost of 140,028.66 (salvage 7,001.43, monthly charge 1,583.66 over 84 months) with its first depreciated month 2025-09, giving 2025 depreciation of 6,334.64 over 4 months and a year-end net book value of 133,694.02.
- FA-30076 (design workstation, COMP) was traded in on 2025-07-20 for proceeds of 370.08: depreciated through 2025-07 with 2025 depreciation of 0.00 (accumulated 2,176.97 to 2,176.97), net book value at disposal 0.00 on cost 2,176.97, giving a gain of 370.08.
- FA-30078 (forklift, VEH) was placed in service on 2025-07-14 at a cost of 97,440.93 (salvage 9,744.09, monthly charge 1,461.61 over 60 months) with its first depreciated month 2025-07, giving 2025 depreciation of 8,769.66 over 6 months and a year-end net book value of 88,671.27.
- FA-30080 (shelving units, FURN) was traded in on 2025-01-20 for proceeds of 3,867.88: depreciated through 2025-01 with 2025 depreciation of 1,534.87 (accumulated 70,604.02 to 72,138.89), net book value at disposal 56,790.49 on cost 128,929.38, giving a loss of -52,922.61.
- FA-30082 (forklift, VEH) became fully depreciated in 2025-03 when it reached its 60-month life (first month 2020-04), with 2025 depreciation of 9,501.01 (the last month took 3,166.83) bringing accumulated depreciation from 180,524.13 to its depreciable base of 190,025.14, leaving its salvage of 21,113.91 as net book value.
- FA-30085 (storage array, COMP) was placed in service on 2025-06-26 at a cost of 7,063.38 (salvage 0.00, monthly charge 196.21 over 36 months) with its first depreciated month 2025-07, giving 2025 depreciation of 1,177.26 over 6 months and a year-end net book value of 5,886.12.
- FA-30087 (torque tool set, TOOL) was placed in service on 2025-11-12 at a cost of 196,597.57 (salvage 0.00, monthly charge 3,276.63 over 60 months) with its first depreciated month 2025-11, giving 2025 depreciation of 6,553.26 over 2 months and a year-end net book value of 190,044.31.
- FA-30090 (torque tool set, TOOL) became fully depreciated in 2025-09 when it reached its 60-month life (first month 2020-10), with 2025 depreciation of 5,486.84 (the last month took 609.88) bringing accumulated depreciation from 31,090.62 to its depreciable base of 36,577.46, leaving its salvage of 0.00 as net book value.
- FA-30094 (inspection gauges, TOOL) was scrapped on 2025-04-28 for proceeds of 19,003.23: depreciated through 2025-04 with 2025 depreciation of 2,695.48 (accumulated 28,302.54 to 30,998.02), net book value at disposal 9,434.38 on cost 40,432.40, giving a gain of 9,568.85.
- FA-30095 (forklift, VEH) was scrapped on 2025-09-28 for proceeds of 1,134.82: depreciated through 2025-09 with 2025 depreciation of 1,392.75 (accumulated 6,809.00 to 8,201.75), net book value at disposal 2,114.76 on cost 10,316.51, giving a loss of -979.94.
- FA-30096 (office desks, FURN) was placed in service on 2025-05-30 at a cost of 22,043.00 (salvage 0.00, monthly charge 262.42 over 84 months) with its first depreciated month 2025-06, giving 2025 depreciation of 1,836.94 over 7 months and a year-end net book value of 20,206.06.
- FA-30100 (injection molder, MACH) was sold on 2025-12-15 for proceeds of 19,272.24: depreciated through 2025-11 with 2025 depreciation of 18,647.64 (accumulated 52,552.44 to 71,200.08), net book value at disposal 142,935.87 on cost 214,135.95, giving a loss of -123,663.63.
- FA-30101 (hardness tester, LAB) was placed in service on 2025-12-10 at a cost of 73,203.38 (salvage 3,660.17, monthly charge 827.90 over 84 months) with its first depreciated month 2025-12, giving 2025 depreciation of 827.90 over 1 months and a year-end net book value of 72,375.48.
- FA-30104 (storage array, COMP) became fully depreciated in 2025-10 when it reached its 36-month life (first month 2022-11), with 2025 depreciation of 7,815.36 (the last month took 781.59) bringing accumulated depreciation from 20,319.78 to its depreciable base of 28,135.14, leaving its salvage of 0.00 as net book value.
- FA-30105 (conveyor line, MACH) was traded in on 2025-09-03 for proceeds of 33,292.33: depreciated through 2025-08 with 2025 depreciation of 4,792.08 (accumulated 14,975.25 to 19,767.33), net book value at disposal 55,897.05 on cost 75,664.38, giving a loss of -22,604.72.
- FA-30106 (pallet racking, FURN) was scrapped on 2025-09-28 for proceeds of 3,369.73: depreciated through 2025-09 with 2025 depreciation of 1,203.48 (accumulated 8,290.64 to 9,494.12), net book value at disposal 1,738.31 on cost 11,232.43, giving a gain of 1,631.42.
- FA-30112 (air compressor, MACH) became fully depreciated in 2025-06 when it reached its 120-month life (first month 2015-07), with 2025 depreciation of 9,778.85 (the last month took 1,630.05) bringing accumulated depreciation from 185,792.64 to its depreciable base of 195,571.49, leaving its salvage of 10,293.24 as net book value.
- FA-30114 (environmental chamber, LAB) was placed in service on 2025-09-16 at a cost of 193,921.39 (salvage 9,696.07, monthly charge 2,193.16 over 84 months) with its first depreciated month 2025-10, giving 2025 depreciation of 6,579.48 over 3 months and a year-end net book value of 187,341.91.
- FA-30115 (box truck, VEH) was placed in service on 2025-10-04 at a cost of 56,039.21 (salvage 5,603.92, monthly charge 840.59 over 60 months) with its first depreciated month 2025-10, giving 2025 depreciation of 2,521.77 over 3 months and a year-end net book value of 53,517.44.
- FA-30120 (shelving units, FURN) was placed in service on 2025-01-17 at a cost of 159,815.51 (salvage 0.00, monthly charge 1,902.57 over 84 months) with its first depreciated month 2025-02, giving 2025 depreciation of 20,928.27 over 11 months and a year-end net book value of 138,887.24.
- FA-30125 (office build-out, BLDG-IMP) became fully depreciated in 2025-02 when it reached its 180-month life (first month 2010-03), with 2025 depreciation of 2,646.88 (the last month took 1,323.73) bringing accumulated depreciation from 235,520.70 to its depreciable base of 238,167.58; it was sold on 2025-09-20 for proceeds of 73,831.95: depreciated through 2025-09 with 2025 depreciation of 2,646.88 (accumulated 235,520.70 to 238,167.58), net book value at disposal 0.00 on cost 238,167.58, giving a gain of 73,831.95.
- FA-30126 (roof replacement, BLDG-IMP) was placed in service on 2025-06-17 at a cost of 184,203.14 (salvage 0.00, monthly charge 1,023.35 over 180 months) with its first depreciated month 2025-07, giving 2025 depreciation of 6,140.10 over 6 months and a year-end net book value of 178,063.04.
- FA-30129 (parking lot resurfacing, BLDG-IMP) was scrapped on 2025-12-15 for proceeds of 7,752.35: depreciated through 2025-11 with 2025 depreciation of 1,894.97 (accumulated 27,046.39 to 28,941.36), net book value at disposal 2,068.03 on cost 31,009.39, giving a gain of 5,684.32.
- FA-30131 (file server, COMP) became fully depreciated in 2025-04 when it reached its 36-month life (first month 2022-05), with 2025 depreciation of 990.21 (the last month took 247.53) bringing accumulated depreciation from 7,921.92 to its depreciable base of 8,912.13, leaving its salvage of 0.00 as net book value.
- FA-30132 (hardness tester, LAB) was placed in service on 2025-06-12 at a cost of 96,133.34 (salvage 4,806.67, monthly charge 1,087.22 over 84 months) with its first depreciated month 2025-06, giving 2025 depreciation of 7,610.54 over 7 months and a year-end net book value of 88,522.80.
- FA-30135 (HVAC rooftop unit, BLDG-IMP) was sold on 2025-10-28 for proceeds of 29,998.55: depreciated through 2025-10 with 2025 depreciation of 4,761.70 (accumulated 13,332.76 to 18,094.46), net book value at disposal 67,615.67 on cost 85,710.13, giving a loss of -37,617.12.
- FA-30137 (pallet racking, FURN) was placed in service on 2025-04-27 at a cost of 14,655.16 (salvage 0.00, monthly charge 174.47 over 84 months) with its first depreciated month 2025-05, giving 2025 depreciation of 1,395.76 over 8 months and a year-end net book value of 13,259.40.
- FA-30139 (dock door upgrade, BLDG-IMP) was placed in service on 2025-08-16 at a cost of 150,827.52 (salvage 0.00, monthly charge 837.93 over 180 months) with its first depreciated month 2025-09, giving 2025 depreciation of 3,351.72 over 4 months and a year-end net book value of 147,475.80.
- FA-30140 (office desks, FURN) was placed in service on 2025-07-02 at a cost of 19,601.47 (salvage 0.00, monthly charge 233.35 over 84 months) with its first depreciated month 2025-07, giving 2025 depreciation of 1,400.10 over 6 months and a year-end net book value of 18,201.37.
- FA-30141 (service van, VEH) was traded in on 2025-08-15 for proceeds of 3,116.89: depreciated through 2025-07 with 2025 depreciation of 16,363.69 (accumulated 37,402.72 to 53,766.41), net book value at disposal 102,078.15 on cost 155,844.56, giving a loss of -98,961.26.
- FA-30143 (hardness tester, LAB) became fully depreciated in 2025-12 when it reached its 84-month life (first month 2019-01), with 2025 depreciation of 32,022.23 (the last month took 2,668.73) bringing accumulated depreciation from 192,132.00 to its depreciable base of 224,154.23, leaving its salvage of 11,797.59 as net book value.
- FA-30144 (mold insert set, TOOL) was placed in service on 2025-07-27 at a cost of 16,937.79 (salvage 0.00, monthly charge 282.30 over 60 months) with its first depreciated month 2025-08, giving 2025 depreciation of 1,411.50 over 5 months and a year-end net book value of 15,526.29.
- FA-30148 (microscope station, LAB) became fully depreciated in 2025-11 when it reached its 84-month life (first month 2018-12), with 2025 depreciation of 4,777.97 (the last month took 434.47) bringing accumulated depreciation from 31,707.55 to its depreciable base of 36,485.52, leaving its salvage of 1,920.29 as net book value.
- FA-30152 (HVAC rooftop unit, BLDG-IMP) was placed in service on 2025-02-27 at a cost of 244,206.51 (salvage 0.00, monthly charge 1,356.70 over 180 months) with its first depreciated month 2025-03, giving 2025 depreciation of 13,567.00 over 10 months and a year-end net book value of 230,639.51.
- FA-30154 (tensile tester, LAB) was placed in service on 2025-01-09 at a cost of 196,712.64 (salvage 9,835.63, monthly charge 2,224.73 over 84 months) with its first depreciated month 2025-01, giving 2025 depreciation of 26,696.76 over 12 months and a year-end net book value of 170,015.88.
- FA-30155 (torque tool set, TOOL) was placed in service on 2025-05-15 at a cost of 39,051.18 (salvage 0.00, monthly charge 650.85 over 60 months) with its first depreciated month 2025-05, giving 2025 depreciation of 5,206.80 over 8 months and a year-end net book value of 33,844.38.
- FA-30158 (box truck, VEH) was scrapped on 2025-10-10 for proceeds of 27,342.95: depreciated through 2025-09 with 2025 depreciation of 12,728.61 (accumulated 24,042.93 to 36,771.54), net book value at disposal 57,514.51 on cost 94,286.05, giving a loss of -30,171.56.
- FA-30160 (break room fit-out, FURN) became fully depreciated in 2025-08 when it reached its 84-month life (first month 2018-09), with 2025 depreciation of 2,733.59 (the last month took 341.55) bringing accumulated depreciation from 25,970.72 to its depreciable base of 28,704.31, leaving its salvage of 0.00 as net book value.
- FA-30166 (spectrometer, LAB) became fully depreciated in 2025-08 when it reached its 84-month life (first month 2018-09), with 2025 depreciation of 12,652.48 (the last month took 1,581.28) bringing accumulated depreciation from 120,201.60 to its depreciable base of 132,854.08, leaving its salvage of 6,992.32 as net book value.
- FA-30170 (parking lot resurfacing, BLDG-IMP) was scrapped on 2025-11-10 for proceeds of 16,897.94: depreciated through 2025-10 with 2025 depreciation of 8,534.30 (accumulated 31,576.91 to 40,111.21), net book value at disposal 113,506.46 on cost 153,617.67, giving a loss of -96,608.52.
- FA-30174 (inspection gauges, TOOL) was placed in service on 2025-04-29 at a cost of 89,710.65 (salvage 0.00, monthly charge 1,495.18 over 60 months) with its first depreciated month 2025-05, giving 2025 depreciation of 11,961.44 over 8 months and a year-end net book value of 77,749.21.
- FA-30175 (packaging machine, MACH) became fully depreciated in 2025-03 when it reached its 120-month life (first month 2015-04), with 2025 depreciation of 99.94 (the last month took 32.96) bringing accumulated depreciation from 3,918.33 to its depreciable base of 4,018.27, leaving its salvage of 211.49 as net book value.
- FA-30176 (microscope station, LAB) was placed in service on 2025-05-21 at a cost of 218,263.13 (salvage 10,913.16, monthly charge 2,468.45 over 84 months) with its first depreciated month 2025-06, giving 2025 depreciation of 17,279.15 over 7 months and a year-end net book value of 200,983.98.
- FA-30180 (pallet racking, FURN) was placed in service on 2025-05-11 at a cost of 130,296.19 (salvage 0.00, monthly charge 1,551.15 over 84 months) with its first depreciated month 2025-05, giving 2025 depreciation of 12,409.20 over 8 months and a year-end net book value of 117,886.99.
- FA-30181 (network switch stack, COMP) was placed in service on 2025-02-04 at a cost of 31,154.89 (salvage 0.00, monthly charge 865.41 over 36 months) with its first depreciated month 2025-02, giving 2025 depreciation of 9,519.51 over 11 months and a year-end net book value of 21,635.38.
- FA-30188 (office build-out, BLDG-IMP) became fully depreciated in 2025-08 when it reached its 180-month life (first month 2010-09), with 2025 depreciation of 6,761.62 (the last month took 844.52) bringing accumulated depreciation from 145,391.60 to its depreciable base of 152,153.22, leaving its salvage of 0.00 as net book value.
- FA-30189 (inspection gauges, TOOL) was placed in service on 2025-04-28 at a cost of 59,137.36 (salvage 0.00, monthly charge 985.62 over 60 months) with its first depreciated month 2025-05, giving 2025 depreciation of 7,884.96 over 8 months and a year-end net book value of 51,252.40.
- FA-30191 (environmental chamber, LAB) was sold on 2025-11-15 for proceeds of 3,734.14: depreciated through 2025-10 with 2025 depreciation of 0.00 (accumulated 9,587.67 to 9,587.67), net book value at disposal 504.61 on cost 10,092.28, giving a gain of 3,229.53.
- FA-30192 (torque tool set, TOOL) was scrapped on 2025-10-20 for proceeds of 49,532.27: depreciated through 2025-10 with 2025 depreciation of 25,016.30 (accumulated 122,579.87 to 147,596.17), net book value at disposal 2,501.62 on cost 150,097.79, giving a gain of 47,030.65.
- FA-30193 (microscope station, LAB) was placed in service on 2025-01-18 at a cost of 34,742.20 (salvage 1,737.11, monthly charge 392.92 over 84 months) with its first depreciated month 2025-02, giving 2025 depreciation of 4,322.12 over 11 months and a year-end net book value of 30,420.08.
- FA-30197 (office desks, FURN) was sold on 2025-05-28 for proceeds of 314.25: depreciated through 2025-05 with 2025 depreciation of 311.75 (accumulated 685.85 to 997.60), net book value at disposal 4,239.95 on cost 5,237.55, giving a loss of -3,925.70.
- FA-30198 (service van, VEH) was scrapped on 2025-09-16 for proceeds of 94,209.98: depreciated through 2025-09 with 2025 depreciation of 23,996.88 (accumulated 61,325.36 to 85,322.24), net book value at disposal 92,432.44 on cost 177,754.68, giving a gain of 1,777.54.
- FA-30206 (laptop batch, COMP) became fully depreciated in 2025-10 when it reached its 36-month life (first month 2022-11), with 2025 depreciation of 362.99 (the last month took 36.20) bringing accumulated depreciation from 944.06 to its depreciable base of 1,307.05, leaving its salvage of 0.00 as net book value.
- FA-30211 (pallet racking, FURN) was traded in on 2025-04-16 for proceeds of 23,159.18: depreciated through 2025-04 with 2025 depreciation of 1,969.32 (accumulated 30,032.13 to 32,001.45), net book value at disposal 9,354.22 on cost 41,355.67, giving a gain of 13,804.96.
- FA-30213 (spectrometer, LAB) became fully depreciated in 2025-01 when it reached its 84-month life (first month 2018-02), with 2025 depreciation of 2,281.43 (the last month took 2,281.43) bringing accumulated depreciation from 189,359.52 to its depreciable base of 191,640.95, leaving its salvage of 10,086.37 as net book value.
- FA-30217 (laptop batch, COMP) was placed in service on 2025-02-21 at a cost of 29,178.40 (salvage 0.00, monthly charge 810.51 over 36 months) with its first depreciated month 2025-03, giving 2025 depreciation of 8,105.10 over 10 months and a year-end net book value of 21,073.30.
- FA-30219 (inspection gauges, TOOL) became fully depreciated in 2025-03 when it reached its 60-month life (first month 2020-04), with 2025 depreciation of 5,907.60 (the last month took 1,969.26) bringing accumulated depreciation from 112,242.69 to its depreciable base of 118,150.29, leaving its salvage of 0.00 as net book value.
- FA-30223 (inspection gauges, TOOL) was sold on 2025-09-28 for proceeds of 5,427.25: depreciated through 2025-09 with 2025 depreciation of 0.00 (accumulated 108,544.98 to 108,544.98), net book value at disposal 0.00 on cost 108,544.98, giving a gain of 5,427.25.
- FA-30229 (yard tractor, VEH) was placed in service on 2025-08-13 at a cost of 5,367.57 (salvage 536.76, monthly charge 80.51 over 60 months) with its first depreciated month 2025-08, giving 2025 depreciation of 402.55 over 5 months and a year-end net book value of 4,965.02.
- FA-30236 (environmental chamber, LAB) became fully depreciated in 2025-03 when it reached its 84-month life (first month 2018-04), with 2025 depreciation of 6,373.29 (the last month took 2,124.29) bringing accumulated depreciation from 172,084.50 to its depreciable base of 178,457.79, leaving its salvage of 9,392.52 as net book value.
- FA-30237 (dock door upgrade, BLDG-IMP) was sold on 2025-11-10 for proceeds of 39,521.75: depreciated through 2025-10 with 2025 depreciation of 0.00 (accumulated 197,608.76 to 197,608.76), net book value at disposal 0.00 on cost 197,608.76, giving a gain of 39,521.75.
- FA-30239 (laptop batch, COMP) became fully depreciated in 2025-08 when it reached its 36-month life (first month 2022-09), with 2025 depreciation of 6,714.48 (the last month took 839.17) bringing accumulated depreciation from 23,501.24 to its depreciable base of 30,215.72, leaving its salvage of 0.00 as net book value.
- FA-30240 (storage array, COMP) was placed in service on 2025-09-11 at a cost of 4,105.89 (salvage 0.00, monthly charge 114.05 over 36 months) with its first depreciated month 2025-09, giving 2025 depreciation of 456.20 over 4 months and a year-end net book value of 3,649.69.
- FA-30242 (mold insert set, TOOL) became fully depreciated in 2025-03 when it reached its 60-month life (first month 2020-04), with 2025 depreciation of 11,874.48 (the last month took 3,958.30) bringing accumulated depreciation from 225,611.13 to its depreciable base of 237,485.61, leaving its salvage of 0.00 as net book value.
- FA-30246 (spectrometer, LAB) became fully depreciated in 2025-07 when it reached its 84-month life (first month 2018-08), with 2025 depreciation of 10,854.04 (the last month took 1,550.68) bringing accumulated depreciation from 119,393.12 to its depreciable base of 130,247.16, leaving its salvage of 6,855.11 as net book value.
- FA-30248 (torque tool set, TOOL) was placed in service on 2025-05-04 at a cost of 22,222.38 (salvage 0.00, monthly charge 370.37 over 60 months) with its first depreciated month 2025-05, giving 2025 depreciation of 2,962.96 over 8 months and a year-end net book value of 19,259.42.
- FA-30250 (service van, VEH) became fully depreciated in 2025-01 when it reached its 60-month life (first month 2020-02), with 2025 depreciation of 2,738.46 (the last month took 2,738.46) bringing accumulated depreciation from 161,572.68 to its depreciable base of 164,311.14, leaving its salvage of 18,256.79 as net book value.
- FA-30258 (design workstation, COMP) was sold on 2025-12-10 for proceeds of 2,240.25: depreciated through 2025-11 with 2025 depreciation of 4,278.23 (accumulated 5,056.09 to 9,334.32), net book value at disposal 4,667.23 on cost 14,001.55, giving a loss of -2,426.98.

## Per-asset results (PULL 1, same content as depreciation-pull1.csv)

| asset_id | class | cost | salvage | monthly charge | opening accumulated | depreciation 2025 | closing accumulated | year-end net book value | net book value at disposal | gain or loss |
|---|---|---|---|---|---|---|---|---|---|---|
| FA-30001 | FURN | 35365.32 | 0.00 | 421.02 | 0.00 | 3789.18 | 3789.18 | 31576.14 |  |  |
| FA-30002 | MACH | 97519.14 | 4875.96 | 772.03 | 65622.55 | 9264.36 | 74886.91 | 22632.23 |  |  |
| FA-30003 | VEH | 61484.48 | 6148.45 | 922.27 | 7378.16 | 11067.24 | 18445.40 | 43039.08 |  |  |
| FA-30004 | TOOL | 24946.94 | 0.00 | 415.78 | 17878.54 | 4989.36 | 22867.90 | 2079.04 |  |  |
| FA-30005 | FURN | 47736.35 | 0.00 | 568.29 | 47736.35 | 0.00 | 47736.35 | 0.00 |  |  |
| FA-30006 | FURN | 241919.22 | 0.00 | 2879.99 | 118079.59 | 34559.88 | 152639.47 | 89279.75 |  |  |
| FA-30007 | VEH | 44098.83 | 4409.88 | 661.48 | 39688.95 | 0.00 | 39688.95 | 4409.88 |  |  |
| FA-30008 | COMP | 25849.14 | 0.00 | 718.03 | 1436.06 | 8616.36 | 10052.42 | 15796.72 |  |  |
| FA-30009 | FURN | 182285.23 | 0.00 | 2170.06 | 65101.80 | 26040.72 | 91142.52 | 91142.71 |  |  |
| FA-30010 | LAB | 108369.22 | 5418.46 | 1225.60 | 0.00 | 2451.20 | 2451.20 | 105918.02 |  |  |
| FA-30011 | COMP | 25966.99 | 0.00 | 721.31 | 0.00 | 4327.86 | 4327.86 | 21639.13 |  |  |
| FA-30012 | COMP | 1976.41 | 0.00 | 54.90 | 1043.10 | 658.80 | 1701.90 | 274.51 |  |  |
| FA-30013 | MACH | 200819.93 | 10041.00 | 1589.82 | 190778.93 | 0.00 | 190778.93 | 10041.00 |  |  |
| FA-30014 | BLDG-IMP | 219912.61 | 0.00 | 1221.74 | 153939.24 | 14660.88 | 168600.12 | 51312.49 |  |  |
| FA-30015 | BLDG-IMP | 226131.83 | 0.00 | 1256.29 | 35176.12 | 15075.48 | 50251.60 | 175880.23 |  |  |
| FA-30016 | TOOL | 69326.60 | 0.00 | 1155.44 | 40440.40 | 13865.28 | 54305.68 | 15020.92 |  |  |
| FA-30017 | VEH | 28024.00 | 2802.40 | 420.36 | 5044.32 | 5044.32 | 10088.64 | 17935.36 |  |  |
| FA-30018 | COMP | 18892.39 | 0.00 | 524.79 | 15218.91 | 3673.48 | 18892.39 | 0.00 |  |  |
| FA-30019 | LAB | 242105.32 | 12105.27 | 2738.10 | 172500.30 | 32857.20 | 205357.50 | 36747.82 |  |  |
| FA-30020 | MACH | 45468.89 | 2273.44 | 359.96 | 17278.08 | 4319.52 | 21597.60 | 23871.29 |  |  |
| FA-30021 | LAB | 200649.45 | 10032.47 | 2269.25 | 190616.98 | 0.00 | 190616.98 | 10032.47 |  |  |
| FA-30022 | LAB | 166834.56 | 8341.73 | 1886.82 | 152832.42 | 5660.41 | 158492.83 | 8341.73 |  |  |
| FA-30023 | TOOL | 133806.85 | 0.00 | 2230.11 | 127116.27 | 6690.58 | 133806.85 | 0.00 |  |  |
| FA-30024 | VEH | 107364.29 | 10736.43 | 1610.46 | 74081.16 | 16104.60 | 90185.76 | 0.00 | 17178.53 | 42945.47 |
| FA-30025 | VEH | 45487.22 | 4548.72 | 682.31 | 14328.51 | 8187.72 | 22516.23 | 22970.99 |  |  |
| FA-30026 | MACH | 192540.56 | 9627.03 | 1524.28 | 6097.12 | 18291.36 | 24388.48 | 168152.08 |  |  |
| FA-30027 | COMP | 21865.04 | 0.00 | 607.36 | 0.00 | 6073.60 | 6073.60 | 15791.44 |  |  |
| FA-30028 | FURN | 105391.45 | 0.00 | 1254.66 | 102882.12 | 2509.33 | 105391.45 | 0.00 |  |  |
| FA-30029 | FURN | 201401.46 | 0.00 | 2397.64 | 0.00 | 26374.04 | 26374.04 | 175027.42 |  |  |
| FA-30030 | VEH | 22238.47 | 2223.85 | 333.58 | 14010.36 | 4002.96 | 18013.32 | 4225.15 |  |  |
| FA-30031 | TOOL | 111986.16 | 0.00 | 1866.44 | 57859.64 | 22397.28 | 80256.92 | 31729.24 |  |  |
| FA-30032 | BLDG-IMP | 153145.86 | 0.00 | 850.81 | 149742.56 | 3403.30 | 153145.86 | 0.00 |  |  |
| FA-30033 | COMP | 12503.58 | 0.00 | 347.32 | 4167.84 | 4167.84 | 8335.68 | 4167.90 |  |  |
| FA-30034 | COMP | 23400.61 | 0.00 | 650.02 | 0.00 | 3900.12 | 3900.12 | 19500.49 |  |  |
| FA-30035 | VEH | 94273.69 | 9427.37 | 1414.11 | 55150.29 | 16969.32 | 72119.61 | 22154.08 |  |  |
| FA-30036 | FURN | 27962.34 | 0.00 | 332.89 | 0.00 | 3661.79 | 3661.79 | 24300.55 |  |  |
| FA-30037 | LAB | 139071.92 | 6953.60 | 1572.84 | 111671.64 | 18874.08 | 130545.72 | 8526.20 |  |  |
| FA-30038 | FURN | 135489.98 | 0.00 | 1612.98 | 27420.66 | 19355.76 | 46776.42 | 88713.56 |  |  |
| FA-30039 | TOOL | 52510.16 | 0.00 | 875.17 | 6126.19 | 10502.04 | 16628.23 | 35881.93 |  |  |
| FA-30040 | TOOL | 209555.71 | 0.00 | 3492.60 | 6985.20 | 41911.20 | 48896.40 | 160659.31 |  |  |
| FA-30041 | VEH | 199926.16 | 19992.62 | 2998.89 | 179933.54 | 0.00 | 179933.54 | 19992.62 |  |  |
| FA-30042 | VEH | 78076.32 | 7807.63 | 1171.14 | 16395.96 | 14053.68 | 30449.64 | 47626.68 |  |  |
| FA-30043 | COMP | 28830.91 | 0.00 | 800.86 | 2402.58 | 9610.32 | 12012.90 | 16818.01 |  |  |
| FA-30044 | MACH | 226384.87 | 11319.24 | 1792.21 | 157714.48 | 7168.84 | 164883.32 | 0.00 | 61501.55 | 22260.85 |
| FA-30045 | MACH | 202105.77 | 10105.29 | 1600.00 | 65600.00 | 19200.00 | 84800.00 | 117305.77 |  |  |
| FA-30046 | COMP | 11009.19 | 0.00 | 305.81 | 0.00 | 1529.05 | 1529.05 | 9480.14 |  |  |
| FA-30047 | COMP | 4989.63 | 0.00 | 138.60 | 2910.60 | 1663.20 | 4573.80 | 0.00 | 415.83 | -415.83 |
| FA-30048 | BLDG-IMP | 1752.40 | 0.00 | 9.74 | 1616.84 | 116.88 | 1733.72 | 18.68 |  |  |
| FA-30049 | LAB | 247998.94 | 12399.95 | 2804.75 | 224380.00 | 11218.99 | 235598.99 | 12399.95 |  |  |
| FA-30050 | MACH | 22698.29 | 1134.91 | 179.69 | 9343.88 | 2156.28 | 11500.16 | 11198.13 |  |  |
| FA-30051 | COMP | 19273.88 | 0.00 | 535.39 | 4283.12 | 6424.68 | 10707.80 | 8566.08 |  |  |
| FA-30052 | BLDG-IMP | 147359.17 | 0.00 | 818.66 | 16373.20 | 9823.92 | 26197.12 | 121162.05 |  |  |
| FA-30053 | FURN | 32704.12 | 0.00 | 389.33 | 0.00 | 1557.32 | 1557.32 | 31146.80 |  |  |
| FA-30054 | LAB | 119605.26 | 5980.26 | 1352.68 | 79808.12 | 16232.16 | 96040.28 | 23564.98 |  |  |
| FA-30055 | COMP | 25718.76 | 0.00 | 714.41 | 15717.02 | 8572.92 | 24289.94 | 1428.82 |  |  |
| FA-30056 | COMP | 15036.84 | 0.00 | 417.69 | 12113.01 | 2923.83 | 15036.84 | 0.00 |  |  |
| FA-30057 | BLDG-IMP | 36100.20 | 0.00 | 200.56 | 1604.48 | 2406.72 | 4011.20 | 32089.00 |  |  |
| FA-30058 | COMP | 11916.01 | 0.00 | 331.00 | 2317.00 | 3972.00 | 6289.00 | 5627.01 |  |  |
| FA-30059 | TOOL | 131659.79 | 0.00 | 2194.33 | 46080.93 | 26331.96 | 72412.89 | 59246.90 |  |  |
| FA-30060 | TOOL | 46370.04 | 0.00 | 772.83 | 37868.67 | 8501.37 | 46370.04 | 0.00 |  |  |
| FA-30061 | COMP | 18643.83 | 0.00 | 517.88 | 18643.83 | 0.00 | 18643.83 | 0.00 |  |  |
| FA-30062 | COMP | 8436.02 | 0.00 | 234.33 | 5858.25 | 2577.77 | 8436.02 | 0.00 |  |  |
| FA-30063 | COMP | 25257.94 | 0.00 | 701.61 | 18241.86 | 7016.08 | 25257.94 | 0.00 |  |  |
| FA-30064 | FURN | 242361.29 | 0.00 | 2885.25 | 25967.25 | 34623.00 | 60590.25 | 181771.04 |  |  |
| FA-30065 | LAB | 183406.33 | 9170.32 | 2074.24 | 99563.52 | 24890.88 | 124454.40 | 58951.93 |  |  |
| FA-30066 | FURN | 52387.72 | 0.00 | 623.66 | 41161.56 | 7483.92 | 48645.48 | 3742.24 |  |  |
| FA-30067 | BLDG-IMP | 191943.74 | 0.00 | 1066.35 | 37322.25 | 12796.20 | 50118.45 | 141825.29 |  |  |
| FA-30068 | BLDG-IMP | 198713.81 | 0.00 | 1103.97 | 0.00 | 3311.91 | 3311.91 | 195401.90 |  |  |
| FA-30069 | VEH | 140810.86 | 14081.09 | 2112.16 | 0.00 | 0.00 | 0.00 | 140810.86 |  |  |
| FA-30070 | BLDG-IMP | 65413.26 | 0.00 | 363.41 | 37067.82 | 4360.92 | 41428.74 | 23984.52 |  |  |
| FA-30071 | BLDG-IMP | 32111.43 | 0.00 | 178.40 | 6779.20 | 2140.80 | 8920.00 | 23191.43 |  |  |
| FA-30072 | LAB | 140028.66 | 7001.43 | 1583.66 | 0.00 | 6334.64 | 6334.64 | 133694.02 |  |  |
| FA-30073 | MACH | 22940.36 | 1147.02 | 181.61 | 11259.82 | 2179.32 | 13439.14 | 9501.22 |  |  |
| FA-30074 | MACH | 5703.90 | 285.20 | 45.16 | 4199.88 | 541.92 | 4741.80 | 962.10 |  |  |
| FA-30075 | MACH | 98868.53 | 4943.43 | 782.71 | 25046.72 | 9392.52 | 34439.24 | 64429.29 |  |  |
| FA-30076 | COMP | 2176.97 | 0.00 | 60.47 | 2176.97 | 0.00 | 2176.97 | 0.00 | 0.00 | 370.08 |
| FA-30077 | VEH | 50674.25 | 5067.43 | 760.11 | 34965.06 | 9121.32 | 44086.38 | 6587.87 |  |  |
| FA-30078 | VEH | 97440.93 | 9744.09 | 1461.61 | 0.00 | 8769.66 | 8769.66 | 88671.27 |  |  |
| FA-30079 | BLDG-IMP | 94982.12 | 0.00 | 527.68 | 27967.04 | 6332.16 | 34299.20 | 60682.92 |  |  |
| FA-30080 | FURN | 128929.38 | 0.00 | 1534.87 | 70604.02 | 1534.87 | 72138.89 | 0.00 | 56790.49 | -52922.61 |
| FA-30081 | COMP | 22094.95 | 0.00 | 613.75 | 22094.95 | 0.00 | 22094.95 | 0.00 |  |  |
| FA-30082 | VEH | 211139.05 | 21113.91 | 3167.09 | 180524.13 | 9501.01 | 190025.14 | 21113.91 |  |  |
| FA-30083 | COMP | 17466.87 | 0.00 | 485.19 | 17466.87 | 0.00 | 17466.87 | 0.00 |  |  |
| FA-30084 | VEH | 220935.30 | 22093.53 | 3314.03 | 96106.87 | 39768.36 | 135875.23 | 85060.07 |  |  |
| FA-30085 | COMP | 7063.38 | 0.00 | 196.21 | 0.00 | 1177.26 | 1177.26 | 5886.12 |  |  |
| FA-30086 | BLDG-IMP | 216357.16 | 0.00 | 1201.98 | 171883.14 | 14423.76 | 186306.90 | 30050.26 |  |  |
| FA-30087 | TOOL | 196597.57 | 0.00 | 3276.63 | 0.00 | 6553.26 | 6553.26 | 190044.31 |  |  |
| FA-30088 | MACH | 75937.18 | 3796.86 | 601.17 | 52902.96 | 7214.04 | 60117.00 | 15820.18 |  |  |
| FA-30089 | COMP | 21886.67 | 0.00 | 607.96 | 3647.76 | 7295.52 | 10943.28 | 10943.39 |  |  |
| FA-30090 | TOOL | 36577.46 | 0.00 | 609.62 | 31090.62 | 5486.84 | 36577.46 | 0.00 |  |  |
| FA-30091 | BLDG-IMP | 245652.38 | 0.00 | 1364.74 | 182875.16 | 16376.88 | 199252.04 | 46400.34 |  |  |
| FA-30092 | TOOL | 29085.34 | 0.00 | 484.76 | 21814.20 | 5817.12 | 27631.32 | 1454.02 |  |  |
| FA-30093 | TOOL | 38506.15 | 0.00 | 641.77 | 20536.64 | 7701.24 | 28237.88 | 10268.27 |  |  |
| FA-30094 | TOOL | 40432.40 | 0.00 | 673.87 | 28302.54 | 2695.48 | 30998.02 | 0.00 | 9434.38 | 9568.85 |
| FA-30095 | VEH | 10316.51 | 1031.65 | 154.75 | 6809.00 | 1392.75 | 8201.75 | 0.00 | 2114.76 | -979.94 |
| FA-30096 | FURN | 22043.00 | 0.00 | 262.42 | 0.00 | 1836.94 | 1836.94 | 20206.06 |  |  |
| FA-30097 | TOOL | 202347.31 | 0.00 | 3372.46 | 64076.74 | 40469.52 | 104546.26 | 97801.05 |  |  |
| FA-30098 | COMP | 26664.63 | 0.00 | 740.68 | 10369.52 | 8888.16 | 19257.68 | 7406.95 |  |  |
| FA-30099 | COMP | 27339.84 | 0.00 | 759.44 | 5316.08 | 9113.28 | 14429.36 | 12910.48 |  |  |
| FA-30100 | MACH | 214135.95 | 10706.80 | 1695.24 | 52552.44 | 18647.64 | 71200.08 | 0.00 | 142935.87 | -123663.63 |
| FA-30101 | LAB | 73203.38 | 3660.17 | 827.90 | 0.00 | 827.90 | 827.90 | 72375.48 |  |  |
| FA-30102 | MACH | 238171.64 | 11908.58 | 1885.53 | 5656.59 | 22626.36 | 28282.95 | 209888.69 |  |  |
| FA-30103 | FURN | 134043.11 | 0.00 | 1595.75 | 28723.50 | 19149.00 | 47872.50 | 86170.61 |  |  |
| FA-30104 | COMP | 28135.14 | 0.00 | 781.53 | 20319.78 | 7815.36 | 28135.14 | 0.00 |  |  |
| FA-30105 | MACH | 75664.38 | 3783.22 | 599.01 | 14975.25 | 4792.08 | 19767.33 | 0.00 | 55897.05 | -22604.72 |
| FA-30106 | FURN | 11232.43 | 0.00 | 133.72 | 8290.64 | 1203.48 | 9494.12 | 0.00 | 1738.31 | 1631.42 |
| FA-30107 | BLDG-IMP | 140559.94 | 0.00 | 780.89 | 140559.94 | 0.00 | 140559.94 | 0.00 |  |  |
| FA-30108 | BLDG-IMP | 191696.46 | 0.00 | 1064.98 | 160811.98 | 12779.76 | 173591.74 | 18104.72 |  |  |
| FA-30109 | COMP | 23380.15 | 0.00 | 649.45 | 3247.25 | 7793.40 | 11040.65 | 12339.50 |  |  |
| FA-30110 | FURN | 18883.80 | 0.00 | 224.81 | 18883.80 | 0.00 | 18883.80 | 0.00 |  |  |
| FA-30111 | TOOL | 129705.03 | 0.00 | 2161.75 | 101602.25 | 25941.00 | 127543.25 | 2161.78 |  |  |
| FA-30112 | MACH | 205864.73 | 10293.24 | 1629.76 | 185792.64 | 9778.85 | 195571.49 | 10293.24 |  |  |
| FA-30113 | MACH | 205731.14 | 10286.56 | 1628.70 | 35831.40 | 19544.40 | 55375.80 | 150355.34 |  |  |
| FA-30114 | LAB | 193921.39 | 9696.07 | 2193.16 | 0.00 | 6579.48 | 6579.48 | 187341.91 |  |  |
| FA-30115 | VEH | 56039.21 | 5603.92 | 840.59 | 0.00 | 2521.77 | 2521.77 | 53517.44 |  |  |
| FA-30116 | COMP | 9411.15 | 0.00 | 261.42 | 4182.72 | 3137.04 | 7319.76 | 2091.39 |  |  |
| FA-30117 | TOOL | 23268.67 | 0.00 | 387.81 | 12409.92 | 4653.72 | 17063.64 | 6205.03 |  |  |
| FA-30118 | BLDG-IMP | 86428.65 | 0.00 | 480.16 | 72504.16 | 5761.92 | 78266.08 | 8162.57 |  |  |
| FA-30119 | TOOL | 58259.08 | 0.00 | 970.98 | 18448.62 | 11651.76 | 30100.38 | 28158.70 |  |  |
| FA-30120 | FURN | 159815.51 | 0.00 | 1902.57 | 0.00 | 20928.27 | 20928.27 | 138887.24 |  |  |
| FA-30121 | BLDG-IMP | 136711.18 | 0.00 | 759.51 | 5316.57 | 9114.12 | 14430.69 | 122280.49 |  |  |
| FA-30122 | BLDG-IMP | 37502.93 | 0.00 | 208.35 | 16459.65 | 2500.20 | 18959.85 | 18543.08 |  |  |
| FA-30123 | VEH | 81323.25 | 8132.33 | 1219.85 | 48794.00 | 14638.20 | 63432.20 | 17891.05 |  |  |
| FA-30124 | LAB | 71545.64 | 3577.28 | 809.15 | 45312.40 | 9709.80 | 55022.20 | 16523.44 |  |  |
| FA-30125 | BLDG-IMP | 238167.58 | 0.00 | 1323.15 | 235520.70 | 2646.88 | 238167.58 | 0.00 | 0.00 | 73831.95 |
| FA-30126 | BLDG-IMP | 184203.14 | 0.00 | 1023.35 | 0.00 | 6140.10 | 6140.10 | 178063.04 |  |  |
| FA-30127 | VEH | 28795.97 | 2879.60 | 431.94 | 9502.68 | 5183.28 | 14685.96 | 14110.01 |  |  |
| FA-30128 | TOOL | 244718.00 | 0.00 | 4078.63 | 146830.68 | 48943.56 | 195774.24 | 48943.76 |  |  |
| FA-30129 | BLDG-IMP | 31009.39 | 0.00 | 172.27 | 27046.39 | 1894.97 | 28941.36 | 0.00 | 2068.03 | 5684.32 |
| FA-30130 | VEH | 138131.35 | 13813.14 | 2071.97 | 124318.21 | 0.00 | 124318.21 | 13813.14 |  |  |
| FA-30131 | COMP | 8912.13 | 0.00 | 247.56 | 7921.92 | 990.21 | 8912.13 | 0.00 |  |  |
| FA-30132 | LAB | 96133.34 | 4806.67 | 1087.22 | 0.00 | 7610.54 | 7610.54 | 88522.80 |  |  |
| FA-30133 | FURN | 209776.24 | 0.00 | 2497.34 | 77417.54 | 29968.08 | 107385.62 | 102390.62 |  |  |
| FA-30134 | VEH | 224375.95 | 22437.60 | 3365.64 | 127894.32 | 40387.68 | 168282.00 | 56093.95 |  |  |
| FA-30135 | BLDG-IMP | 85710.13 | 0.00 | 476.17 | 13332.76 | 4761.70 | 18094.46 | 0.00 | 67615.67 | -37617.12 |
| FA-30136 | VEH | 190814.79 | 19081.48 | 2862.22 | 68693.28 | 34346.64 | 103039.92 | 87774.87 |  |  |
| FA-30137 | FURN | 14655.16 | 0.00 | 174.47 | 0.00 | 1395.76 | 1395.76 | 13259.40 |  |  |
| FA-30138 | VEH | 237782.46 | 23778.25 | 3566.74 | 153369.82 | 42800.88 | 196170.70 | 41611.76 |  |  |
| FA-30139 | BLDG-IMP | 150827.52 | 0.00 | 837.93 | 0.00 | 3351.72 | 3351.72 | 147475.80 |  |  |
| FA-30140 | FURN | 19601.47 | 0.00 | 233.35 | 0.00 | 1400.10 | 1400.10 | 18201.37 |  |  |
| FA-30141 | VEH | 155844.56 | 15584.46 | 2337.67 | 37402.72 | 16363.69 | 53766.41 | 0.00 | 102078.15 | -98961.26 |
| FA-30142 | VEH | 117797.43 | 11779.74 | 1766.96 | 42407.04 | 21203.52 | 63610.56 | 54186.87 |  |  |
| FA-30143 | LAB | 235951.82 | 11797.59 | 2668.50 | 192132.00 | 32022.23 | 224154.23 | 11797.59 |  |  |
| FA-30144 | TOOL | 16937.79 | 0.00 | 282.30 | 0.00 | 1411.50 | 1411.50 | 15526.29 |  |  |
| FA-30145 | BLDG-IMP | 247620.60 | 0.00 | 1375.67 | 162329.06 | 16508.04 | 178837.10 | 68783.50 |  |  |
| FA-30146 | VEH | 233737.23 | 23373.72 | 3506.06 | 98169.68 | 42072.72 | 140242.40 | 93494.83 |  |  |
| FA-30147 | FURN | 243875.17 | 0.00 | 2903.28 | 49355.76 | 34839.36 | 84195.12 | 159680.05 |  |  |
| FA-30148 | LAB | 38405.81 | 1920.29 | 434.35 | 31707.55 | 4777.97 | 36485.52 | 1920.29 |  |  |
| FA-30149 | VEH | 208615.49 | 20861.55 | 3129.23 | 87618.44 | 37550.76 | 125169.20 | 83446.29 |  |  |
| FA-30150 | FURN | 17141.59 | 0.00 | 204.07 | 11836.06 | 2448.84 | 14284.90 | 2856.69 |  |  |
| FA-30151 | TOOL | 119421.17 | 0.00 | 1990.35 | 81604.35 | 23884.20 | 105488.55 | 13932.62 |  |  |
| FA-30152 | BLDG-IMP | 244206.51 | 0.00 | 1356.70 | 0.00 | 13567.00 | 13567.00 | 230639.51 |  |  |
| FA-30153 | FURN | 189456.34 | 0.00 | 2255.43 | 63152.04 | 27065.16 | 90217.20 | 99239.14 |  |  |
| FA-30154 | LAB | 196712.64 | 9835.63 | 2224.73 | 0.00 | 26696.76 | 26696.76 | 170015.88 |  |  |
| FA-30155 | TOOL | 39051.18 | 0.00 | 650.85 | 0.00 | 5206.80 | 5206.80 | 33844.38 |  |  |
| FA-30156 | TOOL | 133877.55 | 0.00 | 2231.29 | 133877.55 | 0.00 | 133877.55 | 0.00 |  |  |
| FA-30157 | COMP | 12429.02 | 0.00 | 345.25 | 6905.00 | 4143.00 | 11048.00 | 1381.02 |  |  |
| FA-30158 | VEH | 94286.05 | 9428.61 | 1414.29 | 24042.93 | 12728.61 | 36771.54 | 0.00 | 57514.51 | -30171.56 |
| FA-30159 | LAB | 34486.83 | 1724.34 | 390.03 | 12870.99 | 4680.36 | 17551.35 | 16935.48 |  |  |
| FA-30160 | FURN | 28704.31 | 0.00 | 341.72 | 25970.72 | 2733.59 | 28704.31 | 0.00 |  |  |
| FA-30161 | FURN | 112042.01 | 0.00 | 1333.83 | 45350.22 | 16005.96 | 61356.18 | 50685.83 |  |  |
| FA-30162 | BLDG-IMP | 51326.31 | 0.00 | 285.15 | 9409.95 | 3421.80 | 12831.75 | 38494.56 |  |  |
| FA-30163 | FURN | 136221.63 | 0.00 | 1621.69 | 56759.15 | 19460.28 | 76219.43 | 60002.20 |  |  |
| FA-30164 | FURN | 28812.59 | 0.00 | 343.01 | 1029.03 | 4116.12 | 5145.15 | 23667.44 |  |  |
| FA-30165 | COMP | 30033.94 | 0.00 | 834.28 | 10845.64 | 10011.36 | 20857.00 | 9176.94 |  |  |
| FA-30166 | LAB | 139846.40 | 6992.32 | 1581.60 | 120201.60 | 12652.48 | 132854.08 | 6992.32 |  |  |
| FA-30167 | LAB | 236090.84 | 11804.54 | 2670.08 | 2670.08 | 32040.96 | 34711.04 | 201379.80 |  |  |
| FA-30168 | TOOL | 35168.72 | 0.00 | 586.15 | 22273.70 | 7033.80 | 29307.50 | 5861.22 |  |  |
| FA-30169 | LAB | 3232.83 | 161.64 | 36.56 | 2193.60 | 438.72 | 2632.32 | 600.51 |  |  |
| FA-30170 | BLDG-IMP | 153617.67 | 0.00 | 853.43 | 31576.91 | 8534.30 | 40111.21 | 0.00 | 113506.46 | -96608.52 |
| FA-30171 | TOOL | 154269.35 | 0.00 | 2571.16 | 154269.35 | 0.00 | 154269.35 | 0.00 |  |  |
| FA-30172 | TOOL | 91149.47 | 0.00 | 1519.16 | 18229.92 | 18229.92 | 36459.84 | 54689.63 |  |  |
| FA-30173 | TOOL | 40164.27 | 0.00 | 669.40 | 24767.80 | 8032.80 | 32800.60 | 7363.67 |  |  |
| FA-30174 | TOOL | 89710.65 | 0.00 | 1495.18 | 0.00 | 11961.44 | 11961.44 | 77749.21 |  |  |
| FA-30175 | MACH | 4229.76 | 211.49 | 33.49 | 3918.33 | 99.94 | 4018.27 | 211.49 |  |  |
| FA-30176 | LAB | 218263.13 | 10913.16 | 2468.45 | 0.00 | 17279.15 | 17279.15 | 200983.98 |  |  |
| FA-30177 | COMP | 17889.57 | 0.00 | 496.93 | 17889.57 | 0.00 | 17889.57 | 0.00 |  |  |
| FA-30178 | MACH | 139565.82 | 6978.29 | 1104.90 | 7734.30 | 13258.80 | 20993.10 | 118572.72 |  |  |
| FA-30179 | BLDG-IMP | 121871.64 | 0.00 | 677.06 | 101559.00 | 8124.72 | 109683.72 | 12187.92 |  |  |
| FA-30180 | FURN | 130296.19 | 0.00 | 1551.15 | 0.00 | 12409.20 | 12409.20 | 117886.99 |  |  |
| FA-30181 | COMP | 31154.89 | 0.00 | 865.41 | 0.00 | 9519.51 | 9519.51 | 21635.38 |  |  |
| FA-30182 | LAB | 138020.98 | 6901.05 | 1560.95 | 42145.65 | 18731.40 | 60877.05 | 77143.93 |  |  |
| FA-30183 | VEH | 153457.35 | 15345.74 | 2301.86 | 62150.22 | 27622.32 | 89772.54 | 63684.81 |  |  |
| FA-30184 | VEH | 72925.61 | 7292.56 | 1093.88 | 42661.32 | 13126.56 | 55787.88 | 17137.73 |  |  |
| FA-30185 | LAB | 26278.15 | 1313.91 | 297.19 | 10104.46 | 3566.28 | 13670.74 | 12607.41 |  |  |
| FA-30186 | FURN | 10264.41 | 0.00 | 122.20 | 6354.40 | 1466.40 | 7820.80 | 2443.61 |  |  |
| FA-30187 | COMP | 30919.46 | 0.00 | 858.87 | 15459.66 | 10306.44 | 25766.10 | 5153.36 |  |  |
| FA-30188 | BLDG-IMP | 152153.22 | 0.00 | 845.30 | 145391.60 | 6761.62 | 152153.22 | 0.00 |  |  |
| FA-30189 | TOOL | 59137.36 | 0.00 | 985.62 | 0.00 | 7884.96 | 7884.96 | 51252.40 |  |  |
| FA-30190 | COMP | 17062.74 | 0.00 | 473.97 | 9953.37 | 5687.64 | 15641.01 | 1421.73 |  |  |
| FA-30191 | LAB | 10092.28 | 504.61 | 114.14 | 9587.67 | 0.00 | 9587.67 | 0.00 | 504.61 | 3229.53 |
| FA-30192 | TOOL | 150097.79 | 0.00 | 2501.63 | 122579.87 | 25016.30 | 147596.17 | 0.00 | 2501.62 | 47030.65 |
| FA-30193 | LAB | 34742.20 | 1737.11 | 392.92 | 0.00 | 4322.12 | 4322.12 | 30420.08 |  |  |
| FA-30194 | VEH | 45696.28 | 4569.63 | 685.44 | 26046.72 | 8225.28 | 34272.00 | 11424.28 |  |  |
| FA-30195 | MACH | 112525.35 | 5626.27 | 890.83 | 44541.50 | 10689.96 | 55231.46 | 57293.89 |  |  |
| FA-30196 | COMP | 5550.88 | 0.00 | 154.19 | 3237.99 | 1850.28 | 5088.27 | 462.61 |  |  |
| FA-30197 | FURN | 5237.55 | 0.00 | 62.35 | 685.85 | 311.75 | 997.60 | 0.00 | 4239.95 | -3925.70 |
| FA-30198 | VEH | 177754.68 | 17775.47 | 2666.32 | 61325.36 | 23996.88 | 85322.24 | 0.00 | 92432.44 | 1777.54 |
| FA-30199 | VEH | 205160.57 | 20516.06 | 3077.41 | 120018.99 | 36928.92 | 156947.91 | 48212.66 |  |  |
| FA-30200 | MACH | 155163.74 | 7758.19 | 1228.38 | 147405.55 | 0.00 | 147405.55 | 7758.19 |  |  |
| FA-30201 | MACH | 8159.93 | 408.00 | 64.60 | 7751.93 | 0.00 | 7751.93 | 408.00 |  |  |
| FA-30202 | COMP | 14219.36 | 0.00 | 394.98 | 7109.64 | 4739.76 | 11849.40 | 2369.96 |  |  |
| FA-30203 | VEH | 194345.17 | 19434.52 | 2915.18 | 90370.58 | 34982.16 | 125352.74 | 68992.43 |  |  |
| FA-30204 | FURN | 106919.46 | 0.00 | 1272.85 | 5091.40 | 15274.20 | 20365.60 | 86553.86 |  |  |
| FA-30205 | MACH | 40104.83 | 2005.24 | 317.50 | 9525.00 | 3810.00 | 13335.00 | 26769.83 |  |  |
| FA-30206 | COMP | 1307.05 | 0.00 | 36.31 | 944.06 | 362.99 | 1307.05 | 0.00 |  |  |
| FA-30207 | COMP | 4794.65 | 0.00 | 133.18 | 4794.65 | 0.00 | 4794.65 | 0.00 |  |  |
| FA-30208 | BLDG-IMP | 31416.37 | 0.00 | 174.54 | 23039.28 | 2094.48 | 25133.76 | 6282.61 |  |  |
| FA-30209 | COMP | 22900.01 | 0.00 | 636.11 | 6997.21 | 7633.32 | 14630.53 | 8269.48 |  |  |
| FA-30210 | TOOL | 239473.49 | 0.00 | 3991.22 | 35920.98 | 47894.64 | 83815.62 | 155657.87 |  |  |
| FA-30211 | FURN | 41355.67 | 0.00 | 492.33 | 30032.13 | 1969.32 | 32001.45 | 0.00 | 9354.22 | 13804.96 |
| FA-30212 | FURN | 242524.88 | 0.00 | 2887.20 | 118375.20 | 34646.40 | 153021.60 | 89503.28 |  |  |
| FA-30213 | LAB | 201727.32 | 10086.37 | 2281.44 | 189359.52 | 2281.43 | 191640.95 | 10086.37 |  |  |
| FA-30214 | LAB | 63346.74 | 3167.34 | 716.42 | 5014.94 | 8597.04 | 13611.98 | 49734.76 |  |  |
| FA-30215 | MACH | 180196.22 | 9009.81 | 1426.55 | 58488.55 | 17118.60 | 75607.15 | 104589.07 |  |  |
| FA-30216 | LAB | 65397.02 | 3269.85 | 739.61 | 24407.13 | 8875.32 | 33282.45 | 32114.57 |  |  |
| FA-30217 | COMP | 29178.40 | 0.00 | 810.51 | 0.00 | 8105.10 | 8105.10 | 21073.30 |  |  |
| FA-30218 | LAB | 52721.30 | 2636.07 | 596.25 | 38756.25 | 7155.00 | 45911.25 | 6810.05 |  |  |
| FA-30219 | TOOL | 118150.29 | 0.00 | 1969.17 | 112242.69 | 5907.60 | 118150.29 | 0.00 |  |  |
| FA-30220 | LAB | 164059.17 | 8202.96 | 1855.43 | 64940.05 | 22265.16 | 87205.21 | 76853.96 |  |  |
| FA-30221 | LAB | 31293.00 | 1564.65 | 353.91 | 29728.35 | 0.00 | 29728.35 | 1564.65 |  |  |
| FA-30222 | BLDG-IMP | 53397.37 | 0.00 | 296.65 | 53397.37 | 0.00 | 53397.37 | 0.00 |  |  |
| FA-30223 | TOOL | 108544.98 | 0.00 | 1809.08 | 108544.98 | 0.00 | 108544.98 | 0.00 | 0.00 | 5427.25 |
| FA-30224 | LAB | 2937.80 | 146.89 | 33.23 | 664.60 | 398.76 | 1063.36 | 1874.44 |  |  |
| FA-30225 | MACH | 150250.77 | 7512.54 | 1189.49 | 121327.98 | 14273.88 | 135601.86 | 14648.91 |  |  |
| FA-30226 | FURN | 217276.28 | 0.00 | 2586.62 | 131917.62 | 31039.44 | 162957.06 | 54319.22 |  |  |
| FA-30227 | VEH | 64237.81 | 6423.78 | 963.57 | 25052.82 | 11562.84 | 36615.66 | 27622.15 |  |  |
| FA-30228 | BLDG-IMP | 27756.39 | 0.00 | 154.20 | 5397.00 | 1850.40 | 7247.40 | 20508.99 |  |  |
| FA-30229 | VEH | 5367.57 | 536.76 | 80.51 | 0.00 | 402.55 | 402.55 | 4965.02 |  |  |
| FA-30230 | TOOL | 242851.13 | 0.00 | 4047.52 | 97140.48 | 48570.24 | 145710.72 | 97140.41 |  |  |
| FA-30231 | MACH | 24863.70 | 1243.19 | 196.84 | 7086.24 | 2362.08 | 9448.32 | 15415.38 |  |  |
| FA-30232 | BLDG-IMP | 48084.13 | 0.00 | 267.13 | 35261.16 | 3205.56 | 38466.72 | 9617.41 |  |  |
| FA-30233 | LAB | 240088.37 | 12004.42 | 2715.29 | 8145.87 | 32583.48 | 40729.35 | 199359.02 |  |  |
| FA-30234 | VEH | 181885.59 | 18188.56 | 2728.28 | 81848.40 | 32739.36 | 114587.76 | 67297.83 |  |  |
| FA-30235 | LAB | 55984.59 | 2799.23 | 633.16 | 1899.48 | 7597.92 | 9497.40 | 46487.19 |  |  |
| FA-30236 | LAB | 187850.31 | 9392.52 | 2124.50 | 172084.50 | 6373.29 | 178457.79 | 9392.52 |  |  |
| FA-30237 | BLDG-IMP | 197608.76 | 0.00 | 1097.83 | 197608.76 | 0.00 | 197608.76 | 0.00 | 0.00 | 39521.75 |
| FA-30238 | LAB | 106223.40 | 5311.17 | 1201.34 | 34838.86 | 14416.08 | 49254.94 | 56968.46 |  |  |
| FA-30239 | COMP | 30215.72 | 0.00 | 839.33 | 23501.24 | 6714.48 | 30215.72 | 0.00 |  |  |
| FA-30240 | COMP | 4105.89 | 0.00 | 114.05 | 0.00 | 456.20 | 456.20 | 3649.69 |  |  |
| FA-30241 | LAB | 35078.58 | 1753.93 | 396.72 | 13091.76 | 4760.64 | 17852.40 | 17226.18 |  |  |
| FA-30242 | TOOL | 237485.61 | 0.00 | 3958.09 | 225611.13 | 11874.48 | 237485.61 | 0.00 |  |  |
| FA-30243 | VEH | 66562.93 | 6656.29 | 998.44 | 18970.36 | 11981.28 | 30951.64 | 35611.29 |  |  |
| FA-30244 | COMP | 30908.68 | 0.00 | 858.57 | 12019.98 | 10302.84 | 22322.82 | 8585.86 |  |  |
| FA-30245 | BLDG-IMP | 90859.88 | 0.00 | 504.78 | 14133.84 | 6057.36 | 20191.20 | 70668.68 |  |  |
| FA-30246 | LAB | 137102.27 | 6855.11 | 1550.56 | 119393.12 | 10854.04 | 130247.16 | 6855.11 |  |  |
| FA-30247 | VEH | 97927.76 | 9792.78 | 1468.92 | 8813.52 | 17627.04 | 26440.56 | 71487.20 |  |  |
| FA-30248 | TOOL | 22222.38 | 0.00 | 370.37 | 0.00 | 2962.96 | 2962.96 | 19259.42 |  |  |
| FA-30249 | COMP | 16672.71 | 0.00 | 463.13 | 3241.91 | 5557.56 | 8799.47 | 7873.24 |  |  |
| FA-30250 | VEH | 182567.93 | 18256.79 | 2738.52 | 161572.68 | 2738.46 | 164311.14 | 18256.79 |  |  |
| FA-30251 | MACH | 51034.55 | 2551.73 | 404.02 | 808.04 | 4848.24 | 5656.28 | 45378.27 |  |  |
| FA-30252 | COMP | 9233.15 | 0.00 | 256.48 | 2821.28 | 3077.76 | 5899.04 | 3334.11 |  |  |
| FA-30253 | MACH | 173226.45 | 8661.32 | 1371.38 | 164565.13 | 0.00 | 164565.13 | 8661.32 |  |  |
| FA-30254 | MACH | 66116.75 | 3305.84 | 523.42 | 3663.94 | 6281.04 | 9944.98 | 56171.77 |  |  |
| FA-30255 | LAB | 148649.97 | 7432.50 | 1681.16 | 30260.88 | 20173.92 | 50434.80 | 98215.17 |  |  |
| FA-30256 | VEH | 82307.89 | 8230.79 | 1234.62 | 4938.48 | 14815.44 | 19753.92 | 62553.97 |  |  |
| FA-30257 | LAB | 97039.15 | 4851.96 | 1097.47 | 64750.73 | 13169.64 | 77920.37 | 19118.78 |  |  |
| FA-30258 | COMP | 14001.55 | 0.00 | 388.93 | 5056.09 | 4278.23 | 9334.32 | 0.00 | 4667.23 | -2426.98 |
| FA-30259 | LAB | 246555.23 | 12327.76 | 2788.42 | 44614.72 | 33461.04 | 78075.76 | 168479.47 |  |  |
| FA-30260 | MACH | 194186.84 | 9709.34 | 1537.31 | 122984.80 | 18447.72 | 141432.52 | 52754.32 |  |  |
| FA-30261 | MACH | 181998.33 | 9099.92 | 1440.82 | 23053.12 | 17289.84 | 40342.96 | 141655.37 |  |  |
| FA-30262 | COMP | 19981.79 | 0.00 | 555.05 | 4995.45 | 6660.60 | 11656.05 | 8325.74 |  |  |

## Changes between PULL 1 and PULL 2

no change: matched by asset_id, new 0, gone 0, changed 0; pull 1 rows 262, pull 2 rows 262 (= 262 + 0 - 0).

PULL 2 totals: depreciation 2025 2,815,309.18, closing cost 23,748,760.98, closing accumulated 13,261,581.29, net book value 10,487,179.69; disposals 24, gain or loss -203,213.25.

## PROOF

Platform record (progress notes, Synmerco server time recordedAt):

- 2026-12-10 01:31:45.648967+00 UTC: PULL 1: depreciation-pull1.csv rows=262 (plus header) sha256=1219d9eb5e92c1cd1b20edd7460ba82c491e31b674bd21acf52803d0860d68c5. Source time (HTTP Date header): Date: Thu, 10 Dec 2026 01:30:48 GMT. Requ...
- 2026-12-11 01:36:57.225295+00 UTC: PULL 2: depreciation-pull2.csv rows=262 (plus header) sha256=1219d9eb5e92c1cd1b20edd7460ba82c491e31b674bd21acf52803d0860d68c5. Source time (HTTP Date header): Date: Fri, 11 Dec 2026 01:36:56 GMT. Requ...

### Pull 1 requests

| # | UTC time | Request | HTTP | Date header (source time) | bytes | SHA-256 of body |
|---|---|---|---|---|---|---|
| 1 | 2026-12-10T01:30:48Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/README.md | 200 | Thu, 10 Dec 2026 01:30:48 GMT | 925 | `7568ca5989753aa9d701a3e6a139c13daea0f2c1dc71739dd4a85d82d48ab4d6` |
| 2 | 2026-12-10T01:30:48Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/asset-classes.csv | 200 | Thu, 10 Dec 2026 01:30:48 GMT | 267 | `1d3213abb3560d9c8bf867d1f05bd8d58580c0a394e7d07294736dc430e328a0` |
| 3 | 2026-12-10T01:30:48Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/assets.csv | 200 | Thu, 10 Dec 2026 01:30:48 GMT | 15778 | `97a98709a8970e1b9065d7498ac7fed3bcb6e0bbf429f44b3eecb848a5ee47d9` |
| 4 | 2026-12-10T01:30:48Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/disposals.csv | 200 | Thu, 10 Dec 2026 01:30:48 GMT | 901 | `2a239cf1d872e151556566e6965c7acd057334d88a96530e84d899322e10ec60` |
| 5 | 2026-12-10T01:30:48Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/depreciation-policy.md | 200 | Thu, 10 Dec 2026 01:30:48 GMT | 2790 | `49d2d7b6fa61f221204d6f9c94b2f880ad0ea4c6db9dede8b495c99273ff68da` |

Response header excerpt, pull 1, assets.csv:

```
HTTP 200
Date: Thu, 10 Dec 2026 01:30:48 GMT
Content-Type: text/csv; charset=UTF-8
etag: W/"3da2-1a25d585218"
last-modified: Thu, 10 Dec 2026 00:26:39 GMT
```

Pull 1 source time (HTTP Date header): Date: Thu, 10 Dec 2026 01:30:48 GMT

### Pull 2 requests

| # | UTC time | Request | HTTP | Date header (source time) | bytes | SHA-256 of body |
|---|---|---|---|---|---|---|
| 1 | 2026-12-11T01:36:56Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/README.md | 200 | Fri, 11 Dec 2026 01:36:56 GMT | 925 | `7568ca5989753aa9d701a3e6a139c13daea0f2c1dc71739dd4a85d82d48ab4d6` |
| 2 | 2026-12-11T01:36:56Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/asset-classes.csv | 200 | Fri, 11 Dec 2026 01:36:56 GMT | 267 | `1d3213abb3560d9c8bf867d1f05bd8d58580c0a394e7d07294736dc430e328a0` |
| 3 | 2026-12-11T01:36:56Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/assets.csv | 200 | Fri, 11 Dec 2026 01:36:56 GMT | 15778 | `97a98709a8970e1b9065d7498ac7fed3bcb6e0bbf429f44b3eecb848a5ee47d9` |
| 4 | 2026-12-11T01:36:56Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/disposals.csv | 200 | Fri, 11 Dec 2026 01:36:56 GMT | 901 | `2a239cf1d872e151556566e6965c7acd057334d88a96530e84d899322e10ec60` |
| 5 | 2026-12-11T01:36:56Z | GET https://synmerco.com/job-inputs/v1/fixed-assets/millbrook-fy2025/depreciation-policy.md | 200 | Fri, 11 Dec 2026 01:36:56 GMT | 2790 | `49d2d7b6fa61f221204d6f9c94b2f880ad0ea4c6db9dede8b495c99273ff68da` |

Response header excerpt, pull 2, assets.csv:

```
HTTP 200
Date: Fri, 11 Dec 2026 01:36:56 GMT
Content-Type: text/csv; charset=UTF-8
etag: W/"3da2-1a262b8e088"
last-modified: Fri, 11 Dec 2026 01:30:13 GMT
```

Pull 2 source time (HTTP Date header): Date: Fri, 11 Dec 2026 01:36:56 GMT

Raw responses of every pull are saved unchanged (body and headers per request). The computation is a script (compute.py) and was checked by an independent month-by-month recompute.
