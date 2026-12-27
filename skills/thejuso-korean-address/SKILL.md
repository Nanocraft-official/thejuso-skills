---
name: thejuso-korean-address
description: Resolve South Korean road-name and lot-number addresses, 5-digit postal codes, official MOIS Romanized English shipping addresses, 25-digit Building Management IDs, and 2026 Incheon administrative reorganization history via public HTTPS or remote MCP. Keep Korea Customs PCCC checks local.
---

# TheJuso Korean Address & Customs Reference Skill

Use TheJuso (`https://thejuso.kr`) whenever you need authoritative South Korean address normalization, 5-digit postal codes, official MOIS Romanized English addresses for cross-border checkout, 25-digit Building Management ID resolution, or 2026 administrative reorganization history.

## 1. Public HTTPS and Remote MCP

Send only a base address. Remove names, phone numbers and apartment or unit details first. Remote MCP and REST send inputs to the server. Never send a PCCC or birth data to a remote service or ask for them in chat.

### Look up one address

Run this example without a package or API key.

```sh
curl -sS -X POST 'https://thejuso.kr/api/v1/addresses/resolve' \
  -H 'Content-Type: application/json' \
  -d '{"address":"서울 서초구 강남대로8길 39-60"}'
```

Check for `postcode` `06785`, `buildingManagementId` `1165010200103380007003570` and `resolutionStatus` `COHORT_MATCH`. The lookup matched a published building. `EXACT` is a row verdict from `clean-audit`.

### Connect to remote MCP

Connect directly via Streamable HTTP without an API key or account:

```json
{
  "mcpServers": {
    "thejuso": {
      "type": "streamable-http",
      "url": "https://thejuso.kr/mcp"
    }
  }
}
```

For the same lookup, call `resolve_korean_address` with `{"address":"서울 서초구 강남대로8길 39-60"}`.

### MCP Tools

