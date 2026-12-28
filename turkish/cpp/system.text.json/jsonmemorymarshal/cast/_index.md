---
title: "System::Text::Json::JsonMemoryMarshal::Cast yöntemi"
linktitle: "Cast"
second_title: "Aspose.Font C++ için"
description: "System::Text::Json::JsonMemoryMarshal::Cast yöntemi. C++'ta bir birincil tip TFrom'ın salt okunur aralığını başka bir birincil tip TTo'ya dönüştürür."
type: docs
weight: 100
url: /tr/cpp/system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast method


Bir TFrom ilkel tipinin salt okunur span'ını başka bir TTo ilkel tipine dönüştürür.

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


| Parametre | Açıklama |
| --- | --- |
| TFrom | Aralığın kaynak tipi. |
| TTo | Aralığın hedef tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| span | const ReadOnlySpan\<TFrom\>\& | Dönüştürülecek aralık. |

### ReturnValue

Hedef tipin salt okunur aralığı.

## Ayrıca Bakınız

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
