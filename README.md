<div align="center">

# 📊 Campaign Performance Analysis
### Uncovering a Hidden Crossover Effect That Redefines Marketing Budget Allocation

**500 customer interactions analyzed · $14,659.60 in revenue dissected · 1 counter-intuitive insight surfaced**

[![Excel](https://img.shields.io/badge/Tool-Excel%20%2F%20WPS-217346?style=flat-square&logo=microsoft-excel&logoColor=white)](.)
[![PivotTable](https://img.shields.io/badge/Method-PivotTable%20Analysis-2E74B5?style=flat-square)](.)
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)](.)

</div>

---

> **"Campaign B outperforms Campaign A"** — that conclusion is **incorrect**.
> A rigorous multi-dimensional analysis reveals that *Existing* and *New* customers respond to campaigns in
> **opposite directions** — a statistically significant *crossover effect* that, when overlooked, can cause
> a marketing team to systematically misallocate budget at scale.

| Metric | Result |
|---|---|
| 🎯 Overall Conversion Rate | **47.8%** |
| 💰 Total Revenue Analyzed | **$14,659.60** |
| 📈 Time-on-Site → Conversion Correlation | **0.85** (very strong) |
| 🔍 Counter-intuitive Insight Discovered | **Crossover effect** — Customer Type × Campaign interaction |
| 🧮 Pivot Tables Constructed | **9 tables** across 5 analytical dimensions |

---

## 🖼️ Dashboard Preview

<div align="center">
<img src="assets/dashboard-preview-raw.png" alt="Campaign Performance Dashboard Preview" width="720">

*<i>See the [Reproduction Guide](#-how-to-reproduce) to open the full interactive dashboard.</i>*
</div>

---

## 🧠 Business Problem

A marketing team executed two campaign types (A & B) across three channels — Email, Instagram, and Web Banner — over a one-week period, targeting both *Existing* and *New* customer segments. Three strategic questions were posed:

1. **Efficiency** — Which channel and campaign type drives the highest return per interaction?
2. **Segment Heterogeneity** — Do all customer segments respond uniformly to each campaign type, or do meaningful differences exist?
3. **Predictive Signal** — Is there a measurable behavioral indicator that predicts conversion *before* a purchase occurs?

These questions are not merely academic. The answers carry direct implications for budget prioritization, channel investment strategy, and the structural design of future campaigns.

---

## 🔑 Key Findings

### 1. Email is the Dominant Revenue Channel
Email achieved the highest conversion rate at **55.1%** and contributed **54% of total revenue** — outperforming digital-native channels including Instagram and Web Banner. This finding reinforces the strategic case for sustained investment in direct-channel communication, even in an increasingly social-media-driven landscape.

### 2. Time-on-Site Functions as a Leading Conversion Indicator
A Pearson correlation of **r = 0.85** was identified between session duration and conversion outcome. Customers who converted spent, on average, **2.5× longer on-site** than those who did not. This behavioral signal represents a high-value opportunity for real-time intervention strategies — including dynamic content personalization and precision remarketing — without requiring additional demographic data collection.

### 3. The Crossover Effect — The Central Finding
Aggregate-level reporting suggested Campaign B was the stronger performer overall. **This interpretation is misleading.**

A customer-type-stratified analysis revealed a statistically meaningful *interaction effect* between campaign type and customer segment:

| Customer Segment | Top-Performing Campaign |
|---|---|
| Existing Customers | **Campaign B** — 3× conversion rate advantage |
| New Customers | **Campaign A** — consistently outperforms Campaign B |

The aggregate average obscures this bifurcation entirely. Applying Campaign B uniformly across both segments would **actively suppress conversion rates among New customers** — a strategic error that remains completely invisible to surface-level reporting. This finding establishes a clear imperative: segmented analysis is not optional in data-driven marketing; it is a prerequisite for accurate decision-making.

### 4. Dataset Integrity Confirmed — No Anomalies Detected
Both the `Sales` and `Time on Site` distributions were validated using the **Interquartile Range (IQR) method**. No anomalous records were identified, confirming that all findings are derived from a clean, uncontaminated dataset — ready for downstream modeling or predictive analysis without additional pre-processing.

📄 **[Read the full report with structured insights & strategic recommendations →](https://drive.google.com/file/d/1Nv34YybYtDHlYV8QUY6v-3fRfMygJ_Q5/view?usp=sharing)**

---

## 🛠️ Methodology & Toolchain

| Stage | Technique / Tool |
|---|---|
| Data Validation | Excel / WPS Spreadsheet; IQR-based outlier detection |
| Distribution Analysis | `FREQUENCY()` array formula; histogram construction |
| Correlation Analysis | `CORREL()`, `AVERAGEIF()` |
| Multi-Dimensional Segmentation | 9 PivotTables across Channel, Campaign Type, Customer Type, and cross-tabulations |
| Data Visualization | Interactive dashboard in Excel / WPS |
| Reporting | Structured insight narrative with actionable recommendations per finding |

The analytical workflow was designed to be **fully reproducible** within a standard spreadsheet environment — no external BI tools, scripting languages, or licensed software required.

---

## 📁 Repository Structure

```
campaign-analytics/
├── README.md                              ← you are here
├── data/
│   └── Campaign_Data_Week1.xlsx           ← raw data + pivot tables + interactive dashboard
├── report/
│   └── Campaign_Analysis_Report.pdf       ← executive summary + structured insights & recommendations
└── assets/
    └── dashboard-preview-raw.png          ← visual dashboard preview
```

---

## 🔁 How to Reproduce

1. Open `data/Campaign_Data_Week1.xlsx` in Microsoft Excel or WPS Spreadsheet.
2. Navigate to the **`Raw_Data`** sheet to inspect the source dataset (500 rows × 7 columns).
3. Navigate to the **`Pivot_Calc`** sheet to review the 9 PivotTables that underpin the entire analysis.
4. Navigate to the **`Dashboard`** sheet for a consolidated visual summary of all findings.
5. Cross-reference with `report/Campaign_Analysis_Report.pdf` for the complete structured narrative, including per-finding strategic recommendations.

---

## 👤 About This Project

This project was developed as a self-directed, end-to-end data analyst case study — spanning raw data exploration, multi-dimensional pivot table construction, statistical outlier validation, and the formulation of *actionable* business insights.

The objective was not to produce a collection of descriptive statistics, but to translate data into **concrete strategic recommendations** that a marketing team can implement immediately. The methodology intentionally mirrors a professional analytics workflow: hypothesis-driven exploration, rigorous decomposition of aggregated metrics, and a documented reporting standard aligned with executive communication norms.

All analytical decisions — from segmentation strategy to metric selection — were made with business impact as the primary criterion.

---

<div align="center">

**📫 Connect with me:** [LinkedIn — Septian Narsa Putra](https://linkedin.com/in/septian-narsa-putra)

</div>
