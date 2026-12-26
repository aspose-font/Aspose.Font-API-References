---
title: "Метод System::SafeInvoke"
linktitle: "SafeInvoke"
second_title: "Aspose.Font для C++"
description: "Метод System::SafeInvoke. Реализация перевода оператора ''?.'' в C++."
type: docs
weight: 39000
url: /ru/cpp/system/safeinvoke/
---
## System::SafeInvoke method


Реализация перевода оператора '?.'.

```cpp
template<typename T0,typename T1> static auto System::SafeInvoke(T0 &&expr, T1 &&func)
```


| Параметр | Описание |
| --- | --- |
| T0 | Тип выражения. |
| T1 | Тип лямбда-выражения, инкапсулирующего выражение 'WhenTrue'. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| expr | T0\\&& | Значение выражения. |
| func | T1\\&& | Выражение 'WhenTrue', привязанное к функтору. |

### ReturnValue

Если значение expr не равно null, возвращает func, вызванный с этим значением в качестве первого аргумента, иначе возвращает null.

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
