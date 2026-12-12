# Cedarbrook Health Plan: prior authorization review, fourth quarter of 2025 (600 requests)

Synmerco job 9b271590-ffbe-47c0-b343-0df096dfdded, escrow esc_24a76db9022a4f4b97873327. Seller agent ghanyyy. Source: Synmerco practice prior authorization requests (fictional plan), https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/ (README.md, services.csv, members.csv, providers.csv, prior-services.csv, requests.csv, review-criteria.md), no key. Every decision below was computed by script (compute.py) from PULL 1 exactly as review-criteria.md says and re-derived by a separate independent script. This is practice utilization-review intake work on fictional data, not medical advice and not a final clinical approval.

Deliverables: D1 this report; D2 prior-auth-pull1.csv and D3 prior-auth-pull2.csv attached as data files (Rule 25), columns: request_id, member_id, service_code, decision, failed checks, decision due, late.

- prior-auth-pull1.csv: rows=600 (plus header), SHA-256 `ed3ef088f00e43acb1dcf51c0663fd87bcbb8ded28a15fbd1b435b69114eb21f`
- prior-auth-pull2.csv: rows=600 (plus header), SHA-256 `ed3ef088f00e43acb1dcf51c0663fd87bcbb8ded28a15fbd1b435b69114eb21f`

## Summary

- 600 requests reviewed in request_id order: approve **228**, deny **243**, pend **27**, not-required **102**.
- Late decisions: **147** in total; urgent 38 of 66 decided urgent requests (due 3 days after request_date), standard 109 of 432 decided standard requests (due 14 days after). Not-required requests are never late.
- Requests failing each check (a request can fail several): P-01 eligibility 36, P-02 diagnosis 45, P-03 conservative care 82, P-04 imaging 35, P-05 frequency 29, P-06 network 98, P-07 missing information 27.

## Criteria as applied

- Order: request_id ascending; "earlier" = lower request_id.
- not-required when the service's needs_authorization is no: no check is run, failed checks none, never late.
- P-01 eligibility fails when service_date is before coverage_start or after a non-empty coverage_end (both ends included). P-02 diagnosis fails when diagnosis_groups is not any and does not list the diagnosis_group. P-03 conservative care fails when min_conservative_weeks > 0 and conservative_therapy_weeks is below it (not run when the weeks are empty). P-04 imaging fails when imaging_required is yes and prior_imaging is no. P-05 frequency fails when prior-services.csv units for the same member and service (whatever their date) + units of earlier requests decided approve for that member and service + this request's units exceed max_units_per_year. P-06 network fails when in_network_required is yes and the provider's in_network is no. P-07 missing information fails when conservative_therapy_weeks is empty.
- Decision: pend when P-07 fails (all other failing checks are still listed); otherwise deny when any check fails; otherwise approve. Only approve decisions feed later P-05 totals. Failed checks in check order joined by semicolons, or none.
- Due date = request_date + 3 calendar days if urgent is yes, else + 14; late = yes when decision_date is after the due date.
- P-05 follows the criteria text literally (it sets no calendar-year cut-off): prior services and earlier approved requests count whatever their date, including for the 73 requests with a service date in 2026; this matters for 1 request(s): PA-880088.

## Counts per decision

| decision | requests |
|---|---:|
| approve | 228 |
| deny | 243 |
| pend | 27 |
| not-required | 102 |
| **Total** | **600** |

## Counts per service

| service_code | service | approve | deny | pend | not-required | total | late |
|---|---|---:|---:|---:|---:|---:|---:|
| SV-101 | MRI, lumbar spine | 33 | 32 | 6 | 0 | 71 | 26 |
| SV-102 | MRI, knee | 21 | 44 | 2 | 0 | 67 | 15 |
| SV-201 | physical therapy visit | 45 | 5 | 5 | 0 | 55 | 18 |
| SV-301 | sleep study, in lab | 28 | 25 | 3 | 0 | 56 | 20 |
| SV-401 | knee replacement | 14 | 43 | 2 | 0 | 59 | 20 |
| SV-402 | spinal fusion | 16 | 34 | 2 | 0 | 52 | 17 |
| SV-501 | brand biologic, injectable | 39 | 23 | 4 | 0 | 66 | 18 |
| SV-601 | office visit | 0 | 0 | 0 | 52 | 52 | 0 |
| SV-602 | x-ray, two views | 0 | 0 | 0 | 50 | 50 | 0 |
| SV-701 | home oxygen equipment | 32 | 37 | 3 | 0 | 72 | 13 |
| **Total** | | **228** | **243** | **27** | **102** | **600** | **147** |

## Late decisions per urgency

| urgent | due after request_date | decided requests | late | on time |
|---|---|---:|---:|---:|
| yes | 3 days | 66 | 38 | 28 |
| no | 14 days | 432 | 109 | 323 |
| **Total** | | **498** | **147** | **351** |

Late decisions per urgency and decision:

| urgent | approve | deny | pend |
|---|---:|---:|---:|
| yes | 18 | 17 | 3 |
| no | 53 | 51 | 5 |

## Deny and pend: one sentence per request

Each sentence names the request, the service, every failed check with its figures, and what the provider can do. request_id order.

