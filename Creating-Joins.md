We will continue with the two tables from the last example, [[Creating Foreign Keys]], and this time, we will introduce qss to create select-procedures (the `R` of CRUD) for us and it shall join the ISOCOUNTRY table to the select queries of the ACCOUNT table, so we see the country name directly, without having to select the lookup table too.

The command line is _almost_ the same as before, but we add the `sp:r` (r of crud) and a `j:` join clause to it:

`qss mssql Account sp:r c:loginname,nvarchar(64),nnu c:email,nvarchar(128),nnu c:birthday,datetime,nn fk:isocountry j:isocountry.name`

We skip the create table, the indices, the constraints and the triggers here, they are identical to the previous example, instead, we take a look at each stored procedure generated for us, just because we added `sp:r` to the command line:

<details>
  <summary>View the create `GetAll` procedure</summary>

```sql
CREATE OR ALTER PROCEDURE [AccountGetAll] ( 
	@VALID			SMALLINT = 1
) AS
BEGIN
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

	SELECT
		T.ACCOUNTID,
		T.ISOCOUNTRYID,
		J1.NAME ISOCOUNTRYNAME,
		T.LOGINNAME,
		T.EMAIL,
		T.BIRTHDAY,
		T.VALID,
		T.MOD_USER,
		T.MOD_TIMESTAMP,
		T.CR_USER,
		T.CR_TIMESTAMP
	FROM ACCOUNT T
	INNER JOIN ISOCOUNTRY J1 ON J1.ISOCOUNTRYID = T.ISOCOUNTRYID
	WHERE 
		T.VALID = @VALID

END
GO
```
</details>

<details>
  <summary>View the `GetByAccountID` procedure</summary>

```sql
CREATE OR ALTER PROCEDURE [AccountGetByAccountID] ( 
	@ACCOUNTID	BIGINT,
	@VALID			SMALLINT = 1
) AS
BEGIN
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

	SELECT
		T.ACCOUNTID,
		T.ISOCOUNTRYID,
		J1.NAME ISOCOUNTRYNAME,
		T.LOGINNAME,
		T.EMAIL,
		T.BIRTHDAY,
		T.VALID,
		T.MOD_USER,
		T.MOD_TIMESTAMP,
		T.CR_USER,
		T.CR_TIMESTAMP
	FROM ACCOUNT T
	INNER JOIN ISOCOUNTRY J1 ON J1.ISOCOUNTRYID = T.ISOCOUNTRYID
	WHERE 
		T.VALID = @VALID
	AND T.ACCOUNTID = @ACCOUNTID

END
GO
```
</details>

<details>
  <summary>View the `GetByIsocountryID` procedure</summary>

```sql
CREATE OR ALTER PROCEDURE [AccountGetByIsocountryID] ( 
	@ISOCOUNTRYID	BIGINT,
	@VALID			SMALLINT = 1
) AS
BEGIN
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

	SELECT
		T.AccountID,
		T.ISOCOUNTRYID,
		J1.NAME ISOCOUNTRYNAME,
		T.LOGINNAME,
		T.EMAIL,
		T.BIRTHDAY,
		T.VALID,
		T.MOD_USER,
		T.MOD_TIMESTAMP,
		T.CR_USER,
		T.CR_TIMESTAMP
	FROM Account T
	INNER JOIN ISOCOUNTRY J1 ON J1.ISOCOUNTRYID = T.ISOCOUNTRYID
	WHERE 
		T.VALID = @VALID
	AND T.ISOCOUNTRYID = @ISOCOUNTRYID

END
GO
```
</details>

---

Great?\
Great!