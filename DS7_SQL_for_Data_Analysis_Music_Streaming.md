# DS-7: SQL for Data Analysis

## Music Streaming Behaviour Analytics

**Program:** Valentius Kryptix -- Data Science\
**Task:** DS-7 -- SQL for Data Analysis\
**Database:** SQLite\
**Dataset:** Music Streaming and Recommendation App (synthetic sample
dataset)

------------------------------------------------------------------------

## 1. Project Overview

This project uses SQL to explore a relational music-streaming dataset
and answer 10 business questions about artist popularity, listening
behaviour, genre performance, user activity, platform interactions, and
search trends.

The database was queried using **DB Browser for SQLite**. Every query
documented below was executed against the database, and the result sets
shown are the actual outputs captured from those executions.

> **Data note:** The supplied dataset is synthetic sample data. It is
> useful for realistic SQL analysis and practice, but it should not be
> described as genuine customer activity.

## 2. Database Overview

The SQLite database contains these tables:

-   `artists`
-   `content`
-   `listening_history`
-   `search_queries`
-   `social_interactions`
-   `users`
-   `sqlite_sequence` (SQLite internal sequence table)

The project uses relationships between users, listening history,
content, artists, and social interactions.

## 3. Business Questions, SQL Queries and Results

### Q1. Who are the top 10 artists by follower count?

**Business explanation:** This query identifies the 10 artists with the
highest follower counts.

``` sql
SELECT
    name,
    genre,
    followers_count
FROM artists
ORDER BY followers_count DESC
LIMIT 10;
```

**Actual result:**

  Artist            Genre         Followers
  ----------------- ----------- -----------
  Lena Jansen       pop               97629
  Rafael Kumar      rock              94522
  Hana Nakamura     hip-hop           91989
  Carlos Sousa      jazz              91492
  Leo Garcia        rock              87426
  Daniel Smith      jazz              85424
  Julia Schneider   rock              85171
  Deniz Evans       hip-hop           84245
  Karim Novak       rock              82556
  Yusuf Wang        classical         79843

### Q2. What are the 10 most-played content items?

**Business explanation:** This query counts listening-history records
for each content item and returns the 10 items with the highest play
counts.

``` sql
SELECT
    c.title,
    COUNT(l.id) AS total_plays
FROM listening_history l
JOIN content c
    ON l.content_id = c.id
GROUP BY c.id, c.title
ORDER BY total_plays DESC
LIMIT 10;
```

**Actual result:**

  Content title            Total plays
  ---------------------- -------------
  symphony                           7
  echo                               7
  lyric                              7
  track                              7
  note melody harmony                6
  harmony                            6
  rhythm chord                       6
  melody lyric session               6
  lyric                              6
  session podcast                    6

### Q3. Which genres receive the most listening activity?

**Business explanation:** This query joins listening history with
content and calculates the total number of plays for each genre.

``` sql
SELECT
    c.genre,
    COUNT(l.id) AS total_plays
FROM listening_history l
JOIN content c
    ON l.content_id = c.id
GROUP BY c.genre
ORDER BY total_plays DESC;
```

**Actual result:**

  Genre         Total plays
  ----------- -------------
  pop                   269
  rock                  183
  hip-hop               143
  jazz                   78
  classical              54
  podcast                22

### Q4. Who are the 10 most active users?

**Business explanation:** This query joins users with listening history
and identifies the 10 users with the highest number of listening
records.

``` sql
SELECT
    u.full_name,
    COUNT(l.id) AS total_plays
FROM listening_history l
JOIN users u
    ON l.user_id = u.id
GROUP BY u.id, u.full_name
ORDER BY total_plays DESC
LIMIT 10;
```

**Actual result:**

  User               Total plays
  ---------------- -------------
  Uma Vargas                  10
  Ines Fischer                10
  Ivan Flores                 10
  Chen Smith                  10
  Rafael Costa                10
  Tomas Almeida               10
  Ben Sato                    10
  Paula Nakamura              10
  Mila Diaz                   10
  Daniel Jansen               10

### Q5. How does listening activity change month by month?

**Business explanation:** This query groups listening records by
calendar month to show the monthly listening trend.

``` sql
SELECT
    strftime('%Y-%m', listened_at) AS listening_month,
    COUNT(*) AS total_plays
FROM listening_history
GROUP BY listening_month
ORDER BY listening_month;
```

