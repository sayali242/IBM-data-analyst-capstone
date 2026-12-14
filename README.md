# Developer Technology Trends – IBM Data Analyst Capstone

Capstone project for the **IBM Data Analyst Professional Certificate** (Coursera, December 2026).

The project looks at which programming languages and databases developers use today, which ones they want to learn next, and what employers are hiring for.

![Dashboard overview](images/dashboard_overview.png)

---

## Questions

1. Which programming languages and databases are used most today?
2. Which ones do developers want to work with next year?
3. Which technologies are employers hiring for, and what do they pay?
4. Who are the survey respondents?

## Data sources

| Source | Method | Content |
|---|---|---|
| Stack Overflow Developer Survey | CSV download | 65,457 rows × 114 columns before cleaning |
| Jobs API | API requests (Python) | Job postings for 12 technologies |
| Programming languages web page | Web scraping (BeautifulSoup) | Average annual salary for 10 languages |

## Tools

Python (pandas, matplotlib, seaborn, requests, BeautifulSoup) · Jupyter Notebooks · SQL · IBM Cognos Analytics · Excel

## Methodology

1. **Data collection:** pulled job posting counts from an API, scraped salary data, and loaded the survey CSV.
2. **Data wrangling:**
   - Removed 20 duplicate rows (65,457 → 65,437)
   - Filled 4,653 missing `EdLevel` values with the most frequent value (Bachelor's degree)
   - Excluded 42,012 missing `ConvertedCompYearly` values from salary calculations
3. **Exploratory analysis and visualization:** top 10 languages and databases (used now vs. wanted next year), job postings, salaries and remote work.
4. **Dashboard:** a three-tab interactive dashboard in IBM Cognos Analytics (current usage, future trends, demographics).

## Key findings

- **Python** rises from 3rd most used to the **#1 most wanted** language next year.
- **Rust and Go** enter the top 10 wanted languages; Java and C drop out.
- **PostgreSQL** ranks first among databases both used now and wanted next year; SQLite rises to 2nd and Supabase enters the top 10.
- **JavaScript** has the most job postings (2,241), followed by Java (1,210) and Python (1,165).
- **Swift** has the highest average salary ($130,801), followed by Python ($114,383).
- About **85%** of respondents are aged 18–44; most work **hybrid (35.2%)** or **remote (31.8%)**.

| Languages: used vs. wanted | Databases: used vs. wanted |
|---|---|
| ![Languages](images/languages_used_vs_wanted.png) | ![Databases](images/databases_used_vs_wanted.png) |

| Job postings by technology | Remote work |
|---|---|
| ![Job postings](images/job_postings.png) | ![Remote work](images/remote_work.png) |

## Implications

- Python, SQL and JavaScript are the safest skills to invest in now and next year.
- PostgreSQL is the database to learn; Rust and Go are emerging technologies to watch.
- Employer demand and developer interest only partly align, so skill plans should consider both.

## Notebooks

| Notebook | What it does |
|---|---|
| [01_data_collection_and_wrangling.ipynb](notebooks/01_data_collection_and_wrangling.ipynb) | Jobs API, web scraping, duplicate removal, missing values, top 10 languages and databases, job postings, remote work. Run in the IBM lab environment; outputs shown as recorded. |
| [02_dashboard_data_preparation.ipynb](notebooks/02_dashboard_data_preparation.ipynb) | Prepares the dashboard data: splits the multi-answer columns, counts the top 10 languages, databases, platforms and web frameworks, builds the summary tables, and analyzes demographics. Fully executed with outputs. |

## Repository structure

```
├── README.md
├── notebooks/        Jupyter notebooks for collection, wrangling and analysis
├── data/             Summary tables used by the dashboard (tech_counts.csv, tech_wide.csv)
├── presentation/     Final capstone presentation (PDF)
└── images/           Charts and dashboard screenshots
```

The raw survey file (`survey_data_updated.csv`, about 59 MB) is not included because of GitHub's file size limit. It is the Stack Overflow developer survey dataset provided in the IBM Data Analyst course.

📄 **[View the full presentation](presentation/Capstone_Presentation.pdf)**

## Author

**Sayali Gondhalekar**
IBM Data Analyst Professional Certificate – [Verify certificate](https://coursera.org/verify/professional-cert/I6NSFUDPRS1G)
