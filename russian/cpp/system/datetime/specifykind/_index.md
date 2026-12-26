---
title: "System::DateTime::SpecifyKind метод"
linktitle: "SpecifyKind"
second_title: "Aspose.Font для C++"
description: "System::DateTime::SpecifyKind метод. Создаёт новый объект DateTime, который представляет то же количество тиков, что и указанный объект DateTime, и представляет локальное время, время UTC или ни то ни другое в соответствии с аргументом kind в C++."
type: docs
weight: 6800
url: /ru/cpp/system/datetime/specifykind/
---
## DateTime::SpecifyKind method


Создаёт новый объект [DateTime](../), который представляет то же количество тиков, что и указанный объект [DateTime](../), и представляет локальное время, время UTC или ни то ни другое в соответствии с аргументом **kind**.

```cpp
static DateTime System::DateTime::SpecifyKind(DateTime value, DateTimeKind kind)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| value | DateTime | Объект [DateTime](../), из которого копировать количество тиков |
| тип | DateTimeKind | Указывает, должен ли новый объект представлять локальное время, время UTC или ни то ни другое. |

### ReturnValue

Новый объект [DateTime](../), который представляет то же количество тиков, что и **value**, и значение [DateTimeKind](../../datetimekind/), указанное в **kind**.

## См. также

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
