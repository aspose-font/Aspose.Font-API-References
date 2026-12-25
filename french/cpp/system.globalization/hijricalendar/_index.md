---
title: "System::Globalization::HijriCalendar class"
linktitle: "HijriCalendar"
second_title: "Aspose.Font pour C++"
description: "System::Globalization::HijriCalendar class. Calendrier hijri. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument in C++."
type: docs
weight: 1200
url: /fr/cpp/system.globalization/hijricalendar/
---
## HijriCalendar class


Calendrier hijri. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/) . Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class HijriCalendar : public System::Globalization::Calendar
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Clone](./clone/)() override | Informations RTTI. |
| [get_AlgorithmType](./get_algorithmtype/)() const override | Obtient le type d'algorithme. |
| [get_Eras](./get_eras/)() const override | Obtient la liste des ères existantes dans le calendrier. |
| [get_HijriAdjustment](./get_hijriadjustment/)() const | Obtient l'ajustement hijri. |
| [get_MaxSupportedDateTime](./get_maxsupporteddatetime/)() const override | Point maximal dans le temps pris en charge par le calendrier. |
| [get_MinSupportedDateTime](./get_minsupporteddatetime/)() const override | Point minimal dans le temps pris en charge par le calendrier. |
| [GetDayOfWeek](./getdayofweek/)(DateTime) const override | Obtient le jour de la semaine pour le point temporel spécifié. |
| [GetLeapMonth](./getleapmonth/)(int, int) const override | Obtient le mois intercalaire pour l'année spécifiée. |
| virtual [GetLeapMonth](./getleapmonth/)(int) const | Informations RTTI. |
| [HijriCalendar](./hijricalendar/)() | Constructeur. |
| [IsLeapDay](./isleapday/)(int, int, int, int) const override | Vérifie si le jour est bissextile. |
| virtual [IsLeapDay](./isleapday/)(int, int, int) const | Vérifie si le jour est bissextile. |
| [IsLeapMonth](./isleapmonth/)(int, int, int) const override | Vérifie si le mois est bissextile. |
| virtual [IsLeapMonth](./isleapmonth/)(int, int) const | Vérifie si le mois est bissextile. |
| [IsLeapYear](./isleapyear/)(int, int) const override | Vérifie si l'année est bissextile. |
| virtual [IsLeapYear](./isleapyear/)(int) const | Vérifie si l'année est bissextile. |
| [set_HijriAdjustment](./set_hijriadjustment/)(int) | Définit l'ajustement hijri. |
## Champs

| Champ | Description |
| --- | --- |
| static constexpr [HijriEra](./hijriera/) | Ère hijri actuelle. |
## Voir aussi

* Class [Calendar](../calendar/)
* Namespace [System::Globalization](../)
* Library [Aspose.Font for C++](../../)
