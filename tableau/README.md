# Tableau dashboard

The finished workbook is `DataCo_Delivery_Dashboard.twb` (uses the extract `dataco_orders.hyper`). Open it in Tableau Public or Tableau Desktop. If you move the folder, Tableau will ask you to locate the extract. The sections below document how each part is built, so it can be rebuilt or changed.


Dashboard title: **Why Are Most DataCo Orders Late?**

## Data files

| File | Rows | What it holds |
|---|---:|---|
| `dataco_orders_tableau.csv` | 62,897 | One row per order, after the same cleaning as the notebook (canceled and suspected-fraud orders removed) |
| `dataco_scenarios.csv` | 4 | The Business Impact scenarios from Section 8 of the notebook, for a static check |

Columns in `dataco_orders_tableau.csv`:
`order_id`, `order_date`, `period` (Train 2015-2016 / Test Jan 2017 - Jan 2018), `shipping_mode`, `scheduled_days` (promise), `real_days` (actual), `late` (1/0), `order_hour`, `same_day_after_noon` (1/0), `market`, `order_region`, `customer_segment`, `main_department`, `payment_type`, `n_items`, `order_sales`, `order_profit`.

Check after connecting: overall `AVG([late])` should be **57.3%**, and **57.2%** with `period` filtered to Test.

## Sheets

1. **KPI tiles:** Orders = `COUNTD([order_id])`, Late rate = `AVG([late])`.
2. **Late rate by shipping mode:** bar chart, `shipping_mode` on rows, `AVG([late])` on columns, sorted descending. Expected on all orders: First Class 100%, Second Class 80%, Same Day ~48%, Standard Class 40%. (The notebook's Figure 1 uses only the 2015-2016 training orders, where Same Day is 46%; add a `period` filter if you want the dashboard to match it exactly.)
3. **Actual days vs. promise:** `real_days` (as a dimension) on columns, `COUNTD([order_id])` as a percent of total per mode, `shipping_mode` on rows. Color by this calculated field:
   - **Arrived after promise** = `IF [real_days] > [scheduled_days] THEN "Late" ELSE "On time" END`
4. **Same Day noon cutoff:** filter `shipping_mode` = Same Day, `order_hour` on columns, `AVG([late])` on rows (line). Late rate jumps from 0% to 100% at 12:00.
5. **Late rate by market and department:** two small bar charts. They look flat (~57%), which is the point.
6. **Promise simulator** (the interactive part, see below).

## Promise simulator

Create these **parameters** (integer, shown as sliders). In the workbook they start at the recommended promises (Rec 1 + 2 + 3), so the dashboard opens on the recommended scenario:

| Parameter | Range | Default |
|---|---|---|
| Promise First Class | 1–6 | 2 (today: 1) |
| Promise Same Day before noon | 0–2 | 0 |
| Promise Same Day after noon | 0–2 | 1 (today: 0) |
| Promise Second Class | 2–6 | 4 (today: 2) |
| Promise Standard Class | 4–6 | 4 |
| Cost per late order ($) | 5–25 | 15 |
| Lost sales per extra day | 0.01–0.10 (float) | 0.02 |
| Profit per order ($) | float | 62.92 |
| Stress test: extra delay (days) | 0–3 | 1 |
| Stress test: share of orders delayed | 0–100% | 0% |

Create these **calculated fields**:

```
New promise =
CASE [shipping_mode]
WHEN "First Class" THEN [Promise First Class]
WHEN "Second Class" THEN [Promise Second Class]
WHEN "Standard Class" THEN [Promise Standard Class]
WHEN "Same Day" THEN IIF([order_hour] >= 12, [Promise Same Day after noon], [Promise Same Day before noon])
END

Late under new promise = IIF([Actual days (stress test)] > [New promise], 1, 0)

New late rate = AVG([Late under new promise])

Orders per year = COUNTD([order_id]) * 12 / 13

Net saving per year =
[Orders per year] * (AVG([late]) - AVG([Late under new promise])) * [Cost per late order]
- [Orders per year] * AVG([New promise] - [scheduled_days]) * [Lost sales per extra day] * [Profit per order]

Actual days (stress test) = [real_days] + IIF(([order_id] % 100) < [Stress share] * 100, [Stress extra delay], 0)
```

The stress test adds extra delay to a fixed share of orders (chosen by order ID, so results are repeatable), for example to mimic Black Friday or a storm. `Late under new promise`, today's late rate and the net saving all use these stress-test days. At 0% they equal the actual data. Check: a 1-day delay on 30% of orders gives 62.7% late today, 42.7% with the recommended promises, and about $48,350 net saving.

Put a **context filter `period` = Test** on the simulator sheets so the numbers match the notebook (13 months, annualized with 12/13).

**Check:** set First Class 2, Same Day before noon 0, Same Day after noon 1, Second Class 4, Standard 4. The New late rate should read **31.5%** and the Net saving about **$66,500**, matching `dataco_scenarios.csv` and the notebook.

## Layout and publishing

- Top: title, a one-line takeaway ("Most late orders come from the promise, not the delivery"), and the KPI tiles.
- Middle: sheets 2 and 3 side by side, with sheet 4 below them.
- Bottom: the promise simulator, with its sliders on the right.
- Published with **File → Save to Tableau Public As…**: [Why Are Most DataCo Orders Late?](https://public.tableau.com/app/profile/rhiana.le/viz/WhyAreMostDataCoOrdersLate/DataCoDeliveryDashboard)