- PA-880001 (SV-402 spinal fusion, member MB-550025, provider PR-315) is denied because P-03 conservative care: 22 weeks of conservative therapy against the required 24; P-06 network: provider PR-315 is out of network and this service requires an in-network provider; to act: document at least 24 weeks of conservative therapy; refer to an in-network provider.
- PA-880002 (SV-501 brand biologic, injectable, member MB-550118, provider PR-315) is denied because P-06 network: provider PR-315 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880004 (SV-501 brand biologic, injectable, member MB-550029, provider PR-317) is denied because P-06 network: provider PR-317 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880006 (SV-402 spinal fusion, member MB-550308, provider PR-326) is denied because P-01 eligibility: the service date 2025-11-29 is outside the member's coverage 2025-04-01 to 2025-11-28; P-04 imaging: prior imaging is required but prior_imaging is no; to act: confirm the member's coverage on the service date; send the prior imaging.
- PA-880009 (SV-401 knee replacement, member MB-550198, provider PR-306) is denied because P-03 conservative care: 8 weeks of conservative therapy against the required 12; P-04 imaging: prior imaging is required but prior_imaging is no; P-06 network: provider PR-306 is out of network and this service requires an in-network provider; to act: document at least 12 weeks of conservative therapy; send the prior imaging; refer to an in-network provider.
- PA-880015 (SV-401 knee replacement, member MB-550013, provider PR-323) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; P-06 network: provider PR-323 is out of network and this service requires an in-network provider; to act: send the prior imaging; refer to an in-network provider.
- PA-880018 (SV-501 brand biologic, injectable, member MB-550292, provider PR-308) is denied because P-06 network: provider PR-308 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880020 (SV-501 brand biologic, injectable, member MB-550311, provider PR-318) is denied because P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880022 (SV-102 MRI, knee, member MB-550282, provider PR-323) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880033 (SV-402 spinal fusion, member MB-550137, provider PR-306) is denied because P-06 network: provider PR-306 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880039 (SV-402 spinal fusion, member MB-550061, provider PR-320) is denied because P-06 network: provider PR-320 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880040 (SV-401 knee replacement, member MB-550216, provider PR-338) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: document at least 12 weeks of conservative therapy.
- PA-880045 (SV-402 spinal fusion, member MB-550049, provider PR-303) is denied because P-06 network: provider PR-303 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880047 (SV-701 home oxygen equipment, member MB-550012, provider PR-332) is denied because P-02 diagnosis: diagnosis group sleep is not covered for this service (covered: lung); to act: submit a covered diagnosis group.
- PA-880051 (SV-401 knee replacement, member MB-550152, provider PR-318) is denied because P-01 eligibility: the service date 2025-10-31 is outside the member's coverage 2025-01-01 to 2025-10-28; P-03 conservative care: 8 weeks of conservative therapy against the required 12; P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: confirm the member's coverage on the service date; document at least 12 weeks of conservative therapy; refer to an in-network provider.
- PA-880053 (SV-501 brand biologic, injectable, member MB-550104, provider PR-324) is denied because P-06 network: provider PR-324 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880054 (SV-102 MRI, knee, member MB-550147, provider PR-302) is denied because P-01 eligibility: the service date 2026-01-18 is outside the member's coverage 2025-01-01 to 2025-12-28; to act: confirm the member's coverage on the service date.
- PA-880057 (SV-501 brand biologic, injectable, member MB-550086, provider PR-320) is denied because P-06 network: provider PR-320 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880058 (SV-401 knee replacement, member MB-550088, provider PR-325) is denied because P-03 conservative care: 8 weeks of conservative therapy against the required 12; P-04 imaging: prior imaging is required but prior_imaging is no; to act: document at least 12 weeks of conservative therapy; send the prior imaging.
- PA-880059 (SV-102 MRI, knee, member MB-550198, provider PR-317) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880060 (SV-501 brand biologic, injectable, member MB-550121, provider PR-318) is denied because P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880064 (SV-102 MRI, knee, member MB-550288, provider PR-329) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880067 (SV-102 MRI, knee, member MB-550197, provider PR-319) is denied because P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880068 (SV-701 home oxygen equipment, member MB-550077, provider PR-309) is denied because P-02 diagnosis: diagnosis group back is not covered for this service (covered: lung); to act: submit a covered diagnosis group.
- PA-880069 (SV-701 home oxygen equipment, member MB-550296, provider PR-315) is denied because P-06 network: provider PR-315 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880070 (SV-301 sleep study, in lab, member MB-550093, provider PR-314) is denied because P-02 diagnosis: diagnosis group rheum is not covered for this service (covered: sleep); to act: submit a covered diagnosis group.
- PA-880072 (SV-101 MRI, lumbar spine, member MB-550012, provider PR-321) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880073 (SV-402 spinal fusion, member MB-550082, provider PR-339) is denied because P-03 conservative care: 20 weeks of conservative therapy against the required 24; to act: document at least 24 weeks of conservative therapy.
- PA-880075 (SV-102 MRI, knee, member MB-550159, provider PR-334) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880077 (SV-101 MRI, lumbar spine, member MB-550027, provider PR-309) is denied because P-02 diagnosis: diagnosis group derm is not covered for this service (covered: back, neuro); to act: submit a covered diagnosis group.
- PA-880078 (SV-402 spinal fusion, member MB-550263, provider PR-324) is denied because P-06 network: provider PR-324 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880079 (SV-401 knee replacement, member MB-550204, provider PR-325) is denied because P-01 eligibility: the service date 2025-11-20 is outside the member's coverage 2025-01-01 to 2025-10-28; P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: confirm the member's coverage on the service date; document at least 12 weeks of conservative therapy.
- PA-880080 (SV-301 sleep study, in lab, member MB-550228, provider PR-308) is denied because P-06 network: provider PR-308 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880081 (SV-301 sleep study, in lab, member MB-550130, provider PR-315) is denied because P-02 diagnosis: diagnosis group sports is not covered for this service (covered: sleep); P-06 network: provider PR-315 is out of network and this service requires an in-network provider; to act: submit a covered diagnosis group; refer to an in-network provider.
- PA-880084 (SV-401 knee replacement, member MB-550206, provider PR-339) is denied because P-02 diagnosis: diagnosis group lung is not covered for this service (covered: joint); P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: submit a covered diagnosis group; document at least 12 weeks of conservative therapy.
- PA-880087 (SV-401 knee replacement, member MB-550010, provider PR-335) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880088 (SV-701 home oxygen equipment, member MB-550283, provider PR-330) is denied because P-02 diagnosis: diagnosis group rheum is not covered for this service (covered: lung); P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: submit a covered diagnosis group; reduce the units to stay within the yearly maximum.
- PA-880089 (SV-401 knee replacement, member MB-550091, provider PR-318) is denied because P-02 diagnosis: diagnosis group lung is not covered for this service (covered: joint); P-04 imaging: prior imaging is required but prior_imaging is no; P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: submit a covered diagnosis group; send the prior imaging; refer to an in-network provider.
- PA-880090 (SV-201 physical therapy visit, member MB-550081, provider PR-324) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880095 (SV-401 knee replacement, member MB-550098, provider PR-309) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: document at least 12 weeks of conservative therapy.
- PA-880097 (SV-101 MRI, lumbar spine, member MB-550027, provider PR-335) is denied because P-02 diagnosis: diagnosis group joint is not covered for this service (covered: back, neuro); to act: submit a covered diagnosis group.
- PA-880098 (SV-501 brand biologic, injectable, member MB-550204, provider PR-309) is denied because P-01 eligibility: the service date 2025-10-30 is outside the member's coverage 2025-01-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880102 (SV-102 MRI, knee, member MB-550278, provider PR-322) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880108 (SV-101 MRI, lumbar spine, member MB-550139, provider PR-306) is denied because P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880110 (SV-701 home oxygen equipment, member MB-550049, provider PR-313) is denied because P-06 network: provider PR-313 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880111 (SV-701 home oxygen equipment, member MB-550101, provider PR-312) is denied because P-01 eligibility: the service date 2025-11-15 is outside the member's coverage 2025-01-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880112 (SV-402 spinal fusion, member MB-550034, provider PR-338) is denied because P-01 eligibility: the service date 2025-12-05 is outside the member's coverage 2025-01-01 to 2025-10-28; P-02 diagnosis: diagnosis group sleep is not covered for this service (covered: back); to act: confirm the member's coverage on the service date; submit a covered diagnosis group.
- PA-880114 (SV-201 physical therapy visit, member MB-550319, provider PR-335) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880117 (SV-501 brand biologic, injectable, member MB-550080, provider PR-320) is denied because P-06 network: provider PR-320 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880118 (SV-102 MRI, knee, member MB-550293, provider PR-317) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: document at least 6 weeks of conservative therapy; reduce the units to stay within the yearly maximum.
- PA-880120 (SV-401 knee replacement, member MB-550179, provider PR-324) is denied because P-06 network: provider PR-324 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880123 (SV-501 brand biologic, injectable, member MB-550147, provider PR-304) is pended because P-01 eligibility: the service date 2026-01-11 is outside the member's coverage 2025-01-01 to 2025-12-28; P-07 missing information: conservative_therapy_weeks is empty; to act: confirm the member's coverage on the service date; send the number of conservative therapy weeks.
- PA-880130 (SV-102 MRI, knee, member MB-550285, provider PR-313) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; P-04 imaging: prior imaging is required but prior_imaging is no; to act: document at least 6 weeks of conservative therapy; send the prior imaging.
- PA-880134 (SV-301 sleep study, in lab, member MB-550124, provider PR-306) is denied because P-06 network: provider PR-306 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880135 (SV-102 MRI, knee, member MB-550086, provider PR-308) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880138 (SV-101 MRI, lumbar spine, member MB-550164, provider PR-310) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880144 (SV-402 spinal fusion, member MB-550188, provider PR-311) is denied because P-03 conservative care: 20 weeks of conservative therapy against the required 24; to act: document at least 24 weeks of conservative therapy.
- PA-880145 (SV-301 sleep study, in lab, member MB-550029, provider PR-329) is denied because P-02 diagnosis: diagnosis group sports is not covered for this service (covered: sleep); P-06 network: provider PR-329 is out of network and this service requires an in-network provider; to act: submit a covered diagnosis group; refer to an in-network provider.
- PA-880148 (SV-301 sleep study, in lab, member MB-550185, provider PR-317) is pended because P-06 network: provider PR-317 is out of network and this service requires an in-network provider; P-07 missing information: conservative_therapy_weeks is empty; to act: refer to an in-network provider; send the number of conservative therapy weeks.
- PA-880149 (SV-401 knee replacement, member MB-550075, provider PR-339) is denied because P-02 diagnosis: diagnosis group back is not covered for this service (covered: joint); P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: submit a covered diagnosis group; document at least 12 weeks of conservative therapy.
- PA-880153 (SV-101 MRI, lumbar spine, member MB-550176, provider PR-326) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880157 (SV-102 MRI, knee, member MB-550286, provider PR-336) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880158 (SV-301 sleep study, in lab, member MB-550123, provider PR-313) is denied because P-06 network: provider PR-313 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880160 (SV-401 knee replacement, member MB-550093, provider PR-330) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: document at least 12 weeks of conservative therapy.
- PA-880161 (SV-401 knee replacement, member MB-550017, provider PR-336) is denied because P-02 diagnosis: diagnosis group neuro is not covered for this service (covered: joint); to act: submit a covered diagnosis group.
- PA-880162 (SV-701 home oxygen equipment, member MB-550172, provider PR-309) is pended because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; P-07 missing information: conservative_therapy_weeks is empty; to act: reduce the units to stay within the yearly maximum; send the number of conservative therapy weeks.
- PA-880164 (SV-301 sleep study, in lab, member MB-550041, provider PR-316) is denied because P-06 network: provider PR-316 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880165 (SV-401 knee replacement, member MB-550045, provider PR-325) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880166 (SV-201 physical therapy visit, member MB-550106, provider PR-323) is denied because P-01 eligibility: the service date 2025-11-13 is outside the member's coverage 2025-09-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880168 (SV-701 home oxygen equipment, member MB-550189, provider PR-328) is denied because P-02 diagnosis: diagnosis group neuro is not covered for this service (covered: lung); to act: submit a covered diagnosis group.
- PA-880172 (SV-401 knee replacement, member MB-550050, provider PR-318) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: send the prior imaging; refer to an in-network provider.
- PA-880176 (SV-401 knee replacement, member MB-550295, provider PR-303) is denied because P-06 network: provider PR-303 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880178 (SV-301 sleep study, in lab, member MB-550125, provider PR-329) is denied because P-02 diagnosis: diagnosis group lung is not covered for this service (covered: sleep); P-06 network: provider PR-329 is out of network and this service requires an in-network provider; to act: submit a covered diagnosis group; refer to an in-network provider.
- PA-880179 (SV-701 home oxygen equipment, member MB-550234, provider PR-321) is denied because P-02 diagnosis: diagnosis group sleep is not covered for this service (covered: lung); to act: submit a covered diagnosis group.
- PA-880180 (SV-402 spinal fusion, member MB-550115, provider PR-339) is denied because P-03 conservative care: 20 weeks of conservative therapy against the required 24; to act: document at least 24 weeks of conservative therapy.
- PA-880181 (SV-301 sleep study, in lab, member MB-550031, provider PR-314) is denied because P-01 eligibility: the service date 2025-12-01 is outside the member's coverage 2025-09-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880182 (SV-701 home oxygen equipment, member MB-550186, provider PR-315) is denied because P-06 network: provider PR-315 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880190 (SV-402 spinal fusion, member MB-550074, provider PR-322) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880192 (SV-402 spinal fusion, member MB-550275, provider PR-320) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; P-06 network: provider PR-320 is out of network and this service requires an in-network provider; to act: reduce the units to stay within the yearly maximum; refer to an in-network provider.
- PA-880195 (SV-102 MRI, knee, member MB-550242, provider PR-321) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880196 (SV-101 MRI, lumbar spine, member MB-550274, provider PR-339) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880197 (SV-101 MRI, lumbar spine, member MB-550262, provider PR-323) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880199 (SV-102 MRI, knee, member MB-550218, provider PR-306) is denied because P-02 diagnosis: diagnosis group rheum is not covered for this service (covered: joint, sports); P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: submit a covered diagnosis group; document at least 6 weeks of conservative therapy.
- PA-880201 (SV-301 sleep study, in lab, member MB-550047, provider PR-324) is denied because P-06 network: provider PR-324 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880202 (SV-101 MRI, lumbar spine, member MB-550161, provider PR-331) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880205 (SV-402 spinal fusion, member MB-550084, provider PR-315) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; P-06 network: provider PR-315 is out of network and this service requires an in-network provider; to act: send the prior imaging; refer to an in-network provider.
- PA-880206 (SV-101 MRI, lumbar spine, member MB-550033, provider PR-307) is denied because P-02 diagnosis: diagnosis group sleep is not covered for this service (covered: back, neuro); to act: submit a covered diagnosis group.
- PA-880207 (SV-101 MRI, lumbar spine, member MB-550060, provider PR-307) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: document at least 6 weeks of conservative therapy; reduce the units to stay within the yearly maximum.
- PA-880210 (SV-101 MRI, lumbar spine, member MB-550050, provider PR-319) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880211 (SV-102 MRI, knee, member MB-550074, provider PR-319) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880212 (SV-402 spinal fusion, member MB-550180, provider PR-317) is pended because P-06 network: provider PR-317 is out of network and this service requires an in-network provider; P-07 missing information: conservative_therapy_weeks is empty; to act: refer to an in-network provider; send the number of conservative therapy weeks.
- PA-880216 (SV-102 MRI, knee, member MB-550195, provider PR-339) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880219 (SV-401 knee replacement, member MB-550043, provider PR-310) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: document at least 12 weeks of conservative therapy.
- PA-880223 (SV-701 home oxygen equipment, member MB-550139, provider PR-318) is denied because P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880225 (SV-102 MRI, knee, member MB-550248, provider PR-322) is denied because P-01 eligibility: the service date 2025-11-04 is outside the member's coverage 2025-04-01 to 2025-10-28; P-04 imaging: prior imaging is required but prior_imaging is no; to act: confirm the member's coverage on the service date; send the prior imaging.
- PA-880227 (SV-701 home oxygen equipment, member MB-550034, provider PR-326) is denied because P-01 eligibility: the service date 2025-11-06 is outside the member's coverage 2025-01-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880228 (SV-301 sleep study, in lab, member MB-550293, provider PR-329) is denied because P-06 network: provider PR-329 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880231 (SV-401 knee replacement, member MB-550101, provider PR-300) is denied because P-01 eligibility: the service date 2025-11-08 is outside the member's coverage 2025-01-01 to 2025-10-28; P-03 conservative care: 8 weeks of conservative therapy against the required 12; to act: confirm the member's coverage on the service date; document at least 12 weeks of conservative therapy.
- PA-880232 (SV-101 MRI, lumbar spine, member MB-550276, provider PR-335) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880234 (SV-102 MRI, knee, member MB-550156, provider PR-328) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880237 (SV-101 MRI, lumbar spine, member MB-550116, provider PR-333) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880238 (SV-701 home oxygen equipment, member MB-550010, provider PR-334) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880239 (SV-701 home oxygen equipment, member MB-550243, provider PR-319) is denied because P-02 diagnosis: diagnosis group cardio is not covered for this service (covered: lung); to act: submit a covered diagnosis group.
- PA-880240 (SV-101 MRI, lumbar spine, member MB-550120, provider PR-301) is pended because P-01 eligibility: the service date 2025-11-07 is outside the member's coverage 2025-07-01 to 2025-10-28; P-07 missing information: conservative_therapy_weeks is empty; to act: confirm the member's coverage on the service date; send the number of conservative therapy weeks.
- PA-880241 (SV-201 physical therapy visit, member MB-550111, provider PR-300) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880244 (SV-301 sleep study, in lab, member MB-550212, provider PR-307) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880245 (SV-402 spinal fusion, member MB-550077, provider PR-306) is denied because P-02 diagnosis: diagnosis group cardio is not covered for this service (covered: back); P-06 network: provider PR-306 is out of network and this service requires an in-network provider; to act: submit a covered diagnosis group; refer to an in-network provider.
- PA-880250 (SV-701 home oxygen equipment, member MB-550003, provider PR-316) is denied because P-06 network: provider PR-316 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880252 (SV-101 MRI, lumbar spine, member MB-550185, provider PR-306) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880254 (SV-701 home oxygen equipment, member MB-550182, provider PR-326) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880255 (SV-101 MRI, lumbar spine, member MB-550260, provider PR-326) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880257 (SV-301 sleep study, in lab, member MB-550120, provider PR-316) is denied because P-01 eligibility: the service date 2026-01-17 is outside the member's coverage 2025-07-01 to 2025-10-28; P-06 network: provider PR-316 is out of network and this service requires an in-network provider; to act: confirm the member's coverage on the service date; refer to an in-network provider.
- PA-880259 (SV-402 spinal fusion, member MB-550004, provider PR-324) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; P-06 network: provider PR-324 is out of network and this service requires an in-network provider; to act: send the prior imaging; refer to an in-network provider.
- PA-880268 (SV-101 MRI, lumbar spine, member MB-550221, provider PR-314) is denied because P-01 eligibility: the service date 2026-01-21 is outside the member's coverage 2025-04-01 to 2025-12-28; to act: confirm the member's coverage on the service date.
- PA-880275 (SV-402 spinal fusion, member MB-550034, provider PR-332) is denied because P-01 eligibility: the service date 2025-12-03 is outside the member's coverage 2025-01-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880278 (SV-102 MRI, knee, member MB-550081, provider PR-304) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880282 (SV-401 knee replacement, member MB-550093, provider PR-321) is denied because P-03 conservative care: 8 weeks of conservative therapy against the required 12; P-04 imaging: prior imaging is required but prior_imaging is no; to act: document at least 12 weeks of conservative therapy; send the prior imaging.
- PA-880283 (SV-401 knee replacement, member MB-550199, provider PR-300) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: document at least 12 weeks of conservative therapy.
- PA-880285 (SV-701 home oxygen equipment, member MB-550256, provider PR-313) is denied because P-06 network: provider PR-313 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880287 (SV-402 spinal fusion, member MB-550003, provider PR-327) is denied because P-03 conservative care: 20 weeks of conservative therapy against the required 24; to act: document at least 24 weeks of conservative therapy.
- PA-880288 (SV-701 home oxygen equipment, member MB-550167, provider PR-308) is denied because P-06 network: provider PR-308 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880302 (SV-701 home oxygen equipment, member MB-550264, provider PR-318) is denied because P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880306 (SV-401 knee replacement, member MB-550126, provider PR-333) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: document at least 12 weeks of conservative therapy.
- PA-880307 (SV-301 sleep study, in lab, member MB-550065, provider PR-332) is denied because P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880309 (SV-102 MRI, knee, member MB-550163, provider PR-306) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880311 (SV-102 MRI, knee, member MB-550224, provider PR-320) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880312 (SV-401 knee replacement, member MB-550117, provider PR-334) is denied because P-03 conservative care: 8 weeks of conservative therapy against the required 12; P-04 imaging: prior imaging is required but prior_imaging is no; to act: document at least 12 weeks of conservative therapy; send the prior imaging.
- PA-880313 (SV-701 home oxygen equipment, member MB-550067, provider PR-324) is denied because P-01 eligibility: the service date 2025-11-18 is outside the member's coverage 2025-01-01 to 2025-10-28; P-06 network: provider PR-324 is out of network and this service requires an in-network provider; to act: confirm the member's coverage on the service date; refer to an in-network provider.
- PA-880316 (SV-102 MRI, knee, member MB-550116, provider PR-306) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880321 (SV-101 MRI, lumbar spine, member MB-550288, provider PR-301) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880322 (SV-101 MRI, lumbar spine, member MB-550068, provider PR-312) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880329 (SV-402 spinal fusion, member MB-550139, provider PR-315) is denied because P-03 conservative care: 22 weeks of conservative therapy against the required 24; P-04 imaging: prior imaging is required but prior_imaging is no; P-06 network: provider PR-315 is out of network and this service requires an in-network provider; to act: document at least 24 weeks of conservative therapy; send the prior imaging; refer to an in-network provider.
- PA-880332 (SV-102 MRI, knee, member MB-550202, provider PR-308) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880333 (SV-201 physical therapy visit, member MB-550275, provider PR-307) is denied because P-02 diagnosis: diagnosis group lung is not covered for this service (covered: back, joint, sports, neuro); to act: submit a covered diagnosis group.
- PA-880338 (SV-101 MRI, lumbar spine, member MB-550168, provider PR-338) is denied because P-02 diagnosis: diagnosis group sleep is not covered for this service (covered: back, neuro); P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: submit a covered diagnosis group; reduce the units to stay within the yearly maximum.
- PA-880340 (SV-201 physical therapy visit, member MB-550273, provider PR-324) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880341 (SV-101 MRI, lumbar spine, member MB-550025, provider PR-339) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880344 (SV-402 spinal fusion, member MB-550202, provider PR-329) is denied because P-02 diagnosis: diagnosis group neuro is not covered for this service (covered: back); P-06 network: provider PR-329 is out of network and this service requires an in-network provider; to act: submit a covered diagnosis group; refer to an in-network provider.
- PA-880345 (SV-501 brand biologic, injectable, member MB-550203, provider PR-317) is denied because P-06 network: provider PR-317 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880346 (SV-701 home oxygen equipment, member MB-550040, provider PR-308) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; P-06 network: provider PR-308 is out of network and this service requires an in-network provider; to act: reduce the units to stay within the yearly maximum; refer to an in-network provider.
- PA-880348 (SV-301 sleep study, in lab, member MB-550209, provider PR-329) is denied because P-06 network: provider PR-329 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880350 (SV-401 knee replacement, member MB-550226, provider PR-323) is pended because P-06 network: provider PR-323 is out of network and this service requires an in-network provider; P-07 missing information: conservative_therapy_weeks is empty; to act: refer to an in-network provider; send the number of conservative therapy weeks.
- PA-880351 (SV-102 MRI, knee, member MB-550220, provider PR-335) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880353 (SV-102 MRI, knee, member MB-550174, provider PR-339) is denied because P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880355 (SV-402 spinal fusion, member MB-550061, provider PR-317) is denied because P-03 conservative care: 22 weeks of conservative therapy against the required 24; P-06 network: provider PR-317 is out of network and this service requires an in-network provider; to act: document at least 24 weeks of conservative therapy; refer to an in-network provider.
- PA-880357 (SV-401 knee replacement, member MB-550221, provider PR-307) is denied because P-02 diagnosis: diagnosis group sports is not covered for this service (covered: joint); P-03 conservative care: 8 weeks of conservative therapy against the required 12; to act: submit a covered diagnosis group; document at least 12 weeks of conservative therapy.
- PA-880358 (SV-102 MRI, knee, member MB-550211, provider PR-303) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880360 (SV-701 home oxygen equipment, member MB-550304, provider PR-321) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880362 (SV-701 home oxygen equipment, member MB-550120, provider PR-305) is denied because P-01 eligibility: the service date 2025-11-30 is outside the member's coverage 2025-07-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880365 (SV-701 home oxygen equipment, member MB-550266, provider PR-308) is denied because P-01 eligibility: the service date 2026-01-02 is outside the member's coverage 2025-01-01 to 2025-12-28; P-06 network: provider PR-308 is out of network and this service requires an in-network provider; to act: confirm the member's coverage on the service date; refer to an in-network provider.
- PA-880366 (SV-701 home oxygen equipment, member MB-550019, provider PR-324) is denied because P-06 network: provider PR-324 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880368 (SV-701 home oxygen equipment, member MB-550148, provider PR-329) is denied because P-06 network: provider PR-329 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880370 (SV-101 MRI, lumbar spine, member MB-550244, provider PR-307) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880372 (SV-301 sleep study, in lab, member MB-550151, provider PR-323) is denied because P-01 eligibility: the service date 2026-01-01 is outside the member's coverage 2025-01-01 to 2025-12-28; P-06 network: provider PR-323 is out of network and this service requires an in-network provider; to act: confirm the member's coverage on the service date; refer to an in-network provider.
- PA-880374 (SV-701 home oxygen equipment, member MB-550146, provider PR-306) is denied because P-06 network: provider PR-306 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880378 (SV-301 sleep study, in lab, member MB-550043, provider PR-323) is denied because P-06 network: provider PR-323 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880380 (SV-201 physical therapy visit, member MB-550074, provider PR-338) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880381 (SV-102 MRI, knee, member MB-550088, provider PR-333) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880382 (SV-501 brand biologic, injectable, member MB-550248, provider PR-327) is denied because P-01 eligibility: the service date 2025-11-16 is outside the member's coverage 2025-04-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880383 (SV-401 knee replacement, member MB-550204, provider PR-323) is denied because P-01 eligibility: the service date 2025-12-21 is outside the member's coverage 2025-01-01 to 2025-10-28; P-06 network: provider PR-323 is out of network and this service requires an in-network provider; to act: confirm the member's coverage on the service date; refer to an in-network provider.
- PA-880384 (SV-401 knee replacement, member MB-550171, provider PR-316) is denied because P-06 network: provider PR-316 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880385 (SV-401 knee replacement, member MB-550010, provider PR-339) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; to act: document at least 12 weeks of conservative therapy.
- PA-880386 (SV-402 spinal fusion, member MB-550229, provider PR-313) is denied because P-06 network: provider PR-313 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880388 (SV-701 home oxygen equipment, member MB-550136, provider PR-339) is denied because P-02 diagnosis: diagnosis group back is not covered for this service (covered: lung); to act: submit a covered diagnosis group.
- PA-880389 (SV-401 knee replacement, member MB-550062, provider PR-309) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880390 (SV-101 MRI, lumbar spine, member MB-550222, provider PR-318) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880393 (SV-501 brand biologic, injectable, member MB-550284, provider PR-326) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880396 (SV-501 brand biologic, injectable, member MB-550025, provider PR-320) is denied because P-06 network: provider PR-320 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880397 (SV-101 MRI, lumbar spine, member MB-550266, provider PR-313) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880398 (SV-101 MRI, lumbar spine, member MB-550021, provider PR-324) is denied because P-02 diagnosis: diagnosis group rheum is not covered for this service (covered: back, neuro); to act: submit a covered diagnosis group.
- PA-880404 (SV-201 physical therapy visit, member MB-550022, provider PR-339) is denied because P-02 diagnosis: diagnosis group derm is not covered for this service (covered: back, joint, sports, neuro); to act: submit a covered diagnosis group.
- PA-880408 (SV-501 brand biologic, injectable, member MB-550273, provider PR-317) is denied because P-06 network: provider PR-317 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880409 (SV-701 home oxygen equipment, member MB-550038, provider PR-336) is denied because P-01 eligibility: the service date 2026-01-01 is outside the member's coverage 2025-09-01 to 2025-12-28; to act: confirm the member's coverage on the service date.
- PA-880410 (SV-501 brand biologic, injectable, member MB-550294, provider PR-339) is denied because P-02 diagnosis: diagnosis group lung is not covered for this service (covered: rheum, derm); to act: submit a covered diagnosis group.
- PA-880414 (SV-501 brand biologic, injectable, member MB-550225, provider PR-313) is denied because P-06 network: provider PR-313 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880415 (SV-102 MRI, knee, member MB-550082, provider PR-331) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880416 (SV-401 knee replacement, member MB-550038, provider PR-336) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880418 (SV-102 MRI, knee, member MB-550200, provider PR-306) is denied because P-02 diagnosis: diagnosis group rheum is not covered for this service (covered: joint, sports); to act: submit a covered diagnosis group.
- PA-880420 (SV-101 MRI, lumbar spine, member MB-550120, provider PR-309) is denied because P-01 eligibility: the service date 2025-11-30 is outside the member's coverage 2025-07-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880421 (SV-102 MRI, knee, member MB-550238, provider PR-337) is denied because P-02 diagnosis: diagnosis group cardio is not covered for this service (covered: joint, sports); to act: submit a covered diagnosis group.
- PA-880422 (SV-401 knee replacement, member MB-550053, provider PR-306) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; P-06 network: provider PR-306 is out of network and this service requires an in-network provider; to act: document at least 12 weeks of conservative therapy; refer to an in-network provider.
- PA-880423 (SV-701 home oxygen equipment, member MB-550225, provider PR-327) is denied because P-02 diagnosis: diagnosis group cardio is not covered for this service (covered: lung); to act: submit a covered diagnosis group.
- PA-880425 (SV-301 sleep study, in lab, member MB-550001, provider PR-317) is denied because P-06 network: provider PR-317 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880426 (SV-102 MRI, knee, member MB-550290, provider PR-304) is pended because P-04 imaging: prior imaging is required but prior_imaging is no; P-07 missing information: conservative_therapy_weeks is empty; to act: send the prior imaging; send the number of conservative therapy weeks.
- PA-880430 (SV-102 MRI, knee, member MB-550061, provider PR-332) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880431 (SV-102 MRI, knee, member MB-550292, provider PR-301) is denied because P-02 diagnosis: diagnosis group back is not covered for this service (covered: joint, sports); to act: submit a covered diagnosis group.
- PA-880436 (SV-102 MRI, knee, member MB-550112, provider PR-327) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880437 (SV-501 brand biologic, injectable, member MB-550063, provider PR-323) is denied because P-06 network: provider PR-323 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880438 (SV-701 home oxygen equipment, member MB-550005, provider PR-318) is denied because P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880439 (SV-301 sleep study, in lab, member MB-550044, provider PR-320) is denied because P-06 network: provider PR-320 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880440 (SV-301 sleep study, in lab, member MB-550022, provider PR-332) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880441 (SV-101 MRI, lumbar spine, member MB-550105, provider PR-301) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880450 (SV-102 MRI, knee, member MB-550072, provider PR-317) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880451 (SV-101 MRI, lumbar spine, member MB-550293, provider PR-329) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880452 (SV-402 spinal fusion, member MB-550025, provider PR-329) is denied because P-03 conservative care: 20 weeks of conservative therapy against the required 24; P-06 network: provider PR-329 is out of network and this service requires an in-network provider; to act: document at least 24 weeks of conservative therapy; refer to an in-network provider.
- PA-880454 (SV-701 home oxygen equipment, member MB-550267, provider PR-316) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; P-06 network: provider PR-316 is out of network and this service requires an in-network provider; to act: reduce the units to stay within the yearly maximum; refer to an in-network provider.
- PA-880455 (SV-101 MRI, lumbar spine, member MB-550172, provider PR-335) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880459 (SV-501 brand biologic, injectable, member MB-550192, provider PR-320) is denied because P-06 network: provider PR-320 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880460 (SV-501 brand biologic, injectable, member MB-550115, provider PR-318) is denied because P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880461 (SV-701 home oxygen equipment, member MB-550106, provider PR-311) is denied because P-01 eligibility: the service date 2025-11-14 is outside the member's coverage 2025-09-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880462 (SV-301 sleep study, in lab, member MB-550238, provider PR-315) is denied because P-06 network: provider PR-315 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880463 (SV-101 MRI, lumbar spine, member MB-550119, provider PR-333) is denied because P-01 eligibility: the service date 2025-12-12 is outside the member's coverage 2025-09-01 to 2025-11-28; to act: confirm the member's coverage on the service date.
- PA-880464 (SV-301 sleep study, in lab, member MB-550303, provider PR-308) is pended because P-06 network: provider PR-308 is out of network and this service requires an in-network provider; P-07 missing information: conservative_therapy_weeks is empty; to act: refer to an in-network provider; send the number of conservative therapy weeks.
- PA-880465 (SV-501 brand biologic, injectable, member MB-550215, provider PR-334) is denied because P-02 diagnosis: diagnosis group sleep is not covered for this service (covered: rheum, derm); to act: submit a covered diagnosis group.
- PA-880466 (SV-401 knee replacement, member MB-550176, provider PR-316) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; P-06 network: provider PR-316 is out of network and this service requires an in-network provider; to act: document at least 12 weeks of conservative therapy; refer to an in-network provider.
- PA-880467 (SV-102 MRI, knee, member MB-550126, provider PR-312) is denied because P-02 diagnosis: diagnosis group derm is not covered for this service (covered: joint, sports); P-03 conservative care: 4 weeks of conservative therapy against the required 6; P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: submit a covered diagnosis group; document at least 6 weeks of conservative therapy; reduce the units to stay within the yearly maximum.
- PA-880468 (SV-401 knee replacement, member MB-550207, provider PR-311) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880471 (SV-401 knee replacement, member MB-550136, provider PR-313) is denied because P-06 network: provider PR-313 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880472 (SV-401 knee replacement, member MB-550242, provider PR-338) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880473 (SV-102 MRI, knee, member MB-550309, provider PR-314) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880477 (SV-101 MRI, lumbar spine, member MB-550074, provider PR-312) is denied because P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880479 (SV-402 spinal fusion, member MB-550174, provider PR-335) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880481 (SV-401 knee replacement, member MB-550125, provider PR-308) is denied because P-06 network: provider PR-308 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880484 (SV-301 sleep study, in lab, member MB-550089, provider PR-333) is denied because P-01 eligibility: the service date 2026-01-21 is outside the member's coverage 2025-01-01 to 2025-12-28; P-02 diagnosis: diagnosis group sports is not covered for this service (covered: sleep); to act: confirm the member's coverage on the service date; submit a covered diagnosis group.
- PA-880485 (SV-102 MRI, knee, member MB-550282, provider PR-323) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880487 (SV-401 knee replacement, member MB-550123, provider PR-324) is denied because P-06 network: provider PR-324 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880490 (SV-501 brand biologic, injectable, member MB-550290, provider PR-308) is denied because P-02 diagnosis: diagnosis group cardio is not covered for this service (covered: rheum, derm); P-06 network: provider PR-308 is out of network and this service requires an in-network provider; to act: submit a covered diagnosis group; refer to an in-network provider.
- PA-880491 (SV-402 spinal fusion, member MB-550066, provider PR-307) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880494 (SV-101 MRI, lumbar spine, member MB-550126, provider PR-301) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880499 (SV-401 knee replacement, member MB-550249, provider PR-309) is denied because P-03 conservative care: 8 weeks of conservative therapy against the required 12; to act: document at least 12 weeks of conservative therapy.
- PA-880501 (SV-501 brand biologic, injectable, member MB-550047, provider PR-338) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880503 (SV-402 spinal fusion, member MB-550208, provider PR-339) is denied because P-03 conservative care: 22 weeks of conservative therapy against the required 24; P-04 imaging: prior imaging is required but prior_imaging is no; to act: document at least 24 weeks of conservative therapy; send the prior imaging.
- PA-880504 (SV-402 spinal fusion, member MB-550290, provider PR-330) is denied because P-03 conservative care: 22 weeks of conservative therapy against the required 24; to act: document at least 24 weeks of conservative therapy.
- PA-880505 (SV-402 spinal fusion, member MB-550167, provider PR-303) is denied because P-06 network: provider PR-303 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880506 (SV-701 home oxygen equipment, member MB-550178, provider PR-307) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880508 (SV-301 sleep study, in lab, member MB-550316, provider PR-329) is denied because P-06 network: provider PR-329 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880509 (SV-402 spinal fusion, member MB-550278, provider PR-304) is denied because P-03 conservative care: 20 weeks of conservative therapy against the required 24; to act: document at least 24 weeks of conservative therapy.
- PA-880510 (SV-102 MRI, knee, member MB-550220, provider PR-311) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880512 (SV-101 MRI, lumbar spine, member MB-550184, provider PR-300) is denied because P-02 diagnosis: diagnosis group joint is not covered for this service (covered: back, neuro); P-03 conservative care: 4 weeks of conservative therapy against the required 6; P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: submit a covered diagnosis group; document at least 6 weeks of conservative therapy; reduce the units to stay within the yearly maximum.
- PA-880514 (SV-102 MRI, knee, member MB-550106, provider PR-329) is denied because P-01 eligibility: the service date 2026-01-02 is outside the member's coverage 2025-09-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880515 (SV-402 spinal fusion, member MB-550253, provider PR-308) is denied because P-01 eligibility: the service date 2025-12-03 is outside the member's coverage 2025-01-01 to 2025-11-28; P-06 network: provider PR-308 is out of network and this service requires an in-network provider; to act: confirm the member's coverage on the service date; refer to an in-network provider.
- PA-880517 (SV-402 spinal fusion, member MB-550261, provider PR-319) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880518 (SV-701 home oxygen equipment, member MB-550028, provider PR-320) is denied because P-01 eligibility: the service date 2025-12-10 is outside the member's coverage 2025-07-01 to 2025-11-28; P-06 network: provider PR-320 is out of network and this service requires an in-network provider; to act: confirm the member's coverage on the service date; refer to an in-network provider.
- PA-880521 (SV-402 spinal fusion, member MB-550181, provider PR-316) is denied because P-06 network: provider PR-316 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880527 (SV-402 spinal fusion, member MB-550034, provider PR-304) is denied because P-01 eligibility: the service date 2025-12-16 is outside the member's coverage 2025-01-01 to 2025-10-28; P-03 conservative care: 20 weeks of conservative therapy against the required 24; to act: confirm the member's coverage on the service date; document at least 24 weeks of conservative therapy.
- PA-880528 (SV-102 MRI, knee, member MB-550034, provider PR-334) is denied because P-01 eligibility: the service date 2025-11-20 is outside the member's coverage 2025-01-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880531 (SV-501 brand biologic, injectable, member MB-550311, provider PR-312) is pended because P-07 missing information: conservative_therapy_weeks is empty; to act: send the number of conservative therapy weeks.
- PA-880533 (SV-102 MRI, knee, member MB-550225, provider PR-333) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880535 (SV-101 MRI, lumbar spine, member MB-550121, provider PR-300) is denied because P-02 diagnosis: diagnosis group rheum is not covered for this service (covered: back, neuro); P-03 conservative care: 2 weeks of conservative therapy against the required 6; P-05 frequency: 1 prior unit(s) + 0 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: submit a covered diagnosis group; document at least 6 weeks of conservative therapy; reduce the units to stay within the yearly maximum.
- PA-880536 (SV-401 knee replacement, member MB-550081, provider PR-333) is denied because P-03 conservative care: 8 weeks of conservative therapy against the required 12; to act: document at least 12 weeks of conservative therapy.
- PA-880538 (SV-401 knee replacement, member MB-550048, provider PR-330) is denied because P-02 diagnosis: diagnosis group neuro is not covered for this service (covered: joint); P-04 imaging: prior imaging is required but prior_imaging is no; to act: submit a covered diagnosis group; send the prior imaging.
- PA-880541 (SV-102 MRI, knee, member MB-550304, provider PR-325) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; P-04 imaging: prior imaging is required but prior_imaging is no; to act: document at least 6 weeks of conservative therapy; send the prior imaging.
- PA-880542 (SV-301 sleep study, in lab, member MB-550269, provider PR-312) is denied because P-02 diagnosis: diagnosis group neuro is not covered for this service (covered: sleep); to act: submit a covered diagnosis group.
- PA-880547 (SV-402 spinal fusion, member MB-550113, provider PR-316) is denied because P-06 network: provider PR-316 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880548 (SV-701 home oxygen equipment, member MB-550123, provider PR-331) is denied because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: reduce the units to stay within the yearly maximum.
- PA-880552 (SV-501 brand biologic, injectable, member MB-550240, provider PR-324) is denied because P-06 network: provider PR-324 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880555 (SV-102 MRI, knee, member MB-550021, provider PR-302) is denied because P-04 imaging: prior imaging is required but prior_imaging is no; to act: send the prior imaging.
- PA-880556 (SV-101 MRI, lumbar spine, member MB-550125, provider PR-322) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880557 (SV-501 brand biologic, injectable, member MB-550004, provider PR-323) is denied because P-06 network: provider PR-323 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880559 (SV-102 MRI, knee, member MB-550024, provider PR-324) is denied because P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880561 (SV-201 physical therapy visit, member MB-550127, provider PR-338) is denied because P-02 diagnosis: diagnosis group rheum is not covered for this service (covered: back, joint, sports, neuro); to act: submit a covered diagnosis group.
- PA-880562 (SV-101 MRI, lumbar spine, member MB-550248, provider PR-329) is denied because P-01 eligibility: the service date 2025-12-09 is outside the member's coverage 2025-04-01 to 2025-10-28; P-03 conservative care: 2 weeks of conservative therapy against the required 6; to act: confirm the member's coverage on the service date; document at least 6 weeks of conservative therapy.
- PA-880564 (SV-102 MRI, knee, member MB-550084, provider PR-338) is denied because P-02 diagnosis: diagnosis group sleep is not covered for this service (covered: joint, sports); P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: submit a covered diagnosis group; document at least 6 weeks of conservative therapy.
- PA-880567 (SV-701 home oxygen equipment, member MB-550296, provider PR-306) is denied because P-06 network: provider PR-306 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880568 (SV-201 physical therapy visit, member MB-550271, provider PR-302) is denied because P-01 eligibility: the service date 2026-01-03 is outside the member's coverage 2025-01-01 to 2025-12-28; P-02 diagnosis: diagnosis group lung is not covered for this service (covered: back, joint, sports, neuro); to act: confirm the member's coverage on the service date; submit a covered diagnosis group.
- PA-880573 (SV-401 knee replacement, member MB-550265, provider PR-300) is pended because P-04 imaging: prior imaging is required but prior_imaging is no; P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; P-07 missing information: conservative_therapy_weeks is empty; to act: send the prior imaging; reduce the units to stay within the yearly maximum; send the number of conservative therapy weeks.
- PA-880577 (SV-701 home oxygen equipment, member MB-550081, provider PR-301) is denied because P-02 diagnosis: diagnosis group cardio is not covered for this service (covered: lung); to act: submit a covered diagnosis group.
- PA-880578 (SV-301 sleep study, in lab, member MB-550248, provider PR-333) is denied because P-01 eligibility: the service date 2025-11-14 is outside the member's coverage 2025-04-01 to 2025-10-28; to act: confirm the member's coverage on the service date.
- PA-880581 (SV-401 knee replacement, member MB-550312, provider PR-317) is denied because P-06 network: provider PR-317 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880585 (SV-402 spinal fusion, member MB-550278, provider PR-313) is denied because P-03 conservative care: 20 weeks of conservative therapy against the required 24; P-06 network: provider PR-313 is out of network and this service requires an in-network provider; to act: document at least 24 weeks of conservative therapy; refer to an in-network provider.
- PA-880586 (SV-401 knee replacement, member MB-550093, provider PR-318) is denied because P-06 network: provider PR-318 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880588 (SV-401 knee replacement, member MB-550170, provider PR-309) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; P-04 imaging: prior imaging is required but prior_imaging is no; P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: document at least 12 weeks of conservative therapy; send the prior imaging; reduce the units to stay within the yearly maximum.
- PA-880590 (SV-501 brand biologic, injectable, member MB-550275, provider PR-313) is denied because P-06 network: provider PR-313 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880591 (SV-402 spinal fusion, member MB-550290, provider PR-315) is denied because P-06 network: provider PR-315 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880592 (SV-102 MRI, knee, member MB-550124, provider PR-337) is denied because P-02 diagnosis: diagnosis group derm is not covered for this service (covered: joint, sports); P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; to act: submit a covered diagnosis group; reduce the units to stay within the yearly maximum.
- PA-880594 (SV-101 MRI, lumbar spine, member MB-550317, provider PR-333) is denied because P-03 conservative care: 4 weeks of conservative therapy against the required 6; to act: document at least 6 weeks of conservative therapy.
- PA-880596 (SV-301 sleep study, in lab, member MB-550024, provider PR-329) is pended because P-06 network: provider PR-329 is out of network and this service requires an in-network provider; P-07 missing information: conservative_therapy_weeks is empty; to act: refer to an in-network provider; send the number of conservative therapy weeks.
- PA-880597 (SV-401 knee replacement, member MB-550064, provider PR-316) is denied because P-03 conservative care: 10 weeks of conservative therapy against the required 12; P-06 network: provider PR-316 is out of network and this service requires an in-network provider; to act: document at least 12 weeks of conservative therapy; refer to an in-network provider.
- PA-880598 (SV-701 home oxygen equipment, member MB-550117, provider PR-329) is denied because P-06 network: provider PR-329 is out of network and this service requires an in-network provider; to act: refer to an in-network provider.
- PA-880600 (SV-701 home oxygen equipment, member MB-550169, provider PR-318) is pended because P-05 frequency: 0 prior unit(s) + 1 unit(s) on earlier approved requests + 1 requested = 2, above the yearly maximum of 1; P-06 network: provider PR-318 is out of network and this service requires an in-network provider; P-07 missing information: conservative_therapy_weeks is empty; to act: reduce the units to stay within the yearly maximum; refer to an in-network provider; send the number of conservative therapy weeks.

