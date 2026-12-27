---
title: "System::Buffers::Text::Base64 class"
linktitle: "Base64"
second_title: "Aspose.Font para C++"
description: "System::Buffers::Text::Base64 class. Proporciona métodos para convertir entre datos binarios y texto codificado en UTF-8 en formato base-64 en C++."
type: docs
weight: 100
url: /es/cpp/system.buffers.text/base64/
---
## Base64 class


Proporciona métodos para convertir entre datos binarios y texto codificado en UTF-8 en formato base-64.

```cpp
class Base64
```

## Métodos

| Método | Descripción |
| --- | --- |
| static [DecodeFromUtf8](./decodefromutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Decodifica texto base-64 codificado en UTF-8 en un span de bytes. |
| static [DecodeFromUtf8InPlace](./decodefromutf8inplace/)(Span\<uint8_t\>, int32_t\&) | Decodifica texto base-64 codificado en UTF-8 en el mismo lugar. |
| static [EncodeToUtf8](./encodetoutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Codifica el span de bytes en texto base-64 codificado en UTF-8. |
| static [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(int32_t) | Obtiene el número máximo de bytes producido al decodificar la cantidad especificada de bytes base-64 en UTF-8. |
| static [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(int32_t) | Obtiene el número máximo de bytes UTF-8 producido al codificar la cantidad especificada de bytes. |
## Ver también

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Font for C++](../../)
