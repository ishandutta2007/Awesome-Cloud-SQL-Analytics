<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud SQL Analytics - Cloud BI, Semantic Layers &amp; Open-Source SQL OLAP Directory" width="100%" />
</p>

# Awesome-Cloud-SQL-Analytics

## Top Cloud SQL Analytics Tools Ecosystem

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SQL-Analytics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-SQL-Analytics?style=flat-square" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SQL-Analytics/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-SQL-Analytics?style=flat-square" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SQL-Analytics/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-SQL-Analytics?style=flat-square" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SQL-Analytics/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-SQL-Analytics?style=flat-square" alt="License"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SQL-Analytics/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>



---



# 🚀 Awesome Cloud SQL Analytics



> 🌟 A curated directory of leading Cloud SQL Analytics & Modern BI platforms, Semantic Layer & AI-assisted analytics suites, and open-source BI & dashboarding (`Apache Superset`, `Metabase`, `Redash`, `Lightdash`, `Evidence`, `Grafana`), semantic modeling (`dbt Core`, `Cube`, `Malloy`), and high-speed SQL OLAP (`DuckDB`, `ClickHouse`, `Trino`) repositories.



---



## 📌 Overview



Modern **Cloud SQL Analytics** bridges cloud data warehouses and data lakes (**Snowflake**, **BigQuery**, **Databricks**, **Redshift**, **ClickHouse**, **DuckDB**) with self-service business intelligence, governed semantic layers, and conversational Text-to-SQL AI copilots. Instead of extracting stale CSVs into desktop spreadsheets, teams query billions of rows directly in place with sub-second interactive visualizations and version-controlled metrics.



This repository tracks the modern Cloud SQL Analytics & BI landscape across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise cloud BI, governed semantic modeling, collaborative SQL notebooks, and AI-assisted analytics platforms (e.g., Microsoft Power BI, Google Looker & Looker Studio, Salesforce Tableau, Databricks SQL, ThoughtSpot & Mode, Sigma Computing, Hex, Omni, Lightdash Cloud).

- 🛠️ **Open-Source GitHub Projects**: Self-hosted BI & interactive SQL dashboarding platforms (`Apache Superset`, `Metabase`, `Redash`, `Lightdash`, `Evidence`, `SQLPad`), semantic layers & metric transformation (`dbt Core`, `Cube`, `Malloy`), embedded visualization libraries (`Apache ECharts`, `Observable Plot`, `Mosaic`), and high-speed SQL analytical engines (`DuckDB`, `ClickHouse`, `Trino`, `Apache Doris`).



---



## 📑 Table of Contents



