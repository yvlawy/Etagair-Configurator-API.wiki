## Principles

The Etagair software provides a search mechanism to search and find entities by properties criteria. The search can be done in one or more defined source folders.

### Source folders scope

The first step is to define where and how to search entities. The search can be done in all entities from the root folder, or in one or more defined source folders.

There are three possibilities:

-All:  Scan all entities, from the root folder and go Inside child folders.
-RootOnly: Scan entities from the root folder. Don't go Inside child folders.
-Defined:   Defined a list of source folders and specify to go or not Inside child folders.

As Kanye West said:

> We're living the future so
> the present is our past.

### Search criteria

For now, it's only possible to search entities by a single criterion.

This criterion type is property key text content equals to. 

For example, returns all entities having a property key equals to "Name".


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
