## Introduction
The source code below shows how to scan all entities and folders.

These objects are present under the root folder.

## Code example

```csharp
// Create some content ... 

//==== scan all entities and folders
Folder rootFolder = engine.Editor.GetRootFolder();
DisplayAllObjects(engine, rootFolder,0);

```