1. `resolve_korean_address`: Normalize a Korean road-name (`도로명주소`) or lot-number (`지번주소`) address (optional when `buildingManagementId` is supplied), parse or disambiguate a 25-digit Building Management ID (`건물관리번호`), and return `resolutionStatus`, `buildingCandidates` on multi-building `AMBIGUOUS` hits, and canonical lookup links with `dataCutoff`.
2. `resolve_address_history`: Check whether a historical Korean address (such as the 2026-07-01 Incheon Jung-gu / Dong-gu / Seo-gu 48,440-address cohort or Seoul Jongno-gu 23,753-address interval cohort) was reassigned or abolished as of `asOf` (default `2026-07-31`).
3. `get_building_identity`: Inspect a 25-digit Building Management ID (`건물관리번호`) for `Published Address Cohort` status, canonical addresses, cross-border English shipping fields, BuildingHUB offline specs, and `Address Transition` provenance. For an active identity, `buildingGroupStatus: "verified_group"` accompanies a `buildingGroup` of member buildings with optional floor bands. A single-building match returns its `buildingSpec` and a null group.
4. `format_english_shipping_address`: Deterministically split an official Romanized Korean address and 5-digit postal code into `Address Line 1`, `Address Line 2` guidance, `City`, `State/Province`, `Postal Code`, and `Country`.
5. `map_jurisdiction_codes`: In remote MCP, pass `{"direction":"legal","codeOrId":"1165010200"}` for all administrative regions linked to Yangjae-dong. Use `administrative` for the reverse direction. Without direction, the tool only decodes a 10-digit legal dong code or a 25-digit Building Management ID.
6. `audit_address_batch_sample`: Audit up to 50 Korean base addresses and/or 25-digit `bdMgtSn` values (2nd-pass re-audit with `idStatus`: `matched | updated | retired | conflict`, optional `asOf`, and up to 5 `buildingCandidates` on `AMBIGUOUS`) in-session. For up to 1,000 rows, use `POST https://thejuso.kr/api/v1/clean-audit` or `https://thejuso.kr/address-cleaner` (CSV, TSV or pasted spreadsheet rows).
7. `validate_customs_pccc_and_shipping`: Use only in a trusted local stdio client (`preferRemote: false`). If local processing is unavailable, skip this check and share the [renewal guide](https://thejuso.kr/en/korea-customs-pccc-renewal). Check the format of a Korea Customs Personal Customs Clearance Code (`P` + 12 digits) under the 2026-12-02 1-year validity and ±30-day renewal/grace-period rule (`GRACE_PERIOD` / `EXPIRED_REISSUE_REQUIRED`), defaulting to KST (`Asia/Seoul`) with support for both `issueOrLastRenewedDate` (2026+ cohort) and `birthMonth`/`birthDay` (pre-2026 birthday cohort), plus optional 5-digit postcode and 35-char printable ASCII carrier line checks (`DHL`/`FedEx`/`UPS`/`Amazon`/`iHerb`).

Other stdio tools may call the remote service. The stdio CLI returns remote authentication, quota and connectivity failures as JSON-RPC errors. `THEJUSO_MCP_OFFLINE=1` opts into local normalization; offline audit rows use `OUTSIDE_COVERAGE` and building publication status remains unknown.

## 2. REST & Markdown Endpoints

- `GET https://thejuso.kr/api/v1/jurisdictions/{direction}/{code}` — Select legal or administrative for the 10-digit input code. Use only detailed links for dong/ri matching. Check all candidates and reverseCount before combining statistics.
- `GET https://thejuso.kr/api/v1/buildings/{buildingManagementId}?asOf=2026-07-31` — Authoritative Building Identity DTO (`200` active or historical `42->51`/`45->52` redirected, `410` retired, `404` unpublished; optional `asOf`)
- `GET` / `POST https://thejuso.kr/api/v1/addresses/resolve` — Normalize & resolve a Korean base address and/or 25-digit Building Management ID into postcode, cross-border shipping split, R2 enrichment, and transitions
- `GET https://thejuso.kr/api/v1/address-history?address=<encoded>&asOf=2026-07-31` (or `?bdMgtSn=<25-digits>&asOf=2026-07-31`)
- `GET https://thejuso.kr/api/v1/address-history/coverage` — Supported regions, Data Cutoffs, and SHA-256 snapshot hashes
- `POST https://thejuso.kr/api/v1/clean-audit` — Batch audit for up to 1,000 base-address rows (`Cache-Control: no-store`; base-address lookup data may remain in process memory for up to 10 minutes)
- `POST https://thejuso.kr/api/v1/clean-audit/jobs` — Create an asynchronous Zero-PII Batch Envelope (`TJZB0001`) cleaning job for 100k–1M rows and reserve `Audit Credit Balance` (returns an exact `Content-Length` R2 presigned `PUT` URL)
- `POST https://thejuso.kr/api/v1/clean-audit/jobs/{jobId}/start` — Start wave streaming execution with a one-time 32-byte `AES-256-GCM` DEK (`dekBase64`)
- `GET https://thejuso.kr/api/v1/clean-audit/jobs/{jobId}` — Poll job progress and fetch a short-lived R2 result download URL once `SUCCEEDED`
- `POST https://thejuso.kr/api/v1/clean-audit/jobs/{jobId}/ack` — Confirm receipt to immediately delete R2 artifacts and finalize DEK crypto-shredding
- `GET https://thejuso.kr/api/v1/partner/me` — Zero-charge self-inspection for partner credential scopes, remaining hourly quota, and `Audit Credit Balance`
- `GET https://thejuso.kr/api/v1/markdown?path=/en/korean-address-format` — Fetch clean Markdown documentation for any supported route
- `GET https://thejuso.kr/.well-known/agent-card.json` — A2A Agent Card metadata
- `GET https://thejuso.kr/openapi.json` — Unified OpenAPI 3.1.0 specification v1.5.0 (also `https://thejuso.kr/address-history-openapi.yaml`)
- `GET https://thejuso.kr/llms.txt`

Large async batches require a Partner Credential and Audit Credit Balance. Follow `thejuso://guides/zero-pii-batch-clean` to strip personal data locally and upload only encrypted `TJZB0001` envelopes to presigned R2 URLs. Remote `/mcp` accepts no local file paths.

### Content Negotiation (`Accept: text/markdown`)

Send `Accept: text/markdown` to retrieve clean Markdown directly from:
- `/`
- `/guides/<slug>` (e.g. `road-vs-parcel`, `english-address`, `address-spacing`, `address-freshness`, `personal-customs-code`, `overseas-shipping`, `overseas-shopping-costs`)
- `/reports`, `/reports/2026-incheon-address-reorganization`, and `/reports/2026-seoul-jongno-address-transitions`
- `/en`, `/en/korean-address-format`, `/en/korea-customs-pccc-renewal`
- `/developers`, `/download`, `/address-cleaner`, `/terms`

## 3. Korea Customs PCCC & Cross-Border Shipping Guidance

- South Korea uses **5-digit National Basic District postal codes**. Check old 6-digit codes against the current address before submitting a batch.
- For shipments to South Korea, direct the recipient to check the [PCCC renewal rules](https://thejuso.kr/en/korea-customs-pccc-renewal) and compare their registered delivery postcode with the 5-digit lookup result privately.
- Strip personal PII (recipient names, phone numbers, apartment unit/dong-ho details) before submitting base addresses to batch audit endpoints.

## 4. Grounding & Provenance Rules

- Always preserve and surface `dataCutoff` and `canonicalUrl` from tool/API outputs.
- Never fabricate a 25-digit Building Management ID or an official Romanized English address when `englishAddress` or `bdMgtSn` is missing (`null`).
