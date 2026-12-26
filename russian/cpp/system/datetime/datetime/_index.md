---
title: "System::DateTime::DateTime конструктор"
linktitle: "DateTime"
second_title: "Aspose.Font для C++"
description: "System::DateTime::DateTime конструктор. Создаёт экземпляр, представляющий наименьшее возможное значение даты и времени, равное MinValue, в C++."
type: docs
weight: 100
url: /ru/cpp/system/datetime/datetime/
---
## DateTime::DateTime() constructor


Создаёт экземпляр, представляющий наименьшее возможное значение даты и времени, равное MinValue.

```cpp
System::DateTime::DateTime()
```

## См. также

* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(const DateTime\&) constructor


Создаёт копию экземпляра.

```cpp
System::DateTime::DateTime(const DateTime &dt)=default
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| dt | const DateTime\& | Экземпляр класса [DateTime](../) для копирования представленного значения даты и времени из |

## См. также

* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int) constructor


Создаёт экземпляр, представляющий значение даты и времени, указанное как конкретный год, месяц и день.

```cpp
System::DateTime::DateTime(int year, int month, int day)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| год | int | Год, который будет представлять создаваемый экземпляр. |
| месяц | int | Месяц **year**, который будет представлять создаваемый экземпляр. |
| день | int | День **month**, который будет представлять создаваемый экземпляр. |

## См. также

* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, const SharedPtr\<Globalization::Calendar\>\&) constructor


Создаёт экземпляр, представляющий значение даты и времени, указанное как конкретный год, месяц и день в указанном календаре.

