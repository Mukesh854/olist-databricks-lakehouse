###### **# E-Commerce Lakehouse Pipeline (Databricks, PySpark, Delta Lake, Power BI)**



End-to-end data engineering project on the Olist Brazilian e-commerce dataset: raw CSV files go through a Bronze → Silver → Gold medallion pipeline on Databricks and feed a Power BI dashboard.



\## Architecture

```mermaid

flowchart LR

&#x20;   A\[Kaggle CSV files<br/>Unity Catalog Volume] --> B\[Bronze<br/>raw Delta tables]

&#x20;   B --> C\[Silver<br/>cleaned tables]

&#x20;   C --> D\[Gold<br/>star schema]

&#x20;   D --> E\[Power BI dashboard]

```



\## Tech stack

Databricks (Free Edition, serverless), PySpark, Spark SQL, Delta Lake, Unity Catalog, Databricks Jobs, Power BI



\## **Pipeline**



| Layer | What it does |

|---|---|

| Bronze | Loads each CSV as-is into a Delta table, adding ingestion timestamp and source file |

| Silver | Fixes types, removes duplicates, standardizes text, joins category translation |

| Gold | Star schema: 4 dimensions (customers, sellers, products, geolocation) and 4 facts (orders, order items, payments, reviews) |

| Quality checks | Unique IDs in dimensions, no null keys in facts, no orphan order items |



The four stages run as a Databricks Job (bronze → silver → gold → quality\_checks).



\## **Key decisions**



\- \*\*Reviews file:\*\* multi-line comments split rows when parsed. I fixed the read options and removed X remaining malformed rows in Silver.

\- \*\*Geolocation:\*\* \~1M raw rows, \~2.5 lakh exact duplicates. Reduced to one row per zip prefix (averaged coordinates) so joins don't multiply rows.

\- \*\*Order dates:\*\* nulls are valid lifecycle states (canceled, in transit), so I kept them and added `delivery\_days` and `delay\_days`.

\- \*\*Categories:\*\* the translation table is merged into `dim\_products`; 610 products with no category are labelled UNKNOWN.

\- \*\*Revenue\*\* is defined as the sum of item `price`.



\## **Row counts**



| Table | Rows |

|---|---|

| Geolocation | 19015  |

| Customers   | 99441  |

| Sellers     | 3095   |

| Products    | 32951  |

| Payments    | 103886 |

| Items       | 112650 |

| Orders      | 99441  |

| Reviews     | 99224  |





\## **Results**



\### Dashboard : SALES OVERVIEW



!\[Sales Overview Dashboard] (Images/dashboard\_page1.png)



\### Dashboard : Delivery \& Reviews



!\[Delivery and Reviews dashboard] (Images/dashboard\_page2.png)



\### Pipeline (Databricks Job)

!\[Job graph](Images/job\_graph.png)

!\[Job run](Images/job\_run.png)











\## **Dataset**

Olist Brazilian E-Commerce Public Dataset (Kaggle). Data is not included in this repo; download it from Kaggle.



\## Author

Mukesh Patil  

