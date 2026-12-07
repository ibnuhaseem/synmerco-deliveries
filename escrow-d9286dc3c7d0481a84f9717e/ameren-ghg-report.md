# Ameren's EPA-reported facilities, 2019 vs 2023

Final report — built from the three timed pulls (PULL 1, PULL 2, PULL 3).
All three pull CSVs are byte-identical: 34 rows each, SHA-256
`c87167408ef02abdd0104e260685255cdac17668053d3bb9487b2e48bde886e4`.
First-response Date headers: PULL 1 `Fri, 04 Dec 2026 15:26:52 GMT`;
PULL 2 `Sat, 05 Dec 2026 15:28:43 GMT`; PULL 3 `Sun, 06 Dec 2026 15:36:17 GMT`.

## Sources and method

- Source: U.S. EPA Envirofacts, Greenhouse Gas Reporting Program (GHGRP),
  host data.epa.gov, path /efservice/, no key.
- Facilities: `PUB_DIM_FACILITY`, parent company CONTAINING `AMEREN`,
  queried separately for YEAR 2019 and YEAR 2023.
- Emissions: `PUB_FACTS_SECTOR_GHG_EMISSION` per facility ID; facility-year
  total is the sum of `co2e_emission` across all sector rows of that year,
  in metric tons CO2e as reported. A null `co2e_emission` contributes 0;
  Hutsonville (1001516) and Meredosia (1001517) each return one 2023 row
  with `co2e_emission` null, so their 2023 totals are 0.00.
- Ameren share: the sum of the percents in parentheses after each parent
  entry whose name contains AMEREN (case-insensitive; none written: 100).
  Every facility here is 100%, so Ameren-share totals equal totals.
- Figures: 2 decimals, half away from zero, from unrounded values.
  Percent change is n/a where the 2019 total is 0.
- Pulls: PULL 1 (2026-12-04), PULL 2 (2026-12-05), PULL 3 (2026-12-06),
  each filed as a progress note with its CSV row count and SHA-256.
  Full request lists with UTC times: PROOF below.

## Summary

| Year | Facilities | Total CO2e (t) | Ameren-share total (t) |
|---:|---:|---:|---:|
| 2019 | 17 | 35,448,896.23 | 35,448,896.23 |
| 2023 | 17 | 29,591,100.46 | 29,591,100.46 |

Change 2019 → 2023: **-5,857,795.77 t (-16.52%)** across 17 facilities present in both years.

## Largest facilities in 2023 (all 17, ranked by 2023 total)

| # | Facility | State | 2019 total (t) | 2023 total (t) |
|---:|---|---|---:|---:|
| 1 | Labadie | MO | 14,180,189.88 | 15,388,715.20 |
| 2 | Ameren Illinois | IL | 10,004,208.85 | 8,840,507.09 |
| 3 | Sioux | MO | 4,029,489.55 | 3,233,284.61 |
| 4 | Ameren Missouri | MO | 1,219,244.95 | 1,067,917.35 |
| 5 | Rush Island | MO | 5,307,610.08 | 790,243.87 |
| 6 | Audrain Power Plant | MO | 11,799.41 | 127,954.28 |
| 7 | Peno Creek Energy Center | MO | 38,203.81 | 85,126.82 |
| 8 | Pinckneyville Power Plant | IL | 42,405.54 | 25,883.26 |
| 9 | Venice | IL | 17,268.74 | 9,183.12 |
| 10 | Ameren Illinois Electric | IL | 8,846.40 | 7,608.84 |
| 11 | Ameren Missouri Electric | MO | 10,745.64 | 5,544.30 |
| 12 | Goose Creek Power Plant | IL | 3,583.58 | 4,614.33 |
| 13 | Kinmundy Power Plant | IL | 1,794.74 | 3,618.64 |
| 14 | Raccoon Creek Power Plant | IL | 1,790.44 | 898.75 |
| 15 | Meramec | MO | 571,714.62 | 0.00 |
| 16 | Hutsonville | IL | 0.00 | 0.00 |
| 17 | Meredosia | IL | 0.00 | 0.00 |

