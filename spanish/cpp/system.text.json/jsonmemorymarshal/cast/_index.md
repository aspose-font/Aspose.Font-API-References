---
title: "System::Text::Json::JsonMemoryMarshal::Cast método"
linktitle: "Cast"
second_title: "Aspose.Font para C++"
description: "System::Text::Json::JsonMemoryMarshal::Cast método. Convierte un span de solo lectura de un tipo primitivo TFrom a otro tipo primitivo TTo en C++."
type: docs
weight: 100
url: /es/cpp/system.text.json/jsonmemorymarshal/cast/
---
## JsonMemoryMarshal::Cast method


Convierte un span de solo lectura de un tipo primitivo TFrom a otro tipo primitivo TTo.

```cpp
template<typename TFrom,typename TTo> static ReadOnlySpan<TTo> System::Text::Json::JsonMemoryMarshal::Cast(const ReadOnlySpan<TFrom> &span)
```


| Parámetro | Descripción |
| --- | --- |
| TFrom | El tipo de origen del span. |
| TTo | El tipo de destino del span. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| span | const ReadOnlySpan\<TFrom\>\& | El span a convertir. |

### ReturnValue

Un span de solo lectura del tipo objetivo.

## Ver también

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JsonMemoryMarshal](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
