---
title: "Transact SQL Identity Columns"
author: "Adam Heinz"
date: 2026-12-12T01:00:00-00:00
categories:
  - MSSQL
---
How to use the identity property in MS SQL Server.  


Overview
--------

In SQL Server, autonumber is known as identity, which is an integer or whole number. It is often used to give an ID column for a table. 

Nota Bene: 
- An id column is not necessarily the primary key. 
- Use Sequence Number instead for higher performance. 

Identity Property
-----------------

The basic syntax takes seed and increment values: 
- seed: starting number 
- increment: amount to increase by 


```
IDENTITY({seed}, {increment})
```

The simplest example can be applied in a table variable: 

```tsql
DECLARE @tbl TABLE (id INT IDENTITY(1,1) NOT NULL PRIMARY KEY);
```

Large tables may run out of integer numbers if the seed started at one. The solution is to set the seed at the minimium value of an integer or big integer.

The syntax in a create or alter table statement for an integer identity column is: 

```tsql
CREATE TABLE demo (
    id INT IDENTITY(-2147483648, 1) NOT NULL CONSTRAINT pk_demo_id PRIMARY KEY,
    description VARCHAR(50) NULL
);
```

The syntax in a create or alter table statement for a big integer identity column is: 

```tsql
CREATE TABLE demo (
    id BIGINT IDENTITY(-9223372036854775808, 1) NOT NULL CONSTRAINT pk_demo_id PRIMARY KEY,
    description VARCHAR(50) NULL
);
```

Identity Function
----------------- 

An alternative syntax can be used when creating a new table from a selection: 

```tsql
SELECT 
    id = identity(int,1,1), 
    description = 'CTAS'
INTO #demo1
```

If selecting an identity column from an existing table, that property will be carried over into the new table, which will block adding an identity column in the CTAS statement, unless the column is used in an expression or the table is used in a join or union.

```tsql
SELECT
    old_id = demo.id * 1 -- expression 
    new_id = IDENTITY(INT,1,1) 
INTO #demo2 
FROM #demo1
```


Identity Insert
--------------- 

Values can be deliberately inserted into an identity column: 

```tsql 
SET IDENTITY INSERT demo ON; 

INSERT demo (id, demo) 
VALUES (9999, 'id inserted);

SET IDENTITY INSERT demo OFF; 
```

Reseed Identity
---------------

The identity can be reset when there are large gaps in identity values, such as when a server has been restarted. 

Get the current identity value: 
```tsql 
DBCC CHECKIDENT ('dbo.demo', NORESEED);
```

```tsql
DECLARE @maxID int = (SELECT MAX(id) FROM demo);
DBCC CHECKIDENT ('dbo.demo', RESEED, @maxID);
```


Further Reading
---------------

Learn Microsoft SQL Server: 
- [Identity Property](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql-identity-property?view=sql-server-ver17)
- [Identity Function](https://learn.microsoft.com/en-us/sql/t-sql/functions/identity-function-transact-sql?view=sql-server-ver17)
- [Select Into](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-into-clause-transact-sql?view=sql-server-ver17)
- [Identity Insert](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-identity-insert-transact-sql?view=sql-server-ver17)
- [Reseed Identity](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkident-transact-sql?view=sql-server-ver17)


QED 

© Adam Heinz 
12 December 2026