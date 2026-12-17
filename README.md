# Customer Retention & Repeat-Purchase Analysis — UCI Online Retail II (Dec 2009 – Dec 2011)

All numbers below come from the executed notebooks in `notebooks/` (tables in `reports/`, figures in `figures/`).
Scope: **identified customers only** (CustomerID present). Retention is *repeat purchase*, not churn.

## Executive summary
1. **Early cohorts are not evidence of better acquisition.** Dec09–Feb10 first-observed customers retain far better at M3 (55.2%) than the calendar-matched Dec10–Feb11 cohorts (29.5%); the gap persists after adjustment (OR 2.04, 95% CI 1.79–2.33). The likeliest explanation is left-truncation: many "first observed" customers in the first three months were existing customers.
2. **Second order is the main lever.** At day 60, 63% of eligible customers have placed only one order; their cumulative repurchase within 90 days after the landmark is 34% vs 58% (2 orders) and 78% (3+). Wider Product Breadth and higher AOV are associated with faster repurchase (HR 1.09 and 1.15 per +1 SD), and first purchases made in Oct–Dec are associated with slower return (HR 0.83 overall, 0.59 once early cohorts are excluded).
3. **Cancellation is not a "slower repurchase" signal here.** Customers with ≥1 credit note in the first 60 days repurchase *faster* (HR 1.17, 95% CI 1.09–1.27). This most plausibly reflects engagement/exposure (credit notes need prior orders), so the data give no support for prioritising cancellations as a driver of delayed repeat purchasing.
4. **Year-end priority list: 260 high-value customers show delayed-purchase risk signals** (£2.3M historical revenue, 16% of the active population's revenue); 579 high-value customers look healthy and hold 60% of revenue. A backtest on earlier snapshots shows the flags separate buyers from non-buyers (high-value: 62% vs 78% bought in the next 60 days) but ranking power is modest (AUC 0.58–0.61).
5. **Practical caution:** relative-to-own-interval lateness ranks customers *no better than raw recency* in the backtest (AUC 0.51–0.54 vs 0.61–0.62 among customers with a reliable cycle), so treat the own-cycle ratio as an interpretable trigger, not a better predictor.

## 1. Data quality (notebook 01)
| Item | Value |
|---|---|
| Rows in CSV (both sheets, concatenated) | 1,067,371 |
| Sheet-overlap rows removed | 22,523 (1,088 invoices dated 1–9 Dec 2010 present in both sheets, verified line-for-line identical; only the sheet-1 copy dropped) |
| Rows after overlap removal | 1,044,848 · 2009-12-01 → 2011-12-09 |
| Within-invoice exact duplicate rows (kept) | 11,812 |
| Missing CustomerID | 22.5% of rows · 7.8% of sale invoices · 15.1% of sale revenue |
| Credit-note (C) lines / Adjustment (A) lines / other invalid (qty≤0 non-C or price≤0) | 19,165 / 6 / 6,024 |
| Non-merchandise sale lines (POST, DOT, M, C2, ADJUST*, gift vouchers, …) | 4,584 (excluded from orders, revenue, breadth) |
| Credit notes (identified customer, merchandise): "cancellation" (≤7 days after matching sale) vs "return" | 5,828 vs 11,813 lines (proxy; dataset has no dispatch flag) |
| Orders ≥95% reversed within 7 days (excluded from valid purchases) | 177 (0.48%; includes the £168k and £77k orders later credited) |
| **Valid orders / valid identified customers** | **36,417 / 5,848** |

*Definitions.* Valid purchase = merchandise line, Qty>0, Price>0, identified customer, order not fully reversed. **Cancellation Rate** = credit-note invoices ÷ orders placed (valid + fully reversed) in the stated window. Wholesale-like = median units per order ≥ P90 (382 units); 10% of customers, 34% of identified revenue.
*Selection bias.* Anonymous invoices are small baskets (median 31 vs 152 units), typical of guest checkouts, so all retention figures describe registered/identified buyers and likely overstate whole-shopper retention.
*Sheet labels* are not in the CSV; the boundary was inferred from the single backward date jump at row 525,461.

## 2. Cohorts (notebook 02)
Retention = ≥1 repeat order on a later date within 30/90/180 days of first purchase; a cohort is compared at M-k only if every member can be observed for k days (M1 ≤ Oct-11, M3 ≤ Aug-11, M6 ≤ May-11).

| Group (mature only) | n | M3 | M6 | Orders/cust 90d | Breadth 90d | AOV 90d | Cancel rate 90d |
|---|---|---|---|---|---|---|---|
| A Early observed Dec09–Feb10 | 1,693 | 55.2% | 74.2% | 2.48 | 42.0 | £467 | 20.0% |
| B Mar–Nov 2010 | 2,541 | 38.4% | 53.9% | 1.78 | 35.1 | £376 | 18.1% |
| C Dec10–Feb11 (calendar-matched to A) | 275 | 29.5% | 44.4% | 1.59 | 29.6 | £394 | 15.9% |
| D Mar–Aug 2011 | 713 | 43.3% | 54.2% (n=397) | 1.89 | 35.8 | £401 | 15.9% |

* Group A also has larger first baskets (median £307 vs £250 for C), more UK (93.6% vs 86.2%) and more wholesale-like first orders (14.0% vs 9.5%), consistent with an established-customer mix. Cohort 2010-12 has a very low M1 (5.3%), driven by the Christmas shutdown.
* Seasonality (all mature cohorts, M3): first purchase Oct–Nov 34.6%, Mar–Sep 40.8%, Jan–Feb 46.7%, Dec 56.0% (Dec includes Dec-2009). Mar–Sep cohorts 2010 vs 2011: 39.9% vs 43.3%.
* Adjusted logistic model (M3, first-visit features only): early cohort OR 2.04; log first-visit revenue OR 1.38 per log-unit (1.26–1.52); wholesale-like first order OR 0.97 (n.s., so its raw advantage (52.6% vs 42.6%) is explained by order size); UK and Oct–Dec season n.s.
* Geography (M3): Europe ex-UK 48.4% (n=308), UK 44.1%, Other 33.1% (n=142, wide CI). Patterns worth testing, not causal.
* Any credit note within 90 days vs retention (67% vs 36%) is *not* interpretable: only customers who order can cancel, and repeat buyers have more chances.

## 3. Landmark survival (notebook 03)
* Landmark day 60, minimum 30 days of follow-up ⇒ first purchase ≤ 2011-09-10. **Eligible 5,254 of 5,848** (594 excluded). **Events 3,725; censored 1,529 (29.1%).** Potential follow-up after landmark: median 504 d (IQR 341–617; min 31). Reverse-KM median follow-up 413 d. Event rate falls with later first purchase (90% for Q4-2009 entrants vs 50% for Q3-2011), reflecting follow-up length as well as behaviour.
* **KM:** median time to first repurchase after day 60 = 111 d; S(90)=0.543 (45.7% repurchased), S(180)=0.407, S(365)=0.276.
* **Cox PH** (n=5,254; events 3,725; concordance 0.669; LR p≈1e-242). HR>1 = faster repeat purchase.

| Predictor (coding) | HR | 95% CI | p | Reading |
|---|---|---|---|---|
| 2 baseline orders (ref 1) | 1.25 | 1.12–1.41 | <0.001 | faster |
| 3+ baseline orders | 1.83 | 1.57–2.12 | <0.001 | faster |
| Product Breadth, +1 SD of log | 1.09 | 1.05–1.14 | <0.001 | faster |
| AOV, +1 SD of log | 1.15 | 1.10–1.20 | <0.001 | faster |
| Any credit note (ref none) | 1.17 | 1.09–1.27 | <0.001 | faster |
| Longer since last purchase at day 60, +1 SD | 0.81 | 0.77–0.86 | <0.001 | slower |
| Wholesale-like (ref not) | 0.96 | 0.86–1.07 | 0.48 | no difference |
| UK (ref non-UK) | 1.00 | 0.89–1.13 | 0.96 | no difference |
| First purchase Oct–Dec (ref other) | 0.83 | 0.77–0.89 | <0.001 | slower |
| Early cohort (ref later) | 1.70 | 1.59–1.82 | <0.001 | faster (pre-existing customers likely) |

* **Proportional hazards:** Schoenfeld tests reject PH for 3+/2 orders, recency and Q4 (p<0.03); breadth, AOV, cancellation, wholesale, UK, early cohort pass. The frequency effect fades over time (3+ orders: HR 2.18 in days 1–90 after the landmark, 1.19 after day 90), so the primary HRs are time-averaged. Stratifying on early cohort leaves HRs unchanged; excluding early cohorts raises breadth to 1.17 and sharpens Q4 to 0.59.
* Cancellation modelled as a continuous rate (per +10 pp): HR 1.018 (1.008–1.027), same direction.
* **Biases:** eligibility depends only on calendar time (no outcome-based exclusions; customers who already repurchased in baseline stay in); follow-up is very uneven; Christmas seasonality distorts the time scale; early cohorts are left-truncated.

## 4. Year-end prioritisation (notebook 04) — separate population, not the Day-60 model
Population: 3,468 customers with ≥1 order in the last 180 days of data (to 2011-12-09). 60.6% have ≥4 order-days (own-cycle usable); others are scored against the pooled gap benchmark (P75 = 71 days) and flagged low-confidence. YoY frequency/breadth change is measurable for 29.2%.
*Value:* top quartile of mean percentile rank of revenue and order-days. *Delayed-purchase risk:* overdue (≥2× own median interval, or beyond pooled P75 if limited history) **or** order-days in last 90 d ≤50% of same window a year earlier.

| Quadrant | Customers | Historical revenue | Share of revenue | Backtest: bought in next 60 d |
|---|---|---|---|---|
| High value · High risk | 260 (7.5%) | £2.32M | 15.9% | 62.4% |
| High value · Low risk | 579 (16.7%) | £8.77M | 60.2% | 78.3% |
| Low value · High risk | 788 (22.7%) | £0.99M | 6.8% | 22.3% |
| Low value · Low risk | 1,841 (53.1%) | £2.48M | 17.0% | 38.7% |

* **Backtest** (snapshots 2011-03-09, 06-09, 09-09, same rules, data up to snapshot only): purchase rate is ~57–61% at 0.5–1.5× own interval and falls to 46% at 3–5× and 37.5% beyond 5×. Pooled logistic model (controls: recency, order-days, revenue): overdue OR 0.67 (0.59–0.77), YoY frequency drop 0.74 (0.63–0.89), breadth drop 0.81 (0.70–0.94) for buying in the next 60 d. Naive comparison of the frequency-drop flag looks reversed (selection: only formerly active customers can be flagged); within the measurable group, flagged customers bought 51% vs 85%.
* High value · High risk triggers: YoY frequency drop only 175 (median 25 d since last order, i.e. recently active), overdue + drop 54, overdue only 31. **"Saveable sweet spot" (hypothesis):** overdue but not yet long gone (2–5× own interval) — 69 customers. The backtest shows purchase probability still ~46–54% in that range, so there is both room and risk; whether outreach changes the outcome is unknown without an experiment.
* Context: the High value·High risk group has little low-breadth exposure (6.5%) and 83% have had a credit note (89% of the healthy high-value group), so these descriptors do not distinguish it.
* Full list: `reports/priority_customers.csv`.

## 5. Recommended experiments (randomised A/B; observational data cannot give uplift)
| # | Supporting finding | Target | Intervention | Primary metric (guardrails) |
|---|---|---|---|---|
| 1 | 1-order customers at day 60 repurchase far more slowly (34% vs 58% by 90 d); breadth HR 1.09/SD | Customers with exactly 1 baseline order at day 45–60, low Product Breadth (≤15 products) | Complementary-product recommendation / bundle at order confirmation and day-30 email | Second-order rate by day 120; breadth at second order (margin, unsubscribe) |
| 2 | Oct–Dec first buyers return slower (HR 0.59 excl. early cohorts) | First-time buyers Oct–Dec | Post-season "welcome back" message with spring range, timed Jan–Feb | Repurchase within 60 d of send (cost per incremental order) |
| 3 | Purchase probability drops past ~3× own interval; overdue OR 0.67 | High-value, own-cycle ≥4 order-days, days since last 1.5–4× median interval | Reorder reminder with personalised last-basket link vs no message | Order within 30 d; revenue per customer (discount leakage) |
| 4 | YoY frequency drop independently lowers purchase odds (OR 0.74) | High-value customers with a YoY drop and recent last order (175 customers) | Personalised outreach / account review call vs standard marketing | Order-days and revenue over next 90 d vs control |
| 5 | Cancellation did *not* predict slower repurchase (HR 1.17) | Customers with repeated credit notes | **Operational investigation, not a campaign**: stock-outs, fulfillment errors, return reasons (not in this dataset) | Credit-note rate by product/supplier; follow-up of any cohort with unusually high rates |

Sample sizes are small for group 3/4 (hundreds), so pre-register effect sizes and consider pooling across months.

## 6. Limitations
* Identified customers only (15% of revenue and 22.5% of rows are anonymous); unknown pre-2009 history; "first observed" is not acquisition.
* Cancellation vs return is a heuristic (7-day match window); no product margin, channel, price promotions or stock-out data.
* Event/day granularity; same-day invoices count as one visit; 9 Dec 2011 is partial.
* Cox HRs are associations; PH is approximate for frequency, recency and Q4 effects; follow-up is uneven.
* Prioritisation thresholds (2× interval, ≤50% YoY drop, top quartile value) were set a priori and checked only through a backtest on the same dataset; they are heuristics, not tuned or validated for uplift. Risk-flag AUC is modest (0.58–0.61).

## 7. Reproduce
```bash
pip install -r requirements.txt
# place online_retail_II.csv where common.py RAW_PATH points (default /mnt/user-data/uploads/online_retail_II.csv)
./run_all.sh        # jupytext -> notebooks/*.ipynb, executed in order 01→04 (~30 s)
```
Sources are the percent-format scripts in `nb_src/`; shared definitions live in `src/common.py`.
