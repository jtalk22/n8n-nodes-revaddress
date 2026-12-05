# Changelog

## Unreleased

- Docs: Validate describes both answers the API gives: Census-based standardization on a free key, and USPS delivery-point verification (Addresses API 3.3.1 enhanced: ZIP+4, DPV confirmation, vacant, no-stat and reason, throwback, no door delivery, PO Box only ZIP, CMRA, LACSLink, SuiteLink) on a paid plan with purchased credits. The node's requests are unchanged.

## 0.1.0

- Initial release.
- Address resource: Validate (Census-based standardization, not USPS-verified), Districts (current and 2026 congressional lines, state legislative, county, place, school district), Profile (nine federal datasets with provenance).
- RevAddress API credential: `X-API-Key` header, `X-RevAddress-Surface: n8n` attribution header, zero-credit key test against `/api/my/usage`.
