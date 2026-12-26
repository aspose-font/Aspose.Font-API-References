---
title: "System::Globalization::ThaiBuddhistCalendar class"
linktitle: "ThaiBuddhistCalendar"
second_title: "Aspose.Font для C++"
description: "System::Globalization::ThaiBuddhistCalendar class. Тайский буддийский календарь. Объекты этого класса должны быть выделены только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 2900
url: /ru/cpp/system.globalization/thaibuddhistcalendar/
---
## ThaiBuddhistCalendar class


Тайский буддийский календарь. Объекты этого класса должны быть выделены только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
class ThaiBuddhistCalendar : public System::Globalization::Calendar
```

## Методы

| Метод | Описание |
| --- | --- |
| [Clone](./clone/)() override | Информация RTTI. |
| [get_AlgorithmType](./get_algorithmtype/)() const override | Возвращает тип алгоритма. |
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
| [GetEra](./getera/)(DateTime) const override | Возвращает эпоху для указанного момента времени. |
| [GetLeapMonth](./getleapmonth/)(int, int) const override | Возвращает високосный месяц для указанного года. |
| virtual [GetLeapMonth](./getleapmonth/)(int) const | Возвращает високосный месяц для указанного года. |
| [GetMonth](./getmonth/)(DateTime) const override | Возвращает месяц для указанного момента времени. |
| [GetMonthsInYear](./getmonthsinyear/)(int, int) const override | Возвращает количество месяцев в указанном году. |
| virtual [GetMonthsInYear](./getmonthsinyear/)(int) const | Информация RTTI. |
| [GetYear](./getyear/)(DateTime) const override | Получает год для указанного момента времени. |
| [IsLeapDay](./isleapday/)(int, int, int, int) const override | Проверяет, является ли день високосным. |
| virtual [IsLeapDay](./isleapday/)(int, int, int) const | Проверяет, является ли день високосным. |
| [IsLeapMonth](./isleapmonth/)(int, int, int) const override | Проверяет, является ли месяц високосным. |
| virtual [IsLeapMonth](./isleapmonth/)(int, int) const | Проверяет, является ли месяц високосным. |
| [IsLeapYear](./isleapyear/)(int, int) const override | Проверяет, является ли год високосным. |
| virtual [IsLeapYear](./isleapyear/)(int) const | Проверяет, является ли год високосным. |
| [ThaiBuddhistCalendar](./thaibuddhistcalendar/)() | Конструктор. |
| [ToDateTime](./todatetime/)(int, int, int, int, int, int, int, int) const override | Создаёт объект [DateTime](../../system/datetime/) из компонентов. |
| virtual [ToDateTime](./todatetime/)(int, int, int, int, int, int, int) const | Создаёт объект [DateTime](../../system/datetime/) из компонентов. |
## Поля

| Поле | Описание |
| --- | --- |
| static constexpr [ThaiBuddhistEra](./thaibuddhistera/) | Текущая тайская буддийская эра. |
## См. также

* Class [Calendar](../calendar/)
* Namespace [System::Globalization](../)
* Library [Aspose.Font for C++](../../)
