---
title: "System::Globalization::PersianCalendar class"
linktitle: "PersianCalendar"
second_title: "Aspose.Font per C++"
description: "Classe System::Globalization::PersianCalendar. Calendario persiano. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject() . Non creare mai un'istanza di questo tipo nello stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e usa questo puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 2000
url: /it/cpp/system.globalization/persiancalendar/
---
## PersianCalendar class


Calendario persiano. Gli oggetti di questa classe devono essere allocati solo usando la funzione [System::MakeObject()](../../system/makeobject/) . Non creare mai un'istanza di questo tipo nello stack o usando l'operatore new, poiché ciò proverà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e usa questo puntatore per passarla alle funzioni come argomento.

```cpp
class PersianCalendar : public System::Globalization::Calendar
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Clone](./clone/)() override | Informazioni RTTI. |
| [get_AlgorithmType](./get_algorithmtype/)() const override | Ottiene il tipo di algoritmo. |
| [get_Eras](./get_eras/)() const override | Ottiene l'elenco delle ere presenti nel calendario. |
| [get_MaxSupportedDateTime](./get_maxsupporteddatetime/)() const override | Punto temporale massimo supportato dal calendario. |
| [get_MinSupportedDateTime](./get_minsupporteddatetime/)() const override | Punto temporale minimo supportato dal calendario. |
| [GetDayOfWeek](./getdayofweek/)(DateTime) const override | Ottiene il giorno della settimana per il punto temporale specificato. |
| [GetDaysInMonth](./getdaysinmonth/)(int, int, int) const override | Ottiene il numero di giorni in un mese specifico. |
| virtual [GetDaysInMonth](./getdaysinmonth/)(int, int) const | Informazioni RTTI. |
| [GetDaysInYear](./getdaysinyear/)(int, int) const override | Ottiene il numero di giorni in un anno specifico. |
| virtual [GetDaysInYear](./getdaysinyear/)(int) const | Ottiene il numero di giorni in un anno specifico. |
| [GetLeapMonth](./getleapmonth/)(int, int) const override | Ottiene il mese bisestile per l'anno specificato. |
| virtual [GetLeapMonth](./getleapmonth/)(int) const | Ottiene il mese bisestile per l'anno specificato. |
| [GetMonthsInYear](./getmonthsinyear/)(int, int) const override | Ottiene il numero di mesi nell'anno specificato. |
| virtual [GetMonthsInYear](./getmonthsinyear/)(int) const | Ottiene il numero di mesi nell'anno specificato. |
| [IsLeapDay](./isleapday/)(int, int, int, int) const override | Verifica se il giorno è bisestile. |
| virtual [IsLeapDay](./isleapday/)(int, int, int) const | Verifica se il giorno è bisestile. |
| [IsLeapMonth](./isleapmonth/)(int, int, int) const override | Verifica se il mese è bisestile. |
| virtual [IsLeapMonth](./isleapmonth/)(int, int) const | Verifica se il mese è bisestile. |
| [IsLeapYear](./isleapyear/)(int, int) const override | Verifica se l'anno è bisestile. |
| virtual [IsLeapYear](./isleapyear/)(int) const | Verifica se l'anno è bisestile. |
| [PersianCalendar](./persiancalendar/)() | Costruttore. |
## Campi

| Campo | Descrizione |
| --- | --- |
| static constexpr [PersianEra](./persianera/) | Era persiana corrente. |
## Vedi anche

* Class [Calendar](../calendar/)
* Namespace [System::Globalization](../)
* Library [Aspose.Font for C++](../../)
