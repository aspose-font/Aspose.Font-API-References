---
title: "Methode System::Text::Json::JsonMemoryMarshal::Cast"
linktitle: "Cast"
second_title: "Aspose.Font für C++"
description: "Methode System::Text::Json::JsonMemoryMarshal::Cast. Wandelt einen schreibgeschützten Span eines primitiven Typs TFrom in einen anderen primitiven Typ TTo in C++ um."
type: docs
weight: 100
url: /de/cpp/system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast method


Wandelt einen schreibgeschützten Span eines primitiven Typs TFrom in einen anderen primitiven Typ TTo um.

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


| Parameter | Beschreibung |
| --- | --- |
| TFrom | Der Quelltyp des Span. |
| TTo | Der Zieltyp des Span. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| span | const ReadOnlySpan\<TFrom\>\& | Der zu castende Span. |

### ReturnValue

Ein schreibgeschützter Span des Zieltyps.

## Siehe auch

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