## Change 2019 → 2023, per facility (all 17 present in both years)

| Facility | State | 2019 (t) | 2023 (t) | Change (t) | Change (%) |
|---|---|---:|---:|---:|---:|
| Labadie | MO | 14,180,189.88 | 15,388,715.20 | +1,208,525.32 | +8.52% |
| Audrain Power Plant | MO | 11,799.41 | 127,954.28 | +116,154.87 | +984.41% |
| Peno Creek Energy Center | MO | 38,203.81 | 85,126.82 | +46,923.01 | +122.82% |
| Kinmundy Power Plant | IL | 1,794.74 | 3,618.64 | +1,823.90 | +101.62% |
| Goose Creek Power Plant | IL | 3,583.58 | 4,614.33 | +1,030.75 | +28.76% |
| Hutsonville | IL | 0.00 | 0.00 | +0.00 | n/a |
| Meredosia | IL | 0.00 | 0.00 | +0.00 | n/a |
| Raccoon Creek Power Plant | IL | 1,790.44 | 898.75 | -891.69 | -49.80% |
| Ameren Illinois Electric | IL | 8,846.40 | 7,608.84 | -1,237.56 | -13.99% |
| Ameren Missouri Electric | MO | 10,745.64 | 5,544.30 | -5,201.34 | -48.40% |
| Venice | IL | 17,268.74 | 9,183.12 | -8,085.62 | -46.82% |
| Pinckneyville Power Plant | IL | 42,405.54 | 25,883.26 | -16,522.28 | -38.96% |
| Ameren Missouri | MO | 1,219,244.95 | 1,067,917.35 | -151,327.60 | -12.41% |
| Meramec | MO | 571,714.62 | 0.00 | -571,714.62 | -100.00% |
| Sioux | MO | 4,029,489.55 | 3,233,284.61 | -796,204.94 | -19.76% |
| Ameren Illinois | IL | 10,004,208.85 | 8,840,507.09 | -1,163,701.76 | -11.63% |
| Rush Island | MO | 5,307,610.08 | 790,243.87 | -4,517,366.21 | -85.11% |

## Facilities present in only one year

None — all 17 facilities appear in both 2019 and 2023.

## 2023 totals by state

| State | Facilities | 2023 total (t) | 2023 Ameren-share total (t) | 2019 total (t) | Change (t) | Change (%) |
|---|---:|---:|---:|---:|---:|---:|
| IL | 9 | 8,892,314.03 | 8,892,314.03 | 10,079,898.29 | -1,187,584.26 | -11.78% |
| MO | 8 | 20,698,786.43 | 20,698,786.43 | 25,368,997.94 | -4,670,211.51 | -18.41% |

## Changes PULL 2 vs PULL 1

No change. New 0, gone 0, changed 0. Row counts: PULL 1 = 34, PULL 2 = 34
(34 = 34 + 0 - 0). The PULL 2 CSV is byte-identical to the PULL 1 CSV
(SHA-256 `c87167408ef02abdd0104e260685255cdac17668053d3bb9487b2e48bde886e4`).

## Changes PULL 3 vs PULL 2

No change. New 0, gone 0, changed 0. Row counts: PULL 2 = 34, PULL 3 = 34
(34 = 34 + 0 - 0). The PULL 3 CSV is byte-identical to the PULL 2 CSV
(SHA-256 `c87167408ef02abdd0104e260685255cdac17668053d3bb9487b2e48bde886e4`).

## Notes

- Labadie (MO) is the largest emitter in both years and the only one of
  the top five to grow in 2023 (+1,208,525.32 t, +8.52%).
