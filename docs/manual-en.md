# Vistolio User Manual (version 1.2.2)

This manual walks through the app screen by screen, for Vistolio 1.2.2 (build 5) on Android 7.0 or later.

> The app's interface is in Thai. In this manual, button and menu names are given in English, followed by the Thai label you see on screen in parentheses, for example **+ Transaction** (+ รายการ).
>
> Personal data in the screenshots is hidden: some digits of portfolio money amounts and unit counts are replaced with X, asset and portfolio names show only their first 2 letters, and the profile picture and API key are blurred.

## Contents

1. [App overview](#1-app-overview)
2. [Getting started](#2-getting-started)
3. [Watchlist and Favorites](#3-watchlist-and-favorites)
4. [Search and add assets](#4-search-and-add-assets)
5. [Portfolios and transactions](#5-portfolios-and-transactions)
6. [Dividends](#6-dividends)
7. [Radar price alerts](#7-radar-price-alerts)
8. [PDF reports and period comparison](#8-pdf-reports-and-period-comparison)
9. [Backup and moving your data](#9-backup-and-moving-your-data)
10. [Lock the app with fingerprint/PIN](#10-lock-the-app-with-fingerprintpin)
11. [Set up the SEC API key for Thai mutual funds](#11-set-up-the-sec-api-key-for-thai-mutual-funds)
12. [Other settings](#12-other-settings)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. App overview

The bottom menu has 5 tabs.

| Tab | What it is for |
|---|---|
| **Watchlist** | Assets you are watching (you don't need to own them) |
| **Portfolio** | Portfolios you actually hold: value, profit/loss, allocation, transactions and notes |
| **Dividends** | Dividend summary, calendar and list |
| **Radar** | Price alert rules and the alerts that have already hit their target |
| **Settings** | Display, security, notifications, data sources, asset groups and backup |

<p align="center"><img src="images/03-watchlist.png" width="220" alt="03-watchlist"> <img src="images/05-portfolio.png" width="220" alt="05-portfolio"> <img src="images/06-dividends-summary.png" width="220" alt="06-dividends-summary"></p>

The profile button in the top-left corner (on the Watchlist and Portfolio tabs) sets your name, picture and email. This is stored only on your phone and is not included in backup files.

On the Watchlist tab, pressing the phone's Back button asks you to confirm before the app closes. On the other tabs, Back returns you to the Watchlist.

**Price sources**

| Asset | Source |
|---|---|
| Thai stocks, foreign stocks, ETFs, crypto, world gold | Yahoo Finance (some markets are delayed by about 15 minutes) |
| Thai mutual funds | Thailand's Securities and Exchange Commission (SEC), API key required (see section 11). NAV is published once a day after the market closes |
| Thai 96.5% gold bars | thai-gold-api (buy-back price per baht-weight) |
| Assets you add yourself | You enter the price |

All values are shown in Thai baht, converted at the latest exchange rate. Cost uses the exchange rate on the purchase date.

---

## 2. Getting started

1. The first time you open the app, it asks permission to show notifications. Allow it if you want to use Radar.
2. If you hold Thai mutual funds, enter your SEC API key first (section 11). If you don't, you can skip this.
3. Go to the **Portfolio** tab and tap **Create first portfolio** (สร้างพอร์ตแรก). Give it a name, such as "US stocks" or "Crypto", and pick a colour.
4. Tap **+ Transaction** (+ รายการ) to record your first purchase (section 5.2).
5. Moving from an old phone? Go to **Settings > Data and backup > Import data from file** (Settings > ข้อมูลและสำรองข้อมูล > นำเข้าข้อมูลจากไฟล์), see section 9.

<p align="center"><img src="images/05-txn-form.png" width="260" alt="05-txn-form"></p>

---

## 3. Watchlist and Favorites

The Watchlist has **10 pages** (the page tabs along the top). Each page is a separate Favorites list, for example one page for Thai stocks and one for crypto.

### 3.1 Managing pages
- Tap a page name to switch pages. The number in brackets is how many items it holds.
- Tap the **pencil icon** in the header to rename the current page.
- **Press and hold a page name, then drag** to reorder pages.

### 3.2 Adding, removing and sorting items
- Tap the **+** button in the bottom-right corner to search for and add an asset (section 4).
- **Swipe an item to the left** to remove it. An **Undo** (เลิกทำ) button lets you bring it back straight away.
- In the **Sort:** (เรียง:) bar, choose **Manual** (เรียงเอง), **Name** (ชื่อ) or **% change** (%เปลี่ยน). With Manual, press and hold an item and drag it to reorder.
- Badges above the list count how many items are **up / down / unchanged** today.

<p align="center"><img src="images/03-watchlist.png" width="260" alt="03-watchlist"></p>

### 3.3 Choosing what each row shows
Open the **⋮ > Displayed fields** (⋮ > รายการที่แสดง) menu and tick what you want:
- Price, % change, change (amount)
- **P/E, P/B, dividend % yield** (stocks/ETFs only, from Yahoo Finance, fetched only when you tap refresh)

Tap the **refresh** icon to update prices and indicators.

<p align="center"><img src="images/03-watchlist-fields.png" width="260" alt="03-watchlist-fields"></p>

### 3.4 Asset detail screen
Tap an item in the Watchlist to see:
- The latest price, today's change and a price chart with selectable ranges
- The previous close (or the previous business day's NAV for funds), 52-week high/low, currency, and market or fund manager
- Indicators from Yahoo Finance (tap to fetch or refresh)
- **Your own references**, such as a link to the fund's website (kept for reference only, not used to fetch prices)
- The **bell** button, to set a price alert (section 7)
- The **Add to portfolio** (เพิ่มเข้าพอร์ต) button, which opens the transaction form with this asset already selected

<p align="center"><img src="images/03-asset-detail.png" width="260" alt="03-asset-detail"></p>

### 3.5 Exporting and importing Favorites
These are in **Settings > Data and backup** (Settings > ข้อมูลและสำรองข้อมูล).
- **Export / back up Favorites** (ส่งออก / สำรอง Favorite): choose **All pages** (ทุกหน้า) or **One page** (เฉพาะหน้า), then **Save to device** (บันทึกลงเครื่อง) or **Share** (แชร์) via LINE, email, Drive and so on.
- **Import Favorites from file** (นำเข้า Favorite จากไฟล์): accepts a Vistolio file or a plain list of symbols. Choose the pages in the file, then how to import:
  - **Add to current page** (เพิ่มเข้าหน้า (ปัจจุบัน)): merges into this page and skips items already there
  - **Put into empty pages** (ใส่ลงหน้าว่าง): each page in the file goes into its own empty page
  - **Replace all pages** (แทนที่ทุกหน้า): clears every Favorites page and uses the file instead (cannot be undone)

> The portfolio backup file (section 9) does **not** include Favorites. Export them separately.

---

## 4. Search and add assets

Type a name or symbol in the search box. Examples:

| You want | Type |
|---|---|
| US stocks | `AAPL`, `NVDA` |
| Thai stocks | Add `.BK` at the end, such as `PTT.BK`, `KBANK.BK` |
| Crypto | `BTC-USD`, `ETH-USD` |
| Thai mutual funds | The fund's short name, such as `UEV`, `K-USXNDQ-A` (SEC API key required first) |
| Search by company name | `Apple`, `Toyota` |

<p align="center"><img src="images/04-search.png" width="260" alt="04-search"></p>

**Can't find it?** Choose **Add asset manually** (เพิ่มสินทรัพย์เอง) and fill in:
- Symbol / short name, full name (optional), and currency (3-letter code such as THB or USD)
- Manual assets have no automatic price. Enter the price yourself on the asset's detail screen in your portfolio (section 5.4).

---

## 5. Portfolios and transactions

### 5.1 Managing portfolios
- You can create up to **10 portfolios**.
- Tap the **portfolio name** in the header to switch portfolios. Choose **All portfolios** (ทุกพอร์ต), or tick several portfolios to view them together.
- The **⋮** menu has **Compare periods** (เปรียบเทียบช่วงเวลา), **Create new portfolio** (สร้างพอร์ตใหม่), **Edit name / colour** (แก้ไขชื่อ / สีพอร์ต) and **Delete this portfolio** (ลบพอร์ตนี้).
- A portfolio's colour is used to outline its dividends in the list and calendar.
- Deleting a portfolio also deletes all its transactions, but the app makes a backup first. You can restore it from **Settings > Automatic copies** (Settings > สำเนาอัตโนมัติ).

<p align="center"><img src="images/05-portfolio-picker.png" width="260" alt="05-portfolio-picker"></p>

### 5.2 Recording a buy / sell
1. Tap **+ Transaction** (+ รายการ) in the bottom-right corner of the Portfolio tab.
2. Choose the **portfolio** and tap **Choose asset** (เลือกสินทรัพย์) to search for a stock, fund or crypto.
3. Choose an **asset group** (กลุ่มสินทรัพย์). The app suggests one; for example, foreign stocks are grouped by country automatically. Or tap **+ Add new group...** (+ เพิ่มกลุ่มใหม่...).
4. Choose **Buy** (ซื้อ) or **Sell** (ขาย).
5. Enter the **date** (วันที่), **number of units** (จำนวนหน่วย), **price per unit** (ราคาต่อหน่วย) and **fees + tax** (ค่าธรรมเนียม + ภาษี).
   - Thai gold bars: 1 unit = 1 baht-weight (15.244 g). World gold: 1 unit = 1 ounce.
6. If the currency isn't baht, check the **1 USD = ? THB** field (the rate on the transaction date, editable).
7. Add a **note** (หมายเหตุ) if you like, then tap **Save** (บันทึก).

You can't sell more than you hold on the sale date. The app adjusts quantities for stock splits.

The transaction form is shown in section 2.

### 5.3 The Portfolio tab
It has 3 sub-tabs:
- **Overview** (ภาพรวม): total value and today's change. Tap **Details** (รายละเอียด) for cumulative profit/loss, cost, realised profit and cumulative dividends (before tax). Below that: the **portfolio value history** chart, the **allocation** chart (switch between **Asset** (สินทรัพย์) and **Group** (กลุ่ม)), average indicators (P/E, P/B and yield, weighted by value), your holdings, and a **Sold out** (ขายหมดแล้ว) section.
- **Transactions** (รายการซื้อขาย): the full transaction history. Tap one to edit or delete it.
- **Notes** (หมายเหตุ): tap **+ Note** (+ หมายเหตุ) to write a dated note. Notes that fall inside a PDF report's period are included in that report.

Assets that don't have a price yet are left out of the total, and the app shows how many there are under the total.

<p align="center"><img src="images/05-portfolio.png" width="260" alt="05-portfolio"> <img src="images/05-portfolio-holdings.png" width="260" alt="05-portfolio-holdings"></p>

<p align="center"><img src="images/05-portfolio-allocation.png" width="220" alt="05-portfolio-allocation"> <img src="images/05-portfolio-txns.png" width="220" alt="05-portfolio-txns"> <img src="images/05-portfolio-notes.png" width="220" alt="05-portfolio-notes"></p>

### 5.4 Holding detail screen
Tap an asset in a portfolio to see units held, average cost, current value, profit/loss, share of the portfolio, cumulative dividends, a value history chart and the transaction history.

The **Your own data** section (labelled "กรอกเอง", always used instead of automatic data):
- **Manual price**: tap **Add price** (เพิ่มราคา). Use it when the source price is wrong or missing.
- **Note** and **additional references** (for example the fund manager's website or prospectus)
- **Dividend withholding tax %**, for example 10. Once set, the Dividends tab shows net amounts.
- **Asset group**

The **Remove this asset from the portfolio** button in the header removes it from this portfolio only. Other portfolios are not touched, and an automatic copy is made first.

<p align="center"><img src="images/05-holding-detail.png" width="260" alt="05-holding-detail"></p>

---

## 6. Dividends

### 6.1 Where dividends come from
- **Automatic**: tap the refresh icon on the Dividends tab to fetch dividends for the assets you hold.
  - Stocks/ETFs from Yahoo Finance: you get the **XD (ex-dividend) date** and the amount per share.
  - Thai mutual funds from the SEC: you get the **book closing date** and the **payment date** (when the SEC provides it).
  - Thai stocks don't have an automatic payment date yet. Edit the entry to add it yourself.
- **Manual**: on the Portfolio tab, tap **+ Transaction** (+ รายการ) and choose **Dividend received** (ปันผลรับ).

Amounts you enter yourself always take priority over automatic ones. All amounts are **before tax**; net amounts are shown once you enter a tax % on the holding detail screen.

### 6.2 Recording a dividend yourself
1. **+ Transaction** > choose the portfolio and asset > **Dividend received** (ปันผลรับ)
2. **Date** (วันที่): the date of the dividend event
3. **Payment date (optional)** (วันจ่ายจริง): the date the money arrived. If left blank, the app uses the date above.
4. Enter the **dividend per share** and **number of entitled shares** (the app fills in your holding), or enter the **dividend amount before tax** directly.
5. Tap **Save** (บันทึก).

### 6.3 Summary tab
- Totals for the **last 12 months**, **this year**, **last year**, and **not yet received (pending check)**. Choose the year (Buddhist Era) from the drop-down.
- Approximate **yield on cost** (12 months actually received, compared with current cost)
- A monthly chart (green bars = received, grey = not yet received), a yearly chart and a per-asset summary
- View all portfolios or only some

<p align="center"><img src="images/06-dividends-summary.png" width="260" alt="06-dividends-summary"></p>

### 6.4 Calendar tab
- **The calendar uses the payment date.** If an entry's payment date isn't known yet, it uses the book closing date or XD date instead.
- Each entry's outline colour is its portfolio's colour.
- Tap a date to see that day's entries and total. Tap the month name to pick a month/year, or tap **Go to this month** (ไปเดือนนี้).
- The **Actual payments (by payment date)** box shows **Paid this month**, **Paid this year** and **Upcoming payments**. Entries without a known payment date aren't counted here; the app tells you how many there are.

<p align="center"><img src="images/06-dividends-calendar.png" width="260" alt="06-dividends-calendar"></p>

### 6.5 Reading the dates on an entry
- The **payment date** is shown first.
- The event date is shown as **XD** for stocks/ETFs, and as the **book closing date** for Thai mutual funds (because the SEC has no real XD date).
- If there's no payment date yet, it says "(payment date not yet known)" (ยังไม่ทราบวันจ่ายจริง). Tap the entry to edit it and add the **payment date**.

### 6.6 Confirming that you've been paid
Automatically fetched dividends start as **Pending check (not counted as received)** (รอตรวจสอบ), shown in grey.
1. Check that the money really reached your account and the amount is right (tap the entry to fix the amount or payment date).
2. Tap the **circle icon on the left** of the entry. It changes to **Received (checked)** (รับแล้ว (ตรวจสอบแล้ว)), shown in green.
3. Tap it again to undo.
4. On the Calendar tab, **Check all this month** (ตรวจสอบทั้งเดือนนี้) confirms every pending entry in that month at once.

Pending amounts don't count as received dividends (the summary shows them as grey figures).

### 6.7 List tab
Shows every dividend entry, grouped by **All** (ทั้งหมด), **Asset group** (กลุ่มสินทรัพย์) or **Asset** (สินทรัพย์).

<p align="center"><img src="images/06-dividends-list.png" width="260" alt="06-dividends-list"></p>

---

## 7. Radar price alerts

Radar only sends alerts. It doesn't trade for you and doesn't connect to any brokerage account.

### 7.1 Setting an alert rule
1. Tap the **bell+ icon** in the top-right corner of the Radar tab, or the **bell** on an asset's detail screen.
2. Choose **which portfolio** the rule belongs to, or **Watchlist (no portfolio)**, then choose the asset. One rule belongs to one portfolio; if you hold the same asset in several portfolios, set a rule for each.
3. Choose **Rises to** (ขึ้นถึง) or **Falls to** (ลงถึง), then enter the **target price**.
4. Choose **Check/alert every** (ตรวจ/แจ้งทุก): a number of hours, or 1 day.
5. **Candle timeframe** (crypto and world gold): when set, the app also checks the high/low since the last check, so you don't miss a price that touched the target and came back.
6. **When the target is hit**: **Alert once** (แจ้งครั้งเดียว), which stops until you re-arm it, or **Alert again** (แจ้งซ้ำได้), which alerts again after one period if the price is still past the target.
7. Tap **Add alert** (เพิ่มการแจ้งเตือน).

<p align="center"><img src="images/07-radar-add.png" width="260" alt="07-radar-add"></p>

### 7.2 The Radar tab
- Counts of **alert rules / waiting / target hit / off**
- Sub-tabs **Events** (เหตุการณ์), the prices that have hit their target, with an unread count on the Radar icon, and **Alert rules** (กฎแจ้งเตือน), where you edit, pause, re-arm or delete rules
- View all portfolios or one at a time, and clear the event history
- **Portfolio alert mode**: **Special** (พิเศษ) pops up immediately and is also included in the summary; **Normal** (ปกติ); **Muted** (ปิดเสียง) only records the alert on the Radar tab, with no pop-up

<p align="center"><img src="images/07-radar-rules.png" width="260" alt="07-radar-rules"> <img src="images/07-radar-events.png" width="260" alt="07-radar-events"></p>

### 7.3 When the app checks prices
- **Every 5 minutes** while the app is open (a banner appears in the app when a target is hit)
- **About every 3 hours** in the background, even when the app is closed. Android chooses the exact time, so it may lag the real price. Rules set to check more often skip some rounds in the background.
- Set a timed **alert summary** and **Quiet hours** in Settings (section 12).

> If you don't get alerts while the app is closed, turn off **battery optimization** for Vistolio in the phone's settings. Some brands, such as vivo, may delay or stop background work.

---

## 8. PDF reports and period comparison

### 8.1 Portfolio report
1. On the **Portfolio** tab, tap the **PDF** icon in the header.
2. Choose the **portfolio** (or all portfolios / selected portfolios).
3. Choose **Monthly** (รายเดือน) or **Yearly** (รายปี), then the month/year (Buddhist Era).
   - Monthly: value, profit/loss, dividends, transactions, allocation, average indicators and notes for that period
   - Yearly: monthly summary, value, profit/loss, dividends, allocation, average indicators and notes
4. Tap **Create PDF report** (สร้างรายงาน PDF). When it's ready, choose **Save to device** or **Share / open with another app**.

<p align="center"><img src="images/08-report-sheet.png" width="260" alt="08-report-sheet"></p>

### 8.2 Dividend report
On the **Dividends** tab, tap the **PDF** icon and make the same choices as above.
- Monthly: dividend entries, payment dates, withholding tax and net amount, split into stocks and funds
- Yearly: an asset x 12-month table, split into stocks and funds, plus a monthly summary

### 8.3 Comparing periods
1. On the Portfolio tab, open **⋮ > Compare periods** (เปรียบเทียบช่วงเวลา).
2. Choose the portfolio and the **start / end** dates, or tap a shortcut: **This month, Last 3 months, Last 6 months, Year to date, Last year, This whole year**.
3. The app shows the start and end values, net money added/withdrawn, profit/loss from price changes, dividends received and % return. The return uses the Modified Dietz method, so money you add isn't counted as profit. You also get a chart, allocation by group and a per-asset breakdown.
4. Tap the **Export PDF** icon to save it as a report.

<p align="center"><img src="images/08-compare.png" width="260" alt="08-compare"></p>

---

## 9. Backup and moving your data

Your data is stored on this phone. It survives app updates, but it is lost if you uninstall the app, so back it up regularly.

### 9.1 Export / back up your data
1. **Settings > Data and backup > Export / back up data** (Settings > ข้อมูลและสำรองข้อมูล > ส่งออก / สำรองข้อมูล)
2. Choose **All portfolios** (ทุกพอร์ต), which includes settings, or **One portfolio** (เฉพาะพอร์ต).
3. Choose **Save to device** (for example Download or Documents) or **Share** (LINE, email, Drive).

The export file contains portfolios, transactions and settings. It does **not** contain Favorites, your profile or the SEC API key.

<p align="center"><img src="images/09-backup.png" width="260" alt="09-backup"> <img src="images/09-export-sheet.png" width="260" alt="09-export-sheet"></p>

### 9.2 Importing data / moving to a new phone
1. Send the file to the new phone, install Vistolio, then go to **Import data from file** (นำเข้าข้อมูลจากไฟล์).
2. The app shows how many portfolios, transactions and assets the file has, and its export date.
3. Choose **Merge with existing data** (รวมกับข้อมูลเดิม), which adds only missing transactions and merges portfolios with the same name, or **Replace everything** (แทนที่ทั้งหมด).
   - A file exported from a single portfolio can only be merged.
4. The app always backs up your existing data before importing.
5. Import Favorites separately (section 3.5) and enter the SEC API key again (section 11).
6. If the history chart has gaps, tap **Fill in price history** (เติมข้อมูลราคาย้อนหลัง), see section 9.4.

### 9.3 Automatic copies
The app makes its own backup before every import and before deleting a portfolio or asset, and keeps the **5 most recent**. Find them in **Settings > Automatic copies** (Settings > สำเนาอัตโนมัติ). Tap a copy to **restore data from this copy** or **share the file**.

### 9.4 Filling in price history
The app records daily closing prices and portfolio values each time you open it. If the history chart has gaps, or you've just imported data, tap **Fill in price history** (เติมข้อมูลราคาย้อนหลัง) to fetch the missing data and check for stock splits.

---

## 10. Lock the app with fingerprint/PIN

The app uses your phone's own screen lock (fingerprint, face, or the phone's PIN/pattern). There is no separate app PIN.

1. Set up a screen lock on your phone first. If you haven't, the app tells you to set one in the phone's settings.
2. Go to **Settings > Security** (Settings > ความปลอดภัย), turn on **App lock** (ล็อกแอป) and confirm your identity.
3. Choose **Lock again after leaving the app for**: **Immediately** (ทันที) or a number of minutes.
4. Next time you open the app, tap **Unlock** (ปลดล็อก) and confirm your identity.

Face unlock works only on phones that support it. Turning the lock off also requires confirming your identity.

<p align="center"><img src="images/12-settings-top.png" width="260" alt="12-settings-top"></p>

---

## 11. Set up the SEC API key for Thai mutual funds

Without a key, stocks, crypto and gold work as usual, but you can't search Thai mutual funds and there is no NAV or fund dividend data.

1. Get a free API key from the Thai SEC's **SEC Open Data** website (search for "SEC Open Data API"). Each person uses their own key.
2. In the app, go to **Settings > Data sources > Thai mutual fund API key (SEC)** (Settings > แหล่งข้อมูล > API key กองทุนรวมไทย (ก.ล.ต.)).
3. Paste the key into **Primary key**. **Secondary key** is optional and is used as a fallback when the first key is rate-limited. Tick **Show key** (แสดง key) to check you pasted it correctly.
4. Tap **Save and test connection** (บันทึกและทดสอบการเชื่อมต่อ). On success, the app says it has connected to the SEC and you can now search Thai funds.
5. Search for a fund by its short name, such as `UEV`.

<p align="center"><img src="images/11-sec-key.png" width="260" alt="11-sec-key"></p>

The key is stored only on this phone, is sent only to the SEC, and is not included in backup files (enter it again when you change phones). If the app says the key is invalid or expired, check it on the SEC website and save it again.

---

## 12. Other settings

| Section | What you can set |
|---|---|
| **Display** (การแสดงผล) | Colour mode (light / dark), 5 colour themes (Emerald + Midnight, Classic Teal, Ocean, Gold, Sakura) |
| **Security** (ความปลอดภัย) | App lock (section 10) |
| **Notifications and automatic updates** | Timed alert summary (1 notification per round, one line per portfolio), quiet hours, daily automatic price update in the background, and the **Test notification** (ทดสอบเด้งแจ้งเตือน) and **Run background check now** (สั่งตรวจเบื้องหลังตอนนี้) buttons |
| **Data sources** (แหล่งข้อมูล) | SEC API key (section 11) |
| **Assets** (สินทรัพย์) | Sparkline range in the portfolio and Watchlist (number of days), and managing **asset groups** (add, rename, delete; shared by all portfolios) |
| **Data and backup** (ข้อมูลและสำรองข้อมูล) | Sections 9 and 3.5 |
| **Help and about** (ช่วยเหลือและเกี่ยวกับ) | App version, disclaimer, privacy, and the **error log** (บันทึกข้อผิดพลาด), which you can copy and send to the developer |

<p align="center"><img src="images/12-settings-groups.png" width="260" alt="12-settings-groups"> <img src="images/12-about.png" width="260" alt="12-about"></p>

---

## 13. Troubleshooting

**No price alerts while the app is closed**
Turn off battery optimization for Vistolio in the phone's settings, then try **Test notification** in Settings. Android doesn't guarantee when background work runs.

<p align="center"><img src="images/07-settings-notify.png" width="260" alt="07-settings-notify"></p>

**Can't find a Thai fund**
Check that you've entered and tested the SEC API key (section 11).

**Can't find a Thai stock**
Add `.BK` at the end, for example `PTT.BK`.

**Price is wrong or missing**
Some markets are delayed by about 15 minutes, and funds have one NAV per day. If a price is wrong or missing, enter it yourself on the asset's detail screen (section 5.4).

**Thai stock dividends have no payment date**
The automatic source doesn't provide one yet. Tap the dividend entry and enter the **payment date** yourself.

**History chart has gaps after moving phones**
Tap **Settings > Fill in price history**.

**A red screen flashes briefly**
Open **Settings > Error log** (บันทึกข้อผิดพลาด), tap **Copy all** (คัดลอกทั้งหมด) and send it to the developer.

---

*Vistolio is a tool for recording and tracking your portfolio only. It is not investment advice. Third-party data may be delayed or inaccurate; check official sources before making decisions.*