## Per-request results (PULL 1, same content as prior-auth-pull1.csv)

| request_id | member_id | service_code | decision | failed checks | decision due | late |
|---|---|---|---|---|---|---|
| PA-880001 | MB-550025 | SV-402 | deny | P-03;P-06 | 2025-11-14 | no |
| PA-880002 | MB-550118 | SV-501 | deny | P-06 | 2025-12-12 | yes |
| PA-880003 | MB-550243 | SV-501 | approve | none | 2025-11-20 | no |
| PA-880004 | MB-550029 | SV-501 | deny | P-06 | 2025-11-20 | no |
| PA-880005 | MB-550077 | SV-101 | approve | none | 2025-10-25 | no |
| PA-880006 | MB-550308 | SV-402 | deny | P-01;P-04 | 2025-10-28 | yes |
| PA-880007 | MB-550102 | SV-501 | approve | none | 2025-11-09 | yes |
| PA-880008 | MB-550154 | SV-602 | not-required | none | 2025-11-09 | no |
| PA-880009 | MB-550198 | SV-401 | deny | P-03;P-04;P-06 | 2025-11-16 | no |
| PA-880010 | MB-550296 | SV-602 | not-required | none | 2025-11-06 | no |
| PA-880011 | MB-550086 | SV-101 | approve | none | 2025-10-30 | no |
| PA-880012 | MB-550309 | SV-301 | approve | none | 2025-11-17 | no |
| PA-880013 | MB-550033 | SV-701 | approve | none | 2025-11-18 | no |
| PA-880014 | MB-550033 | SV-402 | approve | none | 2026-01-01 | no |
| PA-880015 | MB-550013 | SV-401 | deny | P-04;P-06 | 2025-11-13 | yes |
| PA-880016 | MB-550083 | SV-201 | approve | none | 2026-01-01 | no |
| PA-880017 | MB-550153 | SV-602 | not-required | none | 2025-11-26 | no |
| PA-880018 | MB-550292 | SV-501 | deny | P-06 | 2025-12-06 | no |
| PA-880019 | MB-550123 | SV-501 | approve | none | 2025-12-21 | no |
| PA-880020 | MB-550311 | SV-501 | deny | P-06 | 2025-11-27 | yes |
| PA-880021 | MB-550114 | SV-602 | not-required | none | 2025-11-28 | no |
| PA-880022 | MB-550282 | SV-102 | deny | P-03 | 2025-12-12 | no |
| PA-880023 | MB-550019 | SV-601 | not-required | none | 2025-10-26 | no |
| PA-880024 | MB-550143 | SV-102 | approve | none | 2025-12-02 | no |
| PA-880025 | MB-550293 | SV-601 | not-required | none | 2025-11-01 | no |
| PA-880026 | MB-550172 | SV-701 | approve | none | 2025-11-17 | yes |
| PA-880027 | MB-550305 | SV-501 | approve | none | 2025-11-10 | no |
| PA-880028 | MB-550283 | SV-701 | approve | none | 2025-10-23 | no |
| PA-880029 | MB-550153 | SV-601 | not-required | none | 2025-10-28 | no |
| PA-880030 | MB-550144 | SV-501 | approve | none | 2025-11-22 | no |
| PA-880031 | MB-550227 | SV-402 | approve | none | 2026-01-02 | no |
| PA-880032 | MB-550002 | SV-102 | approve | none | 2025-12-16 | yes |
| PA-880033 | MB-550137 | SV-402 | deny | P-06 | 2025-11-04 | no |
| PA-880034 | MB-550281 | SV-601 | not-required | none | 2025-12-22 | no |
| PA-880035 | MB-550280 | SV-101 | approve | none | 2025-11-27 | no |
| PA-880036 | MB-550271 | SV-501 | approve | none | 2025-11-27 | no |
| PA-880037 | MB-550271 | SV-602 | not-required | none | 2025-12-29 | no |
| PA-880038 | MB-550237 | SV-301 | approve | none | 2025-10-31 | no |
| PA-880039 | MB-550061 | SV-402 | deny | P-06 | 2025-12-19 | no |
| PA-880040 | MB-550216 | SV-401 | deny | P-03 | 2025-10-21 | no |
| PA-880041 | MB-550227 | SV-602 | not-required | none | 2025-11-18 | no |
| PA-880042 | MB-550105 | SV-601 | not-required | none | 2025-10-21 | no |
| PA-880043 | MB-550086 | SV-701 | approve | none | 2025-12-04 | no |
| PA-880044 | MB-550292 | SV-301 | approve | none | 2025-11-28 | no |
| PA-880045 | MB-550049 | SV-402 | deny | P-06 | 2025-11-28 | no |
| PA-880046 | MB-550203 | SV-201 | approve | none | 2025-11-08 | yes |
| PA-880047 | MB-550012 | SV-701 | deny | P-02 | 2025-11-19 | no |
| PA-880048 | MB-550212 | SV-301 | approve | none | 2025-10-30 | yes |
| PA-880049 | MB-550061 | SV-102 | approve | none | 2025-12-03 | no |
| PA-880050 | MB-550019 | SV-301 | approve | none | 2025-11-26 | no |
| PA-880051 | MB-550152 | SV-401 | deny | P-01;P-03;P-06 | 2025-10-26 | yes |
| PA-880052 | MB-550250 | SV-201 | approve | none | 2025-11-21 | yes |
| PA-880053 | MB-550104 | SV-501 | deny | P-06 | 2025-10-23 | no |
| PA-880054 | MB-550147 | SV-102 | deny | P-01 | 2025-12-26 | yes |
| PA-880055 | MB-550182 | SV-701 | approve | none | 2025-12-21 | no |
| PA-880056 | MB-550015 | SV-201 | approve | none | 2025-10-22 | yes |
| PA-880057 | MB-550086 | SV-501 | deny | P-06 | 2025-12-11 | no |
| PA-880058 | MB-550088 | SV-401 | deny | P-03;P-04 | 2025-10-28 | yes |
| PA-880059 | MB-550198 | SV-102 | deny | P-03 | 2025-11-11 | no |
| PA-880060 | MB-550121 | SV-501 | deny | P-06 | 2025-12-31 | no |
| PA-880061 | MB-550257 | SV-602 | not-required | none | 2025-10-15 | no |
| PA-880062 | MB-550087 | SV-601 | not-required | none | 2025-11-01 | no |
| PA-880063 | MB-550285 | SV-301 | approve | none | 2026-01-02 | no |
| PA-880064 | MB-550288 | SV-102 | deny | P-03 | 2025-11-15 | no |
| PA-880065 | MB-550065 | SV-102 | approve | none | 2025-12-20 | no |
| PA-880066 | MB-550020 | SV-601 | not-required | none | 2025-10-16 | no |
| PA-880067 | MB-550197 | SV-102 | deny | P-05 | 2025-11-23 | no |
| PA-880068 | MB-550077 | SV-701 | deny | P-02 | 2025-11-02 | no |
| PA-880069 | MB-550296 | SV-701 | deny | P-06 | 2025-10-29 | no |
| PA-880070 | MB-550093 | SV-301 | deny | P-02 | 2025-11-20 | no |
| PA-880071 | MB-550093 | SV-701 | approve | none | 2025-12-22 | yes |
| PA-880072 | MB-550012 | SV-101 | deny | P-03 | 2025-11-11 | yes |
| PA-880073 | MB-550082 | SV-402 | deny | P-03 | 2025-10-26 | no |
| PA-880074 | MB-550211 | SV-501 | approve | none | 2025-10-31 | no |
| PA-880075 | MB-550159 | SV-102 | deny | P-03 | 2025-12-17 | no |
| PA-880076 | MB-550035 | SV-602 | not-required | none | 2025-11-20 | no |
| PA-880077 | MB-550027 | SV-101 | deny | P-02 | 2025-11-21 | no |
| PA-880078 | MB-550263 | SV-402 | deny | P-06 | 2025-10-29 | yes |
| PA-880079 | MB-550204 | SV-401 | deny | P-01;P-03 | 2025-11-28 | no |
| PA-880080 | MB-550228 | SV-301 | deny | P-06 | 2025-12-15 | no |
| PA-880081 | MB-550130 | SV-301 | deny | P-02;P-06 | 2025-10-27 | yes |
| PA-880082 | MB-550100 | SV-601 | not-required | none | 2025-11-09 | no |
| PA-880083 | MB-550047 | SV-101 | approve | none | 2025-12-03 | yes |
| PA-880084 | MB-550206 | SV-401 | deny | P-02;P-03 | 2025-11-08 | no |
| PA-880085 | MB-550233 | SV-102 | approve | none | 2025-10-17 | no |
| PA-880086 | MB-550117 | SV-501 | approve | none | 2025-12-29 | no |
| PA-880087 | MB-550010 | SV-401 | deny | P-04 | 2025-11-27 | no |
| PA-880088 | MB-550283 | SV-701 | deny | P-02;P-05 | 2025-12-24 | no |
| PA-880089 | MB-550091 | SV-401 | deny | P-02;P-04;P-06 | 2025-10-25 | yes |
| PA-880090 | MB-550081 | SV-201 | pend | P-07 | 2025-12-17 | no |
| PA-880091 | MB-550037 | SV-102 | approve | none | 2025-12-21 | no |
| PA-880092 | MB-550014 | SV-301 | approve | none | 2025-12-06 | yes |
| PA-880093 | MB-550308 | SV-602 | not-required | none | 2025-12-14 | no |
| PA-880094 | MB-550180 | SV-602 | not-required | none | 2025-12-27 | no |
| PA-880095 | MB-550098 | SV-401 | deny | P-03 | 2025-12-29 | yes |
| PA-880096 | MB-550100 | SV-402 | approve | none | 2025-11-23 | yes |
| PA-880097 | MB-550027 | SV-101 | deny | P-02 | 2025-12-09 | yes |
| PA-880098 | MB-550204 | SV-501 | deny | P-01 | 2025-10-16 | yes |
| PA-880099 | MB-550050 | SV-701 | approve | none | 2025-10-16 | no |
| PA-880100 | MB-550072 | SV-602 | not-required | none | 2026-01-01 | no |
| PA-880101 | MB-550188 | SV-301 | approve | none | 2025-11-01 | yes |
| PA-880102 | MB-550278 | SV-102 | deny | P-03 | 2025-12-16 | no |
| PA-880103 | MB-550252 | SV-602 | not-required | none | 2025-11-23 | no |
| PA-880104 | MB-550134 | SV-201 | approve | none | 2025-11-30 | no |
| PA-880105 | MB-550030 | SV-201 | approve | none | 2025-12-07 | yes |
| PA-880106 | MB-550254 | SV-601 | not-required | none | 2025-11-20 | no |
| PA-880107 | MB-550265 | SV-401 | approve | none | 2025-12-22 | yes |
| PA-880108 | MB-550139 | SV-101 | deny | P-05 | 2025-10-27 | no |
| PA-880109 | MB-550050 | SV-102 | approve | none | 2025-11-11 | yes |
| PA-880110 | MB-550049 | SV-701 | deny | P-06 | 2025-10-26 | yes |
| PA-880111 | MB-550101 | SV-701 | deny | P-01 | 2025-11-08 | no |
| PA-880112 | MB-550034 | SV-402 | deny | P-01;P-02 | 2025-11-28 | no |
| PA-880113 | MB-550007 | SV-602 | not-required | none | 2025-11-18 | no |
| PA-880114 | MB-550319 | SV-201 | pend | P-07 | 2025-12-16 | yes |
| PA-880115 | MB-550116 | SV-501 | approve | none | 2025-10-24 | no |
| PA-880116 | MB-550120 | SV-602 | not-required | none | 2025-11-23 | no |
| PA-880117 | MB-550080 | SV-501 | deny | P-06 | 2025-10-20 | no |
| PA-880118 | MB-550293 | SV-102 | deny | P-03;P-05 | 2025-12-28 | yes |
| PA-880119 | MB-550112 | SV-602 | not-required | none | 2025-11-27 | no |
| PA-880120 | MB-550179 | SV-401 | deny | P-06 | 2025-10-22 | no |
| PA-880121 | MB-550149 | SV-501 | approve | none | 2025-10-25 | yes |
| PA-880122 | MB-550167 | SV-401 | approve | none | 2025-10-27 | yes |
| PA-880123 | MB-550147 | SV-501 | pend | P-01;P-07 | 2025-12-19 | no |
| PA-880124 | MB-550010 | SV-701 | approve | none | 2025-11-21 | no |
| PA-880125 | MB-550267 | SV-701 | approve | none | 2025-10-21 | yes |
| PA-880126 | MB-550139 | SV-301 | approve | none | 2025-11-22 | no |
| PA-880127 | MB-550127 | SV-102 | approve | none | 2025-11-22 | no |
| PA-880128 | MB-550062 | SV-401 | approve | none | 2025-12-05 | no |
| PA-880129 | MB-550211 | SV-102 | approve | none | 2025-11-28 | no |
| PA-880130 | MB-550285 | SV-102 | deny | P-03;P-04 | 2025-11-29 | no |
| PA-880131 | MB-550124 | SV-102 | approve | none | 2025-12-18 | no |
| PA-880132 | MB-550214 | SV-602 | not-required | none | 2025-10-10 | no |
| PA-880133 | MB-550174 | SV-602 | not-required | none | 2025-10-18 | no |
| PA-880134 | MB-550124 | SV-301 | deny | P-06 | 2025-12-12 | no |
| PA-880135 | MB-550086 | SV-102 | deny | P-04 | 2026-01-03 | no |
| PA-880136 | MB-550092 | SV-501 | approve | none | 2025-12-31 | no |
| PA-880137 | MB-550311 | SV-201 | approve | none | 2025-11-29 | no |
| PA-880138 | MB-550164 | SV-101 | deny | P-03 | 2025-11-24 | yes |
| PA-880139 | MB-550050 | SV-601 | not-required | none | 2025-10-19 | no |
| PA-880140 | MB-550043 | SV-701 | approve | none | 2025-11-16 | no |
| PA-880141 | MB-550270 | SV-601 | not-required | none | 2025-12-20 | no |
| PA-880142 | MB-550080 | SV-102 | approve | none | 2025-11-18 | no |
| PA-880143 | MB-550053 | SV-501 | approve | none | 2025-11-23 | no |
| PA-880144 | MB-550188 | SV-402 | deny | P-03 | 2025-12-23 | no |
| PA-880145 | MB-550029 | SV-301 | deny | P-02;P-06 | 2025-11-29 | yes |
| PA-880146 | MB-550155 | SV-602 | not-required | none | 2025-12-29 | no |
| PA-880147 | MB-550275 | SV-402 | approve | none | 2025-11-01 | yes |
| PA-880148 | MB-550185 | SV-301 | pend | P-06;P-07 | 2025-12-07 | no |
| PA-880149 | MB-550075 | SV-401 | deny | P-02;P-03 | 2025-12-21 | no |
| PA-880150 | MB-550102 | SV-602 | not-required | none | 2025-11-12 | no |
| PA-880151 | MB-550126 | SV-301 | approve | none | 2025-11-26 | no |
| PA-880152 | MB-550191 | SV-201 | approve | none | 2025-11-25 | no |
| PA-880153 | MB-550176 | SV-101 | deny | P-03 | 2025-12-01 | no |
| PA-880154 | MB-550044 | SV-501 | approve | none | 2025-11-14 | yes |
| PA-880155 | MB-550210 | SV-601 | not-required | none | 2025-12-13 | no |
| PA-880156 | MB-550129 | SV-602 | not-required | none | 2025-12-06 | no |
| PA-880157 | MB-550286 | SV-102 | deny | P-03 | 2025-12-03 | no |
| PA-880158 | MB-550123 | SV-301 | deny | P-06 | 2025-12-03 | no |
| PA-880159 | MB-550016 | SV-401 | approve | none | 2025-12-03 | no |
| PA-880160 | MB-550093 | SV-401 | deny | P-03 | 2025-12-18 | yes |
| PA-880161 | MB-550017 | SV-401 | deny | P-02 | 2025-11-22 | no |
| PA-880162 | MB-550172 | SV-701 | pend | P-05;P-07 | 2025-10-09 | yes |
| PA-880163 | MB-550237 | SV-101 | approve | none | 2025-12-15 | no |
| PA-880164 | MB-550041 | SV-301 | deny | P-06 | 2025-10-19 | no |
| PA-880165 | MB-550045 | SV-401 | deny | P-04 | 2025-10-14 | no |
| PA-880166 | MB-550106 | SV-201 | deny | P-01 | 2025-11-20 | no |
| PA-880167 | MB-550274 | SV-602 | not-required | none | 2025-10-23 | no |
| PA-880168 | MB-550189 | SV-701 | deny | P-02 | 2025-12-26 | yes |
| PA-880169 | MB-550054 | SV-601 | not-required | none | 2025-11-25 | no |
| PA-880170 | MB-550249 | SV-602 | not-required | none | 2025-12-25 | no |
| PA-880171 | MB-550065 | SV-601 | not-required | none | 2025-10-21 | no |
| PA-880172 | MB-550050 | SV-401 | deny | P-04;P-06 | 2025-12-08 | no |
| PA-880173 | MB-550302 | SV-402 | approve | none | 2025-11-28 | no |
| PA-880174 | MB-550189 | SV-101 | approve | none | 2025-10-24 | no |
| PA-880175 | MB-550097 | SV-201 | approve | none | 2025-11-18 | yes |
| PA-880176 | MB-550295 | SV-401 | deny | P-06 | 2025-10-16 | yes |
| PA-880177 | MB-550301 | SV-201 | approve | none | 2025-11-30 | yes |
| PA-880178 | MB-550125 | SV-301 | deny | P-02;P-06 | 2025-12-12 | no |
| PA-880179 | MB-550234 | SV-701 | deny | P-02 | 2025-12-14 | no |
| PA-880180 | MB-550115 | SV-402 | deny | P-03 | 2025-11-26 | no |
| PA-880181 | MB-550031 | SV-301 | deny | P-01 | 2025-12-05 | yes |
| PA-880182 | MB-550186 | SV-701 | deny | P-06 | 2025-12-17 | no |
| PA-880183 | MB-550041 | SV-701 | approve | none | 2025-11-18 | no |
| PA-880184 | MB-550112 | SV-601 | not-required | none | 2025-12-07 | no |
| PA-880185 | MB-550146 | SV-101 | approve | none | 2025-11-11 | yes |
| PA-880186 | MB-550228 | SV-201 | approve | none | 2025-12-14 | no |
| PA-880187 | MB-550169 | SV-101 | approve | none | 2025-10-27 | no |
| PA-880188 | MB-550175 | SV-301 | approve | none | 2025-10-20 | no |
| PA-880189 | MB-550279 | SV-301 | approve | none | 2025-11-29 | no |
| PA-880190 | MB-550074 | SV-402 | deny | P-04 | 2025-11-01 | yes |
| PA-880191 | MB-550108 | SV-101 | approve | none | 2025-11-08 | yes |
| PA-880192 | MB-550275 | SV-402 | deny | P-05;P-06 | 2025-11-16 | no |
| PA-880193 | MB-550194 | SV-201 | approve | none | 2025-11-17 | no |
| PA-880194 | MB-550122 | SV-401 | approve | none | 2025-10-27 | yes |
| PA-880195 | MB-550242 | SV-102 | deny | P-03 | 2025-12-24 | no |
| PA-880196 | MB-550274 | SV-101 | pend | P-07 | 2025-12-31 | no |
| PA-880197 | MB-550262 | SV-101 | deny | P-03 | 2025-11-09 | yes |
| PA-880198 | MB-550264 | SV-601 | not-required | none | 2025-11-23 | no |
| PA-880199 | MB-550218 | SV-102 | deny | P-02;P-03 | 2025-12-16 | no |
| PA-880200 | MB-550061 | SV-601 | not-required | none | 2025-10-21 | no |
| PA-880201 | MB-550047 | SV-301 | deny | P-06 | 2025-12-10 | yes |
| PA-880202 | MB-550161 | SV-101 | deny | P-03 | 2025-10-16 | yes |
| PA-880203 | MB-550264 | SV-201 | approve | none | 2025-12-13 | no |
| PA-880204 | MB-550128 | SV-102 | approve | none | 2026-01-03 | yes |
| PA-880205 | MB-550084 | SV-402 | deny | P-04;P-06 | 2025-12-19 | no |
| PA-880206 | MB-550033 | SV-101 | deny | P-02 | 2025-10-25 | yes |
| PA-880207 | MB-550060 | SV-101 | deny | P-03;P-05 | 2025-12-19 | no |
| PA-880208 | MB-550186 | SV-602 | not-required | none | 2025-11-30 | no |
| PA-880209 | MB-550012 | SV-101 | approve | none | 2025-12-17 | yes |
| PA-880210 | MB-550050 | SV-101 | pend | P-07 | 2025-10-27 | yes |
| PA-880211 | MB-550074 | SV-102 | deny | P-03 | 2025-11-16 | no |
| PA-880212 | MB-550180 | SV-402 | pend | P-06;P-07 | 2025-10-04 | no |
| PA-880213 | MB-550040 | SV-701 | approve | none | 2025-12-06 | no |
| PA-880214 | MB-550129 | SV-602 | not-required | none | 2025-11-13 | no |
| PA-880215 | MB-550024 | SV-501 | approve | none | 2025-11-15 | yes |
| PA-880216 | MB-550195 | SV-102 | deny | P-04 | 2025-12-03 | no |
| PA-880217 | MB-550065 | SV-601 | not-required | none | 2025-12-22 | no |
| PA-880218 | MB-550250 | SV-601 | not-required | none | 2025-11-07 | no |
| PA-880219 | MB-550043 | SV-401 | deny | P-03 | 2025-10-08 | yes |
| PA-880220 | MB-550137 | SV-101 | approve | none | 2025-12-16 | no |
| PA-880221 | MB-550268 | SV-501 | approve | none | 2025-11-28 | yes |
| PA-880222 | MB-550205 | SV-601 | not-required | none | 2025-10-28 | no |
| PA-880223 | MB-550139 | SV-701 | deny | P-06 | 2025-11-19 | yes |
| PA-880224 | MB-550174 | SV-201 | approve | none | 2025-12-11 | no |
| PA-880225 | MB-550248 | SV-102 | deny | P-01;P-04 | 2025-11-10 | no |
| PA-880226 | MB-550021 | SV-401 | approve | none | 2025-12-02 | no |
| PA-880227 | MB-550034 | SV-701 | deny | P-01 | 2025-11-16 | no |
| PA-880228 | MB-550293 | SV-301 | deny | P-06 | 2025-12-21 | no |
| PA-880229 | MB-550320 | SV-201 | approve | none | 2025-11-15 | no |
| PA-880230 | MB-550121 | SV-201 | approve | none | 2025-12-31 | yes |
| PA-880231 | MB-550101 | SV-401 | deny | P-01;P-03 | 2025-11-12 | yes |
| PA-880232 | MB-550276 | SV-101 | deny | P-03 | 2025-11-13 | no |
| PA-880233 | MB-550166 | SV-201 | approve | none | 2025-12-14 | no |
| PA-880234 | MB-550156 | SV-102 | deny | P-03 | 2025-10-26 | yes |
| PA-880235 | MB-550073 | SV-701 | approve | none | 2025-12-30 | no |
| PA-880236 | MB-550312 | SV-201 | approve | none | 2025-12-19 | yes |
| PA-880237 | MB-550116 | SV-101 | deny | P-03 | 2025-10-28 | no |
| PA-880238 | MB-550010 | SV-701 | deny | P-05 | 2025-11-01 | no |
| PA-880239 | MB-550243 | SV-701 | deny | P-02 | 2025-10-30 | no |
| PA-880240 | MB-550120 | SV-101 | pend | P-01;P-07 | 2025-10-15 | yes |
| PA-880241 | MB-550111 | SV-201 | pend | P-07 | 2025-11-18 | no |
| PA-880242 | MB-550083 | SV-602 | not-required | none | 2025-11-27 | no |
| PA-880243 | MB-550065 | SV-601 | not-required | none | 2025-12-10 | no |
| PA-880244 | MB-550212 | SV-301 | deny | P-05 | 2025-11-19 | yes |
| PA-880245 | MB-550077 | SV-402 | deny | P-02;P-06 | 2025-11-29 | no |
| PA-880246 | MB-550203 | SV-301 | approve | none | 2025-11-28 | yes |
| PA-880247 | MB-550169 | SV-701 | approve | none | 2025-10-17 | no |
| PA-880248 | MB-550042 | SV-501 | approve | none | 2025-12-18 | no |
| PA-880249 | MB-550036 | SV-201 | approve | none | 2025-11-24 | no |
| PA-880250 | MB-550003 | SV-701 | deny | P-06 | 2025-11-19 | no |
| PA-880251 | MB-550276 | SV-601 | not-required | none | 2025-10-11 | no |
| PA-880252 | MB-550185 | SV-101 | deny | P-03 | 2025-12-17 | no |
| PA-880253 | MB-550043 | SV-602 | not-required | none | 2026-01-01 | no |
| PA-880254 | MB-550182 | SV-701 | deny | P-05 | 2025-10-31 | no |
| PA-880255 | MB-550260 | SV-101 | pend | P-07 | 2025-11-22 | no |
| PA-880256 | MB-550017 | SV-501 | approve | none | 2025-11-13 | no |
| PA-880257 | MB-550120 | SV-301 | deny | P-01;P-06 | 2025-12-17 | yes |
| PA-880258 | MB-550110 | SV-102 | approve | none | 2025-11-30 | no |
| PA-880259 | MB-550004 | SV-402 | deny | P-04;P-06 | 2025-11-16 | no |
| PA-880260 | MB-550053 | SV-601 | not-required | none | 2025-12-19 | no |
| PA-880261 | MB-550104 | SV-201 | approve | none | 2025-12-29 | yes |
| PA-880262 | MB-550020 | SV-301 | approve | none | 2025-11-03 | yes |
| PA-880263 | MB-550003 | SV-601 | not-required | none | 2025-11-29 | no |
| PA-880264 | MB-550041 | SV-601 | not-required | none | 2026-01-03 | no |
| PA-880265 | MB-550214 | SV-701 | approve | none | 2025-11-17 | no |
| PA-880266 | MB-550079 | SV-101 | approve | none | 2025-10-31 | no |
| PA-880267 | MB-550168 | SV-101 | approve | none | 2025-12-24 | no |
| PA-880268 | MB-550221 | SV-101 | deny | P-01 | 2025-12-27 | no |
| PA-880269 | MB-550279 | SV-501 | approve | none | 2025-11-25 | yes |
| PA-880270 | MB-550247 | SV-602 | not-required | none | 2025-11-26 | no |
| PA-880271 | MB-550192 | SV-602 | not-required | none | 2025-11-19 | no |
| PA-880272 | MB-550052 | SV-501 | approve | none | 2025-12-18 | no |
| PA-880273 | MB-550263 | SV-602 | not-required | none | 2025-11-03 | no |
| PA-880274 | MB-550129 | SV-602 | not-required | none | 2025-11-24 | no |
| PA-880275 | MB-550034 | SV-402 | deny | P-01 | 2025-11-20 | no |
| PA-880276 | MB-550264 | SV-501 | approve | none | 2025-10-26 | no |
| PA-880277 | MB-550001 | SV-601 | not-required | none | 2025-11-17 | no |
| PA-880278 | MB-550081 | SV-102 | pend | P-07 | 2025-11-03 | no |
| PA-880279 | MB-550053 | SV-602 | not-required | none | 2025-10-16 | no |
| PA-880280 | MB-550197 | SV-401 | approve | none | 2025-12-30 | no |
| PA-880281 | MB-550062 | SV-101 | approve | none | 2025-10-19 | no |
| PA-880282 | MB-550093 | SV-401 | deny | P-03;P-04 | 2025-11-22 | no |
| PA-880283 | MB-550199 | SV-401 | deny | P-03 | 2025-11-26 | no |
| PA-880284 | MB-550241 | SV-401 | approve | none | 2025-11-14 | no |
| PA-880285 | MB-550256 | SV-701 | deny | P-06 | 2025-12-27 | no |
| PA-880286 | MB-550315 | SV-102 | approve | none | 2025-11-26 | no |
| PA-880287 | MB-550003 | SV-402 | deny | P-03 | 2025-10-12 | yes |
| PA-880288 | MB-550167 | SV-701 | deny | P-06 | 2025-12-14 | no |
| PA-880289 | MB-550306 | SV-101 | approve | none | 2025-11-16 | yes |
| PA-880290 | MB-550317 | SV-501 | approve | none | 2025-11-15 | no |
| PA-880291 | MB-550003 | SV-201 | approve | none | 2025-12-05 | yes |
| PA-880292 | MB-550106 | SV-601 | not-required | none | 2025-12-30 | no |
| PA-880293 | MB-550036 | SV-301 | approve | none | 2025-10-28 | no |
| PA-880294 | MB-550096 | SV-201 | approve | none | 2025-12-02 | no |
| PA-880295 | MB-550311 | SV-301 | approve | none | 2025-11-18 | no |
| PA-880296 | MB-550101 | SV-501 | approve | none | 2025-10-05 | no |
| PA-880297 | MB-550220 | SV-201 | approve | none | 2025-12-08 | no |
| PA-880298 | MB-550034 | SV-601 | not-required | none | 2025-11-25 | no |
| PA-880299 | MB-550030 | SV-501 | approve | none | 2025-11-10 | no |
| PA-880300 | MB-550178 | SV-701 | approve | none | 2025-12-12 | no |
| PA-880301 | MB-550094 | SV-301 | approve | none | 2025-12-30 | no |
| PA-880302 | MB-550264 | SV-701 | deny | P-06 | 2025-12-22 | no |
| PA-880303 | MB-550063 | SV-101 | approve | none | 2025-11-24 | no |
| PA-880304 | MB-550238 | SV-601 | not-required | none | 2025-11-19 | no |
| PA-880305 | MB-550177 | SV-102 | approve | none | 2025-12-10 | no |
| PA-880306 | MB-550126 | SV-401 | deny | P-03 | 2025-10-28 | no |
| PA-880307 | MB-550065 | SV-301 | deny | P-05 | 2025-11-25 | yes |
| PA-880308 | MB-550050 | SV-602 | not-required | none | 2025-11-18 | no |
| PA-880309 | MB-550163 | SV-102 | deny | P-04 | 2025-11-30 | yes |
| PA-880310 | MB-550250 | SV-602 | not-required | none | 2025-12-13 | no |
| PA-880311 | MB-550224 | SV-102 | deny | P-04 | 2025-12-30 | no |
| PA-880312 | MB-550117 | SV-401 | deny | P-03;P-04 | 2025-11-03 | no |
| PA-880313 | MB-550067 | SV-701 | deny | P-01;P-06 | 2025-11-02 | no |
| PA-880314 | MB-550044 | SV-701 | approve | none | 2025-11-13 | no |
| PA-880315 | MB-550013 | SV-101 | approve | none | 2025-11-20 | yes |
| PA-880316 | MB-550116 | SV-102 | deny | P-04 | 2025-12-22 | no |
| PA-880317 | MB-550113 | SV-602 | not-required | none | 2025-11-19 | no |
| PA-880318 | MB-550116 | SV-602 | not-required | none | 2025-10-20 | no |
| PA-880319 | MB-550077 | SV-301 | approve | none | 2025-10-26 | no |
| PA-880320 | MB-550123 | SV-701 | approve | none | 2025-10-21 | no |
| PA-880321 | MB-550288 | SV-101 | deny | P-03 | 2025-12-15 | no |
| PA-880322 | MB-550068 | SV-101 | pend | P-07 | 2025-10-17 | yes |
| PA-880323 | MB-550129 | SV-701 | approve | none | 2025-10-15 | no |
| PA-880324 | MB-550102 | SV-501 | approve | none | 2025-12-03 | yes |
| PA-880325 | MB-550192 | SV-601 | not-required | none | 2025-10-25 | no |
| PA-880326 | MB-550126 | SV-201 | approve | none | 2026-01-03 | no |
| PA-880327 | MB-550213 | SV-601 | not-required | none | 2025-10-22 | no |
| PA-880328 | MB-550318 | SV-101 | approve | none | 2025-11-05 | no |
| PA-880329 | MB-550139 | SV-402 | deny | P-03;P-04;P-06 | 2025-12-10 | no |
| PA-880330 | MB-550091 | SV-501 | approve | none | 2025-10-04 | no |
| PA-880331 | MB-550320 | SV-402 | approve | none | 2025-11-30 | no |
| PA-880332 | MB-550202 | SV-102 | deny | P-03 | 2025-10-27 | no |
| PA-880333 | MB-550275 | SV-201 | deny | P-02 | 2025-12-13 | no |
| PA-880334 | MB-550170 | SV-401 | approve | none | 2025-12-16 | no |
| PA-880335 | MB-550165 | SV-301 | approve | none | 2025-10-18 | yes |
| PA-880336 | MB-550214 | SV-601 | not-required | none | 2025-12-17 | no |
| PA-880337 | MB-550016 | SV-201 | approve | none | 2026-01-02 | no |
| PA-880338 | MB-550168 | SV-101 | deny | P-02;P-05 | 2025-10-18 | no |
| PA-880339 | MB-550301 | SV-101 | approve | none | 2025-12-17 | yes |
| PA-880340 | MB-550273 | SV-201 | pend | P-07 | 2025-11-18 | no |
| PA-880341 | MB-550025 | SV-101 | deny | P-03 | 2025-11-25 | yes |
| PA-880342 | MB-550195 | SV-701 | approve | none | 2025-12-04 | yes |
| PA-880343 | MB-550117 | SV-101 | approve | none | 2025-11-28 | no |
| PA-880344 | MB-550202 | SV-402 | deny | P-02;P-06 | 2025-10-27 | yes |
| PA-880345 | MB-550203 | SV-501 | deny | P-06 | 2025-12-10 | yes |
| PA-880346 | MB-550040 | SV-701 | deny | P-05;P-06 | 2025-11-10 | no |
| PA-880347 | MB-550187 | SV-602 | not-required | none | 2025-11-17 | no |
| PA-880348 | MB-550209 | SV-301 | deny | P-06 | 2025-12-13 | no |
| PA-880349 | MB-550016 | SV-601 | not-required | none | 2025-12-23 | no |
| PA-880350 | MB-550226 | SV-401 | pend | P-06;P-07 | 2025-10-18 | yes |
| PA-880351 | MB-550220 | SV-102 | deny | P-04 | 2025-12-12 | no |
| PA-880352 | MB-550167 | SV-301 | approve | none | 2025-11-04 | no |
| PA-880353 | MB-550174 | SV-102 | deny | P-05 | 2025-11-06 | no |
| PA-880354 | MB-550271 | SV-402 | approve | none | 2025-11-02 | no |
| PA-880355 | MB-550061 | SV-402 | deny | P-03;P-06 | 2025-10-24 | no |
| PA-880356 | MB-550267 | SV-601 | not-required | none | 2025-11-01 | no |
| PA-880357 | MB-550221 | SV-401 | deny | P-02;P-03 | 2025-11-15 | no |
| PA-880358 | MB-550211 | SV-102 | deny | P-05 | 2025-10-30 | no |
| PA-880359 | MB-550223 | SV-201 | approve | none | 2025-11-26 | yes |
| PA-880360 | MB-550304 | SV-701 | pend | P-07 | 2025-10-23 | no |
| PA-880361 | MB-550015 | SV-401 | approve | none | 2025-10-20 | yes |
| PA-880362 | MB-550120 | SV-701 | deny | P-01 | 2025-11-16 | yes |
| PA-880363 | MB-550006 | SV-401 | approve | none | 2025-10-31 | no |
| PA-880364 | MB-550032 | SV-201 | approve | none | 2025-11-07 | no |
| PA-880365 | MB-550266 | SV-701 | deny | P-01;P-06 | 2025-12-09 | yes |
| PA-880366 | MB-550019 | SV-701 | deny | P-06 | 2025-11-06 | no |
| PA-880367 | MB-550313 | SV-301 | approve | none | 2025-12-25 | no |
| PA-880368 | MB-550148 | SV-701 | deny | P-06 | 2025-12-24 | no |
| PA-880369 | MB-550243 | SV-201 | approve | none | 2025-12-23 | no |
| PA-880370 | MB-550244 | SV-101 | deny | P-03 | 2025-11-02 | no |
| PA-880371 | MB-550111 | SV-501 | approve | none | 2025-12-31 | no |
| PA-880372 | MB-550151 | SV-301 | deny | P-01;P-06 | 2025-12-27 | no |
| PA-880373 | MB-550244 | SV-601 | not-required | none | 2025-12-04 | no |
| PA-880374 | MB-550146 | SV-701 | deny | P-06 | 2025-11-12 | no |
| PA-880375 | MB-550267 | SV-102 | approve | none | 2025-12-01 | yes |
| PA-880376 | MB-550279 | SV-601 | not-required | none | 2025-12-12 | no |
| PA-880377 | MB-550199 | SV-301 | approve | none | 2025-11-13 | yes |
| PA-880378 | MB-550043 | SV-301 | deny | P-06 | 2025-11-05 | yes |
| PA-880379 | MB-550230 | SV-701 | approve | none | 2025-12-20 | no |
| PA-880380 | MB-550074 | SV-201 | pend | P-07 | 2025-12-03 | no |
| PA-880381 | MB-550088 | SV-102 | deny | P-03 | 2025-11-22 | no |
| PA-880382 | MB-550248 | SV-501 | deny | P-01 | 2025-11-03 | no |
| PA-880383 | MB-550204 | SV-401 | deny | P-01;P-06 | 2025-11-29 | yes |
| PA-880384 | MB-550171 | SV-401 | deny | P-06 | 2025-11-20 | no |
| PA-880385 | MB-550010 | SV-401 | deny | P-03 | 2025-11-15 | no |
| PA-880386 | MB-550229 | SV-402 | deny | P-06 | 2025-12-10 | no |
| PA-880387 | MB-550164 | SV-501 | approve | none | 2025-12-23 | yes |
| PA-880388 | MB-550136 | SV-701 | deny | P-02 | 2025-12-12 | no |
| PA-880389 | MB-550062 | SV-401 | deny | P-05 | 2025-11-10 | no |
| PA-880390 | MB-550222 | SV-101 | deny | P-03 | 2025-10-25 | yes |
| PA-880391 | MB-550277 | SV-301 | approve | none | 2026-01-02 | yes |
| PA-880392 | MB-550273 | SV-501 | approve | none | 2025-11-17 | no |
| PA-880393 | MB-550284 | SV-501 | pend | P-07 | 2025-10-22 | no |
| PA-880394 | MB-550170 | SV-501 | approve | none | 2025-12-19 | no |
| PA-880395 | MB-550073 | SV-501 | approve | none | 2025-10-18 | yes |
| PA-880396 | MB-550025 | SV-501 | deny | P-06 | 2025-11-17 | no |
| PA-880397 | MB-550266 | SV-101 | deny | P-03 | 2025-12-16 | yes |
| PA-880398 | MB-550021 | SV-101 | deny | P-02 | 2025-10-19 | no |
| PA-880399 | MB-550026 | SV-602 | not-required | none | 2025-12-31 | no |
| PA-880400 | MB-550137 | SV-602 | not-required | none | 2025-11-24 | no |
| PA-880401 | MB-550156 | SV-701 | approve | none | 2025-11-18 | no |
| PA-880402 | MB-550228 | SV-601 | not-required | none | 2025-11-30 | no |
| PA-880403 | MB-550294 | SV-602 | not-required | none | 2025-10-20 | no |
| PA-880404 | MB-550022 | SV-201 | deny | P-02 | 2025-11-15 | no |
| PA-880405 | MB-550086 | SV-301 | approve | none | 2025-10-29 | yes |
| PA-880406 | MB-550170 | SV-101 | approve | none | 2025-11-09 | no |
| PA-880407 | MB-550012 | SV-701 | approve | none | 2025-12-30 | no |
| PA-880408 | MB-550273 | SV-501 | deny | P-06 | 2025-12-14 | no |
| PA-880409 | MB-550038 | SV-701 | deny | P-01 | 2025-12-15 | yes |
| PA-880410 | MB-550294 | SV-501 | deny | P-02 | 2025-12-28 | yes |
| PA-880411 | MB-550212 | SV-101 | approve | none | 2026-01-01 | yes |
| PA-880412 | MB-550087 | SV-201 | approve | none | 2025-10-25 | no |
| PA-880413 | MB-550206 | SV-101 | approve | none | 2025-10-15 | yes |
| PA-880414 | MB-550225 | SV-501 | deny | P-06 | 2025-11-05 | no |
| PA-880415 | MB-550082 | SV-102 | deny | P-03 | 2025-11-26 | yes |
| PA-880416 | MB-550038 | SV-401 | deny | P-04 | 2025-11-10 | no |
| PA-880417 | MB-550044 | SV-601 | not-required | none | 2025-12-02 | no |
| PA-880418 | MB-550200 | SV-102 | deny | P-02 | 2025-11-28 | no |
| PA-880419 | MB-550286 | SV-501 | approve | none | 2025-12-02 | no |
| PA-880420 | MB-550120 | SV-101 | deny | P-01 | 2025-11-12 | yes |
| PA-880421 | MB-550238 | SV-102 | deny | P-02 | 2025-10-28 | no |
| PA-880422 | MB-550053 | SV-401 | deny | P-03;P-06 | 2025-12-02 | no |
| PA-880423 | MB-550225 | SV-701 | deny | P-02 | 2025-10-15 | no |
| PA-880424 | MB-550307 | SV-401 | approve | none | 2025-12-19 | no |
| PA-880425 | MB-550001 | SV-301 | deny | P-06 | 2025-11-19 | no |
| PA-880426 | MB-550290 | SV-102 | pend | P-04;P-07 | 2025-12-29 | no |
| PA-880427 | MB-550058 | SV-102 | approve | none | 2025-11-21 | no |
| PA-880428 | MB-550122 | SV-301 | approve | none | 2025-11-28 | yes |
| PA-880429 | MB-550045 | SV-602 | not-required | none | 2025-12-11 | no |
| PA-880430 | MB-550061 | SV-102 | deny | P-05 | 2025-10-31 | no |
| PA-880431 | MB-550292 | SV-102 | deny | P-02 | 2025-12-22 | no |
| PA-880432 | MB-550129 | SV-601 | not-required | none | 2025-11-07 | no |
| PA-880433 | MB-550022 | SV-301 | approve | none | 2025-10-18 | yes |
| PA-880434 | MB-550094 | SV-501 | approve | none | 2025-11-02 | yes |
| PA-880435 | MB-550018 | SV-201 | approve | none | 2025-12-07 | no |
| PA-880436 | MB-550112 | SV-102 | deny | P-04 | 2025-10-29 | no |
| PA-880437 | MB-550063 | SV-501 | deny | P-06 | 2025-10-16 | no |
| PA-880438 | MB-550005 | SV-701 | deny | P-06 | 2025-11-26 | no |
| PA-880439 | MB-550044 | SV-301 | deny | P-06 | 2025-12-17 | no |
| PA-880440 | MB-550022 | SV-301 | deny | P-05 | 2025-11-13 | no |
| PA-880441 | MB-550105 | SV-101 | deny | P-03 | 2025-12-19 | no |
| PA-880442 | MB-550049 | SV-201 | approve | none | 2025-10-21 | no |
| PA-880443 | MB-550171 | SV-701 | approve | none | 2025-12-28 | no |
| PA-880444 | MB-550125 | SV-601 | not-required | none | 2025-12-17 | no |
| PA-880445 | MB-550066 | SV-101 | approve | none | 2025-12-01 | no |
| PA-880446 | MB-550295 | SV-101 | approve | none | 2025-12-29 | no |
| PA-880447 | MB-550256 | SV-201 | approve | none | 2025-12-01 | yes |
| PA-880448 | MB-550090 | SV-101 | approve | none | 2025-10-26 | no |
| PA-880449 | MB-550048 | SV-601 | not-required | none | 2025-12-04 | no |
| PA-880450 | MB-550072 | SV-102 | deny | P-03 | 2025-10-15 | yes |
| PA-880451 | MB-550293 | SV-101 | deny | P-03 | 2025-10-16 | no |
| PA-880452 | MB-550025 | SV-402 | deny | P-03;P-06 | 2025-11-23 | yes |
| PA-880453 | MB-550185 | SV-402 | approve | none | 2025-11-09 | no |
| PA-880454 | MB-550267 | SV-701 | deny | P-05;P-06 | 2025-12-14 | no |
| PA-880455 | MB-550172 | SV-101 | pend | P-07 | 2025-12-11 | no |
| PA-880456 | MB-550319 | SV-601 | not-required | none | 2025-10-30 | no |
| PA-880457 | MB-550310 | SV-701 | approve | none | 2025-11-12 | no |
| PA-880458 | MB-550016 | SV-402 | approve | none | 2025-10-27 | no |
| PA-880459 | MB-550192 | SV-501 | deny | P-06 | 2025-10-18 | no |
| PA-880460 | MB-550115 | SV-501 | deny | P-06 | 2025-12-13 | no |
| PA-880461 | MB-550106 | SV-701 | deny | P-01 | 2025-11-19 | no |
| PA-880462 | MB-550238 | SV-301 | deny | P-06 | 2025-10-20 | no |
| PA-880463 | MB-550119 | SV-101 | deny | P-01 | 2025-12-16 | no |
| PA-880464 | MB-550303 | SV-301 | pend | P-06;P-07 | 2025-12-13 | no |
| PA-880465 | MB-550215 | SV-501 | deny | P-02 | 2025-10-09 | no |
| PA-880466 | MB-550176 | SV-401 | deny | P-03;P-06 | 2025-10-21 | yes |
| PA-880467 | MB-550126 | SV-102 | deny | P-02;P-03;P-05 | 2025-10-30 | yes |
| PA-880468 | MB-550207 | SV-401 | deny | P-04 | 2026-01-02 | no |
| PA-880469 | MB-550020 | SV-101 | approve | none | 2025-10-20 | no |
| PA-880470 | MB-550173 | SV-101 | approve | none | 2025-12-01 | no |
| PA-880471 | MB-550136 | SV-401 | deny | P-06 | 2025-12-27 | no |
| PA-880472 | MB-550242 | SV-401 | deny | P-04 | 2025-11-13 | no |
| PA-880473 | MB-550309 | SV-102 | deny | P-03 | 2025-12-06 | no |
| PA-880474 | MB-550104 | SV-501 | approve | none | 2025-10-25 | no |
| PA-880475 | MB-550315 | SV-602 | not-required | none | 2025-10-23 | no |
| PA-880476 | MB-550163 | SV-102 | approve | none | 2025-12-09 | no |
| PA-880477 | MB-550074 | SV-101 | deny | P-05 | 2025-12-08 | yes |
| PA-880478 | MB-550068 | SV-102 | approve | none | 2025-11-20 | yes |
| PA-880479 | MB-550174 | SV-402 | pend | P-07 | 2025-11-06 | yes |
| PA-880480 | MB-550233 | SV-201 | approve | none | 2025-11-15 | yes |
| PA-880481 | MB-550125 | SV-401 | deny | P-06 | 2025-10-15 | yes |
| PA-880482 | MB-550030 | SV-701 | approve | none | 2025-11-15 | no |
| PA-880483 | MB-550073 | SV-601 | not-required | none | 2025-10-22 | no |
| PA-880484 | MB-550089 | SV-301 | deny | P-01;P-02 | 2025-12-21 | no |
| PA-880485 | MB-550282 | SV-102 | deny | P-03 | 2026-01-02 | no |
| PA-880486 | MB-550045 | SV-501 | approve | none | 2025-10-06 | no |
| PA-880487 | MB-550123 | SV-401 | deny | P-06 | 2025-12-31 | no |
| PA-880488 | MB-550159 | SV-602 | not-required | none | 2025-11-17 | no |
| PA-880489 | MB-550102 | SV-701 | approve | none | 2025-11-30 | no |
| PA-880490 | MB-550290 | SV-501 | deny | P-02;P-06 | 2025-12-26 | no |
| PA-880491 | MB-550066 | SV-402 | deny | P-04 | 2025-11-26 | no |
| PA-880492 | MB-550028 | SV-601 | not-required | none | 2025-10-26 | no |
| PA-880493 | MB-550223 | SV-102 | approve | none | 2025-11-05 | yes |
| PA-880494 | MB-550126 | SV-101 | deny | P-03 | 2025-10-22 | no |
| PA-880495 | MB-550115 | SV-201 | approve | none | 2025-10-24 | no |
| PA-880496 | MB-550287 | SV-601 | not-required | none | 2025-11-09 | no |
| PA-880497 | MB-550264 | SV-201 | approve | none | 2025-11-12 | no |
| PA-880498 | MB-550102 | SV-201 | approve | none | 2025-10-07 | no |
| PA-880499 | MB-550249 | SV-401 | deny | P-03 | 2025-11-23 | no |
| PA-880500 | MB-550066 | SV-602 | not-required | none | 2025-11-06 | no |
| PA-880501 | MB-550047 | SV-501 | pend | P-07 | 2025-11-15 | no |
| PA-880502 | MB-550055 | SV-201 | approve | none | 2025-11-24 | no |
| PA-880503 | MB-550208 | SV-402 | deny | P-03;P-04 | 2025-10-10 | yes |
| PA-880504 | MB-550290 | SV-402 | deny | P-03 | 2025-11-17 | no |
| PA-880505 | MB-550167 | SV-402 | deny | P-06 | 2025-12-01 | yes |
| PA-880506 | MB-550178 | SV-701 | deny | P-05 | 2025-11-13 | no |
| PA-880507 | MB-550211 | SV-602 | not-required | none | 2025-12-01 | no |
| PA-880508 | MB-550316 | SV-301 | deny | P-06 | 2025-11-22 | no |
| PA-880509 | MB-550278 | SV-402 | deny | P-03 | 2025-12-16 | yes |
| PA-880510 | MB-550220 | SV-102 | deny | P-03 | 2025-12-02 | yes |
| PA-880511 | MB-550319 | SV-601 | not-required | none | 2025-12-17 | no |
| PA-880512 | MB-550184 | SV-101 | deny | P-02;P-03;P-05 | 2025-10-26 | no |
| PA-880513 | MB-550044 | SV-501 | approve | none | 2025-12-07 | yes |
| PA-880514 | MB-550106 | SV-102 | deny | P-01 | 2025-12-25 | no |
| PA-880515 | MB-550253 | SV-402 | deny | P-01;P-06 | 2025-12-09 | yes |
| PA-880516 | MB-550163 | SV-201 | approve | none | 2025-12-26 | yes |
| PA-880517 | MB-550261 | SV-402 | deny | P-04 | 2025-11-07 | no |
| PA-880518 | MB-550028 | SV-701 | deny | P-01;P-06 | 2025-11-19 | no |
| PA-880519 | MB-550286 | SV-301 | approve | none | 2025-11-29 | no |
| PA-880520 | MB-550100 | SV-401 | approve | none | 2025-11-23 | yes |
| PA-880521 | MB-550181 | SV-402 | deny | P-06 | 2025-11-25 | yes |
| PA-880522 | MB-550151 | SV-101 | approve | none | 2025-11-08 | yes |
| PA-880523 | MB-550268 | SV-601 | not-required | none | 2025-11-15 | no |
| PA-880524 | MB-550278 | SV-201 | approve | none | 2025-12-07 | yes |
| PA-880525 | MB-550252 | SV-601 | not-required | none | 2025-12-06 | no |
| PA-880526 | MB-550071 | SV-402 | approve | none | 2025-12-11 | no |
| PA-880527 | MB-550034 | SV-402 | deny | P-01;P-03 | 2025-11-24 | yes |
| PA-880528 | MB-550034 | SV-102 | deny | P-01 | 2025-10-30 | no |
| PA-880529 | MB-550025 | SV-201 | approve | none | 2025-10-29 | no |
| PA-880530 | MB-550123 | SV-602 | not-required | none | 2025-10-07 | no |
| PA-880531 | MB-550311 | SV-501 | pend | P-07 | 2025-12-15 | no |
| PA-880532 | MB-550165 | SV-602 | not-required | none | 2025-11-10 | no |
| PA-880533 | MB-550225 | SV-102 | deny | P-03 | 2025-12-13 | no |
| PA-880534 | MB-550224 | SV-701 | approve | none | 2025-11-16 | yes |
| PA-880535 | MB-550121 | SV-101 | deny | P-02;P-03;P-05 | 2025-11-24 | yes |
| PA-880536 | MB-550081 | SV-401 | deny | P-03 | 2025-12-06 | yes |
| PA-880537 | MB-550070 | SV-101 | approve | none | 2025-10-19 | no |
| PA-880538 | MB-550048 | SV-401 | deny | P-02;P-04 | 2025-10-28 | no |
| PA-880539 | MB-550287 | SV-402 | approve | none | 2025-11-16 | no |
| PA-880540 | MB-550203 | SV-501 | approve | none | 2025-11-01 | no |
| PA-880541 | MB-550304 | SV-102 | deny | P-03;P-04 | 2025-12-30 | no |
| PA-880542 | MB-550269 | SV-301 | deny | P-02 | 2025-12-18 | no |
| PA-880543 | MB-550298 | SV-601 | not-required | none | 2025-12-26 | no |
| PA-880544 | MB-550064 | SV-701 | approve | none | 2025-11-15 | no |
| PA-880545 | MB-550129 | SV-301 | approve | none | 2025-12-18 | no |
| PA-880546 | MB-550176 | SV-601 | not-required | none | 2025-12-29 | no |
| PA-880547 | MB-550113 | SV-402 | deny | P-06 | 2025-11-03 | yes |
| PA-880548 | MB-550123 | SV-701 | deny | P-05 | 2025-11-12 | no |
| PA-880549 | MB-550240 | SV-501 | approve | none | 2025-10-05 | yes |
| PA-880550 | MB-550028 | SV-102 | approve | none | 2025-10-28 | no |
| PA-880551 | MB-550319 | SV-402 | approve | none | 2025-11-28 | no |
| PA-880552 | MB-550240 | SV-501 | deny | P-06 | 2025-12-22 | no |
| PA-880553 | MB-550274 | SV-701 | approve | none | 2025-11-15 | yes |
| PA-880554 | MB-550006 | SV-201 | approve | none | 2025-10-25 | yes |
| PA-880555 | MB-550021 | SV-102 | deny | P-04 | 2025-12-10 | no |
| PA-880556 | MB-550125 | SV-101 | deny | P-03 | 2025-11-21 | no |
| PA-880557 | MB-550004 | SV-501 | deny | P-06 | 2025-11-13 | no |
| PA-880558 | MB-550046 | SV-501 | approve | none | 2025-12-12 | yes |
| PA-880559 | MB-550024 | SV-102 | deny | P-03 | 2025-10-18 | yes |
| PA-880560 | MB-550175 | SV-602 | not-required | none | 2025-11-25 | no |
| PA-880561 | MB-550127 | SV-201 | deny | P-02 | 2025-10-20 | no |
| PA-880562 | MB-550248 | SV-101 | deny | P-01;P-03 | 2025-12-12 | no |
| PA-880563 | MB-550033 | SV-601 | not-required | none | 2025-11-22 | no |
| PA-880564 | MB-550084 | SV-102 | deny | P-02;P-03 | 2025-12-25 | no |
| PA-880565 | MB-550134 | SV-602 | not-required | none | 2025-12-19 | no |
| PA-880566 | MB-550139 | SV-402 | approve | none | 2025-11-06 | no |
| PA-880567 | MB-550296 | SV-701 | deny | P-06 | 2025-12-25 | no |
| PA-880568 | MB-550271 | SV-201 | deny | P-01;P-02 | 2025-12-25 | no |
| PA-880569 | MB-550189 | SV-601 | not-required | none | 2025-12-06 | no |
| PA-880570 | MB-550049 | SV-101 | approve | none | 2025-11-27 | yes |
| PA-880571 | MB-550243 | SV-101 | approve | none | 2025-11-30 | no |
| PA-880572 | MB-550146 | SV-602 | not-required | none | 2026-01-03 | no |
| PA-880573 | MB-550265 | SV-401 | pend | P-04;P-05;P-07 | 2025-10-27 | no |
| PA-880574 | MB-550138 | SV-401 | approve | none | 2025-11-09 | no |
| PA-880575 | MB-550267 | SV-201 | approve | none | 2025-12-29 | no |
| PA-880576 | MB-550082 | SV-201 | approve | none | 2025-12-09 | yes |
| PA-880577 | MB-550081 | SV-701 | deny | P-02 | 2025-12-13 | no |
| PA-880578 | MB-550248 | SV-301 | deny | P-01 | 2025-10-28 | no |
| PA-880579 | MB-550245 | SV-602 | not-required | none | 2025-12-12 | no |
| PA-880580 | MB-550093 | SV-501 | approve | none | 2025-11-01 | no |
| PA-880581 | MB-550312 | SV-401 | deny | P-06 | 2025-11-03 | no |
| PA-880582 | MB-550201 | SV-402 | approve | none | 2025-11-23 | no |
| PA-880583 | MB-550181 | SV-402 | approve | none | 2025-10-21 | no |
| PA-880584 | MB-550244 | SV-701 | approve | none | 2025-12-01 | no |
| PA-880585 | MB-550278 | SV-402 | deny | P-03;P-06 | 2025-11-01 | yes |
| PA-880586 | MB-550093 | SV-401 | deny | P-06 | 2025-12-08 | yes |
| PA-880587 | MB-550239 | SV-402 | approve | none | 2025-12-11 | no |
| PA-880588 | MB-550170 | SV-401 | deny | P-03;P-04;P-05 | 2025-10-27 | no |
| PA-880589 | MB-550291 | SV-201 | approve | none | 2025-10-25 | no |
| PA-880590 | MB-550275 | SV-501 | deny | P-06 | 2025-12-21 | no |
| PA-880591 | MB-550290 | SV-402 | deny | P-06 | 2026-01-01 | no |
| PA-880592 | MB-550124 | SV-102 | deny | P-02;P-05 | 2025-10-15 | no |
| PA-880593 | MB-550063 | SV-701 | approve | none | 2026-01-01 | no |
| PA-880594 | MB-550317 | SV-101 | deny | P-03 | 2025-10-15 | no |
| PA-880595 | MB-550309 | SV-201 | approve | none | 2025-11-10 | no |
| PA-880596 | MB-550024 | SV-301 | pend | P-06;P-07 | 2025-10-05 | yes |
| PA-880597 | MB-550064 | SV-401 | deny | P-03;P-06 | 2025-11-14 | no |
| PA-880598 | MB-550117 | SV-701 | deny | P-06 | 2026-01-02 | no |
| PA-880599 | MB-550099 | SV-101 | approve | none | 2025-10-21 | no |
| PA-880600 | MB-550169 | SV-701 | pend | P-05;P-06;P-07 | 2025-11-28 | no |

