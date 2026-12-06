# Python + SQL Practical Coding Assessment Handbook

A searchable, task-wise reference for practising the five Python and SQL
projects completed in this repository.

> **Purpose:** Use this README as a syntax and workflow reference during
> independent coding practice. Understand each example, then close the
> reference and reproduce the solution yourself. During a real
> assessment, follow your mentor's rules about permitted resources.

## Table of contents

-   [How to use this handbook](#how-to-use-this-handbook)
-   [How to read the syntax examples](#how-to-read-the-syntax-examples)
-   [Environment and common imports](#environment-and-common-imports)
-   [Task 1 -- SQL Automation Using
    Python](#task-1----sql-automation-using-python)
    -   [Q1. How do you connect Python to
        MySQL?](#q1-how-do-you-connect-python-to-mysql)
    -   [Q2. How do you read database credentials from
        `config.ini`?](#q2-how-do-you-read-database-credentials-from-configini)
    -   [Q3. How do you create a table using
        Python?](#q3-how-do-you-create-a-table-using-python)
    -   [Q4. How do you insert one or more
        records?](#q4-how-do-you-insert-one-or-more-records)
    -   [Q5. How do you read and execute SQL statements from a `.sql`
        file?](#q5-how-do-you-read-and-execute-sql-statements-from-a-sql-file)
    -   [Q6. How do you retrieve records from
        MySQL?](#q6-how-do-you-retrieve-records-from-mysql)
    -   [Q7. How do you handle errors and roll back a
        transaction?](#q7-how-do-you-handle-errors-and-roll-back-a-transaction)
    -   [Q8. How do you create a timestamped log
        file?](#q8-how-do-you-create-a-timestamped-log-file)
-   [Task 2 -- CSV to MySQL
    Automation](#task-2----csv-to-mysql-automation)
    -   [Q1. How do you read a CSV file as
        dictionaries?](#q1-how-do-you-read-a-csv-file-as-dictionaries)
    -   [Q2. How do you validate that required columns
        exist?](#q2-how-do-you-validate-that-required-columns-exist)
    -   [Q3. How do you detect blank
        values?](#q3-how-do-you-detect-blank-values)
    -   [Q4. How do you remove spaces from CSV
        fields?](#q4-how-do-you-remove-spaces-from-csv-fields)
    -   [Q5. How do you convert CSV rows into tuples for
        insertion?](#q5-how-do-you-convert-csv-rows-into-tuples-for-insertion)
    -   [Q6. How do you create the target
        table?](#q6-how-do-you-create-the-target-table)
    -   [Q7. How do you insert all CSV records into
        MySQL?](#q7-how-do-you-insert-all-csv-records-into-mysql)
    -   [Q8. How do you skip duplicate primary
        keys?](#q8-how-do-you-skip-duplicate-primary-keys)
    -   [Q9. How do you verify the target table row
        count?](#q9-how-do-you-verify-the-target-table-row-count)
    -   [Q10. How do you export dictionaries to another
        CSV?](#q10-how-do-you-export-dictionaries-to-another-csv)
-   [Task 3 -- Clinical Orders ETL](#task-3----clinical-orders-etl)
    -   [Q1. How do you check whether an input file exists and is not
        empty?](#q1-how-do-you-check-whether-an-input-file-exists-and-is-not-empty)
    -   [Q2. How do you validate the required CSV
        columns?](#q2-how-do-you-validate-the-required-csv-columns)
    -   [Q3. How do you remove whitespace and unwanted symbols from a
        site
        name?](#q3-how-do-you-remove-whitespace-and-unwanted-symbols-from-a-site-name)
    -   [Q4. How do you standardise text
        case?](#q4-how-do-you-standardise-text-case)
    -   [Q5. How do you validate mandatory
        IDs?](#q5-how-do-you-validate-mandatory-ids)
    -   [Q6. How do you validate that kits ordered is a positive
        integer?](#q6-how-do-you-validate-that-kits-ordered-is-a-positive-integer)
    -   [Q7. How do you remove currency symbols and convert unit
        cost?](#q7-how-do-you-remove-currency-symbols-and-convert-unit-cost)
    -   [Q8. How do you standardise the order
        date?](#q8-how-do-you-standardise-the-order-date)
    -   [Q9. How do you calculate total order
        value?](#q9-how-do-you-calculate-total-order-value)
    -   [Q10. How do you assign an order
        priority?](#q10-how-do-you-assign-an-order-priority)
    -   [Q11. How do you identify duplicate order
        IDs?](#q11-how-do-you-identify-duplicate-order-ids)
    -   [Q12. How do you identify duplicate business records even if
        their order IDs
        differ?](#q12-how-do-you-identify-duplicate-business-records-even-if-their-order-ids-differ)
    -   [Q13. How do you separate valid and rejected
        records?](#q13-how-do-you-separate-valid-and-rejected-records)
    -   [Q14. How do you export rejected records to
        CSV?](#q14-how-do-you-export-rejected-records-to-csv)
    -   [Q15. How do you insert valid records into
        MySQL?](#q15-how-do-you-insert-valid-records-into-mysql)
    -   [Q16. How do you verify clinical orders using
        SQL?](#q16-how-do-you-verify-clinical-orders-using-sql)
-   [Task 4 -- Python Web Scraping](#task-4----python-web-scraping)
    -   [Q1. How do you fetch a
        webpage?](#q1-how-do-you-fetch-a-webpage)
    -   [Q2. How do you parse HTML using
        BeautifulSoup?](#q2-how-do-you-parse-html-using-beautifulsoup)
    -   [Q3. How do you extract book
        titles?](#q3-how-do-you-extract-book-titles)
    -   [Q4. How do you extract book
        prices?](#q4-how-do-you-extract-book-prices)
    -   [Q5. How do you extract
        availability?](#q5-how-do-you-extract-availability)
    -   [Q6. How do you extract star
        ratings?](#q6-how-do-you-extract-star-ratings)
    -   [Q7. How do you store extracted details in a list of
        dictionaries?](#q7-how-do-you-store-extracted-details-in-a-list-of-dictionaries)
    -   [Q8. How do you scrape multiple
        pages?](#q8-how-do-you-scrape-multiple-pages)
    -   [Q9. How do you convert scraped data into a
        DataFrame?](#q9-how-do-you-convert-scraped-data-into-a-dataframe)
    -   [Q10. How do you clean and convert DataFrame
        columns?](#q10-how-do-you-clean-and-convert-dataframe-columns)
    -   [Q11. How do you export the DataFrame into
        CSV?](#q11-how-do-you-export-the-dataframe-into-csv)
    -   [Q12. How do you load a DataFrame into
        SQLite?](#q12-how-do-you-load-a-dataframe-into-sqlite)
    -   [Q13. How do you verify the SQLite record
        count?](#q13-how-do-you-verify-the-sqlite-record-count)
    -   [Q14. How do you handle HTTP
        errors?](#q14-how-do-you-handle-http-errors)
-   [Task 5 -- JSON and XML Data
    Ingestion](#task-5----json-and-xml-data-ingestion)
    -   [Part A -- JSON telemetry](#part-a----json-telemetry)
    -   [Q1. How do you read a JSON
        file?](#q1-how-do-you-read-a-json-file)
    -   [Q2. How do you access feed
        metadata?](#q2-how-do-you-access-feed-metadata)
    -   [Q3. How do you loop through
        shipments?](#q3-how-do-you-loop-through-shipments)
    -   [Q4. How do you access nested material and telemetry
        values?](#q4-how-do-you-access-nested-material-and-telemetry-values)
    -   [Q5. How do you safely access an optional
        key?](#q5-how-do-you-safely-access-an-optional-key)
    -   [Q6. How do you extract the latest
        checkpoint?](#q6-how-do-you-extract-the-latest-checkpoint)
    -   [Q7. How do you flatten nested JSON into one dictionary per
        shipment?](#q7-how-do-you-flatten-nested-json-into-one-dictionary-per-shipment)
    -   [Q8. How do you identify temperature
        excursions?](#q8-how-do-you-identify-temperature-excursions)
    -   [Q9. How do you validate
        humidity?](#q9-how-do-you-validate-humidity)
    -   [Q10. How do you create a DataFrame and export
        CSV?](#q10-how-do-you-create-a-dataframe-and-export-csv)
    -   [Q11. How do you handle invalid
        JSON?](#q11-how-do-you-handle-invalid-json)
    -   [Q12. How do you load JSON-derived data into
        SQLite?](#q12-how-do-you-load-json-derived-data-into-sqlite)
    -   [Q13. How do you find temperature breaches using
        SQL?](#q13-how-do-you-find-temperature-breaches-using-sql)
    -   [Part B -- XML supplier ASN](#part-b----xml-supplier-asn)
    -   [Q1. How do you parse an XML
        file?](#q1-how-do-you-parse-an-xml-file)
    -   [Q2. How do you find all shipment
        elements?](#q2-how-do-you-find-all-shipment-elements)
    -   [Q3. How do you get an XML
        attribute?](#q3-how-do-you-get-an-xml-attribute)
    -   [Q4. How do you extract supplier
        attributes?](#q4-how-do-you-extract-supplier-attributes)
    -   [Q5. How do you extract element
        text?](#q5-how-do-you-extract-element-text)
    -   [Q6. How do you extract nested line
        items?](#q6-how-do-you-extract-nested-line-items)
    -   [Q7. How do you safely handle an optional XML element such as
        batch
        number?](#q7-how-do-you-safely-handle-an-optional-xml-element-such-as-batch-number)
    -   [Q8. How do you calculate the total value of a line
        item?](#q8-how-do-you-calculate-the-total-value-of-a-line-item)
    -   [Q9. How do you flatten XML into
        dictionaries?](#q9-how-do-you-flatten-xml-into-dictionaries)
    -   [Q10. How do you convert XML records into a DataFrame and
        CSV?](#q10-how-do-you-convert-xml-records-into-a-dataframe-and-csv)
    -   [Q11. How do you handle invalid
        XML?](#q11-how-do-you-handle-invalid-xml)
    -   [Q12. How do you load XML-derived records into
        SQLite?](#q12-how-do-you-load-xml-derived-records-into-sqlite)
    -   [Q13. How do you calculate supplier-wise shipment
        totals?](#q13-how-do-you-calculate-supplier-wise-shipment-totals)
-   [Reusable general syntax library](#reusable-general-syntax-library)
-   [Common Python operations](#common-python-operations)
-   [Common SQL reference](#common-sql-reference)
-   [Debugging checklist](#debugging-checklist)
-   [Practice question bank](#practice-question-bank)

## How to use this handbook

For each scenario:

1.  Identify the input, required transformation and expected output.
2.  Break the task into small steps.
3.  Search official documentation for syntax when needed.
4.  Write the code yourself and run it.
5.  Check the output and handle edge cases.

The examples below are **learning templates**. Adjust filenames, column
names, database credentials, table schemas and business rules to match
the question you receive. Never assume a sample website's HTML structure
or a CSV's column names without checking them.

## How to read the syntax examples

Each task question is linked individually in the table of contents. The
task sections contain project-oriented answers. The **Reusable general
syntax library** provides generalized templates and a concrete example
from the projects. Placeholders such as `file_name.csv`, `table_name`,
and `column_name` should be replaced only after checking the actual
input schema.

For each operation, learn the **General syntax** first, then compare it
with the **Project example**. The project example uses real filenames
and field names from the supplied five-task project archive.

## Environment and common imports

Install the packages used by the projects:

``` bash
python -m pip install mysql-connector-python pandas requests beautifulsoup4 sqlalchemy
```

Built-in modules used in the projects include `csv`, `json`, `sqlite3`,
`configparser`, `logging`, `os`, `re`, `datetime`, `decimal`, `pathlib`
and `xml.etree.ElementTree`.

Common imports:

``` python
import os
import csv
import json
import re
import sqlite3
import configparser
import logging
from datetime import datetime
from decimal import Decimal
import xml.etree.ElementTree as ET

import mysql.connector
import pandas as pd
import requests
from bs4 import BeautifulSoup
```

------------------------------------------------------------------------

# Task 1 -- SQL Automation Using Python

**Original project files:** `main.py`, `config.ini`, `ddl.sql`,
`dml.sql`

**Core workflow:** Read configuration → connect to MySQL → execute DDL →
execute DML → commit → handle errors → close resources.

The sample SQL files create an `employees` table with `emp_id`,
`emp_name`, `salary`, `department` and `joining_date`, then insert
sample employees.

### Q1. How do you connect Python to MySQL?

``` python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost",
    user="root",
    password="your_password",
    database="company_db"
)

cursor = conn.cursor()
print("Connected successfully")
```

### Q2. How do you read database credentials from `config.ini`?

Example `config.ini`:

``` ini
[mysql]
host = localhost
user = root
password = your_password
database = company_db
```

Python:

``` python
import configparser

config = configparser.ConfigParser()
loaded = config.read("config.ini")

if not loaded or not config.has_section("mysql"):
    raise ValueError("Missing config.ini or [mysql] section")

host = config["mysql"]["host"]
user = config["mysql"]["user"]
password = config["mysql"]["password"]
database = config["mysql"]["database"]
```

### Q3. How do you create a table using Python?

``` python
create_query = """
CREATE TABLE IF NOT EXISTS employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    salary DECIMAL(10,2),
    department VARCHAR(50),
    joining_date DATE
)
"""

cursor.execute(create_query)
conn.commit()
```

### Q4. How do you insert one or more records?

Use parameterized queries rather than joining user-provided values into
SQL strings.

``` python
insert_query = """
INSERT INTO employees
(emp_id, emp_name, salary, department, joining_date)
VALUES (%s, %s, %s, %s, %s)
"""

records = [
    (1, "Arun", 30000, "IT", "2025-01-10"),
    (2, "Priya", 35000, "HR", "2025-02-15")
]

cursor.executemany(insert_query, records)
conn.commit()
print("Inserted:", cursor.rowcount)
```

### Q5. How do you read and execute SQL statements from a `.sql` file?

For a simple SQL file containing statements separated by semicolons:

``` python
def execute_sql_file(cursor, filename):
    with open(filename, "r", encoding="utf-8") as file:
        script = file.read()

    for statement in script.split(";"):
        if statement.strip():
            cursor.execute(statement)

execute_sql_file(cursor, "ddl.sql")
execute_sql_file(cursor, "dml.sql")
conn.commit()
```

**Note:** Splitting on semicolons is suitable only for simple scripts.
It can fail when semicolons occur inside strings, stored procedures or
complex SQL constructs. For more complex scripts, use an appropriate SQL
script runner.

### Q6. How do you retrieve records from MySQL?

``` python
cursor.execute("SELECT * FROM employees")

for row in cursor.fetchall():
    print(row)
```

-   `fetchone()` -- one row.
-   `fetchmany(5)` -- up to five rows.
-   `fetchall()` -- all remaining rows.

### Q7. How do you handle errors and roll back a transaction?

``` python
try:
    cursor.execute(
        "INSERT INTO employees "
        "(emp_id, emp_name, salary, department, joining_date) "
        "VALUES (%s, %s, %s, %s, %s)",
        (3, "Kumar", 40000, "IT", "2025-03-20")
    )
    conn.commit()

except mysql.connector.Error as error:
    conn.rollback()
    print("Database error:", error)

finally:
    cursor.close()
    conn.close()
```

### Q8. How do you create a timestamped log file?

``` python
import os
import logging
from datetime import datetime

os.makedirs("logs", exist_ok=True)

stamp = datetime.now().strftime("%Y%m%d_%H%M%S")
log_path = f"logs/main_{stamp}.log"

logging.basicConfig(
    filename=log_path,
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Process started")
logging.info("Database connected")
logging.info("Process completed")
```

------------------------------------------------------------------------

# Task 2 -- CSV to MySQL Automation

**Original project files:** `read_csv.py`, `dim_territory.csv`,
`config.ini`

**Actual CSV columns:** `territory_id`, `territory_name`, `region`

**Core workflow:** Read config → connect to MySQL → validate CSV headers
and values → create `dim_territory` → insert records → verify table →
close resources.

### Q1. How do you read a CSV file as dictionaries?

``` python
import csv

with open("dim_territory.csv", "r", newline="",
          encoding="utf-8-sig") as file:
    reader = csv.DictReader(file)

    for row in reader:
        print(row)
```

`DictReader` uses the header row as dictionary keys.

### Q2. How do you validate that required columns exist?

``` python
required_columns = {
    "territory_id",
    "territory_name",
    "region"
}

with open("dim_territory.csv", "r",
          encoding="utf-8-sig") as file:
    reader = csv.DictReader(file)

    actual_columns = set(reader.fieldnames or [])
    missing = required_columns - actual_columns

    if missing:
        raise ValueError(f"Missing columns: {missing}")
```

### Q3. How do you detect blank values?

``` python
for row in reader:
    if not all(
        row.get(column) and row[column].strip()
        for column in required_columns
    ):
        print("Invalid row:", row)
```

### Q4. How do you remove spaces from CSV fields?

``` python
clean_row = {
    key: value.strip() if value else ""
    for key, value in row.items()
}
```

### Q5. How do you convert CSV rows into tuples for insertion?

``` python
records = []

with open("dim_territory.csv", "r",
          encoding="utf-8-sig") as file:
    reader = csv.DictReader(file)

    for row in reader:
        records.append((
            row["territory_id"].strip(),
            row["territory_name"].strip(),
            row["region"].strip()
        ))

print(records)
```

### Q6. How do you create the target table?

``` python
create_query = """
CREATE TABLE IF NOT EXISTS dim_territory (
    territory_id VARCHAR(10) PRIMARY KEY,
    territory_name VARCHAR(100) NOT NULL,
    region VARCHAR(50) NOT NULL
)
"""

cursor.execute(create_query)
```

### Q7. How do you insert all CSV records into MySQL?

``` python
insert_query = """
INSERT INTO dim_territory
(territory_id, territory_name, region)
VALUES (%s, %s, %s)
"""

cursor.executemany(insert_query, records)
conn.commit()

print("Inserted:", cursor.rowcount)
```

### Q8. How do you skip duplicate primary keys?

``` python
inserted = 0
skipped = 0

for record in records:
    try:
        cursor.execute(insert_query, record)
        inserted += 1

    except mysql.connector.IntegrityError as error:
        if error.errno == 1062:  # MySQL duplicate-entry error
            skipped += 1
        else:
            raise

conn.commit()

print("Inserted:", inserted)
print("Skipped:", skipped)
```

This example handles duplicate-key errors. Other integrity errors should
not silently be treated as duplicates.

### Q9. How do you verify the target table row count?

``` python
cursor.execute("SELECT COUNT(*) FROM dim_territory")
total = cursor.fetchone()[0]
print("Total records:", total)
```

### Q10. How do you export dictionaries to another CSV?

``` python
fieldnames = ["territory_id", "territory_name", "region"]

with open("territory_output.csv", "w",
          newline="", encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(clean_records)
```

Here, `clean_records` must be a list of dictionaries.

------------------------------------------------------------------------

# Task 3 -- Clinical Orders ETL

**Original project files:** `etl_clinical_orders.py`,
`clinical_site_orders.csv`, `ddl_setup.sql`, `verification_queries.sql`,
`rejected_orders.csv`

**Actual source columns:** `order_id`, `site_id`, `site_name`,
`therapeutic_area`, `kits_ordered`, `unit_cost_usd`, `order_date`,
`site_email`, `status`.

**Core workflow:** File-level validation → row validation → cleansing →
transformation → duplicate checks → rejected-record CSV → MySQL load →
verification.

### Q1. How do you check whether an input file exists and is not empty?

``` python
import os

file_path = "clinical_site_orders.csv"

if not os.path.isfile(file_path):
    raise FileNotFoundError(file_path)

if os.path.getsize(file_path) == 0:
    raise ValueError("Input file is empty")
```

### Q2. How do you validate the required CSV columns?

``` python
required_columns = [
    "order_id", "site_id", "site_name",
    "therapeutic_area", "kits_ordered",
    "unit_cost_usd", "order_date",
    "site_email", "status"
]

with open(file_path, "r", newline="",
          encoding="utf-8-sig") as file:
    reader = csv.DictReader(file)

    actual_columns = reader.fieldnames or []
    missing = [
        column for column in required_columns
        if column not in actual_columns
    ]

    if missing:
        raise ValueError(f"Missing columns: {missing}")
```

### Q3. How do you remove whitespace and unwanted symbols from a site name?

``` python
import re

site_name = "  ABC#@ Hospital!  "

clean_name = re.sub(r"[#!@]", "", site_name).strip()
print(clean_name)
```

### Q4. How do you standardise text case?

``` python
therapeutic_area = "clinical research"
status = "approved"

therapeutic_area = therapeutic_area.title()
status = status.upper()
```

### Q5. How do you validate mandatory IDs?

``` python
order_id = (row.get("order_id") or "").strip()
site_id = (row.get("site_id") or "").strip()

if not order_id or not site_id:
    rejection_reason = "NULL_PRIMARY_KEY"
```

### Q6. How do you validate that kits ordered is a positive integer?

``` python
try:
    kits_ordered = int(row.get("kits_ordered", ""))

    if kits_ordered <= 0:
        raise ValueError("Quantity must be positive")

except (ValueError, TypeError):
    rejection_reason = "INVALID_KITS_ORDERED_QUANTITY"
```

### Q7. How do you remove currency symbols and convert unit cost?

``` python
from decimal import Decimal, InvalidOperation

cost_text = row["unit_cost_usd"].replace("$", "").replace(",", "")

try:
    unit_cost = Decimal(cost_text).quantize(Decimal("0.01"))
except InvalidOperation:
    raise ValueError("Invalid unit cost")
```

### Q8. How do you standardise the order date?

``` python
from datetime import datetime

date_value = row["order_date"]

parsed_date = datetime.strptime(date_value, "%Y-%m-%d")
standard_date = parsed_date.strftime("%Y-%m-%d")
```

Use the input format specified by the source data. If the input format
is `DD-MM-YYYY`, use `%d-%m-%Y` instead.

### Q9. How do you calculate total order value?

``` python
from decimal import Decimal

kits_ordered = 20
unit_cost = Decimal("150.00")

total_order_value = Decimal(kits_ordered) * unit_cost
print(total_order_value)
```

### Q10. How do you assign an order priority?

The project uses these thresholds:

-   HIGH: value ≥ 5000
-   MEDIUM: value ≥ 2500 and below 5000
-   STANDARD: below 2500

``` python
if total_order_value >= Decimal("5000.00"):
    priority = "HIGH"
elif total_order_value >= Decimal("2500.00"):
    priority = "MEDIUM"
else:
    priority = "STANDARD"
```

### Q11. How do you identify duplicate order IDs?

``` python
seen_order_ids = set()

for row in records:
    order_id = row["order_id"].strip()

    if order_id in seen_order_ids:
        print("Duplicate order ID:", order_id)
        continue

    seen_order_ids.add(order_id)
    print("New order:", order_id)
```

### Q12. How do you identify duplicate business records even if their order IDs differ?

The project compares source business fields except `order_id`.

``` python
seen_signatures = set()

for row in records:
    signature = tuple(
        (column, (row.get(column) or "").strip())
        for column in row
        if column != "order_id"
    )

    if signature in seen_signatures:
        print("Duplicate business record")
        continue

    seen_signatures.add(signature)
```

### Q13. How do you separate valid and rejected records?

``` python
valid_records = []
rejected_records = []

for row in records:
    if row.get("order_id") and row.get("site_id"):
        valid_records.append(row)
    else:
        rejected = row.copy()
        rejected["rejection_reason"] = "NULL_PRIMARY_KEY"
        rejected_records.append(rejected)
```

A production version should attach the specific reason returned by each
validation rule, as the original ETL does.

### Q14. How do you export rejected records to CSV?

``` python
if rejected_records:
    fieldnames = list(rejected_records[0].keys())

    with open("rejected_orders.csv", "w",
              newline="", encoding="utf-8") as file:
        writer = csv.DictWriter(file, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(rejected_records)
```

### Q15. How do you insert valid records into MySQL?

Use the actual target table schema and insert all required columns.

``` python
insert_query = """
INSERT INTO clinical_site_orders
(order_id, site_id, site_name, therapeutic_area,
 kits_ordered, unit_cost_usd, order_date, site_email,
 status, total_order_value_usd, order_priority_tier)
VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s)
"""

# Build each tuple in exactly the same column order.
cursor.executemany(insert_query, insert_records)
conn.commit()
```

### Q16. How do you verify clinical orders using SQL?

Overall summary:

``` sql
SELECT
    COUNT(*) AS total_orders,
    SUM(total_order_value_usd) AS total_value,
    AVG(total_order_value_usd) AS average_value
FROM clinical_site_orders;
```

Therapeutic-area summary:

``` sql
SELECT
    therapeutic_area,
    COUNT(order_id) AS total_orders,
    SUM(kits_ordered) AS total_kits,
    SUM(total_order_value_usd) AS gross_spend_usd
FROM clinical_site_orders
GROUP BY therapeutic_area
ORDER BY gross_spend_usd DESC;
```

Priority summary:

``` sql
SELECT
    order_priority_tier,
    COUNT(*) AS order_count,
    SUM(total_order_value_usd) AS tier_value_usd
FROM clinical_site_orders
GROUP BY order_priority_tier;
```

------------------------------------------------------------------------

# Task 4 -- Python Web Scraping

**Original project files:** `web_scraper_pipeline.py`, `config.ini`,
`raw_scraped_catalog.csv`, `books.db`

**Website used:** Books to Scrape.

**Core workflow:** Send HTTP request → check response → parse HTML →
extract book data → scrape multiple pages → Pandas transformation → CSV
export → SQLite load → SQL verification.

### Q1. How do you fetch a webpage?

``` python
import requests

url = "https://books.toscrape.com/"

response = requests.get(url, timeout=30)

if response.status_code == 200:
    print("Page fetched successfully")
else:
    print("HTTP status:", response.status_code)
```

### Q2. How do you parse HTML using BeautifulSoup?

``` python
from bs4 import BeautifulSoup

soup = BeautifulSoup(response.text, "html.parser")
```

### Q3. How do you extract book titles?

``` python
books = soup.select("article.product_pod")

for book in books:
    title = book.select_one("h3 a")["title"]
    print(title)
```

### Q4. How do you extract book prices?

``` python
for book in books:
    price_text = book.select_one(
        "p.price_color"
    ).get_text(strip=True)

    price = float(price_text.replace("£", "").strip())
    print(price)
```

### Q5. How do you extract availability?

``` python
for book in books:
    availability = book.select_one(
        "p.instock.availability"
    ).get_text(" ", strip=True)

    print(availability)
```

### Q6. How do you extract star ratings?

``` python
RATING_MAP = {
    "One": 1,
    "Two": 2,
    "Three": 3,
    "Four": 4,
    "Five": 5
}

for book in books:
    classes = book.select_one("p.star-rating")["class"]

    rating_word = next(
        value for value in classes
        if value != "star-rating"
    )

    rating = RATING_MAP[rating_word]
    print(rating)
```

### Q7. How do you store extracted details in a list of dictionaries?

``` python
records = []

for book in books:
    title = book.select_one("h3 a")["title"]
    price_text = book.select_one(
        "p.price_color"
    ).get_text(strip=True)

    price = float(price_text.replace("£", ""))

    availability = book.select_one(
        "p.instock.availability"
    ).get_text(" ", strip=True)

    records.append({
        "title": title,
        "price_gbp": price,
        "availability": availability
    })
```

### Q8. How do you scrape multiple pages?

The original project scrapes five pages and expects 100 books.

``` python
all_records = []

for page_number in range(1, 6):
    url = (
        "https://books.toscrape.com/catalogue/"
        f"page-{page_number}.html"
    )

    response = requests.get(url, timeout=30)
    response.raise_for_status()

    soup = BeautifulSoup(response.text, "html.parser")
    books = soup.select("article.product_pod")

    for book in books:
        title = book.select_one("h3 a")["title"]
        all_records.append({"title": title})

print("Total extracted:", len(all_records))
```

### Q9. How do you convert scraped data into a DataFrame?

``` python
import pandas as pd

df = pd.DataFrame(all_records)

print(df.head())
print(df.info())
print(df.shape)
```

### Q10. How do you clean and convert DataFrame columns?

``` python
df["price_gbp"] = pd.to_numeric(
    df["price_gbp"],
    errors="coerce"
)

df["scraped_at"] = pd.to_datetime(
    df["scraped_at"],
    errors="coerce"
)
```

### Q11. How do you export the DataFrame into CSV?

``` python
df.to_csv("raw_scraped_catalog.csv", index=False)
```

### Q12. How do you load a DataFrame into SQLite?

``` python
import sqlite3

conn = sqlite3.connect("books.db")

df.to_sql(
    "books_staging",
    conn,
    if_exists="replace",
    index=False
)

conn.close()
```

`replace` drops and recreates the table. Use `append` when you want to
add rows to an existing table, and design duplicate handling separately.

### Q13. How do you verify the SQLite record count?

``` python
conn = sqlite3.connect("books.db")
cursor = conn.cursor()

cursor.execute("SELECT COUNT(*) FROM books_staging")
print("Rows:", cursor.fetchone()[0])

conn.close()
```

### Q14. How do you handle HTTP errors?

``` python
try:
    response = requests.get(url, timeout=30)
    response.raise_for_status()

except requests.exceptions.Timeout:
    print("Request timed out")

except requests.exceptions.RequestException as error:
    print("Request failed:", error)
```

**Web scraping reminder:** Check the website's terms, robots policy and
request limits. Use reasonable delays and do not bypass access controls.

------------------------------------------------------------------------

# Task 5 -- JSON and XML Data Ingestion

**Original project files:** `parse_json_telemetry.py`,
`parse_xml_asn.py`, `config/config.ini`, `data/`, `output/`,
`database/pharmaceutical_db.sqlite`

Both scripts use configuration, file validation, parsing, flattening,
Pandas, CSV export, SQLite loading, SQL verification and logging.

## Part A -- JSON telemetry

The sample JSON contains:

-   Feed metadata: batch ID, generated timestamp and source system.
-   Shipment data: container ID and carrier.
-   Nested material data: code, name and maximum required temperature.
-   Nested telemetry: current temperature, humidity and status.
-   Checkpoints: timestamps and locations.

### Q1. How do you read a JSON file?

``` python
import json

with open("cold_chain_telemetry.json", "r",
          encoding="utf-8") as file:
    data = json.load(file)
```

### Q2. How do you access feed metadata?

``` python
batch_id = data["feed_metadata"]["batch_id"]
generated_at = data["feed_metadata"]["generated_at"]
source_system = data["feed_metadata"]["source_system"]

print(batch_id, generated_at, source_system)
```

### Q3. How do you loop through shipments?

``` python
for shipment in data["shipments"]:
    print(shipment["container_id"])
```

### Q4. How do you access nested material and telemetry values?

``` python
for shipment in data["shipments"]:
    container_id = shipment["container_id"]
    material_name = shipment["material"]["name"]
    current_temp = shipment["telemetry"]["current_temp_c"]
    humidity = shipment["telemetry"]["humidity_pct"]

    print(container_id, material_name, current_temp, humidity)
```

### Q5. How do you safely access an optional key?

``` python
status = shipment.get("status", "UNKNOWN")
```

For nested optional dictionaries, check each level before accessing it.

### Q6. How do you extract the latest checkpoint?

``` python
checkpoints = shipment.get("checkpoints", [])

latest_location = (
    checkpoints[-1].get("location")
    if checkpoints
    else None
)

print(latest_location)
```

### Q7. How do you flatten nested JSON into one dictionary per shipment?

``` python
records = []

for shipment in data["shipments"]:
    record = {
        "batch_id": data["feed_metadata"]["batch_id"],
        "container_id": shipment["container_id"],
        "carrier": shipment["carrier"],
        "material_code": shipment["material"]["code"],
        "material_name": shipment["material"]["name"],
        "required_temp_max_c": shipment["material"]["required_temp_max_c"],
        "current_temp_c": shipment["telemetry"]["current_temp_c"],
        "humidity_pct": shipment["telemetry"]["humidity_pct"],
        "status": shipment["telemetry"]["status"],
        "latest_location": (
            shipment["checkpoints"][-1]["location"]
            if shipment.get("checkpoints") else None
        )
    }

    records.append(record)
```

### Q8. How do you identify temperature excursions?

``` python
for shipment in data["shipments"]:
    current = shipment["telemetry"]["current_temp_c"]
    maximum = shipment["material"]["required_temp_max_c"]

    if current > maximum:
        flag = "BREACH"
    else:
        flag = "NORMAL"

    print(shipment["container_id"], flag)
```

The comparison uses the maximum temperature specified for each
shipment's material.

### Q9. How do you validate humidity?

``` python
humidity = shipment["telemetry"]["humidity_pct"]

if not 0 <= humidity <= 100:
    print("Invalid humidity")
else:
    print("Valid humidity")
```

### Q10. How do you create a DataFrame and export CSV?

``` python
import pandas as pd

df = pd.DataFrame(records)

print(df.head())
print(df.info())

df.to_csv("parsed_json_telemetry.csv", index=False)
```

### Q11. How do you handle invalid JSON?

``` python
try:
    with open("cold_chain_telemetry.json", "r",
              encoding="utf-8") as file:
        data = json.load(file)

except FileNotFoundError:
    print("JSON file not found")

except json.JSONDecodeError as error:
    print("Invalid JSON:", error)
```

### Q12. How do you load JSON-derived data into SQLite?

``` python
import sqlite3

conn = sqlite3.connect("pharmaceutical_db.sqlite")

df.to_sql(
    "stg_json_cold_chain",
    conn,
    if_exists="append",
    index=False
)

conn.close()
```

For repeatable batch ingestion, use a transaction and a batch key to
replace or upsert the relevant batch rather than blindly appending
duplicates. The original project uses batch-aware loading.

### Q13. How do you find temperature breaches using SQL?

``` sql
SELECT
    container_id,
    current_temp_c,
    required_temp_max_c
FROM stg_json_cold_chain
WHERE current_temp_c > required_temp_max_c;
```

## Part B -- XML supplier ASN

The sample XML contains:

-   Root element: `asn_feed`.
-   Shipment attribute: `id`.
-   Supplier attributes: `supplier_id`, `supplier_name`.
-   Shipment element: `dispatch_date`.
-   Nested `line_items/item`.
-   Item attribute: `item_id`.
-   Material code, material name, batch number, quantity and unit price.

### Q1. How do you parse an XML file?

``` python
import xml.etree.ElementTree as ET

tree = ET.parse("supplier_asn_feed.xml")
root = tree.getroot()

print(root.tag)
```

### Q2. How do you find all shipment elements?

``` python
shipments = root.findall("shipment")

for shipment in shipments:
    print(shipment)
```

### Q3. How do you get an XML attribute?

``` python
for shipment in shipments:
    shipment_id = shipment.get("id")
    print(shipment_id)
```

### Q4. How do you extract supplier attributes?

``` python
for shipment in shipments:
    supplier = shipment.find("supplier")

    supplier_id = supplier.get("supplier_id")
    supplier_name = supplier.get("supplier_name")

    print(supplier_id, supplier_name)
```

### Q5. How do you extract element text?

``` python
dispatch_date = shipment.find("dispatch_date").text.strip()
```

### Q6. How do you extract nested line items?

``` python
for shipment in shipments:
    shipment_id = shipment.get("id")
    line_items = shipment.find("line_items")

    for item in line_items.findall("item"):
        material_code = item.find("material_code").text.strip()
        material_name = item.find("material_name").text.strip()
        quantity = item.find("qty_shipped").text.strip()

        print(shipment_id, material_code, material_name, quantity)
```

### Q7. How do you safely handle an optional XML element such as batch number?

``` python
batch_element = item.find("batch_number")

batch_number = (
    batch_element.text.strip()
    if batch_element is not None and batch_element.text
    else None
)
```

### Q8. How do you calculate the total value of a line item?

``` python
from decimal import Decimal

quantity = Decimal("500")
unit_price = Decimal("120.50")

line_value = quantity * unit_price
print(line_value)
```

### Q9. How do you flatten XML into dictionaries?

``` python
records = []

for shipment in shipments:
    shipment_id = shipment.get("id")
    supplier = shipment.find("supplier")

    supplier_id = supplier.get("supplier_id")
    supplier_name = supplier.get("supplier_name")
    dispatch_date = shipment.find("dispatch_date").text.strip()

    line_items = shipment.find("line_items")

    for item in line_items.findall("item"):
        batch_element = item.find("batch_number")

        batch_number = (
            batch_element.text.strip()
            if batch_element is not None and batch_element.text
            else None
        )

        quantity = int(item.find("qty_shipped").text)
        unit_price = Decimal(item.find("unit_price_usd").text)

        records.append({
            "shipment_id": shipment_id,
            "supplier_id": supplier_id,
            "supplier_name": supplier_name,
            "dispatch_date": dispatch_date,
            "material_code": item.find("material_code").text.strip(),
            "material_name": item.find("material_name").text.strip(),
            "batch_number": batch_number,
            "qty_shipped": quantity,
            "unit_price_usd": float(unit_price),
            "line_value_usd": float(quantity * unit_price)
        })
```

### Q10. How do you convert XML records into a DataFrame and CSV?

``` python
import pandas as pd

df = pd.DataFrame(records)

df.to_csv("parsed_xml_asn.csv", index=False)

print(df.head())
print(df.info())
```

### Q11. How do you handle invalid XML?

``` python
try:
    tree = ET.parse("supplier_asn_feed.xml")
    root = tree.getroot()

except FileNotFoundError:
    print("XML file not found")

except ET.ParseError as error:
    print("Invalid XML:", error)
```

### Q12. How do you load XML-derived records into SQLite?

``` python
import sqlite3

conn = sqlite3.connect("pharmaceutical_db.sqlite")

df.to_sql(
    "stg_xml_supplier_asn",
    conn,
    if_exists="append",
    index=False
)

conn.close()
```

### Q13. How do you calculate supplier-wise shipment totals?

``` sql
SELECT
    supplier_id,
    supplier_name,
    COUNT(DISTINCT shipment_id) AS shipment_count,
    SUM(qty_shipped) AS total_units,
    SUM(line_value_usd) AS total_value_usd
FROM stg_xml_supplier_asn
GROUP BY supplier_id, supplier_name;
```

------------------------------------------------------------------------

# Common Python operations

These patterns can be reused in all five tasks.

## Strings

``` python
name = "  clinical research  "

name.strip()
name.upper()
name.lower()
name.title()
name.replace("clinical", "medical")
```

## Lists

``` python
values = [10, 20, 30, 20]

len(values)
max(values)
min(values)
sum(values)
sorted(values)
```

Remove duplicates while preserving order:

``` python
unique_values = list(dict.fromkeys(values))
```

## Dictionaries

``` python
employee = {
    "id": 1,
    "name": "Arun",
    "salary": 30000
}

employee["name"]
employee.get("department", "Unknown")
employee.keys()
employee.values()
employee.items()
```

## Sets -- duplicate detection

``` python
seen = set()

for value in [101, 102, 101, 103]:
    if value in seen:
        print("Duplicate:", value)
    else:
        seen.add(value)
```

## Functions

``` python
def calculate_total(quantity, price):
    return quantity * price

result = calculate_total(10, 250)
print(result)
```

## File handling

``` python
with open("input.txt", "r", encoding="utf-8") as file:
    content = file.read()
```

## File and directory operations

``` python
import os

os.path.exists("data.csv")
os.path.isfile("data.csv")
os.path.getsize("data.csv")
os.makedirs("logs", exist_ok=True)
```

## Exception handling

``` python
try:
    value = int("123")

except ValueError as error:
    print("Conversion failed:", error)

finally:
    print("Execution finished")
```

## Logging

``` python
import logging

logging.basicConfig(
    filename="process.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Process started")
logging.warning("Missing value found")
logging.error("Process failed")
```

## Pandas quick reference

  Scenario                       Syntax
  ------------------------------ -----------------------------------------------
  Create DataFrame               `pd.DataFrame(records)`
  Read CSV                       `pd.read_csv("data.csv")`
  First five rows                `df.head()`
  Last five rows                 `df.tail()`
  Column names                   `df.columns`
  Data types and null counts     `df.info()`
  Statistical summary            `df.describe()`
  Number of rows and columns     `df.shape`
  Remove duplicate rows          `df.drop_duplicates()`
  Remove rows with null values   `df.dropna()`
  Fill missing values            `df.fillna("Unknown")`
  Filter rows                    `df[df["price"] > 100]`
  Convert to number              `pd.to_numeric(df["price"], errors="coerce")`
  Convert to date                `pd.to_datetime(df["date"], errors="coerce")`
  Export CSV                     `df.to_csv("output.csv", index=False)`

------------------------------------------------------------------------

# Common SQL reference

The following examples use MySQL syntax unless otherwise stated.

## Database and table operations

``` sql
CREATE DATABASE company_db;
USE company_db;

CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    salary DECIMAL(10,2),
    department VARCHAR(50)
);
```

## Insert, retrieve, update and delete

``` sql
INSERT INTO employees
VALUES (1, 'Arun', 30000, 'IT');

SELECT * FROM employees;

SELECT emp_name, salary
FROM employees
WHERE salary > 25000;

UPDATE employees
SET salary = 35000
WHERE emp_id = 1;

DELETE FROM employees
WHERE emp_id = 1;
```

## Aggregation

``` sql
SELECT COUNT(*) FROM employees;

SELECT SUM(salary) FROM employees;

SELECT AVG(salary) FROM employees;

SELECT MAX(salary) FROM employees;

SELECT MIN(salary) FROM employees;
```

## Find duplicate records

``` sql
SELECT emp_name, COUNT(*) AS occurrences
FROM employees
GROUP BY emp_name
HAVING COUNT(*) > 1;
```

## Find NULL values

``` sql
SELECT *
FROM employees
WHERE salary IS NULL;
```

## Sort and group

``` sql
SELECT *
FROM employees
ORDER BY salary DESC;

SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```

## Joins

``` sql
-- INNER JOIN: matching records only
SELECT *
FROM employees e
INNER JOIN departments d
ON e.dept_id = d.dept_id;

-- LEFT JOIN: all left records and matching right records
SELECT *
FROM employees e
LEFT JOIN departments d
ON e.dept_id = d.dept_id;

-- RIGHT JOIN: all right records and matching left records
SELECT *
FROM employees e
RIGHT JOIN departments d
ON e.dept_id = d.dept_id;

-- CROSS JOIN: every possible combination
SELECT *
FROM employees
CROSS JOIN departments;
```

**FULL OUTER JOIN:** MySQL does not directly support `FULL OUTER JOIN`.
It can be simulated using `LEFT JOIN` and `RIGHT JOIN` with `UNION`.

------------------------------------------------------------------------

# Python--database integration patterns

## MySQL placeholders

``` python
cursor.execute(
    "SELECT * FROM employees WHERE emp_id = %s",
    (1,)
)
```

For multiple rows:

``` python
cursor.executemany(
    "INSERT INTO employees VALUES (%s, %s, %s, %s)",
    records
)
```

## SQLite placeholders

``` python
cursor.execute(
    "SELECT * FROM employees WHERE emp_id = ?",
    (1,)
)
```

For multiple rows:

``` python
cursor.executemany(
    "INSERT INTO employees VALUES (?, ?, ?, ?)",
    records
)
```

**Remember:** MySQL Connector uses `%s`; SQLite uses `?`.

## SQLite transaction

``` python
try:
    cursor.execute(
        "INSERT INTO employees VALUES (?, ?, ?, ?)",
        (1, "Arun", 30000, "IT")
    )
    conn.commit()

except sqlite3.Error as error:
    conn.rollback()
    print(error)

finally:
    conn.close()
```

------------------------------------------------------------------------

# Debugging checklist

  Error or issue           What to check
  ------------------------ ----------------------------------------------
  `FileNotFoundError`      File path and working directory
  `KeyError`               Dictionary key, CSV column or config section
  `ValueError`             Invalid conversion or incorrect input format
  `TypeError`              Incorrect data type or function argument
  `JSONDecodeError`        Invalid JSON structure
  `ET.ParseError`          Invalid XML structure
  `ModuleNotFoundError`    Install the missing package
  MySQL access denied      Username, password and permissions
  MySQL unknown database   Database name and existence
  Duplicate entry error    Primary key or unique constraint
  SQLite no such table     Table creation and table name
  HTTP 404                 URL or page path
  HTTP 403                 Website access restriction
  Empty DataFrame          Source records, selectors and parsing
  Unexpected NULL          Missing source field or failed conversion

## Useful debugging steps

1.  Print the input data.
2.  Print the data type using `type(value)`.
3.  Print the number of records using `len(records)`.
4.  Inspect DataFrame columns using `df.columns`.
5.  Inspect missing values using `df.isnull().sum()`.
6.  Print SQL query results before changing data.
7.  Use `try-except` to understand the exception.
8.  Test with a small input before processing all records.

------------------------------------------------------------------------

# Practice question bank

Use these as independent coding exercises. Do not look at the solutions
immediately. Try writing the code from memory, then compare with the
relevant section above.

## Task 1 -- SQL Automation

1.  Connect Python to MySQL.
2.  Read credentials from `config.ini`.
3.  Create an employee table.
4.  Read and execute a DDL file.
5.  Read and execute a DML file.
6.  Insert multiple records using `executemany()`.
7.  Retrieve all records.
8.  Roll back a transaction after an error.

## Task 2 -- CSV to MySQL

1.  Read a CSV file using `DictReader`.
2.  Extract selected columns.
3.  Validate required headers.
4.  Identify blank fields.
5.  Remove whitespace.
6.  Convert records into tuples.
7.  Insert CSV records into MySQL.
8.  Skip duplicate primary keys.
9.  Count inserted records.
10. Verify the database row count.

## Task 3 -- Clinical Orders ETL

1.  Check whether an input file exists.
2.  Check whether an input file is empty.
3.  Validate required columns.
4.  Clean unwanted special characters.
5.  Standardise text case.
6.  Validate mandatory IDs.
7.  Validate positive quantities.
8.  Convert currency text into `Decimal`.
9.  Standardise date formats.
10. Calculate order value.
11. Assign order priority.
12. Identify duplicate order IDs.
13. Identify duplicate business records.
14. Separate valid and rejected records.
15. Export rejected records into CSV.
16. Load valid records into MySQL.
17. Write SQL verification queries.

## Task 4 -- Web Scraping

1.  Fetch a webpage using `requests`.
2.  Parse HTML using BeautifulSoup.
3.  Extract book titles.
4.  Extract prices.
5.  Extract availability.
6.  Extract star ratings.
7.  Store data in dictionaries.
8.  Scrape multiple pages.
9.  Convert scraped records into a DataFrame.
10. Convert string prices into numbers.
11. Export to CSV.
12. Load into SQLite.
13. Verify database records.
14. Handle HTTP errors.

## Task 5 -- JSON and XML

1.  Read a JSON file.
2.  Extract feed metadata.
3.  Loop through shipment records.
4.  Extract nested material values.
5.  Extract telemetry measurements.
6.  Find the latest checkpoint.
7.  Flatten JSON records.
8.  Identify temperature breaches.
9.  Validate humidity.
10. Convert JSON to CSV.
11. Read an XML file.
12. Extract shipment attributes.
13. Extract supplier attributes.
14. Extract nested line items.
15. Handle optional XML elements.
16. Convert quantities and prices.
17. Calculate line values.
18. Flatten XML records.
19. Convert XML to CSV.
20. Load both datasets into SQLite.
21. Write SQL verification queries.

------------------------------------------------------------------------

# Final assessment strategy

For every coding question, follow this sequence:

**Understand → Break down → Code → Execute → Verify → Explain**

Before submitting your solution, check:

-   [ ] Correct input file and path.
-   [ ] Correct imports.
-   [ ] Correct column names and data types.
-   [ ] Missing values handled.
-   [ ] Duplicate records handled where required.
-   [ ] Exceptions handled.
-   [ ] Database changes committed.
-   [ ] Output verified.
-   [ ] Resources closed.

**The goal is not to memorise 100 programs. The goal is to understand a
small set of reusable coding patterns well enough to solve many
different scenarios independently.**

# Reusable general syntax library

The existing task Q&A sections provide the full explanations. Use this
section as a quick syntax lookup: **General syntax** is reusable;
**Project example** shows the concrete names used in the supplied
projects.

## Task 1 -- SQL automation using Python

### 1. Read a configuration file

**General syntax**

``` python
config = configparser.ConfigParser()
loaded = config.read("config_file.ini")
if not loaded:
    raise FileNotFoundError("Configuration file not found")
value = config["section_name"]["key_name"]
```

**Project example**

``` python
config = configparser.ConfigParser()
config.read("config.ini")
host = config["mysql"]["host"]
database = config["mysql"]["database"]
```

### 2. Connect Python to MySQL

**General syntax**

``` python
connection = mysql.connector.connect(
    host="host_name", user="user_name",
    password="password", database="database_name"
)
cursor = connection.cursor()
```

**Project example**

``` python
connection = mysql.connector.connect(
    host=config["mysql"]["host"],
    user=config["mysql"]["user"],
    password=config["mysql"]["password"],
    database=config["mysql"]["database"]
)
cursor = connection.cursor()
```

### 3. Create a table

**General syntax**

``` python
query = """
CREATE TABLE IF NOT EXISTS table_name (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    amount DECIMAL(10, 2)
)
"""
cursor.execute(query)
```

**Project example**

``` python
query = """
CREATE TABLE IF NOT EXISTS employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    salary DECIMAL(10, 2),
    department VARCHAR(50),
    joining_date DATE
)
"""
cursor.execute(query)
```

### 4. Read and execute a SQL file

**General syntax**

``` python
with open("script_name.sql", "r", encoding="utf-8") as file:
    sql_script = file.read()

for statement in sql_script.split(";"):
    if statement.strip():
        cursor.execute(statement)
```

**Project example**

``` python
with open("ddl.sql", "r", encoding="utf-8") as file:
    sql_script = file.read()
```

The semicolon-splitting pattern is only for simple SQL scripts; it is
not a complete SQL parser.

### 5. Insert one row with placeholders

**General syntax**

``` python
query = "INSERT INTO table_name (col_a, col_b) VALUES (%s, %s)"
cursor.execute(query, (value_a, value_b))
```

**Project example**

``` python
query = """
INSERT INTO employees (emp_id, emp_name)
VALUES (%s, %s)
"""
cursor.execute(query, (1, "Arun"))
```

### 6. Insert many rows

**General syntax**

``` python
records = [(value_a1, value_b1), (value_a2, value_b2)]
cursor.executemany(query, records)
connection.commit()
```

**Project example**

``` python
records = [
    (1, "Arun", 30000, "IT", "2025-01-10"),
    (2, "Priya", 35000, "HR", "2025-02-15")
]
```

### 7. Fetch query results

**General syntax**

``` python
cursor.execute("SELECT * FROM table_name")
rows = cursor.fetchall()
for row in rows:
    print(row)
```

**Project example**

``` python
cursor.execute("SELECT * FROM employees")
for employee in cursor.fetchall():
    print(employee)
```

### 8. Commit, rollback, and close

**General syntax**

``` python
try:
    # execute database changes
    connection.commit()
except Exception:
    connection.rollback()
    raise
finally:
    cursor.close()
    connection.close()
```

**Project example**

``` python
try:
    cursor.execute(query, values)
    connection.commit()
except mysql.connector.Error:
    connection.rollback()
    raise
finally:
    cursor.close()
    connection.close()
```

### 9. Create a timestamped log file

**General syntax**

``` python
os.makedirs("logs", exist_ok=True)
stamp = datetime.now().strftime("%Y%m%d_%H%M%S")
log_path = os.path.join("logs", f"{script_name}_{stamp}.log")
```

**Project example**

``` python
os.makedirs("logs", exist_ok=True)
stamp = datetime.now().strftime("%Y%m%d_%H%M%S")
log_path = os.path.join("logs", f"main_{stamp}.log")
```

## Task 2 -- CSV to MySQL automation

### 1. Read a CSV file

**General syntax**

``` python
with open("file_name.csv", "r", newline="",
          encoding="utf-8-sig") as file:
    reader = csv.DictReader(file)
    rows = list(reader)
```

**Project example**

``` python
with open("dim_territory.csv", "r", newline="",
          encoding="utf-8-sig") as file:
    reader = csv.DictReader(file)
    rows = list(reader)
```

### 2. Read a CSV one row at a time

**General syntax**

``` python
with open("file_name.csv", "r", newline="",
          encoding="utf-8-sig") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row["column_name"])
```

**Project example**

``` python
for row in reader:
    print(row["territory_name"])
```

### 3. Validate required CSV headers

**General syntax**

``` python
required = {"column_a", "column_b"}
actual = set(reader.fieldnames or [])
missing = required - actual
if missing:
    raise ValueError(f"Missing columns: {sorted(missing)}")
```

**Project example**

``` python
required = {"territory_id", "territory_name", "region"}
missing = required - set(reader.fieldnames or [])
if missing:
    raise ValueError(f"Missing columns: {sorted(missing)}")
```

### 4. Check blank fields

**General syntax**

``` python
if not all(row[col] and row[col].strip() for col in required):
    raise ValueError("Required value is blank")
```

**Project example**

``` python
required = {"territory_id", "territory_name", "region"}
if not all(row[col] and row[col].strip() for col in required):
    raise ValueError("CSV contains empty field values")
```

### 5. Remove extra spaces

**General syntax**

``` python
clean_value = row["column_name"].strip()
```

**Project example**

``` python
territory_name = row["territory_name"].strip()
region = row["region"].strip()
```

### 6. Convert a CSV row to a tuple

**General syntax**

``` python
record = (row["column_a"].strip(), row["column_b"].strip())
records.append(record)
```

**Project example**

``` python
record = (
    row["territory_id"].strip(),
    row["territory_name"].strip(),
    row["region"].strip()
)
records.append(record)
```

### 7. Create a target MySQL table

**General syntax**

``` python
query = """
CREATE TABLE IF NOT EXISTS table_name (
    id VARCHAR(20) PRIMARY KEY,
    name VARCHAR(100) NOT NULL
)
"""
cursor.execute(query)
```

**Project example**

``` python
query = """
CREATE TABLE IF NOT EXISTS dim_territory (
    territory_id VARCHAR(10) PRIMARY KEY,
    territory_name VARCHAR(100) NOT NULL,
    region VARCHAR(50) NOT NULL
)
"""
cursor.execute(query)
```

### 8. Insert CSV tuples into MySQL

**General syntax**

``` python
query = "INSERT INTO table_name (col_a, col_b) VALUES (%s, %s)"
for record in records:
    cursor.execute(query, record)
connection.commit()
```

**Project example**

``` python
query = """
INSERT INTO dim_territory
(territory_id, territory_name, region)
VALUES (%s, %s, %s)
"""
for record in records:
    cursor.execute(query, record)
connection.commit()
```

### 9. Handle duplicate primary keys

**General syntax**

``` python
try:
    cursor.execute(insert_query, record)
except mysql.connector.IntegrityError as error:
    if error.errno == 1062:
        skipped_count += 1
    else:
        raise
```

**Project example**

``` python
try:
    cursor.execute(insert_query, record)
except mysql.connector.IntegrityError as error:
    if error.errno == 1062:
        skipped_count += 1
        logging.info(f"Duplicate record skipped: {record[0]}")
    else:
        raise
```

### 10. Count rows in a table

**General syntax**

``` python
cursor.execute("SELECT COUNT(*) FROM table_name")
count = cursor.fetchone()[0]
```

**Project example**

``` python
cursor.execute("SELECT COUNT(*) FROM dim_territory")
count = cursor.fetchone()[0]
```

### 11. Write dictionaries to CSV

**General syntax**

``` python
with open("output.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=column_names)
    writer.writeheader()
    writer.writerows(records)
```

**Project example**

``` python
columns = ["territory_id", "territory_name", "region"]
with open("territory_output.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=columns)
    writer.writeheader()
    writer.writerows(records)
```

## Task 3 -- Clinical Orders ETL

The source file contains `order_id`, `site_id`, `site_name`,
`therapeutic_area`, `kits_ordered`, `unit_cost_usd`, `order_date`,
`site_email`, and `status`. The project priority thresholds are HIGH at
5000 or more, MEDIUM at 2500 or more, and STANDARD below 2500.

### 1. Check file existence and size

**General syntax**

``` python
if not os.path.isfile("input.csv"):
    raise FileNotFoundError("File not found")
if os.path.getsize("input.csv") == 0:
    raise ValueError("File is empty")
```

**Project example**

``` python
input_file = os.path.join(BASE_DIR, "data", "clinical_site_orders.csv")
if not os.path.isfile(input_file):
    raise FileNotFoundError("Clinical orders CSV not found")
```

### 2. Validate source columns

**General syntax**

``` python
required = {"id", "name", "date"}
missing = required - set(reader.fieldnames or [])
if missing:
    raise ValueError(f"Missing columns: {sorted(missing)}")
```

**Project example**

``` python
required = {
    "order_id", "site_id", "site_name", "therapeutic_area",
    "kits_ordered", "unit_cost_usd", "order_date", "site_email", "status"
}
missing = required - set(reader.fieldnames or [])
```

### 3. Clean text and whitespace

**General syntax**

``` python
clean_text = re.sub(r"\s+", " ", raw_text).strip()
```

**Project example**

``` python
clean_site_name = re.sub(r"\s+", " ", row["site_name"]).strip()
```

### 4. Standardise letter case

**General syntax**

``` python
upper_value = value.strip().upper()
lower_value = value.strip().lower()
title_value = value.strip().title()
```

**Project example**

``` python
therapeutic_area = row["therapeutic_area"].strip().title()
status = row["status"].strip().upper()
```

### 5. Validate mandatory values

**General syntax**

``` python
mandatory = ["id_column", "name_column"]
if any(not row[col] or not row[col].strip() for col in mandatory):
    raise ValueError("Mandatory field is missing")
```

**Project example**

``` python
mandatory = ["order_id", "site_id"]
if any(not row[col] or not row[col].strip() for col in mandatory):
    raise ValueError("Order ID or site ID is missing")
```

### 6. Convert and validate a positive integer

**General syntax**

``` python
try:
    quantity = int(raw_quantity)
except (TypeError, ValueError):
    raise ValueError("Quantity must be an integer")
if quantity <= 0:
    raise ValueError("Quantity must be positive")
```

**Project example**

``` python
kits_ordered = int(row["kits_ordered"])
if kits_ordered <= 0:
    raise ValueError("kits_ordered must be positive")
```

### 7. Convert money text to Decimal

**General syntax**

``` python
clean_amount = raw_amount.replace("$", "").replace(",", "").strip()
amount = Decimal(clean_amount)
```

**Project example**

``` python
unit_cost = Decimal(
    row["unit_cost_usd"].replace("$", "").replace(",", "").strip()
)
```

### 8. Parse a date

**General syntax**

``` python
parsed_date = datetime.strptime(date_text, "%Y-%m-%d").date()
```

**Project example**

``` python
order_date = datetime.strptime(
    row["order_date"].strip(), "%Y-%m-%d"
).date()
```

### 9. Calculate a derived value

**General syntax**

``` python
total_value = quantity * unit_price
```

**Project example**

``` python
total_order_value = Decimal(kits_ordered) * unit_cost
```

### 10. Assign a category using thresholds

**General syntax**

``` python
if metric >= high_limit:
    label = "HIGH"
elif metric >= medium_limit:
    label = "MEDIUM"
else:
    label = "STANDARD"
```

**Project example**

``` python
if total_order_value >= 5000:
    priority = "HIGH"
elif total_order_value >= 2500:
    priority = "MEDIUM"
else:
    priority = "STANDARD"
```

### 11. Detect duplicate IDs with a set

**General syntax**

``` python
seen_ids = set()
if record_id in seen_ids:
    duplicate = True
else:
    seen_ids.add(record_id)
    duplicate = False
```

**Project example**

``` python
seen_order_ids = set()
if order_id in seen_order_ids:
    duplicate = True
else:
    seen_order_ids.add(order_id)
    duplicate = False
```

### 12. Detect duplicate business records with a composite key

**General syntax**

``` python
business_key = (field_a, field_b, field_c)
if business_key in seen_keys:
    duplicate = True
else:
    seen_keys.add(business_key)
    duplicate = False
```

**Project example**

``` python
business_key = (
    site_id, therapeutic_area, kits_ordered, unit_cost
)
```

Use exactly the fields required by the assignment's duplicate
definition.

### 13. Separate valid and rejected records

**General syntax**

``` python
valid_records, rejected_records = [], []
for row in rows:
    try:
        valid_records.append(validate_and_transform(row))
    except (ValueError, TypeError) as error:
        row["rejection_reason"] = str(error)
        rejected_records.append(row)
```

**Project example**

``` python
valid_records, rejected_records = [], []
for row in source_rows:
    try:
        valid_records.append(transform_clinical_order(row))
    except (ValueError, TypeError) as error:
        row["rejection_reason"] = str(error)
        rejected_records.append(row)
```

### 14. Export rejected rows to CSV

**General syntax**

``` python
with open("rejected.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=field_names)
    writer.writeheader()
    writer.writerows(rejected_records)
```

**Project example**

``` python
with open("output/rejected_orders.csv", "w", newline="",
          encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=field_names)
    writer.writeheader()
    writer.writerows(rejected_records)
```

### 15. Insert valid rows into MySQL

**General syntax**

``` python
insert_query = "INSERT INTO target_table (col_a, col_b) VALUES (%s, %s)"
cursor.executemany(insert_query, valid_records)
connection.commit()
```

**Project example**

``` python
# Match the INSERT columns and tuple order to the project's DDL.
cursor.executemany(insert_query, valid_records)
connection.commit()
```

### 16. Verify ETL output using SQL

**General syntax**

``` sql
SELECT COUNT(*) FROM target_table;
SELECT * FROM target_table LIMIT 10;
```

**Project example**

``` sql
SELECT COUNT(*) FROM clinical_site_orders;
SELECT order_id, site_id, status
FROM clinical_site_orders
LIMIT 10;
```

Use the actual table name specified in the project DDL/configuration.

## Task 4 -- Python web scraping

### 1. Send an HTTP GET request

**General syntax**

``` python
response = requests.get("https://website.example/page", timeout=30)
response.raise_for_status()
html = response.text
```

**Project example**

``` python
url = BASE_URL.format(page_number)
response = requests.get(url, timeout=30)
html = response.text
```

### 2. Parse HTML

**General syntax**

``` python
soup = BeautifulSoup(html, "html.parser")
```

**Project example**

``` python
soup = BeautifulSoup(response.text, "html.parser")
```

### 3. Select all matching elements

**General syntax**

``` python
elements = soup.select("css_selector")
```

**Project example**

``` python
books = soup.select("article.product_pod")
```

### 4. Select one element and read its text

**General syntax**

``` python
element = parent.select_one("css_selector")
if element is None:
    raise ValueError("Element not found")
value = element.get_text(strip=True)
```

**Project example**

``` python
price_text = book.select_one("p.price_color").get_text(strip=True)
```

### 5. Read an HTML attribute

**General syntax**

``` python
attribute_value = element["attribute_name"]
```

**Project example**

``` python
title = book.select_one("h3 a")["title"]
```

### 6. Clean and convert a price

**General syntax**

``` python
number = float(raw_price.replace("CURRENCY", "").strip())
```

**Project example**

``` python
price = float(price_text.replace("£", "").strip())
```

### 7. Extract a CSS class

**General syntax**

``` python
classes = element.get("class", [])
chosen_class = next(name for name in classes if name != "base-class")
```

**Project example**

``` python
rating_classes = book.select_one("p.star-rating")["class"]
rating_word = next(name for name in rating_classes if name != "star-rating")
```

### 8. Map a text label to a number

**General syntax**

``` python
mapping = {"Low": 1, "Medium": 2, "High": 3}
numeric_value = mapping[text_label]
```

**Project example**

``` python
RATING_MAP = {"One": 1, "Two": 2, "Three": 3, "Four": 4, "Five": 5}
star_rating = RATING_MAP[rating_word]
```

### 9. Scrape multiple pages

**General syntax**

``` python
for page_number in range(1, total_pages + 1):
    url = base_url.format(page_number)
    # request page, parse HTML, extract records
```

**Project example**

``` python
for page_number in range(1, TOTAL_PAGES + 1):
    url = BASE_URL.format(page_number)
```

### 10. Pause between requests

**General syntax**

``` python
time.sleep(delay_seconds)
```

**Project example**

``` python
if page_number < TOTAL_PAGES:
    time.sleep(REQUEST_DELAY)
```

### 11. Store one scraped record

**General syntax**

``` python
record = {"field_a": value_a, "field_b": value_b}
records.append(record)
```

**Project example**

``` python
record = {
    "title": title, "price_gbp": price,
    "availability": availability, "star_rating": star_rating,
    "source_page": page_number, "scraped_at": datetime.now()
}
extracted_records.append(record)
```

### 12. Convert records to a DataFrame

**General syntax**

``` python
df = pd.DataFrame(records)
```

**Project example**

``` python
df = pd.DataFrame(extracted_records)
```

### 13. Convert DataFrame data types

**General syntax**

``` python
df["number_col"] = pd.to_numeric(df["number_col"])
df["date_col"] = pd.to_datetime(df["date_col"])
df["text_col"] = df["text_col"].astype(str)
```

**Project example**

``` python
df["price_gbp"] = pd.to_numeric(df["price_gbp"])
df["star_rating"] = pd.to_numeric(df["star_rating"]).astype(int)
df["scraped_at"] = pd.to_datetime(df["scraped_at"])
```

### 14. Inspect and export a DataFrame

**General syntax**

``` python
print(df.head())
df.info()
df.to_csv("output.csv", index=False, encoding="utf-8")
```

**Project example**

``` python
df.info()
print(df.head())
df.to_csv(CSV_FILE, index=False, encoding="utf-8")
```

### 15. Load a DataFrame into SQLite with SQLAlchemy

**General syntax**

``` python
engine = create_engine("sqlite:///database_file.db")
df.to_sql("table_name", con=engine, if_exists="append", index=False)
```

**Project example**

``` python
engine = create_engine(f"sqlite:///{DATABASE_FILE}")
df.to_sql(name=TABLE_NAME, con=engine, if_exists="append", index=False)
```

### 16. Verify SQLite row count

**General syntax**

``` python
with engine.connect() as connection:
    result = connection.execute(text("SELECT COUNT(*) FROM table_name"))
    count = result.scalar()
```

**Project example**

``` python
with engine.connect() as connection:
    result = connection.execute(text(f"SELECT COUNT(*) FROM {TABLE_NAME}"))
    count = result.scalar()
```

## Task 5 -- JSON and XML data ingestion

### Part A -- JSON telemetry

#### 1. Read a JSON file

**General syntax**

``` python
with open("input.json", "r", encoding="utf-8") as file:
    data = json.load(file)
```

**Project example**

``` python
with open("cold_chain_telemetry.json", "r", encoding="utf-8") as file:
    data = json.load(file)
```

#### 2. Access top-level and nested keys

**General syntax**

``` python
top_value = data["top_key"]
nested_value = item["parent_key"]["child_key"]
```

**Project example**

``` python
metadata = data["feed_metadata"]
shipments = data["shipments"]
material_code = shipment["material"]["code"]
current_temp = shipment["telemetry"]["current_temp_c"]
```

#### 3. Loop through JSON objects

**General syntax**

``` python
for item in data["list_key"]:
    print(item)
```

**Project example**

``` python
for shipment in data["shipments"]:
    print(shipment)
```

#### 4. Read an optional key safely

**General syntax**

``` python
value = item.get("optional_key")
value_with_default = item.get("optional_key", "default")
```

**Project example**

``` python
checkpoints = shipment.get("checkpoints", [])
```

#### 5. Access the last item in a list

**General syntax**

``` python
last_item = items[-1] if items else None
```

**Project example**

``` python
latest_checkpoint = checkpoints[-1] if checkpoints else None
```

#### 6. Flatten nested JSON

**General syntax**

``` python
flat_record = {
    "id": item["id"],
    "nested_value": item["nested"]["value"],
    "optional_value": item.get("optional_key")
}
records.append(flat_record)
```

**Project example**

``` python
flat_record = {
    "shipment_id": shipment["shipment_id"],
    "material_code": shipment["material"]["code"],
    "current_temp_c": shipment["telemetry"]["current_temp_c"],
    "humidity_pct": shipment["telemetry"]["humidity_pct"]
}
records.append(flat_record)
```

#### 7. Check a threshold and validate a range

**General syntax**

``` python
if measured_value > allowed_max:
    status = "BREACH"

if not minimum <= percentage <= maximum:
    raise ValueError("Out of range")
```

**Project example**

``` python
if current_temp > required_temp_max_c:
    temperature_status = "BREACH"
if not 0 <= humidity_pct <= 100:
    raise ValueError("Humidity outside 0 to 100")
```

#### 8. Convert records to DataFrame and CSV

**General syntax**

``` python
df = pd.DataFrame(records)
df.to_csv("output.csv", index=False, encoding="utf-8")
```

**Project example**

``` python
df = pd.DataFrame(records)
df.to_csv("output/parsed_json_telemetry.csv", index=False, encoding="utf-8")
```

#### 9. Handle invalid JSON

**General syntax**

``` python
try:
    with open("input.json", "r", encoding="utf-8") as file:
        data = json.load(file)
except json.JSONDecodeError as error:
    raise ValueError(f"Invalid JSON: {error}")
```

**Project example**

``` python
try:
    with open("cold_chain_telemetry.json", "r", encoding="utf-8") as file:
        data = json.load(file)
except json.JSONDecodeError as error:
    raise ValueError(f"Invalid telemetry JSON: {error}")
```

### Part B -- XML supplier ASN

#### 1. Parse an XML file

**General syntax**

``` python
tree = ET.parse("input.xml")
root = tree.getroot()
```

**Project example**

``` python
tree = ET.parse("supplier_asn_feed.xml")
root = tree.getroot()
```

#### 2. Find repeated XML elements

**General syntax**

``` python
elements = root.findall("element_tag")
for element in elements:
    print(element)
```

**Project example**

``` python
shipments = root.findall("shipment")
for shipment in shipments:
    print(shipment)
```

#### 3. Read an XML attribute

**General syntax**

``` python
attribute_value = element.get("attribute_name")
```

**Project example**

``` python
shipment_id = shipment.get("id")
```

#### 4. Read XML element text safely

**General syntax**

``` python
child = parent.find("child_tag")
value = child.text.strip() if child is not None and child.text else None
```

**Project example**

``` python
dispatch = shipment.find("dispatch_date")
dispatch_date = dispatch.text.strip() if dispatch is not None and dispatch.text else None
```

#### 5. Read nested attributes

**General syntax**

``` python
child = parent.find("child_tag")
attribute = child.get("attribute_name") if child is not None else None
```

**Project example**

``` python
supplier = shipment.find("supplier")
supplier_id = supplier.get("id") if supplier is not None else None
```

#### 6. Handle an optional XML tag

**General syntax**

``` python
optional = parent.find("optional_tag")
value = optional.text.strip() if optional is not None and optional.text else None
```

**Project example**

``` python
batch = item.find("batch_number")
batch_number = batch.text.strip() if batch is not None and batch.text else None
```

#### 7. Loop through nested line items

**General syntax**

``` python
for parent in root.findall("parent_tag"):
    for child in parent.findall("child_tag"):
        # Extract parent and child values.
        pass
```

**Project example**

``` python
for shipment in root.findall("shipment"):
    line_items = shipment.find("line_items")
    for item in line_items.findall("item"):
        material_code = item.findtext("material_code")
```

#### 8. Calculate a line amount

**General syntax**

``` python
line_total = quantity * unit_price
```

**Project example**

``` python
total_line_value = qty_shipped * unit_price_usd
```

#### 9. Convert flattened records to a DataFrame

**General syntax**

``` python
df = pd.DataFrame(records, columns=expected_columns)
```

**Project example**

``` python
df = pd.DataFrame(records, columns=COLUMNS)
```

#### 10. Convert DataFrame rows to SQLite tuples

**General syntax**

``` python
records = list(df.itertuples(index=False, name=None))
```

**Project example**

``` python
records = list(df.itertuples(index=False, name=None))
```

#### 11. Insert many rows into SQLite

**General syntax**

``` python
query = "INSERT INTO table_name (col_a, col_b) VALUES (?, ?)"
connection.executemany(query, records)
connection.commit()
```

**Project example**

``` python
query = "INSERT INTO target_table (col_a, col_b) VALUES (?, ?)"
connection.executemany(query, records)
connection.commit()
```

SQLite uses `?` placeholders; MySQL Connector uses `%s`.

#### 12. Handle malformed XML

**General syntax**

``` python
try:
    tree = ET.parse("input.xml")
except ET.ParseError as error:
    raise ValueError(f"Invalid XML: {error}")
```

**Project example**

``` python
try:
    tree = ET.parse("supplier_asn_feed.xml")
except ET.ParseError as error:
    raise ValueError(f"Invalid supplier ASN XML: {error}")
```

#### 13. Aggregate supplier shipment values

**General syntax**

``` sql
SELECT grouping_column,
       COUNT(DISTINCT id_column) AS total_count,
       SUM(quantity_column) AS total_quantity,
       ROUND(SUM(value_column), 2) AS total_value
FROM table_name
GROUP BY grouping_column
ORDER BY total_value DESC;
```

**Project example**

``` sql
SELECT supplier_id, supplier_name,
       COUNT(DISTINCT shipment_id) AS total_shipments,
       SUM(qty_shipped) AS total_units_shipped,
       ROUND(SUM(total_line_value), 2) AS aggregate_value_usd
FROM xml_asn_staging
GROUP BY supplier_id, supplier_name
ORDER BY aggregate_value_usd DESC;
```

Use the actual table identifier from your project's configuration if it
differs.

## Common syntax reminders

### Strings, lists, dictionaries, and sets

``` python
text_value = raw_text.strip()
normalised = re.sub(r"\s+", " ", text_value)
items = []
items.append(value)
record = {"id": 1, "name": "Example"}
optional_value = record.get("optional_key")
seen_values = set()
if value in seen_values:
    print("Duplicate")
else:
    seen_values.add(value)
```

### Functions and exception handling

``` python
def function_name(parameter):
    result = do_something(parameter)
    return result

try:
    result = function_name(input_value)
except (ValueError, TypeError) as error:
    print("Invalid input:", error)
finally:
    cleanup()
```

### File and directory operations

``` python
os.makedirs("directory_name", exist_ok=True)
exists = os.path.isfile("file_name")
size_bytes = os.path.getsize("file_name")
```

### Pandas essentials

``` python
df = pd.DataFrame(records)
df.head()
df.info()
df.shape
df.columns
df["amount"] = pd.to_numeric(df["amount"])
df["date"] = pd.to_datetime(df["date"])
df.to_csv("output.csv", index=False)
```

### SQL essentials

``` sql
SELECT * FROM table_name WHERE status = 'VALID';
SELECT category, COUNT(*) FROM table_name GROUP BY category;
SELECT key_col, COUNT(*) FROM table_name GROUP BY key_col HAVING COUNT(*) > 1;
SELECT * FROM table_name WHERE nullable_col IS NULL;
```

### SQL joins

``` sql
SELECT * FROM table_a a INNER JOIN table_b b ON a.id = b.id;
SELECT * FROM table_a a LEFT JOIN table_b b ON a.id = b.id;
SELECT * FROM table_a a RIGHT JOIN table_b b ON a.id = b.id;
```

### MySQL and SQLite placeholders

``` python
# MySQL Connector
mysql_cursor.execute("INSERT INTO t (id) VALUES (%s)", (record_id,))

# sqlite3
sqlite_cursor.execute("INSERT INTO t (id) VALUES (?)", (record_id,))
```

## Debugging checklist

1.  Confirm the input file path and current working directory.
2.  Print `reader.fieldnames` to inspect CSV headers.
3.  Use `repr(value)` and `type(value)` when a conversion fails.
4.  Check for blanks before converting to `int`, `float`, or `Decimal`.
5.  Check that a BeautifulSoup selector did not return `None`.
6.  Compare JSON keys and XML tags/attributes with the actual source.
7.  Use `%s` for MySQL Connector and `?` for sqlite3.
8.  Match INSERT column order with tuple/DataFrame column order.
9.  Commit after successful writes and roll back after failed
    transactions.
10. Close cursors and database connections in `finally`.

## Practice question bank

Use every linked Q item under Tasks 1--5 as a question to practise. For
each one, repeat the task with a different filename, different column
names, one missing value, one invalid value, and a duplicate record. Try
writing the solution from memory before checking the example.
