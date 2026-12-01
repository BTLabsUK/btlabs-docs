---
title: Taking payments
description: How a shop or an exchange takes EPIC payments with LEPIC and matches each one to its own order or deposit ID.
---

# Taking payments

A shop or an exchange has to know which order or customer each payment belongs to. LEPIC gives
two ways, and the right one depends on the payer's wallet. The service keeps the rules
(matching, amounts, expiry, duplicates); LEPIC only supplies the mechanism.

## Pick a path

| Payer wallet | Path | What binds the ID |
| --- | --- | --- |
| BT Wallet, LEPIC | [Invoice](#invoices) | The shop's signed message and fixed amount in the invoice |
| epic-wallet, Stack Wallet | [Payment check](#the-payment-check), then [reconcile](#payers-on-other-wallets) | Nothing binds it; the shop checks amount and message |

A request link only fills in the payer's Send screen. Any wallet can send any amount with any
message to the same address, so a field in one wallet's screen binds nothing. What binds a
payment is the shop's own output and signed message (an invoice). The check lets the shop refuse
what does not match.

## Invoices

Use one checkout request per order. The shop's `lepic serve` issues it:

```bash
curl --unix-socket ./w.sock -H 'content-type: application/json' \
  -d '{"id":"5b0e2f6a-3c1d-4e8f-9a7b-2d4c6e8f0a1b","kind":"invoice","via":"in_person",
       "amount":"12.5","message":"Order 1042","metadata":{"order":"1042"}}' \
  http://lepic/api/v1/payments
```

The answer holds the code as a link (`epiccash://invoice/1/<code>`) and QR frames to show the
buyer. See the [API guide](lepic/api/v1/index.mdx#payment-lifecycle) for the full flow.

- The order number goes in `message`. The shop signs it, so the payer sees it and cannot change
  it. BT Wallet shows it read-only as "Order / Payment ID".
- The payment id is the slate id. Keep `payment id → order number` in your system, or in the
  payment's `metadata`, which is never sent.
- The shop builds its own output for the amount, so the amount is fixed. A payment that differs
  is refused by the wallet.
- BT Wallet and LEPIC can pay an invoice. Stock wallets cannot pay invoices over Epicbox.

## The payment check

The check lets the shop veto a payment before the wallet signs it. It covers every payer and
every way in: Epicbox, HTTP, Tor, epic1 and paired contacts. It is asked once per new payment,
before anything is signed or stored. With no check set, the wallet takes payments as before.

Set it in the serve settings:

| Setting | Meaning |
| --- | --- |
| `payment_check_url` | Where serve posts each new payment. `https://` only |
| `payment_check_allow_private` | `true` allows `http://` and a receiver on the same host or a private address |
| `webhook_secret_file` | Required with `payment_check_url`. Its secret signs the check |

Serve refuses to start when `payment_check_url` is set but the check could never be asked, since
it would then take every payment unchecked. Two cases: Tor is expected and the URL is not on this
computer, or the wallet is offline.

Serve signs the request like a webhook: the same Standard Webhooks headers and the same secret
file ([Webhooks](lepic/api/v1/index.mdx#webhooks)). The body:

```json
{"type": "payment.check",
 "data": {"id": "<slate id>", "account": "default", "amount": "12.50000000",
          "their_message": "order 1042", "via": "epicbox",
          "counterparty": {"address": "es…@epicbox.example"}}}
```

`counterparty` is `{"address": …}` for Epicbox, `{"contact_id": …}` for a contact payment, and
`{}` when the lane names no sender.

Answer with status 200 and one of:

```json
{"decision": "take"}
{"decision": "refuse", "note": "Order 1042 is 12.5 EPIC"}
```

Only status 200 with a decision counts. Anything else means take: another status (a 3xx
included), a timeout, a body over 16 KiB, a body serve cannot read, or a receiver that is down.
Serve logs a warning and the wallet takes the payment as it would with no check set. No payer's
coins wait on the receiver; settle by hand what you would have refused.

Checks are asked one payment at a time, with a 10 second limit each. A slow receiver delays the
payers behind it.

A payment the check refused once stays refused: when another mailbox offers a copy of it, the
wallet refuses the copy without asking again.

What the payer sees:

| Lane | Take | Refuse |
| --- | --- | --- |
| Epicbox | Payment completes | Nothing is sent back |
| HTTP, Tor | Payment completes | The send fails at once with the note |
| epic1 reply slot | Payment completes | The payer gets a `declined` notice with the note |
| epic1 direct route | Payment completes | The payer gets a `declined` notice without text |
| Paired contact | Payment completes | The contact gets a `declined` notice with the note |

The note reaches HTTP and Tor payers, the epic1 reply slot and contacts. It does not reach a
legacy Epicbox payer or an epic1 direct route.

Keep the note short: at most 120 bytes of UTF-8, no control characters. A longer note is cut.

A LEPIC payer's wallet cancels a send refused by a notice and keeps the note. A payer on
`lepic serve` reads it as `declined_note` on the `payment.declined` event and webhook, and on the
404 `payment_declined` answer of `GET /payments/{id}`. The CLI prints it as
`the other wallet says: <note>`.

Over HTTP and Tor the send is kept, as for any refusal there: cancel it to free the coins. The CLI
error ends with `the other wallet says: <note>`, and so does the `delivery.error` of a payment
made through serve (`detail` of the 502 answer when the request had no `id`). On the shop's side, serve emits a `slate.refused` event with
reason `payment_check` for each refusal.

An example receiver in Python. It verifies the signature, then refuses a wrong amount:

```python
import base64, hashlib, hmac, json, os
from http.server import BaseHTTPRequestHandler, HTTPServer

SECRET = base64.b64decode(os.environ["WHSEC"].removeprefix("whsec_"))
PRICES = {"order 1042": "12.50000000"}   # your orders

class Check(BaseHTTPRequestHandler):
    def do_POST(self):
        body = self.rfile.read(int(self.headers["content-length"]))
        signed = f'{self.headers["webhook-id"]}.{self.headers["webhook-timestamp"]}.'.encode() + body
        mac = base64.b64encode(hmac.new(SECRET, signed, hashlib.sha256).digest()).decode()
        sigs = [s.split(",", 1)[-1] for s in self.headers["webhook-signature"].split()]
        if not any(hmac.compare_digest(mac, s) for s in sigs):
            return self.send_response(401) or self.end_headers()
        pay = json.loads(body)["data"]
        want = PRICES.get((pay["their_message"] or "").lower())
        ok = want == pay["amount"]
        out = {"decision": "take"} if ok else {"decision": "refuse", "note": "Wrong amount or order"}
        self.send_response(200); self.send_header("content-type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps(out).encode())

HTTPServer(("127.0.0.1", 9000), Check).serve_forever()
```

Over Epicbox a refusal is silent (see [other wallets](#payers-on-other-wallets)), so refuse there
only what must never be taken.

## Payers on other wallets

A payer on the `epic-wallet` command line or GUI, or on Stack Wallet, sends a plain payment to the
shop's classic Epicbox address, with whatever message the wallet lets them type.

Works:
- The check sees the amount and message and can refuse.
- Over HTTP or Tor the payer sees the refusal at once, with the note. `epic-wallet` prints it as
  `Error: -32001, Message: "slate refused: <note>"`.

Does not work:
- Over Epicbox the refusal is silent. These wallets read no notices, so the payer's send waits,
  with its coins locked, until the payer cancels it.
- Nothing locks the amount or the ID in these wallets, and nothing makes the payer type the
  order number.

Over Epicbox, take a payment whose message does not match and reconcile it by hand, or refund
it. Refuse only what must never be taken. A wallet per customer gives each customer a classic
address of their own, which suits a few large accounts and not one deposit per order.

## For advanced users

- A refusal note is the optional `note` key of the sealed `declined` notice. Older readers ignore
  the key and cancel as before.

The address, the tail records and the delivery layers are described in
[epic1 for developers](epic1.md).
