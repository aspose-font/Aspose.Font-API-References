---
title: "classe System::Globalization::RegionInfo"
linktitle: "RegionInfo"
second_title: "Aspose.Font per C++"
description: "Classe System::Globalization::RegionInfo. Fornisce informazioni sulla regione. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument in C++."
type: docs
weight: 2100
url: /it/cpp/system.globalization/regioninfo/
---
## RegionInfo class


Fornisce informazioni sulla regione. Gli oggetti di questa classe devono essere allocati solo usando la funzione [System::MakeObject()](../../system/makeobject/) . Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class RegionInfo : public virtual System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Equals](./equals/)(SharedPtr\<Object\>) override |  |
| virtual [get_CurrencyEnglishName](./get_currencyenglishname/)() const | Ottiene il nome inglese della valuta. |
| virtual [get_CurrencyNativeName](./get_currencynativename/)() const | Ottiene il nome nativo della valuta. |
| virtual [get_CurrencySymbol](./get_currencysymbol/)() const | Restituisce il simbolo della valuta. |
| static [get_CurrentRegion](./get_currentregion/)() | Ottiene la regione impostata nel sistema. |
| virtual [get_DisplayName](./get_displayname/)() const | Ottiene il nome completo della regione. |
| virtual [get_EnglishName](./get_englishname/)() const | Ottiene il nome della regione in inglese. |
| virtual [get_GeoId](./get_geoid/)() const | Ottiene l'identificatore univoco per una regione. |
| virtual [get_IsMetric](./get_ismetric/)() const | Verifica se la regione utilizza il sistema metrico. |
| virtual [get_ISOCurrencySymbol](./get_isocurrencysymbol/)() const | Ottiene il simbolo ISO della valuta. |
| virtual [get_Name](./get_name/)() const | Ottiene il nome della regione. |
| virtual [get_NativeName](./get_nativename/)() const | Ottiene il nome nativo della regione. |
| virtual [get_ThreeLetterISORegionName](./get_threeletterisoregionname/)() const | Ottiene il codice ISO a 3 lettere della regione. |
| virtual [get_ThreeLetterWindowsRegionName](./get_threeletterwindowsregionname/)() const | Ottiene il codice a 3 lettere della regione [Windows](../../system.windows/). |
| virtual [get_TwoLetterISORegionName](./get_twoletterisoregionname/)() const | Ottiene il codice ISO a 2 lettere della regione. |
| [GetHashCode](./gethashcode/)() const override | Analogo del metodo C# [Object.GetHashCode()](../../system/object/gethashcode/). Consente l'hashing di oggetti personalizzati. |
| [operator=](./operator=/)(const RegionInfo\&) |  |
| [RegionInfo](./regioninfo/)(const String\&) | Informazioni RTTI. |
| [RegionInfo](./regioninfo/)(int) | Costruttore. |
| [RegionInfo](./regioninfo/)(const RegionInfo\&) |  |
| [ToString](./tostring/)() const override | Analogo del metodo C# [Object.ToString()](../../system/object/tostring/). Consente di convertire oggetti personalizzati in stringa. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Globalization](../)
* Library [Aspose.Font for C++](../../)
