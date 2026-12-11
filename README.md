# M3 : M14 — PostgreSQL Advanced Data Manipulation Techniques

> Quick-revision notes combining your handwritten notebook and `practice.md` — structured so you can scan and recall every concept at a glance.

## Quick Map

1. [ALTER TABLE & Constraints](#1-alter-table--constraints)
2. [Practice Table Setup (`students`)](#2-practice-table-setup-students)
3. [SELECT Basics, Quotes & Column Alias](#3-select-basics-quotes--column-alias)
4. [Sorting (`ORDER BY`) & `DISTINCT`](#4-sorting-order-by--distinct)
5. [Filtering (`WHERE`) & All Operators](#5-filtering-where--all-operators)
6. [Built-in Functions (Scalar vs Aggregate)](#6-built-in-functions-scalar-vs-aggregate)
7. [Quick Memory Checklist](#7-quick-memory-checklist)

---

## 1. `ALTER TABLE` & Constraints

- **`CREATE` vs `ALTER`**:
  - `CREATE` = নতুন table তৈরি করে (creates a new object).
  - `ALTER` = আগে থেকেই থাকা existing table/object কে modify করে (modifies an existing object).
- **Signature**:
  ```sql
  ALTER TABLE <table_name> <action>;
  ```

### All 8 `ALTER TABLE` Actions

| # | Action | SQL Example (from `practice.md`) |
|---|--------|----------------------------------|
| 1 | **Rename Table** | `ALTER TABLE employe RENAME TO employee;` |
| 2 | **Add New Column** | `ALTER TABLE employee ADD COLUMN email VARCHAR(50);` |
| 3 | **Drop Column** | `ALTER TABLE employee DROP COLUMN email;` |
| 4 | **Rename Column** | `ALTER TABLE employee RENAME COLUMN name TO user_name;` |
| 5 | **Modify Data Type** | `ALTER TABLE employee ALTER COLUMN user_name TYPE VARCHAR(50);` |
| 6 | **Set / Drop Default Value** | `ALTER TABLE employee ALTER COLUMN email SET DEFAULT 'test@email.com';`<br>`ALTER TABLE employee ALTER COLUMN email DROP DEFAULT;` |
| 7 | **Add / Drop Column Constraint** | `ALTER TABLE employee ALTER COLUMN email SET NOT NULL;`<br>`ALTER TABLE employee ALTER COLUMN email DROP NOT NULL;` |
| 8 | **Add / Drop Table-Level (Custom) Constraint** | `ALTER TABLE employee ADD CONSTRAINT unique_employee_email UNIQUE(email);`<br>`ALTER TABLE employee ADD CONSTRAINT pk_employee_id PRIMARY KEY(id);`<br>`ALTER TABLE employee DROP CONSTRAINT unique_employee_email;` |

### Table-Level Constraints
- নির্দিষ্ট কোনো একটি column-এর পাশে না লিখে **পুরো table-এর শেষে** (অথবা `ADD CONSTRAINT` দিয়ে) লেখা হয়।
- **কখন ব্যবহার হয়?** যখন কেবল ১টা column দিয়ে যাচাই করা যায় না বা একাধিক column-এর মানের ওপর ভিত্তি করে শর্ত দিতে হয় (অথবা custom constraint name দিয়ে rule বসাতে হয় — যেমন `UNIQUE(email)` বা `PRIMARY KEY(id)`)।

---

## 2. Practice Table Setup (`students`)

<details>
<summary>Click to view <code>CREATE TABLE</code> & <code>INSERT INTO</code> used for all queries below</summary>

```sql
CREATE TABLE students (
    student_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    age INT,
    grade CHAR(2),
    course VARCHAR(50),
    email VARCHAR(100) UNIQUE,
    dob DATE,
    blood_group VARCHAR(5),
    country VARCHAR(50)
);

INSERT INTO students (
    first_name, last_name, age, grade, course, email, dob, blood_group, country
)
VALUES
('Rahim', 'Ahmed', 19, 'A+', 'Computer Science', 'rahim@example.com', '2007-03-15', 'A+', 'Bangladesh'),
('Karim', 'Hossain', 18, 'A', 'Mathematics', 'karim@example.com', '2008-11-20', 'B+', 'Bangladesh'),
('Nusrat', 'Jahan', 20, 'A-', 'Physics', 'nusrat@example.com', '2006-08-09', 'O+', 'Bangladesh'),
('Sadia', 'Akter', 18, 'B+', 'Chemistry', 'sadia@example.com', '2007-12-25', 'AB+', 'Bangladesh'),
('Tanvir', 'Hasan', 18, 'A+', 'English', 'tanvir@example.com', '2008-01-30', 'O-', 'Bangladesh'),
('Arif', 'Khan', 21, 'B', 'Business Studies', 'arif@example.com', '2005-06-12', 'B-', 'India'),
('Mehedi', 'Islam', 19, 'A', 'Computer Science', 'mehedi@example.com', '2007-04-04', 'A+', 'Bangladesh'),
('Sumaiya', 'Rahman', 20, 'A-', 'Biology', 'sumaiya@example.com', '2006-12-01', 'AB-', 'Pakistan'),
('Fahim', 'Chowdhury', 17, 'B+', 'Economics', 'fahim@example.com', '2008-12-30', 'O+', 'Bangladesh'),
('Anika', 'Sultana', 21, 'A+', 'Statistics', 'anika@example.com', '2005-10-18', 'B+', 'Nepal');
```

</details>

---

## 3. `SELECT` Basics, Quotes & Column Alias

`SELECT` দিয়ে এক বা একাধিক table থেকে data retrieve করা যায় এবং বিভিন্ন condition দিয়ে সেই data customize করা যায়।

```sql
SELECT <what_to_see> FROM <table_name>;
```

- `*` (**Star / Asterisk**) = সবকিছু (select all columns).
  ```sql
  SELECT first_name, age FROM students;
  SELECT * FROM students;
  ```
- **Single Quote `' '` vs Double Quote `" "` (PostgreSQL Rule)**:
  - `'...'` (**Single Quote**) = Character / Text **value** এর জন্য (e.g., `'Bangladesh'`, `'A+'`).
  - `"..."` (**Double Quote**) = **Column / Alias / Table name** (identifier) এর জন্য (e.g., `"First Name"`).
- **Column Alias (`AS`)**: Output-এ column-এর সাময়িক সুন্দর নাম দেওয়ার জন্য; একাধিক alias চাইলে comma (`,`) দিয়ে আলাদা করতে হয়।
  ```sql
  SELECT first_name AS "First Name", age AS user_age FROM students;
  ```

### Main Clauses of `SELECT` (from your notes)

| Clause | Purpose (1-line reminder) |
|--------|---------------------------|
| `FROM` | কোন table থেকে data নেওয়া হবে |
| `WHERE` | শর্ত (condition) দিয়ে row filter করা |
| `DISTINCT` | Duplicate বাদ দিয়ে শুধু unique মান নেওয়া |
| `ORDER BY` | Data ছোট থেকে বড় (`ASC`) বা বড় থেকে ছোট (`DESC`) সাজানো |
| `LIMIT` | সর্বোচ্চ কয়টা row দেখাবে তা সীমিত করা |
| `OFFSET` | শুরুর দিক থেকে কয়টা row বাদ দিয়ে (skip করে) দেখাবে |
| `GROUP BY` | একই মানের row-গুলোকে group করে aggregate করা |
| `JOIN` | একাধিক table-এর data সম্পর্ক অনুযায়ী যুক্ত করা |

---

## 4. Sorting (`ORDER BY`) & `DISTINCT`

### Sorting (`ORDER BY`)
```sql
SELECT * FROM <table> ORDER BY <column> ASC|DESC;
```

- **`ASC` (Ascending — Default)**: ছোট থেকে বড় (`1, 2, 3, 4, 5`).
- **`DESC` (Descending)**: বড় থেকে ছোট (`5, 4, 3, 2, 1`).
- **`NULL` Position Rule (Important!)**:
  - `ASC` এর সময় **`NULL` value সবশেষে** থাকে (`NULLS LAST`).
  - `DESC` এর সময় **`NULL` value সর্বপ্রথম** থাকে (`NULLS FIRST`).

```sql
SELECT first_name, blood_group, country, age FROM students ORDER BY age DESC;
SELECT first_name, blood_group, country, age FROM students ORDER BY age ASC;
```

### `DISTINCT`
- `DISTINCT` মানে হলো **ভিন্ন বা আলাদা** — একই value বারবার থাকলে সেটা **শুধু ১ বার** দেখায়।
```sql
SELECT DISTINCT country FROM students;
SELECT DISTINCT course FROM students;
```

---

## 5. Filtering (`WHERE`) & All Operators

```sql
SELECT <columns> FROM <table> WHERE <condition>;
```

### Complete Operators Reference
*(Includes all operators from your notes + missed relevant operators)*

| Category | Operator | Meaning / Memory Cue | Example |
|----------|----------|----------------------|---------|
| **Comparison** | `=` | Equal (সমান) | `WHERE country = 'Bangladesh'` |
| **Comparison** | `!=` / `<>` | Not Equal (সমান নয় — দুইটাই একই কাজ করে) | `WHERE country != 'Nepal'` / `WHERE country <> 'India'` |
| **Comparison** | `>` | Greater than (বড়) | `WHERE age > 20` |
| **Comparison** | `<` | Less than (ছোট) | `WHERE age < 19` |
| **Comparison** | `>=` *(Added)* | Greater than or equal to (বড় বা সমান) | `WHERE age >= 20` |
| **Comparison** | `<=` | Less than or equal to (ছোট বা সমান) | `WHERE age <= 20` |
| **Logical** | `AND` | **এটাও এবং ওটাও** (সবগুলো শর্ত সত্য হতে হবে) | `WHERE country = 'Nepal' AND age = 21` |
| **Logical** | `OR` | **এইটা নইলে ঐটা** (যেকোনো ১টা সত্য হলেই হবে) | `WHERE country = 'Nepal' OR country = 'Bangladesh'` |
| **Logical** | `NOT` | উল্টোটা / বাদ দেওয়া (negates condition) | `WHERE NOT country = 'Bangladesh'` |
| **Range** | `BETWEEN ... AND ...` | দুই মানের মাঝে (**দুটো boundary-ই inclusive!**) | `WHERE age BETWEEN 20 AND 22` *(20, 21, 22)* |
| **Range** | `NOT BETWEEN` *(Added)* | নির্দিষ্ট range-এর বাইরে | `WHERE age NOT BETWEEN 18 AND 20` |
| **List** | `IN (...)` | লিস্টের যেকোনো একটার সাথে মিললে (অনেকগুলো `OR`-এর সংক্ষিপ্ত রূপ) | `WHERE country IN ('Nepal', 'India', 'Bangladesh')` |
| **List** | `NOT IN (...)` *(Added)* | লিস্টের কোনোটার সাথেই না মিললে | `WHERE country NOT IN ('Nepal', 'India')` |
| **Pattern** | `LIKE` | Case-sensitive pattern search (`%`, `_`) | `WHERE first_name LIKE 'A%'` |
| **Pattern** | `ILIKE` | **Case-insensitive** pattern search (ছোট/বড় হাতের অক্ষরে যায় আসে না) | `WHERE email ILIKE 'A%'` |
| **Pattern** | `NOT LIKE` / `NOT ILIKE` *(Added)* | Pattern-এর সাথে না মিললে | `WHERE first_name NOT LIKE 'A%'` |
| **NULL Check** | `IS NULL` *(Added)* | মান খালি/`NULL` কি না (`= NULL` কাজ করে না!) | `WHERE email IS NULL` |
| **NULL Check** | `IS NOT NULL` *(Added)* | মান `NULL` না হলে | `WHERE email IS NOT NULL` |

---

### Quick Notes on Filtering Operators

#### 1) `AND` vs `OR` + Parentheses `( )`
- **Difference**:
  - `AND` = **এটাও এবং ওটাও** (both conditions must match).
  - `OR` = **এইটা নইলে ঐটা** (any one condition matches).
- **২ বা তার বেশি condition একসাথে ব্যবহার করলে `( )` First Bracket দিয়ে group করতে হবে** যাতে ভুল precedence না হয়:
  ```sql
  SELECT first_name, course, grade, country FROM students
  WHERE (grade = 'A' OR grade = 'B') AND (course = 'Physics' OR course = 'Computer Science');

  SELECT * FROM students
  WHERE (country = 'Bangladesh' OR country = 'Nepal') AND age = 21;
  ```

#### 2) `IN` vs Multiple `OR`
```sql
-- Long way:
SELECT * FROM students WHERE country = 'Bangladesh' OR country = 'India' OR country = 'Nepal';

-- Clean shortcut:
SELECT * FROM students WHERE country IN ('Nepal', 'India', 'Bangladesh');
```

#### 3) `LIKE` & `ILIKE` Wildcards
পুরো value না লিখে আংশিক pattern দিয়ে data খোঁজার জন্য:

- **`%` (Percent)**: **যেকোনো ০ বা তার বেশি character** (length fixed না — শুরুতে, শেষে বা মাঝে যেকোনো জায়গায় বসতে পারে)।
  - `'A%'` → `A` দিয়ে শুরু (`Arif`, `Anika`)
  - `'%n'` → `n` দিয়ে শেষ (`Hossain`, `Jahan`, `Khan`)
  - `'%a%'` → মাঝে যেকোনো জায়গায় `a` আছে
- **`_` (Underscore)**: **একদম ঠিক ১টি character** (Strict length — যতগুলো `_` থাকবে, ঠিক ততগুলো character থাকতে হবে)।
  - `'A____'` (4 underscores) → `A` দিয়ে শুরু এবং মোট ৫ অক্ষরের নাম (`Anika`)
  - `'%a_'` → শেষ অক্ষরের ঠিক আগের অক্ষর `a` (যেমন `Jahan`, `Hasan`, `Islam`, `Rahman`!)
- **`ILIKE` (PostgreSQL specific)**: `LIKE`-এর মতোই, তবে **Case-Insensitive** (বড় হাতের `A` আর ছোট হাতের `a` আলাদা ধরে না):
  ```sql
  SELECT * FROM students WHERE email ILIKE 'A%';      -- matches 'arif@example.com', 'anika@example.com'
  SELECT * FROM students WHERE last_name ILIKE '%n';
  ```

#### 4) `NOT` Operator
দুইভাবেই লেখা যায়:
```sql
SELECT * FROM students WHERE NOT country = 'Bangladesh';
SELECT * FROM students WHERE country != 'Bangladesh';
```
*(Bonus: `NOT` দিয়ে `NOT IN`, `NOT BETWEEN`, `NOT LIKE`, `NOT ILIKE`, `IS NOT NULL` ব্যবহার করা যায়।)*

---

## 6. Built-in Functions (Scalar vs Aggregate)

| Type | কীভাবে কাজ করে (How it works) | Functions |
|------|-------------------------------|-----------|
| **Scalar** | Column-এর **প্রত্যেকটা Row-তে গিয়ে আলাদাভাবে run করে** এবং প্রতি row-এর জন্য ১টি করে নতুন value return করে। | `UPPER()`, `LOWER()`, `CONCAT()`, `LENGTH()` |
| **Aggregate** | Column-এর সব row-এর value-গুলোকে **একত্র করে মাত্র ১টা summary value** return করে। | `AVG()`, `MAX()`, `MIN()`, `SUM()`, `COUNT()` |

### Scalar Functions Examples
```sql
SELECT UPPER(first_name) AS first_name_as_upper, first_name, last_name, age, country FROM students;
SELECT LOWER(first_name) FROM students;
SELECT CONCAT(first_name, ' ', last_name) AS full_name, age, country FROM students;
SELECT first_name, LENGTH(first_name) AS name_length FROM students;
```

### Aggregate Functions Examples
```sql
SELECT AVG(age) AS avg_age FROM students;
SELECT MAX(age) AS max_age FROM students;
SELECT MIN(age) AS min_age FROM students;
SELECT SUM(age) AS sum_of_age FROM students;
SELECT COUNT(first_name) FROM students;  -- counts non-NULL values in first_name
SELECT COUNT(*) FROM students;           -- counts all rows (including NULLs)
```

---

## 7. Quick Memory Checklist

- `'text'` = **value**, `"Name"` = **column / alias** (Postgres rule).
- `ORDER BY`: `ASC` = `NULL` **last**, `DESC` = `NULL` **first**.
- `NULL` check করতে কখনো `= NULL` বা `!= NULL` নয় — সবসময় **`IS NULL` / `IS NOT NULL`**।
- `AND` ও `OR` একসাথে লিখলে সবসময় **`( )` bracket** ব্যবহার করো।
- `BETWEEN 20 AND 22` মানে **20, 21, 22** সবগুলোই আসবে (inclusive)।
- `LIKE` (case-sensitive) vs `ILIKE` (case-insensitive): `%` = যেকোনো কয়টা অক্ষর, `_` = ঠিক ১টা অক্ষর।
- `Scalar` = **row-by-row** output; `Aggregate` = **সব row মিলে ১টা** output।
