data_dict_md = """# Data Dictionary — `data/orders_raw.csv`

| table | column | meaning | unit or allowed values | owning team | data-quality risk |
| :--- | :--- | :--- | :--- | :--- | :--- |
| orders_raw | order_id | Unique order number | Positive integer (1–9000 in raw generator) | Order Management Platform Team | Planted defect: 60 exact duplicate rows (`duplicate_rows` = 60 in `outputs/part_a_results.txt`), reducing 9060 raw rows to 9000 after deduplication. |
| orders_raw | store_id | Dark store that served the order | Positive integer (1–12 across Mumbai and Bengaluru) | Store Operations & Master Data Team | Incorrect store ID mapping would assign an order to the wrong cluster or city, distorting cluster-level SLA comparisons. |
| orders_raw | cluster | Dark-store cluster name | Text; 6 standard values after cleaning: Andheri, Powai, Thane, Koramangala, Whitefield, HSR Layout | Cluster Operations Lead | Planted defect: inconsistent spellings, casing, and spacing creating 17 distinct raw spellings (`distinct_cluster_spellings_before` = 17, cleaned to `distinct_cluster_after` = 6). |
| orders_raw | city | City where the dark store operates | Text; Mumbai or Bengaluru | Regional Operations Team | City totals depend on accurate store-to-city tags; mislabelled cities would skew city-wide SLA headlines and order counts. |
| orders_raw | category | Product category of the order | Text; 5 standard values after cleaning (including Dairy & Bread, Fruits & Vegetables, Snacks & Beverages) | Merchandising & Catalogue Team | Planted defect: inconsistent casing and "and" vs "&" variants creating 10 distinct raw spellings (`distinct_category_spellings_before` = 10, cleaned to `distinct_category_after` = 5). |
| orders_raw | order_ts | Order placement timestamp | Text formatted as `YYYY-MM-DD HH:MM:SS` (5 October to 1 November 2026) | Data & Telemetry Engineering Lead | Incorrect formatting or timezone drift would break `order_hour` slicing (`int(ts[11:13])`) and assign orders to the wrong time band. |
| orders_raw | items | Number of items in the order | Positive integer | Store Picking & Inventory Lead | Outliers or unvalidated basket sizes could distort regression slopes for picking time and overestimate the impact of basket size on delivery minutes. |
| orders_raw | distance_km | Distance from dark store to customer | Decimal number in km (`<= 10` km valid; synthetic valid range 0.3–6.0 km) | Dispatch & Routing Lead | Planted defect: 42 impossible values with `distance_km > 10` (`impossible_distance` = 42), replaced with `median_valid_distance` = 1.8000 before analysis. |
| orders_raw | riders_per_open_order | Riders online per open order when the order was placed | Positive decimal ratio | Rider Fleet & Shift Lead | Strongly tracks evening peak demand rather than being an independent lever, creating multicollinearity if kept alongside `evening_peak` in regression. |
| orders_raw | delivery_min | Minutes from order placement to delivery | Numeric minutes (`<= 90` valid; SLA on-time is `<= 10`) | Data & Telemetry Engineering Lead | Planted defects: 266 blank rows (`blank_delivery_min` = 266, dropped in cleaning) and 23 impossible values with `delivery_min > 90` (`impossible_delivery` = 23, replaced with `median_valid_delivery` = 9.0000). |
"""
with open("docs/data_dictionary.md", "w") as f:
    f.write(data_dict_md)

print("Saved docs/data_dictionary.md")
