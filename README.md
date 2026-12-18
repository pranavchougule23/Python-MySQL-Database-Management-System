**Python MySQL Database Management System**

Overview
A beginner-level database management project demonstrating how Python connects to MySQL and performs database operations. The notebook creates a database and table, inserts records, and retrieves records using SQL queries.

Technologies Used
- Python
- MySQL Server
- mysql-connector-python

Database Structure
- Database: py_demo
- Table: person
- Columns:
  - p_name — VARCHAR(50), not null
  - age — INT
  - salary — DECIMAL(8,2)

Features Demonstrated
- Install and import the MySQL Connector/Python package.
- Connect to a local MySQL server.
- Create the py_demo database if it does not already exist.
- Create the person table if it does not already exist.
- Insert one record and multiple records.
- Commit insert operations to save changes.
- Fetch and display all records.
- Retrieve age and salary for a person selected by name, using a parameterized query.

Setup
1. Install and start MySQL Server.
2. Install the Python connector:pip install mysql-connector-python
3. Update the connection settings in the notebook to match your local MySQL configuration.
4. Open Python MySQL Database Management System.ipynb in Jupyter Notebook or JupyterLab.
5. Run the cells in order.

Security Note
Do not store a real database password directly in a notebook or publish it in a repository. Use an environment variable or another secure configuration method, and rotate any password that has been exposed.

Important Notes
- The notebook connects to a local MySQL server using localhost.
- Insert operations use commit() to persist changes.
- The lookup query uses %s parameter binding rather than inserting the entered name directly into the SQL string.
- The notebook demonstrates basic create, insert, and read operations; it does not implement a complete CRUD application.
- The table definition does not include a primary-key column.
