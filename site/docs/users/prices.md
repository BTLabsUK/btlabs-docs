---
title: Prices and currencies
description: How to choose the currency BT Wallet shows values in, what the price page shows, what an old price means, and where prices come from.
---

# Prices and currencies

BT Wallet can show what an amount of EPIC is worth, in about 160 currencies, seven major coins,
gold and silver. The value appears under amounts. EPIC amounts always show, in EPIC.

Prices come from BT Labs, not from a third party. The wallet downloads one signed price list for all
currencies, so the server never learns which one you chose.

## Choose a currency

- **Phone:** **Settings › Appearance › Currency**.
- **Desktop:** **Settings › Appearance › Currency**, or the price in the status bar, which opens
  the price page where the same currency field is at the top.

The list has five parts: **Favourites** (only when you have starred one), **Popular**,
**All currencies**, **Cryptocurrencies** and **Metals**. Each row shows a flag or coin mark, the name in the
language of the app, the code and the price of 1 EPIC. A tick marks the chosen one.

Names are in the six languages of the app. A currency that has no rate at the moment shows
**No rate now** and cannot be chosen.

### Search

The field at the top takes a **Name or code**. It matches the code, the name in the app's language,
the English name and the symbol. Accents do not matter: `zloty` finds Polish złoty. When nothing
matches, the list says **No currency found**.

### Favourites

The star at the end of a row adds the currency to **Favourites**, which stay at the top of the list
and on the price page. Another press on the star removes it. Choosing a currency does not star it.

## The price page

The price page is called **EPIC price**. It shows the price of 1 EPIC, the change, the time of the
price and a chart.

- **Phone:** the first row of the currency list (**Settings › Appearance › Currency**) shows
  `1 EPIC = …`, the change and a small chart. Press it to open the page.
- **Desktop:** press the price in the status bar, or the price line on Overview. The page opens as a
  window. **Esc** closes it.

The chart has five ranges: **1D**, **7D**, **30D**, **1Y** and **All**. Drag along the chart on the
phone, or move the pointer over it on the desktop, to read the price at a point; on the desktop
**←** and **→** move the point. A gap in the data is a gap in the line.

Below the chart are **Balance value**, **High** and **Low** of the range, **Volume, 24 hours** and
**Markets**, the number of exchange markets behind the price. **Favourites** lists your starred
currencies with the price of 1 EPIC in each. **Edit** opens the currency list, and **Add favourites**
does the same when there are none. Pressing a favourite on this page changes the currency the page
shows. The currency used for values stays as set under Settings.

**Change currency** opens the currency list: it is the chip beside the price on the phone, and the
currency field at the top on the desktop.

## When a price is old

An old price stays on screen with a clock mark and the time of the price, until a newer one arrives.
The words say when the price is from, not why it is old.

| Words | Meaning |
| --- | --- |
| **Not updated since 13:05** | The wallet's latest price list is more than 30 minutes old. |
| **No market data since 14:02** | The exchanges have given no usable EPIC price for 30 minutes. The last price is kept. |
| **EUR rate from 24 Nov** | The rate for this currency is from that day. See below. |
| **Last price from 30 Nov** | The held price list is too old to use. Values are hidden. |
| **Limited market data** | The price rests on one market, or two that disagree. It is shown beside the time on the price page. |

A time on another day is written as a date.

How long a price may be old:

- **The EPIC price.** After 30 minutes the wallet marks it **Not updated**. After 24 hours the
  value of balances in a currency is hidden. EPIC amounts always show.
- **A currency rate.** Rates of national currencies change on business days. A rate up to 4 days old
  is normal, which covers weekends and holidays. After 4 days the rate may be outdated and is
  marked with its date. After 14 days the currency is not offered.

The wallet also tells when there is nothing to show: **No price right now** (the desktop status bar
says **No price**), **No price yet** with **Prices load when the wallet is online.**, or **No rate
for** the chosen currency with **Choose currency**.

## Where prices come from

BT Labs runs a rates service. Every minute it collects prices, checks them, stores the history and
publishes signed files. The wallet checks the signature of each file before using it.

- **EPIC:** the NonKYC markets EPIC/USDT and EPIC/XMR.
- **Coins:** Coinbase Exchange, Kraken and Bitstamp.
- **Currency rates:** Frankfurter, which is checked against the European Central Bank and the
  National Bank of Poland.

Names, symbols and decimal places of currencies come from Unicode CLDR and SIX (ISO 4217). Flags are
from flag-icons. Open **About › Licences** in the app for the full list.

The files are open to everyone: see the [Rates API](../developers/rates-api.md).

## Privacy

- The wallet downloads the whole price list, so the server cannot tell which currency you chose. The
  choice stays on the device.
- Only the chart asks for one currency's history. It does so when the price page opens.
- The app talks to no other company for prices.
- Prices go over [Tor](tor.md) when the [connection mode](network-modes.md) uses Tor.
  In Node only and Kill switch no price is requested.

More in [Privacy](privacy.md).

## Turn prices off

Turn off **Show prices** under **Settings › Appearance**. The wallet then makes no price requests,
shows no values under amounts, and removes the price from the status bar and the price page. The
**Currency** row stays, greyed, with **Show prices is off**. Turning prices on again shows the notice
**Prices come from BT Labs. The whole price list is fetched, so the chosen currency stays on this device.**