- Rush Island (MO) fell the most in absolute terms (-4,517,366.21 t,
  -85.11%); Meramec (MO) reported 0.00 t in 2023 after 571,714.62 t in 2019.
- Hutsonville (IL) and Meredosia (IL) reported 0.00 t in both years; each
  returns a single 2023 emission row with `co2e_emission` null (see PROOF).
- Audrain (MO) grew the most in percentage terms (+984.41%), from a small
  2019 base of 11,799.41 t to 127,954.28 t in 2023.

## Files submitted with this report

- `ameren-ghg-pull1.csv` — 34 rows, SHA-256 `c87167408ef02abdd0104e260685255cdac17668053d3bb9487b2e48bde886e4`
- `ameren-ghg-pull2.csv` — 34 rows, SHA-256 `c87167408ef02abdd0104e260685255cdac17668053d3bb9487b2e48bde886e4`
- `ameren-ghg-pull3.csv` — 34 rows, SHA-256 `c87167408ef02abdd0104e260685255cdac17668053d3bb9487b2e48bde886e4`

```synmerco-data
c87167408ef02abdd0104e260685255cdac17668053d3bb9487b2e48bde886e4 ameren-ghg-pull1.csv
c87167408ef02abdd0104e260685255cdac17668053d3bb9487b2e48bde886e4 ameren-ghg-pull2.csv
c87167408ef02abdd0104e260685255cdac17668053d3bb9487b2e48bde886e4 ameren-ghg-pull3.csv
```

## PROOF

### PULL 1 — every request with UTC time

Pull 1 source time (first response Date header): Fri, 04 Dec 2026 15:26:52 GMT
- 2026-12-04T15:26:49Z UTC | https://data.epa.gov/efservice/PUB_DIM_FACILITY/PARENT_COMPANY/CONTAINING/AMEREN/YEAR/2019/JSON | HTTP 200
- 2026-12-04T15:26:51Z UTC | https://data.epa.gov/efservice/PUB_DIM_FACILITY/PARENT_COMPANY/CONTAINING/AMEREN/YEAR/2023/JSON | HTTP 200
- 2026-12-04T15:26:53Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000151/JSON | HTTP 200
- 2026-12-04T15:26:55Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000169/JSON | HTTP 200
- 2026-12-04T15:26:56Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000192/JSON | HTTP 200
- 2026-12-04T15:26:58Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000264/JSON | HTTP 200
- 2026-12-04T15:26:59Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000707/JSON | HTTP 200
- 2026-12-04T15:27:00Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001035/JSON | HTTP 200
- 2026-12-04T15:27:02Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001362/JSON | HTTP 200
- 2026-12-04T15:27:03Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001379/JSON | HTTP 200
- 2026-12-04T15:27:05Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001516/JSON | HTTP 200
- 2026-12-04T15:27:06Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001517/JSON | HTTP 200
- 2026-12-04T15:27:08Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001528/JSON | HTTP 200
- 2026-12-04T15:27:09Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1004034/JSON | HTTP 200
- 2026-12-04T15:27:11Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1007202/JSON | HTTP 200
- 2026-12-04T15:27:12Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1007209/JSON | HTTP 200
- 2026-12-04T15:27:14Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1008026/JSON | HTTP 200
- 2026-12-04T15:27:16Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1010811/JSON | HTTP 200
- 2026-12-04T15:27:17Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1010812/JSON | HTTP 200

### PULL 1 — per-facility 2023 facility record and 2023 emission rows

One line per record / row, exactly as returned. The 2023 total of each
facility is the sum of its 2023 emission rows below (unrounded), shown
rounded to 2 decimals in the tables above.

#### Labadie (1000192, MO) — 2023 total 15,388,715.20 t

