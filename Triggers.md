As described in [Naming Conventions](https://github.com/Grisgram/qss/wiki/Naming-Conventions#naming-conventions-for-triggers), there are six possible actions:
* BI - Before Insert
* BU - Before Update
* BD - Before Delete
* AI - After Insert
* AU - After Update
* AD - After Delete

You can use any of these actions in the `tr:` command of qss. Here are some examples:
```cmd
qss mssql MyTable tr:bi,bu,bd    // Will create all three "before" triggers
qss mssql MyTable tr:bi,ai       // Will create before and after insert triggers
qss mssql MyTable tr:*           // Will create ALL SIX triggers
```