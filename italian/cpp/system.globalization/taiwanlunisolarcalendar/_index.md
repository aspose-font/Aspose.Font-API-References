---
title: "System::Globalization::TaiwanLunisolarCalendar classe"
linktitle: "TaiwanLunisolarCalendar"
second_title: "Aspose.Font per C++"
description: "Classe System::Globalization::TaiwanLunisolarCalendar. Calendario lunisolare di Taiwan. Non implementato. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument in C++."
type: docs
weight: 2600
url: /it/cpp/system.globalization/taiwanlunisolarcalendar/
---
## TaiwanLunisolarCalendar class


Calendario lunisolare di Taiwan. Non implementato. Gli oggetti di questa classe devono essere allocati solo usando la funzione [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class TaiwanLunisolarCalendar : public System::Globalization::EastAsianLunisolarCalendar
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Clone](./clone/)() override | Informazioni RTTI. |
| [get_Eras](./get_eras/)() const override | Ottiene l'elenco delle ere presenti nel calendario. |
| [get_MaxSupportedDateTime](./get_maxsupporteddatetime/)() const override | Punto temporale massimo supportato dal calendario. |
| [get_MinSupportedDateTime](./get_minsupporteddatetime/)() const override | Punto temporale minimo supportato dal calendario. |
| [GetDaysInMonth](./getdaysinmonth/)(int, int, int) const override | Ottiene il numero di giorni in un mese specifico. |
| virtual [GetDaysInMonth](./getdaysinmonth/)(int, int) const | Ottiene il numero di giorni in un mese specifico. |
| [GetEra](./getera/)(DateTime) const override | Ottiene l'era per il punto temporale specificato. |
| [GetLeapMonth](./getleapmonth/)(int, int) const override | Ottiene il mese bisestile per l'anno specificato. |
| virtual [GetLeapMonth](./getleapmonth/)(int) const | Ottiene il mese bisestile per l'anno specificato. |
| [GetMonthsInYear](./getmonthsinyear/)(int, int) const override | Ottiene il numero di mesi nell'anno specificato. |
| virtual [GetMonthsInYear](./getmonthsinyear/)(int) const | Informazioni RTTI. |
| [IsLeapDay](./isleapday/)(int, int, int, int) const override | Verifica se il giorno è bisestile. |
| virtual [IsLeapDay](./isleapday/)(int, int, int) const | Verifica se il giorno è bisestile. |
| [IsLeapYear](./isleapyear/)(int, int) const override | Verifica se l'anno è bisestile. |
| virtual [IsLeapYear](./isleapyear/)(int) const | Verifica se l'anno è bisestile. |
| [TaiwanLunisolarCalendar](./taiwanlunisolarcalendar/)() | Costruttore. |
## Vedi anche

* Class [EastAsianLunisolarCalendar](../eastasianlunisolarcalendar/)
* Namespace [System::Globalization](../)
* Library [Aspose.Font for C++](../../)
