---
title: LEPIC
description: "LEPIC, the Epic Cash client library and command-line wallet in Rust: the lepic CLI, the service API, the crates and the FFI."
---

# LEPIC

:::warning Alpha
LEPIC is alpha and not ready for production use. Commands, the API and data formats can change between versions without a migration path.
:::

Welcome to LEPIC, a light wallet for Epic Cash. It creates and restores wallets, sends and receives
EPIC, takes payments through epic1 addresses and links, and exchanges transactions with people who
use the standard `epic-wallet`. It asks an Epic node for chain data, so it does not mine or store
the chain. No earlier knowledge of Epic is needed to try it.

There are four ways to use it:

| Way | Use it when |
|---|---|
| The [`lepic` command-line wallet](lepic/cli/index.mdx) | You want to try the wallet in a terminal or drive it from scripts. |
| `lepic serve`, with its [wallet API](lepic/api/v1/index.mdx) | A bot, shop or service needs a running wallet with a local HTTP API (`/api/v1`, webhooks). Unix only. |
| The Rust crates | You want the wallet inside your own Rust program (see [LEPIC from Rust](#quick-start-lepic-from-rust)). |
| The FFI library `lepic-ffi` | You build a desktop or mobile app, through [lepic-flutter](lepic-flutter.md). BT Wallet is built on it. |

The quickest first step is the CLI: [the CLI guide](lepic/cli/index.mdx) starts with building it and
creating a wallet, and [the recipes](lepic/recipes.mdx) give a command and an API call for each task.

Repository: [github.com/BTLabsUK/lepic](https://github.com/BTLabsUK/lepic).
Version documented here: 0.6.2. Licence: Apache-2.0. Rust edition 2024, toolchain pinned in
`rust-toolchain.toml`.

## The `lepic` command-line wallet

`lepic` is a light Epic Cash wallet for the terminal. It keeps keys and history on the machine,
asks an Epic node for chain data, and exchanges transactions with other wallets, `epic-wallet`
included, through slate files, an Epicbox relay, or HTTP or Tor. With epic1 addresses and paired
contacts it exchanges sealed slates through mailboxes. It does not mine or store the chain.

```bash
cargo xtask install   # build and install to ~/.local/bin/lepic
lepic wallet init     # create a wallet and show its recovery phrase
lepic wallet info     # balances, from the node
```

| Command group | Examples |
|---|---|
| `wallet` | `init`, `restore` (with `--from-height`), `import-seed`, `import-history`, `info`, `address`, `scan` |
| `tx` | `send`, `receive`, `finalize`, `post`, `list`, `show`, `cancel`, `resend`, `recover` |
| `invoice` | `issue`, `pay`, `list` |
| `epicbox` | `listen`, `drain`, `status` |
| `http`, `tor` | `listen`; `tor address` |
| `node` | `status` |
| `contact` | `invite`, `accept`, `list`, `check`, `move`, `move-home`, `allow-invoices`, `invoice`, `collect` |
| `epic1` | `address`, `link`, `read`, `pay` (repeatable `--mailbox`, `--require-proof`) |
| `proof` | `export`, `verify`: the payment proof of a payment to an epic1 address |
| `mailbox` | `list`, `add` (`--anyway`), `remove`, `probe` |
| `profile` | `show`, `set`, `domain` |
| `serve` | Unix only. Holds the wallet open and answers the wallet API (`/api/v1`) on a local socket; many other `lepic` commands on that wallet go through it, the rest stop with exit code 5 |
| `shell` | Opens the interactive shell, which `lepic` with no command also opens at a terminal |

`lepic tx send --to` takes any recipient, and the address decides the protocol: an Epicbox address
or a listener URL gets the classic exchange, and an epic1 address or link gets the payment
`lepic epic1 pay` makes. The two are compared in [Legacy transactions](legacy-transactions.md) and
[epic1](epic1.md).

`lepic tx cancel TX_ID` asks the Epicbox relay to cancel the transaction first, when it was
sent through a relay that speaks protocol 3.1.0, and then cancels it in the wallet.
`--local-only` skips the relay. With `--output json`, `relay` says what the relay answered:
`cancelled`, `not_found_or_not_participant`, `no_relay_id`, `unsupported` or `failed` (with
`relay_error`). A cancellation the relay reports from the other party changes
nothing here: `epicbox listen` and `epicbox drain` acknowledge it and keep the transaction as it
is. A send the relay refuses because it was cancelled exits with code 7, and
`lepic serve` reports it as the error code `cancelled_on_relay`. A cancel asks the chain first, and `outcome`
says what happened: `cancelled`, `already_cancelled`, or `spent_elsewhere` when another wallet on
the phrase spent its coins. A send that left the wallet is not cancelled: a posted send, or a
finalized one with a push the node did not refuse, or a payment of an invoice this wallet signed
(the issuer may still post it). It exits with code 7 and a hint naming
`tx recover`. `tx recover` prints `outcome` `recovering`, or `spent_elsewhere` with exit code 0. An invoice not yet signed, and an invoice this wallet issued, are cancelled plainly.
`POST /payments/{id}/cancel` in `lepic serve` refuses such a send with 409 `use_recover`, and its
`actions` list no `cancel`; otherwise it cancels in the wallet, then asks the relay once, and the
relay's answer does not change the result. `lepic wallet scan` from height 0 prints a `report` of
the payments still open and what it did with each: listed, cancelled, confirmed, spending back, or
kept with a reason.

Every push of a transaction goes through the stem phase unless the setting `fluff` (`LEPIC_FLUFF`, `config.toml`) is on, which pushes to all peers at once. `--fluff` does the same for one command: `tx send`, `tx finalize`, `tx post`, `tx resend`, `tx recover`, `wallet consolidate`, the in-person finalize and `contact open-sealed`. In Rust the wallet's value is `Wallet::set_push_propagation(Propagation)` and `Wallet::push_propagation()`; it is `Stem` on every open and is not stored. In `lepic serve` the body field `fluff` does the same on `POST /payments`, `/payments/{id}/post`, `/payments/{id}/deliver`, `/payments/{id}/recover`, `/open` and `/outputs/consolidate`. A choice made per call wins; otherwise the wallet's value applies. A call that does not post the transaction itself refuses the choice: a send whose answer comes later (a file, a contact, a mailbox address), an invoice, a payment to an epic1 address. There the choice goes to the call that takes the answer, or to the setting. The protocol
is described in
[docs/compat/epicbox.md](https://github.com/BTLabsUK/lepic/blob/main/docs/compat/epicbox.md).

The CLI runs on Linux, macOS and Windows. `lepic serve` needs Unix sockets, so it is Unix only: on
Windows it exits with code 5, and the shell has no `serve start`.

A service that takes payments through `lepic serve` credits a received payment when it is `final`
(`final: true`, or the event `payment.confirmations_reached`), which happens after
`final_confirmations` confirmations (default 6), a number the service sets. `confirmed` means one
confirmation. A confirmed transaction that a reorganisation removes within 1,440 blocks of its
confirmation goes back to `posted`, `received` or `sent` and raises `payment.state_changed`; a
`payment.confirmations_reached` already sent is not taken back. A send the payee declines is erased
by the payer's wallet: it has no record and nothing to cancel. The API answers 404
`payment_declined` with `declined_at`, also for a repeat `POST /payments` of that send; the CLI
exits with code 6 and the JSON error has `code` `payment_declined`. A send cancelled before any
route took its slate reads `delivery.state` `uncertain` with `undelivered: true` and keeps its
`delivery.error`. The default send cutoff is 10,080 blocks (7 days), set per wallet
(`send_ttl_blocks`) or per send (`--ttl-blocks`).

`lepic serve` sends to an onion address with the tor binary named in the settings. It answers 400
when the settings name none or only a running tor's SOCKS address, and 500 `config` when the
binary is missing. A payment made through an epic1 address or link shows `via: link`, with the
address as the counterparty `address`. A webhook or `GET /events` read with a `types` filter also
gets `events.skipped`, so such a filter holds at most 31 patterns unless it names `events.skipped`
or `events.*`. `epicbox listen` and `tor listen` refuse with the connection mode `offline` (exit
code 3). A slate whose id names a payment the wallet made is refused as a receive. The API
contract is version 2.0.0.

The interactive shell asks for the password once, keeps the wallet open and takes `lepic`
commands without `lepic`. A status line under the input shows the wallet, balance, height,
network, Tor and the API. Tab completes commands and options; a send shows a review and asks
before it goes. Addresses, epic1 links and invites are drawn as QR codes under their text
(`--qr` outside the shell), and an epic1 payment ends with a short seal animation that does not
hold the send back. The wallet locks when it is idle (`shell_idle_lock_minutes`). On Linux and
macOS, `serve start` and `serve stop` run the wallet API inside the session; on Windows the
shell runs without serve.

Settings come from a flag, an environment variable (`LEPIC_*`), the config file
`~/.lepic/config.toml`, or the default, in that order. Servers come from `~/.lepic/settings.toml`,
written on first use; timeouts and limits are compiled in from `lepic-config.toml`. There is no password argument: the password comes from the file `LEPIC_PASSWORD_FILE` names,
`LEPIC_PASSWORD`, a hidden prompt, or one line of standard input. Plain
`http://` and `ws://` are accepted only for a loopback host.

| Page | Contents |
|---|---|
| [CLI guide](lepic/cli/index.mdx) | Start here, a command for each job, the everyday commands, every command by group |
| [Recipes](lepic/recipes.mdx) | One task per recipe, as a command and as an API call |
| [Command reference](lepic/cli/reference.mdx) | Every command with its usage, examples and options |
| [Wallet API guide](lepic/api/v1/index.mdx) | The first request, the life of a payment, the endpoints by group |
| [API explorer](lepic/api/v1/explorer.mdx) | Every call of the wallet API with its parameters, bodies and schemas |
| [API reference](lepic/api/v1/reference.md) | The same calls on one page |

The same guides as plain Markdown are in the repository:
[docs/cli.md](https://github.com/BTLabsUK/lepic/blob/main/docs/cli.md),
[docs/recipes.md](https://github.com/BTLabsUK/lepic/blob/main/docs/recipes.md) and
[docs/api/README.md](https://github.com/BTLabsUK/lepic/blob/main/docs/api/README.md).

## Crates

| Crate | Role | I/O |
|---|---|---|
| `lepic-crypto` | Checked boundary over the vendored secp256k1-zkp library: commitments, Bulletproofs, aggregate signatures, ECDSA, ECDH | none |
| `lepic-primitives` | Serialization, hashing, transaction types, weights and fees, per-network chain parameters | none |
| `lepic-keychain` | Mnemonic to seed, BIP32, key paths, switch commitments, the seed vault, the app data file format | none |
| `lepic-slate` | The slate model and codec registry | none |
| `lepic-legacy-slate` | The V2 and V3 JSON slate codecs `epic-wallet` reads and writes | none |
| `lepic-native-slate` | The binary `lepic.v1` slate between LEPIC wallets | none |
| `lepic-seal` | Sealed envelopes (HPKE) | none |
| `lepic-contact` | Contact pairing formats (RFC 0002): invites, cards, the pairing words check | none |
| `lepic-node` | Client for the node's foreign JSON-RPC API, with strict response checks | network |
| `lepic-store` | SQLite storage behind repository traits, migrations, the database encrypted at rest | disk |
| `lepic-transport` | Transport traits, registry, format policy, the file transport | disk |
| `lepic-epicbox` | Epicbox addresses, message crypto, relay client, `mux/1` push sessions | network |
| `lepic-epic1` | The epic1 address and payment link (RFC 0003) | none |
| `lepic-peer` | The epic1 inbox endpoint `/api/v1/inbox` and its client | network |
| `lepic-legacy-rpc` | The `epic-wallet` foreign API over HTTP: client and listener | network |
| `lepic-tor` | Tor: onion v3 addresses and the wallet's onion key, a tor child process per wallet, SOCKS5 | network, process |
| `lepic-wallet` | The engine: accounts, selection, send, receive, finalize, cancel, scan, refresh, events | through ports |
| `lepic-methods` | The file, http, tor and epicbox transaction methods | through ports |
| `lepic-wallet-contacts` | Contacts on top of the engine: pairing, mailboxes, sealed slates, invoices, epic1 payments | through ports |
| `lepic-telemetry` | `tracing` subscribers for the hosts, redaction helpers | stderr, files |
| `lepic-cli` | The `lepic` binary | all |
| `lepic-ffi` | The FFI API, built with flutter_rust_bridge; the library Flutter apps load as `liblepic_ffi` | all |

`xtask` holds the build, check, vector and packaging commands (`cargo xtask check`,
`cargo xtask mobile` for the FFI libraries, and others).

Three folders sit outside the product workspace. `conformance/` and `fuzz/` each have their own
`Cargo.lock`.

- `conformance/` runs the reference `epic-wallet` and node code to generate golden test vectors
  and to run differential tests. It is the only place those crates appear.
- `fuzz/` holds the fuzz targets for parsers of untrusted input.
- `interop/` runs LEPIC against real `epic-wallet` binaries, a node and an Epicbox relay on a
  private test network.

### Notes

- **Pure crates** (`lepic-crypto`, `lepic-primitives`, `lepic-keychain`, `lepic-slate`,
  `lepic-contact`) may not depend on Tokio or the filesystem, read a clock, or create their own
  randomness. Callers pass an RNG and the time in.
- **Feature code kept out of the money core.** Contact pairing lives in `lepic-wallet-contacts`,
  which drives the engine through its public calls and the hooks of `lepic_wallet::extension`. Nothing in consensus, keys of
  funds or the slates `epic-wallet` reads depends on it, so a review of the money core can leave
  it out.
- **No Epic crates.** LEPIC ports the behaviour it needs from the Epic node and `epic-wallet`
  instead of depending on them. See [Upstream compatibility](upstream.md).

## Allowed dependency edges

The edges below are the only ones allowed between LEPIC crates, for normal and build
dependencies. `cargo xtask deps-check` reads the list from LEPIC's `docs/architecture.md` and
enforces it; any other edge needs a new ADR. An edge is allowed, not required: `lepic-wallet`
uses neither `lepic-legacy-rpc` nor `lepic-tor`.

```text
lepic-crypto      -> (external only)
lepic-primitives  -> lepic-crypto
lepic-keychain    -> lepic-crypto, lepic-primitives
lepic-slate       -> lepic-crypto, lepic-primitives
lepic-native-slate -> lepic-slate, lepic-crypto, lepic-primitives
lepic-seal        -> (external only)
lepic-contact     -> lepic-seal
lepic-node        -> lepic-primitives, lepic-crypto
lepic-store       -> lepic-primitives
lepic-legacy-slate -> lepic-slate, lepic-crypto, lepic-primitives
lepic-transport   -> lepic-legacy-slate, lepic-slate, lepic-primitives, lepic-crypto
lepic-epicbox     -> lepic-transport, lepic-slate, lepic-crypto, lepic-primitives
lepic-epic1       -> lepic-contact, lepic-epicbox, lepic-crypto, lepic-primitives
lepic-peer        -> (external only)
lepic-legacy-rpc  -> lepic-transport, lepic-slate
lepic-tor         -> lepic-legacy-rpc
lepic-wallet      -> lepic-contact, lepic-store, lepic-node, lepic-transport, lepic-legacy-slate, lepic-slate, lepic-keychain, lepic-crypto, lepic-primitives
lepic-methods     -> lepic-wallet, lepic-transport, lepic-epicbox, lepic-legacy-rpc, lepic-legacy-slate, lepic-tor, lepic-node, lepic-slate, lepic-keychain, lepic-crypto, lepic-primitives
lepic-wallet-contacts -> all crates above
lepic-telemetry   -> (external only)
lepic-cli         -> lepic-wallet, lepic-wallet-contacts, lepic-methods, lepic-telemetry, lepic-epicbox, lepic-transport, lepic-node, lepic-store, lepic-keychain, lepic-primitives
lepic-ffi         -> lepic-wallet, lepic-wallet-contacts, lepic-methods, lepic-telemetry, lepic-epicbox, lepic-tor, lepic-transport, lepic-node, lepic-store, lepic-keychain, lepic-primitives
```

Any crate may take `lepic-telemetry` as a dev-dependency for log-capture test helpers, and
`lepic-wallet` takes `lepic-wallet-contacts` as one so the contact tests run on the engine's
test harness.

## The `tor` feature

`lepic-ffi` has a default cargo feature `tor`, which pulls in `lepic-tor` and everything that
uses it. Built without it, no tor controller, SOCKS client, onion service or Tor transport is
compiled in:

```bash
cargo xtask mobile --package --no-tor
```

The API stays the same in both builds, so one generated binding serves both. Without Tor:

- `start_tor`, `refresh_tor`, `onion_address`, `previous_onion_address`, `send_tor` and
  `resend_tor` fail with `Unsupported`.
- `tor_status` is `Off`; `epicbox_over_tor`, `epicbox_through_tor` and `node_over_tor` read
  `false` and the setters change nothing, so the relay and the node are always reached directly.
- `validate_onion_address` is `false` for every address.

`cargo xtask mobile --package` writes a `FEATURES` file next to each library so the binding's
build hook can tell the two builds apart. `lepic-cli` always keeps Tor. The app's switch for this
build is described on the [lepic-flutter](lepic-flutter.md#without-tor) page.

## Quick start: LEPIC from Rust

LEPIC needs Rust and a C compiler. It is not on crates.io yet, so take it from git:

```toml
[dependencies]
lepic-wallet = { git = "https://github.com/BTLabsUK/lepic" }
lepic-primitives = { git = "https://github.com/BTLabsUK/lepic" }
```

Read a slate from `epic-wallet` without opening a wallet:

```rust
use lepic_primitives::params::Network;
use lepic_wallet::slate::{CodecRegistry, MediaType, V2JsonCodec, V3JsonCodec, WireSlate};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let path = std::env::args().nth(1).ok_or("usage: inspect <slate.json>")?;
    let json = std::fs::read_to_string(path)?;

    // The legacy JSON formats epic-wallet reads and writes, with mainnet's minimum fee.
    let base_fee = Network::Mainnet.params().default_base_fee();
    let mut codecs = CodecRegistry::new();
    codecs.register(Box::new(V3JsonCodec::new(base_fee)))?;
    codecs.register(Box::new(V2JsonCodec::new(base_fee)))?;

    // A malformed slate is meant to give a typed error, not a panic.
    let slate = codecs.decode(&WireSlate::text(MediaType::JSON, json))?;
    println!(
        "{} {:?}: amount {}, fee {} (base units)",
        slate.id(),
        slate.stage(),
        slate.amount().value(),
        slate.fee().value(),
    );
    Ok(())
}
```

The full wallet (create or restore, scan, send and receive) is the `lepic-wallet` engine with its
ports. A Flutter app uses it through [lepic-flutter](lepic-flutter.md).

## Background and network changes

`EpicWallet` has three synchronous calls that control the relay sockets:

| Call | Use |
|---|---|
| `pause_network` | when the app goes to the background and nothing waits on the relay |
| `resume_network` | when the app comes back |
| `reconnect_network` | after a change of network, where the system may have cut a socket without a sign of it |

`pause_network` closes every relay socket of the wallet and keeps them closed until
`resume_network`: the mailbox sessions of payments and contacts, and the listener's. The
sessions, their mailboxes and the listener's subscription stay. They report `Paused`
(`EpicboxSessionState::Paused`, `ListenerEventKind::Paused`, `TransportState::Paused`) and no
`Disconnected`. The mail check starts no network work while paused.

`resume_network` connects every socket at once, with no wait from earlier failures. The listener
reports `Connected`, and the mail check runs one tick. `reconnect_network` closes every relay
socket and dials it again at once. Mail is not lost: the mailboxes hold it for the next socket.

Node connections and Tor are not paused, and a send still posts. Pausing when already paused,
resuming when not paused, and `reconnect_network` while paused do nothing. All three do nothing
on a locked wallet, and a lock ends a pause. The three calls turn
`lepic_epicbox::NetworkPause`, the switch every relay client of a wallet shares.

The log records `network paused` (with the number of open mailbox sockets), then one `network
paused a mailbox session` line per session with its `mailbox_host`, `group` and `state`, and
`network resumed` and `network reconnect`. A call that does nothing logs `network pause ignored`,
`network resume ignored` or `network reconnect ignored` with its `reason`: `locked`,
`already_paused`, `not_paused` or `paused`. A socket closed for a pause or a reconnect is logged with the loss code
`paused` or `reconnect` and counts no lost connection.

## Related pages

- [Architecture](architecture.md): the layers, ports and main flows.
- [Dependencies](dependencies.md): the dependency policy and the main crates.
- [Architecture decisions](decisions.md): the ADRs.
- [Contributing](contributing.md): how changes are made and checked.
