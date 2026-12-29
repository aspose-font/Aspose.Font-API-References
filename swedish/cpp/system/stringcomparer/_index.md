---
title: "System::StringComparer class"
linktitle: "StringComparer"
second_title: "Aspose.Font för C++"
description: "System::StringComparer class. Jämför strängar med olika jämförelselägen. Objekt av denna klass bör endast allokeras med System::MakeObject()‑funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller assert‑fel. Omslut alltid denna klass i en System::SmartPtr‑pekare och använd pekaren för att skicka den till funktioner som argument i C++."
type: docs
weight: 6800
url: /sv/cpp/system/stringcomparer/
---
## StringComparer class


Jämför strängar med olika jämförelselägen. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../makeobject/)‑funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kan leda till körfel och/eller assert‑fel. Omslut alltid denna klass i en [System::SmartPtr](../smartptr/)‑pekare och använd pekaren för att skicka den till funktioner som argument.

```cpp
class StringComparer : public virtual System::Object,
                       public System::Collections::Generic::IComparer<String>,
                       public System::Collections::Generic::IEqualityComparer<String>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Compare](./compare/)(args_type, args_type) const override | Jämför två strängar med de aktuella inställningarna. |
| static [Create](./create/)(const System::SharedPtr\<System::Globalization::CultureInfo\>\&, bool) | Skapar en kulturspecifik jämförare. |
| [Equals](./equals/)(String, String) const override | Kontrollerar om två strängar är lika med de aktuella inställningarna. |
| static [get_CurrentCulture](./get_currentculture/)() | Singleton för jämförare med aktuell kultur. |
| static [get_CurrentCultureIgnoreCase](./get_currentcultureignorecase/)() | Singleton för jämförare med aktuell kultur som ignorerar skiftläge. |
| static [get_InvariantCulture](./get_invariantculture/)() | Singleton för jämförare med invariant kultur. |
| static [get_InvariantCultureIgnoreCase](./get_invariantcultureignorecase/)() | Singleton för jämförare med invariant kultur som ignorerar skiftläge. |
| static [get_Ordinal](./get_ordinal/)() | Singleton för ordinal jämförare. |
| static [get_OrdinalIgnoreCase](./get_ordinalignorecase/)() | Singleton för ordinal jämförare som ignorerar skiftläge. |
| [GetHashCode](./gethashcode/)(String) const override | Hämtar strängens hashkod. |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [args_type](./args_type/) | RTTI-information. |
## Se även

* Class [Object](../object/)
* Class [IComparer](../../system.collections.generic/icomparer/)
* Class [IEqualityComparer](../../system.collections.generic/iequalitycomparer/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
