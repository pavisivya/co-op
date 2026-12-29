# SQL interview prep: first co-op

For **data analyst** and **software intern** roles. SQL was named in 5 of the 17 postings reviewed in [the jobs file](toronto-coop-jobs-first-second-year.md), including Deloitte Analytic Insights and Autodesk.

The topics come from those postings plus common intern-level questions. They are not leaked questions from any company.

**How to use this:** set up the practice database, write each query before looking at the answer, then run it and compare.

## What to focus on

| Topic | Data analyst | Software intern |
|---|---|---|
| SELECT, WHERE, ORDER BY | Must know | Must know |
| JOINs | Must know | Must know |
| GROUP BY, HAVING | Must know | Must know |
| NULL handling, CASE | Must know | Good to know |
| NULL and JOIN traps | Must know | Must know |
| CTEs and window functions | Must know | Good to know |
| Table design, keys, indexes | Basic | Must know |
| Transactions, SQL injection | Basic | Must know |

---

## Practice database

Everything here runs in SQLite, which is free. Paste the setup into [DB Browser for SQLite](https://sqlitebrowser.org/), or run `sqlite3 practice.db` in a terminal and paste it there.

```sql
CREATE TABLE customers (
  id   INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  city TEXT
);
CREATE TABLE orders (
  id          INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(id),
  order_date  TEXT NOT NULL,
  amount      REAL
);

INSERT INTO customers VALUES
  (1, 'Ana', 'Toronto'),
  (2, 'Ben', 'Ottawa'),
  (3, 'Cy',  'Toronto'),
  (4, 'Dee', NULL);

INSERT INTO orders VALUES
  (101, 1, '2027-01-05', 50),
  (102, 1, '2027-01-20', 70),
  (103, 2, '2027-01-22', 20),
  (104, 2, '2027-02-03', NULL),
  (105, 3, '2027-02-10', 90),
  (106, 1, '2027-02-15', 30);
```

Note the traps: Dee has no orders and no city, and order 104 has no amount.

---

## Part 1: Core SQL (both roles)

### The order SQL runs in

You write `SELECT` first, but it logically runs in this order:

`FROM/JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`

This is why `WHERE` cannot use `SUM(...)`: the groups do not exist yet.

### Q1. Orders over $40, largest first

```sql
SELECT id, amount
FROM orders
WHERE amount > 40
ORDER BY amount DESC;
```

| id | amount |
| --- | --- |
| 105 | 90 |
| 102 | 70 |
| 101 | 50 |

### Q2. How many orders, and how many have an amount?

```sql
SELECT COUNT(*) AS all_orders,
       COUNT(amount) AS with_amount,
       COUNT(DISTINCT customer_id) AS buyers
FROM orders;
```

| all_orders | with_amount | buyers |
| --- | --- | --- |
| 6 | 5 | 3 |

**Say:** "`COUNT(*)` counts rows. `COUNT(column)` skips NULLs."

### Q3. Find customers with no city

```sql
SELECT name
FROM customers
WHERE city IS NULL;
```

| name |
| --- |
| Dee |

**Trap:** `city = NULL` returns nothing, because NULL means "unknown". Also, `city <> 'Toronto'` leaves Dee out.

### JOINs

| Join | Keeps |
|---|---|
| `INNER JOIN` | Only rows that match in both tables |
| `LEFT JOIN` | All rows from the left table, with NULL where nothing matches |
| `FULL OUTER JOIN` | All rows from both tables |

### Q4. Total spent by every customer, including those with no orders

```sql
SELECT c.name,
       COUNT(o.id) AS orders,
       COALESCE(SUM(o.amount), 0) AS total
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY total DESC;
```

| name | orders | total |
| --- | --- | --- |
| Ana | 3 | 150 |
| Cy | 1 | 90 |
| Ben | 2 | 20 |
| Dee | 0 | 0 |

**Say:** "I need a LEFT JOIN to keep Dee. I count `o.id`, because `COUNT(*)` would give Dee 1. `COALESCE` turns NULL into 0."

### Q5. Customers who never ordered

```sql
SELECT c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.id IS NULL;
```

| name |
| --- |
| Dee |

### Q6. Customers with more than one order

```sql
SELECT c.name, COUNT(*) AS orders
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
HAVING COUNT(*) > 1
ORDER BY orders DESC;
```

| name | orders |
| --- | --- |
| Ana | 3 |
| Ben | 2 |

**Say:** "`WHERE` filters rows before grouping. `HAVING` filters groups after."

---

## SQL deep dive: the language itself

Interviewers use these questions to see whether you understand SQL or only memorized queries. Add two more tables:

```sql
CREATE TABLE employees (
  id INTEGER PRIMARY KEY, name TEXT, manager_id INTEGER, dept TEXT, salary INTEGER
);
INSERT INTO employees VALUES
  (1, 'Mia',  NULL, 'Eng',  120),
  (2, 'Noah', 1,    'Eng',  90),
  (3, 'Oli',  1,    'Data', 90),
  (4, 'Pia',  3,    'Data', 100);

CREATE TABLE payments (order_id INTEGER, paid REAL);
INSERT INTO payments VALUES (101, 25), (101, 25), (102, 70);
```

Order 101 was paid in two parts. That matters below.

### A. Types and constraints

| Data | Use | Why |
|---|---|---|
| Money | `DECIMAL(10,2)` | `FLOAT` is not exact |
| Whole numbers, IDs | `INTEGER` / `BIGINT` | `BIGINT` for very large tables |
| Short text | `VARCHAR(n)` or `TEXT` | |
| Phone or postal code | Text | Keeps leading zeros and `+` |
| Dates | `DATE` / `TIMESTAMP` | Sorts and calculates correctly; store times in UTC |
| Yes/no | `BOOLEAN` | |

SQLite is unusually relaxed about types: by default it lets you store text in an `INTEGER` column. PostgreSQL would reject it.

| Constraint | Rule |
|---|---|
| `PRIMARY KEY` | Unique and identifies the row |
| `FOREIGN KEY` | Must match a row in another table |
| `UNIQUE` | No repeated values |
| `NOT NULL` | Must have a value |
| `CHECK (amount >= 0)` | Must pass a test |
| `DEFAULT` | Value used when none is given |

**PRIMARY KEY or UNIQUE?** A table has one primary key, and it should never be NULL. It can have many `UNIQUE` columns, and most databases allow NULLs in them.

### B. NULL: the biggest source of trick questions

NULL means "unknown", so comparing with it gives *unknown*, not true or false.

```sql
SELECT NULL = NULL  AS equals,
       NULL IS NULL AS is_null,
       NULL + 5     AS plus_five,
       COALESCE(NULL, 'backup') AS fallback;
```

| equals | is_null | plus_five | fallback |
| --- | --- | --- | --- |
| NULL | 1 | NULL | backup |

(SQLite shows true as `1`.)

**Trick 1: `NOT IN` with a NULL returns nothing.** Who is not a manager?

```sql
SELECT name FROM employees
WHERE id NOT IN (SELECT manager_id FROM employees);
```

*(no rows)*

Mia's `manager_id` is NULL, so SQL can never be sure an ID is "not in" the list. Use `NOT EXISTS`:

```sql
SELECT e.name
FROM employees e
WHERE NOT EXISTS (
  SELECT 1 FROM employees r WHERE r.manager_id = e.id
)
ORDER BY e.name;
```

| name |
| --- |
| Noah |
| Pia |

**Trick 2: `AVG` ignores NULL.** Are missing amounts "unknown" or "zero"? Ask, because the answer changes.

```sql
SELECT AVG(amount) AS ignores_null,
       ROUND(AVG(COALESCE(amount, 0)), 1) AS counts_as_zero
FROM orders;
```

| ignores_null | counts_as_zero |
| --- | --- |
| 52 | 43.3 |

### C. JOIN trick questions

**Trick 3: a `WHERE` filter can cancel your LEFT JOIN.** Show every customer with their February orders.

```sql
SELECT c.name, o.id AS order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.order_date >= '2027-02-01'
ORDER BY c.name;
```

| name | order_id |
| --- | --- |
| Ana | 106 |
| Ben | 104 |
| Cy | 105 |

Dee disappeared, because her `order_date` is NULL. Put the condition in `ON`:

```sql
SELECT c.name, o.id AS order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
                  AND o.order_date >= '2027-02-01'
ORDER BY c.name;
```

| name | order_id |
| --- | --- |
| Ana | 106 |
| Ben | 104 |
| Cy | 105 |
| Dee | NULL |

**Trick 4: a join can double your totals.** Orders 101 and 102 are worth 50 + 70 = 120.

```sql
SELECT SUM(o.amount) AS wrong_total
FROM orders o
JOIN payments p ON p.order_id = o.id;
```

| wrong_total |
| --- |
| 170 |

Order 101 matched two payments, so it was counted twice. Summarize payments first:

```sql
WITH paid AS (
  SELECT order_id, SUM(paid) AS paid
  FROM payments
  GROUP BY order_id
)
SELECT SUM(o.amount) AS order_total, SUM(p.paid) AS paid_total
FROM orders o
JOIN paid p ON p.order_id = o.id;
```

| order_total | paid_total |
| --- | --- |
| 120 | 120 |

`SUM(DISTINCT amount)` is not a safe fix: two real orders can have the same amount.

**Self join.** Who earns more than their manager?

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
JOIN employees m ON m.id = e.manager_id
WHERE e.salary > m.salary;
```

| employee | manager |
| --- | --- |
| Pia | Oli |

**How many rows does a join return?** Table A has 3 rows, B has 4. A `CROSS JOIN` returns 12. An `INNER JOIN` can return anything from 0 to 12, because it depends on the matches.

### D. More trick questions

**Trick 5: whole-number division**

```sql
SELECT 1 / 2 AS whole, 1.0 / 2 AS decimal;
```

| whole | decimal |
| --- | --- |
| 0 | 0.5 |

SQLite, PostgreSQL and SQL Server do this. MySQL returns 0.5.

**Trick 6: `UNION` or `UNION ALL`?** `UNION` removes duplicates, which takes extra work. Use `UNION ALL` unless you need that.

```sql
SELECT 'UNION' AS type, COUNT(*) AS n_rows
FROM (SELECT dept FROM employees UNION SELECT dept FROM employees)
UNION ALL
SELECT 'UNION ALL', COUNT(*)
FROM (SELECT dept FROM employees UNION ALL SELECT dept FROM employees);
```

| type | n_rows |
| --- | --- |
| UNION | 2 |
| UNION ALL | 8 |

**Trick 7: ties in a running total.** Two people earn 90. By default, tied rows are added together.

```sql
SELECT name, salary,
       SUM(salary) OVER (ORDER BY salary) AS default_total,
       SUM(salary) OVER (ORDER BY salary, id
                         ROWS UNBOUNDED PRECEDING) AS row_by_row
FROM employees
ORDER BY salary, id;
```

| name | salary | default_total | row_by_row |
| --- | --- | --- | --- |
| Noah | 90 | 180 | 90 |
| Oli | 90 | 180 | 180 |
| Pia | 100 | 280 | 280 |
| Mia | 120 | 400 | 400 |

**Trick 8: quick answers**

| Question | Answer |
|---|---|
| Is row order guaranteed without `ORDER BY`? | No, never |
| Does `BETWEEN 1 AND 5` include 1 and 5? | Yes, both |
| Why is `BETWEEN '2027-01-01' AND '2027-01-31'` risky with times? | It misses most of Jan 31. Use `>= '2027-01-01' AND < '2027-02-01'` |
| Can `WHERE` use a column alias from `SELECT`? | Not in standard SQL, because `WHERE` runs first |
| Can you put a window function in `WHERE`? | No. Use a CTE, then filter |
| `COUNT(1)` or `COUNT(*)`? | Same result, and normally the same speed |
| What does `SUM` return for zero rows? | NULL, not 0. `COUNT` returns 0 |

### E. Subquery, CTE, temp table or view?

| Tool | Use it for |
|---|---|
| Subquery | One small step |
| CTE (`WITH`) | Making a multi-step query readable |
| Temp table | Reusing a large result several times in a session |
| View | A saved query others can use; a normal view stores no data |

**Correlated subquery:** it refers to the outer row. Who earns more than their department's average?

```sql
SELECT e.name, e.dept, e.salary
FROM employees e
WHERE e.salary > (
  SELECT AVG(x.salary) FROM employees x WHERE x.dept = e.dept
)
ORDER BY e.name;
```

| name | dept | salary |
| --- | --- | --- |
| Mia | Eng | 120 |
| Pia | Data | 100 |

### F. Errors and safe changes: best practices

| Do | Why |
|---|---|
| Run the `WHERE` as a `SELECT` first | See exactly which rows will change |
| Use a transaction for `UPDATE` / `DELETE` | You can `ROLLBACK` a mistake |
| Check the number of affected rows | 0 or 10,000 may mean a bug |
| Let constraints protect the data | Checking first and then inserting can race with another user |
| Use placeholders for values | Prevents SQL injection |
| List columns in `INSERT` and avoid `SELECT *` | Table changes do not break your code |

**The classic mistake:** `DELETE FROM orders;` without a `WHERE` deletes every row.

**Handling errors from application code.** Undo everything if any step fails:

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("""CREATE TABLE accounts (
    name TEXT PRIMARY KEY,
    balance INTEGER CHECK (balance >= 0))""")
db.execute("INSERT INTO accounts VALUES ('Ana', 50), ('Ben', 0)")
db.commit()

try:
    with db:  # commits on success, rolls back on error
        db.execute("UPDATE accounts SET balance = balance + 80 WHERE name = 'Ben'")
        db.execute("UPDATE accounts SET balance = balance - 80 WHERE name = 'Ana'")
except sqlite3.IntegrityError as error:
    print("Rolled back:", error)  # Rolled back: CHECK constraint failed: balance >= 0

print(db.execute("SELECT * FROM accounts").fetchall())  # [('Ana', 50), ('Ben', 0)]
```

Ben's money was undone too.

**Upsert: insert, or update if it already exists.** This is PostgreSQL and SQLite syntax.

```sql
CREATE TABLE stock (item TEXT PRIMARY KEY, qty INTEGER);
INSERT INTO stock VALUES ('pen', 5);
INSERT INTO stock VALUES ('pen', 3)
  ON CONFLICT (item) DO UPDATE SET qty = qty + excluded.qty;
```

`pen` now has a quantity of 8, with no duplicate-key error.

---

## Part 2: Data analyst

### Q7. Orders and sales by month

```sql
SELECT strftime('%Y-%m', order_date) AS month,
       COUNT(*) AS orders,
       SUM(amount) AS sales
FROM orders
GROUP BY month
ORDER BY month;
```

| month | orders | sales |
| --- | --- | --- |
| 2027-01 | 3 | 140 |
| 2027-02 | 3 | 120 |

`strftime` is SQLite only. PostgreSQL uses `DATE_TRUNC('month', order_date)`. Ask which database they use.

### Q8. Label orders by size

```sql
SELECT id,
       CASE
         WHEN amount IS NULL THEN 'missing'
         WHEN amount >= 70 THEN 'large'
         ELSE 'small'
       END AS size
FROM orders
ORDER BY id;
```

| id | size |
| --- | --- |
| 101 | small |
| 102 | large |
| 103 | small |
| 104 | missing |
| 105 | large |
| 106 | small |

**Trap:** without the first line, the missing amount would be labelled "small".

### Q9. Each customer's largest order (window function)

```sql
WITH ranked AS (
  SELECT customer_id, id, amount,
         ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY amount DESC
         ) AS rn
  FROM orders
  WHERE amount IS NOT NULL
)
SELECT c.name, r.id AS order_id, r.amount
FROM ranked r
JOIN customers c ON c.id = r.customer_id
WHERE r.rn = 1
ORDER BY c.name;
```

| name | order_id | amount |
| --- | --- | --- |
| Ana | 102 | 70 |
| Ben | 103 | 20 |
| Cy | 105 | 90 |

**Say:** "`GROUP BY` collapses rows. A window function keeps every row and adds a calculation. `PARTITION BY` restarts the ranking for each customer. The `WITH` part is a CTE, a named temporary result."

| Values | 90 | 70 | 70 | 50 |
|---|---|---|---|---|
| `ROW_NUMBER` | 1 | 2 | 3 | 4 |
| `RANK` | 1 | 2 | 2 | 4 |
| `DENSE_RANK` | 1 | 2 | 2 | 3 |

### Q10. Running total of sales

```sql
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders
WHERE amount IS NOT NULL
ORDER BY order_date;
```

| order_date | amount | running_total |
| --- | --- | --- |
| 2027-01-05 | 50 | 50 |
| 2027-01-20 | 70 | 120 |
| 2027-01-22 | 20 | 140 |
| 2027-02-10 | 90 | 230 |
| 2027-02-15 | 30 | 260 |

### Q11. Month-over-month change

```sql
WITH monthly AS (
  SELECT strftime('%Y-%m', order_date) AS month,
         SUM(amount) AS sales
  FROM orders
  GROUP BY month
)
SELECT month, sales,
       sales - LAG(sales) OVER (ORDER BY month) AS change
FROM monthly
ORDER BY month;
```

| month | sales | change |
| --- | --- | --- |
| 2027-01 | 140 | NULL |
| 2027-02 | 120 | -20 |

The first month is NULL because there is nothing before it.

### Q12. Find duplicates

Customers sharing a city stand in here for duplicate emails, a common version of this question.

```sql
SELECT city, COUNT(*) AS n
FROM customers
WHERE city IS NOT NULL
GROUP BY city
HAVING COUNT(*) > 1;
```

| city | n |
| --- | --- |
| Toronto | 2 |

### Q12b. Turn rows into columns (pivot)

```sql
SELECT c.name,
       SUM(CASE WHEN o.order_date <  '2027-02-01' THEN 1 ELSE 0 END) AS jan_orders,
       SUM(CASE WHEN o.order_date >= '2027-02-01' THEN 1 ELSE 0 END) AS feb_orders
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY c.name;
```

| name | jan_orders | feb_orders |
| --- | --- | --- |
| Ana | 2 | 1 |
| Ben | 1 | 1 |
| Cy | 0 | 1 |

### Q12c. Top salary in each department, including ties

```sql
WITH ranked AS (
  SELECT name, dept, salary,
         DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
  FROM employees
)
SELECT dept, name, salary
FROM ranked
WHERE rnk = 1
ORDER BY dept;
```

| dept | name | salary |
| --- | --- | --- |
| Data | Pia | 100 |
| Eng | Mia | 120 |

**Say:** "`ROW_NUMBER` would pick only one person if two tied. I would ask whether ties should all be shown."

### Questions you may be asked

**Your total looks too high after a JOIN. Why?** Probably a one-to-many join repeated rows. Check row counts before and after, and summarize the "many" table before joining.

**How do you check your query is right?** Compare row counts and totals with a known source, look at a few rows by hand, and check NULLs and duplicates.

**How would you present this in Power BI or Tableau?** Start with the business question, show a few key numbers and a trend, then let people filter by date or region.

---

## Part 3: Software intern

### Table design

- **Primary key:** uniquely identifies a row, such as `customers.id`.
- **Foreign key:** points to a row in another table, such as `orders.customer_id`.
- **Normalization:** store each fact once. The customer's city belongs in `customers`, not in every order.
- **Many-to-many:** use a table in between. Students and courses need an `enrolments` table.

### Q13. Design tables for students and courses

```sql
CREATE TABLE students (id INTEGER PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE courses  (id INTEGER PRIMARY KEY, title TEXT NOT NULL);
CREATE TABLE enrolments (
  student_id INTEGER NOT NULL REFERENCES students(id),
  course_id  INTEGER NOT NULL REFERENCES courses(id),
  PRIMARY KEY (student_id, course_id)
);
```

**Say:** "The two-column primary key stops a student enrolling in the same course twice."

### Indexes

```sql
CREATE INDEX idx_orders_customer ON orders(customer_id);
```

An index is like the index of a book: lookups are faster. The cost is extra storage and slower inserts and updates, so do not index everything.

**Index trick questions**

| Question | Answer |
|---|---|
| Index on `(city, name)`: does it help `WHERE name = 'Ana'`? | Usually not. It works from the left, like a phone book sorted by last name |
| Does it help `WHERE city = 'Toronto'`? | Yes |
| Why might `WHERE UPPER(name) = 'ANA'` ignore an index on `name`? | The index stores `name`, not `UPPER(name)` |
| Why is `LIKE '%son'` slow? | The start is unknown, so a normal index cannot narrow the search |
| Is a primary key indexed? | Yes, automatically |

You can check with the query plan. `SEARCH` uses an index to jump to rows; `SCAN` reads them all.

```sql
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id = 1;
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE customer_id + 0 = 1;
```

```text
SEARCH orders USING INDEX idx_orders_customer (customer_id=?)
SCAN orders
```

**Normal forms in plain words**

| Form | Rule | Breaks it |
|---|---|---|
| 1NF | One value per cell | `phones = '416..., 647...'` |
| 2NF | Depends on the whole key | Course title stored in `enrolments` |
| 3NF | Depends only on the key | Storing both `postal_code` and the `city` it determines |

Analytics databases often repeat data on purpose (*denormalize*) so that reading needs fewer joins.

### Transactions

Several changes that must all succeed or all fail, such as moving money between accounts.

```sql
BEGIN;
UPDATE orders SET amount = amount - 10 WHERE id = 101;
UPDATE orders SET amount = amount + 10 WHERE id = 102;
ROLLBACK;  -- undo both; use COMMIT to save both
```

**ACID:** Atomic (all or nothing), Consistent (rules stay true), Isolated (transactions do not interfere), Durable (saved changes survive a crash).

**Isolation problems**

| Problem | Meaning |
|---|---|
| Dirty read | You see another transaction's unsaved change |
| Non-repeatable read | You read a row twice and it changed in between |
| Phantom read | You run a query twice and new rows appear |

Stricter isolation, up to `SERIALIZABLE`, prevents more of these but can slow things down. A **deadlock** is two transactions each waiting for the other. The database cancels one, and your code should retry it.

### SQL injection

Never build SQL by joining strings with user input. Use placeholders.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (name TEXT)")
db.execute("INSERT INTO users VALUES ('ana'), ('ben')")
user_input = "x' OR '1'='1"

unsafe = db.execute(f"SELECT * FROM users WHERE name = '{user_input}'").fetchall()
safe = db.execute("SELECT * FROM users WHERE name = ?", (user_input,)).fetchall()
print(len(unsafe))  # 2
print(len(safe))    # 0
```

The unsafe version returned every user.

### Questions you may be asked

**A query is slow. What do you check?** Look at the query plan (`EXPLAIN`), check for an index on the join and filter columns, and select only the columns and rows you need.

**SQL or NoSQL?** SQL suits structured, related data that needs strong consistency. NoSQL suits flexible data shapes or some very large workloads.

**DELETE, TRUNCATE or DROP?** `DELETE` removes chosen rows, `TRUNCATE` empties a table, `DROP` removes the table itself. SQLite has no `TRUNCATE`.

---

## Practice set

Use the same database.

1. Number of customers in each city, with missing cities shown as "Unknown".
2. Orders above the average order amount.
3. Each customer's most recent order date. Skip customers with no orders.
4. The second-highest distinct order amount.
5. Each customer's percentage of total sales.

<details><summary>Answers</summary>

**1**

```sql
SELECT COALESCE(city, 'Unknown') AS city_name, COUNT(*) AS customers
FROM customers
GROUP BY city_name
ORDER BY customers DESC, city_name;
```

| city_name | customers |
| --- | --- |
| Toronto | 2 |
| Ottawa | 1 |
| Unknown | 1 |

**2**

```sql
SELECT id, amount
FROM orders
WHERE amount > (SELECT AVG(amount) FROM orders)
ORDER BY id;
```

| id | amount |
| --- | --- |
| 102 | 70 |
| 105 | 90 |

`AVG` ignores the NULL, so the average is 260 / 5 = 52.

**3**

```sql
SELECT c.name, MAX(o.order_date) AS last_order
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY c.name;
```

| name | last_order |
| --- | --- |
| Ana | 2027-02-15 |
| Ben | 2027-02-03 |
| Cy | 2027-02-10 |

**4**

```sql
SELECT MAX(amount) AS second_highest
FROM orders
WHERE amount < (SELECT MAX(amount) FROM orders);
```

| second_highest |
| --- |
| 70 |

**5**

```sql
SELECT c.name,
       ROUND(100.0 * SUM(o.amount) / (SELECT SUM(amount) FROM orders), 1) AS pct
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.name
ORDER BY pct DESC;
```

| name | pct |
| --- | --- |
| Ana | 57.7 |
| Cy | 34.6 |
| Ben | 7.7 |

Write `100.0`, not `100`. With whole-number columns, many databases drop the decimals.

</details>

---

## In the interview

1. Ask what one row in each table represents.
2. Ask about NULLs, duplicates and ties.
3. Say which tables and join you need, and why.
4. Build in steps: join, filter, group, then sort.
5. Check the result against a few rows by hand.

## Study plan (about 9 days)

| Day | Both roles | Then |
|---|---|---|
| 1 | Set up the database, Q1–Q3 | |
| 2 | JOINs, Q4–Q5 | |
| 3 | GROUP BY and HAVING, Q6 | |
| 4 | Deep dive A–C: types, NULL, JOIN traps | |
| 5 | Deep dive D–F: more traps, safe changes | |
| 6 | | Analyst: Q7–Q9. Software: table design, indexes |
| 7 | | Analyst: Q10–Q12c. Software: transactions, injection, Q9 |
| 8 | Practice set, timed | |
| 9 | Redo misses; explain WHERE vs HAVING and INNER vs LEFT JOIN out loud | |

Next: [Python prep](python-interview-prep.md) · [TypeScript prep](typescript-interview-prep.md)
