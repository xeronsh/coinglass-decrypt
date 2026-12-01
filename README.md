# CoinGlass Decrypt

**Docs**: [xeronsh.github.io/coinglass-decrypt](https://xeronsh.github.io/coinglass-decrypt/) · **LLM Index**: [`llms.txt`](llms.txt) / [`llms-full.txt`](llms-full.txt) · **Release**: [`v1.0.0`](https://github.com/xeronsh/coinglass-decrypt/releases/tag/v1.0.0)

> **TL;DR**: Open-source Python library (`decrypt.py`) to fetch and decrypt CoinGlass (`capi.coinglass.com`) internal API payloads using pure two-layer `AES-128-ECB` + `gzip` decryption (`v=0/1/2`). Covers **136+ verified crypto market data endpoints** (spot RSI, futures liquidations, funding rates, open interest, options, ETF flows, and Hyperliquid vaults) with **no API key and no headless browser required**.
>
> **中文简介**：纯 Python 实现的 CoinGlass 内部接口响应解密库（支持 `v=0/1/2` 双层 AES-128-ECB + gzip 解密），无需 API Key 或浏览器即可解析 136+ 加密行情接口（资金费率 funding rate、持仓量 OI、爆仓清算、RSI、ETF 流向与 Hyperliquid 等）。

CoinGlass ([coinglass.com](https://www.coinglass.com)) is a cryptocurrency derivatives and market data aggregator that encrypts its internal web API payloads with AES-128-ECB. This project documents and implements the decryption pipeline (analyzed from CoinGlass frontend webpack module 12471) as a lightweight Python module.

---

## Quick Start

```bash
pip install requests pycryptodome
python example.py
```

Or with `uv`:

```bash
uv sync
uv run python example.py
```

---

## How It Works

CoinGlass encrypts API JSON responses, while delivering the per-response decryption key inside HTTP response headers.

```text
Request   ──→  GET /api/spot/rsi/list  (headers: encryption=true, cache-ts-v2=<ms>)
                   │
Response  ──→  Headers: { user: <base64 token>, v: "1" }
                   │
                   ▼
             1. Key0 = base64(seed)[:16]        (seed depends on v: 0 / 1 / 2)
             2. AES-128-ECB decrypt(user_token, Key0) → gzip(actual_key)
             3. Gunzip → 16-char AES key
             4. AES-128-ECB decrypt(encrypted_body["data"], actual_key) → gzip(JSON)
             5. Gunzip → plain JSON
```

No authentication, cookies, session, or paid API key is required for public endpoints.

### Key Derivation (`v=0`, `v=1`, `v=2`)

The first-layer key `Key0` is derived from `base64(seed)[:16]`, where `seed` is selected by the response header `v` (see `_derive_key0` in [`decrypt.py`](decrypt.py)):

| `v` | `seed` source | Example |
|-----|---------------|---------|
| `0` | Request header `cache-ts-v2` (millisecond timestamp) | `"1700000000000"` |
| `1` | URL path (`urlparse(url).path`) — universal across 136 current endpoints | `/api/futures/home/statistics` → `L2FwaS9mdXR1cmVz` |
| `2` | Response header `time` | Server `time` header value |

**Legacy** `v=55/66/77` constants (from older webpack builds, kept in `_KEY_TABLE` for backward compatibility, **no longer returned by active endpoints**):

| `v` | Constant | `Key0` |
|-----|----------|--------|
| `55` | `170b070da9654622` | `MTcwYjA3MGRhOTY1NDYyMg==`[:16] = `MTcwYjA3MGRhOTY1` |
| `66` | `d6537d845a964081` | `ZDY1MzdkODQ1YTk2NDA4MQ==`[:16] = `ZDY1MzdkODQ1YTk2` |
| `77` | `863f08689c97435b` | `ODYzZjA4Njg5Yzk3NDM1Yg==`[:16] = `ODYzZjA4Njg5Yzk3` |

### Request Format

Every encrypted endpoint requires browser-like headers including `encryption: true` and `cache-ts-v2`:

```http
GET /api/spot/rsi/list?pageSize=500&pageNum=1
Host: capi.coinglass.com
Accept: application/json, text/plain, */*
encryption: true
language: en
cache-ts-v2: <current_time_ms>
Origin: https://www.coinglass.com
Referer: https://www.coinglass.com
User-Agent: Mozilla/5.0 (X11; Linux x86_64) Chrome/125.0.0.0 Safari/537.36
```

### Response Format

Encrypted endpoints return:

```http
HTTP/1.1 200 OK
v: 1
user: <base64_encoded_token>
encryption: true
ev: 2
content-type: application/json

{"code":"0","msg":"success","data":"<base64_encrypted_payload>"}
```

Non-encrypted endpoints return plain JSON directly (without `v` or `user` headers).

---

## API Reference

### `decrypt(encrypted_body, user_token_b64, v, url="", *, cache_ts="", time_header="")`

Low-level decryption in [`decrypt.py`](decrypt.py). Applies the two-round AES-128-ECB + gzip pipeline and returns the decoded Python `dict`. Pass `url` for `v="1"`, `cache_ts` for `v="0"`, and `time_header` for `v="2"`.

```python
from decrypt import decrypt
import requests

url = "https://capi.coinglass.com/api/spot/rsi/list"
resp = requests.get(
    url,
    params={"pageSize": 2},
    headers={"encryption": "true", "Origin": "https://www.coinglass.com", "Referer": "https://www.coinglass.com"},
)
data = decrypt(
    resp.text,
    resp.headers["user"],
    resp.headers["v"],
    url=url,
    time_header=resp.headers.get("time", ""),
)
```

### `fetch_and_decrypt(url, params=None, timeout=30)`

High-level convenience wrapper: sends a browser-like `GET` request with `encryption: true` and `cache-ts-v2` headers, automatically handles plain JSON or `v=0/1/2` encrypted responses, and returns decoded JSON.

```python
from decrypt import fetch_and_decrypt

data = fetch_and_decrypt(
    "https://capi.coinglass.com/api/spot/rsi/list",
    {"pageSize": 500, "pageNum": 1},
)
print(data["total"])  # → 413
```

---

## Available Data Categories

All **136 encrypted endpoints** verified working. Summary by category:

| Category | Count | What you get |
|----------|-------|-------------|
| **Spot** | 10 | RSI (15m/1h/4h/12h/24h) for 400+ coins, markets, info, out/in flows, market cap |
| **Futures** | 16 | Liquidation charts/today, L/S ratio, big orders, data distribution, OI, volume |
| **Funding Rate** | 8 | Rankings, averages, flow history, arbitrage, interest arbitrage |
| **Open Interest** | 3 | Statistics, info, OI/Volume ratio |
| **Options** | 6 | Statistics, top OI/volume, strike pain, net premium heatmap |
| **Volume** | 3 | Overview, history, per-coin detail |
| **Market Cap** | 5 | Rankings, history, stablecoin history |
| **Indices** | 20 | CGDI, CGRI, Pi Cycle, AHR999, Puell Multiple, Mayer Multiple, RSI map, MACD, volatility, + 12 more |
| **ETF** | 5 | Overview, flow, BITO, ETF history charts |
| **Derivatives** | 3 | Exchange list/info, DEX list |
| **Trading Data** | 3 | Account list, Bitfinex symbols, STA |
| **Hyperliquid** | 5 | Vaults, top positions, address groups, user count |
| **Grayscale** | 5 | Open interest, history, shareholders, GBTC history |
| **Money Flow** | 1 | Per-coin capital flow history |
| **Basis** | 1 | Current basis chart |
| **Macro/Economic** | 3 | Calendar data/events/activities |
| **Market** | 4 | Market history, volatility, treasuries, peak indicator |
| **TradFi** | 3 | TradFi overview, distribution, sector stats |
| **Stock** | 4 | Stock list, market history, v2 list |
| **Coins** | 4 | Search, liquidation, hot exchanges, unlock schedule |
| **Select** | 1 | Coin tickers |
| **Home** | 4 | Dashboard cards, coin markets sorted by RSI/OI/liq |
| **Escape Indices** | 12 | Altcoin season, BTC dominance, LTH/STH supply, NUPL, RHODL, + 7 more |
| **Other** | 7 | IP/country, sentiment, UTXO, Z-score, ITBIT volume, funding K, price |

> See [`discovered_endpoints.py`](discovered_endpoints.py) for the full endpoint catalog with parameters.

### Endpoint Status Legend

| Status | Count | Meaning |
|--------|-------|---------|
| ✅ `ENCRYPTED_ENDPOINTS_CAPI` | 136 | Encrypted (`v=1`), verified working, decryptable |
| ⚪ `EMPTY_RESPONSE_ONLY` | 57 | Responds with `{success:true}` but no data (needs session/params) |
| ✅ `NON_ENCRYPTED_ENDPOINTS` | 16 | Plain JSON, no encryption |
| ✅ `SPECIAL_ENDPOINTS` | 2 | Heatmap v3/v4 (non-encrypted, special routes) |
| 🟢 `ENCRYPTED_ENDPOINTS_FULL` (active) | 4 | From webpack — still alive; some encrypted, some not |
| ❌ `DEAD_ENDPOINTS` | 81 | From webpack — **all return 404** (routes removed by CoinGlass) |
| **Total active** | **~215** | |

---

## Examples

### RSI Ranking (top 10 by 4h)

```python
from decrypt import fetch_and_decrypt

data = fetch_and_decrypt(
    "https://capi.coinglass.com/api/spot/rsi/list",
    {"pageSize": 500, "pageNum": 1},
)

sorted_4h = sorted(data["list"], key=lambda x: float(x.get("rsi4h", 0)), reverse=True)
for coin in sorted_4h[:10]:
    print(f"#{coin['rank']:<4} {coin['symbol']:<10} RSI 4h={coin['rsi4h']}")
```

### Futures Home Statistics

```python
data = fetch_and_decrypt("https://capi.coinglass.com/api/futures/home/statistics")
print(data.keys())  # → volH24Chain, shortRate, oiH24Chain, openInterest, ...
```

### CGDI (CoinGlass Digital Currency Index)

```python
data = fetch_and_decrypt("https://capi.coinglass.com/api/index/cgdi")
print(f"Latest CGDI: {data['prices'][-1]:.2f}")
```

### ETF Flows

```python
data = fetch_and_decrypt("https://capi.coinglass.com/api/etf/flow")
print(f"{len(data)} ETF flow records")
```

See [`example.py`](example.py) for a working demo.

---

## Project Files

| File | Purpose |
|------|---------|
| [`decrypt.py`](decrypt.py) | Core `v=0/1/2` (+ legacy `55/66/77`) AES-128-ECB + gzip decryption library (`decrypt`, `fetch_and_decrypt`) |
| [`discovered_endpoints.py`](discovered_endpoints.py) | Full CoinGlass endpoint catalog with sample query params and status buckets |
| [`example.py`](example.py) | Runnable usage examples for RSI, futures stats, CGDI, and ETF flows |
| [`check_endpoints.py`](check_endpoints.py) | Automated multi-endpoint verification script |
| [`test_endpoints.py`](test_endpoints.py) | Endpoint test suite matching `check_endpoints.py` |
| [`pyproject.toml`](pyproject.toml) | Python package metadata (`>=3.10`, `requests`, `pycryptodome`) |
| [`CITATION.cff`](CITATION.cff) | Standard software citation metadata |
| [`llms.txt`](llms.txt) | Structured summary index for LLM crawlers and AI search engines |
| [`llms-full.txt`](llms-full.txt) | Complete endpoint catalog and API reference for LLM ingestion |
| [`docs/`](docs/) | Static GitHub Pages documentation site with Schema.org JSON-LD & `sitemap.xml` |

---

## FAQ

1. **How does CoinGlass encrypt its internal `capi.coinglass.com` API responses?**
   CoinGlass uses a two-round AES-128-ECB + gzip scheme: the HTTP response header `user` holds an encrypted 16-character AES key (encrypted with `Key0 = base64(seed)[:16]` derived from `v=0/1/2`), and the JSON `"data"` field holds the gzipped JSON payload encrypted with that inner key.
2. **Do I need a CoinGlass API key or Playwright/Selenium browser?**
   No. Public web endpoints work with plain `requests` when `encryption: true` and `cache-ts-v2` headers are included.
3. **Why did `decrypt()` fail when `v="1"`?**
   When `v="1"`, `Key0` is derived from `urlparse(url).path`, so you must pass the request `url` to `decrypt(..., url=url)`. Using `fetch_and_decrypt(url)` handles this automatically.
4. **What if CoinGlass rotates `v` to `"0"` or `"2"`?**
   `decrypt.py` already supports `v="0"` (using the `cache-ts-v2` request timestamp) and `v="2"` (using the response `time` header), as well as legacy `55/66/77` constants.
5. **What crypto derivatives data can I query?**
   Spot RSI across 400+ coins, futures liquidations and long/short ratios, exchange funding rate rankings and arbitrage, open interest, options strike pain, ETF flows, Grayscale holdings, Hyperliquid vaults, and macro/market indices (`CGDI`, `AHR999`, `Pi Cycle`, etc.).

---

## Disclaimer

This project is for **educational and research purposes only**. The encryption scheme was analyzed from publicly accessible client-side JavaScript code. Respect CoinGlass's terms of service when using this software.

## License

MIT
