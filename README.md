
<div align="center">

# 🎵 Music Streaming Behaviour Analytics

### Exploring Music Trends, Artist Popularity & User Engagement Using SQL

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:141E30,100:243B55&height=200&section=header&text=Music%20Streaming%20Analytics&fontSize=35&fontColor=ffffff&animation=fadeIn&fontAlignY=45&desc=Turning%20Streaming%20Data%20Into%20Insights&descAlignY=68&descSize=16" width="100%" />

<br/>

![SQL](https://img.shields.io/badge/SQL-Analysis-blue?style=for-the-badge&logo=sqlite&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Domain-Data%20Analysis-20B2AA?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
<img src="https://img.shields.io/badge/INTERACTIVE_DASHBOARD-AVAILABLE-20B2AA?style=for-the-badge" />

</div>

---

## 📌 Project Overview

This project focuses on analysing music-streaming behaviour using **SQL, SQLite, Python, and Machine Learning**.

The project explores a relational music-streaming database to understand artist popularity, content performance, listening behaviour, genre preferences, user engagement, platform interactions, and search trends.

It also extends the analysis through predictive modelling and an interactive **MusicPulse Dashboard**.

The project uses a synthetic sample dataset designed for SQL analysis and data science practice. It does not represent genuine customer activity.

### 🎯 Project Objectives

- Identify the top 10 artists based on follower count.
- Find the most frequently played music content.
- Analyse listening activity across different genres.
- Identify the most active users.
- Explore monthly listening trends.
- Compare artist interactions across platforms.
- Calculate month-over-month listening changes.
- Identify the top 3 content items within each genre.
- Find registered users without listening activity.
- Analyse frequently searched keywords.
- Explore listening duration and content preferences.
- Build regression and classification models.
- Present analytical findings through an interactive dashboard.

---

## 🗄️ Database Overview

| Category | Details |
|---|---|
| Database | Music Streaming Database |
| Database Engine | SQLite |
| Database File | `music_streaming.db` |
| Dataset Type | Synthetic Sample Dataset |
| Listening Records | 749 |
| Genres | 6 |
| Main Tables | 6 |

### Database Tables

| Table Name | Description |
|---|---|
| `users` | Stores user information and subscription status |
| `artists` | Contains artist names, genres, and follower counts |
| `content` | Stores music and podcast content details |
| `listening_history` | Records user listening activity |
| `search_queries` | Contains user search activity |
| `social_interactions` | Stores artist interactions and platform information |

### Database Relationships

The database connects users, artists, content, listening history, search queries, and social interactions to support relational analysis.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL | Data querying and analysis |
| SQLite | Relational database management |
| DB Browser for SQLite | Executing and validating SQL queries |
| Python | Data analysis and predictive modelling |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning |
| Matplotlib & Seaborn | Data visualization |
| Plotly | Interactive visualizations |
| Jupyter Notebook / Google Colab | Model development |
| HTML & CSS | Interactive dashboard |
| GitHub | Project documentation and version control |

---

## 💻 SQL Concepts Demonstrated

This project applies practical SQL concepts to answer business questions.

- `SELECT`, `WHERE`, `ORDER BY`, and `LIMIT`
- Aggregate functions: `COUNT()`, `SUM()`, and `AVG()`
- `GROUP BY` and filtering aggregated results
- `INNER JOIN` and `LEFT JOIN`
- Common Table Expressions (CTEs)
- Subqueries
- Window Functions
- `RANK()` and `ROW_NUMBER()`
- `LAG()` for month-over-month analysis
- SQLite date and time functions
- Multi-table relational analysis

---

## 📊 Business Questions & SQL Analysis

The project answers 10 business questions using SQL.

### 1. Who are the Top 10 Artists by Follower Count?

Identifies the artists with the highest follower counts.

**SQL Concepts:** `SELECT`, `ORDER BY`, `LIMIT`

**Key Finding:**

| Artist | Followers |
|---|---:|
| Lena Jansen | 97,629 |
| Rafael Kumar | 94,522 |
| Hana Nakamura | 91,989 |

### 2. What are the 10 Most-Played Content Items?

Counts listening-history records for each content item and identifies the most-played content.

**SQL Concepts:** `JOIN`, `GROUP BY`, `COUNT()`, `ORDER BY`

**Key Finding:**

Several content items recorded the highest play count of **7 plays**.

### 3. Which Genres Receive the Most Listening Activity?

Analyses listening activity across different music genres.

**SQL Concepts:** `JOIN`, `GROUP BY`, `COUNT()`

**Key Finding:**

| Genre | Total Plays |
|---|---:|
| Pop | 269 |
| Rock | 183 |
| Hip-Hop | 143 |
| Jazz | 78 |
| Classical | 54 |
| Podcast | 22 |

Pop recorded the highest listening activity.

### 4. Who are the 10 Most Active Users?

Identifies users with the highest number of listening records.

**SQL Concepts:** `JOIN`, `GROUP BY`, `COUNT()`

**Key Finding:**

The top 10 users in the returned ranking each recorded **10 listening activities**.

### 5. How Does Listening Activity Change Month by Month?

Groups listening records by calendar month to analyse listening trends from January 2020 to December 2022.

**SQL Concepts:** `GROUP BY`, `strftime()`, Date Functions

**Key Finding:**

- Highest monthly listening count: 29 plays
- Lowest monthly listening count: 13 plays
- Highest counts occurred in February 2020 and April 2022.

### 6. Which Artists Receive the Most Interactions on Each Platform?

Ranks artists based on their total social interactions across app, mobile, and web platforms.

**SQL Concepts:** CTEs, `JOIN`, `SUM()`, `RANK()`, Window Functions

**Key Finding:**

| Platform | Top Artist | Total Interactions |
|---|---|---:|
| App | Carla Schmidt | 335 |
| Mobile | Sven Hoffmann | 142 |
| Web | Uma Chen | 230 |

### 7. How Does Each Month Compare with the Previous Month?

Uses the `LAG()` window function to compare monthly listening activity and calculate the difference.

**SQL Concepts:** CTEs, `LAG()`, Window Functions

**Key Finding:**

| Month | Change in Plays |
|---|---:|
| February 2020 | +16 |
| November 2021 | -10 |
| April 2022 | +12 |

### 8. What are the Top 3 Most-Played Content Items in Each Genre?

Ranks content items within each genre based on their listening activity.

**SQL Concepts:** CTEs, `ROW_NUMBER()`, `PARTITION BY`, Window Functions

### 9. Which Registered Users Have Never Listened to Any Content?

Uses a `LEFT JOIN` to identify users without matching listening-history records.

**SQL Concepts:** `LEFT JOIN`, `IS NULL`

**Key Finding:**

The query returned **0 rows**, meaning no users without listening activity were identified in this dataset.

### 10. Which Search Terms are Used Most Frequently?

Identifies frequently searched keywords and calculates the average number of results returned for each search term.

**SQL Concepts:** `GROUP BY`, `COUNT()`, `AVG()`, `ORDER BY`

**Key Finding:**

The search term **artist** ranked first with 13 searches.

---

## 📈 Key SQL Findings

| Analysis Area | Finding |
|---|---|
| Most Followed Artist | Lena Jansen |
| Highest Artist Followers | 97,629 |
| Most Popular Genre | Pop |
| Pop Listening Activity | 269 plays |
| Highest Monthly Listening Count | 29 plays |
| Top App Artist | Carla Schmidt |
| Most Frequent Search Term | artist |
| Search Frequency | 13 |
| Users Without Listening Activity | 0 |

---

## 🤖 Predictive Analytics & Machine Learning

The project extends beyond SQL analysis through a Python-based predictive modelling workflow.

The notebook `MusicPulse_Predictive_Modeling.ipynb` covers data preparation, feature engineering, model training, evaluation, and visualization.

### Dataset Preparation

The modelling dataset was created by joining relevant database tables.

| Dataset Property | Value |
|---|---:|
| Total Records | 749 |
| Total Features | 10 |
| Missing Values | 0 |
| Duplicate Listening IDs | 0 |
| Training Samples | 599 |
| Testing Samples | 150 |

### Regression Analysis

**Objective:** Predict listening duration using listening behaviour and related features.

Regression algorithms explored:

- Linear Regression
- Decision Tree Regressor
- Gradient Boosting Regressor
- Random Forest Regressor

**Evaluation Metrics:**

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

**Model Comparison:**

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 400.35 | 501.92 | -0.0615 |
| Decision Tree | 423.22 | 518.25 | -0.1317 |
| Gradient Boosting | 405.82 | 499.64 | -0.0519 |

### Classification Analysis

**Objective:** Classify listening content into two categories:

- Track
- Podcast

Classification algorithms explored:

- Logistic Regression
- Decision Tree Classifier
- Gradient Boosting Classifier
- Random Forest Classifier

**Evaluation Metrics:**

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

**Model Comparison:**

| Model | Accuracy | Weighted F1 | Macro F1 |
|---|---:|---:|---:|
| Logistic Regression | 0.5800 | 0.6000 | 0.5558 |
| Decision Tree | 0.3667 | 0.3684 | 0.3666 |
| Gradient Boosting | 0.7067 | 0.5907 | 0.4141 |

Model evaluation highlights the importance of comparing multiple algorithms and examining class-level performance rather than relying on accuracy alone.

---

## 📊 MusicPulse Interactive Dashboard

The project includes a standalone HTML dashboard named **MusicPulse – Predictive Analytics Dashboard**.

The dashboard presents music-listening insights and predictive modelling results through a dark-themed interface.

<a href="MusicPulse_Dashboard.html">
  <img src="https://img.shields.io/badge/OPEN-MUSICPULSE%20DASHBOARD-1DB954?style=for-the-badge" />
</a>

### Dashboard Sections

| Section | Description |
|---|---|
| Overview | Main dashboard introduction and KPIs |
| Listening Insights | Music listening patterns and genre insights |
| Listening Behaviour | Listening duration and behaviour analysis |
| Regression Analysis | Listening-duration prediction results |
| Classification Analysis | Track and podcast classification |
| Project Summary | Overall analytical and model performance |

### Dashboard Highlights

- Total listening records
- Average listening duration
- Genre distribution
- Podcast share
- Listening behaviour visualizations
- Regression model insights
- Classification model insights
- Model performance comparisons

---

## 📌 Project Highlights

- Analysed a relational music-streaming database using SQLite.
- Developed and executed 10 business-focused SQL queries.
- Applied multiple joins and aggregate functions.
- Used CTEs and window functions for advanced analysis.
- Explored monthly listening trends using `LAG()`.
- Performed data preparation and feature engineering using Python.
- Built regression and classification models.
- Compared multiple machine learning algorithms.
- Created a standalone interactive HTML dashboard.
- Documented SQL queries, results, and analytical findings.

---

## 📂 Project Structure

```text
MUSIC_STREAMING_SQL_ANALYSIS/
│
├── music_streaming.db
│
├── music-streaming-and-recommendation-app-v4-sql-sqlite.sql
│
├── DS7_SQL_for_Data_Analysis_Music_Streaming.md
│
├── DS7_SQL_for_Data_Analysis_Music_Streaming.pdf
│
├── MusicPulse_Dashboard.html
│
├── MusicPulse_Predictive_Modeling.ipynb
│
├── music_streaming.sqbpro
│
└── README.md
```

---

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/PRAJITHAMARY/MUSIC_STREAMING_SQL_ANALYSIS.git
```

### Step 2: Open the Project Folder

```bash
cd MUSIC_STREAMING_SQL_ANALYSIS
```

### Step 3: Explore the SQLite Database

1. Open DB Browser for SQLite.
2. Select `music_streaming.db`.
3. Navigate to the Execute SQL tab.
4. Open the SQL script.
5. Execute the queries to explore the analysis.

### Step 4: Run the Predictive Modelling Notebook

1. Open `MusicPulse_Predictive_Modeling.ipynb` in Google Colab or Jupyter Notebook.
2. Upload `music_streaming.db`.
3. Run the notebook cells in sequence.
4. Review the data analysis, model evaluation, and visualizations.

### Step 5: Open the Dashboard

Open `MusicPulse_Dashboard.html` in a web browser to explore the MusicPulse dashboard.

---

## 📚 Documentation

The detailed SQL documentation includes:

- Project overview
- Database information
- 10 business questions
- SQL queries
- Actual query results
- Key findings
- SQL concepts demonstrated
- Project conclusion

**Documentation Files:**

- `DS7_SQL_for_Data_Analysis_Music_Streaming.md`
- `DS7_SQL_for_Data_Analysis_Music_Streaming.pdf`

---

## 🧠 Skills Demonstrated

- SQL
- SQLite
- Database Management
- Data Analysis
- Data Exploration
- Data Aggregation
- Data Visualization
- Python
- Pandas
- NumPy
- Machine Learning
- Regression Analysis
- Classification
- Model Evaluation
- CTEs
- Joins
- Window Functions
- Business Analysis
- Analytical Thinking

---

## 👩‍💻 Author

<div align="center">

### Prajitha Mary J

Computer Science Engineering Student | Aspiring Data Analyst

<a href="https://github.com/PRAJITHAMARY">
  <img src="https://img.shields.io/badge/GitHub-PRAJITHAMARY-181717?style=for-the-badge&logo=github" />
</a>

</div>

---

<div align="center">

### ⭐ If you find this project interesting, consider giving it a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,100:243B55&height=100&section=footer" width="100%" />

</div>
