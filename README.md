![Danny's Diner — Customer analytics and loyalty case study](.github/readme-banner.svg)

![SQL](https://img.shields.io/badge/SQL-2563EB?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-A16207?style=for-the-badge&logo=powerbi&logoColor=white)
![Analytics](https://img.shields.io/badge/Analytics-0F766E?style=for-the-badge)

# Danny’s Diner · Customer analytics

How often do customers visit, which dishes do they choose and how does joining the loyalty program change the analysis?

| Artifact | Where to start |
| --- | --- |
| [SQL case study](Case%20Study%20%231%20-%20Danny%27s%20Diner.sql) | Table definitions, sample orders and analytical queries |
| [SQL challenge](Danny%27s%20Dinner%20SQL%20Challenge.pdf) | Walk through the questions |
| [Python analysis](Danny%27s%20Dinner%20Python%20Ananlyis.pdf) | Compare the analysis in Python |
| [Dashboard PDF](Danny%27s%20Dinner%20Power%20BI%20Report.pdf) · [Power BI file](Danny%27s%20Dinner%20Power%20BI%20Report.pbix) | Inspect the report or open the model in Power BI Desktop |

## Reproduce the analysis

Use an isolated sample database. The script starts with database creation. Select the new database before running the table definitions and inserts. Run each block once. Check dialect-specific expressions such as `DATEADD` before running the loyalty queries.

Join sales to menu items by product ID to calculate spend. Count distinct order dates for visits, since two dishes on one date can represent one visit. Compare order dates with membership dates before awarding bonus points.
