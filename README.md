# Vistolio

**Track every investment in one app.** Stocks, funds, crypto and gold, all in Thai baht, with your data kept on your own phone.

Vistolio is an Android app for recording and tracking a personal investment portfolio. You record the buys, sells and dividends you actually made, and the app fetches the latest prices to work out your portfolio's value, profit/loss and allocation in Thai baht. No account sign-up and no brokerage connection needed.

![Vistolio infographic](infographic/infographic-en.png)

Latest version: **1.2.2 (build 5)**. The app's interface is in Thai.

---

## Features

- **Multiple portfolios**: up to 10, each with its own name and colour. View one at a time or all together.
- **Profit/loss in baht**: total value, cost, realised profit, cumulative dividends and today's change. Foreign currencies are converted to baht automatically.
- **Allocation**: pie chart by asset or by group, a value history chart, and a **Notes** tab for dated notes.
- **Many asset types**: Thai stocks, foreign stocks and ETFs, crypto, gold (Thai gold bars and world gold), Thai mutual funds, and assets you price yourself.
- **Watchlist**: 10 pages. Choose whether rows show price, % change, P/E, P/B or dividend % yield. Export and import your lists.
- **Dividend calendar**: dividends for your holdings are fetched automatically. The calendar follows the **actual payment date**, Thai mutual funds show the **book closing date** instead of XD, and you confirm each payment when the money arrives.
- **Radar price alerts**: set "rises to" / "falls to" targets. The app checks while it is open and in the background.
- **PDF reports**: monthly/yearly portfolio reports, dividend reports and period comparisons. Save them to your phone or share them via LINE or email.
- **App lock**: fingerprint, face, or your phone's PIN/pattern.
- **Backup and moving phones**: export to a file and import on a new phone. The app also makes an automatic copy before deleting or importing.

---

## User manual

| | Read online | PDF |
|---|---|---|
| **English** | [manual-en.md](docs/manual-en.md) | [manual-en.pdf](docs/manual-en.pdf) |
| **ภาษาไทย (Thai)** | [manual-th.md](docs/manual-th.md) | [manual-th.pdf](docs/manual-th.pdf) |

A Thai infographic is also available: [infographic.png](infographic/infographic.png)

---

## Download and install

Requires **Android 7.0 or later** (there is no iPhone version yet).

1. On your phone, open the [v1.2.2 release page](https://github.com/onnono19/vistolio-app/releases/tag/v1.2.2).
2. Under **Assets**, tap the APK file (app-release.apk) to download it.
3. Open the downloaded file from the notification bar or from your **Files / Downloads** app.
4. If the phone says installs from this source aren't allowed, tap **Settings** and turn on **Allow from this source** (install unknown apps) for the browser or file app you used.
   - Android 7: go to **Settings > Security > Unknown sources**.
5. Go back and tap **Install**, then open the app.
6. On first launch the app asks permission to show notifications. Allow it if you want Radar price alerts.

**Updating:** download the new APK and install it over the old one. Your data stays. (If the phone reports a package conflict, back up your data first and contact the developer. Don't uninstall the app.)

> Google Play Protect may warn that the app didn't come from the Play Store. This is normal for an APK you download yourself. Only download it from this repository's Releases page.

---

## Your data stays on your phone

- Portfolios, transactions, your profile and your SEC API key are stored only on your phone. Nothing is uploaded to the developer's servers.
- The app sends only asset names/symbols to its price sources (Yahoo Finance, Thailand's SEC, thai-gold-api).
- No sign-up, no brokerage connection, and the app never trades for you.
- Your data doesn't follow you if you uninstall the app or change phones, so **export / back up** regularly (Settings > Data and backup).

---

## Disclaimer

Vistolio is a tool for recording and tracking your portfolio only. **It is not investment advice.** Prices, dividends and other data come from third-party sources and may be delayed, inaccurate or incomplete. Check official sources before making decisions. The developer is not responsible for any loss arising from use of the data in the app.

This repository contains only the downloadable app files and documentation. It does not contain source code.
