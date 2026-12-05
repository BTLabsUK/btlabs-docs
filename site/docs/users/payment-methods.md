---
title: Payment methods
description: Epicbox, epic1, Link · HTTP, Link · Tor, Direct · File Transfer and Direct · QR Payment, and when to use each.
---

# Payment methods

A payment is a handshake between two wallets. The messages between them travel one of three ways:
through an Epicbox server (**Epicbox** and **epic1**), straight to the other wallet (**Link**), or by
hand (**Direct**).

| Method | Both online at once? | Server in between | Apps |
| --- | --- | --- | --- |
| **Epicbox** | no | an Epicbox server | both |
| **epic1** | no | a mailbox | both |
| **Link · HTTP** | yes | none | both |
| **Link · Tor** | yes | none (Tor) | desktop, Android |
| **Direct · File Transfer** | no | none | both |
| **Direct · QR Payment** | side by side | none | phone |

Each method has a switch under **Settings › Transactions**. The Epicbox switch is named **Legacy Epicbox address**; it and **epic1** are on by
default. A method that is off does not appear on Send and Receive. **Default method** picks the method Send opens with; you can still change it for
one payment. On a phone, **Link · HTTP** has no switch: it only sends, to any http(s) address you
paste. Direct · File Transfer on the phone needs its switch in [Advanced](advanced.md).

A payment to a [paired contact](pairing.md#after-pairing) starts on the **Paired address**, over
Epicbox and sealed.

## Epicbox

The everyday way and the default. The Epicbox server holds each message until the other wallet
comes online, so nobody has to be online at the same time. Messages are encrypted, and the server
cannot spend anything. See [Epicbox](epicbox.md).

## epic1

Payment to an epic1 address or link. The payment waits in the address's own place on the mailboxes
both wallets list, so nobody has to be online at the same time. The paying wallet needs epic1.

The switch is called **epic1**. It also covers in-person codes and epic1 files. See
[epic1 addresses and links](epic1.md).

## Link · HTTP and Link · Tor

Straight to the other wallet, with no server in between. The other wallet must be open and
reachable right now.

- **Link · HTTP** sends to a web address such as `http://host:3415`. Receiving this way is on the
  desktop only, and it is off until you turn it on under **Settings › Transactions**. The default port is
  3415. To be paid from outside your own network, the router has to forward that port. Plain HTTP is
  not encrypted.
- **Link · Tor** sends to an address of 56 characters ending in `.onion`, over Tor. With
  [Tor](tor.md) on, the wallet has its own `.onion` address and can be paid at it, with nothing to
  forward on the router.

If a Link send cannot reach the other wallet, try again later or send the same payment as a file.

## Direct · File Transfer

The manual way: the messages travel by hand, for example by email, chat or a USB stick. It works
without Epicbox and without both wallets being online at the same time.

1. **Sender:** on Send, choose **Direct · File Transfer**, enter the amount and save (desktop) or
   share (phone) the file. It ends in `.tx`. The outputs are locked from now on.
2. **Recipient:** opens the file, on the desktop under
   **Receive › Transaction files › Sign a transaction file**, on the phone under
   **Receive › Direct · File**. The wallet signs it and makes a response file ending in
   `.response`. They send that file back.
3. **Sender:** opens the response file, on the desktop under
   **Receive › Transaction files › Finalize a response file**, on the phone under
   **Receive › Direct · File**. The wallet finishes the transaction and posts it.

Other Epic Cash wallets have their own names for these steps; the files are the same. If the
response file never comes, [cancel the send](cancel.md) to unlock the outputs.

### File names

Each file BT Wallet saves is named so you can tell what it is from a folder listing:

```text
26-12-01-ab12cd34-payment.tx
```

- `26-12-01`: the day the payment or invoice was made (year, month, day).
- `ab12cd34`: the start of the transaction's ID, also shown in your history.
- `payment`, `invoice` or `finished`: what the file is. A finished file is a payment that is
  complete but not yet posted to the network.
- The ending is the format. `.tx` works with every Epic Cash wallet. `.epictx` is an
  [epic1](epic1.md) payment. `.epicsealed` is sealed so only your [paired](pairing.md) contact
  can open it.

**Answers.** When you answer a file, the answer gets the same name with `.response` added:
`26-12-01-ab12cd34-payment.tx.response`. It appears right below the file it answers. Other Epic
Cash wallets name their answers the same way.

**Copies.** If a file with that name is already in the folder, the new one gets `-2`, `-3` and so
on: `26-12-01-ab12cd34-payment-2.tx`.

**Opening files.** BT Wallet reads a file by its content, so a renamed file still opens. Files
from older versions and from other wallets open too.

## Direct · QR Payment

Two phones next to each other pay with an animated QR code, with no connection between them.
Each phone needs only its node. Phone app only; the desktop app has no camera scanning.

1. **Sender:** on Send, choose **Direct · QR Payment**, enter the amount and tap
   **Make payment QR**, then **Show QR**. The code stays hidden until you show it, counts 3, 2, 1,
   and hides itself after 40 seconds.
2. **Receiver:** on **Receive › Direct · QR**, tap **Scan payment QR**, accept the payment, then
   show the reply code the same way.
3. **Sender:** taps **Scan their reply**. The wallet posts the payment.

Keep the code in the frame until every part is read: a larger payment is a moving code in several
parts, and the ring and the count show how far the scan got. Nothing in the code is encrypted, so
show it only to the person you pay. Screenshots are blocked on the code screen. The send can be
cancelled until you scan the reply.

## Send defaults

With **Send options** on in [Advanced](advanced.md), the phone adds Strategy, Split change and
**Post payments** under **Settings › Payments › Send defaults**. The desktop adds a fold on Send for
the first two: which outputs a send spends (**Smallest** or **All**) and whether its change is
split. See [How Epic Cash works](how-it-works.md#smallest-or-all).

### Post payments

**Post payments** sets how a finished payment is handed to the network. The choice is in the
settings backup.

- **Quietly first** (the default): the payment is passed from node to node first, then announced to
  every node. This hides which node it started from, and the payment can take a little longer to
  confirm.
- **At once**: the payment is announced to every node right away. It can confirm a little sooner,
  and the node it started from is easier to tell.

The payment, its amount and its fee are the same either way. The setting covers payments this
wallet posts: payments it sends, and invoices it issued that were paid. It applies to payments
posted from now on.

Phone: **Settings › Payments › Send defaults › Post payments**, with **How posting works** for a
picture. Desktop: **Settings › Transactions › Sending › Post payments**, with the info icon beside
it for the same picture. On the phone the setting stays visible with **Send options** off once it
is not at its default.

#### For advanced users

**Quietly first** is the stem phase of Dandelion: the node relays the transaction to one peer at a
time, and after some hops, or when a timer runs out, a node posts it to all of its peers.
**At once** skips the stem phase. Developers: LEPIC and lepic-flutter take the same choice, see
[LEPIC](../developers/lepic.md) and [lepic-flutter](../developers/lepic-flutter.md).
