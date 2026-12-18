![Marcus Bullock • Principal Data Engineer](assets/platform.svg)

<p align="center">
  <a href="https://marcusportfolio-six.vercel.app/"><strong>Portfolio ↗</strong></a> &nbsp; · &nbsp;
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

**Languages** &nbsp; `Go` `Python` `SQL` `C#`  
**Data systems** &nbsp; `PostgreSQL` `DuckDB` `Parquet` `Databricks` `SQL Server`  
**Infrastructure** &nbsp; `Azure` `S3` `Docker` `GitLab CI/CD`

## Selected projects

### [AI Data Quality Monitor](https://github.com/MarcusBullock22/Python/tree/main/AIDataQualityMvp) &nbsp; · &nbsp; [Try the demo ↗](https://python-nexcayvkimedufvc96bgrk.streamlit.app/)

I planted 10 unusual transactions among 500 ordinary ones and used Isolation Forest to flag suspicious records. The dashboard lets you inspect what the model caught, what it missed, and how much extra review it created.

[**Retail margin reporting**](https://github.com/MarcusBullock22/SQL/blob/main/SQL%20Queries/AnalysisReport.sql) &nbsp; `T-SQL`  
Reconcile sales, repairs, layaways, and cash movements against a store’s local business day, even when the database stores timestamps in UTC.

[**Search and rescue dashboard**](https://github.com/MarcusBullock22/SNHU/tree/master/CS-340/Marcus_Bullock_Project2_CS340) &nbsp; `MongoDB` `Dash`  
Filter shelter records to find dogs suited to water rescue, wilderness searches, or disaster response.

## Research

**How much work does a model create for the person reviewing its predictions?**

My original credit risk model caught **46 of 55 defaults**. It also flagged **58 borrowers who repaid**. That second number is why I revisited the decision threshold in Python and tested the revised approach on 200 independent cases.

[Read my M.S. in Data Analytics capstone (PDF) ↗](https://marcusportfolio-six.vercel.app/documents/Bullock_Credit_Risk_Capstone.pdf) · Southern New Hampshire University

---

**One more migration.** In 2013, my team made a Flash game about a guy chasing down his stolen Jordans. Years later, I brought the original sprites and dialogue back to life in the browser.

[Play All Along the Jordans ↗](https://marcusportfolio-six.vercel.app/games/jordans/index.html) &nbsp; · &nbsp; [See the code](https://github.com/MarcusBullock22/Game-Creations/tree/master/Jordans_Reworked)
