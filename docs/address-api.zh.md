# ipforai 随机测试地址接口说明

Base URL：`https://ipforai.cc`

官网文档：[ipforai.cc/address-generator/api](https://ipforai.cc/address-generator/api) · 英文版：[address-api.md](./address-api.md)

> 仅用于**表单校验、国际化测试、QA 自动化、AI Agent Mock 测试数据**。街道、城市、邮编来自各国官方或开放地址库并彼此真实对应；门牌号在街道实际号段内随机选取，姓名与电话随机生成，与实际住户无关。请勿用于欺诈或冒用身份。

## 快速开始

```bash
# 指定国家和州省，一次 5 条
curl -fsSL 'https://ipforai.cc/address.json?cc=JP&region=TOKYO&count=5'

# 按某个 IP 所在国家和州省生成
curl -fsSL 'https://ipforai.cc/address.json?ip=8.8.8.8'

# 不传参数：按调用方出口 IP 所在地生成（浏览器 / 本机终端）
curl -fsSL 'https://ipforai.cc/address.json'

# 美国五大免税州（OR / DE / MT / NH / AK）
curl -fsSL 'https://ipforai.cc/address.json?cc=US_TAX_FREE'

# 英文 / 罗马字输出（对 JP、KR、TW 等支持切换的国家生效）
curl -fsSL 'https://ipforai.cc/address.json?cc=JP&region=OSAKA&lang=en'

# 固定 seed 复现同一组测试数据
curl -fsSL 'https://ipforai.cc/address.json?cc=JP&region=TOKYO&seed=42'
```

三种定位方式共用同一个 `GET /address.json` 接口，优先级：**`cc` > `ip` > 调用方 IP**。

在服务器、云函数或 MCP 服务里调用时，不传参数拿到的是服务器自身出口 IP；这时请显式传 `ip` 或 `cc`。

## 请求参数（全部可选）

| 参数 | 说明 | 示例 |
|------|------|------|
| `cc` | 国家/地区代码；`US_TAX_FREE` 表示美国五个免税州。传入后不再按 IP 定位 | `cc=JP` |
| `region` | 州 / 省代码、ISO 代码或完整名称（如 `TOKYO`、`JP-13`、`东京都`），需同时传 `cc`；不传则按地址量加权随机 | `region=TOKYO` |
| `ip` | 按该 IPv4 / IPv6 所在国家和州省生成 | `ip=8.8.8.8` |
| `count` | 一次返回条数，`1`–`10`，默认 `1` | `count=5` |
| `lang` | `native`（默认，当地文字）或 `en`（英文 / 罗马字，仅部分国家生效） | `lang=en` |
| `seed` | 非负整数；相同 `seed` 与参数返回相同结果，便于复现测试 | `seed=42` |

## 响应结构

完整示例见 [examples/address-sample.json](../examples/address-sample.json)（`cc=JP&region=TOKYO&seed=42`）。

顶层字段：

| 字段 | 含义 |
|------|------|
| `match` | 本次匹配信息（见下表） |
| `count` | 实际返回条数 |
| `addresses` | 测试地址数组 |
| `notice` | 合规与测试用途提示 |
| `docs` | 官网接口文档链接（`https://ipforai.cc/address-generator/api`） |

`match` 字段：

| 字段 | 含义 |
|------|------|
| `source` | `cc`（按国家）、`ip`（按传入 IP）或 `auto`（按调用方 IP） |
| `ip` / `ipCountry` | 仅 `ip`、`auto` 模式返回：用于定位的 IP 及其实际国家 |
| `country` / `region` / `regionName` | 最终生成地址用的国家、州省代码与中文名 |
| `matched` | IP 所在国家是否在支持列表内；为 `false` 时同时返回 `fallback`（目前为 `US`） |
| `regionMatched` | 是否命中指定或 IP 所在的州省；为 `false` 表示在该国按地址量随机选了一个 |

`addresses[]` 单条字段：

| 字段 | 说明 |
|------|------|
| `fullName` / `firstName` / `lastName` | 随机姓名 |
| `street` | 真实街道名 + 号段内随机门牌号 |
| `city` / `state` / `stateCode` / `postal` | 相互对应的城市、州省与真实邮编 |
| `country` / `countryCode` | 国家名称与代码 |
| `phone` / `dialCode` | 按当地格式生成的随机电话与国际区号 |
| `timezone` / `locale` / `currency` | 时区、Locale 与货币代码 |
| `fullAddress` | 按当地书写习惯拼好的完整地址 |

## 支持的 24 个国家与地区

`US`（美国，含 50 州 + DC）、`US_TAX_FREE`（美国五大免税州别名）、`CA`（加拿大）、`MX`（墨西哥）、`BR`（巴西）、`AU`（澳大利亚）、`NG`（尼日利亚）、`JP`（日本）、`KR`（韩国）、`TW`（中国台湾）、`HK`（中国香港）、`MO`（中国澳门）、`SG`（新加坡）、`MY`（马来西亚）、`VN`（越南）、`PH`（菲律宾）、`IN`（印度）、`TR`（土耳其）、`GB`（英国）、`DE`（德国）、`FR`（法国）、`IT`（意大利）、`CH`（瑞士）、`NL`（荷兰）、`ES`（西班牙）。

## 错误码

错误响应同样为 JSON，含 `error`、`message`、`docs`（部分错误额外含 `supported` 列出可用值）：

| HTTP | `error` | 说明 |
|------|---------|------|
| 400 | `unsupported_country` | `cc` 不在支持列表，`supported` 返回全部可用代码 |
| 400 | `unsupported_region` | `region` 不属于该国，`supported` 返回该国州省代码 |
| 400 | `region_requires_cc` | 传了 `region` 但没传 `cc` |
| 400 | `invalid_ip` / `ip_unavailable` | `ip` 非法，或无参模式下无法识别调用方 IP |
| 400 | `invalid_count` / `invalid_lang` / `invalid_seed` | 参数格式不对 |
| 429 | `rate_limited` | 超过每分钟 30 次，按 `Retry-After` 秒数后重试 |
| 500 | `internal_error` | 服务端临时异常 |
| 503 | `ip_lookup_unavailable` | IP 定位暂时不可用，可稍后重试或改传 `cc` |

## 限流、响应头与跨域

- 免注册、无需 Key，允许任意网页跨域调用（`Access-Control-Allow-Origin: *`，支持 `OPTIONS` 预检）。
- 每个调用方 IP 每分钟最多 **30 次**，单次最多 **10 条**。
- 传 `ip` 参数时只用于当次定位，不写日志、不计入多人共用统计。

| Header | 值 |
|--------|----|
| `X-IP-for-AI-Schema` | `address-v1` |
| `Cache-Control` | `private, no-store` |
| `X-RateLimit-Limit` | `30` |
| `X-RateLimit-Remaining` | 当前分钟剩余次数 |
| `Retry-After` | 429 时返回，建议等待秒数 |
| `Access-Control-Allow-Origin` | `*` |
| `Access-Control-Expose-Headers` | `X-IP-for-AI-Schema, X-RateLimit-Limit, X-RateLimit-Remaining, Retry-After` |

## 稳定性承诺

响应头 `X-IP-for-AI-Schema: address-v1` 标识当前 schema。**v1 之内只做向后兼容的变更**（只新增字段，不删除或改名既有字段）。破坏性变更将启用新版本号并通过本文件公告。

## 相关接口

- IP 与 AI 可用性 JSON 接口（`GET /json`）：[api.zh.md](./api.zh.md)（[英文](./api.md)）
