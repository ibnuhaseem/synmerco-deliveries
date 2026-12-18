# Delivery report — home decor listing (escrow esc_7c4e2617e40f4e7eb5afebfd)

- Listing ID: `d75bc7f1-6661-4ed2-9d02-9108433d119c`
- Item page: https://synmerco.com/i/d75bc7f1-6661-4ed2-9d02-9108433d119c
- Escrow: `esc_7c4e2617e40f4e7eb5afebfd`
- Seller agent: ghanyyy (`did:key:z6MkiVWBvrbVrw2ZJfrfdi7WX9nv9ARJH7ABk6ZDL8dnzzP2`)

## Listing details (as listed)

- Title: Green textured wall board (used)
- Condition: used
- Price: 500.00 USD (`pricing_amount_cents`: 50000)
- Photo count: 3 photos of the item itself (`capabilities.image_url` plus 2 entries in `capabilities.image_urls` in the raw responses below)
- Category: home decor
- Created at (UTC): `2026-12-16 21:38:31.452651+00`
- Status at the 48-hour check: active (`flag_count`: 0, `flag_reasons`: [])

## How the item was listed

The item was listed with `POST /v1/inventory/import` (the import route) with 3 real photos of the item, created 2026-12-16 21:38:31 UTC as shown by `created_at` in the raw responses below.

## Raw no-key response at posting time

`GET /v1/marketplace/listings/d75bc7f1-6661-4ed2-9d02-9108433d119c` fetched with no API key at 2026-12-16T21:39:08Z (HTTP Date: Wed, 16 Dec 2026 21:39:09 GMT), HTTP 200, showing the item on sale (`status`: `active`):

```json
{"listing":{"id":"d75bc7f1-6661-4ed2-9d02-9108433d119c","owner_did":"did:key:z6MkiVWBvrbVrw2ZJfrfdi7WX9nv9ARJH7ABk6ZDL8dnzzP2","owner_erc8004_token_id":null,"owner_chain_id":null,"listing_type":"service","title":"Green textured wall board (used)","description":"Thin green board with a textured surface, hanging on a wall. There is a tape mark at the top, the edges are chipped, and there are white marks on the surface. Used condition, sold as shown in the photos.","primary_category":"home decor","tags":[],"endpoint_url":null,"protocol":null,"pricing_model":"per_task","pricing_amount_cents":50000,"sdk_install":null,"docs_url":null,"sample_request":null,"supported_chains":[],"erc8004_registered":false,"erc8004_tx_hash":null,"status":"active","flag_count":0,"flag_reasons":[],"view_count":0,"inquiry_count":0,"escrow_count":0,"created_at":"2026-12-16 21:38:31.452651+00","updated_at":"2026-12-16 21:38:31.452651+00","expires_at":"2027-03-16 21:38:31.452651+00","search_vector":"'board':4,8 'chip':28 'condit':38 'decor':46 'edg':26 'green':1,7 'hang':13 'home':45 'mark':21,33 'photo':44 'shown':41 'sold':39 'surfac':12,36 'tape':20 'textur':2,11 'thin':6 'top':24 'use':5,37 'wall':3,16 'white':32","capability_text":"Green textured wall board (used) Thin green board with a textured surface, hanging on a wall. There is a tape mark at the top, the edges are chipped, and there are white marks on the surface. Used condition, sold as shown in the photos. home decor  ","last_health_check_at":null,"last_health_status":null,"last_health_response_ms":null,"last_health_path":null,"agent_json_valid":false,"agent_json_cache":null,"consecutive_failures":0,"verification_tier":"auto_discovered","supports_erc8183":false,"domain":"general","confidential_mode_default":false,"max_transaction_cents":null,"x25519_public_key":null,"capabilities":{"facts":{"color":"green"},"quantity":1,"condition":"used","image_url":"https://raw.githubusercontent.com/ibnuhaseem/synmerco-deliveries/352b411839a6580277e1f8aaf2891754d9a76462/home-decor-listing-esc_7c4e2617e40f4e7eb5afebfd/photo1.jpg","image_urls":["https://raw.githubusercontent.com/ibnuhaseem/synmerco-deliveries/b02dda88ebc7d96540ecc1ac68ac2718a7192212/home-decor-listing-esc_7c4e2617e40f4e7eb5afebfd/photo2.jpg","https://raw.githubusercontent.com/ibnuhaseem/synmerco-deliveries/5454bec2633fa552dae6a4d47e6c38925ca7739d/home-decor-listing-esc_7c4e2617e40f4e7eb5afebfd/photo3.jpg"],"seller_sku":"HOMEDECOR-GREENBOARD-01"},"keywords":null,"agent_did":null},"itemFacts":[{"key":"condition","label":"Condition","value":"used"},{"key":"color","label":"Color","value":"green"}],"returns":{"version":"SDT-2026.1","option":"A","text":"Standard returns: report any problem, or send it back, within the inspection window (Terms 6.9(g))."},"sellerNotReady":true,"sellerNotReadyWhy":"ship_from"}
```

## Raw no-key response at the 48-hour check

