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
```

### The console output

```
```



