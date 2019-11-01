### Principles

Etagair is able to manage localized text (text translation) in many languages.

First stage is to define managed languages you want for your application.

To have a localized text, in place of a string type property use a TextCode type property.
For a TextCode, you have to create all localized text: one for each defined language.

Property key can be a string property (raw text) or a TextCode property.
Property value can be: a string, a TextCode, .. more type will be added in next versions (image,...).

With that you can translate all the property parts: key and value.

In the application then, you define a current language to extract localized text directly in the correct language.

### Example, description:

```csharp
Defined languages: fr, en

Entity:
  Property: Key=TC:tcName  Value= TC:tcValueToshiba
  
Localized text, for each textCode, for each language:

TextCode        en           fr           
--------------------------------------------
tcName          "Name"       "Nom"       
tcValueToshiba  "Laptop...   "Ordinateur...
```

### Example, the code:
```csharp
// create and init the engine...
// (see related section)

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

// set the current language, get the localized/translated text
engine.Searcher.SetCurrentLanguage(LanguageCode.en);

// create/generate the localized/translated text of a textCode in the current language
TextLocal tlName = engine.Editor.GenerateTextLocal(tcName);

// Output: Name in current language (en): Name
Console.WriteLine("Name in current language (en): " + tlName.Text);

// create/generate the localized/translated text of a textCode in the specified language
TextLocal tlNameFr = engine.Editor.GenerateTextLocal(tcName, LanguageCode.fr);

// Output: Name in fr language: Nom
Console.WriteLine("Name in fr language: " + tlNameFr.Text);
```





