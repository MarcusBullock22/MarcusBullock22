# Marcus Bullock

**Principal Data Engineer at Maximus** · [Portfolio](https://marcusportfolio-six.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/marcusbullock12/)

I build shared data platforms for defense teams. One of the hardest parts is deciding which source to trust when two systems disagree about the same record.

I work with domain experts and application teams to define who owns each field, how records match across systems, and what happens when a source changes. I turn those decisions into PostgreSQL schemas, migration checks, and APIs.

## Engineering decisions

- **What belongs in the request path?** I cut a geospatial lookup from **7.8 seconds to about 400 ms** by preparing frequently requested data ahead of time. The Go API queries prepared Parquet data with DuckDB.
- **How do we know a migration is complete?** I check source and destination records for missing IDs, duplicates, and broken relationships. A matching row count can hide a missing record and a duplicate.
- **Can another team use the data without learning the source system?** I document field ownership and dependencies alongside shared models so application teams can trace a value back to its source.

## Selected public work

| Project | What to look for |
| --- | --- |
| [AI Data Quality Monitor](https://github.com/MarcusBullock22/Python/tree/main/AIDataQualityMvp) · [Live demo](https://python-nexcayvkimedufvc96bgrk.streamlit.app/) | An Isolation Forest flags unusual transactions. Ten planted anomalies make it possible to count missed cases and false alarms separately. |
| [Retail margin reporting](https://github.com/MarcusBullock22/SQL/blob/main/SQL%20Queries/AnalysisReport.sql) | A T-SQL report reconciles sales, layaways, repairs, and cash movements using a store’s local reporting dates. |
| [Search and rescue dashboard](https://github.com/MarcusBullock22/SNHU/tree/master/CS-340/Marcus_Bullock_Project2_CS340) | A Python data access layer connects MongoDB shelter records to a Dash interface for filtering dogs by rescue specialty. |

## Research

[**Interpretable Credit Default Prediction** · Read the paper (PDF)](https://marcusportfolio-six.vercel.app/documents/Bullock_Credit_Risk_Capstone.pdf)

For my M.S. in Data Analytics at Southern New Hampshire University, I studied how credit risk models affect human review workloads. My original model caught 46 of 55 defaults and also flagged 58 borrowers who repaid. In a separate Python analysis, I selected a decision threshold before evaluating the model on 200 independent cases.

---

Outside work, I brought [a Flash game my team made in 2013](https://github.com/MarcusBullock22/Game-Creations/tree/master/Jordans_Reworked) back to life in the browser. [Play All Along the Jordans](https://marcusportfolio-six.vercel.app/games/jordans/index.html).
