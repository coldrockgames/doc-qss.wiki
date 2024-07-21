A data model is only so good as it's naming conventions.

I have administered databases (Oracle, SQL Server, mysql and some other more exotic database systems) for over 20 years in my developer life time and I have seen many data models, the good, the bad and the ugly. Unfortunately, the majority were settled in the latter two categories.\
Most of the worst models I have seen were in close-to-web systems, mostly in mysql. Created by people who never "learned" data modelling, who saw a database as "just a thing to put data in tables", and all their wisdom came from stackoverflow.

The by far worst justification for bad modelling or totally missing indexing on a database were sentences like "today's computers are by far fast enough, that's no longer necessary today". Those people could not be more wrong.\
The worst type of people I met where those, who thought, that they know, how it's done, but they did not. In addition they were very resistent and self-confident and didn't see a need to improve. When it comes to databases and when you work in a team, you will very likely not have to wait too long until you find yourself engaged with any of the topics and types of persons, I mentioned here.

I tried to increase my skills in data modelling from the good models I have seen, and qss will create, what I call a "manipulation-safe, robust and cleanly named" model for you.

### What qss covers for you, when creating sql scripts
* A clear naming convention, free of typos and style-changes between tables
* A clear primary key system, consistent through your entire database
* A clear foreign key system, consistent through your entire database
* All CRUD stored procedures with a clear parameter structure, consistent through.. well, yeah like the others
* Your select procedures will join lookup tables for you
* Manipulation-safe Insert and Update Triggers for each table, ensuring that no one can fake a different user as creator of a record and no way to fake modification timestamps
* Especially on MSSQL, SP's and triggers are designed to not interfere with table statistics and execution plan swaps
* You retain full control of all generated source code, as qss does not need a direct database connection. It just generates scripts. So you can modify them at will before executing them against your database.