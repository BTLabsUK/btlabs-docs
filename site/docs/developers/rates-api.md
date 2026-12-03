---
title: Rates API
description: The EPIC price in about 160 currencies as plain JSON, and the signed price files behind BT Wallet with how to verify them.
---

# Rates API

BT Labs publishes the EPIC price in about 160 currencies (fiat, seven coins, gold and silver),
with its history. There are two ways to read it:

- [Plain JSON routes](#prices-as-plain-json): one price, a conversion, the price on a past date or
  a chart series, readable in a browser. Start here.
- [Signed files](#files): the same figures in signed envelopes, for clients that verify them. BT
  Wallet reads only these files for prices.

The API is open: anyone may use it, with no key and no account. Please credit the
[sources](#data-sources-and-credits).

## Prices as plain JSON

These routes answer from the signed files below: the same figures, with no envelope. Currency
codes are any case.

| Route | Answer |
| --- | --- |
| `/api/v1/price/epic/<code>` | 1 EPIC in the currency |
| `/api/v1/price/<code>/epic` | 1 unit of the currency in EPIC |
| `/api/v1/price/epic` | 1 EPIC in every currency |
| `/api/v1/price/epic/<code>/history?range=30d` | the price over time, either direction |
| `/api/v1/currencies` | the code, English name, kind, symbol and digits of each currency |
| `/api/v1/rates/latest` | the content of `latest.json`, unwrapped |

All are under `https://status.btlabs.uk`. `range` is one of `1d`, `7d`, `30d`, `1y` or `all`.

The two price routes also take:

- `amount=250`: converts that amount and adds `amount` and `value`.
- `at=2026-11-30`: the price at a past time, as a date (midnight UTC), an ISO 8601 time or Unix
  seconds. The answer comes from the finest series that has a value then: 5 minutes for the last
  day, then 1 hour, 4 hours and 1 day. `time` is the start of the period used and `resolution`
  its width.

```bash
curl -s 'https://status.btlabs.uk/api/v1/price/epic/eur?amount=250'
```

```json
{"pair": "EPIC/EUR", "base": "EPIC", "quote": "EUR", "price": 0.910756,
 "as_of": "2026-12-03T13:18:02Z", "status": "ok", "amount": 250.0, "value": 227.689}
```

```bash
curl -s 'https://status.btlabs.uk/api/v1/price/usd/epic?at=2026-12-01'
```

```json
{"pair": "USD/EPIC", "base": "USD", "quote": "EPIC", "price": 1.00968,
 "at": "2026-12-01T00:00:00Z", "time": "2026-12-01T00:00:00Z", "resolution": "1d"}
```

`status` is the one of `epic.status` in [`latest.json`](#latestjson). Errors are
`{"error": "..."}` with `400` (a bad parameter), `404` (an unknown currency, or no price known at
that time) or `503` (nothing published yet). The answers carry `Cache-Control` (60 s for a current
price, 300 s for history and the currency list, 3600 s with `at`) and open CORS. The
[API page](https://status.btlabs.uk/api/#rates) lists the routes with the answers they give now.

## Signed files

Base address:

```text
https://status.btlabs.uk/api/v1/rates/
```

The same paths work on the status board's onion service, for clients that go over Tor.

The wallet's side of this is on [Prices and currencies](../users/prices.md). The
[status board's Market page](https://status.btlabs.uk/market) shows the same data: the price, how
it was made, the sources and their health. The API is also described in
[rates.md](https://github.com/BTLabsUK/epic-status/blob/main/docs/rates.md) in the public epic-status repository.

Each signed file is a signature envelope: the figures are base64-encoded inside its `payload`, so a
browser shows a block of letters. Read the [plain JSON routes](#prices-as-plain-json) to look at the
figures.

## Files

| File | Signed | Changes | Expires | Cache-Control max-age |
| --- | --- | --- | --- | --- |
| `latest.json` | yes | every minute | 2 days | 60 s |
| `currencies.json` | yes | when the currency list changes, at least every 30 days | 1 year | 3600 s |
| `history/<code>.json` | yes | every 5 minutes | 7 days | 300 s |
| `daily/<code>.json` | yes | every hour | 7 days | 3600 s |
| `health.json` | no | every minute | | 60 s |
| `/api/v1/price.json` | no | every minute | | 60 s |

`<code>` is a lower-case currency code from `currencies.json`, for example `history/eur.json`.
The plain JSON routes above read the same files.
`price.json` is at `https://status.btlabs.uk/api/v1/price.json`, not under `rates/`.

## The envelope

The signed files are DSSE envelopes, signed with Ed25519, in the format of FORMAT.md v1 of
[btlabs-public](https://github.com/BTLabsUK/btlabs-public):

```json
{"payloadType": "application/vnd.btlabs.rates+json",
 "payload": "<base64 of the JSON payload>",
 "signatures": [{"keyid": "ba9b3e36819ce116", "sig": "<base64 of the 64-byte signature>"}]}
```

| Payload type | File | Size cap |
| --- | --- | --- |
| `application/vnd.btlabs.rates+json` | `latest.json` | 64 KiB |
| `application/vnd.btlabs.currencies+json` | `currencies.json` | 256 KiB |
| `application/vnd.btlabs.rates-history+json` | `history/<code>.json`, `daily/<code>.json` | 64 KiB |

The key id is the first 16 hex digits of the SHA-256 of the raw 32-byte public key. The current key
id is `ba9b3e36819ce116`. A second key, kept offline, can revoke or replace it.

The public keys are published as
[rates-keyring.json](https://github.com/BTLabsUK/epic-status/blob/main/src/epic_status/keys/rates-keyring.json)
in the epic-status repository. Pin the key from there, and take no key from the files themselves.

## Verify a file

Before using a file:

1. The `payloadType` is the one expected for that file.
2. The signature is valid for a key id in your keyring. The signed message is the DSSE
   pre-authentication string: `DSSEv1`, the length of the payload type, the payload type, the
   length of the decoded payload and the decoded payload, joined by single spaces.
3. `expires_at` is in the future.
4. `serial` is not lower than the one of the last file accepted for the same name.

This Python example (`pip install cryptography`) does steps 1 to 3 for `latest.json`. Keep the last
`serial` yourself for step 4.

```python
import base64, json, time, urllib.request
from datetime import datetime, timezone
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey
from cryptography.exceptions import InvalidSignature

BASE = "https://status.btlabs.uk/api/v1/rates/"
KEYID = "ba9b3e36819ce116"
PUBLIC_KEY = "Q6yR8xS7rtrvFkF7Zc4zLnp0kNvKfsnHD8bH2zuJzv8="  # from rates-keyring.json
TYPES = {
    "latest.json": "application/vnd.btlabs.rates+json",
    "currencies.json": "application/vnd.btlabs.currencies+json",
}

def fetch(name):
    with urllib.request.urlopen(BASE + name, timeout=30) as r:
        return json.load(r)

def open_envelope(env, expected_type):
    if env["payloadType"] != expected_type:
        raise ValueError("wrong payload type")
    body = base64.b64decode(env["payload"])
    t = expected_type.encode()
    message = b"DSSEv1 %d %s %d %s" % (len(t), t, len(body), body)
    key = Ed25519PublicKey.from_public_bytes(base64.b64decode(PUBLIC_KEY))
    for s in env["signatures"]:
        if s["keyid"] != KEYID:
            continue
        try:
            key.verify(base64.b64decode(s["sig"]), message)
            break
        except InvalidSignature:
            pass
    else:
        raise ValueError("no valid signature")
    payload = json.loads(body)
    expires = datetime.strptime(payload["expires_at"], "%Y-%m-%dT%H:%M:%SZ")
    if expires.replace(tzinfo=timezone.utc).timestamp() < time.time():
        raise ValueError("expired")
    return payload  # also check that payload["serial"] never goes down between fetches

latest = open_envelope(fetch("latest.json"), TYPES["latest.json"])
print("serial", latest["serial"], "status", latest["epic"]["status"])
print("1 EPIC =", latest["rates"]["eur"], "EUR")
```

It prints the serial, the status of the EPIC price and the price of 1 EPIC in euro.

## Payloads

Every signed payload has `schema` (1), `serial`, `issued_at` and `expires_at`. Times are UTC,
`YYYY-MM-DDTHH:MM:SSZ`. Currency codes are lower case.

### `serial` and `expires_at`

`serial` is the Unix time in seconds when the file was made. It rises with every new file of a
name. A client that sees a lower serial than before holds an older copy (a replay or a stale cache)
and keeps what it has. `expires_at` is the last moment the file may be used. After it, the file is
refused, even if the signature is valid.

### `latest.json`

```json
{"schema": 1, "serial": 1796291087, "issued_at": "2026-12-03T09:44:47Z",
 "as_of": "2026-12-03T09:44:47Z", "expires_at": "2026-12-05T09:44:47Z",
 "epic": {"usd": 0.975995, "as_of": "2026-12-03T09:44:47Z", "change_24h": null,
          "volume_usd_24h": 65072.25, "markets": 2, "status": "ok"},
 "fx_date": "2026-12-03",
 "rates": {"aed": 3.58434, "btc": 1.80968e-05, "eur": 0.897437, "usd": 0.975995}}
```

This example is cut to four rates. The real file has one entry per currency.

- `rates`: the price of 1 EPIC in each currency, with six significant digits.
- `epic.status`: `ok`; `degraded` (for 30 minutes or more the price has come from one market, or
  the markets disagree); `stale` (no usable market for 30 minutes, the last price is kept). Show a
  stale price as stale. A market out for a few minutes changes nothing.
- `fx_date`: the reference date of the currency rate tables.
- `fx_age_days`, present only when needed: the currencies whose rate is more than 3 days old. A
  rate more than 30 days old is left out of `rates`.

### `currencies.json`

The list of the currencies in `rates`, with what a client needs to show them. Each entry has
`code`, `kind` (`fiat`, `metal` or `crypto`), `digits` (the decimal places to show), `symbol`,
`narrow` (the short symbol), `flag`, `countries` and `names`, the name in English, German, Polish,
Russian, Thai and Chinese:

```json
{"code": "aed", "kind": "fiat", "digits": 2, "flag": "ae", "countries": ["ae"],
 "symbol": "AED", "narrow": "AED",
 "names": {"en": "United Arab Emirates Dirham", "de": "VAE-Dirham", "pl": "dirham ZEA",
           "ru": "дирхам ОАЭ", "th": "เดอร์แฮมสหรัฐอาหรับเอมิเรตส์", "zh": "阿联酋迪拉姆"}}
```

### `history/<code>.json`

The EPIC price in `<code>` over time, in five ranges:

```json
{"schema": 1, "code": "eur", "as_of": "...", "series": {
  "1d": {"start": 1796204700, "step": 300, "v": [null, null, 0.896771]},
  "7d": {"...": "..."}, "30d": {"...": "..."}, "1y": {"...": "..."}, "all": {"...": "..."}}}
```

`v[i]` is the value at `start + i * step` (Unix seconds); `null` is a gap, and nothing should be
drawn or filled across it.

| Series | Step |
| --- | --- |
| `1d` | 5 minutes |
| `7d` | 1 hour |
| `30d` | 4 hours |
| `1y` | 1 day |
| `all` | 1 week |

### `daily/<code>.json`

The same shape with one series, `all`: one value a day (`step` 86400) from the first stored day.
It is for the price on a past date, for example in a transaction export, where `1y` is too short
and `all` too coarse. It is rewritten every hour.

### `health.json`

Unsigned JSON for monitoring: the EPIC result with each market and why it counts or not, the
coins, the currency rate coverage and the last answer and error of every source. It is not signed, so
clients that show prices use the signed files.

### `/api/v1/price.json`

The older unsigned shape that wallets read before this API, kept for them. It holds 14 currencies.
New clients should use `latest.json`.

```json
{"schema": 1, "coin": "epic-cash", "source": "btlabs", "updated_at": "...",
 "source_updated_at": "...", "prices": {"usd": 0.975995, "eur": 0.897437, "btc": 1.80968e-05}}
```

## Caching and polling

All files are static and carry an ETag. Send it back as `If-None-Match`, and an unchanged file
answers `304` with no body. CORS is open (`Access-Control-Allow-Origin: *`), so a web page may read
the files directly. Requests are not logged.

| File | Poll |
| --- | --- |
| `latest.json` | once a minute at most; a wallet uses a longer interval |
| `currencies.json` | once a day |
| `history/<code>.json` | when a chart opens, not on a timer |
| `daily/<code>.json` | when a past price is needed, at most once an hour |

- Honour `Cache-Control`: a file is not new before its `max-age` has passed.
- Fetch `latest.json` once and read every currency from it. There is no per-currency price file.
- On an error status, back off and keep the last good file. Do not retry in a loop.
- A client that is always on should add a random delay to its timer, so that many clients do not
  fetch in the same second.

## How the numbers are made

- **EPIC:** from the NonKYC EPIC/USDT and EPIC/XMR markets. EPIC/XMR is converted with the XMR
  price in USD from the coin sources below; NonKYC's own XMR/USDT market is used only when they
  have no XMR price. A market with a wide spread, little volume or no recent trades is dropped. The
  published price is a volume-weighted mean, smoothed over the last five results, and a move over
  25 % is held until it lasts three runs. The status turns `degraded` only after the price has come
  from fewer markets than usual, or from two that disagree, for 30 minutes in a row; the Market
  page's warnings follow the same rule.
- **Coins:** BTC, ETH, LTC, SOL, XMR, USDT and USDC in USD, as the median of Coinbase Exchange,
  Kraken and Bitstamp.
- **Fiat and metals:** Frankfurter every 15 minutes, checked against the tables of the European
  Central Bank and the National Bank of Poland. A rate more than 2 % off the central bank uses the
  central bank. Pegged currencies (BMD, BTN, KYD, FKP, SHP) follow their anchor. KPW and VED get no
  rate.

The full parameters are in rates.md, linked at the top.

## Data sources and credits

The files are free to use. Please credit the sources:

- [NonKYC](https://nonkyc.io): the EPIC/USDT and EPIC/XMR markets, and XMR/USDT as a fallback
- [Coinbase Exchange](https://exchange.coinbase.com), [Kraken](https://www.kraken.com) and
  [Bitstamp](https://www.bitstamp.net): coin prices in USD
- [Frankfurter](https://frankfurter.dev): daily currency rates from central banks
- [European Central Bank](https://www.ecb.europa.eu): euro reference rates
- [Narodowy Bank Polski](https://nbp.pl): tables A and B
- [CoinGecko](https://www.coingecko.com): a cross-check of the EPIC price, never served as a price
- [Unicode CLDR](https://cldr.unicode.org) and SIX (ISO 4217): currency names, symbols and decimal
  places
