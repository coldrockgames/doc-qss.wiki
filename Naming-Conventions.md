Time to get closer to your scripts.

qss can offer you such a simple interface only, when it makes some _assumptions_. Not allowing to adapt these is one of the reasons, why qss can create such consistent scripts without a live-connection to the database.

**These are the naming conventions used by qss:**
* A primary key is named as the table with a `ID` suffix. So, the table `CUSTOMER` will have `CUSTOMERID` as primary key. I know about discussions about "data-redundancy" when you repeat the table name in the PK-name, but please read the next point, the foreign key definition, why I do this.
* A foreign key is named identically to the primary key. So, in the table `ADDRESS`, if you find a column `CUSTOMERID`, you know, it is a foreign key to the table `CUSTOMER`. This is the reason, why the PK is _not_ named simply `ID`. This way, you can ensure, that the name of the FK will _always_ match the name of PK, it points to.
* All primary keys have a sequence attached and are of type `bigint`
* All tables are generated, that:
  * The PK is the top-most column
  * Followed by all FKs
  * Followed by your custom data fields
  * Followed by [[The Five Standard Columns]]