Let's go ahead and take a closer look at the _triggers_, qss generates for us. Earlier in the documentation you might have seen the statement "the BI and BU triggers are generated always, as they ensure, that the five standard columns can not be manipulated`. If you found this, you also found the statement of "a convenient shortcut `tr:*` to create _all_ triggers".

That's what we're gonna do here. We will create all triggers for the ACCOUNT table, by using the same command as before, but we add `tr:*` to the command line:

`qss mssql Account sp:r tr:* c:loginname,nvarchar(64),nnu c:email,nvarchar(128),nnu c:birthday,datetime,nn fk:isocountry j:isocountry.name`

Again, we skip the source code of the table, constraints and even procedures here, instead, we look at the triggers generated.


<details>
  <summary>View the _insert trigger_ generated</summary>

\
This trigger ignores all attempts to write unwanted values into the five standard columns by simply ignoring, what you send. It makes sure, VALID contains only 0 and 1 and the other four columns are filled with real data from the current connection.

```sql
CREATE OR ALTER TRIGGER [TRG_BI_ACCOUNT] ON ACCOUNT INSTEAD OF INSERT AS
BEGIN
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
	
	INSERT INTO ACCOUNT (ISOCOUNTRYID, LOGINNAME, EMAIL, BIRTHDAY, VALID, MOD_USER, MOD_TIMESTAMP, CR_USER, CR_TIMESTAMP)
	SELECT
		ISOCOUNTRYID,
		LOGINNAME,
		EMAIL,
		BIRTHDAY,
		CASE
			WHEN VALID IN (0,1) THEN VALID
			WHEN VALID IS NULL	THEN 1
			ELSE 0
		END			AS VALID,
		CURRENT_USER		AS MOD_USER,
		CURRENT_TIMESTAMP	AS MOD_TIMESTAMP,
		CURRENT_USER		AS CR_USER,
		CURRENT_TIMESTAMP	AS CR_TIMESTAMP
	FROM INSERTED

END
GO
```
</details>

<details>
  <summary>View the _update trigger_ generated</summary>

\
This trigger also ignores all attempts to write unwanted values into the five standard columns by simply ignoring, what you send. It makes sure, VALID contains only 0 and 1 and the other four columns are filled with real data from the current connection.

```sql
CREATE OR ALTER TRIGGER [TRG_BU_ACCOUNT] ON ACCOUNT INSTEAD OF UPDATE AS
BEGIN
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
	
	UPDATE [ACCOUNT] SET
		[ACCOUNT].ISOCOUNTRYID = I.ISOCOUNTRYID,
		[ACCOUNT].LOGINNAME = I.LOGINNAME,
		[ACCOUNT].EMAIL = I.EMAIL,
		[ACCOUNT].BIRTHDAY = I.BIRTHDAY,
		[ACCOUNT].VALID = CASE
			WHEN I.VALID IN (0,1) THEN I.VALID
			ELSE 0
		END,
		[ACCOUNT].MOD_USER	= CURRENT_USER,
		[ACCOUNT].MOD_TIMESTAMP = CURRENT_TIMESTAMP
	FROM [ACCOUNT]
	INNER JOIN INSERTED I 
	ON [ACCOUNT].[ACCOUNTID] = I.[ACCOUNTID]

END
GO

```
</details>

<details>
  <summary>View all the _default triggers_ generated for the remaining events</summary>

```sql
CREATE OR ALTER TRIGGER [TRG_BD_ACCOUNT] ON ACCOUNT INSTEAD OF DELETE AS
BEGIN
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
	
	/* Your custom trigger code goes here */
END
GO

CREATE OR ALTER TRIGGER [TRG_AI_ACCOUNT] ON ACCOUNT FOR INSERT AS
BEGIN
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
	
	/* Your custom trigger code goes here */
END
GO

CREATE OR ALTER TRIGGER [TRG_AU_ACCOUNT] ON ACCOUNT FOR UPDATE AS
BEGIN
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
	
	/* Your custom trigger code goes here */
END
GO

CREATE OR ALTER TRIGGER [TRG_AD_ACCOUNT] ON ACCOUNT FOR DELETE AS
BEGIN
	SET NOCOUNT ON;
	SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
	
	/* Your custom trigger code goes here */
END
GO
```