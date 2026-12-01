# Look-alike registration name screen around Coyote Logistics LLC (USDOT 2236410): FMCSA SAFER records compared field by field, three pulls

## Summary

Source: FMCSA SAFER only (host safer.fmcsa.dot.gov, /keywordx.asp searches and /query.asp USDOT snapshots), public, no login. Three keyword searches (`*COYOTE*LOGISTICS*`, `*COYOTE*FREIGHT*`, `*COYOTE*TRANSPORT*`) were run in three timed pulls; every entity they returned other than the reference is a candidate. PULL 1 and PULL 3 succeeded; PULL 2 failed (every request answered HTTP 503 after one retry), so its CSV is header-only and PULL 3 is compared with PULL 1, the last good pull. The last good pull is PULL 3 (source time `Date: Tue, 01 Dec 2026 03:42:01 GMT`): 55 rows = the reference + 54 candidates.

**A similar name does not show wrongdoing.** This report lists registry facts as printed by FMCSA SAFER and draws no conclusion about any entity's intent, conduct or relation to the reference.

## Pulls and data files

| Pull | Status | Source time (HTTP Date header of first request) | CSV | CSV rows (excl. header) | CSV SHA-256 |
|---|---|---|---|---|---|
| PULL 1 | good | `Date: Sun, 29 Nov 2026 03:26:11 GMT` | coyote-lookalikes-pull1.csv | 55 | 44f00d112d329efe16b8e5b94b5b72b86d5a55c26d4d441b4fcf77c1d3b2e5c4 |
| PULL 2 | pull 2 failed | `Date: Mon, 30 Nov 2026 03:35:28 GMT` | coyote-lookalikes-pull2.csv | 0 | 4ec028c4a4d8a0ee2e0b54b253ffd05f25720a33e27cdfc8720c9521e83ff0e8 |
| PULL 3 | good | `Date: Tue, 01 Dec 2026 03:42:01 GMT` | coyote-lookalikes-pull3.csv | 55 | 2872ed1dbe9710190624c8641b6b6ab57dca4f92322916d40c4b9ee536721e83 |

Data files (Rule 25), attached to this escrow; key column `usdot`; columns in this order: usdot, legal name, dba, entity type, usdot status, city, state, power units, form date, authority, mc numbers, same city, same state, broker authority, name distance, recent, as of.

```synmerco-data
44f00d112d329efe16b8e5b94b5b72b86d5a55c26d4d441b4fcf77c1d3b2e5c4 coyote-lookalikes-pull1.csv
4ec028c4a4d8a0ee2e0b54b253ffd05f25720a33e27cdfc8720c9521e83ff0e8 coyote-lookalikes-pull2.csv
2872ed1dbe9710190624c8641b6b6ab57dca4f92322916d40c4b9ee536721e83 coyote-lookalikes-pull3.csv
```

## Rules applied (one rule for every row)

- Rows: the reference plus every distinct USDOT linked from the three search result lists (an entity listed twice is one row). Order: reference, then same city yes before no, then usdot numerically.
- Values exactly as printed in the snapshot; empty when not printed; a field printed on several lines is joined with one space (MC numbers with `; `).
- legal name / dba = `Legal Name:` / `DBA Name:`; entity type = `Entity Type:`; usdot status = `USDOT Status:`; form date = `MCS-150 Form Date:` (the form date of the last biennial update); authority = `Operating Authority Status:` lines up to `*Please Note:` / `For Licensing and Insurance details`; mc numbers = `MC/MX/FF Number(s):`; city and state = last line of `Physical Address:` (`CITY, ST ZIP`); power units = `Power Units:`; as of = the date after `management information systems as of`.
- same city / same state: equal to the reference's CHICAGO / IL. broker authority: yes when authority begins `AUTHORIZED FOR` and names `Broker`. recent: yes when USDOT > 2236410.
- name distance: words counted (one per word added, dropped or replaced; word-level edit distance) after lower-casing, deleting punctuation and dropping the words LLC, Inc, Corp and Co; the lower of legal name and DBA (DBA only when printed) against the reference legal name, which becomes `coyote logistics`.
- The comparison columns are defined for candidates, so they are empty on the reference row.

## Reference profile (PULL 3, as of 11/28/2026)

| Field | Value |
|---|---|
| usdot | 2236410 |
| legal name | COYOTE LOGISTICS LLC |
| dba |  |
| entity type | SHIPPER/BROKER |
| usdot status | ACTIVE |
| city | CHICAGO |
| state | IL |
| power units |  |
| form date |  |
| authority | AUTHORIZED FOR: Broker of Property (Except Household Goods) |
| mc numbers | MC-561135 |
| as of | 11/28/2026 |

## Candidate comparison table (PULL 3, 54 candidates)

