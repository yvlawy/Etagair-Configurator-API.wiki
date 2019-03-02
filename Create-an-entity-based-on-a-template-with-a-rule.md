### Description

This code sample create z entity based on a Template having one rule.

The property value is to set at the last time, when the entity will be created.

The property value to set is defined with a rule. The property value provided will be done with an action corresponding to the rule.

The entity has one property, the key and the value are both string type.

You could find this code sample : 
Sample\SampleApp\EntityTemplate.EntityTemplate_Rule_PropValToSet()

### The data

```csharp
#--The entity Template:
ET: "TemplComputer"
  P: K="Type", V=RULE:ToSet

#--Instantiate the Template to en entity:
Need to provide the property value text just before create the entity (by an action).
V=ACTION:SetTo="Computer"

E:
  P: K="Type", V="Computer"
```

### The Code

```csharp
Console.WriteLine("Create an entity template with a rule.");


// create an entity template to instanciate
EntityTempl templComputer = engine.EditorTempl.CreateEntityTempl("TemplComputer");

// create a property template without the value: will be created on the instantiation
PropTempl propTempl = engine.EditorTempl.CreatePropTemplValueStringNull(templComputer, "Name");

// Add Rule: add property, V=RULE:Toset, type= TextCode: to be set on instanciation
PropTemplRuleValueToSet rule = new PropTemplRuleValueToSet();
rule.ValueType = PropValueType.String;
engine.EditorTempl.AddPropTemplRule(templComputer, propTempl, rule);

//====Instantiate the template, create an entity, under the root folder
EntityTemplToInst templToInst = engine.ProcessTempl.CreateEntity(templComputer);

// the state should be InProgress/NeedAction
Console.WriteLine("\n1. Create entity:");
Console.WriteLine("  State: " + templToInst.State.ToString());
Console.WriteLine("  NextStep: " + templToInst.NextStep.ToString());

// provide an action to the rule (to execute it automatically): Property value set on instantiation
PropTemplRuleActionValueToSet action = new PropTemplRuleActionValueToSet();
action.SetRule(rule);
action.SetValueString("Toshiba");

// adds actions to rules and create the entity
engine.ProcessTempl.AddActionsToCreateEntity(templToInst, action);

// the state should be InProgress/NeedAction
Console.WriteLine("\n2. Add Action to the rule: PropValue SetTo='Toshiba'");
Console.WriteLine("  State: " + templToInst.State.ToString());
// the nextStep should be: Ends
Console.WriteLine("  NextStep: " + templToInst.NextStep.ToString());

// create the entity, use action
engine.ProcessTempl.CompleteCreateEntity(templToInst);

// the state should be InProgress/NeedAction
Console.WriteLine("\n3. Complete the creation:");
Console.WriteLine("  State: " + templToInst.State.ToString());
// the nextStep should be: Ends
Console.WriteLine("  NextStep: " + templToInst.NextStep.ToString());

// displays the entity id
Console.WriteLine("\n-----Created entity id: " + templToInst.Entity.Id);
DisplayEntity(engine, templToInst.Entity, 0, false);
```

### The console output

```
Create an entity template with a rule.

1. Create entity:
  State: InProgress
  NextStep: NeedAction

2. Add Action to the rule: PropValue SetTo='Toshiba'
  State: InProgress
  NextStep: Starts

3. Complete the creation:
  State: Success
  NextStep: Ends

-----Created entity id: 5c7ab99074f47e03e8868c19
Entity id: 5c7ab99074f47e03e8868c19
  P: K="Name" V="Toshiba"
```



