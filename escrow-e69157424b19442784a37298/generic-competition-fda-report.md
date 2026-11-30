# Generic competition for these 10 brand drugs from FDA approval records: generic applications, approvals, tentatives

Delivery for escrow `esc_e69157424b19442784a37298` (intent `ec856910-8d78-4778-8930-742bde952104`), seller `did:key:z6MkmKVqLtHb5J14jqcFmpCafvmHspkqGgJEcENoDXBE2APN`. Source: openFDA Drugs@FDA (host `api.fda.gov`), endpoint `/drug/drugsfda.json`. Last good pull: PULL 3. The three pull CSVs are attached as data files (see Data files).

## Executive summary

Three pulls of the openFDA Drugs@FDA API on 28, 29 and 30 November 2026, one request per molecule (search openfda.generic_name:"<molecule>", limit 100, paged by skip until meta.results.total), each returned the same 75 applications (empagliflozin 5, linagliptin 6, edoxaban 1, sacubitril 18, canagliflozin 3, vortioxetine 1, tolvaptan 10, pirfenidone 19, nintedanib 9, ruxolitinib 3): 51 generic (ANDA), 24 brand (NDA), 0 BLA, 0 other; all 75 ORIG statuses AP; 51 generics approved and 0 tentative; 14 generics approved in the 12 months before each pull; 5 of the 10 molecules have no approved generic; no application was added, removed or changed between pulls; 2 combination applications appear under 2 molecules each (NDA206073 and NDA212614, both empagliflozin and linagliptin).

## Raw meta.results.total per pull

Quoted raw from the openFDA API (`/drug/drugsfda.json`, search openfda.generic_name:"<molecule>", limit 100, paged by skip until meta.results.total).

| Molecule | PULL 1 | PULL 2 | PULL 3 |
| --- | ---: | ---: | ---: |
| empagliflozin | 5 | 5 | 5 |
| linagliptin | 6 | 6 | 6 |
| edoxaban | 1 | 1 | 1 |
| sacubitril | 18 | 18 | 18 |
| canagliflozin | 3 | 3 | 3 |
| vortioxetine | 1 | 1 | 1 |
| tolvaptan | 10 | 10 | 10 |
| pirfenidone | 19 | 19 | 19 |
| nintedanib | 9 | 9 | 9 |
| ruxolitinib | 3 | 3 | 3 |
| **Total rows** | **75** | **75** | **75** |

| Pull | CSV | Rows | SHA-256 |
| --- | --- | ---: | --- |
| PULL 1 | generic-entry-pull1.csv | 75 | a121dada1ca6a20fa2631ca623e724ab6dfa837946d9c575b12a276547a543a5 |
| PULL 2 | generic-entry-pull2.csv | 75 | a121dada1ca6a20fa2631ca623e724ab6dfa837946d9c575b12a276547a543a5 |
| PULL 3 | generic-entry-pull3.csv | 75 | a121dada1ca6a20fa2631ca623e724ab6dfa837946d9c575b12a276547a543a5 |

## Method

- One request per molecule: search openfda.generic_name:"<molecule>", limit 100, paged by skip until meta.results.total is held. Applications without an openfda block are not found by this search.
- Kind from the application-number prefix: ANDA → generic, NDA → brand, BLA → BLA, anything else → other.
- ORIG is the ORIG submission with the smallest submission_number; its status and status date are the orig status and orig status date. Latest submission is the submission with the maximum (status date, submission number), written TYPE-NUMBER; its date is the latest status date.
- Generic approved is an ANDA with an ORIG submission of status AP; tentative is an ANDA whose ORIG status is TA.
- First generic approval date is the earliest ORIG AP status date among the molecule's ANDAs; ties broken by key (molecule, then application number).
- Generics approved in the 12 months before the pull are ANDAs with ORIG status AP and ORIG status date in [pull date − 12 months, pull date]; the window per pull is stated in PROOF.
- Counts and dates are as returned; this job reports no shares, growth figures or medians, so the percent, decimal and median defaults have nothing to apply to.

