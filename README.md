<img src="assets/header.svg" alt="Allen Febi: software and AI engineer. M.S. Computer Science at Northeastern University, graduating Spring 2027." width="100%">

<p align="center">
  <a href="https://www.linkedin.com/in/all3n-f3bi/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin" alt="LinkedIn"></a>
  <a href="https://www.shippedbyallen.com/"><img src="https://img.shields.io/badge/Portfolio-Visit-111827?style=for-the-badge&logo=vercel" alt="Portfolio"></a>
  <a href="mailto:mariaantonyalphons.a@northeastern.edu"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<img src="assets/divider.svg" width="100%" alt="">

## About Me

I'm a **software and AI engineer and M.S. Computer Science student at Northeastern University** (graduating Spring 2027). I build backend services, data platforms and ML systems that run in production, using **Python, SQL, FastAPI, PostgreSQL, Snowflake and dbt**, and I deploy them with CI/CD on AWS and Google Cloud.

Most recently, I worked on AI and data platforms at **SharkNinja**, where I developed Snowflake/dbt models for consumer analytics and worked with enterprise and vendor datasets from **Oracle, Palantir, Kyra, MyTake, and Meltwater**. I also built a Snowflake Cortex thematic-analysis pipeline operating across **256M rows** and caught a deduplication defect that was silently dropping records.

I'm especially interested in **software engineering, forward-deployed and applied AI engineering, ML platforms, and data engineering**. I'm currently seeking **full-time new-grad software, AI and data engineering roles starting Summer 2027**.

### What I work on

- Modeling analytics-ready datasets with dbt and dimensional data-modeling practices
- Building repeatable ETL/ELT workflows in Python and SQL
- Improving data quality through testing, validation, and idempotent processing
- Designing PostgreSQL-backed services and optimizing high-volume transactional systems
- Exploring reliable ways to use LLM operators inside production data pipelines
- Training, deploying and monitoring ML models: CI/CD to Google Cloud Run, drift and decay checks, and automatic retraining

<img src="assets/divider.svg" width="100%" alt="">

## Experience

### Data Analytics & Automation Intern — SharkNinja
*Snowflake · dbt · SQL · Python · Snowflake Cortex*

- Built dbt models that standardized MyTake survey data for purchase intent, star ratings, and price sensitivity.
- Worked with enterprise and vendor data from Oracle, Palantir, Kyra, MyTake, and Meltwater to support consumer and market analysis.
- Added incremental loading, change-data capture, and soft-delete handling for repeatable refreshes.
- Developed a multi-pass thematic-analysis workflow with Snowflake Cortex operating across 256M rows of consumer feedback data, and fixed a deduplication path that silently dropped survey responses.
- Automated Salesforce content translation across 12 markets, reducing localization time by 60%, and built an OCR workflow that tagged 10,000+ images with 95% accuracy.

### Graduate Research Assistant — [Food ALERT](https://foodalertgo.com)
*PostgreSQL · Python · FastAPI · pytest · GitHub Actions*

- Designed a normalized PostgreSQL schema and stored procedures for a five-stage food-donation lifecycle.
- Built data-backed FastAPI services and deployed them through an automated CI/CD workflow.
- Developed a six-signal organization risk score that reduced manual review time by 60%.
- Maintained 80%+ test coverage across the API and data layers.

### Software Engineer — Siga Infotech
*T-SQL · MySQL · SQLite · Data Synchronization*

- Tuned stored procedures and indexes for a production POS system processing 1,000+ daily transactions across two UK retail chains.
- Reduced API latency by 35% through query and database optimization.
- Built offline caching and reconnect handling to preserve order data during intermittent connectivity.

<img src="assets/divider.svg" width="100%" alt="">

## Selected Projects

