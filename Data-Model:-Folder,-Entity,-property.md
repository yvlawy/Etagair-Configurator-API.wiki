### Principles

Main object concept in the Etagair API is the entity.

An entity modelize object with content.
Entities are tree-organized in folders, from a root one.

Entity has properties. Property is a pair of key-value.

Property key type can be a string or a TextCode to have localized text.

Property can be a final property or a property group.

A final property has one value. This value can be a string, a TextCode (more type will be Added later)

PropertyGroup value is a list of property childs (final or group again and again).

### Code samples
 
[1. Create a folder within an entity](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Create-a-folder-within-an-entity)

[2. Create an entity with a property group](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Create-an-entity-with-a-property-group)