**Actual result:**

  Month       Total plays
  --------- -------------
  2020-01              13
  2020-02              29
  2020-03              21
  2020-04              17
  2020-05              18
  2020-06              24
  2020-07              18
  2020-08              22
  2020-09              15
  2020-10              19
  2020-11              19
  2020-12              24
  2021-01              27
  2021-02              24
  2021-03              24
  2021-04              24
  2021-05              22
  2021-06              22
  2021-07              17
  2021-08              17
  2021-09              19
  2021-10              25
  2021-11              15
  2021-12              26
  2022-01              22
  2022-02              13
  2022-03              17
  2022-04              29
  2022-05              20
  2022-06              22
  2022-07              22
  2022-08              19
  2022-09              20
  2022-10              22
  2022-11              21
  2022-12              21

### Q6. Which artists receive the most interactions on each platform?

**Business explanation:** This query calculates artist interaction
totals by platform and ranks the top three artists within each platform.

``` sql
WITH artist_platform_interactions AS (
    SELECT
        si.interaction_platform,
        a.name AS artist_name,
        SUM(si.interaction_count) AS total_interactions
    FROM social_interactions si
    JOIN artists a
        ON si.artist_id = a.id
    GROUP BY
        si.interaction_platform,
        a.id,
        a.name
),
ranked_artists AS (
    SELECT
        interaction_platform,
        artist_name,
        total_interactions,
        RANK() OVER (
            PARTITION BY interaction_platform
            ORDER BY total_interactions DESC
        ) AS artist_rank
    FROM artist_platform_interactions
)
SELECT
    interaction_platform,
    artist_name,
    total_interactions,
    artist_rank
FROM ranked_artists
WHERE artist_rank <= 3
ORDER BY interaction_platform, artist_rank;
```

**Actual result:**

  Platform   Artist            Total interactions   Rank
  ---------- --------------- -------------------- ------
  app        Carla Schmidt                    335      1
  app        Carla Novak                      326      2
  app        Tariq Sousa                      302      3
  mobile     Sven Hoffmann                    142      1
  mobile     Priya Lee                        129      2
  mobile     Hana Chen                        116      3
  web        Uma Chen                         230      1
  web        Priya Lee                        199      2
  web        Mei Young                        192      3

### Q7. How does each month's listening activity compare with the previous month?

**Business explanation:** This query uses the `LAG()` window function to
compare each month's play count with the previous month's count and
calculate the difference.

``` sql
WITH monthly_listens AS (
    SELECT
        strftime('%Y-%m', listened_at) AS listening_month,
        COUNT(*) AS total_plays
    FROM listening_history
    GROUP BY listening_month
),
monthly_comparison AS (
    SELECT
        listening_month,
        total_plays,
        LAG(total_plays) OVER (
            ORDER BY listening_month
        ) AS previous_month_plays
    FROM monthly_listens
)
SELECT
    listening_month,
    total_plays,
    previous_month_plays,
    total_plays - previous_month_plays AS play_difference
FROM monthly_comparison
ORDER BY listening_month;
```

**Actual result:**

  Month       Total plays   Previous month plays   Difference
  --------- ------------- ---------------------- ------------
  2020-01              13                    ---          ---
  2020-02              29                     13           16
  2020-03              21                     29           -8
  2020-04              17                     21           -4
  2020-05              18                     17            1
  2020-06              24                     18            6
  2020-07              18                     24           -6
  2020-08              22                     18            4
  2020-09              15                     22           -7
  2020-10              19                     15            4
  2020-11              19                     19            0
  2020-12              24                     19            5
  2021-01              27                     24            3
  2021-02              24                     27           -3
  2021-03              24                     24            0
  2021-04              24                     24            0
  2021-05              22                     24           -2
  2021-06              22                     22            0
  2021-07              17                     22           -5
  2021-08              17                     17            0
  2021-09              19                     17            2
  2021-10              25                     19            6
  2021-11              15                     25          -10
  2021-12              26                     15           11
  2022-01              22                     26           -4
  2022-02              13                     22           -9
  2022-03              17                     13            4
  2022-04              29                     17           12
  2022-05              20                     29           -9
  2022-06              22                     20            2
  2022-07              22                     22            0
  2022-08              19                     22           -3
  2022-09              20                     19            1
  2022-10              22                     20            2
  2022-11              21                     22           -1
  2022-12              21                     21            0

### Q8. What are the top three most-played content items in each genre?

**Business explanation:** This query counts plays for each content item
and uses `ROW_NUMBER()` to return the top three items within every
genre.