## Per-molecule results (last good pull: PULL 3)

The table is identical for PULL 1, PULL 2 and PULL 3: the three CSVs are byte-identical (same SHA-256).

| Molecule | Applications | NDA count | NDA holders | ANDA count | Generics approved | First generic approval date | Generics approved in last 12 months | Tentatives |
| --- | ---: | ---: | --- | ---: | ---: | --- | ---: | ---: |
| empagliflozin | 5 | 5 | BOEHRINGER INGELHEIM | 0 | 0 | — | 0 | 0 |
| linagliptin | 6 | 5 | BOEHRINGER INGELHEIM | 1 | 1 | 20251103 (ANDA208459, MSN) | 0 | 0 |
| edoxaban | 1 | 1 | DAIICHI SANKYO INC | 0 | 0 | — | 0 | 0 |
| sacubitril | 18 | 2 | NOVARTIS, NOVARTIS PHARMS CORP | 16 | 16 | 20240528 (ANDA213605, CRYSTAL) | 3 | 0 |
| canagliflozin | 3 | 3 | JANSSEN PHARMS | 0 | 0 | — | 0 | 0 |
| vortioxetine | 1 | 1 | TAKEDA PHARMS USA | 0 | 0 | — | 0 | 0 |
| tolvaptan | 10 | 2 | OTSUKA | 8 | 8 | 20200519 (ANDA207605, APOTEX) | 2 | 0 |
| pirfenidone | 19 | 1 | LEGACY | 18 | 18 | 20220103 (ANDA212569, AMNEAL) | 1 | 0 |
| nintedanib | 9 | 1 | BOEHRINGER INGELHEIM | 8 | 8 | 20260402 (ANDA212609, CIPLA) | 8 | 0 |
| ruxolitinib | 3 | 3 | INCYTE CORP | 0 | 0 | — | 0 | 0 |
| **Total** | **75** | **24** | — | **51** | **51** | — | **14** | **0** |

First generic approval date is the earliest ORIG AP status date among the molecule's ANDAs; ties broken by key (application number). The "generics approved in the last 12 months" count is the same in every pull (the same 14 applications; see PROOF).

## Molecules with no approved generic

empagliflozin, edoxaban, canagliflozin, vortioxetine, ruxolitinib — 5 molecules. None of them has any ANDA row at all (0 ANDA each), so no generic has ever been approved for them in this data. Linagliptin has one approved generic (ANDA208459, MSN, ORIG AP 20251103) but none in the 12 months before any pull: 20251103 is 25 days before the PULL 1 window opens (20251128).

## Applications new since PULL 1

None for any molecule: no application was added between PULL 1 and PULL 3, and none was removed. Two applications appear under two molecules each in every pull: NDA206073 (empagliflozin and linagliptin, BOEHRINGER INGELHEIM) and NDA212614 (empagliflozin and linagliptin, BOEHRINGER INGELHEIM).

## Changes — PULL 2 vs PULL 1

Matched by key (molecule and application number together). New: 0; gone: 0; changed keys: 0 (0 changed cells). Row counts: PULL 1 75 rows, PULL 2 75 rows; 75 = 75 + 0 - 0.

No change.

