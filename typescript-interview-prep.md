# TypeScript interview prep: first co-op

Mainly for **software intern** roles. JavaScript, TypeScript or React appeared in 4 of the 17 postings reviewed in [the jobs file](toronto-coop-jobs-first-second-year.md):

- **Autodesk:** JavaScript/TypeScript is one of several accepted languages.
- **Lincoln Electric:** builds features in a TypeScript app, but lists 3rd year.
- **Deloitte Innovation CoE:** React for the front end, but needs a previous internship.
- **Kensington QA:** JavaScript is a bonus.

**Going for data analyst roles?** Put Python and SQL first. Only the short [data section](#part-4-working-with-data-useful-for-analysts-too) here is likely to help.

The topics are common intern-level material, not leaked questions from any company. The comment after each `console.log` is the expected output.

## Setup

Try code in the browser at the [TypeScript Playground](https://www.typescriptlang.org/play), or locally with Node.js:

```bash
npm install --save-dev typescript tsx
npx tsx practice.ts        # run
npx tsc --noEmit --strict practice.ts   # check types
```

---

## Part 1: JavaScript basics you will be asked about

TypeScript is JavaScript plus types, so expect JavaScript questions too.

| Question | Short answer |
|---|---|
| `let`, `const` or `var`? | `const` by default, `let` if it changes, avoid `var` |
| `==` or `===`? | Use `===`. `==` converts types first, so `"1" == 1` is true |
| `null` or `undefined`? | `undefined`: never set. `null`: deliberately empty |
| What is a closure? | A function that remembers variables from where it was created |
| What is the event loop? | It lets JavaScript wait for slow work, such as network calls, without blocking |

```ts
// Closure
function makeCounter() {
  let count = 0;
  return () => ++count;
}
const next = makeCounter();
next();
console.log(next()); // 2

// Array methods: know these three well
const nums = [1, 2, 3, 4];
console.log(nums.filter(n => n % 2 === 0)); // [ 2, 4 ]
console.log(nums.map(n => n * 10)); // [ 10, 20, 30, 40 ]
console.log(nums.reduce((sum, n) => sum + n, 0)); // 10

// Default sort compares text, not numbers
console.log([10, 9, 1].sort()); // [ 1, 10, 9 ]
console.log([10, 9, 1].sort((a, b) => a - b)); // [ 1, 9, 10 ]

// ?? only replaces null/undefined; || also replaces 0 and ""
const quantity: number = 0;
console.log(quantity || 5, quantity ?? 5); // 5 0

// Spread makes a shallow copy
const original = { name: "Ana", year: 1 };
const updated = { ...original, year: 2 };
console.log(original.year, updated.year); // 1 2
```

---

## Part 2: TypeScript essentials

**Why use TypeScript?** It catches mistakes before the code runs, improves editor help, and makes code easier to change safely. Types are removed when it is compiled, so they do **not** check data at runtime.

### Describing data

```ts
interface Student {
  readonly id: number;
  name: string;
  email?: string; // optional
}

type Status = "applied" | "interview" | "offer"; // only these values

function describe(student: Student, status: Status): string {
  return `${student.name}: ${status} (${student.email ?? "no email"})`;
}

console.log(describe({ id: 1, name: "Ana" }, "interview")); // Ana: interview (no email)
```

**`interface` or `type`?** Both describe objects. `interface` can be extended and merged. `type` can also describe unions such as `Status`. Follow the team's style.

### Narrowing: prove the type before using it

```ts
function format(value: string | number): string {
  if (typeof value === "string") {
    return value.toUpperCase(); // here it must be a string
  }
  return value.toFixed(2); // here it must be a number
}

console.log(format("hi"), format(3)); // HI 3.00
```

### Discriminated unions

A shared field tells TypeScript which version it has. This is useful for loading, success and error states.

```ts
type Result =
  | { kind: "success"; data: string[] }
  | { kind: "error"; message: string };

function show(result: Result): string {
  switch (result.kind) {
    case "success":
      return `${result.data.length} items`;
    case "error":
      return `Failed: ${result.message}`;
  }
}

console.log(show({ kind: "success", data: ["a", "b"] })); // 2 items
console.log(show({ kind: "error", message: "timeout" })); // Failed: timeout
```

### Generics

A placeholder for a type, so one function works for many types and stays safe.

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}

console.log(first([5, 6])); // 5
console.log(first(["x", "y"])); // x
```

**Say:** "With `any` I would lose type checking. With a generic, a `string[]` in gives a `string` or `undefined` out."

### `any`, `unknown` and `never`

| Type | Meaning |
|---|---|
| `any` | Turns checking off. Avoid it |
| `unknown` | Could be anything, but you must check before using it |
| `never` | Can never happen |

### Handy utility types

| Type | Result |
|---|---|
| `Partial<Student>` | All fields optional, good for updates |
| `Pick<Student, "id" \| "name">` | Only those fields |
| `Omit<Student, "email">` | Everything except that field |
| `Record<string, number>` | An object with number values |

---

## TypeScript deep dive: the language itself

Interviewers use these questions to see whether you understand the language or only memorized solutions. Lines marked `@ts-expect-error` are mistakes that TypeScript catches.

### A. Types

**Primitive types:** `string`, `number`, `boolean`, `null`, `undefined`, `bigint`, `symbol`. Everything else is an object, including arrays and functions.

```ts
console.log(typeof "a", typeof 1, typeof undefined); // string number undefined
console.log(typeof null, typeof [], typeof (() => 1)); // object object function
console.log(Array.isArray([])); // true
```

`typeof null` being `"object"` is an old JavaScript bug that was never fixed.

**What counts as false?** `false`, `0`, `""`, `null`, `undefined`, `NaN` (and `0n`). Unlike Python, `[]` and `{}` count as **true**.

```ts
const emptyList: number[] = [];
console.log(emptyList ? "true" : "false", emptyList.length > 0); // true false
```

**Structural typing.** TypeScript compares shapes, not names. If it has the right fields, it fits.

```ts
interface Named { name: string }
const greet = (item: Named) => `Hi ${item.name}`;

const dog = { name: "Rex", legs: 4 };
console.log(greet(dog)); // Hi Rex

// But an object written directly gets a stricter check for extra fields
// @ts-expect-error: 'legs' does not exist in type 'Named'
greet({ name: "Rex", legs: 4 });
```

**Inference and `as const`.** You do not need to annotate everything. `as const` keeps the exact values.

```ts
const LEVELS = ["low", "high"] as const;
type Level = (typeof LEVELS)[number]; // "low" | "high"

const isLevel = (text: string): text is Level =>
  LEVELS.some(level => level === text);

console.log(isLevel("low"), isLevel("medium")); // true false
```

**Enum or union of strings?** A union such as `"low" | "high"` is simpler and adds no extra code when compiled. Many teams prefer it, but use `enum` if the codebase does.

**`as` does not convert anything.** It only tells TypeScript to trust you.

```ts
const input: unknown = "42";
const wrong = input as number; // compiles, but it is still a string
console.log(typeof wrong, typeof Number(input)); // string number
```

**`keyof` with a generic: safe property access**

```ts
function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
  return items.map(item => item[key]);
}
console.log(pluck([{ id: 1, city: "Toronto" }], "city")); // [ 'Toronto' ]

