# Mock interviews: Data Analyst co-op

Two practice interviews for a first co-op. The questions are new, not repeats from the [Python](python-interview-prep.md) and [SQL](sql-interview-prep.md) guides. They are based on skills in the [job postings](toronto-coop-jobs-first-second-year.md) and common intern-level interviews, not leaked questions.

| | Mock 1 | Mock 2 |
|---|---|---|
| Level | Standard | Harder |
| Length | 45 minutes | 45 minutes |
| Focus | Joins, cleaning data, a business case | Conversion rates, duplicates, an A/B test |

## How to run it

- **With a friend:** they read the questions and follow-ups; you answer out loud.
- **Alone:** set a timer, record yourself and open each answer only after you finish.
- **With Claude:** paste the prompt at the [end of this file](#practise-with-claude).

Do Mock 1, fix your weak spots, then do Mock 2 a few days later. Real interviews vary: some have no live coding at all.

---

# Mock 1: Standard

You are interviewing at a coffee chain with stores across Ontario.

## 1. Warm-up (5 min)

**Q1. Tell me about yourself.**

<details><summary>What a good answer does</summary>

About 60–90 seconds: **present, past, future**.

> "I'm a [year] [program] student at [school]. I got interested in data when [class or project], where I [what you did and found]. I'd like this co-op because [something specific about this team]."

Weak answers recite the resume or run past two minutes.

</details>

**Q2. Tell me about a project where you used data.**

*Follow-ups: What was the hardest part? What would you do differently?*

<details><summary>What a good answer does</summary>

Use **STAR**: Situation, Task, Action, Result. Spend most of the time on *your* actions.

- Says what question you were answering, not only which tools you used
- Mentions one data problem and how you handled it
- Ends with a result or lesson, using a number if you have a true one

No work experience? A class assignment or personal project is fine. Never invent one: follow-up questions expose it quickly.

</details>

## 2. Quick concepts (5 min)

Aim for 20–30 seconds each.

1. What is the difference between `WHERE` and `HAVING`?
2. When would you use a median instead of a mean?
3. Which chart would you use for a trend over time? For comparing stores?
4. What is the difference between a metric and a dimension?

<details><summary>Answers</summary>

1. `WHERE` filters rows before grouping; `HAVING` filters groups after.
2. When outliers pull the mean away from a typical value, such as with salaries.
3. A line chart for a trend; a sorted bar chart to compare stores. Avoid a pie chart with many slices.
4. A metric is a number you measure, such as revenue. A dimension is how you split it, such as region or month.

</details>

## 3. Live SQL (15 min)

```sql
CREATE TABLE stores (id INTEGER PRIMARY KEY, name TEXT, city TEXT);
CREATE TABLE sales (
  id INTEGER PRIMARY KEY, store_id INTEGER, sale_date TEXT,
  product TEXT, qty INTEGER, price REAL
);
INSERT INTO stores VALUES
  (1, 'King', 'Toronto'), (2, 'Queen', 'Toronto'),
  (3, 'Rideau', 'Ottawa'), (4, 'Barton', 'Hamilton');
INSERT INTO sales VALUES
  (1, 1, '2027-01-10', 'latte', 10, 5),
  (2, 1, '2027-01-15', 'tea',    5, 3),
  (3, 2, '2027-01-20', 'latte',  4, 5),
  (4, 3, '2027-01-25', 'tea',   10, 3),
  (5, 1, '2027-02-05', 'latte',  6, 5),
  (6, 2, '2027-02-11', 'latte', 12, 5),
  (7, 3, '2027-02-12', 'tea',    4, NULL);
```

**Before writing:** what would you ask about this data?

<details><summary>Good questions to ask</summary>

- Is revenue `qty * price`, or are there discounts and refunds?
- Why is one price missing? Unknown, or free?
- Barton has no sales. Is it new, closed, or is data missing?

</details>

**Task A.** Show revenue for every store, highest first, including stores with no sales.

<details><summary>Answer</summary>

```sql
SELECT s.name,
       COALESCE(SUM(x.qty * x.price), 0) AS revenue
FROM stores s
LEFT JOIN sales x ON x.store_id = s.id
GROUP BY s.id, s.name
ORDER BY revenue DESC;
```

| name | revenue |
| --- | --- |
| King | 95 |
| Queen | 80 |
| Rideau | 30 |
| Barton | 0 |

**Strong candidates add:** "Rideau's 30 is too low, because sale 7 has no price and `SUM` skipped it. I would report that."

</details>

**Task B.** Which stores had higher revenue in February than in January?

<details><summary>Answer</summary>

```sql
WITH monthly AS (
  SELECT store_id,
         SUM(CASE WHEN sale_date <  '2027-02-01' THEN qty * price ELSE 0 END) AS jan,
         SUM(CASE WHEN sale_date >= '2027-02-01' THEN qty * price ELSE 0 END) AS feb
  FROM sales
  GROUP BY store_id
)
SELECT s.name, m.jan, m.feb
FROM monthly m
JOIN stores s ON s.id = m.store_id
WHERE m.feb > m.jan;
```

| name | jan | feb |
| --- | --- | --- |
| Queen | 20 | 60 |

This works because the data covers only January and February. With more data, add date limits. Rideau cannot be judged fairly while its February price is missing.

</details>

**Task C (follow-up).** What is each city's share of total revenue?

<details><summary>Answer</summary>

```sql
SELECT s.city,
       ROUND(100.0 * SUM(x.qty * x.price)
             / SUM(SUM(x.qty * x.price)) OVER (), 1) AS pct
FROM sales x
JOIN stores s ON s.id = x.store_id
GROUP BY s.city
ORDER BY pct DESC;
```

| city | pct |
| --- | --- |
| Toronto | 85.4 |
| Ottawa | 14.6 |

The inner `SUM` totals each city. The outer `SUM(...) OVER ()` adds up all cities. A subquery for the total is also fine.

</details>

## 4. Live Python (10 min)

**Task.** This survey data is messy. Return the average rating per store. Valid ratings are 1 to 5. Say how many rows you rejected.

```python
survey = [
    ("King", "5"), ("king ", "4"), ("Queen", "N/A"),
    ("Queen", "3"), ("Queen", "11"), ("Rideau", ""),
]
```

<details><summary>Answer</summary>

```python
def average_ratings(rows):
    ratings, rejected = {}, 0
    for store, raw in rows:
        try:
            value = int(raw)
        except ValueError:
            rejected += 1
            continue
        if not 1 <= value <= 5:
            rejected += 1
            continue
        ratings.setdefault(store.strip().title(), []).append(value)
    averages = {s: sum(v) / len(v) for s, v in ratings.items()}
    return averages, rejected

print(average_ratings(survey))  # ({'King': 4.5, 'Queen': 3.0}, 3)
```

**Strong candidates add:**
- Rideau has no valid ratings, so it is missing from the result. That should be reported.
- Averages from 1 or 2 answers are weak evidence, so show the number of responses too.

</details>

## 5. Business case (8 min)

**"Revenue at our Toronto stores fell 15% last month. How would you investigate?"**

*Follow-up: You find that only lattes fell. What next?*

<details><summary>What a good answer does</summary>

1. **Clarify:** compared with what? Last month or last year? All Toronto stores?
2. **Check the data:** missing days, late uploads, a changed definition.
3. **Break it down:** revenue = customers × average spend. Which one fell?
4. **Split it:** by store, product, weekday and time of day.
5. **Consider causes:** price change, a broken machine, a competitor, weather, fewer days in the month.
6. **Recommend:** give the finding, how sure you are and the next step.

**Follow-up:** check latte price, stock and machine problems, and whether customers switched to another drink. Compare with Ottawa to see if it is only local.

**Common mistake:** jumping to one cause before checking the data.

</details>

## 6. Your questions (2 min)

- "What does a typical first month look like for a co-op student?"
- "Which tools does the team use most?"
- "What did a previous student do that really helped the team?"

---

# Mock 2: Harder

You are interviewing at a mobile app company. Expect more follow-ups and less help.

## 1. Behavioural (8 min)

**Q1. Tell me about a time you made a mistake in your work.**

**Q2. You have two deadlines on the same day. What do you do?**

**Q3. How do you explain a technical result to someone non-technical?**

<details><summary>What good answers do</summary>

**Q1:** Pick a real but recoverable mistake. Say what happened, how you fixed it and what you do differently now. "I'm a perfectionist" is not an answer.

**Q2:** Ask about impact and how firm each date is, estimate the work, and tell people **early** if something will slip.

**Q3:** Start with the conclusion, use one number and one chart, avoid jargon and check they understood. Example: "About 1 in 4 people who came from ads bought something."

</details>

## 2. Live SQL (15 min)

```sql
CREATE TABLE users (id INTEGER PRIMARY KEY, signup_date TEXT, channel TEXT);
CREATE TABLE purchases (user_id INTEGER, purchase_date TEXT, amount REAL);
INSERT INTO users VALUES
  (1, '2027-01-01', 'ad'),     (2, '2027-01-02', 'ad'),
  (3, '2027-01-03', 'ad'),     (4, '2027-01-03', 'friend'),
  (5, '2027-01-04', 'friend'), (6, '2027-01-05', 'ad');
INSERT INTO purchases VALUES
  (1, '2027-01-03', 20), (1, '2027-01-04', 10),
  (4, '2027-01-20', 15), (5, '2027-01-05', 30);
```

**Task A.** For each channel, what percentage of users ever bought something?

<details><summary>Answer</summary>

```sql
SELECT u.channel,
       COUNT(DISTINCT u.id) AS users,
       COUNT(DISTINCT p.user_id) AS buyers,
       ROUND(100.0 * COUNT(DISTINCT p.user_id) / COUNT(DISTINCT u.id), 1) AS pct
FROM users u
LEFT JOIN purchases p ON p.user_id = u.id
GROUP BY u.channel
ORDER BY pct DESC;
```

| channel | users | buyers | pct |
| --- | --- | --- | --- |
| friend | 2 | 2 | 100 |
| ad | 4 | 1 | 25 |

**The trap:** user 1 bought twice, so the join gives them two rows. Without `DISTINCT` you would get 2 buyers out of 5 users for ads.

</details>

**Task B.** Now count only purchases within 7 days of signing up.

<details><summary>Answer</summary>

```sql
SELECT u.channel,
       ROUND(100.0 * COUNT(DISTINCT p.user_id) / COUNT(DISTINCT u.id), 1) AS pct_7_day
FROM users u
LEFT JOIN purchases p
       ON p.user_id = u.id
      AND julianday(p.purchase_date) - julianday(u.signup_date) BETWEEN 0 AND 7
GROUP BY u.channel
ORDER BY pct_7_day DESC;
```

| channel | pct_7_day |
| --- | --- |
| friend | 50 |
| ad | 25 |

The date rule belongs in `ON`. In `WHERE`, it would remove users who never bought, and every channel would look like 100%.

`julianday` is SQLite. In PostgreSQL, subtract the dates directly.

</details>

**Task C.** "So the friend channel is better. Should we move the whole ad budget there?"

<details><summary>What a good answer does</summary>

- "Not from this data: friend has only **2 users**."
- Look at more users, the cost per buyer and how much each buyer spends over time.
- Friend invites may not grow just because we spend more.
- People invited by friends may already be more interested. That is not proof the channel *causes* purchases.
- Suggest a small test before moving everything.

</details>

## 3. Live pandas (10 min)

**Task.** Each user may have several records. Keep only the latest one per user, then count users per plan.

```python
import pandas as pd

records = pd.DataFrame({
    "user_id": [1, 1, 2, 3, 3],
    "updated": ["2027-01-05", "2027-01-20", "2027-01-08", "2027-02-01", "2027-01-15"],
    "plan": ["free", "pro", "free", "pro", "free"],
})
```

*Follow-ups: What if two records have the same date? How would you do this in SQL?*

<details><summary>Answer</summary>

```python
records["updated"] = pd.to_datetime(records["updated"])
latest = (
    records.sort_values("updated")
           .drop_duplicates("user_id", keep="last")
)
print(latest.sort_values("user_id")["plan"].tolist())   # ['pro', 'free', 'pro']
print(latest["plan"].value_counts().to_dict())          # {'pro': 2, 'free': 1}
```

**The trap:** user 3's rows are out of order, so keeping the last row without sorting gives the wrong plan.

**Same date:** the choice would be random unless you add a tie-breaker, such as a record ID. **In SQL:** `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY updated DESC)`, then keep row 1.

</details>

## 4. Statistics and experiments (7 min)

1. We tested a new button. Version A: 50 of 1,000 people clicked. Version B: 60 of 1,000. Is B better?
2. What does a p-value of 0.03 mean?
3. We looked at the results every day and stopped as soon as B was winning. Any problem?

<details><summary>Answers</summary>

**1.** B's rate is 6% against 5%, but we cannot be confident yet. A quick check:

```python
from math import sqrt, erf

a, b, n = 50, 60, 1000
pooled = (a + b) / (2 * n)
z = (b / n - a / n) / sqrt(pooled * (1 - pooled) * 2 / n)
p_value = 2 * (1 - 0.5 * (1 + erf(z / sqrt(2))))
print(round(z, 2), round(p_value, 2))  # 0.98 0.33
```

A gap this large could easily be chance. Get more data. You are not expected to do this by heart; saying "I'd run a significance test" is fine.

**2.** If there were really no difference, we would see a result at least this extreme about 3% of the time. It does **not** mean there is a 97% chance B is better.

**3.** Yes. Checking repeatedly and stopping on a win raises the chance of a false result. Decide the sample size first.

</details>

## 5. Dashboard question (5 min)

**"The head of marketing wants a dashboard. Where do you start?"**

<details><summary>What a good answer does</summary>

1. Ask what decision it supports, who uses it and how often.
2. Agree on 3–5 metrics and write down exactly how each is defined.
3. Sketch it and get feedback before building.
4. Put key numbers at the top, trends in the middle, details below.
5. Check totals against a trusted source, and show when the data was last updated.

**Common mistake:** starting with chart types or tools.

</details>

---

# Score yourself

Score each area 1 to 4 after each mock.

| Area | 1–2: keep practising | 3–4: ready |
|---|---|---|
| **Clarifying** | Starts right away | Asks about definitions, NULLs, duplicates |
| **SQL** | Needs hints for joins or groups | Correct, and explains why |
| **Python** | Stops at messy data | Handles bad rows and reports them |
| **Business sense** | Gives only numbers | Says what they mean and what to do |
| **Communication** | Long silences | Thinks out loud, clear and short |

| Total out of 20 | Next step |
|---|---|
| Under 12 | Go back to the guides for your two lowest areas |
| 12–15 | Redo the questions you missed, then try Mock 2 |
| 16 or more | Practise with a real person, under time |

These cut-offs are a study aid, not a real hiring standard.

**If your weak spot is…**

| Weak spot | Review |
|---|---|
| Joins and totals | SQL guide, deep dive B and C |
| Window functions | SQL guide, Part 2 |
| Messy data | Python guide, Part 3 |
| Behavioural answers | Write 4 STAR stories: a project, a mistake, teamwork, learning something fast |

---

# Practise with Claude

Attach this file and paste:

> Act as the interviewer for Mock 1 in this file. Ask one question at a time and wait for my answer. Do not show me the answers. Use the follow-ups, and give a small hint only if I ask. At the end, score me with the table in the file and tell me the two things to improve first.

Next: [Software Engineer Intern mock](mock-interview-software-engineer-intern.md)