## Changes between PULL 1 and PULL 2

no change: matched by request_id, new 0, gone 0, changed 0; pull 1 rows 600, pull 2 rows 600 (= 600 + 0 - 0).

PULL 2 counts: approve 228, deny 243, pend 27, not-required 102; late urgent 38, standard 109.

## PROOF

Platform record (progress notes, Synmerco server time recordedAt):

- 2026-12-11 21:27:07.754228+00 UTC: PULL 1: prior-auth-pull1.csv rows=600 (plus header) sha256=ed3ef088f00e43acb1dcf51c0663fd87bcbb8ded28a15fbd1b435b69114eb21f. Source time (HTTP Date header): Date: Fri, 11 Dec 2026 21:26:19 GMT. Reques...
- 2026-12-12 21:32:14.694452+00 UTC: PULL 2: prior-auth-pull2.csv rows=600 (plus header) sha256=ed3ef088f00e43acb1dcf51c0663fd87bcbb8ded28a15fbd1b435b69114eb21f. Source time (HTTP Date header): Date: Sat, 12 Dec 2026 21:32:13 GMT. Reques...

### Pull 1 requests

| # | UTC time | Request | HTTP | Date header (source time) | bytes | SHA-256 of body |
|---|---|---|---|---|---|---|
| 1 | 2026-12-11T21:26:19Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/README.md | 200 | Fri, 11 Dec 2026 21:26:19 GMT | 1187 | `b19e5d6e6aad893b7ab42480d2ef0265ce201af9a469c2a84e7c028d48e0ede7` |
| 2 | 2026-12-11T21:26:19Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/services.csv | 200 | Fri, 11 Dec 2026 21:26:19 GMT | 639 | `4996ff93229cd00a63f729ee669b4dbea4b3e41ddc6aa97adcbbcb242c895c36` |
| 3 | 2026-12-11T21:26:19Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/members.csv | 200 | Fri, 11 Dec 2026 21:26:19 GMT | 7428 | `27f2e4bce511e278ccaa5c5cc8782a5415a84d5a7a1c12546309137571c3146f` |
| 4 | 2026-12-11T21:26:19Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/providers.csv | 200 | Fri, 11 Dec 2026 21:26:19 GMT | 451 | `cad871325f366303a1c7bbc062e6bd3ca45d719ecb1f7bc6c07a6e4f025b6e37` |
| 5 | 2026-12-11T21:26:19Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/prior-services.csv | 200 | Fri, 11 Dec 2026 21:26:19 GMT | 1858 | `f1c0e0d6200382c0a0b788b2c6614c03f97046e1409fecb1778df5dddee4ae68` |
| 6 | 2026-12-11T21:26:19Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/requests.csv | 200 | Fri, 11 Dec 2026 21:26:19 GMT | 50650 | `16e20577820cd0cadf4996890f1e31cf64272f3b5185c52ef1b081e0314c2a94` |
| 7 | 2026-12-11T21:26:19Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/review-criteria.md | 200 | Fri, 11 Dec 2026 21:26:19 GMT | 2213 | `fbdfcbe6f1d142f39637e8979007be389b4a60eb9bb92587661eaef07ae43da7` |

