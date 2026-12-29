---
title: "Класс System::Globalization::GregorianCalendar"
linktitle: "GregorianCalendar"
second_title: "Aspose.Font для C++"
description: "Класс System::Globalization::GregorianCalendar. Григорианский календарь. Объекты этого класса должны создаваться только с помощью функции System::MakeObject() function. Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 1000
url: /ru/cpp/system.globalization/gregoriancalendar/
---
## GregorianCalendar class


Григорианский календарь. Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/) function. Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
class GregorianCalendar : public System::Globalization::Calendar
```

## Методы

| Метод | Описание |
| --- | --- |
| [Clone](./clone/)() override | Информация RTTI. |
| [get_AlgorithmType](./get_algorithmtype/)() const override | Возвращает тип алгоритма. |
| virtual [get_CalendarType](./get_calendartype/)() const | Получает тип григорианского календаря. |
| [get_Eras](./get_eras/)() const override | Возвращает список эпох, существующих в календаре. |
| [get_MaxSupportedDateTime](./get_maxsupporteddatetime/)() const override | Максимальная точка во времени, поддерживаемая календарём. |
| [get_MinSupportedDateTime](./get_minsupporteddatetime/)() const override | Минимальная точка во времени, поддерживаемая календарём. |
| [GetDayOfMonth](./getdayofmonth/)(DateTime) const override | Возвращает день месяца для указанного момента времени. |
| [GetDayOfWeek](./getdayofweek/)(DateTime) const override | Возвращает день недели для указанного момента времени. |
| [GetDayOfYear](./getdayofyear/)(DateTime) const override | Возвращает день года для указанного момента времени. |
| [GetDaysInMonth](./getdaysinmonth/)(int, int, int) const override | Возвращает количество дней в указанном месяце. |
| virtual [GetDaysInMonth](./getdaysinmonth/)(int, int) const | Возвращает количество дней в указанном месяце. |
| [GetDaysInYear](./getdaysinyear/)(int, int) const override | Возвращает количество дней в указанном году. |
| virtual [GetDaysInYear](./getdaysinyear/)(int) const | Возвращает количество дней в указанном году. |
| static [GetDefaultInstance](./getdefaultinstance/)() | Получает экземпляр григорианского календаря по умолчанию. |
| [GetEra](./getera/)(DateTime) const override | Возвращает эпоху для указанного момента времени. |
| [GetLeapMonth](./getleapmonth/)(int, int) const override | Возвращает високосный месяц для указанного года. |
| virtual [GetLeapMonth](./getleapmonth/)(int) const | Возвращает високосный месяц для указанного года. |
| [GetMonth](./getmonth/)(DateTime) const override | Возвращает месяц для указанного момента времени. |
| [GetMonthsInYear](./getmonthsinyear/)(int, int) const override | Возвращает количество месяцев в указанном году. |
| virtual [GetMonthsInYear](./getmonthsinyear/)(int) const | Информация RTTI. |
| [GetYear](./getyear/)(DateTime) const override | Получает год для указанного момента времени. |
| [GregorianCalendar](./gregoriancalendar/)(GregorianCalendarTypes) | Создаёт конкретный григорианский календарь. |
| [IsLeapDay](./isleapday/)(int, int, int, int) const override | Проверяет, является ли день високосным. |
| virtual [IsLeapDay](./isleapday/)(int, int, int) const | Проверяет, является ли день високосным. |
| [IsLeapMonth](./isleapmonth/)(int, int, int) const override | Проверяет, является ли месяц високосным. |
| virtual [IsLeapMonth](./isleapmonth/)(int, int) const | Проверяет, является ли месяц високосным. |
| [IsLeapYear](./isleapyear/)(int, int) const override | Проверяет, является ли год високосным. |
| virtual [IsLeapYear](./isleapyear/)(int) const | Проверяет, является ли год високосным. |
| virtual [set_CalendarType](./set_calendartype/)(GregorianCalendarTypes) | Устанавливает тип григорианского календаря. |
| [ToDateTime](./todatetime/)(int, int, int, int, int, int, int, int) const override | Создаёт объект [DateTime](../../system/datetime/) из компонентов. |
| virtual [ToDateTime](./todatetime/)(int, int, int, int, int, int, int) const | Создаёт объект [DateTime](../../system/datetime/) из компонентов. |
## Поля

| Поле | Описание |
| --- | --- |
| static constexpr [ADEra](./adera/) | Текущая эра. |
## См. также

* Class [Calendar](../calendar/)
* Namespace [System::Globalization](../)
* Library [Aspose.Font for C++](../../)
