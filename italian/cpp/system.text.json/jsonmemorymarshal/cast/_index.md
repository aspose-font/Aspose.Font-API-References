---
title: "System::Text::Json::JsonMemoryMarshal::Cast metodo"
linktitle: "Cast"
second_title: "Aspose.Font per C++"
description: "System::Text::Json::JsonMemoryMarshal::Cast metodo. Converte un span di sola lettura di un tipo primitivo TFrom in un altro tipo primitivo TTo in C++."
type: docs
weight: 100
url: /it/cpp/system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast method


Esegue il cast di uno span di sola lettura di un tipo primitivo TFrom a un altro tipo primitivo TTo.

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


| Parametro | Descrizione |
| --- | --- |
| TFrom | Il tipo di origine dello span. |
| TTo | Il tipo di destinazione dello span. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| span | const ReadOnlySpan\<TFrom\>\& | Lo span da convertire. |

### ReturnValue

Un span di sola lettura del tipo di destinazione.

## Vedi anche

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
