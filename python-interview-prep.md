# Python interview prep: first co-op

For **data analyst** and **software intern** roles. Python appeared in 12 of the 17 postings reviewed in [the jobs file](toronto-coop-jobs-first-second-year.md).

The topics come from those postings plus common intern-level questions. They are not leaked questions from any company.

**How to use this:** cover the answer, try it yourself, say your reasoning out loud, then compare. The comment after each `print` is the expected output.

## What to focus on

| Topic | Data analyst | Software intern |
|---|---|---|
| Lists, dicts, sets, strings, loops, functions | Must know | Must know |
| Reading and cleaning data (CSV, missing values) | Must know | Good to know |
| pandas (filter, group, merge) | Must know | Optional |
| Types, copying, common traps | Must know | Must know |
| Classes and exceptions | Basic | Must know |
| Generators, decorators | Basic | Good to know |
| Testing and debugging | Basic | Must know |
| Algorithms and Big-O | Basic | Must know |

---

## Part 1: Core Python (both roles)

### Choosing a data structure

| Type | Example | Use it when | Duplicates? | Can change? |
|---|---|---|---|---|
| list | `[1, 2, 2]` | Order matters | Yes | Yes |
| tuple | `(43.6, -79.4)` | Fixed group of values | Yes | No |
| set | `{1, 2}` | Unique items, fast "is it in here?" | No | Yes |
| dict | `{"id": 1}` | Look up a value by key | Keys: no | Yes |

### Must-know patterns

```python
nums = [4, 1, 3, 2]

print([n * 2 for n in nums if n > 1])  # [8, 6, 4]
print(sorted(nums, reverse=True))      # [4, 3, 2, 1]
print(nums[-1], nums[:2])              # 2 [4, 1]

# Dictionaries: .get() avoids an error when the key is missing
ages = {"Ana": 20, "Ben": 19}
print(ages.get("Cy", 0))               # 0

# Loop with an index
print([f"{i}:{name}" for i, name in enumerate(["a", "b"])])  # ['0:a', '1:b']

# Sort records by a field
staff = [{"name": "Ana", "pay": 30}, {"name": "Ben", "pay": 25}]
print(sorted(staff, key=lambda s: s["pay"])[0]["name"])      # Ben
```

### Traps interviewers like

**1. Two names, one list.** `b = a` does not copy.

```python
a = [1, 2]
b = a
c = a.copy()
b.append(3)
print(a)  # [1, 2, 3]
print(c)  # [1, 2]
```

**2. Mutable default argument.** The default list is created once and reused.

```python
def add_bad(item, items=[]):
    items.append(item)
    return items

def add_good(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

add_bad("x")
print(add_bad("y"))   # ['x', 'y']
add_good("x")
print(add_good("y"))  # ['y']
```

**3. `==` or `is`?** `==` compares values. `is` checks for the same object. Use `is` for `None`.

```python
print([1] == [1], [1] is [1])  # True False
```

---

## Python deep dive: the language itself

Interviewers use these questions to see whether you understand Python or only memorized solutions.

### A. Types

| Type | Can change (mutable)? | Can be a dict key? |
|---|---|---|
| `int`, `float`, `bool`, `str`, `None` | No | Yes |
| `tuple` | No | Yes, if everything inside it can be |
| `list`, `dict`, `set` | Yes | No |
| `frozenset` | No | Yes |

**Is Python dynamically or strongly typed?** Both. *Dynamic*: a variable can point to any type, checked while running. *Strong*: Python will not silently mix unrelated types, so `"1" + 1` is an error.

```python
x = 5
x = "five"                         # allowed: dynamic typing
try:
    "1" + 1
except TypeError:
    print("TypeError")             # TypeError

print(type(5 / 1), type(5 // 2))   # <class 'float'> <class 'int'>
print(isinstance(True, int))       # True
print(int("42"), int(3.9))         # 42 3
```

**`type()` or `isinstance()`?** Prefer `isinstance`, because it also accepts subclasses. Watch out: `bool` is a subclass of `int`.

**What counts as false?** `False`, `None`, `0`, `0.0`, `""`, `[]`, `{}`, `set()`. Everything else is normally true, including `"0"` and `[0]`.

```python
print(bool("0"), bool([]), bool([0]))  # True False True

# Bug: 0 is a real value, but it is treated as "missing"
discount = 0
print(discount or 10)                              # 10
print(discount if discount is not None else 10)    # 0
```

