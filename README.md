# Automobile Insurance Complaints Analysis (2009–2016)

A diagnostic analysis of automobile insurance complaint trends, premium progression, and multi-company performance built in **Microsoft Power BI** using filing data from **2009 to 2016**[cite: 2].

## 🎯 Project Objectives
* Analyze automobile insurance complaint patterns and yearly trends across the 2009–2016 study period.
* Study year-by-year premium progression across insurers.
* Compare five major insurance providers across complaint volume, upheld claims, premiums written, and complaint ratios.
* Identify the primary insurer requiring operational and customer-service improvement.
* Deliver an interactive, two-page Power BI dashboard to support data-driven monitoring[cite: 2].

## 📂 Repository Contents
* **`automobile insurance project.pbix`** — Interactive Power BI Desktop report featuring KPI cards, trend lines, company slicers, and comparative performance tables.
* **`Automobile_Insurance_Complaints_Presentation.pptx`** — Slide deck covering project scope, complaint category breakdowns, five-company comparisons, and strategic recommendations.

## 📊 Dataset & Scope
* **Timeframe:** Filing years **2009–2016** (company-level yearly records).
* **Core Metrics:** `Total Complaints`, `Upheld Complaints`, `Question of Fact Complaints`, `Not Upheld Complaints`, `Premiums Written ($M)`, `Complaint Ratio`, and `Ranking`[cite: 2].

## 📈 Key Analytical Findings

### 1. Yearly Complaint Trends
* Average complaints per company-year dropped by **~48.8%**, falling from **37.61 in 2009** to **19.26 in 2016** (with a temporary spike to **26.39 in 2014**)[cite: 2].

### 2. Complaint Category Breakdown (Total: 35,919)

| Complaint Category | Total Count | Share of Total |
| :--- | :---: | :---: |
| **Not Upheld Complaints** | 20,229 | 56.3% |
| **Question of Fact Complaints** | 11,474 | 31.9% |
| **Upheld Complaints** | 4,216 | 11.7% |
| **Total** | **35,919** | **100%** |

### 3. Five-Company Performance Comparison

| Company | Total Complaints | Upheld Complaints | Premiums Written ($M) | Avg Complaint Ratio |
| :--- | :---: | :---: | :---: | :---: |
| **GEICO General** | 3,898 | 171 | 13,514.383 | 0.0126 |
| **State Farm Mutual** | 2,629 | 326 | 9,557.517 | 0.0348 |
| **Allstate** | 4,949 | 760 | 7,951.467 | 0.0886 |
| **Liberty Mutual Fire** | 1,113 | 132 | 3,405.324 | 0.0374 |
| **Progressive Casualty** | 682 | 50 | 1,748.298 | 0.0619 |

### 4. Spotlight: Improvement Focus & Top Performer
* **Primary Improvement Focus — Allstate:** Recorded the highest total complaints (**4,949**), highest upheld complaints (**760**), and highest average complaint ratio (**0.0886**) among the five insurers. While Allstate reduced complaints from **1,350 (ratio: 0.1423) in 2010** to **237 (ratio: 0.0308) in 2015–2016**, ongoing complaint-ratio monitoring remains essential[cite: 2].
* **Benchmark Performer — GEICO General:** Achieved the highest total premiums written (**$13,514.38M**) alongside the lowest average complaint ratio (**0.0126**) in the group[cite: 2].

## 🖥️ Power BI Dashboard Structure
* **Page 1 (Trend & Overview):** KPI cards, yearly complaint trends, premium progression, complaint-type trends, company slicers, and high-level company comparisons.
* **Page 2 (Company Comparison):** Upheld complaints by insurer, average ranking, premiums written, average complaint ratio, and a detailed comparison matrix[cite: 2].

## 💡 Strategic Recommendations
* **Strengthen Dispute Resolution:** Focus on improving complaint-handling workflows, particularly for **Allstate**.
* **Monitor Ratios Alongside Volume:** Evaluate complaint ratios relative to premiums written rather than tracking raw complaint counts alone.
* **Root-Cause & Anomaly Audits:** Regularly review complaint categories and investigate sudden year-over-year shifts in complaints or premiums.
* **Enrich Forecasting Models:** Incorporate external economic, regulatory, and claims-frequency data alongside formal time-series models before projecting future premiums[cite: 2].

## 🚀 How to View
1. Clone the repository:
   ```bash
   git clone [https://github.com/poojaa023/Automobile_insurance.git](https://github.com/poojaa023/Automobile_insurance.git)
