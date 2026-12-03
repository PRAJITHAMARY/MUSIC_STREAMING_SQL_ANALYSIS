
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

Music streaming platforms generate large amounts of data through user listening activity, artist interactions, content preferences, and search behaviour.

This project uses **SQL and SQLite** to explore a music streaming database and answer important business questions through structured queries.

The analysis focuses on understanding artist popularity, user engagement, listening trends, content performance, and search behaviour.

The goal is to transform raw database records into meaningful insights that can support data-driven business decisions.

---

## 🎯 Project Objectives

- Identify the most popular artists based on followers.
- Analyse the most frequently played content.
- Understand genre-wise listening behaviour.
- Identify highly active users.
- Explore monthly listening trends.
- Compare artist performance across platforms.
- Analyse month-over-month listening changes.
- Identify popular content within each genre.
- Find users with no listening activity.
- Discover frequently searched keywords.

---

## 🗄️ Database Information

**Database:** Music Streaming Database  
**Database Engine:** SQLite  
**Database File:** `music_streaming.db`

### Tables Used

| Table | Description |
|---|---|
| `users` | Stores user-related information |
| `artists` | Contains artist details |
| `content` | Stores music and other content details |
| `listening_history` | Records user listening activity |
| `search_queries` | Stores user search activity |
| `social_interactions` | Tracks artist-related interactions |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL | Data querying and analysis |
| SQLite | Relational database management |
| DB Browser for SQLite | Query execution and result inspection |
| GitHub | Project documentation and version control |

---

## 🧠 SQL Concepts Applied

This project demonstrates practical applications of:

- SELECT, WHERE and ORDER BY
- GROUP BY and aggregate functions
- INNER JOIN and LEFT JOIN
- Common Table Expressions (CTEs)
- Window Functions
- RANK()
- ROW_NUMBER()
- LAG()
- Subqueries
- Date and time functions
- COUNT(), AVG() and other aggregations

---

## 📊 Business Questions & Analysis

The project answers 10 business-oriented questions using SQL.

| No. | Business Question | SQL Concepts |
|---|---|---|
| 01 | Who are the top 10 artists based on followers? | ORDER BY, LIMIT |
| 02 | What are the 10 most-played content items? | JOIN, GROUP BY |
| 03 | How many listening activities belong to each genre? | JOIN, GROUP BY |
| 04 | Who are the top 10 most active users? | JOIN, COUNT |
| 05 | What is the monthly listening trend? | GROUP BY, Date Functions |
| 06 | Who are the top 3 artists on each platform? | CTE, RANK(), JOIN |
| 07 | How does monthly listening activity change compared to the previous month? | CTE, LAG() |
| 08 | What are the top 3 content items in each genre? | CTE, ROW_NUMBER(), JOIN |
| 09 | Which users have never listened to any content? | LEFT JOIN |
| 10 | What are the most popular search terms? | GROUP BY, AVG(), ORDER BY |

---

## 🔍 Key Insights

### 1. Artist Popularity

- Lena Jansen ranked first with **97,629 followers**.
- Rafael Kumar ranked second with **94,522 followers**.
- Hana Nakamura ranked third with **91,989 followers**.

### 2. Content Performance

- Several content items recorded 7 plays, making them the highest-played items in the analysed results.
- The results help identify content attracting more listening activity.

### 3. Genre-wise Listening Behaviour

| Genre | Listening Count |
|---|---:|
| Pop | 269 |
| Rock | 183 |
| Hip-Hop | 143 |
| Jazz | 78 |
| Classical | 54 |
| Podcast | 22 |

**Insight:** Pop recorded the highest listening activity, followed by Rock and Hip-Hop.

### 4. User Engagement

- The top 10 users recorded 10 listening activities each.
- User-level aggregation helped identify highly active listeners.

### 5. Monthly Listening Trends

- The analysis covered January 2020 to December 2022.
- The highest monthly listening count was 29.
- The lowest monthly listening count was 13.

### 6. Platform-wise Artist Rankings

Window functions were used to rank artists separately across App, Mobile, and Web platforms.

### 7. Month-over-Month Analysis

- February 2020 recorded an increase of 16 listening activities compared with the previous month.
- November 2021 recorded a decrease of 10.
- April 2022 recorded an increase of 12.

### 8. Genre-wise Content Rankings

ROW_NUMBER() was used to identify the top three content items within each genre.

### 9. Inactive Users

The LEFT JOIN query returned **0 rows**, indicating that every user in the analysed users table had at least one listening activity.

### 10. Search Behaviour

The most frequently searched term was **"artist"**, with 13 searches.

This analysis helps understand what users are searching for on the platform.

---

## 📈 Project Highlights

- Developed 10 SQL queries to answer business questions.
- Implemented multiple JOIN operations.
- Used 3 or more CTE-based analytical queries.
- Applied window functions for ranking and comparisons.
- Executed all queries using SQLite.
- Documented actual query outputs and findings.
- Explored user engagement, artist popularity, and content trends.

---

## 📂 Project Structure

```text
MUSIC-STREAMING-SQL-ANALYSIS/
│
├── music_streaming.db
│
├── SQL_Queries.sql
│
├── DS7_SQL_for_Data_Analysis_Music_Streaming.pdf
│
└── README.md
```

---

## 📄 Project Documentation

The detailed project report contains:

- 10 SQL business questions
- SQL queries and execution results
- Query explanations
- Analytical findings
- Key insights

**Documentation:** `DS7_SQL_for_Data_Analysis_Music_Streaming.pdf`

---

## 💡 Skills Demonstrated

`SQL` `SQLite` `Data Analysis` `Data Exploration` `CTEs` `Joins` `Window Functions` `Business Analysis` `Analytical Thinking`

---

## 👩‍💻 Author

**Prajitha Mary J**

Computer Science Engineering Student | Aspiring Data Analyst

[![GitHub](https://img.shields.io/badge/GitHub-PRAJITHAMARY-181717?style=for-the-badge&logo=github)](https://github.com/PRAJITHAMARY)

---

<div align="center">

### ✨ Turning Data Into Meaningful Insights ✨

*Every query tells a story. Every insight creates an opportunity.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,100:243B55&height=100&section=footer" width="100%" />

</div>








