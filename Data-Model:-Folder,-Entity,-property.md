### Principles

Main object concept in the Etagair API is the entity.

An entity modelize object with content.
Entities are tree-organized in folders, from a root one.

Entity has properties. Property is a pair of key-value.

Property key type can be a string or a TextCode to have localized text.

Property can be a final property or a property group.

A final property has one value. This value can be: TextCode, string, double, int, bool, (more type will be Added later).

PropertyGroup value is a list of property childs (final or group again and again).

Other concept is Entity Template. See the related topic (coming soon).

### Data organization
All data are saved in the root folder: entities, subfolders and entities Template.

You are free to organize yours data as you want.

A good practise is to put all templates in a special folder you create first.

```json
data:
  F: Objects\
    E: MyEntity

  F: Templates\
    TE: MyEntityTempl
```

### Code samples
 
[1. Create a folder within an entity](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Create-a-folder-within-an-entity)

[2. Create an entity with a property group](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Create-an-entity-with-a-property-group)

[3. Scan and display all entitites and folders](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Scan-and-Display-Entities-and-Folders)