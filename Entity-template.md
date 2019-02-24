## Principles

The Etagair engine offers the possibility to create entity based on a Template.

Create an entity template with properties.
Then process this template and create an entity.

It's possible to use rules to define more complex situation, for example: set a property value when instantiate an entity.

## Process

### 1. Create an entity template.

Example: create an entity Template named TemplComputer.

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

### 3. Create an entity based on the template

Define the folder where to put the entity and then process the template.

Example: Create an entity based on the previous defined template.

!! This part will be refactored to be simplified !!

```csharp
//--1.Start/Init create
EntityTemplToInst templToInst = engine.ProcessTempl.StartCreateEntity(templComputer);

//--2.Create the entity
engine.ProcessTempl.CreateEntity(templToInst);
```

### 4. Check the state

The template processing set a state to know if the creation of the entiy base don the template finished with success. 

todo: coming soon...

```csharp
```


