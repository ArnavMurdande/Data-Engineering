# Complete End-to-End SQL Preparation Guide

A comprehensive reference covering all 18 core SQL, Database Design, Data Warehousing, and Query Optimization topics—complete with engine cost/performance analysis, design reasoning, advantages and disadvantages, analogies, edge-case traps, and 34 practice scenarios (consolidated at the end with no answers).

## Guide Roadmap

| Part | Topics Covered |
| :--- | :--- |
| **Part 1** | 1. SQL Command Types · 2. Order of Execution · 3. All Data Types · 4. All Joins (Duplicates & `NULL`s) · 5. Set Operations · 6. `CASE` Statements |
| **Part 2** | 7. `GROUP BY` vs. `PARTITION BY` vs. `ORDER BY` + Ranking (`RANK`, `DENSE_RANK`, `ROW_NUMBER`) · 8. `OFFSET`, `LAG` & `LEAD` · 9. Views, Temp Tables, CTEs & Nested Queries · 10. `UPDATE` vs. `MERGE` · 11. `COMMIT` & `ROLLBACK` Tricks · 12. Triggers & Procedures |
| **Part 3** | 13. ACID Properties · 14. All Types of Keys · 15. Normalization (1NF–5NF, BCNF) · 16. Data Warehouse Grains · 17. SCD Types (0–6) · 18. Query Optimization, `EXPLAIN` & `EXPLAIN ANALYZE` |
| **Practice Bank** | All 34 Practice Questions (Part 1: Q1–Q10 · Part 2: Q1–Q12 · Part 3: Q1–Q12) — Questions Only |

---

# PART 1: Core Foundations, Joins, Set Operations & Branching

## 1. SQL Command Types (DDL, DML, DQL, DCL, TCL)

**Analogy:** Imagine managing a physical warehouse.
* **DDL** builds, remodels, or demolishes the building and shelves.
* **DML** puts boxes onto shelves, relabels them, or removes them.
* **DQL** walks through with a clipboard to inspect inventory without touching anything.
* **DCL** hands out or revokes employee keycards.
* **TCL** confirms a shipment is final or cancels it mid-loading.

| Category | Full Name | Core Commands | Auto-Commits? | Rollback Possible? |
| :--- | :--- | :--- | :--- | :--- |
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` | Yes (in MySQL/Oracle); Transactional in PostgreSQL/SQL Server | Generally No (except PostgreSQL/SQL Server) |
| **DML** | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | No (inside an explicit transaction) | Yes |
| **DQL** | Data Query Language | `SELECT` | N/A (read-only) | N/A |
| **DCL** | Data Control Language | `GRANT`, `REVOKE` | Yes (most engines) | Generally No |
| **TCL** | Transaction Control Language | `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET TRANSACTION` | Controls commits directly | Defines rollback boundaries |

### Reasoning, Advantages & Disadvantages
SQL separates commands into these five categories for **security isolation and engine safety**. A business analyst needs DQL (`SELECT`) without accidentally running DDL (`DROP TABLE`). Likewise, the database engine handles metadata locks (DDL) very differently from row-level locks (DML).

* **Advantage:** Granular permission control, cleaner auditing, and predictable locking behavior.
* **Disadvantage:** Mixing DDL inside a DML transaction causes silent **implicit commits** in engines like MySQL and Oracle, breaking rollback logic if you are unaware.

### Cost & Performance: `DELETE` vs. `TRUNCATE` vs. `DROP`
This is one of the highest-impact performance distinctions in SQL:

| Command | Category | How It Works Under the Hood | Speed & Cost | Triggers Fire? | Resets `IDENTITY` / `AUTO_INCREMENT`? |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `DELETE` | DML | Scans and deletes **row by row**, logging every deleted row in the transaction log. | **Slowest / Most Expensive** (high I/O and lock overhead). | Yes | No |
| `TRUNCATE` | DDL | Deallocates entire **data pages** in one shot; logs only page deallocations. | **Very Fast / Cheap** (minimal logging). | No | Yes |
| `DROP` | DDL | Deletes data pages **plus** table schema, indexes, constraints, and privileges. | **Fastest** (removes metadata completely). | No | Table no longer exists |

Use `DELETE` when you need a `WHERE` clause, triggers, or guaranteed rollback; use `TRUNCATE` when wiping a staging table clean at high speed.

---

## 2. SQL Order of Execution (With Shortcut)

SQL is **declarative**—you write *what* you want (`SELECT` first), but the engine executes clauses in a strict logical order so it can locate and shrink data before computing aggregates or sorting.

```text
+-------------------+      +-------------------+      +------------------------+
|   Base Relation   | ---> |  WHERE Predicate  | ---> |  GROUP BY Aggregation  |
|   (FROM / JOIN)   |      |  (Row Filtering)  |      |   (Bucket Collapsing)  |
+-------------------+      +-------------------+      +------------------------+
                                                                  |
                                                                  v
                           +-------------------+      +------------------------+
                           |   Projection /    | <--- |    HAVING Predicate    |
                           |    Result Set     |      |   (Group Filtering)    |
                           | (SELECT/ORDER/LIM)|      |                        |
                           +-------------------+      +------------------------+
```

Notice how the flow narrows the data at every step: the engine starts from the **Base Relation** (`FROM`), trims rows with the **WHERE Predicate**, buckets surviving rows during **GROUP BY Aggregation**, discards whole buckets with the **HAVING Predicate**, and only then builds the final **Projection / Result Set** (`SELECT`).

Expanding that core flow to every SQL clause gives the full 9-step order:

### Memory Shortcut: **F - J - W - G - H - S - D - O - L**
> **"Funny Jaguars Wear Green Hats Singing Daily Old Lyrics"**

| Execution Step | Clause | What the Engine Does | Cost Profile |
| :---: | :--- | :--- | :--- |
| **1** | `FROM` | Identifies base table(s) | Disk/memory read |
| **2** | `JOIN` / `ON` | Combines tables matching join conditions | Medium–Very High (depends on indexes & cardinality) |
| **3** | `WHERE` | Filters **individual rows** | Cheap if indexed; drastically cuts downstream cost |
| **4** | `GROUP BY` | Collapses rows into summary buckets | High (hashing or sorting) |
| **5** | `HAVING` | Filters **grouped buckets** (aggregates) | Medium (runs on already-grouped rows) |
| **6** | `SELECT` (+ Window Functions) | Evaluates column expressions, window functions, and creates **aliases** | Low–High (window functions add sorting) |
| **7** | `DISTINCT` | Removes duplicate output rows | High (requires sort or hash deduplication) |
| **8** | `ORDER BY` | Sorts the final result set | High ($O(N \log N)$ sort unless index-ordered) |
| **9** | `LIMIT` / `OFFSET` | Keeps only the requested slice of rows | Very Cheap (but large `OFFSET` still skips rows) |

### Reasoning, Advantages & Disadvantages
* **Why it works this way:** Imagine a table with 50 million orders. If SQL ran `SELECT` and `ORDER BY` before `WHERE`, it would calculate expressions and sort 50 million rows only to throw away 49.9 million of them. Filtering early saves massive CPU and RAM.
* **Why `SELECT` aliases fail in `WHERE`:** Because `WHERE` (Step 3) executes *before* `SELECT` (Step 6), the alias does not exist yet. `ORDER BY` (Step 8) runs *after* `SELECT`, so aliases work there.

```sql
-- FAILS: 'net_pay' does not exist when WHERE executes
SELECT salary - tax AS net_pay
FROM employees
WHERE net_pay > 50000;