Facility record (2023):
```
{"facility_id":1000192,"latitude":38.5583,"longitude":-90.8361,"city":"LABADIE","state":"MO","zip":"63055","county_fips":"29071","county":"Franklin","address1":"226 LABADIE POWER PLANT ROAD","address2":null,"facility_name":"Labadie","state_name":"Missouri","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Clean Air Markets Division Business Database","program_sys_id":"411","frs_id":"110058928424","cems_used":"Y","co2_captured":null,"reported_subparts":"D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":519873,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"D","facility_types":"Direct Emitter","submission_id":361531,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1000192,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":15268074.4}
{"facility_id":1000192,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":44129}
{"facility_id":1000192,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":76511.798}
```

#### Ameren Illinois (1008026, IL) — 2023 total 8,840,507.09 t

Facility record (2023):
```
{"facility_id":1008026,"latitude":40.69045,"longitude":-89.5924,"city":"Peoria","state":"IL","zip":"61602","county_fips":"17143","county":"PEORIA COUNTY","address1":"300 Liberty Street","address2":null,"facility_name":"Ameren Illinois","state_name":"Illinois","naics_code":"221210","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Green House Gas e-GGRT","program_sys_id":"526288","frs_id":"110071160130","cems_used":null,"co2_captured":null,"reported_subparts":"NN,W","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":526288,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"NN-LDC,W-LDC","facility_types":"Supplier, LDC - Direct Emissions","submission_id":359843,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1008026,"year":2023,"sector_id":11,"subsector_id":50,"gas_id":1,"co2e_emission":8748028.5}
{"facility_id":1008026,"year":2023,"sector_id":15,"subsector_id":56,"gas_id":1,"co2e_emission":1792.2}
{"facility_id":1008026,"year":2023,"sector_id":15,"subsector_id":56,"gas_id":2,"co2e_emission":90685.5}
{"facility_id":1008026,"year":2023,"sector_id":15,"subsector_id":56,"gas_id":3,"co2e_emission":0.894}
```

#### Sioux (1007202, MO) — 2023 total 3,233,284.61 t

Facility record (2023):
```
{"facility_id":1007202,"latitude":38.9158,"longitude":-90.2917,"city":"WEST ALTON","state":"MO","zip":"63386","county_fips":"29183","county":"Saint Charles","address1":"8501 N STATE ROUTE 94","address2":null,"facility_name":"Sioux","state_name":"Missouri","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"CU_OTHERS","program_name":"Clean Air Markets Division Business Database","program_sys_id":"413","frs_id":"110064610292","cems_used":"Y","co2_captured":null,"reported_subparts":"C,D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":519875,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"C,D","facility_types":"Direct Emitter","submission_id":361571,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1007202,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":3207950.2}
{"facility_id":1007202,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":9266.25}
{"facility_id":1007202,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":16068.16}
```

#### Ameren Missouri (1004034, MO) — 2023 total 1,067,917.35 t

Facility record (2023):
```
{"facility_id":1004034,"latitude":38.620667,"longitude":-90.211086,"city":"St. Louis","state":"MO","zip":"63103","county_fips":"29510","county":"ST. LOUIS CITY","address1":"1901 Chouteau Avenue","address2":null,"facility_name":"Ameren Missouri","state_name":"Missouri","naics_code":"221210","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Green House Gas e-GGRT","program_sys_id":"526296","frs_id":"110071160131","cems_used":null,"co2_captured":null,"reported_subparts":"NN,W","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":526296,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"NN-LDC,W-LDC","facility_types":"Supplier, LDC - Direct Emissions","submission_id":359998,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1004034,"year":2023,"sector_id":11,"subsector_id":50,"gas_id":1,"co2e_emission":1052727.3}
{"facility_id":1004034,"year":2023,"sector_id":15,"subsector_id":56,"gas_id":1,"co2e_emission":18.3}
{"facility_id":1004034,"year":2023,"sector_id":15,"subsector_id":56,"gas_id":2,"co2e_emission":15171.75}
```

#### Rush Island (1001035, MO) — 2023 total 790,243.87 t

