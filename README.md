# 🚀 Enterprise Batch Data Pipeline with PySpark

## 📌 Project Overview

This project implements an **Enterprise-Level Batch Data Pipeline** using **PySpark**.
The pipeline processes raw e-commerce transaction data and transforms it into clean, structured, and business-ready datasets.

The system follows a modern **Data Engineering architecture**:

```
Raw Layer → Clean Layer → Curated Layer
```

---

## 🏗️ Architecture

### 1️⃣ Raw Layer

* Input: `ecommerce_raw.csv`
* Stored in: `data/raw/`
* Contains unprocessed transactional data

### 2️⃣ Clean Layer

* Duplicate removal
* Null filtering
* Data validation
* Date formatting
* Adds `total_amount`
* Output format: **Parquet**
* Stored in: `data/clean/`

### 3️⃣ Curated Layer

Business aggregations:

* Revenue per category
* Top 5 products by quantity
* Average transaction value per customer

Stored in:

```
data/curated/
```

---

## 🧠 Technologies Used

* Python 3
* PySpark
* Parquet (Columnar Storage)
* Logging
* Linux (WSL Ubuntu)
* Virtual Environment (venv)

---

## 📂 Project Structure

```
bigdata-project/
│
├── venv/
├── logs/
│   └── batch_pipeline.log
│
├── scripts/
│   └── batch_pipeline_enterprise.py
│
├── data/
│   ├── raw/
│   │   └── ecommerce_raw.csv
│   │
│   ├── clean/
│   │   ├── parquet/
│   │   └── partitioned_by_category/
│   │
│   └── curated/
│       ├── category_revenue/
│       ├── top_products/
│       └── avg_transaction/
│
└── README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/bigdata-project.git
cd bigdata-project
```

---

### 2️⃣ Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install pyspark
```

---

### 4️⃣ Place Dataset

Copy dataset:

```
ecommerce_raw.csv
```

Into:

```
data/raw/
```

Dataset must contain at least **120,000+ records**.

---

## ▶️ Run the Pipeline

Activate virtual environment:

```bash
source venv/bin/activate
```

Run:

```bash
python scripts/batch_pipeline_enterprise.py
```

---

## 📊 Pipeline Processing Steps

1. Initialize Spark Session
2. Load CSV with defined schema
3. Data Cleaning

   * Remove duplicates
   * Remove null values
   * Filter invalid price & quantity
   * Convert transaction_date
4. Transformation

   * Calculate total_amount
5. Aggregation

   * Revenue per category
   * Top 5 products
   * Average transaction value
6. Save results in Parquet format
7. Partition data by category

---

## 📈 Example Console Output

```
ENTERPRISE BATCH PIPELINE STARTED
Spark Session Initialized
Total Raw Records      : 120000
Total Cleaned Records  : 118450
Data Removed           : 1550
PIPELINE COMPLETED SUCCESSFULLY
Total Execution Time: 12.53 seconds
```

---

## 🏢 Enterprise Features

✔ Schema enforcement
✔ Structured logging
✔ Layered architecture
✔ Partitioned storage
✔ Columnar data format (Parquet)
✔ Business metric computation
✔ Scalable Spark configuration

---

## 🎯 Learning Objectives

This project demonstrates:

* Enterprise Data Engineering concepts
* Batch processing architecture
* Spark transformations & aggregations
* Data cleaning best practices
* Parquet optimization
* Production-style project structure

---

## 👩‍💻 Author

Developed as part of Enterprise Big Data Engineering practice.

---

## 📜 License

This project is for educational and demonstration purposes.
