## Principles

The Etagair engine offers the possibility to create entity based on a Template.

Create an entity template with properties.
Then process this template and create an entity.

It's possible to use rules to define more complex situation, for example: set a property value when instantiate an entity.

## The basic Process, Sample

### 1. Create an entity template.

Example: create an entity Template named TemplComputer having one property.
```
#--The entity Template:
ET: "TemplComputer"
  P: K=Type, V=Computer

#--Instantiate the Template to en entity:
E:
  P: K=Type, V=Computer
```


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


