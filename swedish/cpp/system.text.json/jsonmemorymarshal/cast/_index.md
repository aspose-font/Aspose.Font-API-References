---
title: "System::Text::Json::JsonMemoryMarshal::Cast metod"
linktitle: "Cast"
second_title: "Aspose.Font för C++"
description: "System::Text::Json::JsonMemoryMarshal::Cast metod. Kastar ett skrivskyddat span av en primitiv typ TFrom till en annan primitiv typ TTo i C++."
type: docs
weight: 100
url: /sv/cpp/system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast method


Kastar ett skrivskyddat spann av en primitiv typ TFrom till en annan primitiv typ TTo.

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


| Parameter | Beskrivning |
| --- | --- |
| TFrom | Källtypen för spanet. |
| TTo | Måltypen för spanet. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| span | const ReadOnlySpan\<TFrom\>\& | Span att kasta. |

### ReturnValue

Ett skrivskyddat span av måltypen.

## Se även

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
