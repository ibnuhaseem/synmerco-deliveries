# Ashgrove Property Group — certificates of insurance review, year-end 2025

Review of 84 contractors' certificates of insurance against their contract tiers, under Synmerco review-policy.md (review date 2025-12-31).

- Escrow: esc_6cdaa275a06c4ae6a6690fcf (seller ghany, bid 243935)
- Intent: d7fa05b1-633c-476e-98d1-bc23f4936d66
- Source: synmerco.com /job-inputs/v1/insurance-certificates/ashgrove-2025/
- Data files: D2 coi-review-pull1.csv, D3 coi-review-pull2.csv — both 84 rows, SHA-256 a72445c5b950a6e50c1cf13c929fc6147e8673b1f4d7bf3ff0a5166a704107d9 (identical).

## 1. Vendors per status

| status | vendors |
|---|---|
| compliant | 37 |
| renew | 5 |
| deficient | 42 |
| **total** | **84** |

## 2. Vendors per status and contract tier

| tier | compliant | renew | deficient | total |
|---|---|---|---|---|
| T1 | 13 | 1 | 18 | 32 |
| T2 | 15 | 3 | 18 | 36 |
| T3 | 9 | 1 | 6 | 16 |
| **total** | **37** | **5** | **42** | **84** |

Tier requirements (review-policy.md, requirements.csv):

- **T1**: GL_OCC (commercial general liability, each occurrence, $1,000,000 minimum); GL_AGG (commercial general liability, general aggregate, $2,000,000 minimum); WC (workers' compensation, statutory (no dollar limit), statutory minimum); EL_EACH (employer's liability, each accident, $500,000 minimum).
- **T2**: GL_OCC (commercial general liability, each occurrence, $1,000,000 minimum); GL_AGG (commercial general liability, general aggregate, $2,000,000 minimum); AUTO_CSL (business auto, combined single limit, $1,000,000 minimum); WC (workers' compensation, statutory (no dollar limit), statutory minimum); EL_EACH (employer's liability, each accident, $1,000,000 minimum).
- **T3**: GL_OCC (commercial general liability, each occurrence, $2,000,000 minimum); GL_AGG (commercial general liability, general aggregate, $4,000,000 minimum); AUTO_CSL (business auto, combined single limit, $1,000,000 minimum); WC (workers' compensation, statutory (no dollar limit), statutory minimum); EL_EACH (employer's liability, each accident, $1,000,000 minimum); UMB (umbrella or excess liability, each occurrence, $5,000,000 minimum).

## 3. Vendors failing each rule

### C-01 — certificate (no certificate on file): 3 vendor(s)

VN-5165, VN-5179, VN-5182

### C-02 — holder (wrong certificate holder): 3 vendor(s)

VN-5106, VN-5130, VN-5180

### C-03 — coverage (required coverage missing): 7 vendor(s)

VN-5125, VN-5137, VN-5155, VN-5163, VN-5164, VN-5170, VN-5172

### C-04 — limit (limit below minimum): 9 vendor(s)

VN-5103, VN-5136, VN-5138, VN-5142, VN-5148, VN-5151, VN-5171, VN-5176, VN-5177

### C-05 — expired (coverage expired before the review date): 7 vendor(s)

VN-5101, VN-5115, VN-5120, VN-5132, VN-5140, VN-5149, VN-5160

### C-06 — expiring (coverage expires within 30 days of the review date): 5 vendor(s)

VN-5102, VN-5105, VN-5111, VN-5154, VN-5162

### C-07 — endorsements (additional insured / waiver of subrogation missing): 9 vendor(s)

VN-5114, VN-5116, VN-5126, VN-5127, VN-5128, VN-5129, VN-5144, VN-5173, VN-5178

### C-08 — insurer (financial rating below A-): 4 vendor(s)

VN-5117, VN-5141, VN-5158, VN-5168

## 4. What each non-compliant vendor must send

One sentence per vendor (47 vendors: 42 deficient, 5 renew). Each sentence states what the certificate shows, what the vendor's contract tier requires, and what to send.

