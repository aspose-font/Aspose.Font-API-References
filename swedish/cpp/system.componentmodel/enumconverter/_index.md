---
title: "System::ComponentModel::EnumConverter klass"
linktitle: "EnumConverter"
second_title: "Aspose.Font för C++"
description: "System::ComponentModel::EnumConverter klass. Dummy‑klass för kod som använder EnumConverter för att kompilera. Objekt av denna klass bör endast allokeras med hjälp av System::MakeObject() funktion. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller assertion‑fel. Omge alltid denna klass med System::SmartPtr pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 700
url: /sv/cpp/system.componentmodel/enumconverter/
---
## EnumConverter class


Dummy-klass för EnumConverter‑användning av översatt kod för att kompilera. Objekt av denna klass bör endast allokeras med hjälp av funktionen [System::MakeObject()](../../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class EnumConverter : public System::ComponentModel::TypeConverter
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [CanConvertFrom](./canconvertfrom/)(const System::SharedPtr\<ITypeDescriptorContext\>\&, const System::TypeInfo\&) | Kontrollerar om typer är konverterbara; ej implementerad. |
| [CanConvertTo](./canconvertto/)(const System::SharedPtr\<ITypeDescriptorContext\>\&, const System::TypeInfo\&) | Kontrollerar om typer är konverterbara; ej implementerad. |
| [ConvertFrom](./convertfrom/)(const System::SharedPtr\<ITypeDescriptorContext\>\&, const System::SharedPtr\<System::Globalization::CultureInfo\>\&, const System::SharedPtr\<System::Object\>\&) override | Utför faktisk typkonvertering; ej implementerad. |
| [ConvertTo](./convertto/)(const System::SharedPtr\<ITypeDescriptorContext\>\&, const System::SharedPtr\<System::Globalization::CultureInfo\>\&, const System::SharedPtr\<System::Object\>\&, const System::TypeInfo\&) override | Utför faktisk typkonvertering; ej implementerad. |
| [EnumConverter](./enumconverter/)(const System::TypeInfo\&) | RTTI-information. |
| [get_EnumType](./get_enumtype/)() | Hämtar enum‑typen som [EnumConverter](./) arbetar med; ej implementerad. |
## Se även

* Class [TypeConverter](../typeconverter/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