**Type hints** help readers, editors and tools such as `mypy`. Python does **not** enforce them when the code runs.

```python
from typing import Dict, List, Optional

def find_email(users: List[Dict[str, str]], name: str) -> Optional[str]:
    for user in users:
        if user["name"] == name:
            return user.get("email")
    return None

def double(n: int) -> int:
    return n * 2

print(find_email([{"name": "Ana", "email": "a@x.ca"}], "Ben"))  # None
print(double("ab"))  # abab
```

`Optional[str]` means "a string or None". From Python 3.10 you can write `str | None`.

### B. Data structure questions

**How fast is each operation?** (typical case)

| Operation | list | dict / set | deque |
|---|---|---|---|
| Is `x` in it? | O(n) | O(1) | O(n) |
| Get by index / key | O(1) | O(1) by key (dict only) | O(n) in the middle |
| Add at the end | O(1) | O(1) | O(1) |
| Add or remove at the front | O(n) | n/a | O(1) |

**How does a dict work?** It is a hash table. Python hashes the key to work out where the value is stored, so it does not search every item. Two keys landing in the same place is a *collision*, which Python resolves by checking other places.

**Why can't a list be a dict key?** Its contents can change, so its hash could change and the value would be lost. Use a tuple.

```python
grid = {(0, 1): "wall"}
print(grid[(0, 1)])            # wall
try:
    {[0, 1]: "wall"}
except TypeError as error:
    print(error)               # unhashable type: 'list'
```

**Are dicts ordered?** Yes, by insertion order since Python 3.7. Sets are not: never rely on their order.

**List or tuple?** A list is for a changing collection of similar items. A tuple is for a fixed record, such as a coordinate, and can be a dict key.

**Which tool from the standard library?**

```python
from collections import Counter, defaultdict, deque
import heapq

print(Counter("banana").most_common(1))     # [('a', 3)]

by_city = defaultdict(list)                 # no "key missing" check needed
for name, city in [("Ana", "Toronto"), ("Cy", "Toronto")]:
    by_city[city].append(name)
print(dict(by_city))                        # {'Toronto': ['Ana', 'Cy']}

queue = deque(["a", "b"])                   # queue: first in, first out
queue.append("c")
print(queue.popleft())                      # a

stack = ["a", "b"]                          # stack: last in, first out
print(stack.pop())                          # b

print(heapq.nlargest(2, [5, 1, 9, 7]))      # [9, 7]
```

**Set operations** answer "who is in both?" questions:

```python
applied, hired = {"Ana", "Ben", "Cy"}, {"Ben"}
print(applied & hired)                # {'Ben'}
print(sorted(applied - hired))        # ['Ana', 'Cy']
```

**Shallow or deep copy?** A shallow copy makes a new outer list but shares the inner ones.

```python
import copy
data = [[1], [2]]
shallow, deep = data.copy(), copy.deepcopy(data)
data[0].append(99)
print(shallow)  # [[1, 99], [2]]
print(deep)     # [[1], [2]]
```

### C. Trick questions

Guess the output before reading the comment.

**1. Rows that are secretly the same list**

```python
wrong = [[0] * 2] * 2
wrong[0][0] = 1
print(wrong)  # [[1, 0], [1, 0]]

right = [[0] * 2 for _ in range(2)]
right[0][0] = 1
print(right)  # [[1, 0], [0, 0]]
```

**2. `sort()` returns nothing**

```python
nums = [3, 1, 2]
print(nums.sort())           # None
print(nums)                  # [1, 2, 3]
print(sorted("cab"))         # ['a', 'b', 'c']
```

`list.sort()` changes the list. `sorted()` returns a new one.

**3. Removing items while looping skips some**

```python
nums = [2, 2, 3]
for n in nums:
    if n == 2:
        nums.remove(n)
print(nums)                                  # [2, 3]
print([n for n in [2, 2, 3] if n != 2])      # [3]
```

**4. Functions made in a loop**

```python
bad = [lambda: i for i in range(3)]
good = [lambda i=i: i for i in range(3)]
print([f() for f in bad])   # [2, 2, 2]
print([f() for f in good])  # [0, 1, 2]
```

The function looks up `i` when it is *called*, after the loop ended.

**5. Decimal numbers are not exact**

```python
import math
from decimal import Decimal
print(0.1 + 0.2 == 0.3)                                    # False
print(math.isclose(0.1 + 0.2, 0.3))                        # True
print(Decimal("0.1") + Decimal("0.2") == Decimal("0.3"))   # True
```

