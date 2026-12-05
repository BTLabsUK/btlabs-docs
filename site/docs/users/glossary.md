---
title: Glossary
description: The words the app uses, in plain language.
---

# Glossary

The terms as the app writes them, in alphabetical order.

- **Address**: Where a payment goes. An Epicbox address (`es…@server`), an epic1 address (`epic1…`) or link, an HTTP address, or a Tor address (`….onion`). Never written on the blockchain. See [Addresses](addresses.md).
- **Advanced**: The Settings page with the parts most people never need, all off to begin with. See [Advanced settings](advanced.md).
- **Allow invoices**: The switch that lets a Verified contact ask you to pay. Off to begin with. See [Invoices](pairing.md#invoices).
- **Change**: The part of a spent output that comes back to your wallet as a new output.
- **Coins already spent**: A payment whose coins another wallet with the same recovery phrase spent. It is cancelled and can never complete. See [Cancelling a payment](cancel.md#sending).
- **Confirmation**: One block on top of the block holding a transaction. Final after 6 by default.
- **Confirming**: In a block, but with fewer confirmations than the setting. Not spendable yet.
- **Connection mode**: Normal, Tor only, Node only or Kill switch: how much of the internet the wallet uses. Help calls them network modes. See [Connection modes](network-modes.md).
- **Consolidate**: A payment to yourself that merges every spendable output into one.
- **Direct · File Transfer**: Paying with a transaction file (`.tx`) and a response file (`.response`) passed by hand.
- **Direct · QR Payment**: Paying phone to phone with an animated QR code. Phone app only.
- **Domain**: A web domain a service claims, proven at `https://<domain>/.well-known/epic-wallet.json`.
- **epic1**: Paying an epic1 address or link. The payment waits at the address's own place on the mailboxes both wallets list. On by default. See [epic1 addresses and links](epic1.md).
- **epic1 address**: The one address an account has for getting paid. It starts with `epic1` and names no mailbox. See [epic1 addresses and links](epic1.md).
- **EPIC**: The coin of Epic Cash.
- **Epicbox**: The server of the Legacy Epicbox address. It carries payment messages between wallets and holds them while the other wallet is offline. See [Epicbox](epicbox.md).
- **Export wallet data**: Saves history, notes, contacts, invoices and settings in an encrypted wallet data file (`.wfeh`). See [Backups and wallet data](backups.md).
- **Favourites**: The currencies you starred in the currency list. They stay at the top of the list and on the EPIC price page. See [Prices and currencies](prices.md#favourites).
- **Held by**: Coins a linked device is spending, held on this device until its payment ends.
- **Invoice**: A request to be paid, from a verified contact. See [Contacts, pairing and invoices](pairing.md#invoices).
- **Keys changed**: A paired contact's keys are different. Sealing and invoices pause until you choose.
- **Kill switch**: The connection mode in which nothing connects, the node included.
- **Legacy Epicbox address**: The old address, `es…@server`, that stock Epic Cash wallets pay. It has its own switch and server setting. See [Epicbox](epicbox.md).
- **Link · HTTP, Link · Tor**: Paying straight to the other wallet while it is open, at a web address or a `.onion` address.
- **Linked devices**: One wallet on two of your own devices, kept in step. See [Linked devices](linked-devices.md).
- **Locked**: Outputs in a send that is not finished yet.
- **Mailbox**: A server that holds payments and messages until a wallet reads them. A wallet reads every mailbox in its list, under Network & privacy. See [epic1 addresses and links](epic1.md#mailboxes).
- **Mimblewimble**: The protocol Epic Cash uses: no addresses or amounts on the blockchain.
- **Mining reward**: A block reward paid to this wallet. **Maturing** until it can be spent.
- **Network fee**: What a transaction pays the miners. Depends on the number of outputs, not the amount.
- **Node only**: The connection mode in which the wallet reaches only the node in use.
- **Node**: A program connected to the Epic Cash network. The wallet reads the blockchain and posts through it. See [Nodes](nodes.md).
- **Output**: One piece of the balance, like a note in a wallet.
- **Pair, Paired, Verified**: Linking your wallet once with a contact's, so payments, files and invoices between you are sealed. Verified means the words were checked together, or an in-person or domain proof was done. See [Pairing](pairing.md).
- **Paired address, Public address**: The two addresses Send offers for a paired contact. See [After pairing](pairing.md#after-pairing).
- **Payment link, request link**: The epic1 address as a link. A request link adds an amount or a message that fill in the payer's Send screen. See [epic1 addresses and links](epic1.md#links).
- **Post payments, Quietly first, At once**: The setting for how a finished payment is handed to the network: passed from node to node first (the default), or announced to every node right away. See [Post payments](payment-methods.md#post-payments).
- **Posting**: A finished send this wallet has not yet seen the node accept or found in a block.
- **Prices, Show prices**: The value of an amount in the chosen currency, and the switch for it under Settings › Appearance. See [Prices and currencies](prices.md).
- **Recheck balance**: Reads the whole blockchain again for this wallet's outputs, and lists the payments still unconfirmed. See [Recheck balance](restore.md#recheck-balance).
- **Recover coins**: Sends the coins of a posted payment back to this wallet, for a network fee. The payment may still complete first. What Cancel offers once a payment is posted, and for an invoice once you have signed it. See [Cancelling a payment](cancel.md#sending).
- **Recovery phrase**: The 24 words that are the backup and the key to the money. See [Recovery phrase](recovery-phrase.md).
- **Restored, Found by recheck, Found on the chain**: Payments the wallet found on the blockchain after a restore or a recheck.
- **Sealed**: A payment, transaction file or invoice only the paired contact's wallet can read.
- **Sender says posted**: The sender's wallet reports that it posted an incoming payment. The sender's word only: it completes when the network confirms it.
- **Sent from another device, Received by another device**: A payment made by another wallet with the same recovery phrase.
- **Slate**: The message two wallets pass back and forth to build a transaction.
- **Smallest, All**: Which outputs a send spends: the fewest small ones, or all of them.
- **Split, Split change**: Making several outputs of nearly equal value, on its own or inside a send.
- **Tor**: A network that hides the wallet's IP address. See [Tor](tor.md).
- **Waiting for recipient**: A send the other wallet has not answered yet.
- **Waiting for an answer, Waiting for a block**: Change from a send still waiting for the other wallet's answer, or for the send to be in a block.
