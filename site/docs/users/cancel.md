---
title: Cancelling a payment
description: When Cancel is certain, when it is not, and what happens to the coins.
---

# Cancelling a payment

Cancel is in **Activity**: open the payment, then **Cancel payment**.

## Sending

A payment you send waits for the other wallet to answer. While it waits, Cancel is certain:
nothing can reach the network without your wallet, and the coins are yours again at once. The
other wallet may still show the payment as waiting, but it cannot finish it.

Once the answer is in, your wallet finishes the payment and posts it to the network in one step.
It reads **Posting…** until this wallet sees the node accept it or finds it in a block. The
payment page shows the node's last answer and the number of posts under **Node’s answer**. The
wallet posts it again by itself until it is in a block or its time runs out.

Cancel stays on every payment that is not in a block yet, a posted one included, on the phone and
the desktop. The wallet asks the network first:

- **The payment is already in a block.** Nothing is cancelled. It shows as confirmed after the next
  refresh.
- **Its coins were spent from another device with this recovery phrase.** The payment is cancelled
  and nothing comes back. Its row reads **Coins already spent**.
- **The node still holds it, or did not answer.** Nothing changes, and the app says so.
- **It never left your wallet.** It is cancelled, and the coins are free at once. This includes a
  payment the network refused at every post.
- **It was posted.** Cancel opens **Recover coins?** at once. **Recover coins** sends the payment's
  coins back to this wallet for the network fee it names. The payment may still complete first; then
  it shows as paid. Once a payment is in a block, only the recipient can pay it back.

A payment that stays unanswered cancels by itself after 1,440 blocks (about a day), and the coins are free
again. This holds for Epicbox, Link and Direct payments alike. A posted payment that never reaches a
block ends at the same limit, once the network no longer holds it. If it is mined later, it counts as
paid.

When the payment went through Epicbox, Cancel also tells the Epicbox server. A payment the other
wallet has not opened yet is withdrawn there, and when that wallet next connects it shows the
payment as cancelled. If the server cannot be reached, or does not support this, the payment is
still cancelled in your wallet, and the other wallet may keep showing it until it expires.

**A send looks stuck.** Usually the other wallet is offline. Wait, or cancel it and send again; a
cancelled payment cannot go through later.

## Receiving

When a payment arrives, your wallet answers at once, and nothing of yours is locked. From then on
the sender's wallet finishes and posts it, so Cancel is unavailable for 15 minutes. **Sender says
posted** is the sender's word only: the payment completes when the network confirms it, and Cancel
still comes after the 15 minutes.

If the sender cancels while your wallet is online, the payment shows as cancelled by the sender
and nothing more is needed. A sender who has already finished and posted it cannot be stopped:
a payment that is on the network stays, and cancelling it in your wallet does not undo it.

After that, Cancel clears a payment the sender never posted. It is not certain: the wallet asks
the network first and refuses when the payment is already there. A cancelled payment stays
watched. If the sender posts it later, it arrives anyway and shows as received.

A payment that is declined needs no cancel: **Declined by the receiver** means the send is cancelled
already and its coins are free.

## Invoices

An invoice sent from this wallet holds no coins until it is paid. Withdraw it any time before then:
the payer can no longer pay it, and nothing moves. An invoice nobody pays expires after 24 hours. An
invoice shown as a QR code can be paid once; a second scan is refused.

An invoice paid from this wallet is the other way round: once you have signed it, the other side holds
your signed payment and finishes it. **Cancel payment** is on the payment's page until the payment
is in a block. Before you sign, Cancel is plain and free, as it is for an invoice you issued.

After you sign, the only way to cancel is **Recover coins**. It sends the payment's coins back to this
wallet and costs a network fee, the same as for a posted send. The payment may still complete
first; then it shows as paid. Once you start it, your wallet no longer offers the payment to the
issuer and refuses to send it again. If the coins cannot be moved back at once, the wallet tries
again while it is open.

See [Contacts, pairing and invoices](pairing.md).
