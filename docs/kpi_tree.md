kpi_tree_md = """# Blinkit Delivery SLA KPI Tree (Mumbai & Bengaluru)

## 1. North Star Metric
* **On-Time Delivery Rate (`on_time_pct`):** `77.9025` (share of clean orders with `delivery_min <= 10`, expressed as a percentage) — **Owner:** Regional Operations Director

## 2. Influencing Metrics
* **Mean Delivery Time (`mean_delivery_min`):** `8.7362` minutes — Lowering average delivery minutes directly increases the share of orders completed at or below the 10-minute SLA threshold. — **Owner:** Dark Store Operations Manager
* **Evening Peak Order Share (`evening_peak_orders / rows_clean`):** `2757 / 8734` = `0.3157` (`31.5663%` of clean orders) — A higher share of orders concentrated in evening peak hours (19:00–22:59) increases congestion pressure and pulls `on_time_pct` down when capacity is tight. — **Owner:** Rider Fleet & Shift Lead
* **Fruits & Vegetables Order Share (`fruits_veg_orders / rows_clean`):** `1891 / 8734` = `0.2165` (`21.6510%` of clean orders) — Because fresh produce picking adds handling time compared with packaged items, a higher share of Fruits & Vegetables orders can slow fulfillment and reduce `on_time_pct`. — **Owner:** Store Picking & Inventory Lead
* **Daily Order Volume (`rows_clean / distinct_order_dates`):** `8734 / 28` = `311.9286` orders per day — Higher daily order volume increases queue and dispatch load across stores and riders, which can lower `on_time_pct` if staffing does not scale with demand. — **Owner:** Demand & Capacity Planning Lead

## 3. Guardrail Metrics
* **Strict On-Time Delivery Rate (`on_time_pct_strict`):** `65.0905` (share of clean orders with `delivery_min < 10`, as a percentage) — Pushing `on_time_pct` by clustering deliveries right on the 10-minute boundary can leave `on_time_pct_strict` flat or slipping if orders bunch up at 10 minutes. — **Owner:** Dispatch & Routing Lead
* **Median Delivery Time (`median_delivery_min`):** `9.0000` minutes — Focusing on fast orders or extreme outliers can leave typical middle-of-the-pack deliveries unchanged or slower if routine bottlenecks are ignored. — **Owner:** Cluster Operations Lead
* **Blank Delivery Time Share (`blank_delivery_min / rows_after_dedupe`):** `266 / 9000` = `0.0296` (`2.9556%` of deduplicated orders) — Rushing reporting or dropping/ignoring unrecorded delivery times to make SLA numbers look cleaner can hide late or failed deliveries and distort `on_time_pct`. — **Owner:** Data & Telemetry Engineering Lead

## 4. What This Tree Shows and What Part C Adds
This KPI tree is descriptive because it summarizes what happened across the four-week cleaned dataset, and Part C adds prescriptive and explanatory sizing by modeling delivery time drivers, estimating minutes saved for three candidate fixes, and checking where the model leaves unexplained cluster slowness.
"""
with open("docs/kpi_tree.md", "w") as f:
    f.write(kpi_tree_md)

print("Saved docs/kpi_tree.md")
