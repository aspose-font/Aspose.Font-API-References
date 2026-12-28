---
title: "System::Security::SecurityElement-klass"
linktitle: "SecurityElement"
second_title: "Aspose.Font för C++"
description: "System::Security::SecurityElement-klass. XML-objektmodell för kodning av säkerhetsobjekt. Inte implementerad. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 300
url: /sv/cpp/system.security/securityelement/
---
## SecurityElement class


XML-objektmodell för kodning av säkerhetsobjekt. Inte implementerad. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/) funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class SecurityElement : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [AddAttribute](./addattribute/)(const String\&, const String\&) | Lägger till ett attribut till taggen. |
| [AddChild](./addchild/)(SecurityElement) | Lägger till ett barn-tag. |
| [Attribute](./attribute/)(const String\&) | Hämtar attributvärdet. |
| [Copy](./copy/)() | Klonar taggen. |
| [Equal](./equal/)(SecurityElement) | Kontrollerar om parametrarna är lika. |
| static [Escape](./escape/)(const String\&) | Escapar tecken i XML-sträng. |
| static [FromString](./fromstring/)(const String\&) | Skapar element från XML-kod. |
| [get_Attributes](./get_attributes/)() | Hämtar taggattribut. |
| [get_Children](./get_children/)() | Hämtar taggbarnobjekt. |
| [get_Tag](./get_tag/)() | Hämtar taggnamn. |
| [get_Text](./get_text/)() | Hämtar taggens inre text. |
| static [IsValidAttributeName](./isvalidattributename/)(const String\&) | Kontrollerar om attributnamnet är giltigt. |
| static [IsValidAttributeValue](./isvalidattributevalue/)(const String\&) | Kontrollerar om attributvärdet är giltigt. |
| static [IsValidTag](./isvalidtag/)(const String\&) | Kontrollerar om taggen är giltig. |
| static [IsValidText](./isvalidtext/)(const String\&) | Kontrollerar om texten är giltig. |
| [SearchForChildByTag](./searchforchildbytag/)(const String\&) | Hämtar barn‑tagg efter namn. |
| [SearchForTextOfTag](./searchfortextoftag/)(const String\&) | Hämtar barn‑taggens inre text efter taggnamn. |
| [SecurityElement](./securityelement/)(const String\&) | Konstruktor. |
| [SecurityElement](./securityelement/)(const String\&, const String\&) | Konstruktor. |
| [set_Attributes](./set_attributes/)(System::Collections::Generic::Dictionary\<String, String\>) | Ställer in taggattribut. |
| [set_Children](./set_children/)(System::Collections::Generic::List\<SecurityElement\>) | Ställer in taggbarnobjekt. |
| [set_Tag](./set_tag/)(const String\&) | Ställer in taggnamn. |
| [set_Text](./set_text/)(const String\&) | Ställer in taggens inre text. |
| [ToString](./tostring/)() const override | Konverterar tagg till sträng. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Security](../)
* Library [Aspose.Font for C++](../../)
