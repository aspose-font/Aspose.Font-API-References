---
title: "Метод System::CovariantCast"
linktitle: "CovariantCast"
second_title: "Aspose.Font для C++"
description: "Метод System::CovariantCast. Выполняет ковариантное приведение от некоторого объекта к ковариантному интерфейсу, который он реализует в C++."
type: docs
weight: 17700
url: /ru/cpp/system/covariantcast/
---
## System::CovariantCast method


Выполняет ковариантное приведение от некоторого объекта к ковариантному интерфейсу, который он реализует.

```cpp
template<class From,class To> auto System::CovariantCast(const From &from)
```


| Параметр | Описание |
| --- | --- |
| From | Тип интерфейса, из которого происходит приведение. |
| To | Тип интерфейса, к которому происходит приведение. |

| Параметр | Тип | Описание |
| --- | --- | --- |
| from | const From\& | [Object](../object/) который реализует интерфейс типа From, из которого происходит приведение. |

### ReturnValue

Прокси‑адаптер, который реализует интерфейс To и хранит внутри объект from.

## См. также

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
