# FreightFit: where a freight company loses money and time

I built this in Excel to answer three questions about a road freight business with 8 hubs: which hubs lose money, why deliveries are late, and how much the wrong vehicle size costs.

**The data is simulated.** It does not come from a real company. It covers bookings from October 2024 to September 2026: about 62,800 shipments and 377,000 tracking events in 7 CSV files.

| Data Model | Power Query |
|:---:|:---:|
| [![Data Model](images/data_model.png)](images/data_model.png) | [![Power Query](images/power_query.png)](images/power_query.png) |
| 9-table star schema linking `shipments` and `trips` to shared dimensions and `Calendar`. | 9 Power Query queries with cleaning steps, `wait_hours` merge, and column profiling. |

| Dashboard 1 | Dashboard 2 |
|:---:|:---:|
| [![Dashboard 1](images/dashboard_1.png)](images/dashboard_1.png) | [![Dashboard 2](images/dashboard_2.png)](images/dashboard_2.png) |
| City and year slicers, KPI cards, hub profit, and ₹ per tonne-km pricing. | Late rate trend, wait hours, distance bands, vehicle fill, hub savings, and payment returns. |

## Headline numbers

| Revenue | Profit | Margin | Late deliveries | Load fill |
|---|---|---|---|---|
| ₹62.23 Cr | ₹9.89 Cr | 15.9% | 24.7% | 35.8% |

## What I found

**Two hubs charge too little.** Kolkata and Chennai earn about ₹13.9 per tonne-km, while the other hubs earn ₹20 to 21. Together they lose ₹3.29 crore. Chennai is cheap at every distance. Kolkata is cheap mainly above 1,000 km.

**Hyderabad has a different problem.** Its price is normal, but it costs ₹22.56 to move a tonne-km against ₹21.25 earned. Its vehicles are the emptiest (21.8% full).

**Nagpur is slow to load.** Shipments wait 31 hours between pickup and departure, against 11.6 hours overall. Its late rate is 45.6%. Volume is only about 6 bookings a day, so capacity does not explain it.

**Long routes miss their promise.** About 7% of deliveries are late under 1,000 km. It is 38% at 1,001 to 1,500 km and 50% above that.

**Cash on delivery drives returns.** COD is 31% of shipments and 78% of returns.

## What I would do

1. Test a 5 to 10% price rise on the loss-making Kolkata and Chennai routes and watch volume. At 10%, profit on those 13 routes improves by about ₹1.06 crore if volume holds.
2. Review the loading process at Nagpur, starting with Mondays.
3. Trial smaller vehicles at Hyderabad. The most that could be saved there is ₹1.35 crore (₹5.39 crore across all hubs).
4. Allow more delivery days on routes over 1,000 km.
5. Confirm COD orders before dispatch and encourage prepayment.

## How I built it

1. **Power Query:** removed duplicates, fixed spellings, old city names, mixed date formats, weights entered in grams and currency text. Every fix is listed in the `DQ_Log` sheet.
2. **Data model:** 7 source tables, a trips table I built from shipments (to cost each vehicle run once) and a date table.
3. **DAX:** profit, margin, late rate, load fill, price and cost per tonne-km, and right-sizing saving.
4. **Dashboard:** PivotCharts, slicers and CUBEVALUE cards.

A mistake worth mentioning: my first late-delivery flag compared dates while they were still text. It marked 3,381 shipments wrongly and showed 27.6% late instead of 24.7%. I fixed it by comparing the converted dates.

## Limits

- Trip cost covers fixed cost, distance and tolls. It leaves out return loads and overheads.
- The vehicle saving assumes a smaller vehicle was free that day, so treat it as a ceiling.
- The price scenario assumes customers keep shipping the same amount.
- 2024 and 2026 are part years.

## Files

- `freightfit.xlsx`: the workbook (needs Excel for Windows with Power Pivot)
- `freight_dataset/`: source CSV files and data dictionary

To refresh the data, point the CSV file paths in Power Query to your local `freight_dataset/` folder.
