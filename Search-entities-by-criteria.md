## Principles

The Etagair software provides a search mechanism to find entities by properties criteria.

### Search criteria

For now, it's only possible to search entities by a single criterion.

This criterion type is property key text content equals to. 

For example, returns all entities having a property key equals to "Name".

### Source folder

todo: source folders

## Code to create a search

There are five part to define, execute a search and then analyze the result.

1. Create a search:

```csharp
// define the search, provide a name
SearchEntity searchEntities = engine.Searcher.CreateSearchEntity("EntitiesHavingPropName");
```
2. Add sources folders:

todo

3. Configure the search criteria:

todo

4. Execute the search:

todo

5. Get search result: a list of entities

todo

## Code Examples

[3. Search entities by the key property](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Search-entities-by-the-key-property)
