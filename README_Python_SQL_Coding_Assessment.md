# Python + SQL Practical Coding Assessment Handbook

A searchable, task-wise reference for practising the five Python and SQL
projects completed in this repository.

> **Purpose:** Use this README as a syntax and workflow reference during
> independent coding practice. Understand each example, then close the
> reference and reproduce the solution yourself. During a real
> assessment, follow your mentor's rules about permitted resources.

## Table of contents

-   [How to use this handbook](#how-to-use-this-handbook)
-   [Environment and common imports](#environment-and-common-imports)
-   [Task 1 -- SQL Automation Using
    Python](#task-1--sql-automation-using-python)
-   [Task 2 -- CSV to MySQL
    Automation](#task-2--csv-to-mysql-automation)
-   [Task 3 -- Clinical Orders ETL](#task-3--clinical-orders-etl)
-   [Task 4 -- Python Web Scraping](#task-4--python-web-scraping)
-   [Task 5 -- JSON and XML Data
    Ingestion](#task-5--json-and-xml-data-ingestion)
-   [Common Python operations](#common-python-operations)
-   [Common SQL reference](#common-sql-reference)
-   [Python--database integration
    patterns](#pythondatabase-integration-patterns)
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
