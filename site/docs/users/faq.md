---
title: FAQ
description: Short answers to common questions about BT Wallet.
---

# FAQ

## Is it free?

Yes. The apps and their source are under the Apache License 2.0. Each payment pays the network fee,
which goes to the miners.

## Who holds my coins?

You do. The keys are made and kept on your device. Whoever has the recovery phrase, or the unlocked
wallet, can spend the EPIC. BT LABS cannot recover a lost phrase.

## Can I use the same wallet on my phone and my computer?

Yes. Restore the wallet on the second device, then link the two devices: see
[Linked devices](linked-devices.md). Do not run two unlinked installs on one recovery phrase; that is
not supported.

<details>
<summary>For advanced users</summary>

Linking needs the same recovery phrase on both devices, which is why the wallet is restored first.
Without a link, the devices do not tell each other about payments. See
[Linked devices](linked-devices.md#two-installs-on-one-address).

</details>

## Does the other person need to be online when I pay?

Not over Epicbox or epic1: the payment waits on the server or mailbox until their wallet opens. Link methods need the
other wallet open; File Transfer and QR Payment pass the messages by hand. See
[Payment methods](payment-methods.md).

## Why is part of my balance locked after a send?

A send spends whole outputs and the change comes back as a new output, which confirms like any
payment. See [How Epic Cash works](how-it-works.md#outputs-and-change).

## Can I cancel a payment?

Before the other wallet has answered, yes, for certain. Once it is posted, Cancel offers **Recover
coins**: the coins come back for a network fee, unless the payment reaches a block first. Once it is
in a block, no. See [Cancelling a payment](cancel.md).

## Does it work with other Epic Cash wallets?

Yes. Epicbox, Link · HTTP, Link · Tor and transaction files work with the standard Epic Cash
wallet and others. A recovery phrase from another Epic Cash wallet restores here. Pairing, invoices,
QR Payment and Linked devices need BT Wallet on both sides. An [epic1 address or link](epic1.md)
needs a wallet with epic1 to pay it.

## Do I need to run a node?

No. The wallet uses a public node by default. Running your own is an option: see
[Nodes](nodes.md).

## Is Tor required?

No. Tor is off by default and optional. There are also builds with Tor left out. See [Tor](tor.md).

## What does the app send to BT LABS?

Only what is listed on [Privacy](privacy.md): requests to the status site and the signed price
list, the update check, the signed settings file, and a problem report when you send one. The app contains no analytics code.

## Which currencies can the wallet show?

About 160 currencies, seven major coins, and gold and silver, with names in the app's six languages.
Choose one under **Settings › Appearance › Currency**. Prices come from BT Labs and the wallet
downloads the whole list, so the server does not learn your choice. See
[Prices and currencies](prices.md).

## Can I test without real money?

The app runs on the main network only. To try it, make a wallet and move a very small amount of EPIC
between two wallets of your own.

## Where do I report a bug or a security problem?

A bug: **Report a problem** in the app's Help, or support@btlabs.uk. A security problem: see
[Security](../security.md).
