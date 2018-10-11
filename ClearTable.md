# ClearTable(String, String)

Remove all rows of data from the table.

### Overloads

```csharp
public int ClearTable(string schemaName, string objectName);
```

### ClearTable(string schemaName, string objectName)

Parameters

`schemaName` String

The database schema which hosts the object.

`objectName` String

The name of the database table or view which we should delete data from.

### Examples

Delete all the data held in a table.

```csharp

// Setup the Database Tester object using the MS SQL implementation
var connectionstring = @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=tempdb;Integrated Security=SSPI;";
VulcanAnalytics.DBTester.DatabaseTester tester = new VulcanAnalytics.DBTester.MsSqlDatabaseTester(connectionstring);

// Parameters for ClearTable method
var schemaName = "dbo";
var tableName = "TestPerson";

// Call the ClearTable method to delete all rows
tester.ClearTable(schemaName, tableName);
```

### Remarks
Intended for use with tables only.