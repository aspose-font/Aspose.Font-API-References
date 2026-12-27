---
title: "Clase System::Text::Encodings::Web::JavaScriptEncoder"
linktitle: "JavaScriptEncoder"
second_title: "Aspose.Font para C++"
description: "Clase System::Text::Encodings::Web::JavaScriptEncoder. Representa un codificador de texto JavaScript/JSON utilizado para escapar caracteres que no son seguros para incrustar directamente en un literal de cadena JavaScript o JSON en C++."
type: docs
weight: 100
url: /es/cpp/system.text.encodings.web/javascriptencoder/
---
## JavaScriptEncoder class


Representa un codificador de texto JavaScript/JSON utilizado para escapar caracteres que no son seguros de incrustar directamente en un literal de cadena JavaScript o JSON.

```cpp
class JavaScriptEncoder : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| [Encode](./encode/)(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t\&, int32_t\&, bool) | Escapa un segmento de entrada UTF-16 a un segmento de destino UTF-16. |
| [EncodeUtf8](./encodeutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&, bool) | Escapa un segmento de entrada UTF-8 a un segmento de destino UTF-8. |
| [FindFirstCharacterToEncode](./findfirstcharactertoencode/)(const char16_t *, int32_t) const | Encuentra el índice del primer carácter UTF-16 que necesita ser escapado. |
| [FindFirstCharacterToEncodeUtf8](./findfirstcharactertoencodeutf8/)(ReadOnlySpan\<uint8_t\>) const | Encuentra el índice del primer byte UTF-8 que necesita ser escapado. |
| static [get_Default](./get_default/)() | Devuelve la instancia compartida del codificador predeterminado. |
| explicit [JavaScriptEncoder](./javascriptencoder/)(bool) | Construye un codificador en modo predeterminado o relajado. |
## Observaciones


Se proporcionan dos modos:* el codificador predeterminado escapa todos los caracteres no ASCII y los caracteres sensibles a HTML como \uXXXX;
* the relaxed encoder escapes only the characters that are mandatory for JSON ("\\", '"' and control characters) and passes everything else through.


## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Text::Encodings::Web](../)
* Library [Aspose.Font for C++](../../)
