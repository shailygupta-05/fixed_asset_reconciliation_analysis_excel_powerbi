# Fixed Asset Reconciliation & Discrepancy Analysis | Excel, Power Query, Power BI

**Real-world healthcare analytics project**  
Iswarya Fertility Centre | TRC Corporate Consulting, Asset Management Services | July–October 2026

Analysis of Fixed Asset Register (FAR) records and auditor-provided Physical Verification (PV) data across 26 branches in five Indian states, covering reconciliation gaps, asset values and verification progress.

| Locations covered | Location completion | FAR mapping rate | Shortage value |
|---:|---:|---:|---:|
| 26 | 100% | 86.17% | ₹76.96 lakh |

[View detailed report (PDF)](report/Fixed_Asset_Reconciliation_Report.pdf) · [Download Excel dataset](dataset/Fixed_Asset_Summary.xlsx)

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement & Objectives](#problem-statement--objectives)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Methods & Workflow](#methods--workflow)
- [Key Performance Indicators](#key-performance-indicators)
- [Dashboard Previews](#dashboard-previews)
- [Business Insights & Key Findings](#business-insights--key-findings)
- [Recommendations](#recommendations)
- [Result & Conclusion](#result--conclusion)
- [Data Quality & Limitations](#data-quality--limitations)
- [Repository Structure](#repository-structure)
- [How to Use the Project](#how-to-use-the-project)
- [Detailed Project Report](#detailed-project-report)
- [Author](#author)

## Project Overview

During my three-month internship as a Data Analyst Intern in Asset Management Services at TRC Corporate Consulting, I coordinated and analyzed fixed asset verification data for Iswarya Fertility Centre.

The project covered Karnataka (7 branches), Maharashtra (9), Telangana (7), West Bengal (2) and Uttar Pradesh (1). My work included audit planning, auditor coordination, PV sheet validation, FAR-to-PV reconciliation, populating existing GAP report templates using PivotTables and independently developing the Power BI dashboard. Field auditors performed the physical verification.

## Problem Statement & Objectives

A fixed asset register records assets for accounting and management. Physical verification data may reveal differences between register records and actual assets. The project aimed to:

- Track location-wise verification progress.
- Validate the quality and consistency of auditor-provided data.
- Identify matched, shortage and excess asset quantities.
- Quantify recorded asset values associated with shortages and prioritize reconciliation follow-up.

## Dataset

The published Excel workbook contains **26 branch-level records across five states**, with one row per branch. It is a summarized reporting dataset, not an individual asset register. All numerical findings use the latest branch-level project workbook.

| Field | Description |
|---|---|
| State, Branch Name, Branch Code | Location information |
| FAR Qty | Verifiable register quantity within the dashboard scope |
| Total PV Qty | Physical verification quantity reported by auditors |
| PV Mapped Qty | Quantity matched to FAR |
| PV Excess Qty | Additional physical quantity not mapped to FAR |
| Shortage Qty(FAR-Mapped) | Verifiable FAR quantity less mapped quantity |
| PV Value(Mapped) | Recorded value associated with mapped assets (INR) |
| Shortage Value | Recorded value associated with shortages (INR) |
| FAR Value(Mapped+Shortage) | Mapped value plus shortage value (INR) |
| PV Status | Location verification status |

The verifiable FAR scope excludes certain classifications, such as non-verifiable and quantity-required records in the detailed GAP reports; it is not necessarily the full accounting register. Branch-level information is shared with permission. Individual asset identifiers and underlying audit sheets are not published.

## Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Cleaning, validation, matching and PivotTable summaries |
| Power Query | Data transformation and preparation |
| Power BI | Dashboard development, filters, KPI cards, gauges and charts |
| DAX | Quantity, value and location-status measures |

## Methods & Workflow

1. **Planning:** Planned state-wise audit coverage, allocated branches to auditors and explained PV sheet requirements.
2. **Collection:** Received PV sheets from field auditors.
3. **Cleaning and validation:** Standardized asset names/descriptions with `TRIM` and `PROPER`; reviewed duplicates, tag length, serial numbers, missing IT asset details, make/brand, tagging status and completeness.
4. **Reconciliation:** Compared FAR and PV using the priority: serial number → model number → make/brand → asset description → asset name. Lower-confidence matches required contextual review.
5. **GAP reporting:** Populated existing executive, asset-wise and excess summary templates using PivotTables.
6. **Dashboard:** Prepared branch-level data and developed a consolidated page with a customized tooltip and four regional pages.
7. **Analysis:** Compared state-wise and branch-wise results and identified areas requiring closer reconciliation.

Reconciliation rules:
- FAR quantity = mapped PV quantity + shortage quantity.
- Total PV quantity = mapped PV quantity + excess quantity.
- FAR value = mapped PV value + shortage value.

For example, Kolkata had 78 FAR units, of which 72 were mapped and six were shortages. Its 314 PV units comprised 72 mapped and 242 excess units.

## Key Performance Indicators

| Location progress | Result |
|---|---:|
| Total locations | 26 |
| Locations completed | 26 |
| Locations in progress | 0 |
| Locations pending | 0 |
| Location completion | 100% |

| Reconciliation and recorded values | Result |
|---|---:|
| Verifiable FAR quantity | 1,005 |
| Total PV quantity | 5,431 |
| Mapped PV quantity | 866 |
| Shortage quantity | 139 |
| Excess quantity | 4,565 |
| FAR quantity mapping rate | 86.17% |
| Verifiable FAR value | ₹6.02 crore |
| Mapped PV value | ₹5.26 crore |
| Shortage value | ₹76.96 lakh |
| Shortage value / FAR value | 12.77% |

Mapping rate = mapped PV quantity ÷ verifiable FAR quantity. Location completion = completed locations ÷ total locations. A 100% location completion rate does not mean all assets were mapped.

[See reproducible DAX measure examples](dashboard/DAX_Measures.md).

## Dashboard Previews

The original Power BI report includes a consolidated page and four regional pages. The project report documents historical display and source differences; numerical findings are based on the latest workbook.

### 1. Consolidated Overview

Tracks location completion and total PV quantity by branch. A customized default tooltip displays branch name, code, quantities and recorded values.

![Consolidated asset verification overview](images/Consolidated.jpeg)

[View the consolidated tooltip example](images/Consolidated%20with%20Tooltip.jpeg). The earlier tooltip documented in the report repeats PV quantity; the redundant field should be removed in a future revision.

### 2. Karnataka

Seven branches; shows FAR, total PV, shortages and excess quantities, and FAR, mapped PV and shortage values.

![Karnataka dashboard](images/KK.jpeg)

*The historical screenshot in the report has a mislabeled heading and lower chart title; Mysuru excess was shown as 218 rather than the latest 164.*

### 3. Maharashtra

Nine branches; compares quantities and recorded values to identify shortage concentration.

![Maharashtra dashboard](images/MAH.jpeg)

*The historical screenshot in the report has a lower chart title referring to quantities while its legend shows values.*

### 4. Telangana

Seven branches; compares branch-level verification and reconciliation differences.

![Telangana dashboard](images/TG.jpeg)

### 5. West Bengal & Uttar Pradesh

Three branches across two states; compares asset quantities and recorded values.

![West Bengal and Uttar Pradesh dashboard](images/WB%20%26%20UP.jpeg)

## Business Insights & Key Findings

| State | Branches | FAR qty | PV qty | Mapped qty | Shortage qty | Excess qty | Mapping rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| Karnataka | 7 | 273 | 1,675 | 237 | 36 | 1,438 | 86.81% |
| Maharashtra | 9 | 319 | 1,471 | 258 | 61 | 1,213 | 80.88% |
| Telangana | 7 | 244 | 1,577 | 211 | 33 | 1,366 | 86.48% |
| West Bengal | 2 | 112 | 447 | 104 | 8 | 343 | 92.86% |
| Uttar Pradesh | 1 | 57 | 261 | 56 | 1 | 205 | 98.25% |
| **Total** | **26** | **1,005** | **5,431** | **866** | **139** | **4,565** | **86.17%** |

- **86.17%** of verifiable FAR quantity was mapped (866 of 1,005 units).
- **139 shortage units**, associated with **₹76.96 lakh** of recorded value, represent **12.77%** of the verifiable FAR value. This is not a confirmed financial loss.
- **Maharashtra** contributed **43.88%** of total shortage quantity and **40.98%** of total shortage value. Its 80.88% mapping rate was the lowest among the five states.
- **Borivali** had 20 shortage units and approximately ₹14.24 lakh of shortage value, making it a priority for review.
- **Karnataka** recorded the highest excess quantity (1,438 units). Additional physical assets need review against the register and supporting documentation.
- All 26 locations were marked completed, although asset-level discrepancies still required follow-up.

State mapping rates use summed quantities rather than an average of branch percentages. Branch coverage differs across states, so counts and rates should be interpreted together.

## Recommendations

- Prioritize high-value shortages and branches with lower mapping rates.
- Review excess assets against purchase, transfer, disposal and tagging records before updating FAR.
- Maintain consistent asset naming and identifying details.
- Resolve the Mysuru source difference and refresh the dashboard.

## Result & Conclusion

The project demonstrates a real-world data analytics workflow, from Excel validation and reconciliation to PivotTable reporting and Power BI visualization. The dashboard provides visibility into verification completion and discrepancies to support follow-up decisions. No financial recovery, cost savings or improvement in reporting time is claimed because these outcomes were not measured.

## Data Quality & Limitations

The latest workbook contains 26 unique branch codes; all rows satisfy both quantity reconciliation identities and the recorded value identity within rounding tolerance.

The historical dashboard screenshots documented in the report contain labeling errors and a source discrepancy. The Mysuru draft GAP report and screenshot show 218 excess units, whereas the latest workbook records 164 excess and 218 total PV. The underlying classification difference has not been independently resolved. Only seven Karnataka draft GAP reports were inspected for the detailed report; other branch-level source records were not independently checked.

The original PBIX is not included pending verification of embedded data, internal data-source connections and publication scope. The DAX examples reproduce the published summary calculations; they are not a verified export of original measures.

## Repository Structure

```text
fixed_asset_reconciliation_analysis_excel_powerbi/
├── dashboard/
│   ├── DAX_Measures.md
│   └── README.md
├── dataset/
│   └── Fixed_Asset_Summary.xlsx
├── images/
│   ├── Consolidated.jpeg
│   ├── Consolidated with Tooltip.jpeg
│   ├── KK.jpeg
│   ├── MAH.jpeg
│   ├── TG.jpeg
│   └── WB & UP.jpeg
├── report/
│   └── Fixed_Asset_Reconciliation_Report.pdf
└── README.md
```

## How to Use the Project

1. Review the [Excel dataset](dataset/Fixed_Asset_Summary.xlsx) for branch-level records and reconciliation totals.
2. View the [dashboard screenshots](images/) and read the [detailed report](report/Fixed_Asset_Reconciliation_Report.pdf).
3. To reproduce the measures, import Sheet1 in Power BI Desktop, trim the headers, set quantity fields to whole numbers and value fields to decimal numbers, and name the table `AssetSummary`.
4. Create the [DAX measures](dashboard/DAX_Measures.md) and use state or branch code for chart axes and filters.

## Detailed Project Report

[Fixed Asset Reconciliation & Discrepancy Analysis — 15-page PDF](report/Fixed_Asset_Reconciliation_Report.pdf)

Includes the executive summary, validation process, matching rules, GAP reporting workflow, regional dashboard previews, comparative analysis, recommendations and limitations.

## Author

**Shaily Gupta**  
Data Analyst | Excel | SQL | Power BI

[LinkedIn](https://www.linkedin.com/in/shailygupta05/) · [GitHub](https://github.com/shailygupta-05)