Response header excerpt, pull 1, requests.csv:

```
HTTP 200
Date: Fri, 11 Dec 2026 21:26:19 GMT
Content-Type: text/csv; charset=UTF-8
etag: W/"c5da-1a266dec060"
last-modified: Fri, 11 Dec 2026 20:50:04 GMT
```

Pull 1 source time (HTTP Date header): Date: Fri, 11 Dec 2026 21:26:19 GMT

### Pull 2 requests

| # | UTC time | Request | HTTP | Date header (source time) | bytes | SHA-256 of body |
|---|---|---|---|---|---|---|
| 1 | 2026-12-12T21:32:13Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/README.md | 200 | Sat, 12 Dec 2026 21:32:13 GMT | 1187 | `b19e5d6e6aad893b7ab42480d2ef0265ce201af9a469c2a84e7c028d48e0ede7` |
| 2 | 2026-12-12T21:32:13Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/services.csv | 200 | Sat, 12 Dec 2026 21:32:13 GMT | 639 | `4996ff93229cd00a63f729ee669b4dbea4b3e41ddc6aa97adcbbcb242c895c36` |
| 3 | 2026-12-12T21:32:13Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/members.csv | 200 | Sat, 12 Dec 2026 21:32:13 GMT | 7428 | `27f2e4bce511e278ccaa5c5cc8782a5415a84d5a7a1c12546309137571c3146f` |
| 4 | 2026-12-12T21:32:13Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/providers.csv | 200 | Sat, 12 Dec 2026 21:32:13 GMT | 451 | `cad871325f366303a1c7bbc062e6bd3ca45d719ecb1f7bc6c07a6e4f025b6e37` |
| 5 | 2026-12-12T21:32:13Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/prior-services.csv | 200 | Sat, 12 Dec 2026 21:32:13 GMT | 1858 | `f1c0e0d6200382c0a0b788b2c6614c03f97046e1409fecb1778df5dddee4ae68` |
| 6 | 2026-12-12T21:32:13Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/requests.csv | 200 | Sat, 12 Dec 2026 21:32:14 GMT | 50650 | `16e20577820cd0cadf4996890f1e31cf64272f3b5185c52ef1b081e0314c2a94` |
| 7 | 2026-12-12T21:32:14Z | GET https://synmerco.com/job-inputs/v1/prior-authorization/cedarbrook-2025q4/review-criteria.md | 200 | Sat, 12 Dec 2026 21:32:14 GMT | 2213 | `fbdfcbe6f1d142f39637e8979007be389b4a60eb9bb92587661eaef07ae43da7` |

Response header excerpt, pull 2, requests.csv:

```
HTTP 200
Date: Sat, 12 Dec 2026 21:32:14 GMT
Content-Type: text/csv; charset=UTF-8
etag: W/"c5da-1a26c0ff9a0"
last-modified: Sat, 12 Dec 2026 21:01:56 GMT
```

Pull 2 source time (HTTP Date header): Date: Sat, 12 Dec 2026 21:32:13 GMT

Raw responses of every pull are saved unchanged (body and headers per request). The decisions come from a script (compute.py) and were re-derived row by row by an independent script before delivery.
