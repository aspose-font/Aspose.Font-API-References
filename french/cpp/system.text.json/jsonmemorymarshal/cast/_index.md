---
title: "System::Text::Json::JsonMemoryMarshal::Cast méthode"
linktitle: "Cast"
second_title: "Aspose.Font pour C++"
description: "System::Text::Json::JsonMemoryMarshal::Cast méthode. Convertit un span en lecture seule d'un type primitif TFrom en un autre type primitif TTo en C++."
type: docs
weight: 100
url: /fr/cpp/system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast method


Convertit un span en lecture seule d'un type primitif TFrom en un autre type primitif TTo.

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


| Paramètre | Description |
| --- | --- |
| TFrom | Le type source du span. |
| TTo | Le type cible du span. |

| Paramètre | Type | Description |
| --- | --- | --- |
| span | const ReadOnlySpan\<TFrom\>\& | Le span à convertir. |

### ReturnValue

Un span en lecture seule du type cible.

## Voir aussi

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