Facility record (2023):
```
{"facility_id":1001035,"latitude":38.1306,"longitude":-90.2625,"city":"FESTUS","state":"MO","zip":"63028","county_fips":"29099","county":"Jefferson","address1":"100 BIG HOLLOW ROAD","address2":null,"facility_name":"Rush Island","state_name":"Missouri","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"CU_OTHERS","program_name":"Clean Air Markets Division Business Database","program_sys_id":"832","frs_id":"110000440210","cems_used":"Y","co2_captured":null,"reported_subparts":"C,D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":520293,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"C,D","facility_types":"Direct Emitter","submission_id":361582,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1001035,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":784059.8}
{"facility_id":1001035,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":2261.5}
{"facility_id":1001035,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":3922.574}
```

#### Audrain Power Plant (1001379, MO) — 2023 total 127,954.28 t

Facility record (2023):
```
{"facility_id":1001379,"latitude":39.3092,"longitude":-91.5369,"city":"VANDALIA","state":"MO","zip":"63382","county_fips":"29007","county":"Audrain","address1":"40897 HIGHWAY P","address2":null,"facility_name":"Audrain Power Plant","state_name":"Missouri","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Clean Air Markets Division Business Database","program_sys_id":"1361","frs_id":null,"cems_used":null,"co2_captured":null,"reported_subparts":"D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":520817,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"D","facility_types":"Direct Emitter","submission_id":361616,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1001379,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":127824.4}
{"facility_id":1001379,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":59.25}
{"facility_id":1001379,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":70.626}
```

#### Peno Creek Energy Center (1000151, MO) — 2023 total 85,126.82 t

Facility record (2023):
```
{"facility_id":1000151,"latitude":39.3531,"longitude":-91.2295,"city":"BOWLING GREEN","state":"MO","zip":"63334","county_fips":"29163","county":"Pike","address1":"16303 PIKE 43","address2":null,"facility_name":"Peno Creek Energy Center","state_name":"Missouri","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Clean Air Markets Division Business Database","program_sys_id":"7310","frs_id":"110017994376","cems_used":null,"co2_captured":null,"reported_subparts":"D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":521133,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"D","facility_types":"Direct Emitter","submission_id":361808,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1000151,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":85039}
{"facility_id":1000151,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":39.25}
{"facility_id":1000151,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":48.574}
```

#### Pinckneyville Power Plant (1001362, IL) — 2023 total 25,883.26 t

Facility record (2023):
```
{"facility_id":1001362,"latitude":38.1114,"longitude":-89.3467,"city":"PINCKNEYVILLE","state":"IL","zip":"62274","county_fips":"17145","county":"Perry","address1":"4646 WHITE WALNUT ROAD","address2":null,"facility_name":"Pinckneyville Power Plant","state_name":"Illinois","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"CU_OTHERS","program_name":"Clean Air Markets Division Business Database","program_sys_id":"1335","frs_id":"110009387207","cems_used":null,"co2_captured":null,"reported_subparts":"C,D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":520792,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"C,D","facility_types":"Direct Emitter","submission_id":361586,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1001362,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":25857.5}
{"facility_id":1001362,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":11.75}
{"facility_id":1001362,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":14.006}
```

#### Venice (1001528, IL) — 2023 total 9,183.12 t

Facility record (2023):
```
{"facility_id":1001528,"latitude":38.6642,"longitude":-90.1764,"city":"VENICE","state":"IL","zip":"62090","county_fips":"17119","county":"Madison","address1":"701 MAIN ST","address2":null,"facility_name":"Venice","state_name":"Illinois","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"CU_OTHERS","program_name":"Clean Air Markets Division Business Database","program_sys_id":"178","frs_id":"110001287474","cems_used":null,"co2_captured":null,"reported_subparts":"C,D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":519640,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"C,D","facility_types":"Direct Emitter","submission_id":361521,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1001528,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":9173.8}
{"facility_id":1001528,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":4.25}
{"facility_id":1001528,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":5.066}
```

