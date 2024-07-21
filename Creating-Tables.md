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

Next is your turn: Which columns shall the table have? You can SKIP all the foreign keys and the primary key! Just your "real" data columns.\
To stick with the `Customer` example, for simplicity, let's say, you only need the name and a birthday and the latter shall be optional (nullable):

`qss mssql Customer c:name,nvarchar(64),nn c:birthday,datetime,n`

You define a data column with the `c:` command.\
`c:<name>,<dbtype>,<null>,<default>`
* `<name>` is the name of the column
* `<dbtype>` is the datatype, exactly as your target db wants it (`nvarchar` in mssql, `varchar` in mysql), exactly as you would write it, if you code the CREATE TABLE statement by hand
* `<null>` contains informations about the field behaviour and indexing.
  * `n`  - This field is nullable
  * `nn` - This field is NOT NULL
  * In addition, you may specify any index you want
  * `x`  - Create a non-unique index, sorted ascending (start with smallest value, therefore lowercase `x`)
  * `X`  - Create a non-unique index, sorted descending (start with highest value, therefore uppercase `X`)
  * `u`  - Create a unique index, sorted ascending (start with smallest value, therefore lowercase `u`)
  * `U`  - Create a unique index, sorted descending (start with highest value, therefore uppercase `U`)
  * Every combination is allowed, like `nu` or `nx` or `nnU`, `nnX`, `nnx`, ...
* Optionally you may even add a default value for the column as fourth element in the `c:` command
  * Put any value as default, exactly as the db wants it. Examples:
    * `c:counter,int,nn,0`
    * `c:name,nvarchar(64),nn,'NewCustomer'`
    * If you need a blank character in your default of a string column, don't forget, that you are working with a CLI tool and put the entire `c:` in qutoes:
    * `"c:name,nvarchar(64),nn,'Hello World'"`

After your data columns, you define the Foreign Keys, your table shall have:

`qss mssql Customer c:name,nvarchar(64),nn c:birthday,datetime,n fk:address`

You define a data column with the `fk:` command.\
* Just supply the table name, where the key shall point to. Due to the [[Naming Conventions]], qss knows exactly, how the key is named and where to put it in the CREATE statement. This is one of the points, where the naming scheme shines.