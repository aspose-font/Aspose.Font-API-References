---
title: "Метод System::Decimal::Round"
linktitle: "Round"
second_title: "Aspose.Font для C++"
description: "Метод System::Decimal::Round. Округляет указанное значение до ближайшего значения с указанным числом дробных знаков. Параметр определяет поведение функции, если указанное значение одинаково близко к двум ближайшим числам в C++."
type: docs
weight: 4400
url: /ru/cpp/system/decimal/round/
---
## Decimal::Round(const Decimal\&, int, MidpointRounding) method


Округляет указанное значение до ближайшего значения с указанным числом знаков после запятой. Параметр определяет поведение функции, если указанное значение одинаково близко к двум ближайшим числам.

```cpp
static Decimal System::Decimal::Round(const Decimal &d, int digits, MidpointRounding mode=MidpointRounding::ToEven)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| d | const Decimal\& | Значение для округления |
| знаков | int | Количество дробных знаков в округленном значении |
| режим | MidpointRounding | Указывает, как выполнять округление, если **value** одинаково близко к двум ближайшим числам. |

### ReturnValue

Число с указанным количеством знаков, ближайшее к **value**

## См. также

* Enum [MidpointRounding](../../midpointrounding/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Decimal::Round(const Decimal\&, MidpointRounding) method


Округляет указанное значение до ближайшего целого числа. Параметр определяет поведение функции, если указанное значение одинаково близко к двум ближайшим числам.

```cpp
static Decimal System::Decimal::Round(const Decimal &d, MidpointRounding mode=MidpointRounding::ToEven)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| d | const Decimal\& | Значение для округления |
| режим | MidpointRounding | Указывает, как выполнять округление, если **value** одинаково близко к двум ближайшим числам. |

### ReturnValue

**d** rounded to the nearest integral value

## См. также

* Enum [MidpointRounding](../../midpointrounding/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
