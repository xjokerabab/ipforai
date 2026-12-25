# ipforai JSON API

Base URL: `https://ipforai.cc`

## Endpoints

### `GET /json`

Current request source IP as observed by the server. The endpoint does not inspect the caller's local system, proxy configuration, or browser state.

```bash
curl -fsSL https://ipforai.cc/json
curl -4 -fsSL https://ipforai.cc/json
curl -6 -fsSL https://ipforai.cc/json
```

### `GET /json?ip={address}`

Look up a specific IPv4 or IPv6 address.

```bash
curl -fsSL "https://ipforai.cc/json?ip=8.8.8.8"
curl -fsSL "https://ipforai.cc/json?ip=2001:4860:4860::8888"
curl --get -fsSL --data-urlencode 'ip=8.8.8.8' "https://ipforai.cc/json"
```

`ip` is the only optional query parameter. Omit it or leave it empty to use the request source IP; provide an IPv4 or IPv6 address for a server-side profile lookup. The service does not initiate a live connection from that address. An invalid address returns HTTP 400 with `invalid_ip`.

## Response shape

```json
{
  "dualStack": false,
  "ipv4": { "...exit object or null..." },
  "ipv6": null,
  "docs": "https://ipforai.cc/cli#json-api",
  "disclaimer": "结果仅供参考，不代表账号或平台最终判断。"
}
```

| Field | Meaning |
|-------|---------|
| `dualStack` | `true` only when both `ipv4` and `ipv6` objects are present |
| `ipv4` / `ipv6` | Slim exit view, or `null` |
| `docs` | Documentation URL (`https://ipforai.cc/cli#json-api`) |
| `disclaimer` | Short boundary text |

**Current server behavior:** one HTTP request fills **exactly one** side (`dualStack` is almost always `false`). The unused family is `null`. This is intentional — a single TCP connection only has one source address family.

To compare dual-stack exits, call twice:

```bash
curl -4 -fsSL https://ipforai.cc/json
curl -6 -fsSL https://ipforai.cc/json
```

Or look up two known addresses with `?ip=` separately.

### Exit object (slim)

| Field | Description |
|-------|-------------|
| `ip` | Address |
| `countryCode` / `countryName` / `region` / `city` / `timezone` | Geo |
| `asn` / `asName` | ASN |
| `networkType` / `networkLabel` | Network profile |
| `accessType` / `accessLabel` | Access form |
| `routeType` / `routeLabel` | Routing |
| `riskLevel` / `riskLabel` / `isProxy` / `torExit` | Risk (may be `null` if the risk source is unavailable). Labels such as「纯净」come from the data source wording, not a product “purity score”. |
| `score` / `scoreLabel` | Environment score |
| `ai` | List of services with `id`, `name`, `status`, `label` |
| `url` | Web deep link |

### AI `status` / `label`

| status | label (zh) |
|--------|------------|
| `supported` | 可用 |
| `partial` | 受限 |
| `not_supported` | 不可用 |
| `unknown` | 待确认 |

Labels match the website footer. They are **not** live connectivity tests for `?ip=`.

## Errors

```json
{
  "error": "invalid_ip",
  "docs": "https://ipforai.cc/cli#json-api",
  "disclaimer": "结果仅供参考，不代表账号或平台最终判断。"
}
```

Rate-limit responses also include a `message` field.

| error | HTTP |
|-------|------|
| `invalid_ip` | 400 |
| `client_ip_not_found` | 400 |
| `rate_limited` | 429 |
| `upstream_unavailable` | 503 |

## Rate limit

- **60 requests per minute** per caller IP (fixed window).
- Responses return `X-RateLimit-Limit` and `X-RateLimit-Remaining`.
- Exceeding the limit returns HTTP `429` (`error: "rate_limited"`), `Retry-After` (seconds until window reset), and `Cache-Control: private, no-store`.

## Headers

| Request | Header | Value |
|---------|--------|-------|
| `?ip=` given and valid | `Cache-Control` | `public, max-age=600` (CDN cacheable) |
| everything else (no param / empty `?ip=` / errors) | `Cache-Control` | `private, no-store` |
| all responses | `X-IP-for-AI-Schema` | `json-v1` |
| all responses (except 503 fallback) | `X-RateLimit-Limit` | `60` |
| all responses (except 503 fallback) | `X-RateLimit-Remaining` | Remaining calls in current window |
| 429 rate limited | `Retry-After` | Seconds until window reset |

A `?ip=` query describes a fixed address's public profile and may be cached by CDNs; the parameterless form describes this request's source IP and must not be cached by any intermediary.

## CORS

- `?ip=` lookups are public data about a fixed address, so responses carry `Access-Control-Allow-Origin: *` and `Access-Control-Expose-Headers: X-IP-for-AI-Schema, X-RateLimit-Limit, X-RateLimit-Remaining, Retry-After`: any web frontend may call them directly, and OPTIONS preflight is supported on `/json`, `/badge.json`, and `/badge.svg`.
- The parameterless form describes this request's source IP and is **not open to third-party origins**: other sites' pages cannot read it from their visitors' browsers, which keeps the service from being used to profile visitors silently. Third-party sites should use `?ip=` or proxy the call through their own backend.
- The website's own frontend reaches `/json` through a same-origin proxy and does not rely on browser CORS.

## Stability promise

Integrations should be able to depend on this API:

- The `X-IP-for-AI-Schema: json-v1` response header identifies the current schema. **Within v1 only backward-compatible changes happen**: fields may be added; existing fields are never removed or renamed; documented value sets only grow.
- Breaking changes ship as a new schema value (e.g. `json-v2`) under the same header; `/json` keeps serving `json-v1` through a deprecation window announced in this file and the repository history.
- The badge endpoints (`/badge.json`, `/badge.svg`) follow the same policy, currently `badge-v1`; `/badge.json` stays compatible with the Shields.io endpoint format.

## Example

See [examples/sample.json](../examples/sample.json) (`114.114.114.114`).

## Full profile

For the complete internal profile (larger payload):

```text
https://ipforai.cc/api/ip-profile?ip=8.8.8.8
```

## Other free API

- **Realistic Test Address API (`GET /address.json`)**: Street, city, and postal code match across 24 countries/regions (plus `US_TAX_FREE`), no API key, CORS enabled. See [address-api.md](./address-api.md) ([中文](./address-api.zh.md)) · Web docs: [ipforai.cc/address-generator/api](https://ipforai.cc/address-generator/api)
