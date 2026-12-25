# ipforai Realistic Test Address API

Base URL: `https://ipforai.cc`

Web docs (Chinese): [ipforai.cc/address-generator/api](https://ipforai.cc/address-generator/api) · 中文版：[address-api.zh.md](./address-api.zh.md)

> Strictly for **form validation, localization testing, QA automation, and AI agent mock test data**. Streets, cities, and postal codes come from official or open address datasets and genuinely correspond to each other; house numbers are randomly sampled within real street ranges, and names and phone numbers are randomly generated (unrelated to real residents). Do not use for fraud or impersonation.

## Quick start

```bash
# Specific country and region, 5 addresses
curl -fsSL 'https://ipforai.cc/address.json?cc=JP&region=TOKYO&count=5'

# By IP location
curl -fsSL 'https://ipforai.cc/address.json?ip=8.8.8.8'

# No params: by caller's exit IP (browser / local terminal)
curl -fsSL 'https://ipforai.cc/address.json'

# 5 US sales-tax-free states (OR / DE / MT / NH / AK)
curl -fsSL 'https://ipforai.cc/address.json?cc=US_TAX_FREE'

# English / romanized output (for JP, KR, TW, etc.)
curl -fsSL 'https://ipforai.cc/address.json?cc=JP&region=OSAKA&lang=en'

# Reproducible output with seed
curl -fsSL 'https://ipforai.cc/address.json?cc=JP&region=TOKYO&seed=42'
```

All three modes share `GET /address.json`. Priority: **`cc` > `ip` > caller IP**.

When called from a server, serverless function, or MCP server, omitting parameters resolves that server's own exit IP — pass `ip` or `cc` explicitly instead.

## Query parameters (all optional)

| Parameter | Description | Example |
|-----------|-------------|---------|
| `cc` | Country/region code; `US_TAX_FREE` targets the 5 US sales-tax-free states. Skips IP lookup | `cc=JP` |
| `region` | State/province code, ISO code, or full name (e.g. `TOKYO`, `JP-13`, `東京都`). Requires `cc`; weighted random if omitted | `region=TOKYO` |
| `ip` | Generate for the country/region where this IPv4/IPv6 is located | `ip=8.8.8.8` |
| `count` | Number of addresses, `1`–`10` (default `1`) | `count=5` |
| `lang` | `native` (default, local script) or `en` (English / romanized where supported) | `lang=en` |
| `seed` | Non-negative integer; identical `seed` + params return identical addresses | `seed=42` |

## Response shape

Full sample: [examples/address-sample.json](../examples/address-sample.json) (`cc=JP&region=TOKYO&seed=42`).

Top-level fields:

| Field | Meaning |
|-------|---------|
| `match` | How the country/region was selected (see below) |
| `count` | Number of returned addresses |
| `addresses` | Array of generated test addresses |
| `notice` | Compliance / test-data notice |
| `docs` | Documentation URL (`https://ipforai.cc/address-generator/api`) |

`match` object:

| Field | Meaning |
|-------|---------|
| `source` | `cc`, `ip`, or `auto` (caller IP) |
| `ip` / `ipCountry` | Only in `ip` / `auto` mode: resolved IP and its actual country |
| `country` / `region` / `regionName` | Selected country code, region code, and Chinese region name |
| `matched` | Whether the IP country is supported; if `false`, `fallback` indicates the substitute (currently `US`) |
| `regionMatched` | Whether the specified or IP region matched; `false` means weighted random within the country |

Each entry in `addresses`:

| Field | Description |
|-------|-------------|
| `fullName` / `firstName` / `lastName` | Random name |
| `street` | Real street name + random house number within valid range |
| `city` / `state` / `stateCode` / `postal` | Matching city, state/province, and postal code |
| `country` / `countryCode` | Country name and code |
| `phone` / `dialCode` | Random locally formatted phone number and dial code |
| `timezone` / `locale` / `currency` | Timezone, locale, and currency code |
| `fullAddress` | Locally formatted full address string |

## Supported 24 countries & regions

`US` (50 states + DC), `US_TAX_FREE` (5 sales-tax-free states alias), `CA`, `MX`, `BR`, `AU`, `NG`, `JP`, `KR`, `TW`, `HK`, `MO`, `SG`, `MY`, `VN`, `PH`, `IN`, `TR`, `GB`, `DE`, `FR`, `IT`, `CH`, `NL`, `ES`.

## Errors

Error responses are JSON containing `error`, `message`, and `docs` (plus `supported` where helpful):

| HTTP | `error` | Meaning |
|------|---------|---------|
| 400 | `unsupported_country` | `cc` not supported (`supported` lists valid codes) |
| 400 | `unsupported_region` | `region` not found in country (`supported` lists valid codes) |
| 400 | `region_requires_cc` | `region` passed without `cc` |
| 400 | `invalid_ip` / `ip_unavailable` | Invalid `ip`, or caller IP unavailable in auto mode |
| 400 | `invalid_count` / `invalid_lang` / `invalid_seed` | Invalid parameter format |
| 429 | `rate_limited` | Exceeded 30 req/min/IP; retry after `Retry-After` seconds |
| 500 | `internal_error` | Temporary server error |
| 503 | `ip_lookup_unavailable` | IP geolocation temporarily unavailable; retry or pass `cc` |

## Rate limit, headers & CORS

- No registration or API key required. Open CORS (`Access-Control-Allow-Origin: *`) with `OPTIONS` preflight support.
- **30 requests/min** per caller IP, up to **10 addresses** per request.
- The `ip` parameter is used only for the current lookup — never logged or counted in shared-device statistics.

| Header | Value |
|--------|-------|
| `X-IP-for-AI-Schema` | `address-v1` |
| `Cache-Control` | `private, no-store` |
| `X-RateLimit-Limit` | `30` |
| `X-RateLimit-Remaining` | Remaining calls in current window |
| `Retry-After` | Seconds until reset (on HTTP `429`) |
| `Access-Control-Allow-Origin` | `*` |
| `Access-Control-Expose-Headers` | `X-IP-for-AI-Schema, X-RateLimit-Limit, X-RateLimit-Remaining, Retry-After` |

## Stability promise

The `X-IP-for-AI-Schema: address-v1` header identifies the schema version. **Within v1 only backward-compatible changes happen** (fields may be added; existing fields are never removed or renamed). Breaking changes ship under a new schema version announced in this file.

## Related API

- IP & AI availability JSON API (`GET /json`): [api.md](./api.md) ([中文](./api.zh.md))