- VN-5101 (Pinecrest Landscaping Inc, T2) certificate COI-9002 shows GL_OCC (commercial general liability, each occurrence) expired 2025-12-05, before the 2025-12-31 review date; send a renewal certificate with GL_OCC in force.
- VN-5102 (Birchfield Janitorial Services LLC, T3) certificate COI-9003 shows GL_OCC (commercial general liability, each occurrence) expiring 2026-01-20, within 30 days of the 2025-12-31 review date; send the renewal certificate now.
- VN-5103 (Stonebridge Glazing Co, T1) certificate COI-9004 shows GL_AGG (commercial general liability, general aggregate) at $1,000,000, below the $2,000,000 minimum T1 requires; send a certificate with GL_AGG raised to at least $2,000,000.
- VN-5105 (Juniper Snow Removal Inc, T2) certificate COI-9006 shows EL_EACH (employer's liability, each accident) expiring 2026-01-10, within 30 days of the 2025-12-31 review date; send the renewal certificate now.
- VN-5106 (Inverness HVAC Mechanical Services LLC, T2) certificate COI-9007 names the holder as "Ashgrove Group" instead of Ashgrove Property Group LLC; send a corrected certificate naming Ashgrove Property Group LLC as holder.
- VN-5111 (Harlow Signage Inc, T2) certificate COI-9014 shows AUTO_CSL (business auto, combined single limit) expiring 2026-01-12, within 30 days of the 2025-12-31 review date; send the renewal certificate now.
- VN-5114 (Juniper Window Washing LLC, T1) certificate COI-9017 shows waiver_of_subrogation "no" on the WC line, while the contract requires a waiver of subrogation in Ashgrove's favour on workers' compensation; send an updated certificate with the waiver of subrogation on WC.
- VN-5115 (Millbrook Fire Protection Co, T2) certificate COI-9018 shows WC (workers' compensation, statutory (no dollar limit)) expired 2025-11-30, before the 2025-12-31 review date; send a renewal certificate with WC in force.
- VN-5116 (Dunmore Signage Services LLC, T2) certificate COI-9019 shows additional_insured "no" on the GL_OCC line, while the contract requires Ashgrove Property Group LLC named as additional insured on general liability; send an updated certificate with the additional insured endorsement on GL_OCC.
- VN-5117 (Alder Glazing Services LLC, T1) certificate COI-9020 is issued by Elmstead Specialty Insurance (IN-04), rated B++, below the A- minimum the contract requires; send a certificate from an insurer rated A- or better.
- VN-5120 (Quillon Fire Protection Co, T3) certificate COI-9023 shows UMB (umbrella or excess liability, each occurrence) expired 2025-11-23, before the 2025-12-31 review date; send a renewal certificate with UMB in force.
- VN-5125 (Stonebridge Window Washing Inc, T2) certificate COI-9029 has no WC (workers' compensation, statutory (no dollar limit)) line, while T2 requires WC at statutory; send an updated certificate showing WC coverage.
- VN-5126 (Fairhaven Landscaping Inc, T2) certificate COI-9030 shows additional_insured "no" on the GL_OCC line, while the contract requires Ashgrove Property Group LLC named as additional insured on general liability; send an updated certificate with the additional insured endorsement on GL_OCC.
- VN-5127 (Yarrow Electrical Services LLC, T2) certificate COI-9031 shows additional_insured "no" on the GL_OCC line, while the contract requires Ashgrove Property Group LLC named as additional insured on general liability; send an updated certificate with the additional insured endorsement on GL_OCC.
- VN-5128 (Quillon Electrical Inc, T2) certificate COI-9032 shows additional_insured "no" on the GL_OCC line, while the contract requires Ashgrove Property Group LLC named as additional insured on general liability; send an updated certificate with the additional insured endorsement on GL_OCC.
- VN-5129 (Northgate Paving Inc, T3) certificate COI-9033 shows waiver_of_subrogation "no" on the WC line, while the contract requires a waiver of subrogation in Ashgrove's favour on workers' compensation; send an updated certificate with the waiver of subrogation on WC.
- VN-5130 (Westcott Paving Services LLC, T2) certificate COI-9034 names the holder as "Ashford Property Group LLC" instead of Ashgrove Property Group LLC; send a corrected certificate naming Ashgrove Property Group LLC as holder.
- VN-5132 (Juniper Security Patrol LLC, T1) certificate COI-9036 shows WC (workers' compensation, statutory (no dollar limit)) expired 2025-12-09, before the 2025-12-31 review date; send a renewal certificate with WC in force.
- VN-5136 (Eastbrook Electrical Co, T2) certificate COI-9040 shows GL_AGG (commercial general liability, general aggregate) at $1,000,000, below the $2,000,000 minimum T2 requires; send a certificate with GL_AGG raised to at least $2,000,000.
- VN-5137 (Eastbrook Signage Co, T1) certificate COI-9041 has no GL_OCC (commercial general liability, each occurrence) line, while T1 requires GL_OCC at $1,000,000; send an updated certificate showing GL_OCC coverage.
- VN-5138 (Northgate Plumbing Inc, T2) certificate COI-9042 shows EL_EACH (employer's liability, each accident) at $500,000, below the $1,000,000 minimum T2 requires; send a certificate with EL_EACH raised to at least $1,000,000.
- VN-5140 (Glenrock Window Washing Inc, T3) certificate COI-9044 shows WC (workers' compensation, statutory (no dollar limit)) expired 2025-11-24, before the 2025-12-31 review date; send a renewal certificate with WC in force.
- VN-5141 (Larkspur Window Washing Inc, T1) certificate COI-9045 is issued by Gullwing Underwriters Inc (IN-06), rated B+, below the A- minimum the contract requires; send a certificate from an insurer rated A- or better.
- VN-5142 (Redfern Plumbing Inc, T3) certificate COI-9046 shows AUTO_CSL (business auto, combined single limit) at $500,000, below the $1,000,000 minimum T3 requires; send a certificate with AUTO_CSL raised to at least $1,000,000.
- VN-5144 (Fairhaven Snow Removal Inc, T1) certificate COI-9048 shows waiver_of_subrogation "no" on the WC line, while the contract requires a waiver of subrogation in Ashgrove's favour on workers' compensation; send an updated certificate with the waiver of subrogation on WC.
- VN-5148 (Westcott Snow Removal LLC, T1) certificate COI-9052 shows EL_EACH (employer's liability, each accident) at $250,000, below the $500,000 minimum T1 requires; send a certificate with EL_EACH raised to at least $500,000.
- VN-5149 (Yarrow Plumbing Inc, T2) certificate COI-9053 shows AUTO_CSL (business auto, combined single limit) expired 2025-12-09, before the 2025-12-31 review date; send a renewal certificate with AUTO_CSL in force.
- VN-5151 (Northgate Pest Control LLC, T1) certificate COI-9055 shows EL_EACH (employer's liability, each accident) at $250,000, below the $500,000 minimum T1 requires; send a certificate with EL_EACH raised to at least $500,000.
- VN-5154 (Valemont Glazing LLC, T1) certificate COI-9058 shows WC (workers' compensation, statutory (no dollar limit)) expiring 2025-12-31, within 30 days of the 2025-12-31 review date; send the renewal certificate now.
- VN-5155 (Harlow Fire Protection Inc, T1) certificate COI-9059 has no WC (workers' compensation, statutory (no dollar limit)) line, while T1 requires WC at statutory; send an updated certificate showing WC coverage.
- VN-5158 (Thornbury Signage LLC, T1) certificate COI-9063 is issued by Gullwing Underwriters Inc (IN-06), rated B+, below the A- minimum the contract requires; send a certificate from an insurer rated A- or better.
- VN-5160 (Oakridge Snow Removal Services LLC, T1) certificate COI-9065 shows WC (workers' compensation, statutory (no dollar limit)) expired 2025-12-03, before the 2025-12-31 review date; send a renewal certificate with WC in force.
- VN-5162 (Larkspur Pest Control LLC, T2) certificate COI-9067 shows AUTO_CSL (business auto, combined single limit) expiring 2026-01-18, within 30 days of the 2025-12-31 review date; send the renewal certificate now.
- VN-5163 (Eastbrook Roofing LLC, T1) certificate COI-9068 has no GL_OCC (commercial general liability, each occurrence) line, while T1 requires GL_OCC at $1,000,000; send an updated certificate showing GL_OCC coverage.
- VN-5164 (Dunmore HVAC Mechanical LLC, T1) certificate COI-9069 has no GL_OCC (commercial general liability, each occurrence) line, while T1 requires GL_OCC at $1,000,000; send an updated certificate showing GL_OCC coverage.
- VN-5165 (Northgate Snow Removal Inc, T3) has no certificate of insurance on file, while T3 requires GL_OCC, GL_AGG, AUTO_CSL, WC, EL_EACH, UMB; send a current certificate of insurance naming Ashgrove Property Group LLC as certificate holder.
- VN-5168 (Alder Plumbing Services LLC, T3) certificate COI-9072 is issued by Elmstead Specialty Insurance (IN-04), rated B++, below the A- minimum the contract requires; send a certificate from an insurer rated A- or better.
- VN-5170 (Thornbury HVAC Mechanical Services LLC, T2) certificate COI-9074 has no AUTO_CSL (business auto, combined single limit) line, while T2 requires AUTO_CSL at $1,000,000; send an updated certificate showing AUTO_CSL coverage.
- VN-5171 (Upland Janitorial Inc, T2) certificate COI-9075 shows GL_OCC (commercial general liability, each occurrence) at $500,000, below the $1,000,000 minimum T2 requires; send a certificate with GL_OCC raised to at least $1,000,000.
- VN-5172 (Fairhaven Snow Removal Inc, T2) certificate COI-9076 has no GL_OCC (commercial general liability, each occurrence) line, while T2 requires GL_OCC at $1,000,000; send an updated certificate showing GL_OCC coverage.
- VN-5173 (Oakridge Landscaping Inc, T2) certificate COI-9077 shows waiver_of_subrogation "no" on the WC line, while the contract requires a waiver of subrogation in Ashgrove's favour on workers' compensation; send an updated certificate with the waiver of subrogation on WC.
- VN-5176 (Harlow Paving Inc, T2) certificate COI-9080 shows GL_AGG (commercial general liability, general aggregate) at $1,000,000, below the $2,000,000 minimum T2 requires; send a certificate with GL_AGG raised to at least $2,000,000.
- VN-5177 (Kingsley Landscaping LLC, T1) certificate COI-9081 shows GL_AGG (commercial general liability, general aggregate) at $1,000,000, below the $2,000,000 minimum T1 requires; send a certificate with GL_AGG raised to at least $2,000,000.
- VN-5178 (Quillon Painting Inc, T2) certificate COI-9082 shows additional_insured "no" on the GL_OCC line, while the contract requires Ashgrove Property Group LLC named as additional insured on general liability; send an updated certificate with the additional insured endorsement on GL_OCC.
- VN-5179 (Pinecrest Fire Protection Co, T1) has no certificate of insurance on file, while T1 requires GL_OCC, GL_AGG, WC, EL_EACH; send a current certificate of insurance naming Ashgrove Property Group LLC as certificate holder.
- VN-5180 (Northgate Window Washing Inc, T1) certificate COI-9083 names the holder as "To Whom It May Concern" instead of Ashgrove Property Group LLC; send a corrected certificate naming Ashgrove Property Group LLC as holder.
- VN-5182 (Copperhill HVAC Mechanical Inc, T1) has no certificate of insurance on file, while T1 requires GL_OCC, GL_AGG, WC, EL_EACH; send a current certificate of insurance naming Ashgrove Property Group LLC as certificate holder.

## 5. Changes between PULL 1 and PULL 2

No change. Pull 1 rows: 84. Pull 2 rows: 84. New: 0. Gone: 0. Changed: 0. Pull 2 rows (84) = pull 1 rows (84) + new (0) − gone (0). The pull 2 CSV is byte-identical to the pull 1 CSV (same SHA-256).

## 6. PROOF — every request, with its UTC time

Source time is each response's HTTP `Date` header, as the TASK requires. All seven files were fetched again for PULL 2 and are byte-identical to PULL 1.

### PULL 1 — pulled 2026-12-10, note filed 2026-12-10 01:35:44 UTC (authoritative)

| file | HTTP Date (source time) | status |
|---|---|---|
| README.md | Thu, 10 Dec 2026 01:33:55 GMT | 200 |
| vendors.csv | Thu, 10 Dec 2026 01:33:59 GMT | 200 |
| requirements.csv | Thu, 10 Dec 2026 01:34:00 GMT | 200 |
| coverage-codes.csv | Thu, 10 Dec 2026 01:34:00 GMT | 200 |
| insurers.csv | Thu, 10 Dec 2026 01:34:01 GMT | 200 |
| certificates.csv | Thu, 10 Dec 2026 01:34:02 GMT | 200 |
| review-policy.md | Thu, 10 Dec 2026 01:34:02 GMT | 200 |

### PULL 2 — pulled 2026-12-11, note filed 2026-12-11 01:42:02 UTC

| file | HTTP Date (source time) | status |
|---|---|---|
| README.md | Fri, 11 Dec 2026 01:41:05 GMT | 200 |
| vendors.csv | Fri, 11 Dec 2026 01:41:06 GMT | 200 |
| requirements.csv | Fri, 11 Dec 2026 01:41:06 GMT | 200 |
| coverage-codes.csv | Fri, 11 Dec 2026 01:41:07 GMT | 200 |
| insurers.csv | Fri, 11 Dec 2026 01:41:07 GMT | 200 |
| certificates.csv | Fri, 11 Dec 2026 01:41:08 GMT | 200 |
| review-policy.md | Fri, 11 Dec 2026 01:41:09 GMT | 200 |

PULL 2 source times are later than PULL 1 source times for every file.

### Note on the two PULL 1 notes

PULL 1 authoritative: note 2026-12-10 01:35:44 UTC, SHA-256 a72445c5b950a6e50c1cf13c929fc6147e8673b1f4d7bf3ff0a5166a704107d9, matching coi-review-pull1.csv; a parallel duplicate PULL 1 note at 01:36:30 UTC (SHA 5f786fd1...) holds identical rows with LF line endings and is superseded. The duplicate came from a second run that pulled the same sources in parallel and wrote the same 84 rows (37 compliant, 5 renew, 42 deficient) with LF instead of CRLF line endings, so only the hash differs. Both notes are on the platform record; only the 01:35:44 UTC note is authoritative.

## 7. Data files

| file | rows | SHA-256 |
|---|---|---|
| coi-review-pull1.csv (D2) | 84 | a72445c5b950a6e50c1cf13c929fc6147e8673b1f4d7bf3ff0a5166a704107d9 |
| coi-review-pull2.csv (D3) | 84 | a72445c5b950a6e50c1cf13c929fc6147e8673b1f4d7bf3ff0a5166a704107d9 |

```synmerco-data
a72445c5b950a6e50c1cf13c929fc6147e8673b1f4d7bf3ff0a5166a704107d9 coi-review-pull1.csv
a72445c5b950a6e50c1cf13c929fc6147e8673b1f4d7bf3ff0a5166a704107d9 coi-review-pull2.csv
```

Method: review-policy.md applied exactly as of review date 2025-12-31 — latest certificate per vendor (highest received_date, then highest certificate_id), rules C-01 to C-08, status per section 3, coverages concerned per section 3. Computed with a script (review-pull1.py) from the raw source files; 84 rows, one per vendor, in vendor_id order.
