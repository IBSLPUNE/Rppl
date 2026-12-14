# Schedule Planner

A Frappe app for automotive-parts suppliers who receive recurring
(weekly/monthly) delivery schedules from customers - PDF, Excel or CSV, each
customer with its own column layout - and need to turn Firm demand into
Sales Orders, Forecast demand into a Sales Forecast, and both into an
automatic Material Request, with full amendment + revision tracking when a
customer's next schedule changes what an earlier one said.

Everything ships as part of the app - Doctypes, custom fields, reports,
client scripts. `bench install-app` is all that's required; nothing has to
be created by hand in the UI.

## What it does

1. **Upload a schedule file** on a new Customer Schedule (PDF / Excel / CSV -
   auto-detected, any column layout - see *Handling every customer's own
   format* below). The file is parsed into item / delivery date / quantity /
   demand type (Firm or Forecast) rows.
2. **Auto-forecast top-up**: if the customer only gave you 3 months but parts
   lead time is 7, pick a target month count and one of four methods -
   *Average of Last 4 Weeks*, or *Average Weekly Shipment* over the last
   *3 / 6 / 9 Months* (real Delivery Note history). Untick any item you don't
   want auto-forecast for (e.g. one that's closing). See *Auto-forecast
   methods* below for the exact maths.
3. **Create as Draft, review, then Submit.** Submitting is what triggers
   everything downstream:
   - Firm rows -> **one Sales Order per delivery date** (multiple items,
     one date, per SO).
   - **Sales Orders stay Draft.** The system creates them but never submits
     them: review each order (a message lists them, and any item with no rate
     - Item > Standard Selling Rate, or the customer's USD etc. price list) and
     submit them by hand.
   - A later schedule for the same customer and date **updates the Draft in
     place** (items and quantities follow the new schedule; a rate typed into
     the Draft is kept). Do not edit a schedule-generated Draft by hand - the
     next schedule overwrites its lines.
   - A **submitted** Sales Order is handled by what has happened to it:
     - items and quantities already match the schedule -> nothing happens;
     - they differ and the order is **not processed yet** -> it is cancelled
       and replaced by a Draft that follows the schedule (a message lists
       old -> new);
     - they differ but the order is **processed** (partly or fully delivered
       or billed, closed / on hold, or a Delivery Note, Sales Invoice, Work
       Order, Pick List, Material Request, Purchase Order or advance payment
       points at it), or ERPNext refuses the cancel -> it is left exactly as
       it is and a message lists it, so it can be amended by hand.
   - Only Sales Orders created by this app are ever looked at. Any other Sales
     Order is untouched.
   - Forecast/Raw rows -> the customer's **Sales Forecast is wholesale
     replaced** (cancel + amend) - a new schedule makes the old forecast
     horizon obsolete.
   - Every changed/added/removed Firm or Forecast line is written to the
     **Revision Log** tab, and rolled up into **Customer Revision Stats**
     (how many times this customer has revised Firm vs Forecast, ever).
   - The live **Auto Material Request is reconciled** - either immediately
     for this customer, or later as part of a scheduled batch across all
     customers, depending on the toggle in Schedule Planning Settings. See
     *Material Request reconciliation* below for exactly what this means.
4. **Cancelling a schedule adjusts the Auto Material Request too** - this
   always runs regardless of the Immediate/Scheduled toggle, since a
   cancellation is exactly the kind of event that should shrink the live MR
   promptly rather than risk over-buying on stale demand.
5. **A shipment with no schedule behind it still gets planned for** - any
   Delivery Note (submit or cancel) also reconciles the live MR, and an item
   with real shipping history but no active Customer Schedule falls back to
   a shipping-history-based forecast so it doesn't silently disappear from
   planning.
6. **Material Planning Dashboard** report - the live, per-item transparency
   view: total demand (and where it came from), stock, open PO, other open
   MR, net shortfall/surplus, and what's currently on the live Auto Material
   Request - see *Material Request reconciliation* below.
7. **Forecast Revision Analysis** report - a per-item pivot across every
   submitted schedule for a customer, colour-coded green/red for
   increase/decrease, with a colour-preserving CSV export.

## Material Request reconciliation (timely purchase, never over-buy)

The core business problem this solves: parts have a 7-month lead time, so
buying has to be timely - but with dozens of customers each revising Firm
and Forecast numbers on their own schedule, it's easy to either miss a
shortfall (stockout risk) or double up on material that's already covered
(cash tied up in excess inventory). This app keeps **one continuously-synced
Draft Material Request** ("Auto Material Request") instead of creating a new
MR document every time something changes:

- Every reconciliation run (a schedule submit/cancel, a Delivery Note
  submit/cancel, the scheduled batch job, or the manual **Generate Material
  Request** button) recomputes net requirement **from scratch, across every
  customer**, for every item that has any demand at all.
- **Demand** = Firm + Forecast/Raw from the latest submitted schedule per
  customer+item+date (a Firm date up to **Overdue Grace Period** days in the
  past still counts, in case it genuinely hasn't shipped yet), **plus** - only
  for an item with no active schedule coverage at all - a forecast derived
  from real shipping history, so a customer who never sends a formal
  schedule doesn't fall out of planning.
- **Supply** already netted against demand = current stock **+ open Purchase
  Order quantity not yet received + any other open Material Request** for
  that item. This is what stops the app from asking for material that's
  already on order or already stocked.
- The live Auto Material Request's lines are then **added, quantity-adjusted,
  or removed** to match the new shortfall picture - and if nothing is short
  any more, the whole MR is removed rather than left sitting there empty.
  Once a human submits/converts it into a real requisition or PO, it's out
  of the app's hands - the next reconciliation starts a fresh one for
  whatever is short after that.
- Every line records **why** it exists (Customer Schedule vs Shipping
  History fallback) in its Demand Source field and description, and the
  **Material Planning Dashboard** report shows the full breakdown (demand,
  stock, open PO, other open MR, net shortfall, what's on the live MR right
  now) for every item - it reads from exactly the same calculation the
  reconciler itself uses, so the dashboard can never show a different answer
  than what the live MR reflects.

Tune **Overdue Grace Period**, **Fall Back to Shipping History...**, and
**Shipping History Window** in Schedule Planning Settings > Material Request
Reconciliation.

### Demand breakup shows how the auto forecast was worked out

Double-click a *Total Demand* cell on the Material Planning Dashboard. Above the list, each auto forecast has a box with the **method**, the **period** it looked at, the **total** behind it (shipped qty month by month for the shipping methods, or the customer file's last 4 weeks), the **weekly average** (total / weeks) and finally *weekly qty x weeks = auto forecast*. Shipments are read for the period ending the day the schedule was created; if shipment records changed afterwards the box says so.

### Units (everything is in Nos)

Customer schedules, stock, demand, Min Order Qty and Re-order Level are all in the item's **stock UOM** (Nos). Purchase Orders, Material Requests and Delivery Notes can be raised in another UOM (Box, Kg ...), so their quantities are converted to stock UOM with each line's conversion factor *before* they are compared (open PO = (qty - received) x factor, other open MR = stock qty - ordered qty, shipments = stock qty). Without this, 10 Boxes of 100 on order would count as 10 and the shortfall would be overstated. The live Auto Material Request is raised in stock UOM, and the Material Planning Dashboard has a **UOM (all qty)** column so the client can see every figure is in Nos.

### Re-order Level (when a Material Request is raised)

If an item has a **Re-order Level** (Item > Reorder table, Purchase row for the
planning warehouse), a Material Request line is raised only when

    Available = Stock + Open PO + Other open MR   is BELOW the Re-order Level

*and* there is a net shortfall. The quantity is the greatest of the net
shortfall, the item's Minimum Order Qty and its Re-order Qty. An item with no
Re-order Level behaves as before (a line is raised whenever there is a
shortfall). Material Planning Dashboard shows Available, Re-order Level, Reorder
Check and an **MR Decision** column ("Raise MR" / "Wait - available X is not
below reorder level Y" / "No shortfall"). Available exactly equal to the level
does not raise a line.

### Supplier Minimum Order Qty (MOQ)

A supplier often will not sell below a fixed quantity. The live Auto Material
Request therefore never asks for less than an item's MOQ:

| Shortfall | Item MOQ | Quantity on the Material Request |
| --- | --- | --- |
| 1,000 | 2,500 | **2,500** (raised to the MOQ) |
| 3,200 | 2,500 | **3,200** (shortfall is already above the MOQ) |
| 0 (covered) | 2,500 | no line - an item is never ordered just to meet a MOQ |

The MOQ is read from the standard ERPNext Item master, so nothing extra has to
be maintained: **Item > Minimum Order Qty**, and/or the **Re-order Qty** on the
Item's *Reorder* table for the planning warehouse (Purchase rows only). If both
are filled in, the larger one is used. The Material Planning Dashboard shows
*Min Order Qty*, *Order Qty (after MOQ)* and *Extra Due To MOQ*, and each
Material Request line's description explains the raise. Once that Material
Request is submitted, the extra quantity counts as supply, so it is used up
before anything new is requested. Untick **Apply Supplier Minimum Order Qty** in
Schedule Planning Settings to always request exactly the shortfall.

The Reorder table's *Re-order Level* (the stock level that triggers a reorder
in plain ERPNext) is deliberately not used: Schedule Planner orders from
customer demand, not from a stock threshold.

### If a Material Request doesn't seem to be created

This is almost always one of two things, both visible immediately since a
failed reconciliation now shows a persistent (not a fleeting toast) message
with the actual reason:

1. **Default Company / Default Warehouse aren't set** in Schedule Planning
   Settings - reconciliation throws immediately and nothing gets created.
   Set both, then use the **Generate Material Request** button to retry.
2. **Nothing is actually short right now** - stock, open POs, or another
   open Material Request already cover the demand. Open the **Material
   Planning Dashboard** report to see the live numbers per item.

## Safety checks (wrong data must never turn into a purchase)

Three guards sit between a schedule file and a purchase. The limits live in **Schedule Planning Settings > Safety Limits** (0 switches a limit off); the server enforces every rule, the dialogs only help the user clear them.

**1. Pre-submit Check.** Clicking *Submit* on a Customer Schedule first opens a check: the total qty printed in the customer's file vs the qty now on the schedule (plus the qty of skipped part numbers), months and lines read from the file, and every part number that was skipped or left unmapped. Skipped parts must be ticked as acknowledged (who/when is stored and a comment is added). If the schedule no longer adds up to the file, the user must confirm the difference.

**2. Forecast limit.** An auto-forecast weekly qty above *Forecast Limit* (default 2x) the item's history (the higher of the file's own weekly average and the last 6 months' shipments) is shown with a warning in the upload / Extend Forecast dialogs. Submit then needs a user with the *Approver Role* (default System Manager) to approve it with a written reason. The approval is tied to the exact forecast numbers: change the forecast and it must be approved again.

**3. Months of cover.** Every Material Request line shows *Months of Cover After Order*: how long the stock lasts once this order has arrived, counted **week by week** - what is available plus the order qty is used up against the demand of week 1, then week 2, and so on (weeks become months at 7 / 30.4375). Red when above *Maximum Months of Cover* (default 12). An Auto Material Request with an over-limit line can be submitted only by the approver role and only with a *Cover Approval Note*. The Material Planning Dashboard shows the same figure. *Monthly Demand* is the **sum of each customer's own monthly rate** (its quantity in the window / the months between its first and last demand date), so an item one customer orders for 6 months (36,000 = 6,000 a month) and another for 9 months (36,000 = 4,000 a month) shows 10,000 a month, and the cover drops back to 4,000 a month once the first customer's schedule ends. The Demand breakup lists each customer's rate. The week-by-week demand is saved on the line (*Demand by Month*, hidden), so changing the qty on the form recalculates the same cover in the browser and on Submit; an older line without it keeps the flat figure (available + order) / monthly demand. If the stock outlasts all known demand, the rest is spread at the rate of the last 13 weeks of data; no stock = 0 months; no demand = no cover figure. An item with no schedule (shipping-history fallback) is flat. The order qty itself is unchanged: demand - (stock + open PO + other open MR).

## Item Mapping (customer part numbers -> your Items)

A customer's file uses *their* part numbers, not your item codes. After you
upload a file, every distinct part number is matched to an Item in this order
(first hit wins; case, spaces and `- / . _` are ignored):

1. **Saved Mapping** - a *Customer Item Mapping* record created the last time
   someone corrected or confirmed that part number for this customer.
2. **Item Supplier** - Item > Supplier Items > *Supplier Part No*.
3. **Customer Item** - Item > Customer Items > *Ref Code* (this customer only).
4. **Item Code** - the number is simply your own item code.
5. **Numbers in the description.** Many files print the customer's own part
   number next to our code (e.g. `25367965 RIVET NUT`). Any number of 6+
   characters with a run of 5+ digits found there is tried against 2-4, first
   exactly, then as a whole number *inside* a longer Supplier Part No / Ref
   Code (so `25367965` finds `M8X18.5 RIVET NUT PART#25367965 DRAWING#25473611`;
   it does not match inside a longer run of digits). One Item = matched, two
   or more = left for the user with the candidates listed.
6. Otherwise it is **Not mapped**. Name-similarity suggestions are shown as
   clickable chips but are **never picked automatically**. A number that
   matches *more than one* Item is also left for the user to decide.

If everything matched, the forecast dialog opens straight away with a
"Review / change mapping" link. If anything is unresolved, an **Item Mapping**
table opens first and the schedule **cannot continue until every row is
resolved**: pick an Item, tick **Create Item** (new Item with the part number
as its code), or tick **Skip** (those rows are left out). A choice that
differs from the automatic result is saved to *Customer Item Mapping* and
reused on every later upload for that customer.

On a **Draft** schedule the **Item Mapping** button re-opens the same table to
fix a wrong item later; every row of that part number is re-pointed. The
customer's original number is kept on each row (*Customer Part No*).

Settings > *Item Matching* > **Auto-create Missing Items** (default off) brings
back the old behaviour of silently creating an Item for unknown codes.

## Known customer layouts (read without AI)

The layout is recognised from the file's own text, so nothing needs to be set
up per customer. AI extraction is used **only** for a layout the app has never
seen (or if a known layout stops adding up - see below).

| Layout | Recognised by | Demand types |
|---|---|---|
| Martinrea (Canada and Riverside) | "SUPPLIER RELEASE PLANNING SCHEDULE"; Martinrea prints every part under its own latest release, so one file can hold many releases - the newest release # and date in the file identify the schedule | Firm = Firm; Forecast, Fabrication, Raw Material = Forecast |
| Techform vendor planning schedule (report PO064R, ACS spool print) | "Vendor Planning Schedule", "Net Req." and "Auth Type" rows; release # and issue date from the page header; weeks printed in bands of 10 across pages are joined per part | Firm = Firm; Raw and Forecast = Forecast |
| Techform / Magna portal print | "Planning Schedules", "Release Number:", "Issue Date:" | Firm = Firm; Forecast and Raw = Forecast |
| Marwood / Plex | "ONLINE RELEASES TO SUPPLIERS" (no release number is printed, so the print time becomes `PLEX-yyyymmdd-hhmm`); one part under two POs is added up | per line Firm / Forecast |
| Mytox | "MATERIAL REQUIREMENTS RELEASE": dates up to "Daily quantities end" are Firm, weekly and monthly buckets are Forecast; PAST-DUE is Firm dated today | see left |
| Customer Release Schedule (e.g. New Standard Corporation, one part per page) | "CUSTOMER RELEASE SCHEDULE", "Due at Dock", "PO Number"; table of numbered releases with a total line (checked against the table and the Total Quantity box). No release number or date is printed, so the release is `<PO>-<6-character fingerprint of the releases>` (same file twice = duplicate; a revised list = new schedule) and the schedule date is the upload day | all Firm |
| Excel / CSV, weekly columns (e.g. Matcor) | a header row with a Part / PN column and 3+ date columns, Firm/Forecast band above | from the band row |
| Excel / CSV, one row per date | Part, Date and Qty column headings in the first 10 rows | Demand Type column, else Forecast |

Scanned (image-only) PDFs have no text to read and are not supported - ask the customer for the original PDF or Excel. Old `.xls` workbooks need the `xlrd` package (`bench pip install xlrd`); the app says so if it is missing.

Safety check: after reading, each PDF reader counts the data lines in the text
again and gives up (falling back to AI) if even one line did not parse as a
full row. A layout that changes slightly therefore cannot silently lose rows.

The schedule date and release number come from the file (Martinrea "Date:",
Mytox "RELEASE DATE", Matcor "Date :"), so the duplicate-release check works
and revisions compare against the right previous release. Revision detection
only compares dates from the new release's date onwards, so weeks that simply
rolled off the front are not logged as "removed".

Excel `.xls` (old format) needs the `xlrd` package: `bench pip install xlrd`.

## Sales Order grouping and UOM

**Sales Order Mode** (field on the Customer Schedule, set it before Submit):

- *Delivery Date Wise* (default): one Draft Sales Order per delivery date.
- *Combined*: one Draft Sales Order for all Firm delivery dates of the schedule. Each line keeps its own
  delivery date. On a later schedule the customer's combined Draft is updated in place; a submitted one is
  left alone / replaced by the same processed-or-not rules as above. Orders made date-wise earlier are not
  touched when you switch to Combined (and the other way round).
- A submitted order that is **Completed or Closed** is finished: a later schedule never matches it, and its
  quantity gets a new Draft order (before this, a fully delivered combined order blocked every later schedule).
  An order that is only part delivered / billed is still left unchanged, with a message.

**UOM.** Schedule quantities are kept in the item's **Stock UOM** (e.g. Nos). The Sales Order line is made in:

1. the schedule's **Sales Order UOM** - one field on the Customer Schedule for the whole schedule (not per
   item). It is blank by default (the file's unit is never filled in for you); leave it blank or choose one
   before Submit. Every item needs a row for that UOM in its UOM Conversion table (stopped at Submit if not). The
   file's "pcs" is read as Nos/Pcs when the item is counted in pieces. A file unit other than the Stock UOM is
   converted to Stock UOM when the schedule is created; else
2. the item's **Sales UOM** (e.g. M) with the conversion from the Item's UOM Conversion table; else
3. the Stock UOM.

The line gets `conversion_factor`, `qty = schedule qty / factor`, `stock_qty = schedule qty`, and the rate per line
UOM (`standard_rate x factor`). A factor is never guessed: with no conversion row the line stays in Stock UOM, and
a file unit the item cannot convert stops the upload with a message. Quantity comparisons (is a submitted order
already up to date?) are made in Stock UOM. A Draft written by an older version with the wrong quantity is
corrected on the next schedule upload. Files read: the Customer Release Schedule layout prints a unit; for Excel/CSV
a column named UOM / U/M / Unit of Measure is used when present.

**New Standard Corporation (Customer Release Schedule, both layouts):** every release is read as **Firm**.

## Ship-to plants (Marwood)

The Marwood / Plex release prints the ship-to plant of every line (Plant 1, 4, 5, 7). For such files the schedule
gets a **Ship-To Addresses** table (one row per plant) and each schedule line shows its plant. The address is filled
from what was used for this customer's earlier schedules, else from the customer's one Shipping Address whose name /
title / lines name the plant ("Plant 1" never matches "Plant 10"). Fill any blank row before Submit - Submit is
stopped until every plant has an address that belongs to the customer.

Sales Orders are then made **per plant**, with that plant's Shipping Address: Delivery Date Wise = one Draft per
(plant, date); Combined = one Draft per plant. Other customers' files print no plant, so nothing changes for them
(no table, no address, same grouping as before). Quantities of two plants are never added together; Forecast and
Material Request planning still work per item across plants.

Marwood prints can also carry tooling / PPAP / prototype charges counted in **Lot** with no part number (PO type
Prototype/Trial). They are listed in a "Charges Not Scheduled" message on upload and never added to the schedule;
prototype lines that DO have a part number in pcs are read like any other release. (Before this, such a line made
the Marwood reader give up, the file went to the AI reader, and the plant was lost.)

## Customers billed in a foreign currency

Sales Orders created from a schedule use the customer's own currency (the
currency of its receivable account). The exchange rate comes from ERPNext's
Currency Exchange records - if there is none for e.g. USD -> INR, submit stops
with a clear message asking you to add one. Line rates come from the
customer's Selling Price List when it is priced in that currency, otherwise
the Item's Standard Rate (company currency) is converted with the exchange rate.

## Auto-forecast methods

| Method | Weekly quantity used |
| --- | --- |
| Average of Last 4 Weeks | the file's last 4 calendar weeks added up, divided by 4. **A week with no quantity counts as 0**: 100, 0, 400, 0 gives (100 + 0 + 400 + 0) / 4 = **125**, not 250. |
| Average Weekly Shipment - Last 3 Months | submitted Delivery Note qty of the item over the last 3 months / 13 weeks |
| Average Weekly Shipment - Last 6 Months | same, over 6 months / 26 weeks |
| Average Weekly Shipment - Last 9 Months | same, over 9 months / 39 weeks |

Notes:

- The "last 4 weeks" end where the customer's file ends (the last week column /
  date printed in it, stored on the schedule as **File Horizon End**), not at
  the last week that happens to have a quantity - otherwise the trailing zero
  weeks would be skipped. For layouts where the readers cannot see that (a
  plain long table) the last row's date is used.
- The method can be chosen **per item**: the dialog's *Auto Forecast Method* is
  the default for every item, and each row of the item table has its own
  *Forecast Method* dropdown. The method used is saved on that item's schedule
  rows (**Forecast Method** field), and the Extend Forecast dialog starts from it.
- **Remembered per customer:** when a schedule is created (or its forecast
  extended) the dialog's method and every item's method are saved on the
  Customer (*Auto Forecast Method (Schedule Planner)* on the Customer form, plus
  a hidden per-item list). The next upload for that customer opens with them
  already selected; change them in the dialog as needed, the new choice is saved
  again. Needs `bench migrate` once (custom fields on Customer).
- The item table in the upload / Extend Forecast dialog has an **Auto Forecast
  Qty** column (and a total) showing how much will be added per item. It
  updates live when you change the method, the total months, or untick an item,
  and is computed by the same code that creates the rows.
- **Items that end in monthly buckets** (e.g. the tail of a Mytox report: daily,
  then weekly, then monthly columns): a 4-week window would fall between two
  buckets, so Last 4 Weeks instead uses the weekly rate of the item's last 3
  monthly buckets that have a quantity (each bucket's qty / weeks it covers,
  averaged). Items whose last quantity is in a daily/weekly bucket (e.g. the
  customer stops ordering after December) still use the normal 4-week window,
  so they average 0.
- **Forecast period.** "Total months" is counted from **each item's first date
  in the customer's sheet, whether the quantity there is zero or not** (stored
  on the schedule line as *Item First Date in Sheet*; in a weekly-column sheet
  that is the first week column, in a PDF the first date printed for the part).
  The auto-forecast runs weekly to that end date and starts where
  *Schedule Planning Settings > Auto Forecast Starts* says (see below); by
  default it is the **week right after the item's last non-zero quantity**. Sheet starts 04-Jan, item has
  quantity only in Jan-Feb, 6 months: forecast runs from the first week after
  February to 04-Jul. An item whose last quantity is already at or beyond its
  end date gets nothing. Generated rows never feed back into an average.
  Schedules created before this version have no first-date value (the item's
  first non-zero quantity is used); they are not changed unless their
  auto-forecast rows are deleted and Extend Forecast is run again.
- **Forecast method "Average of Customer Document" (item by item).** Besides
  Last 4 Weeks and the shipping averages there is a method that uses the
  customer document's own weekly average for the item (all the item's quantity
  in the file / weeks of its period). Where the user has not picked a method
  for an item and the document average is **higher** than the chosen method's
  figure (method 500 a week, document 600), the item's dropdown switches to
  *Document Avg* by itself and 600 is used. An item whose method the user picked
  (or that was saved for the customer) is never switched; changing any item's
  dropdown back is respected. Changing the dialog-level method hands every item
  back to the system. The dialog shows both quantities side by side (*Auto
  Forecast Qty* = by method, *Auto Forecast by Document*), the one that will
  really be created has a green tick. The schedule line stores the method used
  and the comparison (*Forecast Quantity Source*), and the Demand breakup shows
  it. **Schedule Planning Settings > Auto-Forecast: Customer Document Average**
  switches the automatic switching on/off and sets the period: *Item first date
  to end of file* (default; first date = the item's first date in the sheet,
  zero or non-zero; end = last week the file covers, zero weeks included),
  *Item first date to item's last quantity* (ignores the zero weeks after the
  last quantity, so it gives a higher average when quantity is bunched early),
  *Item first date to item's last date* (to the item's own last date in the
  sheet, zero weeks included - the item's end, not the whole file's),
  or *First date of file to end of file* (same start for every item). Weeks are
  counted to the end of the last bucket, so 4 weekly columns = 4 weeks. An item
  whose method gives 0 (e.g. last 4 weeks empty) is switched to the document
  average too; untick the item to exclude it. Only methods the user picked are
  remembered per customer for the next upload.
