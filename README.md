# Why Are Most DataCo Orders Late?

Analysis of **62,897 supply-chain orders** (Jan 2015 – Jan 2018) to find out why 57% of orders arrive after the promised date, and which delivery-promise policy would fix it. Part 2 tests the idea on **95,033 real Brazilian e-commerce orders** during Black Friday, a carrier crisis and a national truckers' strike.

**[View the interactive Tableau dashboard](https://public.tableau.com/app/profile/rhiana.le/viz/WhyAreMostDataCoOrdersLate/DataCoDeliveryDashboard)** (promise simulator and stress test)

![Actual shipping days vs. the promise, by shipping mode](fig0_promise_gap.png)

## Key findings

| # | Finding | Recommendation |
|---|---|---|
| 1 | **Lateness comes from the promise, not the delivery.** First Class promises 1 day but always takes 2, so 100% of First Class orders are late. Second Class takes the same 2–6 days as Standard Class but promises 2 days instead of 4, so 80% are late. | Promise 2 days for First Class. Promise 4 days for Second Class, or make it faster or stop charging a premium. |
| 2 | **Same Day has a hidden noon cutoff.** Same Day orders placed before 12:00 are never late; orders placed after 12:00 are always late (they arrive the next day). | Show the cutoff at checkout and promise next-day delivery after 12:00. |
| 3 | **Better models cannot fix it.** Logistic Regression, Random Forest and Gradient Boosting all stop near 0.78 ROC AUC (a simple shipping-mode rule reaches 0.743). Within Second and Standard Class, which orders arrive late looks random. Region, product and customer type barely matter. | Change the policy first. Use the model (Logistic Regression) as a monitoring and alert tool. |

## Business impact

Each recommendation was applied to the 2017–2018 test orders, which the models never saw. An order counts as late only if its actual shipping days are greater than the new promise.

| Scenario | Late rate | Late orders / year | Net saving vs. today |
|---|---:|---:|---:|
| Today (baseline) | 57% | ~12,100 | – |
| Rec 1: First Class promised 2 days | 42% | ~8,900 | ~$44K |
| Rec 1 + 2: add Same Day noon cutoff | 39% | ~8,300 | ~$52K |
| **Rec 1 + 2 + 3: add 4-day Second Class promise** | **31%** | **~6,700** | **~$67K** |

Assumptions: 21,182 orders per year, \$15 cost per late order, 2% of affected orders lost per extra promised day, \$62.92 average profit per order. The full package stays profitable in most cases of the sensitivity table (\$5–\$25 per late order, 1–10% lost sales). For comparison, keeping today's promises and only sending model-based delay alerts saves about \$41K per year but prevents no late orders.

![Business impact by scenario](fig6_business_impact.png)

## Part 2: What happens during peaks and shocks? (Olist, Brazil)

DataCo has no real seasonality, so I tested the same promise-vs-actual idea on **95,033 real delivered orders** from Olist, a Brazilian marketplace (2017–2018). Olist promises are generous (about 24 days promised vs. 12 actual), so only 7% of orders are late in a normal week. The question is when that cushion stops being enough.

![Weekly orders, late rate and promised vs. actual days, Olist 2017-2018](fig7_olist_timeline.png)

| Window | Promised days | Actual days | Late rate |
|---|---:|---:|---:|
| Baseline (Jun–Oct 2017) | 23.9 | 11.6 | 4% |
| Black Friday week (Nov 23–30, 2017) | 23.8 | 17.0 | 17% |
| Feb–Mar 2018 carrier delays | 23.9 | 16.5 | 17% |
| In transit when the truckers' strike began (May 7–20, 2018) | 20.9 | 11.3 | 9% |
| Ordered during the strike (May 21–Jun 1, 2018) | 30.9 | 12.1 | 2% |

- **Black Friday:** order volume tripled and delivery took 5 more days, but the promise did not change, so the late rate quadrupled.
- **Feb–Mar 2018:** the delay was in the carrier stage (8.5 → 13.2 days) while sellers shipped on time. It was concentrated in a few states; Rio de Janeiro went from 4% to 34% late, during a period of federal security intervention and cargo theft in the city.
- **Truckers' strike:** orders already in transit were hit, but orders placed during the strike got about 7 extra promised days and almost none were late. This is the clearest real example that updating the promise protects the customer.
- **Operational drivers:** lateness rises with seller–customer distance (4% under 100 km vs. 12% over 2,000 km) and recent order volume; weight barely matters. A 2017-trained model scores 2018 orders at ROC AUC ≈ 0.72 (PR AUC about 2× the base rate), with promise length, distance, destination state and demand pressure as the top features.
- **Weather:** I joined daily rainfall (Open-Meteo archive, state capitals) to each order. At first rain looks important: orders in the wettest fifth of 10-day windows were late 10.8% of the time vs. 2.8% in the driest fifth. But when I compare wetter and drier orders **within the same state and the same month** (210 state-months), the gap shrinks to only +0.4 percentage points. Most of the rain effect was really season: the rainy months are also the holiday peak and the Feb–Mar 2018 carrier crisis. Rain adds little to the model (ROC AUC 0.705 → 0.719, 6th in importance), so capacity and the promise matter far more than weather.

**Same lesson as DataCo, from the other side:** a promise that is too short makes most orders late, and even a generous promise fails if it is not updated when delivery time jumps.

## Approach (Part 1, DataCo)

1. **Data preparation:** removed 7,754 canceled and suspected-fraud items, dropped leakage columns (`Delivery Status` matched the target 100%), dropped 15 empty, personal and duplicate columns, and rolled order items up to one row per order.
2. **Time-based validation:** trained on 2015–2016 and tested on Jan 2017 – Jan 2018, with `TimeSeriesSplit` cross-validation, so the models are judged the way they would be used: on future orders.
3. **Modeling:** compared three tuned classifiers against two baselines (all-late and a shipping-mode rule). Logistic Regression was selected: it tied for the best test ROC AUC (0.776) and precision (0.895), and its coefficients translate directly into business rules.
4. **Business impact:** re-scored the test orders under each recommended promise and estimated yearly savings, with a sensitivity table for the two uncertain assumptions.

## Repository contents

| File | What it does |
|---|---|
| `01_late_delivery_analysis.ipynb` | Full analysis: business problem, data preparation, EDA, three models, evaluation, recommendations and business impact |
| `02_olist_external_factors.ipynb` / `.html` | Part 2: Olist event study (Black Friday, Feb–Mar 2018 delays, truckers' strike), operational drivers, weather join, and a late-order model |
| `02_olist_external_factors_colab.ipynb` | Same notebook, ready for Google Colab: it downloads the Olist data itself, so you can open it and Run all |
| `fig*.png` | Charts exported from both notebooks |
| `tableau/` | Tableau workbook (`DataCo_Delivery_Dashboard.twb`), its extract (`dataco_orders.hyper`), the order-level and scenario data, and a guide to how the dashboard is built |
| `requirements.txt` | Python libraries needed |

## How to reproduce

1. Download the [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) dataset from Kaggle and put `DataCoSupplyChainDataset.csv` in a folder named `data/` next to the notebook.
2. Install the libraries: `pip install -r requirements.txt`
3. Run `01_late_delivery_analysis.ipynb` from top to bottom.
4. For Part 2, download the [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) CSV files into the same `data/` folder and run `02_olist_external_factors.ipynb` (in Google Colab if you want the weather step).

The raw data is not included in this repository because of its size.

## Methods and tools

Python (pandas, NumPy, scikit-learn, matplotlib, requests), Jupyter / Google Colab, Tableau. Classification (Logistic Regression, Random Forest, Gradient Boosting), grid-search tuning with time-series cross-validation, ROC AUC / precision / recall evaluation, scenario analysis and sensitivity analysis, event-window analysis, geospatial features (haversine distance), permutation importance.

## Limitations

The dataset appears partly simulated (shipping times are spread almost exactly evenly from 2 to 6 days), so exact numbers may differ in a real company. The cost per late order and the lost-sales effect are assumptions, not measured values; I tested a range for both. There is no carrier, warehouse or distance data, so delays within a shipping mode cannot be explained. Random Forest and Gradient Boosting results can shift slightly between runs.

## Next steps

- Solve for the profit-maximizing promise per shipping mode instead of comparing fixed scenarios.
- Design an A/B test for the new promise wording to measure the real lost-sales effect.

This project started as my final project for GBA 6060 (Introduction to Business Analytics).

---

**Rhiana Le** · M.S. Business Analytics, Cal Poly Pomona · [LinkedIn](https://www.linkedin.com/in/lethanhthuyvy)
