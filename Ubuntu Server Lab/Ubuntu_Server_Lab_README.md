# Ubuntu Server – PostgreSQL Database Lab (Apex Motors)
**Author:** Lesibana Modisha

## Overview

For this lab I set up a **PostgreSQL database on Ubuntu Server** to act as the backend data store for **Apex Motors**, the same fictional multi-branch dealership group I used in my Active Directory and 3CX labs. The goal was to design a proper relational schema for a car dealership's operations (branches, employees, customers, vehicles, sales, and service history), populate it with data, and confirm everything from both a GUI database client and the Linux command line.

I administered PostgreSQL from **DBeaver** (a database GUI client) connected to the server, and separately connected directly on the Ubuntu Server itself via terminal to verify the database from the command line using `psql`.

---

## Step 1 – Designed and Created the Database Schema

Using DBeaver connected to the local PostgreSQL instance (`localhost:5432`), I created a new database called **apexmotors** and began writing the SQL to build out its schema. I wrote `CREATE TABLE` statements for the core entities a dealership group needs to track, including a **customers** table (first name, last name, unique email, phone number, address, created timestamp) and an **employees** table (employee ID, first name, last name, role, unique email, phone number, hire date).

I ran each `CREATE TABLE` statement through DBeaver's SQL Editor and checked the **Statistics** tab after each execution to confirm the query ran successfully (0 rows affected, since these are DDL statements, with the execution time and timestamp logged).

![Creating the customers and employees tables in DBeaver](images/01-dbeaver-create-tables.png)

In total I built out **seven tables** for the schema:
- **branches** – the dealership's physical locations
- **customers** – customer records
- **dates** – a supporting date/calendar table
- **employees** – staff records
- **service_records** – vehicle service history
- **vehicle_sales** – records of vehicles sold
- **vehicles** – vehicle inventory

---

## Step 2 – Verified the Schema from the Command Line

To confirm the database was built correctly outside of the GUI, I opened a terminal directly on the Ubuntu Server and connected to PostgreSQL using the built-in `postgres` role:

```bash
sudo -u postgres psql -d apexmotors
```

Once inside the `psql` shell, I ran `\dt` to list all relations (tables) in the **apexmotors** database, and confirmed all seven tables were present and correctly owned by the `postgres` role: **branches, customers, dates, employees, service_records, vehicle_sales,** and **vehicles**.

![Listing all tables in the apexmotors database via psql](images/02-psql-terminal-list-tables.png)

---

## Step 3 – Generated Sample Employee Data with a PL/pgSQL Script

To populate the **employees** table with realistic test data rather than manually inserting rows one at a time, I wrote a **PL/pgSQL loop script**. The script:

- Randomly selects an employee **role** from an array of possible roles (e.g. Sales Representative, Sales Manager).
- Randomly assigns a **branch** (`rand_branch`) so employees are distributed across the dealership's branches rather than all landing in one place.
- Generates a random **South African-formatted phone number** (starting with `07`, followed by random digits, zero-padded).
- Generates a random **email address** built from the employee's first and last name.
- Runs an `INSERT INTO employees (...) VALUES (...)` inside the loop to create the record.

This let me quickly generate a realistic, randomized set of staff spread across all five branches instead of writing out each employee by hand.

![PL/pgSQL data generation script and branch staff-count query](images/03-dbeaver-data-generation-and-query.png)

---

## Step 4 – Queried and Verified Staff Distribution Across Branches

After running the generator script, I wrote a reporting query to check the results — a `LEFT JOIN` between **branches** and **employees**, counting how many staff ended up at each branch:

```sql
SELECT
    b.branch_name,
    COUNT(e.employee_id) AS total_staff
FROM branches b
LEFT JOIN employees e ON b.branch_id = e.branch_id
GROUP BY b.branch_name
ORDER BY total_staff DESC;
```

Running this in DBeaver's SQL Editor returned the staff count per branch, sorted from highest to lowest:

| Branch | Total Staff |
|---|---|
| Omoda North | 23 |
| Mazda West | 22 |
| Haval North | 22 |
| Chery East | 20 |
| Suzuki East | 13 |

This confirmed the random generator script had worked correctly and produced a realistic, roughly-even spread of employees across all five branches, and that the **branches** and **employees** tables were correctly linked via the `branch_id` foreign key relationship.

---

## Skills Demonstrated

- Installing and administering PostgreSQL on Ubuntu Server
- Designing a relational database schema for a real-world business use case (dealership operations)
- Writing SQL DDL (`CREATE TABLE`) statements with appropriate data types, constraints (`NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `DEFAULT`), and relationships
- Using DBeaver as a GUI SQL client to write, execute, and review query results and statistics
- Connecting to and administering PostgreSQL directly from the Linux command line via `psql`
- Writing a PL/pgSQL scripted loop to generate realistic randomized test data (roles, branch assignment, phone numbers, emails)
- Writing aggregate SQL queries (`JOIN`, `COUNT`, `GROUP BY`, `ORDER BY`) to report and verify data distribution
