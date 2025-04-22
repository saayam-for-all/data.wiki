# 🛠️ ETL Pipeline: Nonprofit Data Integration

This page outlines the end-to-end ETL pipeline used to collect, process, and store nonprofit organization data using AWS services. The goal is to create a searchable database that integrates information from IRS public files and the Charity Navigator API, categorized under 6 Saayam categories.

---

## 1️⃣ Data Extraction

### 🔹 Sources:
- [IRS Exempt Organizations BMF](https://www.irs.gov/charities-non-profits/exempt-organizations-business-master-file-extract-eo-bmf) (CSV)
- [Charity Navigator API](https://www.charitynavigator.org) (JSON)

### 🔹 AWS Services:
- **AWS Lambda** (triggered via **Amazon EventBridge** on a monthly schedule)
  - Downloads & parses IRS CSV files
  - Calls the Charity Navigator API
  - Parses JSON responses
  - Uploads raw data to **Amazon S3**

---

## 2️⃣ Data Transformation

### 🔹 AWS Glue:
- Crawls S3 buckets to detect schema
- Cleans, joins, and transforms the data
- Joins IRS and Charity Navigator data using `EIN` (Employer Identification Number) as the primary key
- Applies logic to categorize nonprofits into 6 **Saayam Categories**

---

## 3️⃣ Data Load into Aurora

### 🔹 Amazon Aurora (MySQL/PostgreSQL):
Transformed data is loaded into three tables:

| Table Name           | Description                                         |
|----------------------|-----------------------------------------------------|
| `irs_table`          | Cleaned data from IRS CSV                           |
| `charity_nav_table`  | API-enriched data from Charity Navigator            |
| `saayam_categories`  | Classification metadata used for tagging nonprofits |

---

## 4️⃣ Indexing & Search

### 🔹 Amazon OpenSearch:
- Indexes important fields:
  - `EIN`, `org_name`, `location`, `category`
- Enables fast, full-text search for user queries

---


## 🔚 Goal

Build a scalable, automated pipeline to keep nonprofit data fresh, clean, categorized, and easily searchable.

![ETL Architecture-2](https://github.com/user-attachments/assets/a285853f-4163-43c3-9ab1-d010bbe1e1af)

---

# Non-profit IRS database schema

Column Name | Data Type | Constraints | Description
EIN | VARCHAR(10) | Primary Key, Not Null | Unique Employer Identification Number
NAME | VARCHAR(70) | Not Null | Organization name
STREET | VARCHAR(35) |  | Street address
CITY | VARCHAR(17) |  | City name
STATE | VARCHAR(2) |  | State code
ZIPCODE | VARCHAR(10) |  | Zip code
TAX_PERIOD | VARCHAR(6) | Not Null | Format: YYYYMM — tax period of latest return (used to determine active status)
NTEE_CD | VARCHAR(3) | Not Null | NTEE classification code (primary exempt activity)
FOUNDATION | INT |  | Type of foundation


