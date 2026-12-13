# Introduction
📊 Exploring the data job market! This project focuses on data analyst roles and looks at 💰 top-paying jobs, 🔥 in-demand skills, and 📈 where high demand meets high salary in data analytics.


# Background
This project started as a way for me to understand the data analyst job market better. I wanted to find out which skills are paid the most and which are most in demand, so that I can focus my learning and my job search on the right things.

The data comes from the SQL for Data Analytics course by Luke Barousse. It contains details about job titles, salaries, locations, and the skills each job asks for.

### The questions I wanted to answer through my SQL queries were:

1. What are the top-paying data analyst jobs?
2. What skills are required for these top-paying jobs?
3. What skills are most in demand for data analysts?
4. Which skills are associated with higher salaries?
5. What are the most optimal skills to learn?

# Tools I Used
For this analysis of the data analyst job market, I used the following tools:

- **SQL:** The core of my analysis, used to query the database and pull out useful insights.
- **PostgreSQL:** The database management system used to store and query the job posting data.
- **Visual Studio Code:** My editor for writing and running SQL queries and managing the database.
- **Git & GitHub:** Used for version control and for sharing my SQL scripts and analysis, so that my work is tracked and easy to share.

# The Analysis
Each query in this project looks at a specific part of the data analyst job market. Here is how I approached each question:

### 1. Top Paying Data Analyst Jobs
To find the highest-paying roles, I filtered data analyst positions by average yearly salary and location, focusing on remote jobs. This query shows the best-paid opportunities in the field.

```sql
SELECT	
	job_id,
	job_title,
	job_location,
	job_schedule_type,
	salary_year_avg,
	job_posted_date,
    name AS company_name
FROM
    job_postings_fact
LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
WHERE
    job_title_short = 'Data Analyst' AND 
    job_location = 'Anywhere' AND 
    salary_year_avg IS NOT NULL
ORDER BY
    salary_year_avg DESC
LIMIT 10;
```
Here's the breakdown of the top data analyst jobs in 2023:
- **Wide Salary Range:** The top 10 paying data analyst roles range from $184,000 to $650,000, which shows there is big salary potential in this field.
- **Diverse Employers:** Companies like SmartAsset, Meta, and AT&T are among those offering high salaries, showing interest from many different industries.
- **Job Title Variety:** The job titles vary a lot, from Data Analyst to Director of Analytics, reflecting the different roles and specializations within data analytics.

### 2. Skills for Top Paying Jobs
To find out which skills the top-paying jobs require, I joined the job postings with the skills data. This shows what employers value most in high-paying roles.
```sql
WITH top_paying_jobs AS (
    SELECT	
        job_id,
        job_title,
        salary_year_avg,
        name AS company_name
    FROM
        job_postings_fact
    LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
    WHERE
        job_title_short = 'Data Analyst' AND 
        job_location = 'Anywhere' AND 
        salary_year_avg IS NOT NULL
    ORDER BY
        salary_year_avg DESC
    LIMIT 10
)

SELECT 
    top_paying_jobs.*,
    skills
FROM top_paying_jobs
INNER JOIN skills_job_dim ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
ORDER BY
    salary_year_avg DESC;
```
Here's the breakdown of the most demanded skills for the top 10 highest paying data analyst jobs in 2023:
- **SQL** is at the top with a count of 8.
- **Python** is close behind with a count of 7.
- **Tableau** is also highly sought after, with a count of 6.
Other skills like **R**, **Snowflake**, **Pandas**, and **Excel** show different levels of demand.

### 3. In-Demand Skills for Data Analysts

This query shows which skills appear most often in job postings, so I know which areas to focus on.

```sql
SELECT 
    skills,
    COUNT(skills_job_dim.job_id) AS demand_count
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' 
    AND job_work_from_home = True 
GROUP BY
    skills
ORDER BY
    demand_count DESC
LIMIT 5;
```
Here's the breakdown of the most demanded skills for data analysts in 2023:
- **SQL** and **Excel** remain fundamental, which shows how important strong basics in data processing and spreadsheets are.
- **Programming** and **Visualization Tools** like **Python**, **Tableau**, and **Power BI** are essential, pointing to the growing importance of technical skills in data storytelling and decision support.

| Skills   | Demand Count |
|----------|--------------|
| SQL      | 7291         |
| Excel    | 4611         |
| Python   | 4330         |
| Tableau  | 3745         |
| Power BI | 2609         |

*Table of the demand for the top 5 skills in data analyst job postings*