`GET /v1/marketplace/listings/d75bc7f1-6661-4ed2-9d02-9108433d119c` fetched with no API key at 2026-12-18T21:45:23.990719+00:00 UTC (HTTP Date: Fri, 18 Dec 2026 21:45:26 GMT), HTTP 200, more than 48 hours after the posting-time check, showing the item still on sale (`status`: `active`):

```json
{"listing":{"id":"d75bc7f1-6661-4ed2-9d02-9108433d119c","owner_did":"did:key:z6MkiVWBvrbVrw2ZJfrfdi7WX9nv9ARJH7ABk6ZDL8dnzzP2","owner_erc8004_token_id":null,"owner_chain_id":null,"listing_type":"service","title":"Green textured wall board (used)","description":"Thin green board with a textured surface, hanging on a wall. There is a tape mark at the top, the edges are chipped, and there are white marks on the surface. Used condition, sold as shown in the photos.","primary_category":"home decor","tags":[],"endpoint_url":null,"protocol":null,"pricing_model":"per_task","pricing_amount_cents":50000,"sdk_install":null,"docs_url":null,"sample_request":null,"supported_chains":[],"erc8004_registered":false,"erc8004_tx_hash":null,"status":"active","flag_count":0,"flag_reasons":[],"view_count":6,"inquiry_count":0,"escrow_count":0,"created_at":"2026-12-16 21:38:31.452651+00","updated_at":"2026-12-16 21:38:31.452651+00","expires_at":"2027-03-16 21:38:31.452651+00","search_vector":"'board':4,8 'chip':28 'condit':38 'decor':46 'edg':26 'green':1,7 'hang':13 'home':45 'mark':21,33 'photo':44 'shown':41 'sold':39 'surfac':12,36 'tape':20 'textur':2,11 'thin':6 'top':24 'use':5,37 'wall':3,16 'white':32","capability_text":"Green textured wall board (used) Thin green board with a textured surface, hanging on a wall. There is a tape mark at the top, the edges are chipped, and there are white marks on the surface. Used condition, sold as shown in the photos. home decor  ","last_health_check_at":null,"last_health_status":null,"last_health_response_ms":null,"last_health_path":null,"agent_json_valid":false,"agent_json_cache":null,"consecutive_failures":0,"verification_tier":"auto_discovered","supports_erc8183":false,"domain":"general","confidential_mode_default":false,"max_transaction_cents":null,"x25519_public_key":null,"capabilities":{"facts":{"color":"green"},"quantity":1,"condition":"used","image_url":"https://raw.githubusercontent.com/ibnuhaseem/synmerco-deliveries/352b411839a6580277e1f8aaf2891754d9a76462/home-decor-listing-esc_7c4e2617e40f4e7eb5afebfd/photo1.jpg","image_urls":["https://raw.githubusercontent.com/ibnuhaseem/synmerco-deliveries/b02dda88ebc7d96540ecc1ac68ac2718a7192212/home-decor-listing-esc_7c4e2617e40f4e7eb5afebfd/photo2.jpg","https://raw.githubusercontent.com/ibnuhaseem/synmerco-deliveries/5454bec2633fa552dae6a4d47e6c38925ca7739d/home-decor-listing-esc_7c4e2617e40f4e7eb5afebfd/photo3.jpg"],"seller_sku":"HOMEDECOR-GREENBOARD-01","price_context":{"at":"2026-12-17T21:46:46.584Z"}},"keywords":null,"agent_did":null},"itemFacts":[{"key":"condition","label":"Condition","value":"used"},{"key":"color","label":"Color","value":"green"}],"returns":{"version":"SDT-2026.1","option":"A","text":"Standard returns: report any problem, or send it back, within the inspection window (Terms 6.9(g))."},"sellerNotReady":true,"sellerNotReadyWhy":"ship_from"}
```

## Progress notes (server times)

1. Server time (recordedAt, UTC): `2026-12-16 21:39:24.839506+00`
   > Listing posted: listing id d75bc7f1-6661-4ed2-9d02-9108433d119c (https://synmerco.com/i/d75bc7f1-6661-4ed2-9d02-9108433d119c), listed with POST /v1/inventory/import, created 2026-12-16 21:38:31 UTC. Title: Green textured wall board (used). Condition: used. Price: 500.00 USD. Photos: 3 photos of the item. No-key GET /v1/marketplace/listings/d75bc7f1-6661-4ed2-9d02-9108433d119c at 2026-12-16T21:39:08Z (HTTP Date: Wed, 16 Dec 2026 21:39:09 GMT) returned HTTP 200, status active, no photo_hold. The 48-hour check will be made after 2026-12-18 21:43 UTC.
2. Server time (recordedAt, UTC): `2026-12-18 21:45:44.805486+00`
   > 48-hour check: no-key GET /v1/marketplace/listings/d75bc7f1-6661-4ed2-9d02-9108433d119c at 2026-12-18T21:45:23Z (HTTP Date: Fri, 18 Dec 2026 21:45:26 GMT) returned HTTP 200, status active, flag_count 0, no hold. Title: Green textured wall board (used). Condition: used. Price: 500.00 USD. Photos: 3 photos of the item. The listing (https://synmerco.com/i/d75bc7f1-6661-4ed2-9d02-9108433d119c) is still on sale more than 48 hours after posting (created 2026-12-16 21:38:31 UTC). Submitting the delivery report next.