- **Dates** in the schedule dialogs, the Material Planning Dashboard message and
  the Demand breakup are shown as `02-Nov-2026`. ERPNext's own date fields
  follow *System Settings > Date Format*, which has no month-name option;
  `dd-mm-yyyy` is the closest.
- An item whose method average is 0 (e.g. last 4 weeks all zero) gets the
  document average instead; with the document comparison switched off in the
  settings it gets no auto-forecast. Untick the item to exclude it.
- Shipping averages sum the Delivery Notes of the item **for the schedule's own
  customer**, so an item that two customers order gets each customer's own
  forecast (not the combined shipments twice). Weeks without shipments count as
  0. If that customer has no shipments for the item in the period, the shipping
  method gives 0 (no fallback to the file's Last 4 Weeks) and the customer
  document average is used when it is higher. The Material Planning Dashboard then adds up every
  customer's latest schedule for the item; the Demand breakup lists the rows
  per customer and one "how the auto forecast was worked out" block per
  customer schedule.
- The schedule needs `bench migrate` once after updating (new fields
  *File Horizon End* on the schedule and *Forecast Method* on its item rows).

## Install

```bash
# from your bench directory
bench get-app schedule_planner /path/to/schedule_planner   # or a git URL
bench --site your-site install-app schedule_planner
bench --site your-site migrate
```

`bench pip install -r apps/schedule_planner/requirements.txt` if bench
doesn't pick up `pandas` / `openpyxl` / `pdfminer.six` / `requests`
automatically - `pdftotext` (poppler-utils) should also be on the server's
PATH for fast PDF text extraction (falls back to pdfminer if missing).

## One-time setup after install

Open **Schedule Planning Settings** (single doctype, System Manager only)
and set:

- **Default Company** / **Default Warehouse** - used for every Sales Order,
  Sales Forecast and Material Request this app creates.
- **Default Lead Time (Months)** / **Default Planning Horizon (Months)** -
  your parts lead time (7, per the brief) and how far ahead the Material
  Request shortfall check should look.
- **Material Request Trigger Mode** - *Immediate* (fires right after each
  customer's schedule is submitted, scoped to that customer) or *Scheduled*
  (one daily/weekly batch job across every customer). Flip this any time -
  no code change needed.
- **AI-Based Schedule Extraction** - set Provider, Model and API Key. This is
  what reads every new customer's file automatically - see the next section.
  Default is **Local (Ollama)** - it runs entirely on your own bench server:
  free, works offline, and no cloud provider can ever retire a model name out
  from under you (see *Running the AI extraction fully locally (Ollama)*
  below for setup). If you'd rather not self-host, **Google Gemini** and
  **Groq** both currently offer a genuinely free hosted API tier (no card
  required, at aistudio.google.com / console.groq.com); Anthropic and OpenAI
  are paid from the first call. Whichever you pick, note that a customer
  stops needing any AI calls at all once their layout is learned (see below)
  - so this only runs occasionally, not on every upload.

A **Customer Schedule Format** record is auto-created the first time you
upload a file for a customer that doesn't have one yet, defaulted to
**Parsing Mode: LLM Extraction**. You never have to create or configure it
yourself, but it's there to review or override.

## Running the AI extraction fully locally (Ollama)

No API key, no internet dependency, nothing that a cloud provider can change
or retire under you - this is the default. It needs [Ollama](https://ollama.com)
installed on the same machine as your bench (works fine inside WSL):

```bash
# inside WSL, same machine as your bench
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen2.5:3b-instruct     # small, CPU-friendly - good for 8GB RAM / no GPU
ollama serve                        # leave this running (or let it run as a service)
```

Then in **Schedule Planning Settings**, Provider = `Local (Ollama)`, leave
Model and API Key blank (defaults to `qwen2.5:3b-instruct`, no key needed),
leave Endpoint Override blank too (defaults to
`http://localhost:11434/v1/chat/completions`).

Notes on running CPU-only with limited RAM:

- Extraction can genuinely take **30 seconds to a couple of minutes** per
  file on a modest CPU-only machine (8GB RAM, no GPU) - this is expected.
  Since it only runs for a customer whose layout hasn't been learned yet
  (see *Handling every customer's own format* below), it's an occasional
  cost per customer, not something that slows down every upload.
- If you have more RAM or an NVIDIA GPU, a bigger model gives better
  extraction quality - pull it (`ollama pull llama3.1:8b-instruct-q4_K_M` or
  `ollama pull qwen2.5:7b-instruct`) and set it as the Model in Settings.
- If extraction fails with "Could not reach the local Ollama server",
  `ollama serve` isn't running, or the model in Settings hasn't been pulled
  yet (`ollama pull <model-name>`).
- You can still switch Provider to Google Gemini/Groq/Anthropic/OpenAI any
  time if you'd rather use a hosted API instead.

## Handling every customer's own format (no per-customer setup required)

Every customer sends their schedule in their own shape - some Excel, some
CSV, some PDF, and no two column layouts match. Rather than hand-building a
parser or a column-mapping for every one of them, this app defaults every
new customer to AI-based extraction and *teaches itself* a fast,
deterministic parser once it's confident it can replace the AI safely:

1. **First upload(s) - LLM Extraction.** The file (PDF text, or the raw
   Excel/CSV grid) is sent to the configured LLM, which returns both the
   extracted item/date/quantity/demand-type rows **and** its best guess at a
   reusable layout - which row is the header, which column is the item code,
   which columns are Long-format field mappings or Wide-format weekly date
   buckets with a Firm/Forecast band row above them.
2. **Self-verification, automatically, on the same upload.** That inferred
   layout is immediately re-run through the ordinary free/deterministic
   parser against the *same* file, entirely in memory. If the deterministic
   result closely matches what the AI extracted (row count and total
   quantity both within a tight tolerance), the layout is saved onto that
   customer's Customer Schedule Format and **Parsing Mode flips to Template
   Mapping** - you'll see a green notification confirming it.
3. **Every upload after that is instant, free, and doesn't call the AI at
   all** - it's just the ordinary column-mapping / Wide-layout parser
   running on the learned settings. You can open the format record any time
   to see what was learned, or correct it by hand.
4. If the self-check doesn't match closely enough (an unusual or
   inconsistent layout), nothing is saved - Parsing Mode stays on LLM
   Extraction, so the next upload safely tries the AI again rather than
   locking in a bad guess.

This means **no manual configuration is required for any customer,
including a brand new one you've never uploaded for before** - it works
out of the box the moment an API key is set in Schedule Planning Settings.
Manual configuration remains fully available if you'd rather set it up
yourself up front, or override what was learned:

- **Excel / CSV**: switch Parsing Mode to Template Mapping and either leave
  Column Mapping empty (the parser then guesses columns by header keywords)
  or fill in the mapping table / Wide Layout Settings once you know the
  exact column names.
- **PDF**: switch Parsing Mode to Template Mapping and register a function
  in `PDF_PARSER_REGISTRY` inside `utils/file_parsers.py`, then set that
  customer's **Legacy PDF Parser Key** to match (`techform_v1` ships as a
  worked example for one known automotive-schedule layout). Note PDF layouts
  are not currently self-learned the way Excel/CSV are - a PDF customer
  either uses LLM Extraction on every upload, or a hand-written parser.

## Assumptions worth checking against your site

- **Sales Forecast** field names (`company`, `posting_date`, `from_date`,
  `frequency`, `demand_number`, `parent_warehouse` on the parent;
  `item_code`, `item_name`, `uom`, `delivery_date`, `demand_qty`,
  `warehouse` on both its `selected_items` and `items` child tables) were
  carried over from the original prototype as-is, since that's the only
  ground truth available for what your site's Sales Forecast doctype looks
  like. If it doesn't match, adjust `_append_forecast_items` and
  `_build_sales_forecast_doc` in `utils/sales_documents.py`.
- **Duplicate schedule check** blocks a second upload with the same
  Customer + Release Number + Vendor code while a Draft or Submitted one
  already exists. If you need to re-upload a corrected file for the same
  release, cancel/delete the existing Draft first (or ask and I'll add an
  explicit "replace" flow).
- **Cancelling a Customer Schedule** does *not* auto-cancel the Sales
  Orders/Sales Forecast it generated - by the time someone cancels a
  schedule those may already be invoiced or delivered, so it just warns and
  leaves them for a human to handle. The **Material Request IS adjusted**
  though (see *Material Request reconciliation* above) - unlike a Sales
  Order or Sales Forecast, the live Auto MR is always safe to shrink since
  it's never anything but a Draft the app itself manages.
- **Weekly Material Request runs** are gated inside a single daily scheduler
  hook (only actually executes on Mondays when frequency = Weekly) rather
  than a separate cron entry, so the frequency stays a live Settings toggle.
- **Open PO / open MR netting** uses each line's `qty`/`received_qty` and
  `qty`/`ordered_qty` fields as-is (the transaction UOM, not converted to
  stock UOM) - fine for the common case of one UOM per item, but worth a
  second look if you buy/sell the same item in different units.

## Build a Dashboard/Workspace (2 minutes, one-time, no risk)

A hand-authored Workspace fixture is deliberately **not** shipped in this
app - Frappe's Workspace JSON schema is intricate enough, and version-
sensitive enough, that a hand-rolled one carries a real risk of breaking
`bench migrate` the same way the earlier `tabContact` schema mismatch did.
Building it yourself in the UI is quick and can't corrupt anything:

1. Go to the Awesome Bar and open any existing Workspace (e.g. "Selling"),
   or use the **+** at the bottom of the left sidebar to create a new one
   called **"Schedule Planner"**.
2. Click **Edit**, then **Add Block > Shortcut** and add one shortcut each
   for:
   - **Customer Schedule** (list) - day-to-day upload/review/submit.
   - **Material Planning Dashboard** (report) - the live shortfall/surplus
     view described above - this is the main "what's happening, what's
     coming" screen.
   - **Material Request**, filtered to `Auto-Generated By Schedule Planner
     = Yes` - the live Auto MR itself, and its history once submitted.
   - **Customer Revision Stats** (list) - who keeps changing Firm/Forecast,
     and how often.
   - **Forecast Revision Analysis** (report) - per-item revision pivot.
   - **Customer Schedule Format** (list) - per-customer parsing config.
   - **Customer Item Mapping** (list) - saved customer part number -> Item
     overrides, editable by hand.
   - **Schedule Planning Settings** - global defaults.
3. **Save**. That's the whole dashboard - Frappe keeps it as a normal
   Workspace record from here on (editable, shareable, safe to tweak).

## Files

```
schedule_planner/
  hooks.py                          doc_events, scheduler_events, fixtures
  api.py                             whitelisted endpoints for the client script
  tasks.py                           daily scheduler entry point
  fixtures/custom_field.json         custom fields on Sales Order / Sales Forecast /
                                      Material Request / Material Request Item
  utils/
    file_parsers.py                  PDF/Excel/CSV -> row dicts (hybrid parsing)
    layout_parsers.py                known customer layouts read without AI (Martinrea, Techform, Marwood, Mytox, Customer Release Schedule, weekly-column Excel)
    forecast_engine.py               the auto-forecast methods (4 weeks, 3/6/9-month shipping) + extension logic
    sales_documents.py               SO per-date + amendment, SF wholesale replace
    material_request.py              live Auto MR reconciler + planning snapshot
    revision.py                      diff vs previous schedule, revision stats
    items.py                         create an Item only when explicitly allowed
    item_mapping.py                  customer part no -> Item resolver + saved overrides
  schedule_planner/doctype/
    customer_schedule/                main submittable document (+ client script)
    customer_schedule_item/           child: item/date/qty/demand rows (+ Customer Part No)
    customer_item_mapping/            per-customer part number -> Item overrides
    schedule_revision_log/            child: what changed vs the previous schedule
    customer_schedule_format/         per-customer parsing config
    schedule_column_mapping/          child: source column -> target field
    schedule_planning_settings/       single: global defaults & MR trigger mode
    customer_revision_stats/          per-customer revision counters
  schedule_planner/report/
    forecast_revision_analysis/       pivot report + colour CSV export
    material_planning_dashboard/      live demand/supply/shortfall per item
```

## Before going live

Test the full loop on a staging site first: upload one customer's real
schedule file, walk through Draft -> Submit, confirm the Sales Order(s) and
Sales Forecast look right, then upload that same customer's *next* schedule
with a couple of quantities changed and confirm the Draft Sales Order is
updated, a submitted-but-unprocessed one is replaced by a Draft, a processed
one is left untouched and listed in a message, and the
Sales Forecast is cancelled and amended rather than duplicated, and that Revision Log /
Customer Revision Stats pick up the change.

Also test the Material Request side specifically, since it's the part
purchasing actually acts on: submit a schedule that creates a shortfall and
confirm the Auto Material Request appears with the right quantity; cancel
that schedule and confirm the same MR shrinks or disappears rather than
being left stale; raise a Purchase Order (or another Material Request) for
one of the items and re-run reconciliation (the **Generate Material
Request** button) to confirm the shortfall nets down instead of asking for
the same material twice; and submit a Delivery Note for an item that has no
active schedule at all, to confirm the shipping-history fallback picks it
up. The **Material Planning Dashboard** report is the fastest way to see
all of this at once.

### Forecast dialog: actual values and Weekly / Monthly preview
- Under each figure in **Auto Forecast Qty (by method)** the dialog shows, in brackets, the number behind it: the item's shipped quantity for the shipping-average methods (e.g. 600 for the last 6 months) or the file's last 4 weeks total.
- Under **Auto Forecast by Document** it shows the item's total quantity in the customer document.
- **Predicted Forecast Preview** has a Weekly / Monthly switch. Monthly = weekly x 30.4375 / 7 (about 4.348). The choice stays while methods are changed and the preview recalculates. Sample Basis always stays weekly.

### Setting: where the auto forecast starts
*Schedule Planning Settings > Auto Forecast Starts* (needs `bench migrate` once):

| Option | Auto forecast begins |
|---|---|
| After Item's Last Non-Zero Quantity (default) | the week after the last date of the item that has a quantity; zero weeks at the end of the item are forecast too |
| After Item's End Date | the week after the item's last date in the sheet, zero quantity included (stored on each line as *Item Last Date in Sheet*) |
| After End of File | the week after the last date of the whole file, the same for every item |

The end date of the forecast is unchanged: each item's first date + the total months. Schedules uploaded before this setting have no item end date stored; for them "Item's End Date" uses the file's last date, or the last quantity date if that is not known either.

### Forecast dialog: months in brackets
- After each item's **Range** the months of data in the file are shown in brackets, e.g. `(2.5)` or `(4)`: first date to last date, the last week counted in full, 30.4375 days to a month.
- Under the two auto-forecast qty columns the bracket is `(figure, months)`, e.g. `(45,000, 2.5)`: the figure behind the forecast and how many months of auto forecast it covers (weekly rows x 7 / 30.4375). When nothing is forecast only the figure is shown.

### PDF text reading (why a known layout can still go to the AI)
Known PDF layouts (Martinrea, Techform, Marwood, Mytox) are recognised from the text of the PDF with its columns kept. The server uses `pdftotext -layout` (package `poppler-utils`) for this. If `pdftotext` is not installed, the schedule planner rebuilds the page layout itself with `pdfminer.six` (`utils/pdf_text.py`), and the known-layout readers give the same rows as with `pdftotext` (checked file by file on the sample PDFs). Layout detection ignores the number of spaces between words, because some prints space out titles such as "ONLINE   RELEASES   TO   SUPPLIERS". Installing poppler is still recommended: `sudo apt install poppler-utils`.

### Marwood (Plex) part numbers and release lines
- The "Material Code or Part-Revision" column is narrow in some prints: a 10-character code such as `SC00000323` is printed as `SC0000032` with the last character on the next line. The reader joins them (or takes the full code from the "Supplier Part No" column next to it), so the part number is always the complete one.
- Release lines come in two widths (`Firm 16,000 0 pcs ...` and `Firm 2,600 pcs 0 pcs ...`). Both are read, and every line that has a status and a quantity must be read: if one has a form the reader does not know, the file goes to the AI instead of silently losing the line. The sum of the balances on the page is the check (e.g. 11.16.26 release: 117 lines, 1,588,050).