-- WORKS: Repeat expression in WHERE; alias is valid in ORDER BY
SELECT salary - tax AS net_pay
FROM employees
WHERE (salary - tax) > 50000
ORDER BY net_pay DESC;
```

* **Advantage:** Forces logical filtering before expensive aggregation and sorting.
* **Disadvantage:** Counterintuitive for beginners coming from procedural languages (Python/Java), leading to alias errors and misplaced filters.

### Cost & Performance Rule
Always put non-aggregate filters in **`WHERE`**, never in **`HAVING`**. Putting `HAVING department = 'Sales'` forces the engine to group *every* department in the company first and throw away all other groups afterward, instead of discarding non-Sales rows at Step 3.

---

## 3. SQL Data Types (All Major Categories)

**Analogy:** Data types are shipping boxes. Packing a gold ring inside a refrigerator box wastes warehouse space, limits how many boxes fit on a truck (RAM pages), and slows down every delivery (query scan).

| Category | Common Types | Storage / Behavior | Ideal Use Case |
| :--- | :--- | :--- | :--- |
| **Exact Integer** | `TINYINT` (1B), `SMALLINT` (2B), `INT` (4B), `BIGINT` (8B) | Whole numbers only; exact | IDs, counts, quantities, ages |
| **Exact Decimal** | `DECIMAL(p,s)` / `NUMERIC(p,s)` | Fixed precision (`p` total digits, `s` after decimal) | Money, interest rates, financial balances |
| **Approximate Float** | `FLOAT` (4B), `DOUBLE` / `REAL` (8B) | Binary floating-point (IEEE 754); tiny rounding drift | Scientific measurements, sensor readings, coordinates |
| **Fixed String** | `CHAR(n)`, `NCHAR(n)` | Always allocates `n` characters (pads trailing spaces) | Fixed-length codes (`'IN'`, `'US'`, `'USD'`, PIN codes) |
| **Variable String** | `VARCHAR(n)`, `NVARCHAR(n)`, `TEXT` | Stores actual length + 1–2 bytes overhead (`N` = Unicode) | Names, emails, addresses, comments |
| **Date & Time** | `DATE`, `TIME`, `DATETIME`, `TIMESTAMP`, `TIMESTAMPTZ`, `INTERVAL` | Calendar/clock math; `TIMESTAMPTZ` normalizes to UTC | Birthdays, logs, audit trails, event scheduling |
| **Boolean** | `BOOLEAN` / `BIT` | `TRUE`, `FALSE`, or `NULL` | Flags (`is_active`, `is_verified`) |
| **Binary** | `BINARY`, `VARBINARY`, `BLOB` / `BYTEA` | Raw bytes | Password hashes, thumbnails, encrypted payloads |
| **Semi-Structured & Special** | `JSON`, `JSONB`, `XML`, `UUID`, `ARRAY`, `ENUM`, `GEOMETRY` | Nested documents, 128-bit IDs, spatial coordinates | API payloads, distributed IDs, GPS boundaries |

### Reasoning, Advantages & Disadvantages
* **Why `DECIMAL` AND `FLOAT` both exist:** `FLOAT` is fast in CPU hardware but cannot represent `0.1 + 0.2` cleanly in binary (`0.30000000000000004`). Using `FLOAT` for bank balances loses pennies at scale; `DECIMAL(12,2)` guarantees exact arithmetic at a slight CPU/storage cost.
* **Why `CHAR` AND `VARCHAR` both exist:** `CHAR(2)` avoids row-length recalculation when updating a 2-letter country code (no page splits). `VARCHAR` saves massive space when string lengths vary widely (e.g., emails from 10 to 80 chars).
* **Why `JSONB` beats `JSON` (PostgreSQL):** `JSON` stores an exact text copy (re-parsed on every query). `JSONB` stores decomposed binary data, supporting GIN indexes and fast key lookups, at a minor write-time overhead.
* **Why `UUID` vs. `BIGINT`:** `UUID` (16 bytes) lets distributed services generate unique IDs without hitting a central database, but random UUIDv4 values fragment B-Tree indexes (causing random disk writes) compared to sequential `BIGINT` (8 bytes).

### Cost & Performance Rules
1. **Pick the tightest type that fits future growth:** Storing an `INT` column as `BIGINT` doubles the column's memory and index footprint, fitting fewer rows per disk page.
2. **Never store numbers or dates as `VARCHAR`:** `'100'` sorts *before* `'20'` alphabetically, date arithmetic breaks, and implicit casting (`WHERE varchar_id = 123`) disables index lookups.
3. **Avoid storing huge `BLOB`s in hot transactional tables:** Store files in object storage (S3/ADLS) and keep only the URL string in SQL.

---

## 4. SQL Joins (All Types + Duplicates & `NULL` Traps)

**Analogy:** Joins stitch two spreadsheets together **horizontally** (adding columns) using a shared key—like matching a student roster with an exam scorecard by `student_id`.

```text
  INNER JOIN               LEFT JOIN                RIGHT JOIN               FULL OUTER JOIN
  (Overlap only)        (All Left + Overlap)     (Overlap + All Right)       (All of Both)

   (   [###]   )           ([###][###]   )          (   [###][###])          ([###][###][###])
   Left    Right           Left      Right          Left      Right          Left        Right
```

**INNER JOIN** keeps only the overlapping intersection of `Left Table` and `Right Table`, **LEFT JOIN** keeps all of `Left Table` plus matches from `Right Table`, **RIGHT JOIN** mirrors that for `Right Table`, and **FULL JOIN** keeps everything from both sides.

Beyond those four core joins, SQL has **additional join patterns** you must know:

| Join Type | What It Returns | Why It Exists (Reasoning) | Cost / Performance |
| :--- | :--- | :--- | :--- |
| **INNER JOIN** | Only matching rows from both tables. | Strict intersection; excludes orphans. | **Low–Medium** (smallest result set; optimizer can reorder tables freely). |
| **LEFT (OUTER) JOIN** | All left rows + matched right rows (`NULL` if unmatched). | Keep every primary entity (e.g., all customers, even with 0 orders). | **Medium** (must preserve all left rows; limits table reordering). |
| **RIGHT (OUTER) JOIN** | All right rows + matched left rows (`NULL` if unmatched). | Mirror of Left Join (rarely used in practice; rewriting as `LEFT JOIN` improves readability). | **Medium** (identical engine cost to `LEFT JOIN`). |
| **FULL (OUTER) JOIN** | All rows from both tables; `NULL`s on whichever side lacks a match. | Reconciliation and data-audit comparisons between two systems. | **High** (cannot drop unmatched rows from either side; usually requires Hash or Merge Join). |
| **CROSS JOIN** | Every row of A paired with every row of B ($M \times N$ rows). | Generating combinations (e.g., every Store $\times$ every Date for a calendar grid). | **Very High / Dangerous** ($10{,}000 \times 10{,}000 = 100\text{M}$ rows). |
| **SELF JOIN** | A table joined to itself using two aliases (`e` and `m`). | Hierarchical data (Employee $\to$ Manager) or comparing rows in the same table. | **Medium–High** (scans or probes the same table twice). |
| **NATURAL JOIN** | Auto-joins on **all** columns with identical names. | Typing shortcut in ad-hoc exploration. | **Dangerous in Prod** (adding a `created_at` column later silently changes the join key!). |
| **LEFT SEMI JOIN** (`EXISTS` / `IN`) | Left rows that have **at least one** match in Right—**without** multiplying left rows. | Check existence cleanly without duplicate fan-out. | **Very Fast** (stops scanning Right as soon as the **first** match is found). |
| **LEFT ANTI JOIN** (`NOT EXISTS` or `LEFT JOIN ... WHERE r.id IS NULL`) | Left rows that have **zero** matches in Right. | Finding orphans (e.g., customers who never placed an order). | **Fast** (`NOT EXISTS` short-circuits; `NOT IN` is dangerous if Right contains `NULL`!). |
| **NON-EQUI JOIN** | Joins using range operators (`BETWEEN`, inequality) instead of `=`. | Matching transactions to date ranges or salary brackets. | **High** (Hash Joins don't work on inequalities; falls back to Nested Loop or range Merge). |

### How the Engine Executes Joins (Physical Cost)
* **Nested Loop Join:** Loops through Table A and looks up matches in Table B. **Best when** Table A is small and Table B has an index on the join key.
* **Hash Join:** Builds an in-memory hash table on the smaller table and probes it with the larger table. **Best for** large, unindexed equi-joins (`=`). Spills to disk if RAM runs out.
* **Sort-Merge Join:** Sorts both tables on the join key and zips them together in one pass. **Best when** both inputs are already pre-sorted (e.g., clustered indexes).

### Critical Edge Cases: Duplicates & `NULL`s
Suppose **Table A** has `id = [1, 1, 2, NULL]` (4 rows) and **Table B** has `id = [1, 1, 1, 3, NULL]` (5 rows).

1. **Duplicate Fan-Out (Cartesian Multiplication):** Every matching duplicate in A pairs with every matching duplicate in B. Here, two `1`s in A $\times$ three `1`s in B = **$2 \times 3 = 6$ rows** of `(1, 1)`.
2. **`NULL` Never Equals `NULL`:** In SQL three-valued logic, `NULL = NULL` evaluates to `UNKNOWN`, not `TRUE`. So the `NULL` in A will **never** match the `NULL` in B in an `INNER`, `LEFT`, `RIGHT`, or `FULL` join!

| Join Type | Matching `1`s | Unmatched Left (`2`, `NULL`) | Unmatched Right (`3`, `NULL`) | Total Rows |
| :--- | :---: | :---: | :---: | :---: |
| `INNER JOIN` | 6 | 0 | 0 | **6** |
| `LEFT JOIN` | 6 | 2 (`(2, NULL)`, `(NULL, NULL)`) | 0 | **8** |
| `RIGHT JOIN` | 6 | 0 | 2 (`(NULL, 3)`, `(NULL, NULL)`) | **8** |
| `FULL OUTER JOIN` | 6 | 2 | 2 | **10** |
| `CROSS JOIN` | — | — | — | **$4 \times 5 = 20$** (pairs `NULL`s too) |

### The `ON` vs. `WHERE` Trap in `LEFT JOIN`
```sql
-- TRAP: Filtering right table in WHERE turns LEFT JOIN into INNER JOIN!
-- Customers with 0 orders have o.status = NULL, which fails the WHERE check.
SELECT c.name, o.order_id
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.status = 'Completed';

-- CORRECT: Filter right table inside ON to preserve all customers
SELECT c.name, o.order_id
FROM customers c
LEFT JOIN orders o
  ON c.id = o.customer_id
 AND o.status = 'Completed';
```

### The `NOT IN` + `NULL` Trap
Never use `WHERE id NOT IN (SELECT mgr_id FROM employees)` if `mgr_id` can contain `NULL`. `x NOT IN (1, 2, NULL)` expands to `x != 1 AND x != 2 AND x != NULL`, which evaluates to `UNKNOWN` for **every** row—returning **0 rows**! Always use `NOT EXISTS` instead.

---

## 5. Set Operations (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT` / `MINUS`)

**Analogy:** If Joins glue two sheets **side-by-side** (adding columns), Set Operations stack two sheets **vertically** (combining or comparing rows).

**Mandatory Rules:** Both `SELECT` queries must have the **exact same number of columns** and **compatible data types** in the same positional order. Output column names always come from the **first** `SELECT`.

| Operator | What It Returns | Deduplicates? | Engine Cost |
| :--- | :--- | :---: | :--- |
| `UNION ALL` | All rows from A stacked with all rows from B. | **No** | **Cheapest** ($O(N)$ pure streaming—zero sorting/hashing). |
| `UNION` | All rows from A and B with duplicates removed. | **Yes** | **Expensive** (full Sort or Hash Aggregate across combined rows). |
| `INTERSECT` | Only rows that exist in **both** A and B. | **Yes** | **Expensive** (Sort/Hash match + deduplication). |
| `EXCEPT` *(or `MINUS` in Oracle)* | Rows in A that do **not** appear in B. | **Yes** | **Expensive** (Sort/Hash anti-match + deduplication). |

### Worked Example (Including the `NULL` Twist!)
Let **Set A** = `{1, 1, 2, NULL}` and **Set B** = `{1, 3, NULL}`.

**Key Trap:** Unlike `JOIN`s, Set Operations treat `NULL` as **equal to `NULL`** when comparing or deduplicating!

* `A UNION ALL B` $\to$ `{1, 1, 2, NULL, 1, 3, NULL}` (7 rows)
* `A UNION B` $\to$ `{1, 2, 3, NULL}` (4 rows — both `NULL`s merge into one!)
* `A INTERSECT B` $\to$ `{1, NULL}` (2 rows — `NULL` matches `NULL`!)
* `A EXCEPT B` $\to$ `{2}` (1 row — both `1` and `NULL` are removed because they exist in B)

### Reasoning, Advantages & Disadvantages
* **Why both `UNION` and `UNION ALL` exist:** If you combine `orders_2025` and `orders_2026`, rows can never overlap. Running `UNION` forces the database to waste gigabytes of RAM sorting millions of rows just to check for duplicates that cannot exist. `UNION ALL` exists specifically to bypass that overhead.
* **Advantage:** Clean, readable vertical combination and exact row-level diffing (`EXCEPT`) across tables.
* **Disadvantage:** Column-order matching is purely positional—swapping `(first_name, last_name)` in the second query won't throw an error if both are strings; it silently corrupts your output!

---

## 6. `CASE` Statements

**Analogy:** A coin-sorting machine on a conveyor belt. Each row drops down slot by slot and exits through the **very first** slot it fits.

SQL provides two syntaxes:

```sql
-- 1. Simple CASE (equality checks on one column only — CANNOT match NULL!)
SELECT order_id,
       CASE status
         WHEN 'P' THEN 'Pending'
         WHEN 'S' THEN 'Shipped'
         ELSE 'Other'
       END AS status_label
FROM orders;

-- 2. Searched CASE (any boolean condition, ranges, multiple columns, IS NULL)
SELECT customer_id,
       CASE
         WHEN spend IS NULL THEN 'No Activity'
         WHEN spend >= 10000 THEN 'Platinum'
         WHEN spend >= 5000 THEN 'Gold'
         ELSE 'Standard'
       END AS tier
FROM customer_totals;
```

### Reasoning, Advantages & Disadvantages
* **Why `CASE` exists:** Standard SQL has no procedural `if/else` inside a `SELECT` expression. `CASE` brings conditional branching directly into set-based queries—making it ANSI-standard and portable across every database (unlike MySQL's `IF()` or Oracle's `DECODE()`).
* **Critical Rules:**
  1. **Short-circuiting:** Evaluation stops at the **first** `TRUE` condition. If you put `WHEN spend >= 5000` *before* `WHEN spend >= 10000`, nobody will ever reach Platinum!
  2. **Missing `ELSE` returns `NULL`:** Always include an explicit `ELSE` unless `NULL` is intentional.
  3. **Single output data type:** Every `THEN` / `ELSE` branch must resolve to compatible types (mixing text and integers causes a conversion error or unexpected cast).
* **Advantage:** Eliminates multiple table scans via **Conditional Aggregation** (pivoting rows into columns in one pass).
* **Disadvantage:** Overusing complex `CASE` logic inside `WHERE` or `JOIN` clauses ruins index usage.

### Power Pattern & Performance Impact
**Single-Pass Conditional Aggregation (Huge Performance Win):**
Instead of hitting the `orders` table 3 times (once per status), scan it **once**:

```sql
SELECT region,
       COUNT(*) AS total_orders,
       SUM(CASE WHEN status = 'Completed' THEN amount ELSE 0 END) AS completed_rev,
       SUM(CASE WHEN status = 'Refunded'  THEN amount ELSE 0 END) AS refunded_rev
FROM orders
GROUP BY region;
```

**Cost Rules:**
* **`CASE` in `SELECT`:** Very cheap (CPU-only evaluation per row). Put the **most frequent** condition first to maximize short-circuit speed.
* **`CASE` in `WHERE` / `JOIN`:** Expensive—wrapping an indexed column in `CASE` breaks **SARGability** (Search Argument Ability), forcing a Full Table Scan instead of an Index Seek. Rewrite with plain `AND` / `OR` logic whenever possible.

---

# PART 2: Analytics, Modular Queries, Upserts, Transactions & Programmability

## 7. `GROUP BY` vs. `PARTITION BY` vs. `ORDER BY` + Ranking Functions

**Analogy:** Imagine a school with 5 classrooms.
* **`GROUP BY`** closes the classroom doors and hands you **5 summary slips**—one average score per room. Individual students vanish.
* **`PARTITION BY`** keeps every student at their desk and writes the classroom average in the **corner of each student's paper**. Every row survives.
* **`ORDER BY`** lines people up from highest to lowest—either at the very end of the query (global sort) or inside each classroom (`OVER (PARTITION BY ... ORDER BY ...)`).

```text
   Aggregate Function (GROUP BY)            Window Function (PARTITION BY)
   -----------------------------            ------------------------------
   [ Row 1 ] \                              [ Row 1 ] ---> [ Result Row 1 ]
   [ Row 2 ]  \                             [ Row 2 ] ---> [ Result Row 2 ]
   [ Row 3 ] --+---> [ 1 Summary Row ]      [ Row 3 ] ---> [ Result Row 3 ]
   [ Row 4 ]  /                             [ Row 4 ] ---> [ Result Row 4 ]
   [ Row 5 ] /                              [ Row 5 ] ---> [ Result Row 5 ]
   (Collapses 5 rows into 1 row)            (Preserves all 5 rows 1-for-1)
```

An **Aggregate function** with `GROUP BY` collapses multiple input rows into a single result row per group, whereas a **Window function** with `PARTITION BY` evaluates across the partition while returning individual result rows one-for-one.

| Clause | Row Count Changed? | Execution Step | Primary Job |
| :--- | :---: | :---: | :--- |
| `GROUP BY` | **Yes** (collapses to 1 row per group) | Step 4 (before `HAVING` and `SELECT`) | Produce summary tables and rollups |
| `PARTITION BY` (inside `OVER`) | **No** (1-to-1 row preservation) | Step 6 (`SELECT`) | Compute group metrics alongside row-level details |
| `ORDER BY` (query-level) | **No** | Step 8 (near the very end) | Sort final output for presentation |
| `ORDER BY` (inside `OVER`) | **No** | Step 6 (`SELECT`) | Define row sequence for rankings, running totals, and offsets |

### Ranking Functions: `ROW_NUMBER()` vs. `RANK()` vs. `DENSE_RANK()`

Consider four employees in Engineering with salaries `100k`, `90k`, `90k`, `80k`:

```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn,
       RANK()       OVER (ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS drnk
FROM employees;
```

| `name` | `salary` | `ROW_NUMBER()` | `RANK()` | `DENSE_RANK()` |
| :--- | :---: | :---: | :---: | :---: |
| Aanya | 100,000 | 1 | 1 | 1 |
| Rohan | 90,000 | 2 | 2 | 2 |
| Kabir | 90,000 | 3 | 2 | 2 |
| Meera | 80,000 | **4** | **4** *(skips 3)* | **3** *(no gap)* |

#### Why Do People Use `RANK()` When `DENSE_RANK()` Feels Better?
Each function solves a completely different business question—using the wrong one returns the wrong answer:

* **Why `RANK()` exists (Positional Truth / Olympic Podiums):** If two runners tie for 2nd place (Silver), there is **no Bronze medal**—the next runner finishes **4th**, because 3 runners beat them. `RANK()` preserves exact headcount distance (`rank - 1` always equals the exact number of people strictly ahead of you). Use it for competition standings, percentile cutoffs, and strict Top-N headcount quotas (e.g., "Award bonuses to the top 3 performers"—if 2 tie for 2nd, you already have 3 winners, so 4th gets nothing).
* **Why `DENSE_RANK()` exists (Distinct Tier Levels):** Use it when gaps break the question—such as *"Find the 3rd highest distinct salary."* With `RANK()`, Meera (`80,000`) gets rank `4`, so `WHERE rnk = 3` returns **zero rows**! With `DENSE_RANK()`, Meera gets `3`.
* **Why `ROW_NUMBER()` exists (Strict Uniqueness & Deduplication):** Assigns a unique sequential integer even on ties. Essential for picking **exactly one** row per group (e.g., latest transaction per user) or breaking ties deterministically by adding a tiebreaker column (`ORDER BY salary DESC, emp_id ASC`).
* **Bonus — `NTILE(n)`:** Splits sorted rows into `n` roughly equal buckets (e.g., `NTILE(4)` for quartiles). Note: ties can land in different buckets if a bucket boundary falls between them.

### Critical Traps, Reasoning & Performance

* **Trap 1 — Hidden Running Total Frame:** Adding `ORDER BY` inside `SUM(amount) OVER (PARTITION BY dept ORDER BY sale_date)` changes the default window frame to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. If two sales share the exact same `sale_date`, `RANGE` adds **both** tied rows together at once; switch to `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` if you want strict row-by-row accumulation.
* **Trap 2 — Filtering Window Results:** Because window functions execute at Step 6 (`SELECT`), you cannot put `WHERE rn = 1` in the same query. Wrap it in a CTE/subquery (or use `QUALIFY rn = 1` in Databricks, Snowflake, or BigQuery).
* **Cost & Performance:**
  * `GROUP BY` can often use a **Hash Aggregate** ($O(N)$ memory pass, no sort required).
  * `PARTITION BY` + `ORDER BY` inside `OVER()` almost always forces an **$O(N \log N)$ Sort** on `(partition_col, order_col)`.
  * **Optimization Trick:** If you compute 4 window functions in one query, give them the **exact same** `PARTITION BY ... ORDER BY ...` clause whenever possible—the optimizer sorts the data **once** and feeds all 4 functions in a single pass. Different sort orders trigger multiple separate sorts.
  * **Index Synergy:** A composite index on `(partition_col, order_col)` allows the engine to stream window functions with zero in-memory sorting.

---

## 8. `OFFSET`, `LAG` & `LEAD`

In SQL, "offset" refers to two distinct mechanisms: **Query Pagination (`LIMIT ... OFFSET`)** and **Window Offset Functions (`LAG` / `LEAD`)**. Both carry major performance implications.

### A. Window Offset Functions: `LAG()` & `LEAD()`

**Analogy:** Standing in a queue and peeking over the shoulder of the person `N` spots behind you (`LAG`) or `N` spots ahead of you (`LEAD`) without leaving your place.

```text
Year | Qtr | current_bonus | LAG(bonus, 4) [shifts DOWN 4] | LEAD(bonus, 4) [shifts UP 4]
-----+-----+---------------+-------------------------------+-----------------------------
2017 | Q1  |    100        |  NULL                         |  120  (from 2018 Q1)
2017 | Q2  |    110        |  NULL                         |  130  (from 2018 Q2)
2017 | Q3  |    105        |  NULL                         |  125  (from 2018 Q3)
2017 | Q4  |    150        |  NULL                         |  170  (from 2018 Q4)
2018 | Q1  |    120        |  100  (from 2017 Q1)          |  140  (from 2019 Q1)
2018 | Q2  |    130        |  110  (from 2017 Q2)          |  155  (from 2019 Q2)
2018 | Q3  |    125        |  105  (from 2017 Q3)          |  145  (from 2019 Q3)
2018 | Q4  |    170        |  150  (from 2017 Q4)          |  200  (from 2019 Q4)
2019 | Q1  |    140        |  120  (from 2018 Q1)          |  NULL
2019 | Q2  |    155        |  130  (from 2018 Q2)          |  NULL
2019 | Q3  |    145        |  125  (from 2018 Q3)          |  NULL
2019 | Q4  |    200        |  170  (from 2018 Q4)          |  NULL
```

Above, `LAG(current_bonus, 4)` pulls each quarter's value down 4 rows into `previous_bonus` (producing `NULL` for all four quarters of 2017 because no prior year exists), while `LEAD(current_bonus, 4)` pulls values up 4 rows into `next_bonus` (producing `NULL` for 2019).

```sql
SELECT year, quarter,
       current_bonus,
       LAG(current_bonus, 4, 0)  OVER (ORDER BY year, quarter) AS prev_year_bonus,
       LEAD(current_bonus, 4, 0) OVER (ORDER BY year, quarter) AS next_year_bonus
FROM quarterly_bonuses;
```

* **Syntax:** `LAG(column, offset, default_if_null) OVER (PARTITION BY ... ORDER BY ...)`
  * `offset` defaults to `1`.
  * `default_if_null` defaults to `NULL` (useful to pass `0` for delta math like `sales - LAG(sales, 1, 0)`).
* **Related Functions (`FIRST_VALUE` / `LAST_VALUE`):**
  * **Trap:** `LAST_VALUE(col) OVER (PARTITION BY dept ORDER BY dt)` only sees up to the **current row** due to the default frame! Always add `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` when using `LAST_VALUE`.

#### Reasoning, Advantages & Disadvantages (`LAG` / `LEAD`)
* **Why introduced:** Before window functions, comparing today's stock price to yesterday's required a **Self-Join** (`ON t1.day = t2.day + 1`), which broke on weekends/holidays (missing dates) and scanned the table twice.
* **Advantage:** Handles irregular gaps effortlessly (just sorts existing rows), stays readable, and calculates MoM/YoY growth, session gaps, and churn streaks in a single pass.
* **Disadvantage:** Requires sorting the partition first; if `ORDER BY` has ties, the choice of which row is "previous" becomes non-deterministic unless you add a unique tiebreaker.
* **Cost & Performance:** **Much faster than a Self-Join.** Runs in a single $O(N \log N)$ sort plus an $O(N)$ linear streaming pass (keeping only `offset` rows buffered in memory).

---

### B. Query Pagination: `LIMIT ... OFFSET` vs. Keyset Pagination

```sql
-- Standard OFFSET pagination (Page 5,001 with 20 rows per page)
SELECT id, created_at, amount
FROM orders
ORDER BY id
LIMIT 20 OFFSET 100000;

-- Keyset (Cursor) pagination (Fast alternative)
SELECT id, created_at, amount
FROM orders
WHERE id > 100000
ORDER BY id
LIMIT 20;
```

* **Reasoning:** `OFFSET` makes it trivial for UIs to jump straight to "Page 42".
* **Hidden Cost Trap:** `OFFSET 100000 LIMIT 20` does **not** jump to row 100,001. The engine must read, sort, and throw away the first 100,000 rows every single time ($O(N)$ degradation—Page 5,000 is thousands of times slower than Page 1). Worse, if a new row is inserted while the user clicks "Next Page", rows shift and users see **duplicates or skipped items**.
* **When to use which:** Use `OFFSET` only for small datasets or admin UIs needing random page jumps. Use **Keyset Pagination** (`WHERE id > last_id`) for infinite feeds, APIs, and large tables—it executes an $O(\log N)$ Index Seek in constant time regardless of page depth.

---

## 9. Views, Materialized Views, Temp Tables, CTEs & Nested Queries

**Analogy:** Think of preparing a complex dish:
* **View:** A saved recipe card—zero ingredients stored, re-cooked fresh every time you order.
* **Materialized View:** A meal-prepped box in the fridge—served instantly, but gets stale until you re-cook (refresh) it.
* **Temporary Table:** A prep bowl on your counter—holds intermediate results during your cooking session, can be indexed for fast lookups, tossed when you leave the kitchen.
* **CTE (`WITH`):** A sticky note for a single dish—makes the recipe easy to read, gone the second that query finishes.
* **Nested Query (Subquery):** Writing a sub-recipe inline inside parentheses—compact for tiny steps, unreadable when stacked 4 levels deep.

| Feature | View (Standard) | Materialized View | Temp Table (`#temp` / `CREATE TEMP TABLE`) | CTE (`WITH`) | Nested Query (Subquery) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Stores Data on Disk?** | No (stores SQL query only) | **Yes** (physical snapshot) | **Yes** (tempdb / session disk) | No (usually inlined; optional cache) | No |
| **Lifetime / Scope** | Permanent (database-wide) | Permanent (until dropped) | Current session (or Global `##temp`) | **Single query** only | **Single query** only |
| **Data Freshness** | Always real-time | Stale until `REFRESH` | Static snapshot at creation | Real-time | Real-time |
| **Can Add Indexes?** | No *(except Indexed Views in SQL Server)* | **Yes** | **Yes** (huge speed boost) | No | No |
| **Supports Recursion?** | No | No | Manually via loops | **Yes** (Recursive CTEs) | No |
| **Best Performance Use** | Abstraction / security, NOT speed | Heavy BI dashboards on slow aggregations | Multi-step ETL where intermediate data is reused 2+ times | Clean readability, window filtering, hierarchies | Simple `EXISTS` / scalar checks |

### Reasoning, Deep Traps & Performance Breakdown

1. **Views vs. Materialized Views:**
   * **Why Standard Views exist:** Security (hide `salary` column from HR interns by exposing only a View) and schema abstraction (rename underlying columns without breaking downstream reports).
   * **Trap:** Stacking Views on top of Views ("View-on-View-on-View") hides massive joins from developers and forces the engine to re-compute huge scans on every hit. Use a **Materialized View** when reads vastly outnumber writes and slight staleness (e.g., hourly refresh) is acceptable.
2. **CTEs vs. Temp Tables (The #1 Performance Mistake):**
   * **The CTE Re-Execution Myth:** Many developers assume a CTE runs once and caches its result in RAM. In SQL Server, MySQL, and modern PostgreSQL (12+, unless `AS MATERIALIZED` is specified), the optimizer **inlines** the CTE like a macro. If you join an expensive CTE to itself 3 times, the database may execute that expensive query **3 separate times**!
   * **When Temp Tables crush CTEs:** When you need an intermediate dataset across multiple queries, when you reference the intermediate result multiple times, or when you have a 5-step pipeline where the optimizer loses accurate row-count estimates (cardinality estimation drift). Writing Step 2 into an indexed **Temp Table** forces real statistics to be calculated, giving Steps 3–5 an optimal execution plan.
   * **Disadvantage of Temp Tables:** Incurs write I/O (`tempdb` contention under high concurrency) and DDL overhead; overkill for small single-pass queries.
3. **Nested Queries: Non-Correlated vs. Correlated Subqueries:**
   * **Non-Correlated:** Inner query runs independently **once**, returns a value/list, and the outer query uses it. Cheap.
   * **Correlated:** Inner query references a column from the outer query (`WHERE o.cust_id = c.cust_id`). Conceptually, it runs **once per outer row** ($O(N \times M)$ disaster on large tables!). Modern optimizers try to rewrite correlated `EXISTS` into a fast **Semi-Join**, but complex correlated subqueries inside `SELECT` lists often defeat optimization—rewrite them as `JOIN`s or Window Functions.
4. **Recursive CTEs (Unique Superpower):**
   * Built with two parts glued by `UNION ALL`: an **Anchor Member** (starting row, e.g., the CEO) and a **Recursive Member** (joins back to the CTE to walk down the org chart). Always include a depth guard (`WHERE depth < 20`) to prevent infinite loops on cyclic data!

---

## 10. `UPDATE` vs. `MERGE` (UPSERT)

**Analogy:** Updating a contact list on your phone from a colleague's CSV file.
* **`UPDATE`** only edits phone numbers for contacts you already have—you must run a separate `INSERT` for brand-new people and a separate `DELETE` for removed people.
* **`MERGE`** compares the CSV against your phone **in one pass**: edits existing contacts, adds new ones, and optionally deletes obsolete ones simultaneously.

```sql
MERGE INTO target_customers AS t
USING staging_customers AS s
  ON t.customer_id = s.customer_id
WHEN MATCHED AND (t.email <> s.email OR t.tier <> s.tier) THEN
  UPDATE SET t.email = s.email, t.tier = s.tier, t.updated_at = CURRENT_TIMESTAMP
WHEN NOT MATCHED THEN
  INSERT (customer_id, email, tier, updated_at)
  VALUES (s.customer_id, s.email, s.tier, CURRENT_TIMESTAMP)
WHEN NOT MATCHED BY SOURCE THEN
  DELETE; -- Optional: removes target rows absent from staging
```

### Reasoning, Advantages & Disadvantages

| Aspect | `UPDATE` (with `INSERT`/`DELETE` separately) | `MERGE` |
| :--- | :--- | :--- |
| **Why It Exists** | Direct, surgical modification of existing rows. | Eliminates multi-pass ETL syncs and guarantees atomic single-statement UPSERTs. |
| **Table Scans / I/O** | 2–3 separate passes if doing sync (Update pass + Insert pass + Delete pass). | **1 joined pass** across source and target. |
| **Duplicate Source Keys** | `UPDATE ... FROM` silently picks an arbitrary duplicate row (dangerous!). | **Throws a hard error** if multiple source rows match the same target row (protects integrity, requires pre-deduplication). |
| **Concurrency / Locking** | Lighter, predictable row locks on simple keyed updates. | Heavier lock footprint; prone to race conditions/deadlocks in high-concurrency OLTP (especially SQL Server without `HOLDLOCK`). |
| **Readability & Support** | Universal across every SQL dialect. | ANSI standard (Oracle, SQL Server, PostgreSQL 15+, Databricks Delta, Snowflake); MySQL uses `INSERT ... ON DUPLICATE KEY UPDATE` instead. |

### Cost & Performance Rules
1. **Always add a change-detection guard to `WHEN MATCHED`:** Notice `AND (t.email <> s.email OR t.tier <> s.tier)` above (using `IS DISTINCT FROM` if columns are nullable). Without it, `MERGE` blindly rewrites unchanged rows—bloating transaction logs, fragmenting indexes, and firing `UPDATE` triggers unnecessarily.
2. **Pre-deduplicate the source:** Wrap `staging_customers` in a CTE with `ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY updated_at DESC) = 1` before merging so duplicate staging records never crash the pipeline.
3. **OLTP vs. OLAP choice:** For single-row real-time app upserts, PostgreSQL's `INSERT ... ON CONFLICT DO UPDATE` or MySQL's `ON DUPLICATE KEY UPDATE` is safer and faster than `MERGE`. For batch ETL pipelines (and Delta Lake / Data Warehouses), `MERGE` is the gold standard.

---

## 11. `COMMIT`, `ROLLBACK` & `SAVEPOINT` (Plus Trick Scenarios)

**Analogy:** Editing a contract in a draft folder.
* `BEGIN TRANSACTION` opens a private draft copy.
* `SAVEPOINT sp1` drops a bookmark mid-draft.
* `ROLLBACK TO sp1` hits Ctrl+Z back to that bookmark without losing earlier edits.
* `ROLLBACK` shreds the entire draft.
* `COMMIT` signs and publishes the contract permanently—Ctrl+Z can never undo it now.

```sql
BEGIN TRANSACTION;

INSERT INTO accounts (id, balance) VALUES (1, 1000);
SAVEPOINT after_first_insert;

UPDATE accounts SET balance = balance - 500 WHERE id = 1;
-- Oops! Undo only the UPDATE, keep the INSERT:
ROLLBACK TO SAVEPOINT after_first_insert;

COMMIT; -- Account 1 is permanently saved with balance = 1000
```

### The 6 Classic Interview Trick Questions

| Trick Scenario | What Actually Happens? |
| :--- | :--- |
| **1. `ROLLBACK` with NO `COMMIT` and NO `BEGIN` (Default Autocommit Mode)** | **In MySQL, PostgreSQL, SQL Server:** Autocommit is **ON** by default. Every individual `INSERT`/`UPDATE`/`DELETE` auto-commits the millisecond it finishes. Running `ROLLBACK` afterward does **nothing**—your prior DML is already permanent! |
| **2. `ROLLBACK` with NO `COMMIT` when Autocommit is OFF (or inside `BEGIN`)** | **In Oracle (Autocommit OFF by default) or after `BEGIN`:** `ROLLBACK` undoes **every** uncommitted DML statement all the way back to `BEGIN` (or session start if you never committed). |
| **3. Running DDL (`CREATE`, `ALTER`, `TRUNCATE`) mid-transaction, then `ROLLBACK`** | **MySQL & Oracle:** DDL forces an **implicit `COMMIT`** immediately before running! All DML written *before* the DDL is permanently saved and **cannot** be rolled back. **PostgreSQL & SQL Server:** DDL is transactional, so `ROLLBACK` undoes *both* the DML and the DDL! |
| **4. `ROLLBACK` executed right after `COMMIT`** | **Nothing happens.** Once `COMMIT` writes to the Write-Ahead Log (WAL), the transaction closes. You need a compensating transaction (e.g., an opposing `UPDATE`) or a point-in-time backup restore to revert it. |
| **5. `ROLLBACK TO SAVEPOINT sp1` followed by session disconnect** | Rolling back to a savepoint does **NOT** commit the earlier work—the transaction is still open! If the client crashes or disconnects before calling `COMMIT`, the engine automatically rolls back the **entire** transaction (including work before `sp1`). |
| **6. Nested `BEGIN` inside `BEGIN` in SQL Server vs. PostgreSQL** | In SQL Server, a single `ROLLBACK` rolls back **all** nested transaction levels to `0` (`@@TRANCOUNT = 0`), whereas `COMMIT` only decrements the counter by 1 until it hits `0`. PostgreSQL uses `SAVEPOINT` for true nested rollback behavior. |

### Cost & Performance
* **Long-running transactions kill concurrency:** Every uncommitted write holds exclusive row locks (blocking other writers) and prevents the engine from cleaning up old row versions (MVCC bloat / Undo tablespace exhaustion).
* **Rolling back is expensive:** Undoing a 5-million-row `DELETE` requires reading the Undo Log backward and re-inserting all 5 million rows plus index entries—often taking **longer** than the original `DELETE`.
* **Best Practice:** Keep transactions short, never wait for user input or external API calls inside an open transaction, and commit huge bulk DMLs in chunks (e.g., 10,000–50,000 rows per batch).

---

## 12. Triggers, Stored Procedures & Functions

**Analogy:** Think of a smart home:
* **Stored Procedure:** A wall button labeled "Movie Night"—you explicitly press it, and it dims the lights, lowers the blinds, and starts the projector in sequence.
* **Trigger:** A motion sensor—nobody presses it; opening the door automatically flips the hallway light on behind the scenes.
* **User-Defined Function (UDF):** A thermometer on the wall—you read a single computed value from it, and checking the temperature must never rearrange your furniture.

| Feature | Stored Procedure | Trigger | User-Defined Function (UDF) |
| :--- | :--- | :--- | :--- |
| **How Executed** | Explicitly invoked (`CALL` / `EXEC`) | Fires **automatically** on DDL/DML events (`BEFORE`/`AFTER` `INSERT`/`UPDATE`/`DELETE`) | Called inline inside `SELECT`, `WHERE`, `JOIN` |
| **Returns a Value?** | Optional (`OUT` params or result sets) | No | **Mandatory** (scalar value or table) |
| **Can Modify Tables (DML)?** | Yes | Yes | Generally **No** (read-only / pure computation) |
| **Can Use `COMMIT` / `ROLLBACK`?** | Yes | **No** (runs inside the triggering statement's transaction) | **No** |
| **Can Accept Parameters?** | Yes (`IN`, `OUT`, `INOUT`) | No (reads special `NEW`/`OLD` or `INSERTED`/`DELETED` virtual tables) | Yes (`IN` only) |

### Reasoning, Advantages & Disadvantages

#### 1. Stored Procedures
* **Why introduced:** Minimize chatty network traffic between application servers and databases—sending 1 `CALL process_order(101)` over the wire instead of 12 separate SQL round-trips.
* **Advantages:**
  * **Execution Plan Caching:** Parsed and compiled once, reused across calls.
  * **Security Encapsulation:** Grant `EXECUTE` on a procedure without granting raw `UPDATE`/`DELETE` rights on sensitive base tables (also mitigates SQL injection when parameterized).
* **Disadvantages:**
  * Hard to unit-test, debug, and version-control compared to application code.
  * **Vendor Lock-in:** Heavy T-SQL (SQL Server) or PL/SQL (Oracle) logic is painful to migrate.
  * **Scaling Bottleneck:** Moves business logic onto the single database CPU (expensive vertical scaling) rather than cheap horizontally scaled app servers.

#### 2. Triggers
* **Why introduced:** Guarantee database-level invariants—such as tamper-proof audit logging—even if someone edits a table directly via a CLI tool and bypasses the application layer.
* **Advantages:** Impossible to forget or bypass; automatically tracks `OLD` vs. `NEW` values for audit history.
* **Disadvantages & Cost Traps:**
  * **Silent Row-by-Row Performance Killer:** A `FOR EACH ROW` trigger on a table receiving a 1-million-row bulk `INSERT` executes **1,000,000 times** inside the same transaction! Prefer `FOR EACH STATEMENT` triggers (or SQL Server's set-based `INSERTED`/`DELETED` tables) for bulk workloads.
  * **Invisible Side Effects & Cascading Loops:** Trigger A updates Table B, which fires Trigger B, which updates Table A $\to$ infinite recursion or mysterious deadlocks that are brutal to debug.

#### 3. User-Defined Functions (Scalar UDF Cost Warning)
* **Cost Trap — RBAR (Row-By-Agonizing-Row):** Putting a Scalar UDF in a `SELECT` or `WHERE` clause (`WHERE dbo.calc_tax(amount) > 50`) forces many engines to invoke the function once per row sequentially, disabling parallelism and destroying index seeks. Prefer inline SQL expressions or **Inline Table-Valued Functions (iTVFs)**, which the optimizer merges directly into the main query plan.

---

# PART 3: Architecture, Data Modeling, Data Warehousing & Query Optimization

## 13. ACID Properties & Transaction Isolation Levels

**Analogy:** Transferring ₹10,000 from Account A to Account B. The bank cannot deduct money from A without crediting B, cannot allow negative balances if overdraft is disabled, cannot let two simultaneous withdrawals spend the same ₹10,000 twice, and cannot forget the transfer if the server loses power one second after saying "Success."

| Property | Meaning | How the Engine Enforces It | What Failure It Prevents |
| :--- | :--- | :--- | :--- |
| **A — Atomicity** | **All or nothing.** Every statement in the transaction succeeds, or all of them undo completely. | Undo Log (reverts partial changes on error or `ROLLBACK`). | Half-finished transfers (money debited from A, never credited to B). |
| **C — Consistency** | Every transaction moves the database from one **valid state** to another valid state. | Constraints (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `NOT NULL`, `UNIQUE`) + application rules. | Violated invariants (e.g., negative stock count or orphaned order pointing to a deleted customer). |
| **I — Isolation** | Concurrent transactions execute as if running **alone**, without exposing half-baked work to each other. | Row/table locks and MVCC (Multi-Version Concurrency Control). | Race conditions, double-spending, and reading uncommitted garbage. |
| **D — Durability** | Once `COMMIT` returns success, data survives crashes, reboots, and power loss permanently. | WAL (Write-Ahead Log) flushed to disk (`fsync`). | Losing confirmed orders when the database server crashes immediately after commit. |

### The 3 Concurrency Phenomena & 4 Isolation Levels
**Isolation** is a dial between **data accuracy** and **system speed**. Turning isolation down increases throughput but exposes three read anomalies:

* **Dirty Read:** Reading uncommitted changes from another transaction that later rolls back (reading data that never existed).
* **Non-Repeatable Read:** Running `SELECT balance FROM accounts WHERE id = 1` twice in the same transaction and getting two different numbers because another transaction updated and committed row 1 in between.
* **Phantom Read:** Running `SELECT COUNT(*) FROM orders WHERE amount >= 500` twice in the same transaction and getting different counts because another transaction **inserted** or **deleted** matching rows in between.

| Isolation Level | Dirty Read? | Non-Repeatable Read? | Phantom Read? | Throughput / Lock Cost | Default Engine Example |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `READ UNCOMMITTED` | Possible | Possible | Possible | **Fastest** (almost no read locks) | Rarely used |
| `READ COMMITTED` | Prevented | Possible | Possible | **High** (short read locks or per-statement snapshot) | **PostgreSQL, Oracle, SQL Server** |
| `REPEATABLE READ` | Prevented | Prevented | Possible *(Prevented in PostgreSQL & MySQL InnoDB)* | **Medium** (transaction-length snapshot / gap locks) | **MySQL (InnoDB)** |
| `SERIALIZABLE` | Prevented | Prevented | Prevented | **Slowest** (heavy range locks or serialization aborts/retries) | Financial ledgers only |

### Reasoning, Advantages & Disadvantages
* **Why ACID exists:** Early file-based systems corrupted data whenever two users edited the same file simultaneously or power cut mid-write. ACID gives relational databases mathematical reliability for financial, inventory, and booking workloads.
* **Advantage:** Zero silent corruption, predictable recovery after crashes, and safe multi-user concurrency.
* **Disadvantage:** Strict Durability (`fsync` per commit) and high Isolation (`SERIALIZABLE`) limit horizontal write scaling—which is why analytical data lakes and certain NoSQL stores relax ACID into eventual consistency when absolute real-time strictness is unnecessary.

### Cost & Performance Rules
1. **Stay on `READ COMMITTED` unless business logic demands stricter guarantees:** Raising isolation to `SERIALIZABLE` globally triggers frequent deadlocks and serialization retries under heavy load.
2. **Batch commits to reduce Durability I/O:** Running 10,000 individual auto-committed `INSERT`s forces 10,000 WAL disk flushes (`fsync`). Wrapping them in one transaction flushes the WAL **once**—often $50\times$ faster.

---

## 14. All Types of Keys

**Analogy:** Identifying employees at a company. An employee's badge number (`emp_id`), corporate email, and government PAN card each uniquely identify the person. HR prints the badge number on every paycheck and access log (Primary Key), keeps the email unique in the directory (Unique/Alternate Key), and references that badge number on the IT laptop-assignment sheet (Foreign Key).

```text
+---------------------------+                   +---------------------------+
|     Customers Table       |                   |       Orders Table        |
|    (Referenced Table)     |                   |    (Referencing Table)    |
+---------------------------+                   +---------------------------+
| [PK] Customer ID          | <================ | [FK] Customer ID          |
|      Name                 |   Referential     | [PK] Order ID             |
|      Email (UNIQUE)       |    Integrity      |      Order Date           |
+---------------------------+   (1-to-Many)     +---------------------------+
```

In the relationship above, `Customer ID` in the **Customers Table** (the Referenced Table) serves as the **Primary Key**, while `Customer ID` in the **Orders Table** (the Referencing Table) serves as the **Foreign Key**—enforcing **Referential Integrity** so an order can never point to a nonexistent customer.

Consider a table `employees(emp_sk, email, pan_no, dept_id, first_name)`:

| Key Type | Definition | `NULL` Allowed? | Max Per Table | Example from `employees` |
| :--- | :--- | :---: | :---: | :--- |
| **Super Key** | **Any** column or set of columns that uniquely identifies a row (may include extra unnecessary columns). | Depends | Many | `{emp_sk}`, `{email}`, `{emp_sk, first_name}` |
| **Candidate Key** | A **minimal** Super Key (removing any column breaks uniqueness). Every candidate key is eligible to become the Primary Key. | No | Many | `{emp_sk}`, `{email}`, `{pan_no}` |
| **Primary Key (PK)** | The **one** Candidate Key chosen as the table's official row identifier. | **Never** | **1** | `emp_sk` |
| **Alternate Key** | Every Candidate Key that was **not** picked as the Primary Key. | Usually No | Many | `email`, `pan_no` |
| **Unique Key** | Enforces uniqueness on non-PK columns (implements Alternate Keys). | **Yes** *(1 `NULL` in SQL Server; multiple `NULL`s in Postgres/MySQL)* | Many | `UNIQUE (email)` |
| **Composite Key** | A Primary or Unique Key made of **2 or more columns** combined. | No (if PK) | 1 (as PK) | `(order_id, product_id)` in `order_items` |
| **Foreign Key (FK)** | A column referencing a Primary or Unique Key in another (or the same) table to enforce **Referential Integrity**. | Yes (if relationship is optional) | Many | `dept_id` referencing `departments(dept_id)` |
| **Natural Key** | A key derived from real-world business data. | No | — | `email`, `pan_no`, `iso_country_code` |
| **Surrogate Key** | An artificial, system-generated meaningless identifier (`IDENTITY`, `SERIAL`, `UUID`). | No | 1 | `emp_sk` (`10001`, `10002`, ...) |

### Reasoning: Why Surrogate Keys Beat Natural Keys (Usually)
* **Why Surrogate Keys were introduced:** Real-world business keys **change** (people change emails, companies merge and collide customer codes, phone numbers get recycled). If `email` is your Primary Key referenced by 18 child tables, one email change forces cascading updates across millions of rows. Furthermore, **SCD Type 2** (Section 17) is impossible without surrogate keys because the same business `customer_id` must appear on multiple historical rows!
* **Disadvantage of Surrogate Keys:** They carry zero business meaning on their own—you must join back to the dimension table to filter by business code, and you must **still place a `UNIQUE` constraint on the Natural Key** in OLTP tables or duplicate business records will silently enter with different surrogate IDs.

### Cost & Performance Traps
1. **The Unindexed Foreign Key Trap:** Creating a `FOREIGN KEY` automatically creates an index on the child column in **MySQL (InnoDB)**, but **NOT** in **PostgreSQL, Oracle, or SQL Server**. Without a manual index on `orders(customer_id)`, deleting a single customer triggers a **Full Table Scan** on `orders` to verify no child rows exist—and locks up concurrency!
2. **Keep Primary Keys Narrow & Sequential:** In MySQL InnoDB and SQL Server, every secondary index stores a copy of the **Clustered Primary Key** inside its leaf nodes. Using a 36-character `VARCHAR` or random `UUIDv4` as your PK bloats *every* secondary index on the table and causes heavy random B-Tree page splits. Sequential `INT` (4B) or `BIGINT` (8B) gives the best join and index speed.
3. **Avoid `ON DELETE CASCADE` blindly on huge tables:** Deleting one parent row with 500,000 child rows locks both tables and floods the transaction log in one giant transaction.

---

## 15. Database Normalization (1NF to 5NF, BCNF) & Denormalization

**Analogy:** Storing a supplier's phone number on 50,000 separate purchase orders instead of one `suppliers` sheet. When the supplier changes numbers, updating 49,999 rows and missing 1 corrupts your data. Normalization puts every single fact in **exactly one place**.

### The 3 Data Anomalies Normalization Solves
* **Update Anomaly:** Updating a department's location requires editing 300 employee rows; missing one leaves conflicting truths.
* **Insert Anomaly:** You cannot add a newly created department until at least one employee is hired into it (because both live in one table).
* **Delete Anomaly:** Deleting the last employee in the Legal department accidentally erases the entire Legal department's metadata.

### All Normal Forms Explained Step-by-Step

| Normal Form | Strict Rule (Must Satisfy Prior NF +) | Dependency Eliminated | Violation Example | Fixed Design |
| :--- | :--- | :--- | :--- | :--- |
| **1NF** | Every cell holds a single **atomic** value; no repeating column groups (`phone1, phone2`) or comma lists; every row is uniquely identifiable. | Repeating groups & multi-valued cells | `skills = 'SQL, Python, Spark'` in one column | Separate rows in `employee_skills(emp_id, skill)` |
| **2NF** | No **Partial Dependency**—every non-key column must depend on the **entire** Composite Primary Key, not just part of it. *(A table with a single-column PK in 1NF is automatically in 2NF!)* | Partial Dependency | PK `(order_id, product_id)` storing `product_name` (depends *only* on `product_id`, not `order_id`) | Move `product_name` to `products(product_id, product_name)` |
| **3NF** | No **Transitive Dependency**—no non-key column may depend on another non-key column ($\text{PK} \to B \to C$). | Transitive Dependency | $\text{emp\_id} \to \text{dept\_id} \to \text{dept\_city}$ all inside `employees` | Move `dept_city` to `departments(dept_id, dept_city)` |
| **BCNF** *(3.5NF)* | For every non-trivial functional dependency $X \to Y$, **$X$ must be a Super Key**. | Overlapping candidate-key anomaly | `(student, subject)` $\to$ `professor`, where each professor teaches only **1** subject (`professor` $\to$ `subject`, yet `professor` is not a super key) | Split into `(professor, subject)` and `(student, professor)` |
| **4NF** | No non-trivial **Multi-Valued Dependencies** ($A \twoheadrightarrow B$ and $A \twoheadrightarrow C$ where $B$ and $C$ are unrelated). | Independent multi-valued Cartesian blowup | `emp_id` mapped to both `skill` AND `hobby` in one table ($3\text{ skills} \times 4\text{ hobbies} = 12$ redundant rows) | Split into `emp_skills(emp_id, skill)` and `emp_hobbies(emp_id, hobby)` |
| **5NF** *(PJNF)* | No **Join Dependencies**—a table cannot be broken into smaller tables and rejoined without losing information or creating fake ("spurious") rows. | Redundant 3-way cyclic constraints | `Supplier–Part–Project` table where every combination follows a strict 3-way business rule | Split into `(Supplier, Part)`, `(Part, Project)`, and `(Supplier, Project)` |

> **Golden Shortcut for 1NF–3NF:** Every non-key column must describe **"the key (1NF), the whole key (2NF), and nothing but the key (3NF)."**

### Denormalization: Why Analytical Systems Intentionally Break 3NF
**Denormalization** intentionally reintroduces controlled redundancy (pre-joining tables or storing pre-computed totals like `order_total`) to eliminate runtime joins.

| Workload | Target Design | Reasoning | Cost & Performance Profile |
| :--- | :--- | :--- | :--- |
| **OLTP** (Apps, Banking, E-commerce) | **3NF / BCNF** | High-frequency `INSERT`/`UPDATE`/`DELETE` needs zero anomalies and tiny row locks. | **Fast Writes**, small disk footprint, **slower multi-table analytical reads**. |
| **OLAP / Data Warehouses** (BI, Star Schema) | **Denormalized (2NF Dimensions)** | Read-heavy aggregations across millions of rows; writes happen via controlled batch ETL. | **Very Fast Reads** (fewer joins), **higher storage**, slower/more complex ETL updates. |

---

## 16. Data Warehouse Grains

**Analogy:** Camera resolution. A 4K photo (fine/atomic grain) can always be shrunk into a thumbnail (coarse/aggregated grain), but a blurry thumbnail can **never** be zoomed back into 4K detail.

**Definition:** The **Grain** is the exact business definition of **what one single row represents** in a Fact table—declared *before* picking any dimensions or measures.

### The 3 Fact Table Grain Types (Kimball Architecture)

| Fact Table Type | One Row Represents | Example Table | Update Behavior | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **1. Transaction Grain (Atomic)** | One discrete business event at its lowest measurable detail. | `fact_sales`: 1 row per **product scanned on a receipt** | Insert-only (immutable) | Maximum analytical flexibility; slice by any dimension. |
| **2. Periodic Snapshot Grain** | The state of an entity at a fixed regular interval (daily, monthly). | `fact_daily_inventory`: 1 row per **product per warehouse per day** | Insert-only per period | Semi-additive measures like **account balances** or **stock on hand** (you cannot sum Monday's + Tuesday's inventory across time!). |
| **3. Accumulating Snapshot Grain** | One complete workflow lifecycle spanning multiple milestone dates. | `fact_order_fulfillment`: 1 row per **order** with `order_dt`, `packed_dt`, `shipped_dt`, `delivered_dt` | **Updated in place** as milestones complete | Funnel analysis and lag duration between pipeline stages. |

### The Cardinal Sin: Mixing Grains in One Table
Never place a higher-grain measure inside a lower-grain table!

Suppose Order `#500` has **3 line items** and a single **₹120 shipping fee**. If you store `shipping_fee = 120` on every line-item row of `fact_order_items`:

| `order_id` | `item_id` | `item_price` | `shipping_fee` *(Wrong Grain!)* |
| :---: | :---: | :---: | :---: |
| 500 | A | 400 | 120 |
| 500 | B | 300 | 120 |
| 500 | C | 200 | 120 |

Running `SELECT SUM(item_price), SUM(shipping_fee) FROM fact_order_items` produces `item_price = 900` (correct) and `shipping_fee = 360` (**tripled by fan-out!**).

**Fix:** Either allocate shipping proportionally across line items (`40`, `40`, `40`) OR store order-level fees in a separate `fact_orders` table at the **order grain**.

### Reasoning, Advantages & Disadvantages + Cost
* **Why Atomic Grain comes first:** Business questions always evolve ("Show me sales by hour and promo code"). If you only stored daily store totals, you have to rebuild the entire warehouse.
* **Performance Strategy:** Store the **Silver/Base Fact** at the **Atomic Grain** for truth and flexibility, then build pre-aggregated **Gold Summary Marts** (daily/monthly grain) on top so executive BI dashboards query 100,000 rows in 20 milliseconds instead of scanning 2 billion atomic rows.

---

## 17. Slowly Changing Dimensions (SCD Types 0–6)

**Analogy:** A customer named Priya lives in **Mumbai** in 2025 (placing ₹50,000 in orders) and moves to **Pune** in June 2026 (placing ₹30,000 in orders). How should your dimension table handle her city change?

| SCD Type | Name | How It Handles a Change | History Kept? | Storage & ETL Cost | Real-World Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Type 0** | **Retain Original** | Ignore changes; value is immutable forever. | Original only | Lowest | `date_of_birth`, `original_signup_channel`, `ssn` |
| **Type 1** | **Overwrite** | `UPDATE` the column in place; old value vanishes. | **None** | **Lowest** (no new rows, simplest joins) | Typo fixes, `email`, attributes where history has zero analytical value |
| **Type 2** | **Add New Row** | Expire old row (`end_date`, `is_current = FALSE`) and `INSERT` a new row with a **new Surrogate Key**. | **Full unlimited history** | **Medium–High** (table grows; requires SK lookups in ETL) | Customer city, employee department, subscription tier, product pricing |
| **Type 3** | **Add New Column** | Keep `previous_city` and `current_city` in the **same** row. | **Limited** (usually just 1 prior state) | Low (no extra rows; fixed schema) | Sales territory realignments where leadership compares "Old vs. New Region" |
| **Type 4** | **Mini-Dimension / History Table** | Keep current state in fast `dim_customer`; offload history or fast-changing fields to `dim_customer_history`. | **Full history** (separated) | Medium (keeps main dim tiny, adds 1 join for history) | High-churn attributes (`credit_score`, `loyalty_points_band`) that would explode a Type 2 table |
| **Type 6** *(1+2+3)* | **Hybrid** | Add a new row like Type 2 **plus** keep a `current_city` column overwritten across *all* rows of that customer (Type 1) alongside `historical_city` (Type 3). | **Full "as-was" AND "as-is"** | **Highest** (updates old rows + inserts new rows) | Finance needing both *"Where did she live when she bought it?"* and *"Total lifetime spend of current Pune residents?"* in one table |

### Worked Example: SCD Type 2 in Action
When Priya (`cust_id = C101`) moves from Mumbai to Pune on `2026-06-01`:

| `cust_sk` *(PK)* | `cust_id` *(Natural)* | `name` | `city` | `effective_start` | `effective_end` | `is_current` |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: |
| **1001** | C101 | Priya | Mumbai | 2025-01-01 | **2026-05-31** | `FALSE` |
| **1048** | C101 | Priya | **Pune** | **2026-06-01** | `9999-12-31` | **`TRUE`** |

* 2025 orders in `fact_sales` hold `cust_sk = 1001` $\to$ automatically roll up under **Mumbai**.
* Post-June 2026 orders hold `cust_sk = 1048` $\to$ automatically roll up under **Pune**.

### Critical Traps & Cost Rules
1. **Never put high-frequency attributes into SCD Type 2:** Tracking `last_login_date` as Type 2 creates 365 rows per user per year—turning a 1-million-user table into a 365-million-row monster! Move rapidly changing fields to **Type 1** or **Type 4**.
2. **Joining on Natural Key without `is_current = TRUE`:** Joining an active report to an SCD Type 2 table on `cust_id` (instead of `cust_sk`) without filtering `is_current = TRUE` causes **duplicate fan-out** for every customer who ever moved!
3. **Use `9999-12-31` instead of `NULL` for `effective_end`:** Point-in-time range joins (`WHERE fact.order_date BETWEEN dim.effective_start AND dim.effective_end`) run cleanly without awkward `COALESCE` or `OR effective_end IS NULL` predicates that cripple indexes.

---

## 18. Performance, Query Optimization, `EXPLAIN` & `EXPLAIN ANALYZE`

### A. How Indexes Actually Work (B-Tree & Covering Indexes)

**Analogy:** Finding a topic in a 1,000-page textbook. A **Full Table Scan** flips every single page from Page 1 to Page 1,000 ($O(N)$). A **B-Tree Index** flips straight to the back index, finds the exact page number in 3–4 jumps ($O(\log N)$), and opens right to that page.

```text
   Query
     |
     v
+-----------+
| Root Node |
+-----------+
     |
     v
+---------------+
| Internal Node |
+---------------+
     |
     v
+---------------------------------------+
| Leaf Node: [Index Key + Included Col] | ===============> Result (Index-Only Scan!)
+---------------------------------------+
     |
     X  <-- Bypassed! No expensive random hop to the Data Table!
     |
+---------------+
|  Data Table   |
+---------------+
```

A normal index lookup walks from the **Root node** through the **Internal node** to the **Leaf node**, then jumps down to the **Data table** to fetch remaining columns (expensive random disk I/O). A **Covering Index** stores extra **Included columns** right inside the Leaf node—bypassing the Data table completely for an ultra-fast **Index-Only Scan**.

| Index Type | How It Works | Strengths | Weaknesses / Cost |
| :--- | :--- | :--- | :--- |
| **Clustered Index** | Physically sorts and stores the actual table rows in key order. (**Max 1 per table**; default on PK in SQL Server & MySQL InnoDB). | Blazing range scans (`BETWEEN`, `ORDER BY pk`) with zero extra lookup hop. | Random inserts (like UUIDv4) force expensive physical page splits. |
| **Non-Clustered (Secondary)** | Separate B-Tree storing indexed columns + pointer to the table row (or PK). (Multiple allowed). | Speeds up lookups on non-PK filters (`email`, `created_at`). | Extra lookup hop to Data table unless it is a Covering Index. |
| **Composite Index** | Single B-Tree indexed on multiple columns `(a, b, c)`. | Accelerates multi-column filters and sorts simultaneously. | Strictly obeys the **Leftmost Prefix Rule**. |
| **Covering Index** | Index containing every column referenced in `SELECT`, `WHERE`, and `JOIN` (often via `INCLUDE`). | Eliminates Data table hits entirely (**Index-Only Scan**). | Larger index size on disk and higher write maintenance. |
| **Hash Index** | Hashes key to exact bucket ($O(1)$). | Extremely fast exact equality (`=`). | **Cannot** handle ranges (`BETWEEN`, `<`, `>`), sorting (`ORDER BY`), or `LIKE 'abc%'`. |
| **GIN / Full-Text** | Inverted index mapping tokens/keys to row lists. | Fast searches inside `JSONB`, arrays, and `%substring%` text. | Slow to update; large storage overhead. |

**The Index Write Tax:** Every index speeds up `SELECT`, but slows down `INSERT`, `UPDATE`, and `DELETE` because the engine must update every index B-Tree and log those writes. Never index tiny tables (under a few thousand rows) or low-cardinality columns (`gender`, `is_deleted`) in a standalone B-Tree.

---

### B. The 6 Golden Rules of Query Optimization

1. **Preserve SARGability:** Never wrap an indexed column in a function or math expression inside `WHERE`.
   ```sql
   -- SLOW: Wrapping order_date in YEAR() disables the index (Full Table Scan)
   SELECT * FROM orders WHERE YEAR(order_date) = 2026;

   -- FAST: Range predicate allows an Index Seek
   SELECT order_id, total FROM orders
   WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01';
   ```
2. **Obey the Leftmost Prefix Rule (Equality Before Range):** An index on `(country, status, order_date)` accelerates queries filtering on `(country)`, `(country, status)`, or `(country, status, order_date)`. Filtering on `(status)` alone **skips the index**! Put equality columns (`=`) first and range columns (`>=`, `BETWEEN`) **last** in composite indexes.
3. **Ban `SELECT *` in Production:** Fetching 40 unused columns defeats Covering Indexes, inflates RAM sort buffers, wastes network I/O, and prevents column pruning in columnar engines (Databricks Delta, Snowflake, BigQuery).
4. **Avoid Leading Wildcards (`LIKE '%text%'`):** `LIKE 'Mumbai%'` seeks a B-Tree index cleanly; `LIKE '%Mumbai%'` forces a full scan. Use Full-Text or Trigram (`pg_trgm`) indexes for substring search.
5. **Eliminate Implicit Type Casting:** Writing `WHERE phone_varchar = 9876543210` forces the database to cast every string row to a number—destroying index usage. Match quotes and types exactly (`'9876543210'`).
6. **Filter Early & Prefer `EXISTS` Over `DISTINCT` + `JOIN`:** Shrinking a 10-million-row table to 5,000 rows *before* joining or sorting cuts downstream CPU and memory by orders of magnitude.

---

### C. `EXPLAIN` vs. `EXPLAIN ANALYZE`

**Analogy:** `EXPLAIN` is Google Maps predicting your route from historical traffic data *before* you turn the key. `EXPLAIN ANALYZE` actually drives the car with a stopwatch and shows real time versus predicted time.

| Command | Actually Runs the Query? | Safe on `UPDATE` / `DELETE`? | What It Shows |
| :--- | :---: | :---: | :--- |
| `EXPLAIN` | **No** (planner estimate only) | **Yes** | Chosen join algorithms, scan types, estimated cost, and estimated row counts. |
| `EXPLAIN ANALYZE` | **Yes!** | **DANGEROUS** unless wrapped in `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;` | Estimated plan **plus** real wall-clock execution time, actual row counts, and loop counts. |
| `EXPLAIN (ANALYZE, BUFFERS)` *(PostgreSQL)* | **Yes!** | Wrap in `BEGIN; ... ROLLBACK;` | Adds exact memory hits (`shared hit`) vs. physical disk reads (`shared read`). |

#### Reading a Real Execution Plan (Read Bottom-Up / Innermost-First)
```text
Sort  (cost=1842.50..1855.00 rows=5000 width=48)
      (actual time=42.10..44.85 rows=5120 loops=1)
  Sort Key: total_amount DESC
  Sort Method: quicksort  Memory: 612kB
  ->  Index Scan using idx_orders_cust_date on orders
        (cost=0.43..1535.20 rows=5000 width=48)
        (actual time=0.05..36.40 rows=5120 loops=1)
        Index Cond: ((customer_id = 402) AND (order_date >= '2026-01-01'))
        Buffers: shared hit=410 read=12
Planning Time: 0.35 ms
Execution Time: 45.40 ms
```

#### The 6 Red Flags to Hunt For in Any Plan
1. **`Seq Scan` (Full Table Scan) on a massive table** when returning less than 5%–10% of rows $\to$ Missing index or non-SARGable predicate. *(Note: On small tables or when returning 30%+ of rows, a `Seq Scan` is intentionally faster than random index hops!)*
2. **Estimated `rows` vs. `actual rows` off by $10\times$–$1000\times$:** E.g., planner expected `rows=50` and picked a Nested Loop, but `actual rows=500000`! Cause: stale table statistics or skewed columns. **Fix:** Run `ANALYZE table_name;` (or `UPDATE STATISTICS`).
3. **High `loops` multiplier:** `actual time` and `actual rows` are reported **per single loop**. A node showing `actual time=0.5ms` with `loops=100000` actually burned **50 seconds**!
4. **`Sort Method: external merge Disk` (or TempDB Spill):** The sort or Hash Join ran out of RAM (`work_mem`) and spilled to slow disk. **Fix:** Add an index matching `ORDER BY`, reduce columns/rows early, or tune memory.
5. **High `Rows Removed by Filter`:** The index brought back 500,000 rows, only for a post-filter to throw away 499,800 of them. **Fix:** Add the filtered column into the composite index.
6. **`Buffers: shared read` much higher than `shared hit`:** Heavy cold disk reads rather than cached RAM hits.

---

# CONSOLIDATED PRACTICE QUESTIONS (NO ANSWERS)

Solve all 34 questions below on paper or in a SQL editor to test end-to-end mastery across Parts 1, 2, and 3.

## Part 1 Practice Questions (Topics 1–6)

1. **Order of Execution:** Why does the query below fail, and how do you fix it without using a subquery or CTE?
   ```sql
   SELECT dept_id, AVG(salary) AS avg_sal
   FROM employees
   WHERE avg_sal > 80000
   GROUP BY dept_id;
   ```
2. **Execution Cost:** You have a 20-million-row `transactions` table and want total revenue per country for the year `2026` where total revenue exceeds `1,000,000`. Explain which filter goes in `WHERE` vs. `HAVING` and what happens to CPU/memory if you swap them.
3. **DDL vs. DML:** A nightly ETL job empties a 5-million-row staging table that has an `AUTO_INCREMENT` ID and an audit `AFTER DELETE` trigger. Compare the exact consequences of running `DELETE FROM staging` vs. `TRUNCATE TABLE staging`.
4. **Data Types Trap:** A fintech team stores account balances as `FLOAT` and transaction dates as `VARCHAR(10)` formatted as `'DD-MM-YYYY'`. Identify **three** concrete bugs or performance failures this design will cause in production.
5. **Duplicates & `NULL` Join Math:** Table `X` has values `(10, 10, 20, NULL, NULL)` and Table `Y` has values `(10, 10, 10, 30, NULL)`. Calculate the exact row count returned by: (a) `INNER JOIN`, (b) `LEFT JOIN`, (c) `RIGHT JOIN`, (d) `FULL OUTER JOIN`, and (e) `CROSS JOIN`.
6. **Join `ON` vs. `WHERE`:** Given `departments(dept_id, dept_name)` and `employees(emp_id, dept_id, status)`, write a query returning **all** departments alongside the count of only `'Active'` employees (showing `0` for departments with no active employees). Explain why placing `e.status = 'Active'` in `WHERE` breaks the requirement.
7. **Anti-Join Trap:** Using `employees(emp_id, manager_id)` where the CEO's `manager_id` is `NULL`, write a query to find all employees who are **not** managers of anyone—without falling into the `NOT IN` + `NULL` zero-row bug.
8. **Set Operations & `NULL`s:** Given `Table_P = {A, A, B, NULL}` and `Table_Q = {A, C, NULL, NULL}`, write out the exact output rows for `UNION ALL`, `UNION`, `INTERSECT`, and `EXCEPT` (`P EXCEPT Q`).
9. **Non-Equi & Self Join:** Given `employees(emp_id, name, manager_id, salary)` and `salary_grades(grade, min_sal, max_sal)`, write a single query that displays each employee's name, their manager's name (including the CEO), and their salary grade.
10. **Single-Pass `CASE` Pivot:** Given `sales(sale_date, category, amount)`, write a **single-scan** query returning one row per `sale_date` with three columns: `electronics_sales`, `clothing_sales`, and `other_sales`, plus a `day_label` column classifying total daily sales as `'High'` (10,000 or more), `'Medium'` (5,000 to 9,999), or `'Low'` (under 5,000).

---

## Part 2 Practice Questions (Topics 7–12)

1. **`RANK` vs. `DENSE_RANK` vs. `ROW_NUMBER`:** Given `scores(player_id, region, points)`, explain which exact ranking function you would pick for each requirement—and what bug happens if you swap them:
   * (a) Award prizes to players who hold the top 3 **distinct** point totals in each region.
   * (b) Select **exactly 1** top scorer per region (breaking ties by lowest `player_id`).
   * (c) Display official tournament standings where two players tied for 1st push the next player to 3rd.
2. **Window Execution Trap:** Why does the following query throw an error in PostgreSQL/MySQL/SQL Server, and how do you fix it?
   ```sql
   SELECT emp_id, dept_id, salary,
          DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dr
   FROM employees
   WHERE dr <= 2;
   ```
3. **`ROWS` vs. `RANGE` Running Total:** Given `sales(sale_date, amount)` with two rows on `'2026-11-05'` (`100` and `200`) and one row on `'2026-11-06'` (`50`), trace the exact output of `SUM(amount) OVER (ORDER BY sale_date)` vs. `SUM(amount) OVER (ORDER BY sale_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`.
4. **`LAG` / `LEAD` Session & Growth Analysis:** Given `monthly_revenue(month_start, revenue)`, write a query returning each month's revenue, the previous month's revenue (defaulting to `0`), and the month-over-month percentage growth—safely avoiding division-by-zero errors.
5. **Deep Pagination Optimization:** An e-commerce API runs `SELECT * FROM orders ORDER BY order_id DESC LIMIT 25 OFFSET 500000` and times out at 8 seconds. Explain *why* it degrades linearly with page depth and rewrite the query using **Keyset Pagination** assuming the last seen `order_id` on the previous page was `984210`.
6. **CTE vs. Temp Table vs. Materialized View:** A nightly pipeline computes a complex 6-table join producing 2 million intermediate rows, then runs 4 separate downstream aggregations against that result. Compare using a **CTE**, a **Temp Table (with an index)**, and a **Materialized View**—and justify the fastest choice.
7. **Correlated Subquery Rewrite:** Given `employees(emp_id, dept_id, salary)`, write a query to find all employees who earn more than their own department's average salary—first using a **correlated subquery**, then rewrite it using a **Window Function** and explain why the second approach is generally faster.
8. **Recursive CTE:** Given `employees(emp_id, name, manager_id)` where the CEO has `manager_id IS NULL`, write a Recursive CTE that outputs every employee's `emp_id`, `name`, and their organizational `level` (CEO = 1, direct reports = 2, etc.).
9. **`MERGE` Edge Cases:** You run a `MERGE` from `daily_feed` into `dim_customers` on `customer_id`. (a) What happens if `daily_feed` contains two rows with `customer_id = 42`? (b) How do you prevent `MERGE` from rewriting 95% of rows whose attributes haven't actually changed?
10. **Transaction Trick Scenarios:** Trace the exact final contents of table `t(val INT)` (initially empty) after running the sequence below in **(a) MySQL** vs. **(b) PostgreSQL**:
    ```sql
    BEGIN;
    INSERT INTO t VALUES (1);
    SAVEPOINT sp1;
    INSERT INTO t VALUES (2);
    CREATE TABLE temp_audit (id INT);
    ROLLBACK TO SAVEPOINT sp1;
    INSERT INTO t VALUES (3);
    ROLLBACK;
    ```
11. **Autocommit Trick:** A developer opens a fresh SQL session in MySQL (default settings), runs `DELETE FROM orders WHERE year = 2025;` (without typing `BEGIN`), realizes it was a mistake, and immediately types `ROLLBACK;`. Are the 2025 orders recovered? Explain why.
12. **Trigger & UDF Cost Diagnosis:** A nightly job inserts 500,000 rows into `invoices`. After a teammate adds an `AFTER INSERT ... FOR EACH ROW` audit trigger and wraps a filter column in a Scalar UDF inside a nightly report's `WHERE` clause, load time jumps from 4 seconds to 11 minutes. Explain the two underlying engine bottlenecks and how to redesign both.

---

## Part 3 Practice Questions (Topics 13–18)

1. **ACID & Isolation Phenomena:** Transaction T1 runs `SELECT SUM(balance) FROM accounts WHERE branch = 'Mumbai'` twice within the same transaction. Between the two reads, Transaction T2 inserts a brand-new Mumbai account with ₹50,000 and commits.
   * (a) Name the exact concurrency phenomenon if T1 sees two different totals.
   * (b) Which minimum SQL isolation level prevents this in ANSI SQL?
2. **Durability vs. Speed:** A migration script inserts 200,000 rows into PostgreSQL using 200,000 separate auto-committed `INSERT` statements and takes 14 minutes. Explain **which ACID property** is causing the bottleneck under the hood and how changing the transaction boundary drops runtime to a few seconds.
3. **Key Identification:** Given `enrollments(enroll_sk, student_id, course_code, semester, student_email, grade)` where a student can take a given course only once per semester and `student_email` uniquely maps to `student_id`:
   * Identify all **Candidate Keys**, the **Surrogate Key**, a **Composite Key**, an **Alternate Key**, and a **Super Key** that is *not* a Candidate Key.
4. **Foreign Key Performance Trap:** Your PostgreSQL database has `customers(cust_id PK)` with 50,000 rows and `orders(order_id PK, cust_id FK)` with 80 million rows. Deleting 1 inactive customer takes 28 seconds and blocks incoming orders. Diagnose the exact missing structure and write the single DDL command that fixes it.
5. **Normalization Diagnosis (1NF $\to$ 4NF):** Identify the **highest** normal form violated by each table below and show how to fix it:
   * (a) `orders(order_id PK, product_ids)` where `product_ids = 'P1,P4,P9'`
   * (b) `order_items(order_id, product_id, qty, unit_price, product_category)` with composite PK `(order_id, product_id)`
   * (c) `employees(emp_id PK, name, zip_code, city, state)`
   * (d) `instructors(instructor_id, language_spoken, certification_held)` where spoken languages and certifications are completely independent.
6. **BCNF Edge Case:** A university table `course_assignments(student_id, subject, professor_id)` has PK `(student_id, subject)`. Business rules state: every student has one professor per subject, **and** every professor teaches only one subject ($\text{professor\_id} \to \text{subject}$). Explain why this table satisfies **3NF** yet violates **BCNF**, and show the decomposed BCNF tables.
7. **Mixing Grains Disaster:** A retail warehouse stores `fact_sales_lines(order_id, line_no, sku_id, line_amount, order_discount)` where `order_discount` is the flat ₹200 coupon applied to the entire order, copied onto every line item.
   * (a) Explain the exact numerical bug produced when an analyst sums `order_discount` by month.
   * (b) Describe two clean architectural ways to fix this grain violation.
8. **Choosing the Right SCD Type:** For an e-commerce `dim_customer` table, assign the optimal SCD Type (0, 1, 2, 3, 4, or 6) to each attribute and justify why:
   * (a) `original_acquisition_campaign`
   * (b) `shipping_address_typo_fix`
   * (c) `loyalty_tier` (need full historical revenue breakdown by tier at time of purchase)
   * (d) `last_app_open_timestamp` (updates daily for 10 million users)
9. **SCD Type 2 Join Trap:** Using an SCD Type 2 `dim_customer(cust_sk, cust_id, city, effective_start, effective_end, is_current)` and `fact_orders(order_id, cust_sk, order_date, amount)`:
   * (a) Write a query returning total revenue by the city where the customer lived **at the time of the order**.
   * (b) Write a query returning total lifetime revenue grouped by each customer's **current** city—without accidentally double-counting customers who moved 3 times.
10. **Leftmost Prefix & Composite Index Order:** You create a single composite index `CREATE INDEX idx_tx ON transactions(status, created_at, merchant_id);`. Predict whether the index can be used efficiently for each query below (and why):
    * (a) `WHERE created_at >= '2026-11-01'`
    * (b) `WHERE status = 'SUCCESS' AND merchant_id = 88`
    * (c) `WHERE status = 'SUCCESS' AND created_at >= '2026-11-01'`
    * (d) How should you reorder the index columns if 90% of queries filter by `status = ?`, `merchant_id = ?`, and `created_at >= ?`?
11. **SARGability Rewrite:** Rewrite all three slow queries so they can use standard B-Tree indexes on `created_at`, `price`, and `email`:
    * (a) `WHERE DATE(created_at) = '2026-12-01'`
    * (b) `WHERE price * 1.18 > 1000`
    * (c) `WHERE LOWER(email) = 'arnav@example.com'` *(assume standard case-sensitive B-Tree; mention the index fix too!)*
12. **Reading an `EXPLAIN ANALYZE` Plan:** Inspect the snippet below and identify **three** distinct performance problems plus the exact fix for each:
    ```text
    Nested Loop  (cost=12.40..480.20 rows=20 width=64)
                 (actual time=1.20..18450.60 rows=185000 loops=1)
      ->  Seq Scan on invoices i  (cost=0.00..410.00 rows=20 width=32)
                                  (actual time=0.08..210.40 rows=185000 loops=1)
            Filter: (EXTRACT(year FROM invoice_date) = 2026)
            Rows Removed by Filter: 815000
      ->  Index Scan using customers_pkey on customers c
            (cost=0.43..3.50 rows=1 width=32)
            (actual time=0.09..0.09 rows=1 loops=185000)
            Index Cond: (c.cust_id = i.cust_id)
    ```