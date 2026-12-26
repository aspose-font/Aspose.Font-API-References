---
title: "Метод System::ObjectExt::CoalesceAssign"
linktitle: "CoalesceAssign"
second_title: "Aspose.Font для C++"
description: "Метод System::ObjectExt::CoalesceAssign. Реализация перевода оператора ''??='' в C++."
type: docs
weight: 600
url: /ru/cpp/system/objectext/coalesceassign/
---
## ObjectExt::CoalesceAssign method


Реализация трансляции оператора '??='.

```cpp
template<typename T0,typename T1> static T0 & System::ObjectExt::CoalesceAssign(T0 &value, T1 func)
```


| Параметр | Описание |
| --- | --- |
| T0 | Тип значения левой части. |
| T1 | Тип лямбда‑выражения, инкапсулирующего выражение правой части. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | T0\& | Значение левой части. |
| func | T1 | Выражение правой части. |

### ReturnValue

Если значение LHS не равно null, возвращает LHS, иначе вычисляет выражение RHS и возвращает результат.

## См. также

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
