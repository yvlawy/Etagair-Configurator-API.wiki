## Introduction
The source code below shows how to scan all entities and folders.

These objects are present under the root folder.

## Code example

```csharp
  // Create some content ... 

  //==== scan all entities and folders
  Folder rootFolder = engine.Editor.GetRootFolder();
  DisplayAllObjects(engine, rootFolder,0);

  Console.WriteLine("Ends.");
  Console.ReadKey();
}

/// <summary>
/// Displays entities and folder, then go inside folders to displays childs.
/// </summary>
private void DisplayAllObjects(EtagairEngine engine, Folder folderParent, int depth)
{
  string indent = new string(' ', depth * 2);

  foreach (var obj in folderParent.ListChildId)
  {
    // the object is an entity
    if (obj.Value == ObjectType.Entity)
    {
      Entity entity = engine.Searcher.FindEntityById(obj.Key);
      // load the entity
      Console.WriteLine(indent + "-Ent, id: " + obj.Key);
      Console.WriteLine(indent + "   prop count: " + entity.PropertyRoot.ListProperty.Count);
    }

    // the object is an entity
    if (obj.Value == ObjectType.Folder)
    {
       Folder folder = engine.Searcher.FindFolderById(obj.Key);
       // load the entity
       Console.WriteLine(indent + "-Fold, id: " + obj.Key + ", Name: " + folder.Name + ", Child count: " + folder.ListChildId.Count);

       DisplayAllObjects(engine, folder, depth+1);
     }
  }
}
```