// @ts-expect-error: "town" is not a key
pluck([{ id: 1, city: "Toronto" }], "town");
```

`K extends keyof T` is a *constraint*: K must be one of T's keys.

**Exhaustive checks with `never`.** If someone adds a new event and forgets to handle it, the code stops compiling.

```ts
type AppEvent = { type: "open" } | { type: "close" };

function handle(event: AppEvent): string {
  switch (event.type) {
    case "open": return "opened";
    case "close": return "closed";
    default: {
      const missed: never = event;
      throw new Error(`Unhandled: ${JSON.stringify(missed)}`);
    }
  }
}
console.log(handle({ type: "open" })); // opened
```

**`satisfies`** checks a value against a type but keeps its more exact type.

```ts
const ports = { web: 80, api: 8080 } satisfies Record<string, number>;
console.log(ports.web); // 80
// @ts-expect-error: 'db' is not one of the keys
ports.db;
```

### B. Data structure questions

| Structure | Use it when | Lookup |
|---|---|---|
| `Array` | Ordered list | O(1) by index, O(n) with `includes` |
| `Set` | Unique values, fast "is it in here?" | O(1) typical |
| `Map` | Keys of any type, frequent adding and removing | O(1) typical |
| Object / `Record` | Known field names, JSON data | O(1) typical |
| Tuple `[string, number]` | Fixed length and positions | O(1) |

**`Map` or object?** Object keys become strings (or symbols). A `Map` keeps key types, has `.size` and always keeps insertion order.

```ts
const asObject: Record<string, string> = {};
asObject[1] = "one";
console.log(Object.keys(asObject)); // [ '1' ]

