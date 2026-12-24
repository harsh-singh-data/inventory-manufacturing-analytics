# Inventory, procurement & manufacturing analytics

Stock coverage (CARE), stock norms, procurement, yield and packaging-loss analytics

> Case study. The work was done at Sundrop Brands; code and data belong to the company, so this repo covers the problem, the design and the results.

**Stack:** SQL (Oracle, PostgreSQL), Python, Apache Superset, Excel exports

## The problem
Planners had stock in one place and demand plans in another, so depots looked covered while channels starved. Procurement and manufacturing tracked open orders and yield in hand-exported files. I built coverage, norms and plant analytics straight from the ERP.

## How it works
```mermaid
flowchart LR
  INV[(On-hand stock)] --> C{CARE coverage index<br/>depot x SKU x channel}
  RES[(ERP reservations)] -->|own channel only| C
  PLAN[(Demand plan<br/>4 channels)] --> C
  C --> A[Sales action lists<br/>push / slow / extra]
  C --> N[Weekly stock norms<br/>truck plan]
  PO[(PRs and POs)] --> P[Procurement tracker]
  BC[(Batch costs)] --> Y[Yield + RM efficiency]
```

<!--AUTO-->
## Results
- Scored **stock coverage of demand plan** per depot x SKU x channel by building a **value-weighted coverage index**; split shared-depot stock, E-Com plan and sales by **6 accounts** (Blinkit, Zepto, Swiggy, Amazon, BigBasket, Flipkart; ₹26.2 Cr plan) and HFS sales **by region** (5 regions, 33 depots) and added a Value/Cases/Units/Volume (MT) view across 279 SKUs; then took **Oracle-reserved stock (~1.04M units, 1,937 reservations)** off free stock daily and gave it back only to the channel it is booked for (customer -> channel via sales history, 100% of sales-order reservations mapped), so picked HFS/MT/E-Com orders and depot transfers stop counting as cover for other channels; added a **Sales action** view for the sales team that turns stock-in-hand gaps into **3 ranked lists (5,100+ depot x channel x SKU lines, ₹16.6 Cr to sell)**: push to plan, slow movers, extra stock above plan, on the dashboard and in the Excel download; made every report reconcile across all 7 SKU levels by building a self-updating SKU check that scans every report table (1,230 finished-goods SKUs, new reports included automatically) and auto-fills missing mapping (20 new SKUs, ~45 blank levels) with a Pulse notice for review
- Set **weekly stock norms by category x location** and a **per-depot truck plan** by phasing 6 months of sales. Extended it to a **month-end stock plan for 5 channels** (**5,366** location x SKU lines, **2,43,241 cases** to keep, plus a norm-based timing plan with send-by dates from **2,281 measured shipments**), back-tested at **111%** of actual last-week sales for HFS, buffer included.
- Sized FG holding at **305,512 cases / 445,563 CFT** (L3M) by joining on-hand stock to item-master case data; live as a daily Oracle report covering **90 days** of stock with **12 multi-select filters** and an Excel action list
- Moved procurement's **5 hand-exported Excels** to a **daily Oracle pull** feeding a **49-chart** tracker; on 7 Dec 2026 traced P₹that showed unfulfilled despite matching POs to **Oracle line splits**, removing **702 double-counted PR lines** (half the 'Open' list and 692 false 'Cancelled'); on 21 Dec 2026 fixed a same-name item mix-up (**10 items, 179 PR lines** showed another item's name) and added item codes to all **7 item tables**
- Automated the **monthly yield and RM efficiency boards** on **98,034 batch-cost lines** with parity checks
- Exposed **packaging-material loss in Rs** per plant by valuing inventory variance at plant-month rates
<!--/AUTO-->
