<div align="center">

# Josh Bernard Magsipoc

**AI Engineering · Data Engineering · Full-Stack Systems**

CS student at the University of San Carlos building reliable data pipelines, FastAPI backends, and AI-assisted applications with an emphasis on **data quality, reproducible workflows, and verifiable results**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/josh-bernard-magsipoc-12b78a2b1)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Jbpm3)
[![Portfolio](https://img.shields.io/badge/Personal-Portfolio-6366f1?style=for-the-badge)](https://www.jbpm.dev/)

</div>

---

## Skills & Technologies

**AI engineering and agentic workflows**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

- Building data and API foundations that power AI applications: typed FastAPI services, boundary validation, idempotent ingestion, and PostgreSQL analytics schemas.
- Practicing spec-driven, agent-assisted software engineering (Codex, automated verification gates, contract tests, and CI workflows) across solo and team repositories.
- Contributed frontend work to **DailyDish** (AI-featured calorie-tracking mobile app) and autonomous agent-assisted ingestion pipelines for **Hubas** (NASA Space Apps 2026).

**Data engineering, SQL, and analytics**

![SQL](https://img.shields.io/badge/SQL-334155?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

- Relational modeling, CTEs, window functions, conditional aggregation, data-quality assertions, and anomaly investigations.
- End-to-end Python ETL pipelines using Psycopg 3, SQLAlchemy, pandas, and NumPy.

**Full-stack web and tooling**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111827)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

Git · GitHub · GitHub Actions · pgAdmin · VS Code · Postman · Shortcut · Codex

---

## Featured Projects

### 01 / Roshan Pit (Dota 2 Match Analytics ETL Pipeline)

**Deployed full-stack app · Python · PostgreSQL · Psycopg 3 · FastAPI · React · TypeScript · Vite · Vercel**

[**Live application**](https://roshanpit.vercel.app/) · [**Demo account**](https://roshanpit.vercel.app/?account=909467283) · [**Repository**](https://github.com/Jbpm3/roshanpit) · [**SQL analyses**](https://github.com/Jbpm3/roshanpit/tree/main/sql)

An end-to-end Dota 2 player analytics pipeline and web application that extracts match history from the OpenDota API, loads deduplicated records into PostgreSQL, computes SQL behavioral insights, and serves a typed FastAPI backend and React TypeScript interface on one Vercel domain.

- Built paginated OpenDota ingestion (100 matches/batch with retry/backoff), idempotent `ON CONFLICT DO UPDATE` PostgreSQL upserts using `(account_id, match_id)` keys, atomic `RETURNING (xmax = 0)` insert counting, and per-account sync locks.
- Wrote parameterized PostgreSQL analytics across 10 FastAPI endpoints, covering daily/weekly `DATE_TRUNC` trends, 7-metric hero rankings, paginated match filtering, and full-history `LAG()` streak and timezone-aware behavioral breakdowns.
- Built a zero-library React 19 + TypeScript UI with a search-first landing page, Steam name/Friend ID/Steam64 lookup, Valve `rank_tier` medal brackets, URL-synced **Overview**, **Heroes**, **Matches**, and **Insights** tabs, and 50 passing `pytest` tests in GitHub Actions CI.
- Deployed frontend and FastAPI together with Vercel Services and Neon PostgreSQL, using a `LifoQueue` connection pool with a 240-second idle TTL for serverless scale-to-zero resilience.

### 02 / Olist — E-Commerce Shipment Delay Analysis

**Deployed analytics project · PostgreSQL · SQL · Python · pandas · SQLAlchemy · Streamlit**

[**Live dashboard**](https://olist-shipment-delay-analysis.streamlit.app/) · [**Repository**](https://github.com/Jbpm3/olist-shipment-delay-analysis) · [**SQL analyses**](https://github.com/Jbpm3/olist-shipment-delay-analysis/tree/main/sql) · [**Findings**](https://github.com/Jbpm3/olist-shipment-delay-analysis/blob/main/docs/findings.md)

Built and deployed an interactive dashboard for exploring delivery delays in a historical Brazilian e-commerce dataset, combining PostgreSQL analysis, Python validation workflows, and Streamlit visualizations.

| 99,441 | 96,470 | 6.77% | 10.62 days |
| :---: | :---: | :---: | :---: |
| Orders in dataset | Eligible delivered orders | Late-delivery rate | Avg. delay among late orders |

- Modeled relational PostgreSQL tables and analyzed delivery performance across **27 Brazilian states** and **23 purchase months** using joins, CTEs, and window functions.
- Investigated **1,359** carrier-before-approval timestamp anomalies and documented explicit analytical eligibility rules.
- Built a reusable **Python/pandas + SQLAlchemy** extraction workflow with automated assertions verifying totals before exporting CSVs to the deployed **Streamlit** dashboard.

**[Explore the live dashboard ->](https://olist-shipment-delay-analysis.streamlit.app/)**

### 03 / Hubas — NASA Space Apps Challenge 2026

**Team MangoSpace · Satellite data · AI-assisted engineering**

[**Live application**](https://hubas.vercel.app/) · [**Source repository**](https://github.com/watsonjph/MangoSpace)

Hubas is a team-built web application for exploring soil moisture, dam conditions, and rice-field radar observations in **Cebu and Bohol** using NISAR and Sentinel-1 satellite data.

- Worked in an **autonomous Codex-assisted engineering workflow**, shipping GitHub pull requests for NISAR data ingestion, file verification, soil-moisture quality checks, and Sentinel-1 processing.
- Contributed AI-assisted validation covering **76 NISAR granules (~6.35 GB)**, ASF HyP3 batch orchestration (**52 terrain-correction jobs submitted**), CI tests, and radar inspection features.
- Collaborated through **GitHub, GitHub Actions, and Shortcut** in a multi-contributor setup.

**Technologies:** Python, NumPy, h5py, Shapely, NASA Earthdata, ASF/HyP3, GitHub Actions, TypeScript.

> Hubas is a collaborative hackathon project. My assigned changes were implemented and tested autonomously with Codex; the broader application and its findings are team work.

### 04 / Other Builds

| Project | Focus | Technologies |
| :--- | :--- | :--- |
| [**DailyDish**](https://github.com/Jbpm3/DailyDish) | AI-featured calorie-tracking mobile application (team frontend contribution) | React Native, TypeScript, Expo |
| [**Room For Rent Management System**](https://github.com/Jbpm3/Room-For-Rent-Management-System) | Relational rental-management web application | PHP, MySQL, JavaScript, HTML, CSS |
| [**IsipKard**](https://github.com/Jbpm3/IsipKard) | Flashcard study application | Java |

---

## Current Focus

**1. Expanding into AI Engineering on top of Data & Backend Systems:**
- Designing clean data pipelines, structured FastAPI APIs, evaluation/verification gates, and Postgres-backed retrieval and analytics workflows for AI applications.

**2. Roshan Pit (live on Vercel + Neon PostgreSQL):**

```text
OpenDota REST API (search, profiles, matches, hero constants)
    -> Python paginated extraction + per-account sync locks
    -> Neon PostgreSQL upsert warehouse + SQL CTE/window analytics
    -> FastAPI REST API (10 routes) + React TypeScript UI (4 tabs live)
```

Live at [roshanpit.vercel.app](https://roshanpit.vercel.app/) with automated `pytest`, TypeScript, `oxlint`, and Vite build checks in GitHub Actions CI.

---

<div align="center">
<sub>Projects over buzzwords. Evidence over assumptions.</sub>
</div>