const asMap = new Map<number, string>([[1, "one"]]);
console.log([...asMap.keys()], asMap.size); // [ 1 ] 1

// Objects put whole-number keys first, in ascending order
console.log(Object.keys({ b: 1, 2: 1, 1: 1 })); // [ '1', '2', 'b' ]
```

**Stack or queue with an array?** `push` + `pop` is a fast stack. `push` + `shift` works as a queue, but `shift` can be O(n) because items move over.

**Which array methods change the original?**

| Change the original | Return something new |
|---|---|
| `push`, `pop`, `shift`, `splice`, `sort`, `reverse` | `map`, `filter`, `slice`, `concat`, `toSorted` |

**Shallow or deep copy?**

```ts
const user = { name: "Ana", tags: ["new"] };
const shallow = { ...user };
const deep = structuredClone(user);
user.tags.push("vip");
console.log(shallow.tags.length, deep.tags.length); // 2 1
```

### C. Trick questions

Guess the output before reading the comment.

**1. Objects compare by reference**

```ts
const p1 = { x: 1 };
const p2 = { x: 1 };
console.log(p1 === p2, p1 === p1); // false true
```

**2. `NaN` is not equal to itself**

```ts
const parsed = Number("abc");
console.log(parsed === parsed, Number.isNaN(parsed)); // false true
```

**3. Decimals are not exact.** For money, store whole cents.

```ts
console.log(0.1 + 0.2 === 0.3, 0.1 + 0.2); // false 0.30000000000000004
```

**4. `map(parseInt)`**

```ts
console.log(["1", "2", "3"].map(parseInt)); // [ 1, NaN, NaN ]
console.log(["1", "2", "3"].map(Number)); // [ 1, 2, 3 ]
```

`map` also passes the index, which `parseInt` uses as the number base.

**5. `var` in a loop**

```ts
const withVar: (() => number)[] = [];
for (var i = 0; i < 3; i++) withVar.push(() => i);

const withLet: (() => number)[] = [];
for (let j = 0; j < 3; j++) withLet.push(() => j);

console.log(withVar.map(f => f()), withLet.map(f => f())); // [ 3, 3, 3 ] [ 0, 1, 2 ]
```

`var` makes one shared variable. `let` makes a new one each time round.

**6. Losing `this`**

```ts
class Timer {
  seconds = 5;
  read() { return this?.seconds; }
  readArrow = () => this.seconds;
}
const timer = new Timer();
const { read, readArrow } = timer;
console.log(read(), readArrow()); // undefined 5
```

A normal method gets `this` from how it is *called*. An arrow function keeps `this` from where it was *created*.

**7. `const` does not freeze**

```ts
const list = [1];
list.push(2); // fine: same array
console.log(list); // [ 1, 2 ]
```

`readonly` is only checked while compiling. `Object.freeze` works at runtime, but only one level deep.

**8. An array lookup may lie about its type**

```ts
const colours: string[] = ["red"];
const missing = colours[5]; // type says string
console.log(missing); // undefined
```

The setting `noUncheckedIndexedAccess` makes the type `string | undefined`.

**9. `return` followed by a new line**

JavaScript adds a semicolon after a lone `return`, so the value on the next line is never returned. Start the value on the same line.

**10. `private` or `#private`?** `private` is only checked by TypeScript. `#name` is truly private at runtime.

### D. Errors: best practices

**In `catch`, treat the error as `unknown`,** because JavaScript can throw anything, even a string.

```ts
function getMessage(error: unknown): string {
  return error instanceof Error ? error.message : String(error);
}

function parseConfig(text: string): unknown {
  try {
    return JSON.parse(text);
  } catch (error) {
    throw new Error("Config is not valid JSON", { cause: error });
  }
}

try {
  parseConfig("{oops");
} catch (error) {
  console.log(getMessage(error)); // Config is not valid JSON
  console.log(error instanceof Error && error.cause instanceof SyntaxError); // true
}
```

**Custom errors** let callers react to a specific problem:

