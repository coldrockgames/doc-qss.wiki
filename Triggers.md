As described in [Naming Conventions](https://github.com/Grisgram/qss/wiki/Naming-Conventions#naming-conventions-for-triggers), there are six possible actions:
* BI - Before Insert
* BU - Before Update
* BD - Before Delete
* AI - After Insert
* AU - After Update
* AD - After Delete

You can use any of these actions in the `tr:` command of qss. Here are some examples:
```
qss mssql MyTable tr:bi,bu,bd    // Will create all three "before" triggers
qss mssql MyTable tr:bi,ai       // Will create before and after insert triggers
qss mssql MyTable tr:*           // Will create ALL SIX triggers
```

## Trigger Standard Code
By default, only the BI and BU triggers will receive code. This is the code, that prevents manipulation of the MOD/CR columns of [[The Five Standard Columns]], and also ensures, that only the values 0 and 1 can be set in the VALID field of a table.

All other generated triggers are empty skeletons, named correctly and attached to the table, but contain only one single comment line, showing you the point, where you may add your own trigger code.