Use `Decimal` or whole cents for money.

**6. Rounding and division surprises**

```python
print(round(2.5), round(3.5))  # 2 4
print(-7 // 2, -7 % 2)         # -4 1
```

`round` sends exact halves to the nearest even number. `//` rounds down, not toward zero.

**7. A one-item tuple needs a comma**

```python
print(type((1)), type((1,)))  # <class 'int'> <class 'tuple'>
```

**8. `and` / `or` return a value, not always True or False**

```python
print("" or "default")    # default
print("a" and "b")        # b
```

**9. Equal keys collapse**

```python
print({1: "int", 1.0: "float", True: "bool"})  # {1: 'bool'}
```

`1 == 1.0 == True` and their hashes match. The first key stays; the last value wins.

**10. Assigning makes a variable local**

```python
count = 0
def increase():
    count += 1

try:
    increase()
except UnboundLocalError:
    print("UnboundLocalError")  # UnboundLocalError
```

Better than `global`: pass the value in and return the new one.

**11. A generator can be used only once**

```python
squares = (n * n for n in range(4))
print(sum(squares))  # 14
print(sum(squares))  # 0
```

**12. Changing or replacing an argument?**

```python
def change(items):
    items.append(4)     # changes the caller's list
    items = [0]         # only points the local name elsewhere

values = [1]
change(values)
print(values)  # [1, 4]
```

**Is Python pass-by-value or pass-by-reference?** Neither exactly. The function receives a reference to the same object (*pass by object reference*).

### D. Exceptions: best practices

```python
def read_age(text):
    try:
        age = int(text)              # only the line that may fail
    except ValueError as error:
        raise ValueError(f"Invalid age: {text!r}") from error
    else:                            # runs only if nothing failed
        if age < 0:
            raise ValueError("Age cannot be negative")
        return age

try:
    read_age("abc")
except ValueError as error:
    print(error)                             # Invalid age: 'abc'
    print(type(error.__cause__).__name__)    # ValueError
```

| Block | Runs when |
|---|---|
| `try` | Always starts |
| `except` | A matching error happened |
| `else` | No error happened |
| `finally` | Always; use it for cleanup |

| Do | Avoid |
|---|---|
| Catch specific errors: `except ValueError` | Bare `except:`, which even catches Ctrl+C |
| Keep the `try` block small | Wrapping a whole function |
| Log it, handle it or re-raise it | `except Exception: pass`, which hides bugs |
| `raise NewError(...) from error` to keep the cause | Losing the original error |
| `raise` alone to pass on the same error | Returning `-1` or `""` to mean "failed" |
| `with` for files and connections | Relying on remembering to call `close()` |

**Custom exceptions** let callers handle your errors by name. Order matters: catch the specific one first.

```python
class PaymentError(Exception):
    """Base class for payment problems."""

class InsufficientFunds(PaymentError):
    def __init__(self, needed):
        super().__init__(f"Short by ${needed}")
        self.needed = needed

try:
    raise InsufficientFunds(20)
except InsufficientFunds as error:
    print(error, error.needed)     # Short by $20 20
except PaymentError:
    print("other payment problem")  # (not reached)
```

**Trick: `return` inside `finally` wins, and hides errors.** Never do this.

```python
def risky():
    try:
        return "try"
    finally:
        return "finally"

print(risky())  # finally
```

**EAFP or LBYL?** Python often prefers "easier to ask forgiveness than permission": try it and catch the error. "Look before you leap" checks first. For a missing dict key, `.get()` is usually simplest.

**`assert` or `raise`?** `assert` is for tests and internal checks. It is switched off by `python -O`, so never use it to validate user input.

**Common errors to recognize**

| Error | Typical cause |
|---|---|
| `TypeError` | Wrong type: `"1" + 1` |
| `ValueError` | Right type, bad value: `int("abc")` |
| `KeyError` / `IndexError` | Missing dict key / list position |
| `AttributeError` | Method does not exist, often on `None` |
| `NameError` | Variable not defined |

### E. Functions, generators and decorators

**`*args` and `**kwargs`** collect extra positional and named arguments.

```python
def report(*args, **kwargs):
    return args, kwargs

print(report(1, 2, unit="kg"))  # ((1, 2), {'unit': 'kg'})
```

**Why use a generator?** `yield` produces one item at a time, so a huge file does not have to fit in memory.

