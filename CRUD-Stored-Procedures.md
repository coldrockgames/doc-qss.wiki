qss will generate as many CRUD procedures as you like, following this scheme:

```
qss mssql MyTable sp:crud         // Create all 4 CRUD procedures
qss mssql MyTable sp:cru          // Creates all but the delete procedure
qss mssql MyTable sp:*            // Similar to sp:crud. Creates all SPs
```

## Joining Lookup Tables in your Select Procedures
As qss does not need an active connection to a database, it can not query the sysobjects of the database to perform a realtime analysis of the stored objects. This would end up in a mess and put a big responsibility on your shoulders, as the script generation would become dependant on the existance of objects in the db and you have to choose the right order of tables when running qss.

To keep this away from you, you can simply tell qss, which tables and columns it shall join in your _Get..._ procedures. qss will trust you, that these columns indeed exist in the joined tables (or will exist at the time, the generated script is executed).

Here are some examples, imagine the table CUSTOMER has a foreign key to the table ADDRESS and the table NOTE
```
qss mssql Customer sp:* j:address.street,address.city  // Joins the "street" and "city" from the adress table
qss mssql Customer sp:* j:address.city,note.text       // Joins the city and notes text
```

You see, each join follows the scheme `table.column`. You can combine any number of tables and columns here, as long as there is really a foreign key in your table to the desired table.

> [!CAUTION]
> As this is a command line tool, every character matters, this is especially true for `blank characters`!\
> DO NOT USE ANY BLANKS in your joins!\
> `Correct:  j:table1.column1,table2.column2`\
> `Wrong:    j:table1.column1, table2.column2` (this results in two seperate arguments and will cause an error!)