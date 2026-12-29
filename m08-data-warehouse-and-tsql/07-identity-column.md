# Identity Column

This chapter explains identity (auto-increment) columns commonly used for surrogate primary keys in data warehouse tables.

## T-SQL (SQL Server / Synapse SQL)

- Create a table with an identity column:

```sql
CREATE TABLE dbo.Employees (
  EmployeeID INT IDENTITY(1,1) PRIMARY KEY,
  FirstName NVARCHAR(100),
  LastName NVARCHAR(100)
);
```

- Insert rows (EmployeeID assigned automatically):

```sql
INSERT INTO dbo.Employees (FirstName, LastName)
VALUES ('Ada', 'Lovelace'), ('Alan', 'Turing');
```

- Reseed the identity value:

```sql
DBCC CHECKIDENT ('dbo.Employees', RESEED, 100);
```

## Using SEQUENCE objects

If you need more control or cross-table sequences:

```sql
CREATE SEQUENCE dbo.EmployeeSeq START WITH 1 INCREMENT BY 1;

CREATE TABLE dbo.Employees2 (
  EmployeeID INT DEFAULT (NEXT VALUE FOR dbo.EmployeeSeq) PRIMARY KEY,
  FirstName NVARCHAR(100),
  LastName NVARCHAR(100)
);
```

## Delta Lake / Spark (Fabric notebooks)

Refer: https://github.com/rritec/Microsoft-Fabric/blob/main/m06-notebooks-data-engineering/09-02-identity-columns.ipynb


## Best practices

- Use an integer/`BIGINT` identity for large tables to avoid overflow.
- Prefer `BIGINT` for enterprise-scale ingestion.
- Use `SEQUENCE` when you need the same sequence across multiple tables.
- Avoid relying on identity values for business logic — treat them as surrogate keys only.
- When loading data in bulk, consider generating keys in the ETL layer to keep control over values.
- Document any reseed or identity-management operations in deployment scripts.

## Troubleshooting

- To find current identity seed:

```sql
DBCC CHECKIDENT ('dbo.Employees', NORESEED);
```

- Adding an identity property to an existing column is not supported; create a new column or table and migrate data.

---

See also: `IDENTITY(seed, increment)`, `DBCC CHECKIDENT`, `CREATE SEQUENCE`.
