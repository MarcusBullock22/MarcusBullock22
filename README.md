![Marcus Bullock • Principal Data Engineer](assets/platform.svg)

<p align="center">
  <a href="https://marcusportfolio-six.vercel.app/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp; <a href="https://github.com/MarcusBullock22/engineering-portfolio">Portfolio source</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/marcusbullock12/"><strong>LinkedIn ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://marcusportfolio-six.vercel.app/documents/Bullock_Credit_Risk_Capstone.pdf"><strong>Research paper ↗</strong></a>
</p>

I started out building software. These days, I spend a lot of time figuring out why five applications have five different answers to the same question.

At **Maximus**, I help defense teams build a shared data platform. I work with the people who know the data and the engineers who use it to decide which records to trust, how systems should exchange them, and how to move off legacy tools without losing years of history.

**I’m always looking for ways to cut runtimes.** Sometimes that means rewriting a query. Other times, it means asking why every API request repeats a calculation we could run once when the data changes.

## What I work on

| Area | How I approach it |
| :--- | :--- |
| **Architecture** | Define shared schemas and field ownership so teams can change vendors without rebuilding every application. |
| **Migrations** | Reconcile IDs and relationships alongside row counts. One duplicate can hide one missing record. |
| **Performance** | Trace slow requests through the API, query, and storage layers. Measure the change against the same workload. |
| **Applied ML** | Work out how many false alarms a team will investigate for every real issue a model catches. |

**Languages** &nbsp; `Go` `Python` `SQL` `C#` `Rust` `JavaScript`  
**Data systems** &nbsp; `PostgreSQL` `DuckDB` `Parquet` `Databricks` `SQL Server`  
**Infrastructure** &nbsp; `Azure` `S3` `Docker` `GitLab CI/CD`

## Projects you can run

### [MAI · AI Personal Assistant](https://github.com/MarcusBullock22/mai-ai-assistant) &nbsp; · &nbsp; [Talk to Mai ↗](https://marcusportfolio-six.vercel.app/mai/index.html) &nbsp; · &nbsp; [Architecture](https://github.com/MarcusBullock22/mai-ai-assistant/blob/main/ARCHITECTURE.md)

**What should a voice assistant be allowed to change?** I built MAI so you can review a proposed action before it touches your data. Try “Book 45 minutes” in the browser demo. Mai finds the first opening in a fictional calendar. Confirm it, then ask “What’s on my schedule?” to see where the meeting fits.

The browser handles scheduling, reminders and memory without an API key. The Windows demo uses Rust and Tauri to add optional OpenAI replies. Model output can’t run commands or approve changes.

### [Retail Delta Lakehouse](https://github.com/MarcusBullock22/retail-delta-lakehouse) &nbsp; · &nbsp; [Integration tests](https://github.com/MarcusBullock22/retail-delta-lakehouse/actions/workflows/delta-integration.yml)

**Can you recover yesterday’s numbers after a bad load?** The recovery test starts with $107.50 in sales, adds a field, replaces the dataset with a single $60 order, then restores the original schema and total. You can run the whole exercise with local PySpark and Delta Lake.

### [Transaction Anomaly Monitor](https://github.com/MarcusBullock22/transaction-anomaly-monitor) &nbsp; · &nbsp; [Try the dashboard ↗](https://transaction-anomaly-monitor.streamlit.app/)

I planted 10 unusual transactions among 500 ordinary ones. The dashboard shows which records an Isolation Forest flagged, which it missed and how many ordinary transactions a reviewer would have to inspect.

### [Folio](https://github.com/MarcusBullock22/folio-scholarships) &nbsp; · &nbsp; [Explore the guest demo ↗](https://folio-web-production-5e6b4bf9.up.railway.app/demo)

**What happens when four workers try to refresh the same feed?** PostgreSQL lets one claim the refresh window. The other three skip the request. Visitors can still search the last successful import while the next one runs.

| More engineering work | What to look for |
| :--- | :--- |
| [Retail SQL Analytics](https://github.com/MarcusBullock22/retail-sql-analytics) | Reconciling margin and cash across local business days when timestamps are stored in UTC. |
| [GE Ledger](https://github.com/MarcusBullock22/ge-ledger) · [Demo ↗](https://ge-ledger.streamlit.app/) | Benchmarking an LSTM against the last observed price and sharing cached market history across visitors. |
| [Guild Raid Coordinator](https://github.com/MarcusBullock22/guild-raid-coordinator) | Managing roles, signups and capacity through a Discord bot backed by SQLite. |

## Research

**How much work does a model create for the person reviewing its predictions?**

My original credit risk model caught **46 of 55 defaults**. It also flagged **58 borrowers who repaid**. That second number is why I revisited the decision threshold in Python and tested the revised approach on 200 independent cases.

[Read my M.S. in Data Analytics capstone (PDF) ↗](https://marcusportfolio-six.vercel.app/documents/Bullock_Credit_Risk_Capstone.pdf) · Southern New Hampshire University

---

**One more migration.** In 2013, my team made a Flash game about a guy chasing down his stolen Jordans. Years later, I brought the original sprites and dialogue back to life in the browser.

[Play All Along the Jordans ↗](https://marcusportfolio-six.vercel.app/games/jordans/index.html) &nbsp; · &nbsp; [See the code](https://github.com/MarcusBullock22/all-along-the-jordans)