| usdot | legal name | dba | state | same city | same state | broker authority | name distance | recent |
|---|---|---|---|---|---|---|---|---|
| 654881 | COYOTE TRANSPORT SERVICES INC |  | NM | no | no | no | 2 | no |
| 1223314 | COY PREECE JR | COYOTE TRANSPORTATION | TX | no | no | no | 1 | no |
| 1349606 | COYOTE TRANSPORT INC |  | FL | no | no | no | 1 | no |
| 1423728 | FRANCIS G HARRELSON | COYOTE TRANSPORT | SC | no | no | no | 1 | no |
| 1714040 | COYOTE TRANSPORT COMPANY |  | VA | no | no | no | 2 | no |
| 1719119 | COYOTE TRANSPORT INC |  | TX | no | no | no | 1 | no |
| 1747412 | COYOTE WAY TRANSPORTATION LLC |  | TX | no | no | no | 2 | no |
| 1755622 | COYOTE TRANSPORTATION INC |  | IL | no | yes | no | 1 | no |
| 1848583 | RICARDO ALANIZ JR | COYOTE TRANSPORT CO | TX | no | no | no | 1 | no |
| 1941786 | COYOTE TRANSPORTATION SERVICES - CTS LLC |  | TX | no | no | no | 3 | no |
| 2217103 | COYOTE TRANSPORTATION INC |  | GA | no | no | no | 1 | no |
| 2249204 | WILD COYOTE LOGISTICS LLC |  | AZ | no | no | no | 1 | yes |
| 2311757 | ANGEL RAMIREZ PULIDO | COYOTE'S TRANSPORT | CA | no | no | no | 2 | yes |
| 2495109 | COYOTE TRANSPORTING LLC |  | SC | no | no | no | 1 | yes |
| 2750841 | ROBERT NAVARRO | COYOTE RUN TRANSPORT | CA | no | no | no | 2 | yes |
| 2753141 | DAVID H JOHNSON | COYOTE TRANSPORTATION | CA | no | no | no | 1 | yes |
| 2908102 | KIMBERLY GUILLORY | COYOTE RUN LOGISTICS | TX | no | no | no | 1 | yes |
| 2933154 | COYOTE'S TRANSPORT LLC |  | FL | no | no | no | 2 | yes |
| 3026737 | EL COYOTE TRANSPORT LLC |  | TX | no | no | no | 2 | yes |
| 3127607 | EL COYOTE TRANSPORT CORP |  | FL | no | no | no | 2 | yes |
| 3193499 | SERGIO OMANA | COYOTE AUTO TRANSPORT | CA | no | no | no | 2 | yes |
| 3256089 | BLACK COYOTE TRANSPORTATION LLC |  | WA | no | no | no | 2 | yes |
| 3389318 | RED COYOTE TRANSPORT INC |  | IL | no | yes | no | 2 | yes |
| 3392654 | COYOTE LOGISTICS |  | TX | no | no | no | 0 | yes |
| 3547462 | RED COYOTE TRANSPORT INC |  | IL | no | yes | no | 2 | yes |
| 3624286 | EL COYOTE TRANSPORTATION & LOGISTICS |  | WA | no | no | no | 2 | yes |
| 3660775 | MADCOYOTE FREIGHT SOLUTION LLC |  | TX | no | no | no | 3 | yes |
| 3670631 | COYOTE EXPRESS TRANSPORT LLC |  | TX | no | no | no | 2 | yes |
| 3788657 | COYOTE CREEK TRANSPORT LLC |  | SD | no | no | no | 2 | yes |
| 3904939 | COYOTE TRANSPORTATION LLC |  | FL | no | no | no | 1 | yes |
| 3937799 | COYOTE LOGISTICS LLC |  | TX | no | no | no | 0 | yes |
| 4055568 | COYOTE TRANSPORT LLC |  | CA | no | no | no | 1 | yes |
| 4088943 | COYOTE XPRESS LOGISTICS INC |  | IL | no | yes | yes | 1 | yes |
| 4169466 | COYOTE TRANSPORT AND TOW |  | NC | no | no | no | 3 | yes |
| 4188008 | COYOTE TRANSPORT SERVICES LLC |  | MI | no | no | no | 2 | yes |
| 4206594 | MARCO ANTONIO VILLA | COYOTE TRANSPORT | CA | no | no | no | 1 | yes |
| 4210859 | COYOTE FREIGHT LLC | COYOTE FREIGHT | ID | no | no | no | 1 | yes |
| 4293753 | COYOTE LOGISTICS LLC |  | NC | no | no | no | 0 | yes |
| 4315313 | COYOTE TRANSPORT LLC |  | NM | no | no | no | 1 | yes |
| 4318619 | COYOTE TRANSPORTATION LLC |  | TX | no | no | no | 1 | yes |
| 4377021 | EL COYOTE EXPRESS HAULING & TRANSPORTATION |  | FL | no | no | no | 4 | yes |
| 4382531 | JAMES B LAMBERT | COYOTE TRANSPORT | WV | no | no | no | 1 | yes |
| 4384308 | COYOTE USA TRANSPORT LLC |  | TX | no | no | no | 2 | yes |
| 4389316 | COYOTE TRANSPORT LLC |  | NY | no | no | no | 1 | yes |
| 4398109 | COYOTE TRANSPORTATION LLC |  | SD | no | no | no | 1 | yes |
| 4446768 | COYOTE TRANSPORT LLC |  | MA | no | no | no | 1 | yes |
| 4459367 | COYOTE FREIGHT CO LLC |  | TX | no | no | no | 1 | yes |
| 4491754 | BD1VENTURES LLC | COYOTE LOGISTICS | AL | no | no | no | 0 | yes |
| 4544010 | THE COYOTE TRANSPORTATION LLC |  | CA | no | no | no | 2 | yes |
| 4547250 | COYOTE TRANSPORT LLC |  | CA | no | no | no | 1 | yes |
| 4576513 | COYOTE AZUL TRANSPORT |  | CA | no | no | no | 2 | yes |
| 6827443 | COYOTE TRANSPORT LLC |  | OH | no | no | no | 1 | yes |
| 8439486 | COYOTE TRANSPORTATION SERVICES - CTS, LLC |  | TX | no | no | no | 3 | yes |
| 8767569 | COYOTE PRIME FREIGHT LLC |  | TX | no | no | no | 2 | yes |

## Counts (PULL 3, 54 candidates)

By state (count descending, then name):

| state | candidates |
|---|---|
| TX | 16 |
| CA | 9 |
| FL | 5 |
| IL | 4 |
| NC | 2 |
| NM | 2 |
| SC | 2 |
| SD | 2 |
| WA | 2 |
| AL | 1 |
| AZ | 1 |
| GA | 1 |
| ID | 1 |
| MA | 1 |
| MI | 1 |
| NY | 1 |
| OH | 1 |
| VA | 1 |
| WV | 1 |
| total | 54 |

By entity type (count descending, then name):

| entity type | candidates |
|---|---|
| CARRIER | 46 |
| BROKER | 5 |
| BROKER/IEP | 1 |
| CARRIER/BROKER/IEP | 1 |
| FREIGHT FORWARDER/BROKER | 1 |
| total | 54 |

## Lists (PULL 3)

1. Candidates sharing the reference's city (CHICAGO): 0.