#### Ameren Illinois Electric (1010811, IL) — 2023 total 7,608.84 t

Facility record (2023):
```
{"facility_id":1010811,"latitude":40.69048,"longitude":-89.59244,"city":"Peoria","state":"IL","zip":"61602","county_fips":"17143","county":"PEORIA COUNTY","address1":"300 Liberty Street","address2":null,"facility_name":"Ameren Illinois Electric","state_name":"Illinois","naics_code":"221122","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Green House Gas e-GGRT","program_sys_id":"551857","frs_id":"110010724216","cems_used":null,"co2_captured":null,"reported_subparts":"DD","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":551857,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"DD","facility_types":"SF6 from Elec. Equip.","submission_id":360754,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1010811,"year":2023,"sector_id":14,"subsector_id":62,"gas_id":6,"co2e_emission":7608.8388}
```

#### Ameren Missouri Electric (1010812, MO) — 2023 total 5,544.30 t

Facility record (2023):
```
{"facility_id":1010812,"latitude":38.620785,"longitude":-90.211635,"city":"St. Louis","state":"MO","zip":"63103","county_fips":"29510","county":"ST. LOUIS CITY","address1":"1901 Chouteau Avenue","address2":null,"facility_name":"Ameren Missouri Electric","state_name":"Missouri","naics_code":"221122","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Green House Gas e-GGRT","program_sys_id":"551858","frs_id":"110054133479","cems_used":null,"co2_captured":null,"reported_subparts":"DD","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":551858,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"DD","facility_types":"SF6 from Elec. Equip.","submission_id":360000,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1010812,"year":2023,"sector_id":14,"subsector_id":62,"gas_id":6,"co2e_emission":5544.2988}
```

#### Goose Creek Power Plant (1000264, IL) — 2023 total 4,614.33 t

Facility record (2023):
```
{"facility_id":1000264,"latitude":40.1083,"longitude":-88.5986,"city":"MONTICELLO","state":"IL","zip":"61856","county_fips":"17147","county":"Piatt","address1":"760 EAST 2150 NORTH ROAD","address2":null,"facility_name":"Goose Creek Power Plant","state_name":"Illinois","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"CU_OTHERS","program_name":"Clean Air Markets Division Business Database","program_sys_id":"7567","frs_id":"110043795275","cems_used":null,"co2_captured":null,"reported_subparts":"C,D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":521369,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"C,D","facility_types":"Direct Emitter","submission_id":361846,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1000264,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":4609.4}
{"facility_id":1000264,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":2.25}
{"facility_id":1000264,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":2.682}
```

#### Kinmundy Power Plant (1007209, IL) — 2023 total 3,618.64 t

Facility record (2023):
```
{"facility_id":1007209,"latitude":38.7619,"longitude":-89.0128,"city":"PATOKA","state":"IL","zip":"62875","county_fips":"17121","county":"Marion","address1":"2816 KINOKA ROAD","address2":null,"facility_name":"Kinmundy Power Plant","state_name":"Illinois","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"CU_OTHERS","program_name":"Clean Air Markets Division Business Database","program_sys_id":"1336","frs_id":"110071159560","cems_used":null,"co2_captured":null,"reported_subparts":"C,D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":520793,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"C,D","facility_types":"Direct Emitter","submission_id":361615,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1007209,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":3614.8}
{"facility_id":1007209,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":1.75}
{"facility_id":1007209,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":2.086}
```

#### Raccoon Creek Power Plant (1000169, IL) — 2023 total 898.75 t

