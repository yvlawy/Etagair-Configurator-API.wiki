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

1. Create the search:

```csharp
// define the search, provide a name
SearchEntity searchEntities = engine.Searcher.CreateSearchEntity("EntitiesHavingPropName");
```
2.todo:


## Code Examples

[3. Search entities by the key property](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Search-entities-by-the-key-property)
