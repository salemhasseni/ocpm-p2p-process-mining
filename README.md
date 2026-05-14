# Object-Centric Process Mining: Procure-to-Pay Analysis

**Author:** Salem Hasseni  
**Type:** Portfolio project — simulated Celonis consultant engagement  
**Dataset:** BPI P2P OCEL 2.0 — [DOI 10.5281/zenodo.8412919](https://doi.org/10.5281/zenodo.8412919)  
**Analysis period:** April 2022 – October 2024 (30 months)

---

## What This Project Is

A full Object-Centric Process Mining (OCPM) audit of a real-world Procure-to-Pay event log in the OCEL 2.0 format. The analysis detects three built-in process deviations, quantifies their financial impact, and frames remediation as Celonis platform recommendations — structured as if presenting to a CFO and a procurement engineer in the same room.

This project demonstrates end-to-end process mining capability: from raw OCEL file loading and data quality checks, through process discovery and conformance checking, to root cause analysis, business impact quantification, and actionable recommendations.

---

## Key Findings

| Finding | Detail | Financial Impact |
|---|---|---|
| Duplicate Payments | 188 payment objects executed 2–5× · 239 excess executions | €1,673,000 recoverable |
| Maverick Buying | 198 requisitions bypassed approval entirely · 21.4% of all PRs | €297,000 savings potential |
| Lengthy Approvals | 68 SLA breaches · max 28.4 days · 41.9% of PRs have approval issues | €19,700 cost avoidance |
| **Overall conformance** | **49.0% of all objects follow the intended process sequence** | **€1,989,700 total** |

---

## Live Report

👉 **[View the full HTML report](https://salemhasseni.github.io/ocpm-p2p-process-mining/ocpm_p2p_report.html)**

The report covers 8 sections plus appendix:
1. Executive Summary
2. Dataset & Environment Setup
3. Process Discovery — OC-DFG maps, activity frequency, variant analysis
4. Performance Analysis — cycle times, bottleneck chart
5. Conformance Checking & Deviation Detection
6. Root Cause Analysis — by vendor, purchasing group, payment method, seasonal pattern
7. Business Impact Quantification — € values with methodology and confidence levels
8. Recommendations — framed as Celonis Alerts, Action Flows, and Automations

---

## Tech Stack

| Tool | Version | Purpose |
|---|---|---|
| Python | 3.14 | Programming language |
| pm4py | 2.7.22.2 | Process mining — OC-DFG, OCEL loading, conformance checking |
| pandas | 2.x | Data manipulation and analysis |
| matplotlib | 3.x | All charts and visualisations |
| Graphviz | 12.x | Process map rendering |
| Jupyter Notebook | 7.x | Analysis environment |

---

## Repository Contents

| File | Description |
|---|---|
| `ocpm_p2p_analysis.ipynb` | Full Jupyter notebook — all code with explanations |
| `ocpm_p2p_report.html` | Self-contained HTML report — all charts embedded |
| `process_map_ocdfg.png` | Full OC-DFG — all 7 object types |
| `process_map_purchase_requisition.png` | Purchase requisition process map |
| `process_map_purchase_order.png` | Purchase order process map |
| `process_map_goods_receipt.png` | Goods receipt process map |
| `process_map_invoice_receipt.png` | Invoice receipt process map |
| `process_map_payment.png` | Payment process map |
| `process_map_material.png` | Material process map |
| `process_map_quotation.png` | Quotation process map |
| `activity_frequency_chart.png` | Event vs object count with ratio analysis |
| `cycle_time_distribution.png` | Cycle time box plots by object type |
| `bottleneck_chart.png` | Top 10 bottleneck transitions |
| `rca_maverick_buying.png` | Root cause — maverick buying |
| `rca_duplicate_payments.png` | Root cause — duplicate payments |
| `rca_lengthy_approvals.png` | Root cause — lengthy approvals |
| `priority_matrix.png` | Impact vs effort priority matrix |

---

## How to Reproduce

1. Clone this repository
2. Download `ocel2-p2p.json` from [Zenodo DOI 10.5281/zenodo.8412919](https://doi.org/10.5281/zenodo.8412919) and place it in the same folder as the notebook
3. Install dependencies:
pip install pm4py pandas matplotlib jupyter
4. Install [Graphviz](https://graphviz.org/download/) and add it to your system PATH
5. Open the notebook and run all cells: **Cell → Run All**

> The dataset file is not included in this repository because it is large and freely available from Zenodo under CC BY 4.0.

---

## What is OCEL 2.0?

OCEL 2.0 (Object-Centric Event Log) is a process mining standard where each event can relate to multiple objects of multiple types simultaneously. Unlike traditional flat event logs that assume one case per event, OCEL 2.0 captures the full complexity of real enterprise processes — making it ideal for P2P where one payment simultaneously involves a purchase order, goods receipt, invoice, and payment object.

---

## Dataset Citation

> Berti, A., van der Aalst, W. (2023). *BPI Challenge 2023 — P2P OCEL 2.0 Dataset*. Zenodo.  
> DOI: [10.5281/zenodo.8412919](https://doi.org/10.5281/zenodo.8412919)  
> Licence: Creative Commons Attribution 4.0 International (CC BY 4.0)

---

*This is a portfolio project. The analysis is conducted on a public synthetic dataset. Financial figures are estimates based on stated assumptions — see the report appendix for the full assumptions log.*
