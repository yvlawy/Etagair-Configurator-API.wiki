### Description

This example shows how to search entities Matching a key property content.

Create three entities, two entities have a key named 'Name', the last one has a key named 'Company'.


```csharp
F: computers\
  E: "Name"= "Toshiba"   Ok, selected
  E: "Name"= "Dell"      Ok, selected
  E: "Company"= "HP"     --NOT selected
```

Search entities having a property key equals to 'Name': Two entities will be selected by the search.

-------output:
```csharp
Db initialized with success.
-Search result: nb= 2
Ent, id: 5c6822abdd125603e885d8d4
Ent, id: 5c6822c1dd125603e885d8d6
```

### The source code

```csharp
// create and init the engine...
// (see related section)

//---- create a folder, under the root
Folder foldComputers = engine.Editor.CreateFolder(null, "computers");

//==== creates entities, with prop

//----create entity
Entity toshibaCoreI7 = engine.Editor.CreateEntity(foldComputers);
engine.Editor.CreateProperty(toshibaCoreI7, "Name", "Toshiba Satellite Core I7");
engine.Editor.CreateProperty(toshibaCoreI7, "TradeMark", "Toshiba");

//----create entity
Entity dellCoreI7 = engine.Editor.CreateEntity(foldComputers);
engine.Editor.CreateProperty(dellCoreI7, "Name", "Dell Inspiron 15-5570-sku6");
engine.Editor.CreateProperty(dellCoreI7, "TradeMark", "Dell");

//----create entity
Entity HPCoreI7 = engine.Editor.CreateEntity(foldComputers);
engine.Editor.CreateProperty(HPCoreI7, "Company", "HP Core i7");
engine.Editor.CreateProperty(HPCoreI7, "TradeMark", "HP");

//==== define the search: from the root folder, select all entities having a key prop called 'Name'
SearchEntity searchEntities = engine.Searcher.CreateSearchEntity("EntitiesHavingPropName");

//--Add sources folders, set option: go inside folders childs
// (only one for now is managed!!)
engine.Searcher.AddSourceFolder(searchEntities, foldComputers, true);

//--Add criteria: (a boolean expression)
SearchPropCriterionKeyText criterion = engine.Searcher.AddCritPropKeyText(searchEntities, "Name");
criterion.TextMatch = CritOptionTextMatch.TextMatchExact;
criterion.PropKeyTextType = CritOptionPropKeyTextType.AllKeyType;

//==== execute the search, get the result: list of found entities
SearchEntityResult result = engine.Searcher.ExecSearchEntity(searchEntities);

// displays found entities
Console.WriteLine("-Search result: nb=" + result.ListEntityId.Count);
foreach (string entityId in result.ListEntityId)
{
	// load the entity
	Console.WriteLine("Ent, id: " + entityId);

	// load the entity and display it
	Entity entity = engine.Searcher.FindEntityById(entityId);
	// display the properties of the entity....
}
```


