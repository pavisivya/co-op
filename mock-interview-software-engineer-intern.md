# Mock interviews: Software Engineer Intern

Two practice interviews for a first co-op. The questions are new, not repeats from the [Python](python-interview-prep.md), [SQL](sql-interview-prep.md) and [TypeScript](typescript-interview-prep.md) guides. They are based on skills in the [job postings](toronto-coop-jobs-first-second-year.md) and common intern-level interviews, not leaked questions.

| | Mock 1 | Mock 2 |
|---|---|---|
| Level | Standard | Harder |
| Length | 45 minutes | 50 minutes |
| Focus | Coding, debugging, core concepts | Sliding window, code review, small design |

## How to run it

- **With a friend:** they read the questions and follow-ups; you answer out loud.
- **Alone:** set a timer, record yourself and open each answer only after you finish.
- **With Claude:** paste the prompt at the [end of this file](#practise-with-claude).

Write code in a plain editor without autocomplete. Do Mock 1, fix your weak spots, then do Mock 2 a few days later. Solutions are in Python; ask in a real interview which languages are allowed.

---

# Mock 1: Standard

## 1. Warm-up (5 min)

**Q1. Tell me about yourself.**

<details><summary>What a good answer does</summary>

About 60–90 seconds: **present, past, future**.

> "I'm a [year] [program] student at [school]. Recently I built [project], which [what it does]. My part was [your part]. I'd like this co-op because [something specific about the team or product]."

</details>

**Q2. Walk me through a project on your resume.**

*Follow-ups: Why did you choose that approach? What broke? What would you change?*

<details><summary>What a good answer does</summary>

- One sentence on what it does and who it is for
- What **you** built, not only "we"
- One real problem and how you solved it
- One trade-off, such as "I used SQLite because it was simple, but it would not suit many users writing at once"

A class project is fine. Only list things you can explain in detail.

</details>

## 2. Quick concepts (5 min)

Aim for 20–30 seconds each.

1. What is the difference between a stack and a queue?
2. What happens, roughly, when you type a URL and press Enter?
3. What is a merge conflict and how do you fix one?
4. What is the difference between a process and a thread?

<details><summary>Answers</summary>

1. A stack is last in, first out, like Undo. A queue is first in, first out, like a printer.
2. DNS finds the server's IP address, the browser opens a secure connection, sends an HTTP request, gets HTML back, then loads the CSS and JavaScript and draws the page.
3. Two branches changed the same lines. Open the file, decide what the final code should be, remove the markers, **run the tests**, then commit.
4. A process has its own memory. Threads share memory within a process, which is lighter but can cause bugs when two change the same data.

</details>

## 3. Coding (15 min)

**Given server log lines, return the error code that appears most often. If there is a tie, return the smallest code. If there are no errors, return `None`.**

```python
logs = [
    "10:01 INFO started",
    "10:02 ERROR 500",
    "10:03 ERROR 404",
    "10:04 ERROR 500",
    "10:05 ERROR 404",
]
```

*Follow-ups: What is the Big-O? What if the file is 50 GB? What if a line is damaged?*

<details><summary>Hint, only if stuck for 3 minutes</summary>

Count codes in a dict. Then choose by highest count first, and lowest code second.

</details>

<details><summary>Answer</summary>

```python
def top_error(lines):
    counts = {}
    for line in lines:
        parts = line.split()
        if len(parts) == 3 and parts[1] == "ERROR" and parts[2].isdigit():
            code = int(parts[2])
            counts[code] = counts.get(code, 0) + 1
    if not counts:
        return None
    return min(counts, key=lambda code: (-counts[code], code))

print(top_error(logs))                    # 404
print(top_error(["10:01 INFO ok"]))       # None
print(top_error(["ERROR", "x ERROR ?"]))  # None
print(top_error(["1 ERROR 500", "2 ERROR 500", "3 ERROR 404"]))  # 500
```

- **Big-O:** O(n) time for n lines. Memory depends on the number of *different* codes, not lines.
- **50 GB file:** the function loops once, so pass it an open file, which reads one line at a time.
- **Damaged lines:** they are skipped here. In production, count and log them.

</details>

## 4. Debugging (10 min)

**This function should return the average of the passing marks (50 or more). It has three problems. Find them without running it.**

```python
def passing_average(marks):
    total = 0
    for i in range(1, len(marks)):
        if marks[i] > 50:
            total += marks[i]
    return total / len(marks)
```

<details><summary>Answer</summary>

1. `range(1, ...)` skips the first mark.
2. `> 50` leaves out a mark of exactly 50.
3. It divides by all marks, not the passing ones. It also crashes on an empty list.

```python
def passing_average(marks):
    passing = [m for m in marks if m >= 50]
    if not passing:
        return None
    return sum(passing) / len(passing)

assert passing_average([80, 50, 20]) == 65
assert passing_average([20]) is None
assert passing_average([]) is None
print("all passed")  # all passed
```

**Strong candidates** trace a small example such as `[80, 50, 20]` out loud, and ask what to return when nobody passed.

</details>

## 5. Testing (5 min)

**How would you test a function that checks if a password is valid? The rule: 8 to 20 characters, with at least one digit.**

<details><summary>What a good answer does</summary>

| Type | Test |
|---|---|
| Normal | `"coffee123"` is valid |
| Boundaries | 7, 8, 20 and 21 characters |
| Missing rule | 10 letters, no digit |
| Edge | Empty text, `None`, spaces, accents, emoji |

Mention **boundaries** without being asked. Good extra question: "Are spaces allowed?"

</details>

## 6. Behavioural (3 min)

**Tell me about a time you were stuck on a problem.**

<details><summary>What a good answer does</summary>

Use **STAR**: Situation, Task, Action, Result. Show that you tried things in an organized way, set a time limit, then asked for help with details: what you tried, what you expected and what happened.

</details>

## 7. Your questions (2 min)

- "How do code reviews work for co-op students?"
- "What might my first project be?"
- "How does the team test and release code?"

---

# Mock 2: Harder

Expect more follow-ups and less help.

## 1. Behavioural (5 min)

**Q1. Tell me about a disagreement in a team project.**

**Q2. Have you used AI coding tools? How do you make sure the code is right?**

<details><summary>What good answers do</summary>

**Q1:** Describe the disagreement fairly, how you listened, how the team decided and how it turned out. Do not blame anyone.

**Q2:** Be honest. A strong answer: use them to explore or draft, read every line, test edge cases, never paste in private code or data without permission, and be able to explain anything you submit. Several of the postings mention AI tools, so this is a likely question.

</details>

## 2. Coding (20 min)

**Problem A. Find the length of the longest part of a string with no repeated characters.** Example: `"abcabcbb"` gives 3 (`"abc"`).

<details><summary>Hint, only if stuck for 5 minutes</summary>

Keep a window with no repeats. When you see a repeat, move the start of the window past the earlier copy.

</details>

<details><summary>Answer</summary>

```python
def longest_unique(s):
    last_seen = {}
    start = best = 0
    for i, ch in enumerate(s):
        if ch in last_seen and last_seen[ch] >= start:
            start = last_seen[ch] + 1
        last_seen[ch] = i
        best = max(best, i - start + 1)
    return best

print(longest_unique("abcabcbb"))  # 3
print(longest_unique("abba"))      # 2
print(longest_unique(""))          # 0
```

- **Simple approach first:** checking every substring is O(n²) or worse. Say this, then improve it.
- **This one:** O(n) time, one pass.
- **The trap:** `"abba"`. Without `>= start`, the window would move backwards on the last `a`.

</details>

**Problem B. Merge overlapping meetings.** Example: `[(9, 11), (13, 15), (10, 12)]` gives `[(9, 12), (13, 15)]`.

<details><summary>Hint</summary>

Sort by start time first.

</details>

<details><summary>Answer</summary>

```python
def merge_meetings(meetings):
    merged = []
    for start, end in sorted(meetings):
        if merged and start <= merged[-1][1]:
            merged[-1] = (merged[-1][0], max(merged[-1][1], end))
        else:
            merged.append((start, end))
    return merged

print(merge_meetings([(9, 11), (13, 15), (10, 12)]))  # [(9, 12), (13, 15)]
print(merge_meetings([(9, 17), (10, 11)]))            # [(9, 17)]
print(merge_meetings([]))                             # []
```

- **Big-O:** O(n log n), because of the sort.
- **The trap:** `(9, 17)` and `(10, 11)`. Without `max`, the end would shrink to 11.
- **Ask:** do meetings that only touch, such as 9–10 and 10–11, count as overlapping? This code merges them.

</details>

## 3. Code review (8 min)

**A teammate asks you to review this. What do you say?**

```python
def get_user(db, name):
    try:
        query = "SELECT * FROM users WHERE name = '" + name + "'"
        users = db.execute(query).fetchall()
        return users[0]
    except:
        pass
```

<details><summary>Answer</summary>

Most serious first:

1. **SQL injection:** user input is joined into the query. Use a placeholder.
2. **Hidden errors:** `except: pass` hides everything, including a lost database connection.
3. **"Not found" looks the same as "failed":** both return `None`.
4. **Names may not be unique:** search by ID or email.
5. **`SELECT *`** may return private fields, such as password hashes.

```python
import sqlite3

def get_user(db, user_id):
    """Return (id, name), or None if there is no such user."""
    return db.execute(
        "SELECT id, name FROM users WHERE id = ?", (user_id,)
    ).fetchone()

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")
db.execute("INSERT INTO users VALUES (1, 'Ana')")
print(get_user(db, 1))  # (1, 'Ana')
print(get_user(db, 9))  # None
```

**Tone matters:** "Could we use a placeholder here? This is open to SQL injection" is better than "This is wrong."

</details>

## 4. Small design (12 min)

**Design the back end for an app that tracks co-op applications.** Students add jobs, change the status and see all jobs with a given status.

*Follow-ups: How do you stop one student seeing another's data? What if there are 100,000 students? How do you keep the history of status changes?*

<details><summary>What a good answer does</summary>

**1. Clarify:** Who uses it? Web or mobile? Are reminders needed? Agree on a small first version.

**2. Data**

```sql
CREATE TABLE students (
  id INTEGER PRIMARY KEY,
  email TEXT NOT NULL UNIQUE
);
CREATE TABLE applications (
  id INTEGER PRIMARY KEY,
  student_id INTEGER NOT NULL REFERENCES students(id),
  company TEXT NOT NULL,
  title TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'applied'
    CHECK (status IN ('applied', 'interview', 'offer', 'rejected')),
  applied_on TEXT NOT NULL
);
CREATE INDEX idx_app_student_status ON applications(student_id, status);
```

**3. API**

| Request | Does | Success |
|---|---|---|
| `POST /applications` | Add one | 201 |
| `GET /applications?status=interview` | List and filter | 200 |
| `PATCH /applications/12` | Change status | 200 |
| `DELETE /applications/12` | Remove | 204 |

Errors: 400 bad input, 401 not logged in, 404 not found.

**4. Follow-ups**
- **Privacy:** take the student ID from the login session, never from the request, and filter every query by it. Return 404 for someone else's record.
- **100,000 students:** one database with the index above should cope well. Add paging. Do not jump to microservices.
- **History:** add a `status_changes` table with the application, old status, new status and time.

**Common mistake:** naming many technologies before understanding the problem.

</details>

## 5. TypeScript option (5 min)

Use this if the job mentions TypeScript or React.

**Write a typed function that counts applications by status. Every status must appear, even with a count of 0.**

<details><summary>Answer</summary>

```ts
const STATUSES = ["applied", "interview", "offer", "rejected"] as const;
type Status = (typeof STATUSES)[number];

interface Application {
  company: string;
  status: Status;
}

function countByStatus(apps: readonly Application[]): Record<Status, number> {
  const counts: Record<Status, number> = {
    applied: 0, interview: 0, offer: 0, rejected: 0,
  };
  for (const app of apps) counts[app.status] += 1;
  return counts;
}

console.log(countByStatus([{ company: "A", status: "offer" }])); // { applied: 0, interview: 0, offer: 1, rejected: 0 }
```

**Say:** "`Record<Status, number>` makes TypeScript complain if I forget a status, or if someone adds a new one later."

</details>

---

# Score yourself

Score each area 1 to 4 after each mock.

| Area | 1–2: keep practising | 3–4: ready |
|---|---|---|
| **Clarifying** | Starts coding right away | Asks about input, ties, edge cases |
| **Problem solving** | Needs the hint | Simple approach first, then improves it |
| **Code** | Bugs or hard to read | Works, with clear names |
| **Testing** | Waits to be asked | Tests edge cases without being asked |
| **Communication** | Long silences | Thinks out loud, takes hints well |

| Total out of 20 | Next step |
|---|---|
| Under 12 | Go back to the guides for your two lowest areas |
| 12–15 | Redo the questions you missed, then try Mock 2 |
| 16 or more | Practise with a real person, under time |

These cut-offs are a study aid, not a real hiring standard.

**If your weak spot is…**

| Weak spot | Review |
|---|---|
| Coding patterns | Python guide, Part 2 |
| Debugging, tricky output | Python guide, deep dive B and C |
| Errors and code review | Python guide, deep dive D |
| Tables and indexes | SQL guide, Part 3 |
| Behavioural answers | Write 4 STAR stories: a project, being stuck, teamwork, a mistake |

**When you get stuck in the real interview:** say what you know, try a small example by hand, offer the simple solution, then ask for a hint. Using a hint well is much better than going silent.

---

# Practise with Claude

Attach this file and paste:

> Act as the interviewer for Mock 1 in this file. Ask one question at a time and wait for my answer. Do not show me the answers. Use the follow-ups, and give a small hint only if I ask. At the end, score me with the table in the file and tell me the two things to improve first.

Next: [Data Analyst mock](mock-interview-data-analyst.md)
