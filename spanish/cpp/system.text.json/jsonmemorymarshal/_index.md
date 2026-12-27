---
title: "System::Text::Json::JsonMemoryMarshal clase"
linktitle: "JsonMemoryMarshal"
second_title: "Aspose.Font para C++"
description: "System::Text::Json::JsonMemoryMarshal clase. Ayudas de marshaling de byte-span usadas por la implementación del lector/escritor JSON en C++."
type: docs
weight: 1100
url: /es/cpp/system.text.json/jsonmemorymarshal/
---
## JsonMemoryMarshal class


Ayudas de marshaling de byte-span utilizadas por la implementación del lector/escritor JSON.

```cpp
class JsonMemoryMarshal
```

## Métodos

| Método | Descripción |
| --- | --- |
| static [Cast](./cast/)(const ReadOnlySpan\<TFrom\>\&) | Convierte un span de solo lectura de un tipo primitivo TFrom a otro tipo primitivo TTo. |
| static [Read](./read/)(const ReadOnlySpan\<uint8_t\>\&) | Lee un valor de tipo T desde el comienzo del span de bytes especificado. |
| static [Read](./read/)(const Span\<uint8_t\>\&) | Lee un valor de tipo T desde el comienzo del span de bytes especificado. |
| static [Write](./write/)(const Span\<uint8_t\>\&, T\&) | Escribe un valor de tipo T al comienzo del span de bytes especificado. |
## Ver también

* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
