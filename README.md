End-to-End Brazilian E-Commerce Analytics Pipeline
📌 Project Overview
This project demonstrates a complete data engineering and business intelligence lifecycle. I built an automated pipeline that transforms raw, siloed e-commerce data into actionable insights for logistics and sales management. The workflow covers everything from data ingestion and relational database modeling to advanced SQL analysis and interactive dashboarding.

🛠️ Technical Stack
Language: Python (Pandas, SQLAlchemy)

Database: MySQL (Relational Schema, CTEs, Window Functions)

Visualization: Power BI (DAX, Interactive Modeling)

Environment: VS Code, MySQL Workbench, Power BI Desktop

⚙️ Data Pipeline Workflow
Extraction & Ingestion: Developed a Python script to clean and stream raw CSV datasets into a local MySQL instance using SQLAlchemy.

Relational Modeling: Designed a 6-table relational schema in MySQL to optimize data storage and query performance.

Analytical Querying: Utilized advanced SQL techniques, including multi-table JOINs and Common Table Expressions (CTEs), to calculate delivery performance and identify revenue drivers.

Business Intelligence: Built a dynamic Power BI dashboard featuring KPI tracking, seasonal trend analysis, and geographic heatmaps.

📊 Key Business Insights
Seasonal Trends: Identified a significant order volume peak in Q2, allowing for proactive inventory planning.

Top Categories: Health & Beauty and Watches & Gifts emerged as the primary revenue drivers.

Logistics Efficiency: Analyzed delivery timestamps to reveal that the network consistently beats estimated delivery dates, though carrier handoffs remain a bottleneck for specific high-volume sellers.

📂 Repository Contents
/scripts/pipeline.ipynb: Python notebook for data ingestion.

/sql/analysis_queries.sql: SQL scripts for deep-dive analysis.

/dashboard/Logistics_Report.pbix: The final Power BI dashboard file.