### 4. Skills Based on Salary
Looking at the average salary linked to each skill shows which skills pay the most.
```sql
SELECT 
    skills,
    ROUND(AVG(salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst'
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = True 
GROUP BY
    skills
ORDER BY
    avg_salary DESC
LIMIT 25;
```
Here's a breakdown of the results for top paying skills for Data Analysts:
- **Big Data & Machine Learning Skills Pay Well:** The top salaries go to analysts skilled in big data technologies (PySpark, Couchbase), machine learning tools (DataRobot, Jupyter), and Python libraries (Pandas, NumPy). This shows how highly the industry values data processing and predictive modeling.
- **Software Development & Deployment Skills:** Knowledge of development and deployment tools (GitLab, Kubernetes, Airflow) shows a profitable overlap between data analysis and engineering, with a premium on skills that support automation and data pipeline management.
- **Cloud Computing Expertise:** Familiarity with cloud and data engineering tools (Elasticsearch, Databricks, GCP) shows the growing importance of cloud-based analytics, and suggests that cloud skills can boost earning potential.

| Skills        | Average Salary ($) |
|---------------|-------------------:|
| pyspark       |            208,172 |
| bitbucket     |            189,155 |
| couchbase     |            160,515 |
| watson        |            160,515 |
| datarobot     |            155,486 |
| gitlab        |            154,500 |
| swift         |            153,750 |
| jupyter       |            152,777 |
| pandas        |            151,821 |
| elasticsearch |            145,000 |

*Table of the average salary for the top 10 paying skills for data analysts*

### 5. Most Optimal Skills to Learn

By combining the demand and salary results, this query finds skills that are both in high demand and well paid, which gives me a clear focus for skill development.

```sql
SELECT 
    skills_dim.skill_id,
    skills_dim.skills,
    COUNT(skills_job_dim.job_id) AS demand_count,
    ROUND(AVG(job_postings_fact.salary_year_avg), 0) AS avg_salary
FROM job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst'
    AND salary_year_avg IS NOT NULL
    AND job_work_from_home = True 
GROUP BY
    skills_dim.skill_id
HAVING
    COUNT(skills_job_dim.job_id) > 10
ORDER BY
    avg_salary DESC,
    demand_count DESC
LIMIT 25;
```

| Skill ID | Skills     | Demand Count | Average Salary ($) |
|----------|------------|--------------|-------------------:|
| 8        | go         | 27           |            115,320 |
| 234      | confluence | 11           |            114,210 |
| 97       | hadoop     | 22           |            113,193 |
| 80       | snowflake  | 37           |            112,948 |
| 74       | azure      | 34           |            111,225 |
| 77       | bigquery   | 13           |            109,654 |
| 76       | aws        | 32           |            108,317 |
| 4        | java       | 17           |            106,906 |
| 194      | ssis       | 12           |            106,683 |
| 233      | jira       | 20           |            104,918 |

*Table of the most optimal skills for data analyst sorted by salary*

Here's a breakdown of the most optimal skills for Data Analysts in 2023: 
- **High-Demand Programming Languages:** Python and R stand out for their high demand, with demand counts of 236 and 148. Their average salaries are around $101,397 for Python and $100,499 for R, so these languages are valued, but also widely available.
- **Cloud Tools and Technologies:** Skills in Snowflake, Azure, AWS, and BigQuery show strong demand with relatively high average salaries, pointing to the growing importance of cloud platforms and big data technologies in data analysis.
- **Business Intelligence and Visualization Tools:** Tableau and Looker, with demand counts of 230 and 49 and average salaries of around $99,288 and $103,795, show how important data visualization and business intelligence are for turning data into useful insights.
- **Database Technologies:** Demand for traditional and NoSQL databases (Oracle, SQL Server, NoSQL), with average salaries from $97,786 to $104,534, shows the continued need for data storage, retrieval, and management skills.

# What I Learned

While working on this project, I strengthened my SQL skills in several ways:

- **🧩 Complex Query Writing:** I practiced advanced SQL, joining multiple tables and using WITH clauses to create temporary tables.
- **📊 Data Aggregation:** I became comfortable with GROUP BY and used aggregate functions like COUNT() and AVG() to summarize data.
- **💡 Analytical Thinking:** I improved my problem-solving by turning real-world questions into clear, useful SQL queries.

# Conclusions

### Insights
From the analysis, several general insights came out:

1. **Top-Paying Data Analyst Jobs**: The highest-paying data analyst jobs that allow remote work cover a wide salary range, with the highest at $650,000.
2. **Skills for Top-Paying Jobs**: High-paying data analyst jobs require strong SQL skills, which suggests it is a critical skill for earning a top salary.
3. **Most In-Demand Skills**: SQL is also the most demanded skill in the data analyst job market, which makes it essential for job seekers.
4. **Skills with Higher Salaries**: Specialized skills, such as PySpark and Bitbucket, are linked to the highest average salaries, showing a premium on niche expertise.
5. **Optimal Skills for Job Market Value**: SQL leads in demand and offers a high average salary, making it one of the best skills for data analysts to learn to increase their market value.

### Closing Thoughts

This project improved my SQL skills and gave me useful insights into the data analyst job market. The findings can guide how I prioritize learning new skills and searching for jobs. Aspiring data analysts can position themselves better in a competitive market by focusing on skills that are both in high demand and well paid. This project also shows the importance of continuous learning and keeping up with trends in data analytics.
