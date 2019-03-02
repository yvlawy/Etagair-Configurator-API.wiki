## Principles

The Etagair engine offers the possibility to create entity based on a Template.

Create an entity template with properties.
Then process this template and create an entity.

It's possible to use rules to define more complex situation, for example: set a property value when instantiate an entity.

### Basic case: Create an entity

Create an entity having one property.

```
#--The entity Template:
ET: "TemplComputer"
  P: K="Type", V="Computer"

#--Instantiate the Template to en entity:
E:
  P: K="Type", V="Computer"
```

### Create an entity with rule

Create an entity having one property.  The value of the property will be set at the last time, when the entity will be created.

The property value to set is defined with a rule. The property value provided will be done with an action corresponding to the rule.

```
#--The entity Template:
ET: "TemplComputer"
  P: K="Type", V=RULE:ToSet

#--Instantiate the Template to en entity:
Need to provide the property value text just before create the entity (by an action).
V=ACTION:SetTo="Computer"

E:
  P: K="Type", V="Computer"
```

## The basic Process, Sample

### 1. Create an entity template.

Example: create an entity Template named TemplComputer having one property.

```csharp
// create an entity template to instantiate
EntityTempl templComputer = engine.EditorTempl.CreateEntityTempl("TemplComputer");
```

### 2. Add Properties to the entity template

Example: Add one property: key and value are type string.

```csharp
// add property to the template, Key=Type, Value=Computer
engine.EditorTempl.CreatePropTempl(templComputer, "Type", "Computer");
```

The property key Template can be a string or a TextCode. 

The property value Template can be a string or a TextCod (more type will be Added in future versions).

### 3. Create an entity based on the template

Define the folder where to put the entity and then process the Template. If not set, it's the default root folder.

The creation process return a special object: EntityTemplToInst which contains many informations like the created entity and a result state. 

Example: Create an entity based on the previous defined template.

```csharp
//--Instanciate the template, create an entity, under the root folder
EntityTemplToInst templToInst = engine.ProcessTempl.CreateEntity(templComputer);
```

### 4. Check the result state 

The template processing set a state to know if the creation of the entity based on the template finished with success. 


```csharp
// should return: Success
Console.WriteLine("  State: " + templToInst.State.ToString());
```

## Code Examples

[1. Create an entity based on a template](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Create-an-entity-based-on-a-template)

[2. Create an entity based on a template with a rule](https://github.com/yvlawy/Etagair-Configurator-API/wiki/Create-an-entity-based-on-a-template-with-a-rule)
