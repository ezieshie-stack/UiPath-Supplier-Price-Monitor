# Supplier Price and Availability Monitor (UiPath RPA)

I mapped a procurement team's daily supplier check and automated it in UiPath. The bot visits each supplier's product
page, reads the price and stock status, logs every check, flags price moves of 5% or more and stock changes, and emails
the procurement manager when something needs review.

![The bot opening each supplier's product page in Chrome and writing the results to the Log Sheet (3x speed)](docs/bot_run.gif)

*A recorded run on 15 Dec 2026, at 3x speed: the bot opens each supplier page, reads price and stock, and writes the
Log Sheet. Nothing had changed since the previous run, so this run raised no alert. Full-speed video:
[docs/bot_run.mp4](docs/bot_run.mp4).*

**Process Design Document:** [docs/Process_Design_Document.pdf](docs/Process_Design_Document.pdf)
**Process map (as-is):** [docs/process_map_as_is.png](docs/process_map_as_is.png)

| Manual check (as-is estimate) | Bot run (6 suppliers, measured 15 Dec 2026) | Alert rule |
|---|---|---|
| Up to 90 minutes a day | 1 to 1.5 minutes | Price change of 5% or more, or a stock change |

## The problem

A purchasing analyst at TechNova Distributors (a fictional electronics reseller) checks supplier websites every
weekday morning. They copy each price and stock status into Excel, work out the change from the last price by hand,
highlight big moves and email a summary to the procurement manager. The check takes up to 90 minutes a day, the copying
causes errors, and by the time the team decides, prices may already have moved.

## What I did

1. **Documented the current process:** step-by-step as-is process, swimlane process map, inputs and pain points.
2. **Designed the automated process:** the to-be steps, business rules (5% threshold per supplier, stock-change
   alert), what is in and out of scope, and how the bot handles exceptions (page not loading, price not found,
   missing old price).
3. **Wrote the Process Design Document** that ties it together.
4. **Built the bot in UiPath Studio**, and in December 2026 brought it up to date against the live supplier sites.

## How the bot runs

```mermaid
flowchart LR
    A[Analyst starts the bot] --> B[Read Supplier List<br/>from Excel]
    B --> C{For each<br/>supplier}
    C --> D[Open product page<br/>in Chrome]
    D --> E[Read price and<br/>stock status]
    E --> F{Price moved 5%+<br/>or stock changed?}
    F -->|Yes| G[Add to Alert Sheet]
    F -->|No| H[Log only]
    G --> I[Add to Log Sheet]
    H --> I
    I --> C
    C -->|Done| J[Save workbook]
    J --> K{Any new<br/>alerts?}
    K -->|Yes| L[Email the workbook to<br/>the procurement manager]
    K -->|No| M[End]
```

**Business rules:**
- Alert when |new price - last price| / last price is at or above the supplier's threshold (default 5%), or when the
  stock status changes.
- Every check is logged with a timestamp, so the Log Sheet is an audit history.
- If a price can't be read from the page, the bot keeps the last known price and the Note says "Used reference price",
  so a missing price never shows up as a false price drop.
- One email per run, only when the run raised at least one new alert, with the workbook attached.

## Result

Runs on 15 December 2026 against the live supplier websites:

- **6 suppliers in 1 to 1.5 minutes per run.**
- **Prices read from the page for 5 of the 6 suppliers.** The sixth (Micro Center) had the product out of stock, and
  its page showed no price at all, so the bot kept the last known price and labelled it.
- **Real changes caught:**
  - Adorama: 2,909.00 to 2,613.00 (-10.2%), flagged as an alert.
  - Micro Center: stock went from "In Stock" to "0 NEW IN STOCK", flagged as an alert.
- **Email alert tested:** I set one supplier's last price to 100.00 in the workbook to force a change. The bot read
  114.99 from the page (+15%), wrote the alert and emailed the workbook through Outlook. The email arrived.
- The original list had seven suppliers. One product page has since been taken down (the page returns "Not Found"),
  so I removed that supplier from the list.

## What I changed in December 2026

A year after the first version, several supplier sites had been redesigned and some selectors no longer found the
price. I re-ran the saved project and:

- updated the price and stock selectors, using wildcards (`*`, `?`) in place of the exact price or page title, so a
  new price or a small title change no longer breaks the bot;
- trimmed the stock text so it is stored on one clean line;
- changed the Note so it says whether a price came from the page or from the reference value;
- added the alert email: a counter of this run's new alerts, and an Outlook email with the workbook attached when the
  counter is above zero (the Process Design Document had planned email for a later phase).

## My role

Team project with seven roles (business analysts, developers, a tester, a project manager and a solution architect). I
built the bot and prepared the business analysis documents: the Process Design Document, the process maps, the
business premise and the process walkthroughs. The December 2026 update is my own work.

## What I would do next

- Move the workbook path and the email address into one configuration file.
- Add a retry loop for pages that load slowly.
- Schedule the run at 8:00 AM with a UiPath Assistant time trigger.

## Technical detail

- **UiPath Studio** (Windows, VB.NET expressions), Chrome with the UiPath extension, Microsoft Excel, classic Outlook.
- **Workflows:**
  - `Main.xaml`: orchestration, alert rule, alert counter and the email step.
  - `Read_Input.xaml`: reads the Supplier List, Log Sheet and Alert Sheet.
  - `Process_Supplier.xaml`: one branch per supplier (a Switch), price cleaning with a regular expression, an
    add-to-cart check where the stock text is missing, and the reference-price fallback.
  - `Write_Output.xaml`: writes the Supplier List (latest prices), Log Sheet and Alert Sheet.
- **Workbook:** `SUPPLIER LIST TEMPLATE.xlsx`, with three sheets: Supplier List (current price, stock and threshold per
  supplier), Log Sheet (one row per supplier per run) and Alert Sheet (alerts only). The Log and Alert sheets are
  empty in this copy.
- **Run it:**
  1. Open `Procurement Automation/project.json` in UiPath Studio.
  2. In `Main.xaml`, put your own address in the email step (it is set to `procurement.manager@example.com`).
  3. Close Excel, open Chrome and classic Outlook.
  4. Run Main.
