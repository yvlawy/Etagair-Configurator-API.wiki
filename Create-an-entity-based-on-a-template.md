### Description

This code sample create a basic entity based on a template.

The entity has one property, the key and the value are both string type.

You could find this code sample : 
Sample\SampleApp\EntityTemplate.BasicEntityTemplate()

### The data

```csharp
#--The entity Template:
ET: "TemplComputer"
  P: K="Type", V="Computer"

#--Instantiate the Template to en entity:
E:
  P: K="Type", V="Computer"
```

### The Code

```csharp
//====Create an entity template
EntityTempl templComputer = engine.EditorTempl.CreateEntityTempl("TemplComputer");

// add property to the template, Key=Type, Value=Computer
engine.EditorTempl.CreatePropTempl(templComputer, "Type", "Computer");

//====Instanciate the template, create an entity, under the root folder
EntityTemplToInst templToInst = engine.ProcessTempl.CreateEntity(templComputer);

// the state should be Success
Console.WriteLine("Create entity:");
Console.WriteLine("  State: " + templToInst.State.ToString());
// the nextStep should be: Ends
Console.WriteLine("  NextStep: " + templToInst.NextStep.ToString());

// displays the entity id
Console.WriteLine("\n-----Created entity id: " + templToInst.Entity.Id);
DisplayEntity(engine, templToInst.Entity,0, true);
```

### The console output

```
Create an entity template.
Create entity:
  State: Success
  NextStep: Ends

-----Created entity id: 5c7ab601c4b81003e8259455
Entity id: 5c7ab601c4b81003e8259455
  P: K="Type" V="Computer"
```



