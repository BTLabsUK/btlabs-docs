---
title: Developer guide
description: The three repositories behind BT Wallet, and where to start reading.
---

# Developer guide

LEPIC is an Epic Cash client library and command-line wallet written in Rust. BT Wallet, one
Flutter app for desktop and phone, is built on it. Three repositories, all under the Apache License 2.0:

| Repository | Language | What it is |
| --- | --- | --- |
| [wallet-for-epic](https://github.com/BTLabsUK/wallet-for-epic) | Dart, Flutter | The app: desktop and phone interfaces, build and release scripts |
| [lepic-flutter](https://github.com/BTLabsUK/lepic-flutter) | Dart, Rust glue | The Flutter binding: the Dart API over LEPIC and the native build hook |
| [lepic](https://github.com/BTLabsUK/lepic) | Rust | LEPIC: the wallet engine, its crates, the `lepic` CLI and service API, and the FFI API |

```text
 BT Wallet, desktop and phone   (wallet-for-epic, Flutter)
                 |
                 |  package:lepic
                 v
        lepic-flutter   (Dart API, flutter_rust_bridge, build hook)
                 |
                 |  liblepic_ffi  (.so / .dll / .dylib)
                 v
        LEPIC   (Rust crates: engine, keys, slates, Epicbox, node, Tor, storage)
                 |
     node  ·  Epicbox relay  ·  other wallets (HTTP, Tor, files)
```

The app pins exact commits of lepic-flutter and LEPIC, and the binding pins the same LEPIC commit,
so every build names the code it was made from.

## Where to start

- **Understand it:** [Architecture](architecture.md), then [LEPIC](lepic.md) and
  [lepic-flutter](lepic-flutter.md).
- **Trust it:** [Security model](security-model.md), [Decisions](decisions.md) (the ADRs) and
  [LEPIC and upstream](upstream.md).
- **Use the price data:** [Rates API](rates-api.md), the open signed price files.
- **Take payments:** [Taking payments](merchants.md) for a shop or an exchange.
- **Build it:** [Build from source](build/index.md) and
  [Development environment](dev-environment.md).
- **Change it:** [Testing](testing.md), [Contributing](contributing.md) and
  [Releases](releases.md).

## Epic Cash itself

The Epic Cash node, the reference wallet, the Epicbox relay protocol, slates and the APIs are
documented on the [Epic Cash Developer Hub](https://devdocs.btlabs.uk). These pages cover only the
BT LABS wallets and their core.

## Status

Beta. LEPIC is `0.y.z`: its APIs still change. Report security issues privately; see
[Security](../security.md).
