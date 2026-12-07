---
title: Privacy
description: What is on the blockchain, what the wallet sends and to whom, and what never leaves the device.
---

# Privacy

## What the blockchain shows

Epic Cash uses Mimblewimble. On many blockchains anyone can look up an address and see its balance
and history. On Epic Cash:

- **No addresses on the blockchain.** The Epicbox address only tells Epicbox where to deliver
  messages.
- **No amounts on the blockchain.** Amounts are hidden with cryptography, and the network can still
  check that no coins were created out of nothing.
- **Notes stay off the blockchain.** A message added to a send goes only to the other wallet.

## What leaves the device

The [privacy policy](https://btlabs.uk/privacy/) has the full list and how long BT LABS keeps logs.

| To | What | Why |
| --- | --- | --- |
| The node (default `node.epiccash.com`) | which outputs the wallet asks about, transactions to post; the IP address | balance, confirmations, sending |
| The Epicbox server (default `epicbox.btlabs.uk`) | encrypted payment messages; the IP address | Epicbox payments |
| The other wallet | the payment messages, and your note if you add one | every payment |
| `status.btlabs.uk` | a request for the server list and its state, and for the signed price list (all currencies, so the server does not learn yours; the chart asks for one currency's history); on the desktop also your public IP address and a port check for HTTP receiving | the server lists and the value in a currency; a status switch and a price switch turn the first two off. See [Prices and currencies](prices.md) |
| The update feed (`epiccash.btlabs.uk`, GitHub) | a request for the signed update information | in-app updates; not in store builds |
| GitHub (`btlabs.json`) | a request for the signed settings file from BT LABS | donation and server details |
| `support.btlabs.uk` | a problem report, only when you send one | **Report a problem** shows what is sent |
| Linked devices' servers | encrypted notices between your own devices | only with [Linked devices](linked-devices.md) on |

With [Tor](tor.md) on, these requests go through Tor, so they do not see your IP address. Requests
to a node or Epicbox server on this computer or your local network stay direct. In
[Node only](network-modes.md#node-only) the wallet reaches only the node in use; in
[Kill switch](network-modes.md#kill-switch) it reaches nothing.

## What an Epicbox relay keeps

A relay sees the wallet's IP address while it is connected, unless [Tor](tor.md) is on. It holds the
encrypted payment message until the other wallet collects it, 7 days at most.

On the BT LABS relays (`epicbox.btlabs.uk`, `epicmail.btlabs.uk`, `icpepicbox.btlabs.uk`):

- The relay software writes no client IP address, network prefix or shortened wallet address to its
  logs. Its database holds no IP addresses either.
- The web server keeps no access log for these names. Its error log can record a client IP address
  when a request to the relay fails, and the general access log can record a plain-HTTP request that
  is only redirected to HTTPS. These logs are deleted after 14 days.
- The relay log keeps message ids, sizes, results and timing for 14 days. The system journal keeps
  7 days; journal entries written up to and including 7 December 2026 can still hold addresses
  until they age out, by 14 December 2026.

Relays run by others choose their own settings and may log IP addresses. See the
[privacy policy](https://btlabs.uk/privacy/) for the full list.

## What never leaves the device

- The recovery phrase and the keys. They are kept in the Android Keystore, the iOS Keychain, or on
  the desktop in a vault file encrypted under the wallet password.
- Contacts, wallet names, labels and notes. They are in the [wallet data file](backups.md) only
  when you export one.
- The clipboard. The wallet reads it when you press Paste or use a paste action, and does not store
  or log it.

The apps contain no advertising or analytics code, and no push notifications.

## Logs and problem reports

Logs stay on the device. **Report a problem** sends a description. Logs go along only if you attach
them, with the recovery phrase, PIN, keys, passwords, slates and amounts removed first. The logs
name the servers the wallet used (nodes and Epicbox relays, your own included) and show wallet
addresses by their first 6 and last 4 characters, so support can see which server failed and
why. The report screen shows what is sent before you send it.
