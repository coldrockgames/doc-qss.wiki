A data model is only so good as its naming conventions and consistency.

I have administered databases (Oracle, SQL Server, mysql and some other more exotic database systems) for over 20 years in my developer life time and I have seen many data models, the good, the bad and the ugly. Unfortunately, the majority were settled in the latter two categories.\
Most of the worst models I have seen were in close-to-web systems, mostly in mysql. Created by people who never "learned" data modelling, who saw a database as "just a thing to put data in tables", and all their wisdom came from stackoverflow.

The by far worst justification for bad modelling or totally missing indexing on a database were sentences like "today's computers are by far fast enough, that's no longer necessary today". Those people could not be more wrong.\
Those data models work in tiny playground databases with a few million records, yes, but even those can be improved. I come from an enterprise world, working in databases of hundreds of Terabytes, some even in the Petabyte range, and in such systems, you enter a totally different world.\
The good thing is, those rules, that apply to huge enterprise databases, _also apply to small databases with only a few hundred Megabytes_. So, why not use a robust architecture? There is no reason, _not_ to do it.

I tried to increase my skills in data modelling from the good models I have seen, and qss will create, what I call a "manipulation-safe, robust and cleanly named" model for you.

### What qss covers, when creating sql scripts
* A clear naming convention, free of typos and style-changes between tables
* A clear primary key system, consistent through your entire database
* A clear foreign key system, consistent through your entire database
* All CRUD stored procedures with a clear parameter structure, consistent through.. well, yeah like the others
* Your select procedures will join lookup tables for you
* Manipulation-safe Insert and Update Triggers for each table, ensuring that no one can fake a different user as creator of a record and no way to fake modification timestamps
* Especially on MSSQL, SP's and triggers are designed to not interfere with table statistics and execution plan swaps
* You retain full control of all generated source code, as qss does not need a direct database connection. It just generates scripts. So you can modify them at will before executing them against your database.

## Why Stored Procedures? (Security thoughts)
Stored Procedures are a heavily underrated feature of databases, and the main reasons, why many people do not use them, is, that they simply do not know the _how_ and the _why_.

First of all, a database has something, that is called an _execution plan_. For each and every query it executes, it will create such a plan, by splitting the query into parts, looking at the _where_ clause, checking for available indices and preparing internal structures to execute the query as-performent-as-possible.
With every query executed, the database generates "table statistics", which is an internal hint-system for a way to decide, which execution plan to use. Simply put, this is more-or-less like a counting-system, where the most-often used queries (and _where_ clauses) get a higher priority, than the rarely ones used. So, the more you work in the database, the more queries you execute, some queries will land on top of the often-used-list, and might therefore change the execution plans for other queries.

To avoid this, you can tell the database, that some queries shall be excluded from counting up the statistics. qss takes care of that and excludes the insert and update triggers from the statistics, so that they can not interfere with the statistics of the stored procedures.\
If you don't do this, you might see a change in the database one day, where a query, that ran stable for months in a few milliseconds, suddenly takes 3 seconds to complete. Then you had a swap of the execution plan and you either need to force a specific plan for this query or reset the statistics (you don't want to do that). 

So, a database is _way more_ than a "self-storage" for your data.

### Design your Database Interface
When you create a class in your code, which methods do you write? 
* Do you create one method for each task, the class can accomplish?
* Or do you create one "do_something" method, which takes any script code as argument and executes it blindly? (I do not know, which level of madness one must reach, to answer this with a "yes", but exactly that's the point: You would NEVER do that!)
* Do you make only those methods public, the user of your class shall be able to invoke, or do you "make all public"?

So, if you (hopefully) answered "Yes" to the first and third question and a big "NO" to the second, then let me ask you one follow-up question:
* Why on earth would you then allow on your database, that "any sql script can be executed blindly"? Why _should_ you use dynamic sql then? Because this is exactly, what the second option above is: "Allow any code to be executed any time blindly". 

This is, where stored procedures jump in:
* By declaring one stored procedure for each task, your database can accomplish, you create something like your "db-class-interface". Only procedures, that exist, can be executed, not "any wild sql code"
* And here we have our biggest security-plus with stored procedures:
> [!TIP]
> You can revoke the db-user from your webserver the right to execute SQL! The only permission this user has, is to execute a stored procedure.

This way, I can give you the password of my db-user on my api-server and you could cause me no harm with it. Because you can only execute the stored procedures I have defined.
Critical stored procedures (admin-sps) are stored in a different catalog, where this api user has no access to. So, all you can do is, query the data you could also query through api calls. Hacking is useless.

This image is a real screenshot of the permissions of my api-user on my web server. It shall look like this. If you have the password, you can not do _anything_.
![image](https://github.com/user-attachments/assets/fc7e45fa-169d-4a52-ad6c-140909cdaa56)


Every time I read something about a big data breach and "so much data stolen", I want to cry out loudly. I take any bet, that (most) of those databases were SELECTed with dynamic sqls, from poorly secured databases, made by the wrong people. Sure, there are some serious hacks, where admin-passwords have been compromised. You can't do much about that. If they have admin rights, they have all rights.


### Advantages with Stored Procedures
* In contrast to dynamic sql (that is, when your php scripts just execute some _SELECT_ statements directly from the php source code), a stored procedure is pre-compiled on the server and executes faster.
* Dynamic SQL can be "prepared" to some extent too, but especially in the web environment, this is true only for the current session. So with 1000 users on your server, you still face 1000 compiles, as it's prepared client-side, not server-side (from the point-of-view of the database, your web server is "client-side", and only the db is "server-side").
* As shown above, the security. Create a clean interaction interface to your db as you do with all your classes.
* By putting some of the code to the SP, like lookup-joins, timestamp management, even data historization, you take away this load from your program's code, reduce the number of requests to the server AND you are able to update/patch some things in your system, without having to shut down or publish a new version of your program. You can apply the patch directly in the db. Clients won't notice.