- **[AgentWatch](https://github.com/all3n2601/AgentWatch)**: a bottleneck profiler for AI agents that tells you whether a slow step was working or waiting, and on which resource (GPU inference, CPU sandbox or retrieval). Team of six for an MLOps course; I built the versioned step dataset (schema checks, leakage-safe splits, DVC) and trained the production LightGBM attribution model (macro F1 about 0.92 on held-out tasks, against 0.21 for the rule baseline) and built the Cloud Run deployment around it: two model lanes with a pre-traffic check and rollback, a drift monitor that triggers retraining, a weekly decay check and a rule that promotes a model only if it is at least as good as the current one. Also built the live scoring API, enterprise accounts and the admin console.
- **[SecondOpinion](https://github.com/all3n2601/SecondOpinion)**: a research claim auditor that recomputes each figure in a report from the underlying data and recounts every claim eight reasonable ways to mark it robust or fragile. 1st place, Track 2 at the AI Healthcare Hackathon (team of five). I built the audit engine, the coverage gate and the review interface.
- **[Deskhand MCP](https://github.com/all3n2601/deskhand-mcp)**: an MCP server that lets a coding agent operate desktop apps and the browser in the background while you keep working, on macOS, Windows and Linux. I maintain and extend this fork of Munim Computer Use, fixing Chrome native-host connection bugs, adding form-fill support and publishing it to npm and the MCP Registry.

<img src="assets/agentwatch-flow.svg" alt="How AgentWatch works: an agent step is measured, attributed by a LightGBM model, served on Cloud Run and monitored for drift and decay, with retraining on a breach." width="100%">

<img src="assets/divider.svg" width="100%" alt="">

## Currently Building

I'm strengthening my production data and ML portfolio through three focused builds:

1. **Batch ELT:** Python → S3 → Snowflake → dbt, orchestrated with Airflow and tested in CI
2. **Streaming:** Python → Kafka/Redpanda → Snowflake, with deduplication, schema-drift handling, and a dead-letter queue
3. **Distributed & ML data:** PySpark feature pipelines with MLflow tracking, batch scoring, and drift monitoring

I'm also developing a research project on **contract testing for non-deterministic LLM data transformations**, with planned dbt and Airflow integrations.

<img src="assets/divider.svg" width="100%" alt="">

## Technical Toolbox

<img src="assets/stack.svg" alt="Technologies: Python, SQL, TypeScript, FastAPI, Next.js, PostgreSQL, Snowflake, dbt, Docker, GitHub Actions, Google Cloud Run, AWS, LightGBM, MLflow, Airflow, OpenTelemetry, MCP, Claude API, Rust, Swift" width="100%">

**Data Engineering & Warehousing**

`SQL` · `Python` · `Snowflake` · `dbt` · `ETL/ELT` · `Data Modeling` · `Incremental Models` · `Data Quality Testing`

**Databases**

`PostgreSQL` · `T-SQL` · `MySQL` · `MongoDB` · `SQLite`

**Enterprise & Vendor Data Ecosystems**

`Oracle` · `Palantir` · `Kyra` · `MyTake` · `Meltwater`

**Cloud, DevOps & Services**

`AWS (S3, EC2, Lambda)` · `Google Cloud Run` · `Docker` · `GitHub Actions` · `CI/CD` · `FastAPI` · `REST APIs` · `Linux`

**AI-Assisted Data Systems**

`Snowflake Cortex` · `Claude API` · `MCP` · `LightGBM` · `MLflow` · `scikit-learn` · `Sentence Transformers` · `Pinecone` · `OCR`

**Currently building with**

`Apache Airflow` · `Kafka/Redpanda` · `PySpark` · `MLflow`

<img src="assets/divider.svg" width="100%" alt="">

## Certification & Recognition

- ❄️ [SnowPro Core Certified (2026)](https://achieve.snowflake.com/da2c89ec-8b68-41cb-acb8-f2fb97bf82db#acc.kyeTGgK9)
- 📄 Co-author, *Natural Disaster Management System*, IEEE ICCCSMD 2024
- 💡 Co-filer, Patent Application No. 202441052914
- 🏆 1st place (team), AI Healthcare Hackathon, Track 2 (2026)
- 🏆 3rd place (team), SharkNinja Internal Hackathon (2026)
- 🏆 Hackathon winner and 2nd-place finisher among 72 teams

<img src="assets/divider.svg" width="100%" alt="">

## GitHub Activity

<div align="center">
  <img height="180em" src="https://github-readme-stats.vercel.app/api?username=all3n2601&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true" alt="Allen's GitHub statistics">
  <img height="180em" src="https://github-readme-streak-stats.herokuapp.com/?user=all3n2601&theme=tokyonight" alt="Allen's GitHub contribution streak">
</div>

<img src="assets/divider.svg" width="100%" alt="">

## Let's Connect

I'm open to conversations about **full-time software, AI and data engineering roles starting Summer 2027**, ML and data-platform projects, and research on reliable LLM-powered pipelines.

<p align="center">
  <a href="mailto:mariaantonyalphons.a@northeastern.edu"><strong>mariaantonyalphons.a@northeastern.edu</strong></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=all3n2601&color=blueviolet&style=flat-square&label=Profile+Views" alt="Profile views">
</p>
