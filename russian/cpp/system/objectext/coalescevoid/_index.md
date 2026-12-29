---
title: "Метод System::ObjectExt::CoalesceVoid"
linktitle: "CoalesceVoid"
second_title: "Aspose.Font для C++"
description: "Метод System::ObjectExt::CoalesceVoid. Реализация оператора ''??'' на случай, когда правая часть возвращает void (например, бросает исключение) в C++."
type: docs
weight: 800
url: /ru/cpp/system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid method


Реализация оператора '??' в случае, когда правая часть возвращает void (например, бросает исключение).

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
```


| Параметр | Описание |
| --- | --- |
| T0 | Тип значения левой части. |
| T1 | Тип лямбда‑выражения, инкапсулирующего выражение правой части. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | T0 | Значение левой части. |
| func | T1 | Выражение правой части. |

### ReturnValue

Выполняет func, когда значение равно nullptr, и возвращает значение.

## См. также

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
