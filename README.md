# 🚂 Real-Time Train Delay Monitor
### *End-to-End Data Engineering Pipeline & Live Monitoring System*

## 🎯 Executive Summary
This project bridges the gap between raw, messy logistics data and actionable operational insights. Utilizing **Databricks and Spark**, I engineered a real-time ETL pipeline that ingests live Indian Railways status feeds, processes them through a **Medallion Architecture**, and serves a high-fidelity monitoring dashboard. 

**The Goal:** To provide a single source of truth for network-wide train delays, resolving issues of data duplication and stale status updates common in public transit APIs.

---

## 🏗️ Architecture & Technical Stack



* **Platform:** Databricks (Unified Analytics Platform)
* **Storage:** Delta Lake (for ACID transactions and Time Travel)
* **Language:** PySpark (Ingestion) & Spark SQL (Transformations)
* **Orchestration:** Notebook-based workflows with automated refresh cycles.

### **The Medallion Flow**
1.  **Bronze (Ingestion)**: A Python-based scraper fetches real-time JSON payloads from live APIs. Data is stored in its raw format to ensure zero data loss during ingestion.
2.  **Silver (Transformation)**: 
    * **Time-Series Normalization**: Converted all API timestamps to **IST (Indian Standard Time)** for regional accuracy.
    * **Deduplication Logic**: Implemented `ROW_NUMBER()` window functions partitioned by `train_id` to filter out redundant API pings and only persist the most recent update.
3.  **Gold (Business Logic)**: 
    * **Feature Engineering**: Developed logic to categorize delays (Heavy vs. Slight) and formatted raw minutes into human-readable strings (e.g., "1h 20m").
    * **Serving Layer**: Optimized SQL Views designed for low-latency dashboard rendering.

---

## 💡 Engineering Challenges & Solutions

### **1. The "Ghost Train" Problem (Data Deduplication)**
* **Challenge**: APIs often return multiple records for the same train at different sync intervals, causing "flickering" or inaccurate data on the dashboard.
* **Solution**: I implemented a robust deduplication strategy using Window Functions. By partitioning by `train_id` and ranking by `status_update_time`, I ensured the dashboard only displays the absolute latest status, reducing data noise significantly.

### **2. Visualizing "Zero" Values (On-Time Status)**
* **Challenge**: "On Time" trains (0 mins delay) were invisible on bar charts because a value of zero has no height/length, leading to confusion about whether the data was being tracked.
* **Solution**: Engineered a "Chart Helper" column that injects a nominal visual value (2 mins) for On-Time status. This ensures 100% visibility of the tracked fleet while maintaining mathematical accuracy in labels.

### **3. Automated Data Retention & Performance**
* **Challenge**: Real-time streams lead to "storage bloat" and degraded query performance over time.
* **Solution**: Scripted an automated cleanup policy using `DELETE` and `VACUUM` commands to prune records older than **48 hours**, keeping the workspace high-performing and cost-efficient.

---

## 📊 Dashboard Preview
![Live Train Delay Status Dashboard](images/final_chart.png)
*Features: Real-time delay counters, horizontal bar charts for readability, and color-coded status alerts.*

---

## 🚀 Repository Structure
* `01_Train_Ingestion`: Python notebook for API scraping and Bronze table creation.
* `02_Train_Transformation`: Spark SQL notebook for Silver layer cleaning and deduplication.
* `03_Train_Live_Dashboard`: SQL logic for Gold views and dashboard queries.

---

## 🧠 Lessons Learned
* **Schema Evolution**: Learned how to handle unexpected changes in API response structures without breaking the pipeline.
* **User-Centric Design**: Realized that data accuracy is only half the battle; formatting data for human readability (emojis, "h m" strings) is critical for dashboard adoption.
* **Software vs. Data Engineering**: Applied my software engineering background (clean code, error handling) to the data world to build a more resilient pipeline.

---
**Contact:** [Amit Jamshetty] | [https://www.linkedin.com/in/amit-jamshetty-57b46321a/]