- none found (no candidate's Physical Address city is CHICAGO)

2. Candidates with broker authority: 1.

- 4088943 COYOTE XPRESS LOGISTICS INC (IL; 1)

3. Candidates at a name distance of one word or less: 29 (state; distance).

- 1223314 COY PREECE JR / DBA COYOTE TRANSPORTATION (TX; 1)
- 1349606 COYOTE TRANSPORT INC (FL; 1)
- 1423728 FRANCIS G HARRELSON / DBA COYOTE TRANSPORT (SC; 1)
- 1719119 COYOTE TRANSPORT INC (TX; 1)
- 1755622 COYOTE TRANSPORTATION INC (IL; 1)
- 1848583 RICARDO ALANIZ JR / DBA COYOTE TRANSPORT CO (TX; 1)
- 2217103 COYOTE TRANSPORTATION INC (GA; 1)
- 2249204 WILD COYOTE LOGISTICS LLC (AZ; 1)
- 2495109 COYOTE TRANSPORTING LLC (SC; 1)
- 2753141 DAVID H JOHNSON / DBA COYOTE TRANSPORTATION (CA; 1)
- 2908102 KIMBERLY GUILLORY / DBA COYOTE RUN LOGISTICS (TX; 1)
- 3392654 COYOTE LOGISTICS (TX; 0)
- 3904939 COYOTE TRANSPORTATION LLC (FL; 1)
- 3937799 COYOTE LOGISTICS LLC (TX; 0)
- 4055568 COYOTE TRANSPORT LLC (CA; 1)
- 4088943 COYOTE XPRESS LOGISTICS INC (IL; 1)
- 4206594 MARCO ANTONIO VILLA / DBA COYOTE TRANSPORT (CA; 1)
- 4210859 COYOTE FREIGHT LLC / DBA COYOTE FREIGHT (ID; 1)
- 4293753 COYOTE LOGISTICS LLC (NC; 0)
- 4315313 COYOTE TRANSPORT LLC (NM; 1)
- 4318619 COYOTE TRANSPORTATION LLC (TX; 1)
- 4382531 JAMES B LAMBERT / DBA COYOTE TRANSPORT (WV; 1)
- 4389316 COYOTE TRANSPORT LLC (NY; 1)
- 4398109 COYOTE TRANSPORTATION LLC (SD; 1)
- 4446768 COYOTE TRANSPORT LLC (MA; 1)
- 4459367 COYOTE FREIGHT CO LLC (TX; 1)
- 4491754 BD1VENTURES LLC / DBA COYOTE LOGISTICS (AL; 0)
- 4547250 COYOTE TRANSPORT LLC (CA; 1)
- 6827443 COYOTE TRANSPORT LLC (OH; 1)

4. Candidates that appeared or dropped out, per pull:

- PULL 1: first pull; all 54 candidates appear for the first time (listed in the PULL 1 CSV).
- PULL 2: pull 2 failed; no candidate list.
- PULL 3 (against PULL 1, the last good pull): appeared 0 (none); dropped out 0 (none).

## Changes

Matched by key `usdot`; Changes columns: all columns after usdot.

### PULL 2 vs PULL 1

pull 2 failed (every request HTTP 503 after one retry; see PROOF). Row counts: PULL 1 55, PULL 2 0 (header only).

### PULL 3 vs PULL 2 (PULL 2 failed, so compared with PULL 1, the last good pull)

- new: 0
- gone: 0
- changed: 55 keys (57 key-column changes)
- row counts: PULL 1 55, PULL 3 55 (55 = 55 + 0 - 0)

Changed values (column: PULL 1 value -> PULL 3 value: keys):

- as of: 11/26/2026 -> 11/28/2026: 55 key(s): 2236410, 654881, 1223314, 1349606, 1423728, 1714040, 1719119, 1747412, 1755622, 1848583, 1941786, 2217103, 2249204, 2311757, 2495109, 2750841, 2753141, 2908102, 2933154, 3026737, 3127607, 3193499, 3256089, 3389318, 3392654, 3547462, 3624286, 3660775, 3670631, 3788657, 3904939, 3937799, 4055568, 4088943, 4169466, 4188008, 4206594, 4210859, 4293753, 4315313, 4318619, 4377021, 4382531, 4384308, 4389316, 4398109, 4446768, 4459367, 4491754, 4544010, 4547250, 4576513, 6827443, 8439486, 8767569
- authority: NOT AUTHORIZED -> AUTHORIZED FOR: Motor Carrier of Property (Except Household Goods): 1 key(s): 4547250
- mc numbers: (empty) -> MC-54049685: 1 key(s): 4547250

## ACCEPTANCE checklist

1. PASS. coyote-lookalikes-pull1.csv (55 rows), coyote-lookalikes-pull2.csv (header only: pull 2 failed) and coyote-lookalikes-pull3.csv (55 rows) are attached as Rule 25 data files with exactly the listed columns in order (see Pulls and data files); one row for the reference and each distinct entity the three searches return (PROOF search lists).
2. PASS. Each row's values are taken from that entity's own snapshot for that pull; the PROOF quotes, per pull and per entity, the snapshot lines holding every reported field.
3. PASS. Comparison values, counts and lists follow the TASK definitions stated under Rules applied; counts and lists are from PULL 3, the last good pull; Changes compare PULL 3 with PULL 1 because PULL 2 failed.
4. PASS. Facts only, as printed by FMCSA SAFER; the report states once that a similar name does not show wrongdoing and draws no conclusion about any entity's intent.
5. PASS. Platform record (GET /v1/escrows/esc_f2f30efd64ea42e4865b26d6/progress): PULL 1 note recordedAt 2026-11-29 03:26:37Z, PULL 2 note 2026-11-30 03:35:52Z (24h09m later; pull 2 failed, header-only CSV), PULL 3 note 2026-12-01 03:42:07Z (24h06m after PULL 2), each with its CSV row count and SHA-256 as in the table above. Source times rise: `Date: Sun, 29 Nov 2026 03:26:11 GMT` < `Date: Mon, 30 Nov 2026 03:35:28 GMT` < `Date: Tue, 01 Dec 2026 03:42:01 GMT`. Change counts agree with the CSV files.

## PROOF

All requests are HTTP GET on host safer.fmcsa.dot.gov. Search URL: `https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=<searchstring>&SEARCHTYPE=`. Snapshot URL: `https://safer.fmcsa.dot.gov/query.asp?searchtype=ANY&query_type=queryCarrierSnapshot&query_param=USDOT&query_string=<USDOT>`. Search result lists are the result table's text lines exactly as printed (name line, then location line). Each snapshot block starts with its request line `== <USDOT> <UTC time> <HTTP status>` (first attempt unless marked), followed by consecutive text lines of that entity's page exactly as returned, cut where the reported values are; an empty line separates cuts (the page text has no empty lines) (cuts: as-of line; Entity Type to USDOT Status; MCS-150 Form Date; Operating Authority Status; MC/MX/FF Number(s); Legal Name and DBA Name; last Physical Address line; Power Units). A label followed by an empty line printed no value. Text of a page = tags removed, a line break at each `<br>` and cell end, spaces collapsed, empty lines dropped.

### PULL 1

First request: GET https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*LOGISTICS*&SEARCHTYPE= at 2026-11-29T03:26:10Z. HTTP Date response header of that first request: `Date: Sun, 29 Nov 2026 03:26:11 GMT`

Search requests (URL | UTC | HTTP status | attempt):

```
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*LOGISTICS*&SEARCHTYPE= | 2026-11-29T03:26:10Z | 200 | attempt 1
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*FREIGHT*&SEARCHTYPE= | 2026-11-29T03:26:11Z | 200 | attempt 1
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*TRANSPORT*&SEARCHTYPE= | 2026-11-29T03:26:11Z | 200 | attempt 1
```

Search `*COYOTE*LOGISTICS*` result list as printed (9 results):

```
Possible Keyword Matches
CARRIER/DBA NAME
LOCATION
COYOTE LOGISTICS
MOBILE, AL
COYOTE LOGISTICS
ARLINGTON, TX
COYOTE LOGISTICS LLC
LYTLE, TX
COYOTE LOGISTICS LLC
CHICAGO, IL
COYOTE LOGISTICS LLC
KINGS MOUNTAIN, NC
COYOTE RUN LOGISTICS
SPRING, TX
COYOTE XPRESS LOGISTICS INC
SHOREWOOD, IL
EL COYOTE TRANSPORTATION & LOGISTICS
TACOMA, WA
WILD COYOTE LOGISTICS LLC
GILBERT, AZ
```

Search `*COYOTE*FREIGHT*` result list as printed (5 results):

```
Possible Keyword Matches
CARRIER/DBA NAME
LOCATION
COYOTE FREIGHT
HANSEN, ID
COYOTE FREIGHT CO LLC
AMARILLO, TX
COYOTE FREIGHT LLC
HANSEN, ID
COYOTE PRIME FREIGHT LLC
BUDA, TX
MADCOYOTE FREIGHT SOLUTION LLC
SAN ANTONIO, TX
```

Search `*COYOTE*TRANSPORT*` result list as printed (43 results):

```
Possible Keyword Matches
CARRIER/DBA NAME
LOCATION
BLACK COYOTE TRANSPORTATION LLC
CHEHALIS, WA
COYOTE AUTO TRANSPORT
EL CENTRO, CA
COYOTE AZUL TRANSPORT
SOUTH GATE, CA
COYOTE CREEK TRANSPORT LLC
WHITE, SD
COYOTE EXPRESS TRANSPORT LLC
RIO HONDO, TX
COYOTE RUN TRANSPORT
FRESNO, CA
COYOTE TRANSPORT
WALTERBORO, SC
COYOTE TRANSPORT
IAEGER, WV
COYOTE TRANSPORT
SAN JOSE, CA
COYOTE TRANSPORT AND TOW
CREEDMOOR, NC
COYOTE TRANSPORT CO
NEEDVILLE, TX
COYOTE TRANSPORT COMPANY
STERLING, VA
COYOTE TRANSPORT INC
HEMPSTEAD, TX
COYOTE TRANSPORT INC
ORLANDO, FL
COYOTE TRANSPORT LLC
SAN YSIDRO, CA
COYOTE TRANSPORT LLC
WAYLAND, NY
COYOTE TRANSPORT LLC
QUEMADO, NM
COYOTE TRANSPORT LLC
CASTALIA, OH
COYOTE TRANSPORT LLC
MELROSE, MA
COYOTE TRANSPORT LLC
SAN YSIDRO, CA
COYOTE TRANSPORT SERVICES INC
TIJERAS, NM
COYOTE TRANSPORT SERVICES LLC
DEARBORN HEIGHTS, MI
COYOTE TRANSPORTATION
RICHLAND SPRINGS, TX
COYOTE TRANSPORTATION
MARYSVILLE, CA
COYOTE TRANSPORTATION INC
DULUTH, GA
COYOTE TRANSPORTATION INC
BENSENVILLE, IL
COYOTE TRANSPORTATION LLC
WATERTOWN, SD
COYOTE TRANSPORTATION LLC
SAN ANGELO, TX
COYOTE TRANSPORTATION LLC
HIALEAH, FL
COYOTE TRANSPORTATION SERVICES - CTS LLC
HUMBLE, TX
COYOTE TRANSPORTATION SERVICES - CTS, LLC
HUMBLE, TX
COYOTE TRANSPORTING LLC
GOOSE CREEK, SC
COYOTE USA TRANSPORT LLC
WILLS POINT, TX
COYOTE WAY TRANSPORTATION LLC
HEREFORD, TX
COYOTE'S TRANSPORT
LONG BEACH, CA
COYOTE'S TRANSPORT LLC
WINTER HAVEN, FL
EL COYOTE EXPRESS HAULING & TRANSPORTATION
TAMPA, FL
EL COYOTE TRANSPORT CORP
HIALEAH, FL
EL COYOTE TRANSPORT LLC
MERCEDES, TX
EL COYOTE TRANSPORTATION & LOGISTICS
TACOMA, WA
RED COYOTE TRANSPORT INC
CICERO, IL
RED COYOTE TRANSPORT INC
CICERO, IL
THE COYOTE TRANSPORTATION LLC
EXETER, CA
```

Snapshot requests and excerpts, PULL 1 (CSV row order):

```
== 2236410 2026-11-29T03:26:12Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
SHIPPER/BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
AUTHORIZED FOR:
Broker of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-561135

Legal Name:
COYOTE LOGISTICS LLC
DBA Name:

CHICAGO, IL 60647

Power Units:
== 654881 2026-11-29T03:26:12Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/26/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-308061

Legal Name:
COYOTE TRANSPORT SERVICES INC
DBA Name:

TIJERAS, NM 87059

Power Units:
2
== 1223314 2026-11-29T03:26:12Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
05/11/2026

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COY PREECE JR
DBA Name:
COYOTE TRANSPORTATION

RICHLAND SPRINGS, TX 76871

Power Units:
1
== 1349606 2026-11-29T03:26:12Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/23/2005

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT INC
DBA Name:

ORLANDO, FL 32807

Power Units:
1
== 1423728 2026-11-29T03:26:12Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/30/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
FRANCIS G HARRELSON
DBA Name:
COYOTE TRANSPORT

WALTERBORO, SC 29488

Power Units:
1
== 1714040 2026-11-29T03:26:12Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/12/2024

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-628700

Legal Name:
COYOTE TRANSPORT COMPANY
DBA Name:

STERLING, VA 20164

Power Units:
1
== 1719119 2026-11-29T03:26:12Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
09/17/2009

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-630414

Legal Name:
COYOTE TRANSPORT INC
DBA Name:

HEMPSTEAD, TX 77445

Power Units:
1
== 1747412 2026-11-29T03:26:12Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/20/2008

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE WAY TRANSPORTATION LLC
DBA Name:

HEREFORD, TX 79045

Power Units:
1
== 1755622 2026-11-29T03:26:12Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/10/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-676886

Legal Name:
COYOTE TRANSPORTATION INC
DBA Name:

BENSENVILLE, IL 60106-1623

Power Units:
1
== 1848583 2026-11-29T03:26:12Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
02/17/2009

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
RICARDO ALANIZ JR
DBA Name:
COYOTE TRANSPORT CO

NEEDVILLE, TX 77461

Power Units:
1
== 1941786 2026-11-29T03:26:12Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/21/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-691978

Legal Name:
COYOTE TRANSPORTATION SERVICES - CTS LLC
DBA Name:

HUMBLE, TX 77346

Power Units:
0
== 2217103 2026-11-29T03:26:12Z 200
11/26/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-287857

Legal Name:
COYOTE TRANSPORTATION INC
DBA Name:

DULUTH, GA 30136

Power Units:
0
== 2249204 2026-11-29T03:26:12Z 200
11/26/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-752818

Legal Name:
WILD COYOTE LOGISTICS LLC
DBA Name:

GILBERT, AZ 85295

Power Units:
0
== 2311757 2026-11-29T03:26:12Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/11/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-789520

Legal Name:
ANGEL RAMIREZ PULIDO
DBA Name:
COYOTE'S TRANSPORT

LONG BEACH, CA 90813

Power Units:
1
== 2495109 2026-11-29T03:26:13Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/12/2014

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORTING LLC
DBA Name:

GOOSE CREEK, SC 29445

Power Units:
1
== 2750841 2026-11-29T03:26:13Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
ROBERT NAVARRO
DBA Name:
COYOTE RUN TRANSPORT

FRESNO, CA 93722

Power Units:
1
== 2753141 2026-11-29T03:26:13Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
DAVID H JOHNSON
DBA Name:
COYOTE TRANSPORTATION

MARYSVILLE, CA 95901

Power Units:
1
== 2908102 2026-11-29T03:26:13Z 200
11/26/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/11/2016

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
KIMBERLY GUILLORY
DBA Name:
COYOTE RUN LOGISTICS

SPRING, TX 77386

Power Units:
0
== 2933154 2026-11-29T03:26:13Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/27/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1105612

Legal Name:
COYOTE'S TRANSPORT LLC
DBA Name:

WINTER HAVEN, FL 33884

Power Units:
1
== 3026737 2026-11-29T03:26:13Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/14/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
EL COYOTE TRANSPORT LLC
DBA Name:

MERCEDES, TX 78570-5973

Power Units:
1
== 3127607 2026-11-29T03:26:13Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/24/2018

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
EL COYOTE TRANSPORT CORP
DBA Name:

HIALEAH, FL 33010-4328

Power Units:
1
== 3193499 2026-11-29T03:26:13Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/13/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
SERGIO OMANA
DBA Name:
COYOTE AUTO TRANSPORT

EL CENTRO, CA 92243

Power Units:
1
== 3256089 2026-11-29T03:26:13Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/16/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1107450

Legal Name:
BLACK COYOTE TRANSPORTATION LLC
DBA Name:

CHEHALIS, WA 98532

Power Units:
1
== 3389318 2026-11-29T03:26:13Z 200
11/26/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/30/2020

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
RED COYOTE TRANSPORT INC
DBA Name:

CICERO, IL 60804

Power Units:
0
== 3392654 2026-11-29T03:26:13Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/06/2021

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE LOGISTICS
DBA Name:

ARLINGTON, TX 76014

Power Units:
1
== 3547462 2026-11-29T03:26:13Z 200
11/26/2026.

Entity Type:
FREIGHT FORWARDER/BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/11/2021

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-1186815

Legal Name:
RED COYOTE TRANSPORT INC
DBA Name:

CICERO, IL 60804

Power Units:
0
== 3624286 2026-11-29T03:26:13Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/30/2021

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
EL COYOTE TRANSPORTATION & LOGISTICS
DBA Name:

TACOMA, WA 98402-4384

Power Units:
9
== 3660775 2026-11-29T03:26:13Z 200
11/26/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:
06/18/2021

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-1265551

Legal Name:
MADCOYOTE FREIGHT SOLUTION LLC
DBA Name:

SAN ANTONIO, TX 78245

Power Units:
0
== 3670631 2026-11-29T03:26:14Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/25/2023

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE EXPRESS TRANSPORT LLC
DBA Name:

RIO HONDO, TX 78583

Power Units:
1
== 3788657 2026-11-29T03:26:14Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/10/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1359040

Legal Name:
COYOTE CREEK TRANSPORT LLC
DBA Name:

WHITE, SD 57276

Power Units:
1
== 3904939 2026-11-29T03:26:14Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
10/16/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1439713

Legal Name:
COYOTE TRANSPORTATION LLC
DBA Name:

HIALEAH, FL 33010

Power Units:
1
== 3937799 2026-11-29T03:26:14Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/13/2023

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1461476

Legal Name:
COYOTE LOGISTICS LLC
DBA Name:

LYTLE, TX 78052

Power Units:
1
== 4055568 2026-11-29T03:26:14Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/04/2023

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

SAN YSIDRO, CA 92173-1180

Power Units:
1
== 4088943 2026-11-29T03:26:14Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
BROKER/IEP
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/31/2025

Operating Authority Status:
AUTHORIZED FOR:
Broker of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1557226

Legal Name:
COYOTE XPRESS LOGISTICS INC
DBA Name:

SHOREWOOD, IL 60404

Power Units:
0
== 4169466 2026-11-29T03:26:14Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/16/2023

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT AND TOW
DBA Name:

CREEDMOOR, NC 27522-7114

Power Units:
1
== 4188008 2026-11-29T03:26:14Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
02/01/2024

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT SERVICES LLC
DBA Name:

DEARBORN HEIGHTS, MI 48127-1134

Power Units:
1
== 4206594 2026-11-29T03:26:14Z 200
11/26/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/19/2024

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
MARCO ANTONIO VILLA
DBA Name:
COYOTE TRANSPORT

SAN JOSE, CA 95111

Power Units:
1
== 4210859 2026-11-29T03:26:14Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/20/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1626030

Legal Name:
COYOTE FREIGHT LLC
DBA Name:
COYOTE FREIGHT

HANSEN, ID 83334

Power Units:
1
== 4293753 2026-11-29T03:26:14Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/31/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-1671166

Legal Name:
COYOTE LOGISTICS LLC
DBA Name:

KINGS MOUNTAIN, NC 28086

Power Units:
1
== 4315313 2026-11-29T03:26:14Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
06/28/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1682738

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

QUEMADO, NM 87829

Power Units:
1
== 4318619 2026-11-29T03:26:14Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/14/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1684570

Legal Name:
COYOTE TRANSPORTATION LLC
DBA Name:

SAN ANGELO, TX 76901

Power Units:
1
== 4377021 2026-11-29T03:26:14Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/13/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
EL COYOTE EXPRESS HAULING & TRANSPORTATION
DBA Name:

TAMPA, FL 33610-9342

Power Units:
0
== 4382531 2026-11-29T03:26:15Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
05/04/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1821450

Legal Name:
JAMES B LAMBERT
DBA Name:
COYOTE TRANSPORT

IAEGER, WV 24844-6219

Power Units:
1
== 4384308 2026-11-29T03:26:15Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/20/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1719202

Legal Name:
COYOTE USA TRANSPORT LLC
DBA Name:

WILLS POINT, TX 75169

Power Units:
1
== 4389316 2026-11-29T03:26:15Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
06/17/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

WAYLAND, NY 14572

Power Units:
1
== 4398109 2026-11-29T03:26:15Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
CARRIER/BROKER/IEP
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/22/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORTATION LLC
DBA Name:

WATERTOWN, SD 57201

Power Units:
1
== 4446768 2026-11-29T03:26:15Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/31/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

MELROSE, MA 02176

Power Units:
1
== 4459367 2026-11-29T03:26:15Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/17/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE FREIGHT CO LLC
DBA Name:

AMARILLO, TX 79119-8362

Power Units:
1
== 4491754 2026-11-29T03:26:15Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/23/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1775661

Legal Name:
BD1VENTURES LLC
DBA Name:
COYOTE LOGISTICS

MOBILE, AL 36608

Power Units:
1
== 4544010 2026-11-29T03:26:15Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/05/2026

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
THE COYOTE TRANSPORTATION LLC
DBA Name:

EXETER, CA 93221-1412

Power Units:
1
== 4547250 2026-11-29T03:26:15Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/18/2026

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

SAN YSIDRO, CA 92173-1180

Power Units:
1
== 4576513 2026-11-29T03:26:15Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
05/04/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1821120

Legal Name:
COYOTE AZUL TRANSPORT
DBA Name:

SOUTH GATE, CA 90280

Power Units:
1
== 6827443 2026-11-29T03:26:15Z 200
11/26/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
08/13/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-76216590

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

CASTALIA, OH 44824

Power Units:
1
== 8439486 2026-11-29T03:26:15Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORTATION SERVICES - CTS, LLC
DBA Name:

HUMBLE, TX 77346-3224

Power Units:
1
== 8767569 2026-11-29T03:26:15Z 200
11/26/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE PRIME FREIGHT LLC
DBA Name:

BUDA, TX 78610-1239

Power Units:
1
```

### PULL 2

First request: GET https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*LOGISTICS*&SEARCHTYPE= at 2026-11-30T03:35:28Z. HTTP Date response header of that first request: `Date: Mon, 30 Nov 2026 03:35:28 GMT`

Requests (URL | UTC | HTTP status | attempt):

```
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*LOGISTICS*&SEARCHTYPE= | 2026-11-30T03:35:28Z | 503 | attempt 1
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*LOGISTICS*&SEARCHTYPE= | 2026-11-30T03:35:31Z | 503 | attempt 2
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*FREIGHT*&SEARCHTYPE= | 2026-11-30T03:35:34Z | 503 | attempt 1
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*FREIGHT*&SEARCHTYPE= | 2026-11-30T03:35:37Z | 503 | attempt 2
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*TRANSPORT*&SEARCHTYPE= | 2026-11-30T03:35:40Z | 503 | attempt 1
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*TRANSPORT*&SEARCHTYPE= | 2026-11-30T03:35:43Z | 503 | attempt 2
https://safer.fmcsa.dot.gov/query.asp?searchtype=ANY&query_type=queryCarrierSnapshot&query_param=USDOT&query_string=2236410 | 2026-11-30T03:35:46Z | 503 | attempt 1
https://safer.fmcsa.dot.gov/query.asp?searchtype=ANY&query_type=queryCarrierSnapshot&query_param=USDOT&query_string=2236410 | 2026-11-30T03:35:49Z | 503 | attempt 2
```

pull 2 failed: every request failed after one retry (the snapshot of the reference was also tried), so no search list or candidate snapshot exists for this pull and its CSV is header-only. Response body of every failed request (identical bytes, SHA-256 fb2d9f058c2010c57f86a05ae33d282f33e3825290c66b8b120cd177416c6bdf), exactly as returned:

```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN""http://www.w3.org/TR/html4/strict.dtd">
<HTML><HEAD><TITLE>Service Unavailable</TITLE>
<META HTTP-EQUIV="Content-Type" Content="text/html; charset=us-ascii"></HEAD>
<BODY><h2>Service Unavailable</h2>
<hr><p>HTTP Error 503. The service is unavailable.</p>
</BODY></HTML>
```

### PULL 3

First request: GET https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*LOGISTICS*&SEARCHTYPE= at 2026-12-01T03:42:00Z. HTTP Date response header of that first request: `Date: Tue, 01 Dec 2026 03:42:01 GMT`

Search requests (URL | UTC | HTTP status | attempt):

```
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*LOGISTICS*&SEARCHTYPE= | 2026-12-01T03:42:00Z | 200 | attempt 1
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*FREIGHT*&SEARCHTYPE= | 2026-12-01T03:42:01Z | 200 | attempt 1
https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=*COYOTE*TRANSPORT*&SEARCHTYPE= | 2026-12-01T03:42:01Z | 200 | attempt 1
```

Search `*COYOTE*LOGISTICS*` result list as printed (9 results):

```
Possible Keyword Matches
CARRIER/DBA NAME
LOCATION
COYOTE LOGISTICS
MOBILE, AL
COYOTE LOGISTICS
ARLINGTON, TX
COYOTE LOGISTICS LLC
LYTLE, TX
COYOTE LOGISTICS LLC
CHICAGO, IL
COYOTE LOGISTICS LLC
KINGS MOUNTAIN, NC
COYOTE RUN LOGISTICS
SPRING, TX
COYOTE XPRESS LOGISTICS INC
SHOREWOOD, IL
EL COYOTE TRANSPORTATION & LOGISTICS
TACOMA, WA
WILD COYOTE LOGISTICS LLC
GILBERT, AZ
```

Search `*COYOTE*FREIGHT*` result list as printed (5 results):

```
Possible Keyword Matches
CARRIER/DBA NAME
LOCATION
COYOTE FREIGHT
HANSEN, ID
COYOTE FREIGHT CO LLC
AMARILLO, TX
COYOTE FREIGHT LLC
HANSEN, ID
COYOTE PRIME FREIGHT LLC
BUDA, TX
MADCOYOTE FREIGHT SOLUTION LLC
SAN ANTONIO, TX
```

Search `*COYOTE*TRANSPORT*` result list as printed (43 results):

```
Possible Keyword Matches
CARRIER/DBA NAME
LOCATION
BLACK COYOTE TRANSPORTATION LLC
CHEHALIS, WA
COYOTE AUTO TRANSPORT
EL CENTRO, CA
COYOTE AZUL TRANSPORT
SOUTH GATE, CA
COYOTE CREEK TRANSPORT LLC
WHITE, SD
COYOTE EXPRESS TRANSPORT LLC
RIO HONDO, TX
COYOTE RUN TRANSPORT
FRESNO, CA
COYOTE TRANSPORT
WALTERBORO, SC
COYOTE TRANSPORT
IAEGER, WV
COYOTE TRANSPORT
SAN JOSE, CA
COYOTE TRANSPORT AND TOW
CREEDMOOR, NC
COYOTE TRANSPORT CO
NEEDVILLE, TX
COYOTE TRANSPORT COMPANY
STERLING, VA
COYOTE TRANSPORT INC
HEMPSTEAD, TX
COYOTE TRANSPORT INC
ORLANDO, FL
COYOTE TRANSPORT LLC
SAN YSIDRO, CA
COYOTE TRANSPORT LLC
WAYLAND, NY
COYOTE TRANSPORT LLC
QUEMADO, NM
COYOTE TRANSPORT LLC
CASTALIA, OH
COYOTE TRANSPORT LLC
SAN YSIDRO, CA
COYOTE TRANSPORT LLC
MELROSE, MA
COYOTE TRANSPORT SERVICES INC
TIJERAS, NM
COYOTE TRANSPORT SERVICES LLC
DEARBORN HEIGHTS, MI
COYOTE TRANSPORTATION
RICHLAND SPRINGS, TX
COYOTE TRANSPORTATION
MARYSVILLE, CA
COYOTE TRANSPORTATION INC
BENSENVILLE, IL
COYOTE TRANSPORTATION INC
DULUTH, GA
COYOTE TRANSPORTATION LLC
SAN ANGELO, TX
COYOTE TRANSPORTATION LLC
WATERTOWN, SD
COYOTE TRANSPORTATION LLC
HIALEAH, FL
COYOTE TRANSPORTATION SERVICES - CTS LLC
HUMBLE, TX
COYOTE TRANSPORTATION SERVICES - CTS, LLC
HUMBLE, TX
COYOTE TRANSPORTING LLC
GOOSE CREEK, SC
COYOTE USA TRANSPORT LLC
WILLS POINT, TX
COYOTE WAY TRANSPORTATION LLC
HEREFORD, TX
COYOTE'S TRANSPORT
LONG BEACH, CA
COYOTE'S TRANSPORT LLC
WINTER HAVEN, FL
EL COYOTE EXPRESS HAULING & TRANSPORTATION
TAMPA, FL
EL COYOTE TRANSPORT CORP
HIALEAH, FL
EL COYOTE TRANSPORT LLC
MERCEDES, TX
EL COYOTE TRANSPORTATION & LOGISTICS
TACOMA, WA
RED COYOTE TRANSPORT INC
CICERO, IL
RED COYOTE TRANSPORT INC
CICERO, IL
THE COYOTE TRANSPORTATION LLC
EXETER, CA
```

Snapshot requests and excerpts, PULL 3 (CSV row order):

```
== 2236410 2026-12-01T03:42:02Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
SHIPPER/BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
AUTHORIZED FOR:
Broker of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-561135

Legal Name:
COYOTE LOGISTICS LLC
DBA Name:

CHICAGO, IL 60647

Power Units:
== 654881 2026-12-01T03:42:02Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/26/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-308061

Legal Name:
COYOTE TRANSPORT SERVICES INC
DBA Name:

TIJERAS, NM 87059

Power Units:
2
== 1223314 2026-12-01T03:42:02Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
05/11/2026

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COY PREECE JR
DBA Name:
COYOTE TRANSPORTATION

RICHLAND SPRINGS, TX 76871

Power Units:
1
== 1349606 2026-12-01T03:42:02Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/23/2005

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT INC
DBA Name:

ORLANDO, FL 32807

Power Units:
1
== 1423728 2026-12-01T03:42:02Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/30/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
FRANCIS G HARRELSON
DBA Name:
COYOTE TRANSPORT

WALTERBORO, SC 29488

Power Units:
1
== 1714040 2026-12-01T03:42:02Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/12/2024

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-628700

Legal Name:
COYOTE TRANSPORT COMPANY
DBA Name:

STERLING, VA 20164

Power Units:
1
== 1719119 2026-12-01T03:42:02Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
09/17/2009

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-630414

Legal Name:
COYOTE TRANSPORT INC
DBA Name:

HEMPSTEAD, TX 77445

Power Units:
1
== 1747412 2026-12-01T03:42:02Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/20/2008

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE WAY TRANSPORTATION LLC
DBA Name:

HEREFORD, TX 79045

Power Units:
1
== 1755622 2026-12-01T03:42:02Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/10/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-676886

Legal Name:
COYOTE TRANSPORTATION INC
DBA Name:

BENSENVILLE, IL 60106-1623

Power Units:
1
== 1848583 2026-12-01T03:42:02Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
02/17/2009

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
RICARDO ALANIZ JR
DBA Name:
COYOTE TRANSPORT CO

NEEDVILLE, TX 77461

Power Units:
1
== 1941786 2026-12-01T03:42:02Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/21/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-691978

Legal Name:
COYOTE TRANSPORTATION SERVICES - CTS LLC
DBA Name:

HUMBLE, TX 77346

Power Units:
0
== 2217103 2026-12-01T03:42:02Z 200
11/28/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-287857

Legal Name:
COYOTE TRANSPORTATION INC
DBA Name:

DULUTH, GA 30136

Power Units:
0
== 2249204 2026-12-01T03:42:03Z 200
11/28/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-752818

Legal Name:
WILD COYOTE LOGISTICS LLC
DBA Name:

GILBERT, AZ 85295

Power Units:
0
== 2311757 2026-12-01T03:42:03Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/11/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-789520

Legal Name:
ANGEL RAMIREZ PULIDO
DBA Name:
COYOTE'S TRANSPORT

LONG BEACH, CA 90813

Power Units:
1
== 2495109 2026-12-01T03:42:03Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/12/2014

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORTING LLC
DBA Name:

GOOSE CREEK, SC 29445

Power Units:
1
== 2750841 2026-12-01T03:42:03Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
ROBERT NAVARRO
DBA Name:
COYOTE RUN TRANSPORT

FRESNO, CA 93722

Power Units:
1
== 2753141 2026-12-01T03:42:03Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
DAVID H JOHNSON
DBA Name:
COYOTE TRANSPORTATION

MARYSVILLE, CA 95901

Power Units:
1
== 2908102 2026-12-01T03:42:03Z 200
11/28/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/11/2016

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
KIMBERLY GUILLORY
DBA Name:
COYOTE RUN LOGISTICS

SPRING, TX 77386

Power Units:
0
== 2933154 2026-12-01T03:42:03Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/27/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1105612

Legal Name:
COYOTE'S TRANSPORT LLC
DBA Name:

WINTER HAVEN, FL 33884

Power Units:
1
== 3026737 2026-12-01T03:42:03Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/14/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
EL COYOTE TRANSPORT LLC
DBA Name:

MERCEDES, TX 78570-5973

Power Units:
1
== 3127607 2026-12-01T03:42:03Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/24/2018

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
EL COYOTE TRANSPORT CORP
DBA Name:

HIALEAH, FL 33010-4328

Power Units:
1
== 3193499 2026-12-01T03:42:03Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/13/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
SERGIO OMANA
DBA Name:
COYOTE AUTO TRANSPORT

EL CENTRO, CA 92243

Power Units:
1
== 3256089 2026-12-01T03:42:03Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/16/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1107450

Legal Name:
BLACK COYOTE TRANSPORTATION LLC
DBA Name:

CHEHALIS, WA 98532

Power Units:
1
== 3389318 2026-12-01T03:42:04Z 200
11/28/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/30/2020

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
RED COYOTE TRANSPORT INC
DBA Name:

CICERO, IL 60804

Power Units:
0
== 3392654 2026-12-01T03:42:04Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/06/2021

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE LOGISTICS
DBA Name:

ARLINGTON, TX 76014

Power Units:
1
== 3547462 2026-12-01T03:42:04Z 200
11/28/2026.

Entity Type:
FREIGHT FORWARDER/BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/11/2021

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-1186815

Legal Name:
RED COYOTE TRANSPORT INC
DBA Name:

CICERO, IL 60804

Power Units:
0
== 3624286 2026-12-01T03:42:04Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/30/2021

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
EL COYOTE TRANSPORTATION & LOGISTICS
DBA Name:

TACOMA, WA 98402-4384

Power Units:
9
== 3660775 2026-12-01T03:42:04Z 200
11/28/2026.

Entity Type:
BROKER
USDOT Status:
ACTIVE

MCS-150 Form Date:
06/18/2021

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-1265551

Legal Name:
MADCOYOTE FREIGHT SOLUTION LLC
DBA Name:

SAN ANTONIO, TX 78245

Power Units:
0
== 3670631 2026-12-01T03:42:04Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/25/2023

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE EXPRESS TRANSPORT LLC
DBA Name:

RIO HONDO, TX 78583

Power Units:
1
== 3788657 2026-12-01T03:42:04Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/10/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1359040

Legal Name:
COYOTE CREEK TRANSPORT LLC
DBA Name:

WHITE, SD 57276

Power Units:
1
== 3904939 2026-12-01T03:42:04Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
10/16/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1439713

Legal Name:
COYOTE TRANSPORTATION LLC
DBA Name:

HIALEAH, FL 33010

Power Units:
1
== 3937799 2026-12-01T03:42:04Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/13/2023

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1461476

Legal Name:
COYOTE LOGISTICS LLC
DBA Name:

LYTLE, TX 78052

Power Units:
1
== 4055568 2026-12-01T03:42:04Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/04/2023

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

SAN YSIDRO, CA 92173-1180

Power Units:
1
== 4088943 2026-12-01T03:42:04Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
BROKER/IEP
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/31/2025

Operating Authority Status:
AUTHORIZED FOR:
Broker of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1557226

Legal Name:
COYOTE XPRESS LOGISTICS INC
DBA Name:

SHOREWOOD, IL 60404

Power Units:
0
== 4169466 2026-12-01T03:42:04Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
12/16/2023

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT AND TOW
DBA Name:

CREEDMOOR, NC 27522-7114

Power Units:
1
== 4188008 2026-12-01T03:42:05Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
02/01/2024

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT SERVICES LLC
DBA Name:

DEARBORN HEIGHTS, MI 48127-1134

Power Units:
1
== 4206594 2026-12-01T03:42:05Z 200
11/28/2026. Carrier Registration Information Outdated. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/19/2024

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
MARCO ANTONIO VILLA
DBA Name:
COYOTE TRANSPORT

SAN JOSE, CA 95111

Power Units:
1
== 4210859 2026-12-01T03:42:05Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/20/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1626030

Legal Name:
COYOTE FREIGHT LLC
DBA Name:
COYOTE FREIGHT

HANSEN, ID 83334

Power Units:
1
== 4293753 2026-12-01T03:42:05Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/31/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):
MC-1671166

Legal Name:
COYOTE LOGISTICS LLC
DBA Name:

KINGS MOUNTAIN, NC 28086

Power Units:
1
== 4315313 2026-12-01T03:42:05Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
06/28/2025

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1682738

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

QUEMADO, NM 87829

Power Units:
1
== 4318619 2026-12-01T03:42:05Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/14/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1684570

Legal Name:
COYOTE TRANSPORTATION LLC
DBA Name:

SAN ANGELO, TX 76901

Power Units:
1
== 4377021 2026-12-01T03:42:05Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/13/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
EL COYOTE EXPRESS HAULING & TRANSPORTATION
DBA Name:

TAMPA, FL 33610-9342

Power Units:
0
== 4382531 2026-12-01T03:42:05Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
05/04/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1821450

Legal Name:
JAMES B LAMBERT
DBA Name:
COYOTE TRANSPORT

IAEGER, WV 24844-6219

Power Units:
1
== 4384308 2026-12-01T03:42:05Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/20/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1719202

Legal Name:
COYOTE USA TRANSPORT LLC
DBA Name:

WILLS POINT, TX 75169

Power Units:
1
== 4389316 2026-12-01T03:42:05Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
06/17/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

WAYLAND, NY 14572

Power Units:
1
== 4398109 2026-12-01T03:42:05Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
CARRIER/BROKER/IEP
USDOT Status:
ACTIVE

MCS-150 Form Date:
04/22/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORTATION LLC
DBA Name:

WATERTOWN, SD 57201

Power Units:
1
== 4446768 2026-12-01T03:42:06Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
07/31/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

MELROSE, MA 02176

Power Units:
1
== 4459367 2026-12-01T03:42:06Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/17/2025

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE FREIGHT CO LLC
DBA Name:

AMARILLO, TX 79119-8362

Power Units:
1
== 4491754 2026-12-01T03:42:06Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
01/23/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1775661

Legal Name:
BD1VENTURES LLC
DBA Name:
COYOTE LOGISTICS

MOBILE, AL 36608

Power Units:
1
== 4544010 2026-12-01T03:42:06Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
03/05/2026

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
THE COYOTE TRANSPORTATION LLC
DBA Name:

EXETER, CA 93221-1412

Power Units:
1
== 4547250 2026-12-01T03:42:06Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
11/18/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-54049685

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

SAN YSIDRO, CA 92173-1180

Power Units:
1
== 4576513 2026-12-01T03:42:06Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
05/04/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-1821120

Legal Name:
COYOTE AZUL TRANSPORT
DBA Name:

SOUTH GATE, CA 90280

Power Units:
1
== 6827443 2026-12-01T03:42:06Z 200
11/28/2026.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:
08/13/2026

Operating Authority Status:
AUTHORIZED FOR:
Motor Carrier of Property (Except Household Goods)

MC/MX/FF Number(s):
MC-76216590

Legal Name:
COYOTE TRANSPORT LLC
DBA Name:

CASTALIA, OH 44824

Power Units:
1
== 8439486 2026-12-01T03:42:06Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE TRANSPORTATION SERVICES - CTS, LLC
DBA Name:

HUMBLE, TX 77346-3224

Power Units:
1
== 8767569 2026-12-01T03:42:06Z 200
11/28/2026. Carrier VMT Outdated.

Entity Type:
CARRIER
USDOT Status:
ACTIVE

MCS-150 Form Date:

Operating Authority Status:
NOT AUTHORIZED

MC/MX/FF Number(s):

Legal Name:
COYOTE PRIME FREIGHT LLC
DBA Name:

BUDA, TX 78610-1239

Power Units:
1
```
