`qss` supports **MSSQL** and **mysql** databases.\
Support for SQLite is planned as a future feature, but it will have limited functionality, as SQLite does not offer a feature for stored procedures.

The format conventions below shall give a peek at what to expect, when generating scripts for a database.

These conventions are not randomly chosen, but obey as close as possible to the database's defaults. When you use mysql with phpmyadmin (there are way better alternatives out there), you will see, that all db-objects are lower case by default. When you create a stored procedure for MSSQL, you will see, that the SQL Server Management Studio by default creates upper case code templates. 

# SQL Server (MSSQL)
When scripting for SQL Server, these format conventions apply:
* All SQL Code is UPPERCASE
* All Tables, Triggers, Indices and Constraints are named UPPERCASE
* Stored Procedures are named PascalCase

# mysql
When scripting for mysql, these format conventions apply:
* All SQL Code is lowercase
* All Tables, Triggers, Indices and Constraints are named lowercase
* Stored Procedures are named lowercase