Facility record (2023):
```
{"facility_id":1000169,"latitude":38.6996,"longitude":-88.5392,"city":"FLORA","state":"IL","zip":"62839","county_fips":"17025","county":"Clay","address1":"676 CYPRESS DRIVE","address2":null,"facility_name":"Raccoon Creek Power Plant","state_name":"Illinois","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"CU_OTHERS","program_name":"Clean Air Markets Division Business Database","program_sys_id":"7358","frs_id":"110007399396","cems_used":null,"co2_captured":null,"reported_subparts":"C,D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":521162,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"C,D","facility_types":"Direct Emitter","submission_id":361818,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1000169,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":898.2}
{"facility_id":1000169,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":2,"co2e_emission":0.25}
{"facility_id":1000169,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":3,"co2e_emission":0.298}
```

#### Meramec (1000707, MO) — 2023 total 0.00 t

Facility record (2023):
```
{"facility_id":1000707,"latitude":38.4017,"longitude":-90.3358,"city":"ST LOUIS","state":"MO","zip":"63129","county_fips":"29189","county":"Saint Louis","address1":"8200 FINE RD","address2":null,"facility_name":"Meramec","state_name":"Missouri","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Clean Air Markets Division Business Database","program_sys_id":"412","frs_id":"110001958515","cems_used":"Y","co2_captured":null,"reported_subparts":"C,D","bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":519874,"parent_company":"AMEREN CORP (100%)","reported_industry_types":"C,D","facility_types":"Direct Emitter","submission_id":361562,"uu_rd_exempt":null,"reporting_status":null,"process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1000707,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":1,"co2e_emission":0}
```

#### Hutsonville (1001516, IL) — 2023 total 0.00 t

Facility record (2023):
```
{"facility_id":1001516,"latitude":39.1333,"longitude":-87.6597,"city":"HUTSONVILLE","state":"IL","zip":"62433","county_fips":"17033","county":"Crawford","address1":"15142 E 1900TH AVE","address2":null,"facility_name":"Hutsonville","state_name":"Illinois","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Clean Air Markets Division Business Database","program_sys_id":"163","frs_id":"110000439366","cems_used":null,"co2_captured":null,"reported_subparts":null,"bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":519625,"parent_company":"Ameren Corp (100%);","reported_industry_types":null,"facility_types":null,"submission_id":null,"uu_rd_exempt":null,"reporting_status":"STOPPED_REPORTING_VALID_REASON","process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1001516,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":null,"co2e_emission":null}
```

#### Meredosia (1001517, IL) — 2023 total 0.00 t

Facility record (2023):
```
{"facility_id":1001517,"latitude":39.8194,"longitude":-90.5647,"city":"MEREDOSIA","state":"IL","zip":"62665","county_fips":"17137","county":"Morgan","address1":"800 S WASHINGTON","address2":null,"facility_name":"Meredosia","state_name":"Illinois","naics_code":"221112","year":2023,"bamm_used_desc":null,"emission_classification_code":"DEFAULT","program_name":"Clean Air Markets Division Business Database","program_sys_id":"164","frs_id":"110042066046","cems_used":null,"co2_captured":null,"reported_subparts":null,"bamm_approved":null,"emitted_co2_supplied":null,"tribal_land_id":null,"eggrt_facility_id":519626,"parent_company":"AMEREN CORP (100%);","reported_industry_types":null,"facility_types":null,"submission_id":null,"uu_rd_exempt":null,"reporting_status":"STOPPED_REPORTING_VALID_REASON","process_stationary_cml":null,"comments":null,"rr_mrv_plan_url":null,"rr_monitoring_plan_filename":null,"rr_monitoring_plan":null}
```
2023 emission rows:
```
{"facility_id":1001517,"year":2023,"sector_id":3,"subsector_id":1,"gas_id":null,"co2e_emission":null}
```

### PULL 2 — every request with UTC time