```ts
class NotFoundError extends Error {
  readonly id: number;
  constructor(id: number) {
    super(`Job ${id} not found`);
    this.name = "NotFoundError";
    this.id = id;
  }
}

try {
  throw new NotFoundError(7);
} catch (error) {
  if (error instanceof NotFoundError) {
    console.log(error.name, error.id); // NotFoundError 7
  } else {
    throw error; // not ours: pass it on
  }
}
```

| Do | Avoid |
|---|---|
| `throw new Error("...")` | `throw "text"`, which has no stack trace |
| Check with `instanceof` | `catch (e: any)` |
| Handle it, or throw it again | An empty `catch {}` |
| Add `{ cause: error }` when wrapping | Losing the original error |
| Return a `Result` union for expected failures | Exceptions for normal outcomes |
| `finally` for cleanup | `return` inside `finally`, which hides errors |

**Trick: a missing `await` skips your `catch`**

```ts
async function fails(): Promise<string> {
  throw new Error("network");
}

async function withoutAwait() {
  try {
    return fails(); // returned before it fails
  } catch {
    return "handled";
  }
}

async function withAwait() {
  try {
    return await fails();
  } catch {
    return "handled";
  }
}

async function main() {
  console.log(await withAwait()); // handled
  console.log(await withoutAwait().catch(() => "escaped")); // escaped
}
main();
```

**Trick: `forEach` does not wait for `async` functions.** Use `for...of` with `await` to go one at a time, or `Promise.all(items.map(...))` to run them together.

### E. More quick questions

- **What does `strict` do?** Turns on a group of checks. The most important is `strictNullChecks`, which makes you handle `null` and `undefined`.
- **Is `value!` safe?** No. It tells TypeScript "this is not null" without checking. Prefer a real check or `?.`.
- **What does `?.` do?** `user?.address?.city` gives `undefined` instead of crashing when something is missing.
- **`void` or `undefined`?** `void` means the return value should be ignored.
- **`{}` or `object` or `unknown`?** `{}` accepts almost anything except null and undefined, `object` accepts non-primitives, `unknown` accepts everything but needs checking.
- **`import type`?** Imports only types, so it disappears from the compiled code.

### Quick quiz

1. What is `"5" + 1`? What does TypeScript say about `"5" - 1`?
2. Is `[] === []` true?
3. Does `interface` exist at runtime?
4. Is a field typed `email?: string` the same as `email: string | undefined`?

<details><summary>Answers</summary>

1. `"51"`, because `+` joins text. `"5" - 1` is `4` in JavaScript, but TypeScript reports an error.
2. No, they are two different arrays. TypeScript also warns about this comparison.
3. No, so you cannot use `instanceof` with it. A class does exist at runtime.
4. No. With `?` the field can be left out. With `| undefined` it must be written, even if its value is `undefined`.

</details>

---

## Part 3: Coding questions

### Q1. Count words

```ts
function wordCounts(text: string): Map<string, number> {
  const counts = new Map<string, number>();
  for (const word of text.toLowerCase().split(/\s+/).filter(Boolean)) {
    counts.set(word, (counts.get(word) ?? 0) + 1);
  }
  return counts;
}

console.log(wordCounts("The cat and the dog").get("the")); // 2
```

### Q2. Two Sum

```ts
function twoSum(values: number[], target: number): [number, number] | null {
  const seen = new Map<number, number>();
  for (const [i, value] of values.entries()) {
    const match = seen.get(target - value);
    if (match !== undefined) return [match, i];
    seen.set(value, i);
  }
  return null;
}

console.log(twoSum([2, 7, 11, 15], 9)); // [ 0, 1 ]
```

**Trap:** `if (match)` would fail, because position `0` counts as false.

**Say:** "A Map makes this O(n) instead of O(n²)."

### Q3. Group items by a key

```ts
function groupBy<T>(items: T[], getKey: (item: T) => string): Record<string, T[]> {
  const groups: Record<string, T[]> = {};
  for (const item of items) {
    (groups[getKey(item)] ??= []).push(item);
  }
  return groups;
}

console.log(groupBy(["apple", "avocado", "bean"], s => s.charAt(0))); // { a: [ 'apple', 'avocado' ], b: [ 'bean' ] }
```

### Q4. Fetch data and handle errors

`fetch` does **not** throw on a 404 or 500, so check `response.ok`.

