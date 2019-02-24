## Principles

The Etagair software provides a search mechanism to search and find entities by properties criteria. The search can be done in one or more defined source folders.

### Source folders scope

The first step is to define where and how to search entities. The search can be done in all entities from the root folder, or in one or more defined source folders.

There are three possibilities:

* **All**:      Scan all entities, from the root folder and go Inside child folders.
* **RootOnly**: Scan entities from the root folder. Don't go Inside child folders.
* **Defined**:  Defined a list of source folders and specify to go or not Inside child folders.

Example 1:
```csharp
// search in all entities, from the root folder and also Inside child folders 
SearchEntity searchEntities = core.Searcher.CreateSearchEntity(SearchFolderScope.All);
```

Example 2:
```csharp
// search entities from defined source folders
SearchEntity searchEntities = core.Searcher.CreateSearchEntity(SearchFolderScope.Defined);

// search in the folder foldComputers, go Inside sub-folders
core.Searcher.AddSourceFolder(searchEntities, foldComputers, true);
```

### Search criteria

For now, it's only possible to search entities by a single criterion,
(no boolean expression of several criterion is possible).

And also, there is only one criterion type for now:
Property key text equals to. 


#### Property key text equals to

This criterion compare the property key text to a defined text.

For example, returns all entities having a property key equals to "Name".

```csharp
SearchPropCriterionKeyText criterion = core.Searcher.AddCritPropKeyText(searchEntities, "Name");
criterion.PropKeyTextType = CritOptionPropKeyTextType.AllKeyType;
criterion.TextSensitive = CritOptionTextSensitive.No;
```

It's possible to configure this criterion:

* **PropKeyTextType** : Do compare depending on the property key type: string, TextCode
  * AllKeyType: Compare Always, the key can be a string or a textCode.
  * KeyStringOnly: Compare only if the property key is a string.
  * TextCodeOnly:  Compare only if the property key is a TextCode.
 
* **TextSensitive** : Define if the comparison is case sensitive or not.
  * Yes: The comparison is case sensitive
  * No: The comparison is not case sensitive.
  
## Execute the search and get the result

After defined and configured the search, execute it.
The search execution will retrieve all entities Matching the criteria.

```csharp
SearchEntityResult result = core.Searcher.ExecSearchEntity(searchEntities);
```

The execution is synchronous, it could take times to finished.

Then get the result: the list of id of entities Matching the search criteria.
Scan this list, load each entity and displays it.

```csharp
// displays found entities
Console.WriteLine("-Search result: nb=" + result.ListEntityId.Count);
foreach (string entityId in result.ListEntityId)
{
  // displays the entity id
  Console.WriteLine("Ent, id: " + entityId);

  // load the entity and display it
  Entity entity = engine.Searcher.FindEntityById(entityId);
  // display the properties of the entity....
}
```


## Code Examples

[3. Search entities by the key property](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Search-entities-by-the-key-property)
