---
title: "System::CovariantCast metod"
linktitle: "CovariantCast"
second_title: "Aspose.Font för C++"
description: "System::CovariantCast metod. Utför kovariant kast från ett objekt till ett kovariant gränssnitt som det implementerar i C++."
type: docs
weight: 17700
url: /sv/cpp/system/covariantcast/
---
## System::CovariantCast method


Utför kovariant kast från ett objekt till ett kovariant gränssnitt som det implementerar.

```cpp
template<class From,class To> auto System::CovariantCast(const From &from)
```


| Parameter | Beskrivning |
| --- | --- |
| From | Typ av gränssnitt att kasta från. |
| Till | Typ av gränssnitt att kasta till. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| from | const From\& | [Object](../object/) som implementerar gränssnitt av typen From att kasta från. |

### ReturnValue

Proxy-adapter som implementerar To-gränssnittet och lagrar från-objektet internt

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
