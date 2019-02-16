### Principles

Etagair is able to manage localized text (text translation) in many languages.

First stage is to define managed languages you want for your application.

To have a localized text, in place of string use a TextCode.
For a TextCode, you have to create all localized text: one for each defined language.

Property key can be a string (raw text) or a TextCode.
Property value can be: a string, a TextCode, .. more type will be added in next versions (image,...).

With that you can translate all the property parts: key and value.

Example:

```csharp
Defined languages: fr, en

Entity:
  Property: Key=tcName  Value= tcTheValue
  
Localized text, for each textCode, for each language:

TextCode   fr          en           ...
--------------------------------------------
tcName     "Nom"       "Name"       ...
tcTheValue "La valeur" "The value"  ...
```