- [💡 Core Cloud SQL Analytics Concepts](#-core-cloud-sql-analytics-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core Cloud SQL Analytics Concepts



| Concept / Layer | Full Form / Mechanism | Primary Focus |

|:---|:---|:---|

| **Headless Semantic Layer & BI-as-Code** | Governed Metric Definitions (`dbt Semantic Layer`, `LookML`, `Cube`) | 📐 Defining KPIs, joins, and row-level security once in Git so every dashboard and AI agent computes identical numbers. |

| **Live Pushdown SQL & Spreadsheet BI** | Direct Warehouse Query Pushdown (`SQL`) + Excel-Style Formula Canvas | ⚡ Querying billions of rows directly in Snowflake, BigQuery, or Databricks without moving data into proprietary BI extracts. |

| **Conversational Text-to-SQL & Notebooks** | Natural-Language AI Copilots + Polyglot `SQL + Python` Collaborative Apps | 🧠 Enabling business users to ask ad-hoc data questions safely against governed semantic models. |



---



## 📊 Sector Overview & Market Dynamics



> The global Cloud Business Intelligence (BI) and SQL Analytics software market exceeds **$38 billion+** in 2026 and is projected to surpass **$78 billion by 2033** (**10.8%+ CAGR**), driven by AI Text-to-SQL copilots, BI-as-Code workflows, and zero-ETL lakehouse querying. Hyperscale and enterprise analytics leaders (**Microsoft Power BI**, **Google Looker**, **Salesforce Tableau**, **Databricks SQL**, **ThoughtSpot / Mode**, **Sigma Computing**, **Hex**, **Omni**, **Lightdash**) dominate commercial deployments, while open-source platforms (**Apache Superset**, **Metabase**, **dbt Core**, **Redash**, **Lightdash**, **Evidence**, **Cube**, **DuckDB**) empower data teams to own their analytics stack without per-viewer licensing taxes.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud SQL Analytics, Enterprise BI, and Collaborative Data Workspace platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Supported Data Sources & Semantic Layer | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Microsoft Power BI (Fabric)](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Market-leading cloud business intelligence and interactive data visualization platform integrated with Microsoft Fabric, Excel, and Copilot AI. | SQL Server, Azure Synapse, Snowflake, BigQuery, Databricks, Redshift, 150+ connectors | **$10/user/month** (Power BI Pro; **$20/user/month** Premium Per User; Fabric Capacity from **$262.80/mo** F2) | **Permanent Free Tier**: **Power BI Desktop** & personal cloud workspace free forever (1 GB/model limit, 10 GB storage, no sharing) |

| **[Google Looker (& Looker Studio)](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Enterprise semantic-layer BI platform powered by **LookML** Git modeling, governed self-service exploration, and Gemini BI conversational analytics. | BigQuery, Snowflake, Databricks, Redshift, PostgreSQL, MySQL, 60+ SQL dialects | **$5,000/month** (Standard Edition base incl. 10 Standard + 2 Dev users; +**$30–$125/user/mo**; **Looker Studio Pro** **$9/user/mo**) | **Permanent Free Tier**: **Looker Studio** is 100% free forever (unlimited reports) + **$300 in GCP trial credits** (90 days) |

| **[Salesforce Tableau (Tableau Cloud)](https://tableau.com)** | **~$250B+ Parent Market Cap** (NYSE: CRM) | 💠 Premier visual analytics and enterprise BI platform featuring VizQL drag-and-drop exploration, Tableau Pulse metrics, and Einstein AI. | Snowflake, Databricks, BigQuery, Redshift, Salesforce, PostgreSQL, Hyper in-memory extracts | **$15/user/month** (Tableau Viewer; **$42/user/month** Explorer; **$75/user/month** Creator, billed annually) | **Permanent Free Tier**: **Tableau Public** free forever (10 GB storage, public workbooks only) + **14-day Tableau Cloud free trial** |

| **[Databricks SQL (AI/BI Dashboards)](https://databricks.com)** | **$190B Valuation** ($7B+ revenue run-rate; private decacorn) | 🧱 Serverless SQL warehouse and built-in AI/BI dashboarding engine powered by Photon vectorized execution, Unity Catalog, and Genie natural-language AI. | Delta Lake, Apache Iceberg, Unity Catalog, federated PostgreSQL/MySQL/Snowflake/BigQuery | **$0.22–$0.70/DBU** (Serverless SQL starting at **$0.22/DBU** + cloud compute/storage) | **Permanent Free Tier / Trial**: **Databricks Free Edition** (serverless compute with daily usage quotas) + **14-day full enterprise free trial** |

| **[ThoughtSpot (& Mode Analytics)](https://thoughtspot.com)** | **$4.2B+ Valuation** ($740M+ raised; acquired Mode for $200M) | 🔍 AI-powered Search & Agentic Analytics platform (**Spotter**) paired with **Mode's** code-first SQL/Python/R collaborative BI workspace. | Snowflake, Databricks, BigQuery, Redshift, PostgreSQL, dbt Semantic Layer | **$25/user/month** (Essentials for 5+ users starting ~$1,250/mo; Pro & Enterprise custom-quoted) | **No permanent free tier**; **14-day free trial** with live warehouse connection & AI search |

| **[Sigma Computing](https://sigmacomputing.com)** | **$1.5B+ Valuation** ($500M+ raised, Series D unicorn; Avenir & Spark) | 📊 Cloud-native analytics platform giving business users an Excel-style spreadsheet interface backed by live SQL pushdown to billions of warehouse rows. | Snowflake, Databricks, BigQuery, Redshift, PostgreSQL, AlloyDB; Input Tables write-back | **~$300+/month** (Entry-level base; Enterprise platform **$3,000–$5,000+/mo** + Creator/Explorer/Viewer seats) | **Free Trial Only**: **14-day free trial** with sample or live cloud data warehouse connections (no permanent free tier) |

| **[Hex](https://hex.tech)** | **$350M+ Est. Valuation** ($100M+ raised, Series B; a16z & Sequoia) | 🔮 Collaborative data workspace combining SQL, Python, no-code charts, Magic AI, and interactive data apps in a reactive notebook DAG. | Snowflake, Databricks, BigQuery, Redshift, DuckDB, PostgreSQL, ClickHouse, dbt | **$36/editor/month** (Team plan + Viewer seats; Enterprise custom-quoted with SSO & VPC) | **Permanent Free Tier**: **Community plan** free forever for up to **3 users** with SQL & Python notebooks |


---

## 🛠️ Open-Source GitHub Projects

Below is a curated list of leading open-source Cloud SQL Analytics, Self-Hosted BI, Semantic Layer, and High-Speed SQL OLAP repositories, **sorted by GitHub Stars_Count (descending)**:

### Top Open-Source Repositories (Ranked by Stars)

| Repository | Category | Core Capabilities & Stack |
|:---|:---|:---|
| **[Grafana](https://github.com/grafana/grafana)** [![Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) | 📊 Observability & SQL BI | Multi-source dashboarding, alerting, and SQL/PromQL exploration across ClickHouse, PostgreSQL, BigQuery, and Snowflake. |
| **[Apache Superset](https://github.com/apache/superset)** [![Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers) | 📈 Enterprise Open-Source BI | Modern data exploration and visualization platform with SQL Lab IDE, 40+ chart types, and Jinja templating. |
| **[Metabase](https://github.com/metabase/metabase)** [![Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers) | 🔍 Self-Service BI | No-code visual query builder, native SQL editor, embedded analytics, and scheduled Slack/email pulses. |
| **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) | ⚡ Real-Time Columnar OLAP | High-performance open-source column-oriented DBMS for sub-second analytical SQL queries at petabyte scale. |
| **[DuckDB](https://github.com/duckdb/duckdb)** [![Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | 🦆 In-Process SQL OLAP | Fast embeddable analytical SQL database querying Parquet, CSV, JSON, Iceberg, and S3 directly. |
| **[Redash](https://github.com/getredash/redash)** [![Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers) | 📝 SQL Query & Dashboarding | Lightweight SQL-first query editor, visualizations, APIs, and scheduled alerts for data teams. |
| **[Cube](https://github.com/cube-js/cube)** [![Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers) | 📐 Headless Semantic Layer | Universal semantic layer with pre-aggregations, caching, and SQL/REST/GraphQL APIs for BI & AI agents. |
| **[Apache Doris](https://github.com/apache/doris)** [![Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) | 🚀 MPP Analytical Database | High-concurrency, real-time MPP SQL data warehouse supporting federated lakehouse queries. |
| **[Trino](https://github.com/trinodb/trino)** [![Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers) | 🌐 Distributed SQL Query Engine | Fast distributed SQL engine for federated analytics across Iceberg, Delta Lake, Hive, and relational DBs. |
| **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers) | 🧱 Analytics Engineering & SQL | Version-controlled SQL transformations, testing, documentation, and semantic metric definitions. |
| **[Evidence](https://github.com/evidence-dev/evidence)** [![Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers) | 📄 BI-as-Code (Markdown + SQL) | Build fast, version-controlled data apps and reports using Markdown and SQL backed by DuckDB/warehouses. |
| **[SQLPad](https://github.com/sqlpad/sqlpad)** [![Stars](https://img.shields.io/github/stars/sqlpad/sqlpad?style=social&color=white)](https://github.com/sqlpad/sqlpad/stargazers) | 💻 Web SQL Editor | Lightweight web-based SQL editor for running queries and visualizing results across cloud warehouses. |
| **[Lightdash](https://github.com/lightdash/lightdash)** [![Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers) | 💡 dbt-Native BI | Open-source Looker alternative that turns dbt models and metrics into governed self-service dashboards. |
| **[Malloy](https://github.com/malloydata/malloy)** [![Stars](https://img.shields.io/github/stars/malloydata/malloy?style=social&color=white)](https://github.com/malloydata/malloy/stargazers) | 🧬 Semantic Modeling Language | Experimental language for describing data relationships and compiling expressive semantic queries to SQL. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-SQL-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-SQL-Analytics&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Cloud SQL Analytics**! 🙏 If you found this curated directory helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 this repository with your data engineering and analytics teams.

If you'd like to support ongoing curation and maintenance, you can also [![Buy Me a Coffee / Sponsor](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=flat-square&logo=githubsponsors)](https://github.com/sponsors/ishandutta2007) via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request or Issue to suggest new Cloud SQL Analytics platforms, semantic layer tools, or open-source BI/OLAP repositories.

---

## ⚖️ Disclaimer

Pricing, valuations, and feature sets are based on publicly available information and are subject to change by respective vendors.
