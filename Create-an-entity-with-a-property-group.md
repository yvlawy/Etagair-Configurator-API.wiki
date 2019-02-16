Create an entity with final properties and a property group. In this property group, create two properties childs.

The data:

```csharp
Ent:
  P: tc:tcName= tc:tcNameToshiba
  P: "RAM"= "8"
  PG: "Processor"\
    P: "Constructor"= "Intel"
    P: "Model"= "i7"
```

The Code:

```csharp
//----set defined (activate) language codes in the application
engine.Editor.DefineLanguage(LanguageCode.en);
engine.Editor.DefineLanguage(LanguageCode.fr);

// create localized text for main languages managed in the application
TextCode tcName = engine.Editor.CreateTextCode("Name");
engine.Editor.CreateTextLocalModel(LanguageCode.en, tcName, "Name");
engine.Editor.CreateTextLocalModel(LanguageCode.fr, tcName, "Nom");

TextCode tcValueToshiba = engine.Editor.CreateTextCode("ValueToshiba");
engine.Editor.CreateTextLocalModel(LanguageCode.en, tcValueToshiba, "Laptop Toshiba Core i7 RAM 8Go HD 1To Win10");
engine.Editor.CreateTextLocalModel(LanguageCode.fr, tcValueToshiba, "Ordinateur portable Toshiba Core i7 RAM 8Go DD 1To Win10");

// create an entity with one property: key and value are TextCode
Entity toshibaCoreI7 = engine.Editor.CreateEntity();
// Add a property to an object: key - value, both are textCode (will be displayed translated depending on the language)
engine.Editor.CreateProperty(toshibaCoreI7, tcName, tcValueToshiba);

// create property: RAM: 8 Go(Gb)
engine.Editor.CreateProperty(toshibaCoreI7, "RAM", "8");

// add a properties group (folder inside object) in the object
PropertyGroup propGrpProc = engine.Editor.CreatePropertyGroup(toshibaCoreI7, "Processor");

engine.Editor.CreateProperty(toshibaCoreI7, propGrpProc, "Constructor", "Intel");
engine.Editor.CreateProperty(toshibaCoreI7, propGrpProc, "Model", "i7");

```

