# Nigerian Retail & POS Cloud MySQL Analytics + Live JSON ETL

An end-to-end **SQL, REST API, and Python** data engineering project connecting **Google Colab** to a live cloud **MySQL** server (hosted on Aiven) to analyze retail and POS transaction performance alongside real-time weather data across **Maraba**, **Ado**, and **Ikeja**.

## SQL & Data Engineering Concepts Implemented
* **Live REST API & JSON ETL Pipeline:** Fetched real-time weather JSON (`requests`, `params`) from the Open-Meteo API for Maraba/Ado and Ikeja, transformed it via `Pandas`, and loaded it into a cloud MySQL `live_weather` table.
* **Schema Design & DDL:** Created relational MySQL tables (`sales`, `branches`, and `live_weather`) with enforced `PRIMARY KEY` constraints via `SQLAlchemy`.
* **Filtering & Sorting (`WHERE`, `ORDER BY`):** Isolated high-value transactions exceeding **₦20,000** ranked by Naira volume.
* **Aggregations (`GROUP BY`, `SUM`, `AVG`, `COUNT`):** Calculated total branch revenue, transaction counts, and average ticket size across locations.
* **Relational Joins (`INNER JOIN`):** Joined transaction logs with branch manager targets to compute target variance across branch leads (**Okpe Levi**, **Jennifer Ebube**, and **Okpe Daniel**).

## Tech Stack
* **Database:** Cloud MySQL (Aiven)
* **APIs & Formats:** REST APIs, JSON, Open-Meteo API
* **Python Libraries:** `SQLAlchemy`, `PyMySQL`, `Pandas`, `Requests`