```python
def non_empty(lines):
    for line in lines:
        if line.strip():
            yield line.strip()

print(list(non_empty(["a\n", "\n", "b\n"])))  # ['a', 'b']
```

**What is a decorator?** A function that wraps another to add behaviour, such as logging or timing.

```python
from functools import wraps

def log_call(func):
    @wraps(func)                 # keeps the original name
    def wrapper(*args, **kwargs):
        print(f"calling {func.__name__}")  # calling add
        return func(*args, **kwargs)
    return wrapper

@log_call
def add(a, b):
    return a + b

result = add(2, 3)
print(result)  # 5
```

**What does `with` do?** It runs setup and guaranteed cleanup, even when an error happens. `with open(path) as f:` always closes the file.

### F. Classes in more depth

```python
from dataclasses import dataclass

class Team:
    members = []               # shared by every Team: usually a bug
    def __init__(self, name):
        self.name = name       # belongs to one object

a, b = Team("A"), Team("B")
a.members.append("Ana")
print(b.members)               # ['Ana']

@dataclass(frozen=True)        # writes __init__, __repr__ and __eq__ for you
class Point:
    x: int
    y: int

print(Point(1, 2) == Point(1, 2), Point(1, 2))  # True Point(x=1, y=2)
```

| Question | Answer |
|---|---|
| What is `self`? | The object the method was called on |
| `@classmethod`? | Receives the class; often used as another way to create objects |
| `@staticmethod`? | A plain function kept in the class for organization |
| `@property`? | A method read like an attribute: `acct.balance` |
| `__str__` or `__repr__`? | `__str__` is for users, `__repr__` for developers |
| Does Python have private attributes? | Only by convention: `_name` means "internal, please don't touch" |

### G. More quick questions

- **What is the GIL?** In standard Python, only one thread runs Python code at a time. Threads still help while waiting for files or networks; use multiple processes for heavy calculation.
- **Is Python compiled or interpreted?** Both. The standard version compiles to bytecode, then an interpreter runs it.
- **What does `if __name__ == "__main__":` do?** Runs code only when the file is started directly, not when imported.
- **Why use `"".join(parts)`?** Strings cannot change, so adding repeatedly in a loop may copy the text many times.
- **What is PEP 8?** Python's style guide: `snake_case` functions, `PascalCase` classes, 4 spaces.

### Quick quiz

1. What is `[1, 2, 3][5:]`?
2. What is `"abc" * 0`?
3. Which is faster for a million lookups, a list or a set?
4. What does a function with no `return` give back?
5. `x = {}`: is it an empty set or an empty dict?

<details><summary>Answers</summary>

```python
print([1, 2, 3][5:])      # []
print(repr("abc" * 0))    # ''
print((lambda: None)())   # None
print(type({}), type(set()))  # <class 'dict'> <class 'set'>
```

1: slices never raise `IndexError`. 3: a set, O(1) per lookup instead of O(n). 4: `None`. 5: a dict; use `set()` for an empty set.

</details>

---

## Part 2: Coding questions (both roles, most important for software)

**Big-O in one minute:** O(1) means constant time, such as a dict lookup. O(n) means one pass through the data. O(n²) means a loop inside a loop. The usual improvement is replacing an inner loop with a dict or set.

### Q1. Count how often each word appears

```python
def word_counts(text):
    counts = {}
    for word in text.lower().split():
        counts[word] = counts.get(word, 0) + 1
    return counts

print(word_counts("The cat and the dog"))  # {'the': 2, 'cat': 1, 'and': 1, 'dog': 1}
```

**Say:** "One pass, so O(n). In real code I would use `collections.Counter`."

### Q2. Two Sum: find the positions of two numbers that add to a target

```python
def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        if target - n in seen:
            return [seen[target - n], i]
        seen[n] = i
    return []

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
print(two_sum([3, 3], 6))          # [0, 1]
```

**Say:** "Checking every pair is O(n²). Remembering seen numbers in a dict makes it O(n) time and O(n) space."

### Q3. Is it a palindrome? Ignore case and punctuation

```python
def is_palindrome(s):
    cleaned = [ch.lower() for ch in s if ch.isalnum()]
    return cleaned == cleaned[::-1]

print(is_palindrome("A man, a plan, a canal: Panama"))  # True
print(is_palindrome("co-op job"))                       # False
```

### Q4. Remove duplicates but keep the order