``` sql
WITH content_plays AS (
    SELECT
        c.genre,
        c.title,
        COUNT(l.id) AS total_plays
    FROM content c
    JOIN listening_history l
        ON c.id = l.content_id
    GROUP BY c.genre, c.id, c.title
),
ranked_content AS (
    SELECT
        genre,
        title,
        total_plays,
        ROW_NUMBER() OVER (
            PARTITION BY genre
            ORDER BY total_plays DESC
        ) AS content_rank
    FROM content_plays
)
SELECT
    genre,
    title,
    total_plays,
    content_rank
FROM ranked_content
WHERE content_rank <= 3
ORDER BY genre, content_rank;
```

**Actual result:**

  Genre       Content title            Total plays   Rank
  ----------- ---------------------- ------------- ------
  classical   note session single                6      1
  classical   track                              5      2
  classical   symphony beat jam                  4      3
  hip-hop     echo                               7      1
  hip-hop     lyric                              7      2
  hip-hop     session podcast                    6      3
  jazz        melody single groove               5      1
  jazz        album lyric beat                   4      2
  jazz        melody                             4      3
  podcast     track jam                          5      1
  podcast     tune note lyric                    4      2
  podcast     chord echo                         3      3
  pop         harmony                            6      1
  pop         rhythm chord                       6      2
  pop         melody lyric session               6      3
  rock        symphony                           7      1
  rock        track                              7      2
  rock        note melody harmony                6      3

### Q9. Which registered users have never listened to any content?

**Business explanation:** This query uses a `LEFT JOIN` to find
registered users without a matching listening-history record.

``` sql
SELECT
    u.id,
    u.full_name
FROM users u
LEFT JOIN listening_history l
    ON u.id = l.user_id
WHERE l.id IS NULL
ORDER BY u.full_name;
```

**Actual result:**

``` text
Execution finished without errors.
Result: 0 rows returned.
```

**Interpretation:** No users without listening activity were returned by
this query.

### Q10. Which search terms are used most frequently?

**Business explanation:** This query identifies the 10 most frequently
searched terms and calculates the average number of results returned for
each term.

``` sql
SELECT
    query,
    COUNT(*) AS search_frequency,
    AVG(result_count) AS average_results
FROM search_queries
GROUP BY query
ORDER BY search_frequency DESC, query ASC
LIMIT 10;
```

**Actual result:**

  Search term     Search frequency    Average results
  ------------- ------------------ ------------------
  artist                        13   46.4615384615385
  new                           12   52.3333333333333
  chart                         11   49.9090909090909
  favorite                       8             48.125
  podcast                        8             49.375
  popular                        8             49.125
  soundtrack                     8             50.125
  download                       7   57.4285714285714
  hit                            7   51.7142857142857
  latest                         7   48.2857142857143

## 4. Key Findings

1.  **Artist popularity:** Lena Jansen leads the artist follower ranking
    with 97,629 followers.
2.  **Genre performance:** Pop has the highest listening count (269),
    followed by rock (183) and hip-hop (143).
3.  **Monthly listening:** The highest monthly count is 29 plays,
    recorded in February 2020 and April 2022.
4.  **Platform interactions:** Carla Schmidt ranks first on the app
    platform with 335 interactions.
5.  **Search behaviour:** `artist` is the most frequently searched term,
    appearing 13 times.
6.  **User activity:** The top 10 users in the returned ranking each
    have 10 listening records.
7.  **Inactive users:** The inactive-user query returned zero rows.

## 5. SQL Concepts Demonstrated

-   Filtering and sorting with `ORDER BY` and `LIMIT`
-   Aggregations with `COUNT()`, `SUM()`, and `AVG()`
-   Grouping with `GROUP BY`
-   Multi-table joins using `JOIN` and `LEFT JOIN`
-   Common Table Expressions using `WITH`
-   Ranking with `RANK()` and `ROW_NUMBER()`
-   Period-over-period analysis with `LAG()`
-   Date formatting and monthly grouping with SQLite `strftime()`

## 6. Conclusion

This project demonstrates how SQL can be used to answer practical
business questions from a relational music-streaming dataset. It applies
joins, aggregations, CTEs, and window functions to examine artist
popularity, content performance, listening trends, user engagement,
platform interactions, and search behaviour.

All 10 documented queries were executed successfully in DB Browser for
SQLite, and their captured outputs are included above.

------------------------------------------------------------------------

**Declaration:** AI assistance was used during the development and
documentation process. I have reviewed the queries and will ensure that
I can explain and defend the SQL logic and results.
