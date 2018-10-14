# HasSchema(String)

Return true if the schema exists within the database.

### Overloads

```csharp
public bool HasSchema(string schemaName);
```

### HasSchema(string schemaName)

Parameters

`schemaName` String

The database schema which we want to check for the presence off.

### Examples


```csharp
var schemaName = "dbo";

var hasSchema = tester.HasSchema(schemaName);

Assert.IsTrue(hasSchema);
```

### Remarks
Applicable for MS SQL, might not be applicable in all database implementations.
