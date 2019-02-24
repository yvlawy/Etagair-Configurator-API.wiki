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

* PropKeyTextType : Do compare depending on the property key type: string, TextCode
  * AllKeyType: Compare Always, the key can be a string or a textCode.
  * KeyStringOnly: Compare only if the property key is a string.
  * TextCodeOnly:  Compare only if the property key is a TextCode.
 
* TextSensitive : Define if the comparison is case sensitive or not.
  * Yes: The comparison is case sensitive
  * No: The comparison is not case sensitive.
  

## Search stages list

There are five part to define, execute a search and then analyze the result.

1. Create a search, define source folder scope.

Set the scope: Search from the root folder or from defined source folder.


2. Add sources folders, if needed.

If the Defined strategy is chosen, add source folder, one by one. For each set to or not Inside child folders.


3. Configure the search criteria.

For now, only one criterion is available: property key text equals.
Use it and configure it.


4. Execute the search.

The search execution will retrieve all entities Matching the criteria.

5. Get search result: a list of entities.

Use entities results.

## Code Examples

[3. Search entities by the key property](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Search-entities-by-the-key-property)