```python
def unique(items):
    seen = set()
    result = []
    for item in items:
        if item not in seen:
            seen.add(item)
            result.append(item)
    return result

print(unique([3, 1, 3, 2, 1]))  # [3, 1, 2]
```

### Q5. First character that does not repeat

```python
from collections import Counter

def first_unique(s):
    counts = Counter(s)
    for ch in s:
        if counts[ch] == 1:
            return ch
    return None

print(first_unique("swiss"))  # w
print(first_unique("aabb"))   # None
```

### Q6. Are the brackets balanced?

```python
def balanced(s):
    pairs = {")": "(", "]": "[", "}": "{"}
    stack = []
    for ch in s:
        if ch in pairs.values():
            stack.append(ch)
        elif ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False
    return not stack

print(balanced("{[()]}"))  # True
print(balanced("(]"))      # False
print(balanced("(("))      # False
```

**Say:** "The last bracket opened must close first, which is what a stack does."

### Q7. Second-largest distinct number

```python
def second_largest(nums):
    values = sorted(set(nums), reverse=True)
    return values[1] if len(values) > 1 else None

print(second_largest([5, 5, 3, 1]))  # 3
print(second_largest([5, 5]))        # None
```

**Follow-up:** sorting is O(n log n). Tracking the top two values in one pass is O(n).

---

## Part 3: Data analyst

### Clean data without pandas

Interviewers may check that you can handle messy rows in plain Python.

```python
rows = [
    {"city": " toronto ", "sales": "100"},
    {"city": "Toronto", "sales": ""},
    {"city": "Ottawa", "sales": "abc"},
    {"city": "OTTAWA", "sales": "50"},
]

def to_number(text):
    try:
        return float(text)
    except ValueError:
        return None

totals = {}
skipped = 0
for row in rows:
    city = row["city"].strip().title()
    sales = to_number(row["sales"])
    if sales is None:
        skipped += 1
        continue
    totals[city] = totals.get(city, 0) + sales

print(totals)   # {'Toronto': 100.0, 'Ottawa': 50.0}
print(skipped)  # 2
```

**Say:** "I count skipped rows so the missing data is visible, not silently lost."

### pandas essentials

Install with `pip install pandas`.

```python
import pandas as pd

df = pd.DataFrame({
    "order_id": [1, 2, 3, 4, 4],
    "customer_id": [10, 11, 10, 12, 12],
    "amount": [50.0, None, 70.0, 20.0, 20.0],
})
customers = pd.DataFrame({"customer_id": [10, 11], "city": ["Toronto", "Ottawa"]})

# 1. Inspect first (also try df.head(), df.info(), df.describe())
print(df.shape)                                       # (5, 3)
print(int(df["amount"].isna().sum()))                 # 1

# 2. Remove exact duplicate rows
df = df.drop_duplicates()
print(len(df))                                        # 4

# 3. Filter: use & and |, with brackets around each condition
big = df[(df["amount"] > 30) & (df["customer_id"] == 10)]
print(big["order_id"].tolist())                       # [1, 3]

# 4. Group and summarize
per_customer = df.groupby("customer_id")["amount"].sum()
print(per_customer.to_dict())                         # {10: 120.0, 11: 0.0, 12: 20.0}

# 5. Join, then look for rows with no match
merged = df.merge(customers, on="customer_id", how="left")
print(int(merged["city"].isna().sum()))               # 1
```

**Notice:** customer 11 has only a missing amount, yet the sum shows `0.0`. Missing and zero are different things. Use `.sum(min_count=1)` to keep it as missing.

| SQL | pandas |
|---|---|
| `WHERE` | `df[df["x"] > 1]` |
| `GROUP BY` | `df.groupby("x")` |
| `JOIN` | `df.merge(other, on="id")` |
| `ORDER BY` | `df.sort_values("x")` |
| `COUNT(DISTINCT x)` | `df["x"].nunique()` |

### Questions you may be asked

**How do you handle missing values?** First find out how many there are and why. Then drop the rows, fill them, or keep them flagged. The choice depends on the question, and I would state it in the results.

**Mean or median?** The median is safer with outliers, such as salaries or house prices.

```python
from statistics import mean, median
pay = [20, 22, 24, 26, 200]
print(mean(pay), median(pay))  # 58.4 24
```

**Sales dropped 20% last week. What do you do?** Check the data is complete, confirm the definition and time period, compare with the same week last year, then break it down by product, region and customer type. Share what is known and what is still a guess.

**Does correlation prove causation?** No. Ice cream sales and sunburns rise together because of hot weather.

