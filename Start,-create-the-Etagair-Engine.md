### Create a application
Create a C# application based on .NET Standard 2.0.

In the IDE, import the Nuget package: Etagair, on the default package source: nuget.org.
Click on the Include Prerelease checkbox to see the package (because its an alpha version).

### Include using
In the program, include these using:

```csharp
  using Etagair.Core.System;
  using Etagair.Engine;
```

### Create the engine and the database
These lines of code create the engine object. The init method create the database or use the existing one.
The data are saved by LiteDB, a lightweight embedded .NET NoSQL document stored in a single datafile.
The datafile name is Etagair.db and is saved in the path provided to the engine.

```csharp
  EtagairEngine engine = new EtagairEngine();

  // the path must exists, location where to put the database file
  string dbPath = @".\Data\";

  // create the database or reuse the existing one
  if (!engine.Init(dbPath))
  {
    Console.WriteLine("Db initialization Failed: path is wrong,...");
    return;
  }

  // the database is created or reused and opened, ready to the execution
  Console.WriteLine("Db initialized with success.");
```
If an error occurs during this stage, possible causes are:

-the path is wrong,

-Unable to read into the path,

-Internal error, the LiteDB library is not present.

To have more information on the error, read the LastErrorMsg engine property:

```csharp

  /// <summary>
  /// The last error message occurs in the engine/core.
  /// </summary>
  public string LastErrorMsg { get; private set; }
```

This property return the raw text exception if an error occurs.