```cpp
System::DateTime::DateTime(int year, int month, int day, const SharedPtr<Globalization::Calendar> &calendar)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| год | int | Год, который будет представлять создаваемый экземпляр. |
| месяц | int | Месяц **year**, который будет представлять создаваемый экземпляр. |
| день | int | День **month**, который будет представлять создаваемый экземпляр. |
| календарь | const SharedPtr\<Globalization::Calendar\>\& | Календарь, используемый для интерпретации указанных **year**, **month** и **day**. |

## См. также

* Typedef [SharedPtr](../../sharedptr/)
* Class [Calendar](../../../system.globalization/calendar/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int) constructor


Создаёт экземпляр, представляющий значение даты и времени, указанное как конкретный год, месяц, день, час, минута и секунда.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| год | int | Год, который будет представлять создаваемый экземпляр. |
| месяц | int | Месяц **year**, который будет представлять создаваемый экземпляр. |
| день | int | День **month**, который будет представлять создаваемый экземпляр. |
| час | int | Час **day**, который будет представлять создаваемый экземпляр. |
| минута | int | Минута **hour**, которая будет представлять создаваемый экземпляр. |
| секунда | int | Секунда **minute**, которая будет представлять создаваемый экземпляр. |

## См. также

* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int, const SharedPtr\<Globalization::Calendar\>\&) constructor


Создаёт экземпляр, представляющий значение даты и времени, указанное как конкретный год, месяц, день, час, минута и секунда в указанном календаре.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second, const SharedPtr<Globalization::Calendar> &calendar)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| год | int | Год, который будет представлять создаваемый экземпляр. |
| месяц | int | Месяц **year**, который будет представлять создаваемый экземпляр. |
| день | int | День **month**, который будет представлять создаваемый экземпляр. |
| час | int | Час **day**, который будет представлять создаваемый экземпляр. |
| минута | int | Минута **hour**, которая будет представлять создаваемый экземпляр. |
| секунда | int | Секунда **minute**, которая будет представлять создаваемый экземпляр. |
| календарь | const SharedPtr\<Globalization::Calendar\>\& | Календарь, используемый для интерпретации указанных **year**, **month** и **day**. |

## См. также

* Typedef [SharedPtr](../../sharedptr/)
* Class [Calendar](../../../system.globalization/calendar/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int, DateTimeKind) constructor


Создаёт экземпляр, представляющий значение даты и времени, указанное как конкретный год, месяц, день, час, минута и секунда.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second, DateTimeKind kind)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| год | int | Год, который будет представлять создаваемый экземпляр. |
| месяц | int | Месяц **year**, который будет представлять создаваемый экземпляр. |
| день | int | День **month**, который будет представлять создаваемый экземпляр. |
| час | int | Час **day**, который будет представлять создаваемый экземпляр. |
| минута | int | Минута **hour**, которая будет представлять создаваемый экземпляр. |
| секунда | int | Секунда **minute**, которая будет представлять создаваемый экземпляр. |
| тип | DateTimeKind | Значение, указывающее, задают ли предоставленные параметры даты и времени локальное время, время UTC или ни то, ни другое. |

## См. также

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int, int, const SharedPtr\<Globalization::Calendar\>\&, DateTimeKind) constructor


Создает экземпляр, представляющий значение даты и времени, заданное конкретным годом, месяцем, днём, часом, минутой, секундой и миллисекундой в указанном календаре.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond, const SharedPtr<Globalization::Calendar> &calendar, DateTimeKind kind=DateTimeKind::Unspecified)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| год | int | Год, который будет представлять создаваемый экземпляр. |
| месяц | int | Месяц **year**, который будет представлять создаваемый экземпляр. |
| день | int | День **month**, который будет представлять создаваемый экземпляр. |
| час | int | Час **day**, который будет представлять создаваемый экземпляр. |
| минута | int | Минута **hour**, которая будет представлять создаваемый экземпляр. |
| секунда | int | Секунда **minute**, которая будет представлять создаваемый экземпляр. |
| миллисекунда | int | Миллисекунда **second**, которая будет представлять создаваемый экземпляр. |
| тип | const SharedPtr\<Globalization::Calendar\>\& | Значение, указывающее, задают ли предоставленные параметры даты и времени локальное время, время UTC или ни то, ни другое. |
| календарь | DateTimeKind | Календарь, используемый для интерпретации указанных **year**, **month** и **day**. |

## См. также

* Typedef [SharedPtr](../../sharedptr/)
* Class [Calendar](../../../system.globalization/calendar/)
* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int, int, DateTimeKind) constructor


Создает экземпляр, представляющий значение даты и времени, заданное конкретным годом, месяцем, днём, часом, минутой, секундой и миллисекундой.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond, DateTimeKind kind=DateTimeKind::Unspecified)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| год | int | Год, который будет представлять создаваемый экземпляр. |
| месяц | int | Месяц **year**, который будет представлять создаваемый экземпляр. |
| день | int | День **month**, который будет представлять создаваемый экземпляр. |
| час | int | Час **day**, который будет представлять создаваемый экземпляр. |
| минута | int | Минута **hour**, которая будет представлять создаваемый экземпляр. |
| секунда | int | Секунда **minute**, которая будет представлять создаваемый экземпляр. |
| миллисекунда | int | Миллисекунда **second**, которая будет представлять создаваемый экземпляр. |
| тип | DateTimeKind | Значение, указывающее, задают ли предоставленные параметры даты и времени локальное время, время UTC или ни то, ни другое. |

## См. также

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int64_t, DateTimeKind, bool) constructor


Создайте экземпляр, представляющий значение даты и времени, заданное числом тиков. ДЛЯ ВНУТРЕННЕГО ИСПОЛЬЗОВАНИЯ.

```cpp
System::DateTime::DateTime(int64_t ticks, DateTimeKind kind, bool is_ambiguous_local_dst)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| ticks | int64_t | Количество интервалов по 100 нс, прошедших с 1 января 0001 г. 00:00:00.000 по грузинскому календарю. |
| тип | DateTimeKind | Значение, указывающее, задаёт ли параметр **ticks** локальное время, время UTC или ни то, ни другое. |
| is_ambiguous_local_dst | bool | True, если указанная дата и время неоднозначны и могут быть сопоставлены с множеством UTC‑времен. |

## См. также

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int64_t, DateTimeKind) constructor


Создайте экземпляр, представляющий значение даты и времени, заданное числом тиков.

```cpp
System::DateTime::DateTime(int64_t ticks, DateTimeKind kind=DateTimeKind::Unspecified)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| ticks | int64_t | Количество интервалов по 100 нс, прошедших с 1 января 0001 г. 00:00:00.000 по грузинскому календарю. |
| тип | DateTimeKind | Значение, указывающее, задаёт ли параметр **ticks** локальное время, время UTC или ни то, ни другое. |

## См. также

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
