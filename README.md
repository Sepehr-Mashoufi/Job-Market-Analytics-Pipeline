# Job-Market-Analytics-Pipeline
📌 Overview
This project demonstrates a complete data analytics workflow, from collecting raw job market data to delivering  business insights through interactive dashboards.
The pipeline begins with automated web scraping using Python, followed by SQL-based data cleaning and transformation. The processed dataset is then analyzed and visualized in Tableau to uncover hiring trends, salary distributions, education requirements, and workforce demand.

📊 Business Questions
This project aims to answer several key questions about the job market:
Which educational qualification is most requested by employers?
How much work experience do companies typically require?
How does salary vary across different education levels?
What is the relationship between experience and salary?
What hiring patterns can be observed across different cities?

<img width="1414" height="808" alt="Screen Shot 1405-04-24 at 08 52 34" src="https://github.com/user-attachments/assets/99ae29b8-369a-43e2-ab52-09faa3135d51" />

📈 Key Insights
More than 50% of job postings required a Bachelor's degree.
Around 44% of jobs in Tehran and 38% in Mashhad required no university degree, indicating that many employers prioritize practical skills over formal education.
The most common experience requirement was 3–6 years, highlighting strong demand for mid-level professionals.
Positions requiring 6+ years of experience generally offered higher salaries but represented a smaller share of available opportunities.

⚙️ Project Workflow
1. Data Collection
Built a Python web scraper to automatically collect job postings from a recruitment platform.
Extracted information including:
Job title
City
Salary
Education level
Work experience

2. Data Cleaning & Transformation
The raw dataset was imported into MySQL, where several cleaning and transformation tasks were performed:
Removed incomplete salary records
Eliminated duplicate records

3. Data Visualization
The cleaned dataset was connected to Tableau to build an interactive dashboard for exploratory analysis and business intelligence.

🛠️ Tech Stack:
Python,
SQL,
Tableau
