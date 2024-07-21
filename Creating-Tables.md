# qss Arguments

To create a table script (including triggers, constraints, indices, primary key sequences and stored procedures), you need to understand the command line arguments, qss offers.

`qss db table [sp:crud] [tr:bi,bu,bd,ai,au,ad] [[fk|c]:name,type,n/nn[uU|xX],[default]] [j:table.column,...] [switches]`

Wow, well that's complicated, isn't it?

**Nope. It isn't. Let's take a closer look:**

* You always start with `qss ` followed by the db system (either `mssql` or `mysql`) followed by the table name, you want to create.

`qss mssql Customer` - will create the `Customer` table in MSSQL syntax.\
`qss mysql Customer` - will do the same, but for mysql.

So far, so easy.

After that, you tell qss, which stored procedures and triggers you want to have. The details for each of those can be found in [[CRUD Stored Procedures]] and [[Triggers]].