---

## Part 4: Software intern

### Classes

```python
class Account:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        if amount > self.balance:
            raise ValueError("Not enough money")
        self.balance -= amount
        return self.balance

class SavingsAccount(Account):
    def add_interest(self, rate):
        self.balance += self.balance * rate

acct = SavingsAccount("Ana", 100)
acct.add_interest(0.5)
print(acct.balance)       # 150.0
print(acct.withdraw(50))  # 100.0
```

- **Class or object?** The class is the blueprint; the object is one thing built from it.
- **Inheritance:** `SavingsAccount` reuses `Account`.
- **Encapsulation:** the balance rules live in one place, inside the class.

### Exceptions

Using the class above. See [Exceptions: best practices](#d-exceptions-best-practices) for the full set of rules.

```python
try:
    acct.withdraw(500)
except ValueError as error:
    print(error)  # Not enough money
```

### Testing

Cover a normal case, an edge case and an error case. In a project you would use `pytest`.

```python
def average(nums):
    if not nums:
        raise ValueError("Need at least one number")
    return sum(nums) / len(nums)

def test_average():
    assert average([2, 4]) == 3
    assert average([5]) == 5
    try:
        average([])
        assert False, "should have raised"
    except ValueError:
        pass

test_average()
print("tests passed")  # tests passed
```

### Questions you may be asked

**How do you debug?** Reproduce it, read the full error message, find the smallest failing input, check values with prints or a debugger, fix the cause, then add a test.

**What does Git do?** It tracks changes. Know `clone`, `branch`, `add`, `commit`, `push`, `pull`, pull requests and merge conflicts.

**What is a virtual environment?** A separate set of packages for each project, so versions do not clash.

**What is an API?** An agreed way for programs to talk. With web APIs, `GET` reads and `POST` usually creates. Status 200 means OK, 404 not found, 500 server error.

---

## Practice set

Try each in 15–20 minutes before opening the answers.

1. Return the numbers that appear in both lists, without duplicates.
2. FizzBuzz from 1 to n: "Fizz" for multiples of 3, "Buzz" for 5, "FizzBuzz" for both.
3. Group words that are anagrams of each other.
4. Given `(city, amount)` pairs, return the city with the highest total.

<details><summary>Answers</summary>

```python
def common(a, b):
    return sorted(set(a) & set(b))

print(common([1, 2, 2, 3], [2, 3, 4]))  # [2, 3]

def fizzbuzz(n):
    result = []
    for i in range(1, n + 1):
        word = ("Fizz" if i % 3 == 0 else "") + ("Buzz" if i % 5 == 0 else "")
        result.append(word or str(i))
    return result

print(fizzbuzz(5))       # ['1', '2', 'Fizz', '4', 'Buzz']
print(fizzbuzz(15)[-1])  # FizzBuzz

def group_anagrams(words):
    groups = {}
    for word in words:
        groups.setdefault("".join(sorted(word)), []).append(word)
    return list(groups.values())

print(group_anagrams(["eat", "tea", "tan"]))  # [['eat', 'tea'], ['tan']]

def top_city(sales):
    totals = {}
    for city, amount in sales:
        totals[city] = totals.get(city, 0) + amount
    return max(totals, key=totals.get)

print(top_city([("Toronto", 5), ("Ottawa", 8), ("Toronto", 6)]))  # Toronto
```

</details>

---

## In the interview

1. Repeat the question in your own words.
2. Ask about edge cases: empty input, duplicates, missing values.
3. Describe a simple approach before coding.
4. Talk while you write.
5. Test with a small example, then mention Big-O and one improvement.

If you get stuck, say what you know and what you would try next. Do not claim skills you have not used; "I have used pandas in one class project" is a fine answer.

## Study plan (about 9 days)

| Day | Both roles | Then |
|---|---|---|
| 1 | Part 1, typed out by hand | |
| 2 | Deep dive A–B: types, data structures | |
| 3 | Deep dive C–D: trick questions, exceptions | |
| 4 | Q1–Q4 | |
| 5 | Q5–Q7 | |
| 6 | Deep dive E–G, skim | Analyst: cleaning data. Software: classes, exceptions |
| 7 | | Analyst: pandas. Software: testing, Git |
| 8 | Practice set and quick quiz, timed | |
| 9 | Redo what you missed; explain one project in 2 minutes | |

Next: [SQL prep](sql-interview-prep.md) · [TypeScript prep](typescript-interview-prep.md)