```ts
interface Job {
  id: number;
  title: string;
}

function isJob(value: unknown): value is Job {
  return (
    typeof value === "object" && value !== null &&
    "id" in value && typeof value.id === "number" &&
    "title" in value && typeof value.title === "string"
  );
}

async function getJob(url: string): Promise<Job> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`Request failed: ${response.status}`);
  const data: unknown = await response.json();
  if (!isJob(data)) throw new Error("Unexpected data");
  return data;
}

console.log(isJob({ id: 1, title: "Intern" }), isJob({ id: "1" })); // true false
```

**Say:** "Types disappear at runtime, so I check data that comes from outside."

### Q5. What prints first?

```ts
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
// Prints A, D, C, B
```

Normal code runs first, then promises, then timers.

### Q6. Run requests one by one or together?

Use `await Promise.all([a(), b()])` when the requests do not depend on each other. It is faster, but it rejects as soon as one fails. `Promise.allSettled` gives you every outcome.

---

## Part 4: Working with data (useful for analysts too)

Same task as a SQL `WHERE` + `GROUP BY` + `SUM`:

```ts
interface Sale {
  city: string;
  amount: number | null;
}

const sales: Sale[] = [
  { city: "Toronto", amount: 100 },
  { city: "Ottawa", amount: null },
  { city: "Toronto", amount: 50 },
  { city: "Ottawa", amount: 30 },
];

const totals: Record<string, number> = {};
for (const { city, amount } of sales) {
  if (amount === null) continue;
  totals[city] = (totals[city] ?? 0) + amount;
}

console.log(totals); // { Toronto: 150, Ottawa: 30 }
```

---

## Part 5: React basics

Only needed if the posting mentions React.

- **Component:** a function that returns what to show on screen.
- **Props:** inputs from the parent; read-only.
- **State:** data the component remembers. Changing it re-renders the component.
- **`useEffect`:** syncs with something outside React, such as a subscription.
- **`key` in lists:** a stable ID so React can track each item. Avoid using the index if the list can change.

```tsx
import { useState } from "react";

interface CounterProps {
  label: string;
}

export function Counter({ label }: CounterProps) {
  const [count, setCount] = useState(0);
  return (
    <button onClick={() => setCount(c => c + 1)}>
      {label}: {count}
    </button>
  );
}
```

**Trap:** never change state directly, as in `items.push(x)`. Create a new array: `setItems([...items, x])`.

---

## Practice set

1. Write `unique` to remove duplicates from an array of any type.
2. Write `isPalindrome(text)`, ignoring case and punctuation.
3. Write a `Shape` type (circle or rectangle) and an `area` function.
4. Write `updateStudent`, which takes a student and some changed fields, and returns a new student.

<details><summary>Answers</summary>

```ts
function unique<T>(items: T[]): T[] {
  return [...new Set(items)];
}
console.log(unique([3, 1, 3, 2])); // [ 3, 1, 2 ]

function isPalindrome(text: string): boolean {
  const cleaned = text.toLowerCase().replace(/[^a-z0-9]/g, "");
  return cleaned === [...cleaned].reverse().join("");
}
console.log(isPalindrome("A man, a plan, a canal: Panama")); // true

type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "rectangle"; width: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rectangle":
      return shape.width * shape.height;
  }
}
console.log(area({ kind: "rectangle", width: 2, height: 3 })); // 6

function updateStudent(student: Student, changes: Partial<Omit<Student, "id">>): Student {
  return { ...student, ...changes };
}
console.log(updateStudent({ id: 1, name: "Ana" }, { name: "Anna" })); // { id: 1, name: 'Anna' }
```

`Set` compares objects by reference, so `unique` will not merge two separate objects with the same contents.

</details>

---

## Study plan (about 9 days)

| Day | Study |
|---|---|
| 1 | Part 1: JavaScript basics |
| 2 | Part 2: interfaces, unions, narrowing |
| 3 | Part 2: generics, utility types |
| 4 | Deep dive A–B: types, data structures |
| 5 | Deep dive C–E: trick questions, errors |
| 6 | Q1–Q3 without looking |
| 7 | Q4–Q6: async code |
| 8 | Part 4, plus React if the job needs it |
| 9 | Practice set, timed; explain one project in 2 minutes |

**Good small project:** a co-op application tracker in TypeScript that adds jobs, filters by status and saves data. It gives you something real to discuss.

Next: [Python prep](python-interview-prep.md) · [SQL prep](sql-interview-prep.md)
