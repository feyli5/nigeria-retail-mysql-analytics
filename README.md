# Nigerian Retail & POS Cloud MySQL Analytics

An end-to-end **SQL & Python** database project connecting **Google Colab** to a live cloud **MySQL** server (hosted on Aiven) to analyze retail and POS transaction performance across **Maraba**, **Ado**, and **Ikeja**.

## SQL Concepts & Queries Implemented
* **Schema Design & DDL:** Created relational MySQL tables (`sales` and `branches`) with enforced `PRIMARY KEY` constraints via `SQLAlchemy`.
* **Filtering & Sorting (`WHERE`, `ORDER BY`):** Isolated high-value transactions exceeding **₦20,000** ranked by Naira volume.
* **Aggregations (`GROUP BY`, `SUM`, `AVG`, `COUNT`):** Calculated total branch revenue, transaction counts, and average ticket size across locations.
* **Relational Joins (`INNER JOIN`):** Joined transaction logs with branch manager targets to compute target variance across branch leads (**Okpe Levi**, **Jennifer Ebube**, and **Okpe Daniel**).

## Tech Stack
* **Database:** Cloud MySQL (Aiven)
* **Python Libraries:** `SQLAlchemy`, `PyMySQL`, `Pandas`