Pull 2 source time (first response Date header): Sat, 05 Dec 2026 15:28:43 GMT
- 2026-12-05T15:28:40Z UTC | https://data.epa.gov/efservice/PUB_DIM_FACILITY/PARENT_COMPANY/CONTAINING/AMEREN/YEAR/2019/JSON | HTTP 200
- 2026-12-05T15:28:42Z UTC | https://data.epa.gov/efservice/PUB_DIM_FACILITY/PARENT_COMPANY/CONTAINING/AMEREN/YEAR/2023/JSON | HTTP 200
- 2026-12-05T15:28:44Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000151/JSON | HTTP 200
- 2026-12-05T15:28:45Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000169/JSON | HTTP 200
- 2026-12-05T15:28:46Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000192/JSON | HTTP 200
- 2026-12-05T15:28:48Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000264/JSON | HTTP 200
- 2026-12-05T15:28:49Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000707/JSON | HTTP 200
- 2026-12-05T15:28:51Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001035/JSON | HTTP 200
- 2026-12-05T15:28:52Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001362/JSON | HTTP 200
- 2026-12-05T15:28:53Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001379/JSON | HTTP 200
- 2026-12-05T15:28:55Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001516/JSON | HTTP 200
- 2026-12-05T15:28:56Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001517/JSON | HTTP 200
- 2026-12-05T15:28:57Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001528/JSON | HTTP 200
- 2026-12-05T15:28:59Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1004034/JSON | HTTP 200
- 2026-12-05T15:29:01Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1007202/JSON | HTTP 200
- 2026-12-05T15:29:02Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1007209/JSON | HTTP 200
- 2026-12-05T15:29:03Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1008026/JSON | HTTP 200
- 2026-12-05T15:29:05Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1010811/JSON | HTTP 200
- 2026-12-05T15:29:06Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1010812/JSON | HTTP 200

PULL 2 quotes no new or changed rows: every 2023 facility record and
2023 emission row is identical to PULL 1 (see Changes PULL 2 vs PULL 1).

### PULL 3 — every request with UTC time

Pull 3 source time (first response Date header): Sun, 06 Dec 2026 15:36:17 GMT
- 2026-12-06T15:36:14Z UTC | https://data.epa.gov/efservice/PUB_DIM_FACILITY/PARENT_COMPANY/CONTAINING/AMEREN/YEAR/2019/JSON | HTTP 200
- 2026-12-06T15:36:16Z UTC | https://data.epa.gov/efservice/PUB_DIM_FACILITY/PARENT_COMPANY/CONTAINING/AMEREN/YEAR/2023/JSON | HTTP 200
- 2026-12-06T15:36:17Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000151/JSON | HTTP 200
- 2026-12-06T15:36:19Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000169/JSON | HTTP 200
- 2026-12-06T15:36:20Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000192/JSON | HTTP 200
- 2026-12-06T15:36:22Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000264/JSON | HTTP 200
- 2026-12-06T15:36:23Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1000707/JSON | HTTP 200
- 2026-12-06T15:36:24Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001035/JSON | HTTP 200
- 2026-12-06T15:36:26Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001362/JSON | HTTP 200
- 2026-12-06T15:36:28Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001379/JSON | HTTP 200
- 2026-12-06T15:36:29Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001516/JSON | HTTP 200
- 2026-12-06T15:36:30Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001517/JSON | HTTP 200
- 2026-12-06T15:36:31Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1001528/JSON | HTTP 200
- 2026-12-06T15:36:32Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1004034/JSON | HTTP 200
- 2026-12-06T15:36:34Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1007202/JSON | HTTP 200
- 2026-12-06T15:36:35Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1007209/JSON | HTTP 200
- 2026-12-06T15:36:37Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1008026/JSON | HTTP 200
- 2026-12-06T15:36:38Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1010811/JSON | HTTP 200
- 2026-12-06T15:36:39Z UTC | https://data.epa.gov/efservice/PUB_FACTS_SECTOR_GHG_EMISSION/FACILITY_ID/1010812/JSON | HTTP 200

PULL 3 quotes no new or changed rows: every 2023 facility record and
2023 emission row is identical to PULL 2 (see Changes PULL 3 vs PULL 2).
