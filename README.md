# UK Airport Delay Research — Showcase

This repository packages a compact, interview-ready analytics project that investigates UK airport punctuality and delay patterns. It combines data preparation, dimensional modelling, OLAP thinking and visual storytelling in Tableau — ideal to highlight core data-analytics skills for hiring managers.

**Quick links:** [Workbook: dm1.twb](dm1.twb) · [Report PDF](UK%20Airport%20delays%20IATA%20dataset%20prof.pdf) · [Screenshots: Sheet 1](Sheet%201.png), [Sheet 2](Sheet%202.png), [Sheet 3](Sheet%203.png), [Sheet 4](Sheet%204.png)

**What this demonstrates:** data wrangling, star-schema modelling, KPI design, parameter-driven visualisation, time-series/seasonal analysis, and actionable storytelling.

**Table of contents**
- [Overview](#overview)
- [Highlights](#highlights)
- [Repository files](#repository-files)
- [How to view (quick)](#how-to-view-quick)
- [Sheet 1](#sheet-1)
- [Sheet 2](#sheet-2)
- [Sheet 3](#sheet-3)
- [Sheet 4](#sheet-4)
- [Interview talking points](#interview-talking-points)

## Overview

The analysis uses monthly punctuality records modelled into a star schema and visualised via a parameterised Tableau workbook. The focus is on identifying delay hotspots, carrier performance versus dynamic KPI thresholds, seasonal patterns, and differences by flight type.

## Highlights

- **Skills showcased:** Tableau (Desktop & Prep), data modelling (star schema), EDA, KPI design, storytelling, SQL/Python-ready modelling patterns.
- **Deliverables:** interactive workbook, exported sheet images, written report (DOCX + PDF).
- **Audience impact:** operations teams, airline analysts, policy/regulatory reviewers.

## Repository files

- [dm1.twb](dm1.twb) — Tableau workbook with the analytical model and visualisations.
- [Sheet 1.png](Sheet%201.png) — exported snapshot (KPI chart).
- [Sheet 2.png](Sheet%202.png) — exported snapshot (time series).
- [Sheet 3.png](Sheet%203.png) — exported snapshot (seasonal heatmap).
- [Sheet 4.png](Sheet%204.png) — exported snapshot (flight type scatter).
- [UK Airport delays IATA dataset.docx](UK%20Airport%20delays%20IATA%20dataset.docx) — write-up and methodology.
- [UK Airport delays IATA dataset prof.pdf](UK%20Airport%20delays%20IATA%20dataset%20prof.pdf) — printable report.

## How to view (quick)

1. Open `[dm1.twb](dm1.twb)` in Tableau Desktop or Tableau Public (Tableau Desktop recommended).
2. If prompted, repoint data connections to local CSVs (the workbook references CSVs such as `Fact_Punctuality.csv`).
3. Open each worksheet from the workbook sidebar and interact with the `Target Delay` parameter to see KPI colour changes.

## Sheet 1

Purpose: parameter-driven KPI comparison by airline.

How to interpret: change the `Target Delay` parameter to show which airlines meet or miss the threshold; useful for succinct executive summaries.

Key takeaway (presentable): highlights carriers that consistently exceed the operational delay target.

![Sheet 1 — KPI chart](Sheet%201.png)

## Sheet 2

Purpose: dual-axis time series — flight volume vs average delay.

How to interpret: examine correlation between traffic and delays, and spot periods with simultaneous volume and delay spikes.

Key takeaway (presentable): seasonal/operational events coincide with measurable delay increases.

![Sheet 2 — Time series](Sheet%202.png)

## Sheet 3

Purpose: seasonal heatmap by month and airline.

How to interpret: quickly spot month-level hotspots and carriers responsible for seasonal variance.

Key takeaway (presentable): clear monthly patterns useful for resource planning.

![Sheet 3 — Seasonal heatmap](Sheet%203.png)

## Sheet 4

Purpose: flight-type scatter (Scheduled vs Charter) showing delay vs volume.

How to interpret: segmentation reveals whether lower-volume charter operations show different delay profiles than scheduled services.

Key takeaway (presentable): flight-type specific interventions can be prioritised.

![Sheet 4 — Flight type scatter](Sheet%204.png)

## Interview talking points

- Explain the data pipeline: Tableau Prep ➜ star-schema fact/dim model ➜ Tableau workbook.
- Highlight the KPI parameter design and why it helps stakeholders iterate quickly.
- Discuss modelling choices (surrogate keys, grain selection, dedupe rules).
- Share reproducibility gaps and immediate improvements (add sample CSVs, rename sheets, include DDL and a prep flow).

---