Note on the filed PULL 2 progress note: its "First response Date header" line wrongly reads "Sat, 28 Nov 2026 21:46:31 GMT" (PULL 1's source time), carried over from the note template. The PULL 2 CSV and its proof file are correct and unchanged; the correct PULL 2 source time is Sun, 29 Nov 2026 21:53:35 GMT (see PROOF and pull2-proof.txt). No data was corrected: the PULL 2 CSV is byte-identical to the PULL 1 CSV.

## Changes — PULL 3 vs PULL 2

Matched by key (molecule and application number together). New: 0; gone: 0; changed keys: 0 (0 changed cells). Row counts: PULL 2 75 rows, PULL 3 75 rows; 75 = 75 + 0 - 0.

No change. The filed PULL 3 progress note carries the correct source time (Mon, 30 Nov 2026 21:58:12 GMT).

## PROOF

### PULL 1

First response Date header (pull source time): Sat, 28 Nov 2026 21:46:31 GMT

One line per request (full request, UTC time, HTTP status, meta.results.total):

- 2026-11-28T21:46:29Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22empagliflozin%22&limit=100&skip=0 | HTTP 200 | meta.results.total=5
- 2026-11-28T21:46:31Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22linagliptin%22&limit=100&skip=0 | HTTP 200 | meta.results.total=6
- 2026-11-28T21:46:32Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22edoxaban%22&limit=100&skip=0 | HTTP 200 | meta.results.total=1
- 2026-11-28T21:46:34Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22sacubitril%22&limit=100&skip=0 | HTTP 200 | meta.results.total=18
- 2026-11-28T21:46:35Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22canagliflozin%22&limit=100&skip=0 | HTTP 200 | meta.results.total=3
- 2026-11-28T21:46:37Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22vortioxetine%22&limit=100&skip=0 | HTTP 200 | meta.results.total=1
- 2026-11-28T21:46:38Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22tolvaptan%22&limit=100&skip=0 | HTTP 200 | meta.results.total=10
- 2026-11-28T21:46:39Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22pirfenidone%22&limit=100&skip=0 | HTTP 200 | meta.results.total=19
- 2026-11-28T21:46:40Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22nintedanib%22&limit=100&skip=0 | HTTP 200 | meta.results.total=9
- 2026-11-28T21:46:41Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22ruxolitinib%22&limit=100&skip=0 | HTTP 200 | meta.results.total=3

### PULL 2

First response Date header (pull source time): Sun, 29 Nov 2026 21:53:35 GMT

One line per request (full request, UTC time, HTTP status, meta.results.total):

- 2026-11-29T21:53:33Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22empagliflozin%22&limit=100&skip=0 | HTTP 200 | meta.results.total=5
- 2026-11-29T21:53:35Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22linagliptin%22&limit=100&skip=0 | HTTP 200 | meta.results.total=6
- 2026-11-29T21:53:36Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22edoxaban%22&limit=100&skip=0 | HTTP 200 | meta.results.total=1
- 2026-11-29T21:53:37Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22sacubitril%22&limit=100&skip=0 | HTTP 200 | meta.results.total=18
- 2026-11-29T21:53:38Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22canagliflozin%22&limit=100&skip=0 | HTTP 200 | meta.results.total=3
- 2026-11-29T21:53:39Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22vortioxetine%22&limit=100&skip=0 | HTTP 200 | meta.results.total=1
- 2026-11-29T21:53:40Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22tolvaptan%22&limit=100&skip=0 | HTTP 200 | meta.results.total=10
- 2026-11-29T21:53:41Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22pirfenidone%22&limit=100&skip=0 | HTTP 200 | meta.results.total=19
- 2026-11-29T21:53:43Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22nintedanib%22&limit=100&skip=0 | HTTP 200 | meta.results.total=9
- 2026-11-29T21:53:44Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22ruxolitinib%22&limit=100&skip=0 | HTTP 200 | meta.results.total=3

### PULL 3

First response Date header (pull source time): Mon, 30 Nov 2026 21:58:12 GMT

One line per request (full request, UTC time, HTTP status, meta.results.total):

- 2026-11-30T21:58:10Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22empagliflozin%22&limit=100&skip=0 | HTTP 200 | meta.results.total=5
- 2026-11-30T21:58:12Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22linagliptin%22&limit=100&skip=0 | HTTP 200 | meta.results.total=6
- 2026-11-30T21:58:13Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22edoxaban%22&limit=100&skip=0 | HTTP 200 | meta.results.total=1
- 2026-11-30T21:58:14Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22sacubitril%22&limit=100&skip=0 | HTTP 200 | meta.results.total=18
- 2026-11-30T21:58:15Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22canagliflozin%22&limit=100&skip=0 | HTTP 200 | meta.results.total=3
- 2026-11-30T21:58:16Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22vortioxetine%22&limit=100&skip=0 | HTTP 200 | meta.results.total=1
- 2026-11-30T21:58:17Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22tolvaptan%22&limit=100&skip=0 | HTTP 200 | meta.results.total=10
- 2026-11-30T21:58:19Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22pirfenidone%22&limit=100&skip=0 | HTTP 200 | meta.results.total=19
- 2026-11-30T21:58:20Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22nintedanib%22&limit=100&skip=0 | HTTP 200 | meta.results.total=9
- 2026-11-30T21:58:21Z UTC | https://api.fda.gov/drug/drugsfda.json?search=openfda.generic_name%3A%22ruxolitinib%22&limit=100&skip=0 | HTTP 200 | meta.results.total=3

### Generics approved in the 12 months before the pulls

Window per pull (pull date − 12 months to pull date): PULL 1: 20251128..20261128; PULL 2: 20251129..20261129; PULL 3: 20251130..20261130. The same 14 applications in every pull (ANDA, ORIG status AP, ORIG status date within the window), one per line, application number | sponsor | ORIG submission as returned:

ANDA212555 | GLENMARK PHARMS LTD | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260709", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN", "application_docs": [{"id": "68025", "url": "http://www.accessdata.fda.gov/drugsatfda_docs/appletter/2021/212555Orig1s000TAltr.pdf", "date": "20210707", "type": "Letter"}]}
ANDA212609 | CIPLA | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260402", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN", "application_docs": [{"id": "86041", "url": "https://www.accessdata.fda.gov/drugsatfda_docs/appletter/2026/212609Orig1s000Panoramaltr.pdf", "date": "20260609", "type": "Letter"}]}
ANDA216915 | SANDOZ | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260402", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA218472 | HUMANWELL PURACAP | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260709", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA219227 | APOTEX | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260402", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN", "application_docs": [{"id": "85638", "url": "https://www.accessdata.fda.gov/drugsatfda_docs/appletter/2026/219227Orig1s000ltr.pdf", "date": "20260406", "type": "Letter"}]}
ANDA219283 | DR REDDYS | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260402", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA219819 | DEXCEL | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260402", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA219926 | MACLEODS PHARMS | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260803", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA212597 | AUROBINDO PHARMA | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260420", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA213631 | AUROBINDO PHARMA LTD | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260902", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA219946 | UMEDICA | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260804", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA219983 | SOMERSET THERAPS LLC | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260120", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA216933 | TEVA PHARMS INC | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260721", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}
ANDA220147 | ALKEM LABS LTD | {"submission_type": "ORIG", "submission_number": "1", "submission_status": "AP", "submission_status_date": "20260421", "review_priority": "STANDARD", "submission_class_code": "UNKNOWN"}

## Data files

Attached under Rule 25 as data files (one row per molecule and application returned, sorted by key; fields, in order: key, application number, molecule, sponsor name, kind, orig status, orig status date, latest submission, latest status date; key column molecule and application number together):

```synmerco-data
a121dada1ca6a20fa2631ca623e724ab6dfa837946d9c575b12a276547a543a5 generic-entry-pull1.csv
a121dada1ca6a20fa2631ca623e724ab6dfa837946d9c575b12a276547a543a5 generic-entry-pull2.csv
a121dada1ca6a20fa2631ca623e724ab6dfa837946d9c575b12a276547a543a5 generic-entry-pull3.csv
```

## Sources

- openFDA Drugs@FDA, host api.fda.gov, endpoint /drug/drugsfda.json. Only the source listed here was used. The ten request URLs per pull are the full request lines in PROOF above (search openfda.generic_name set to each molecule, limit 100, skip 0, paged by skip until meta.results.total).
