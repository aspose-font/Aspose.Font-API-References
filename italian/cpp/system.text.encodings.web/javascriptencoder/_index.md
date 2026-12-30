---
title: "System::Text::Encodings::Web::JavaScriptEncoder classe"
linktitle: "JavaScriptEncoder"
second_title: "Aspose.Font per C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder classe. Rappresenta un codificatore di testo JavaScript/JSON utilizzato per eseguire l'escape dei caratteri che non sono sicuri da inserire direttamente in un literal di stringa JavaScript o JSON in C++."
type: docs
weight: 100
url: /it/cpp/system.text.encodings.web/javascriptencoder/
---
## JavaScriptEncoder class


Rappresenta un codificatore di testo JavaScript/JSON utilizzato per eseguire l'escape dei caratteri che non sono sicuri da inserire direttamente in un literal di stringa JavaScript o JSON.

```cpp
class JavaScriptEncoder : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Encode](./encode/)(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t\&, int32_t\&, bool) | Esegue l'escape di un intervallo di input UTF-16 in un intervallo di destinazione UTF-16. |
| [EncodeUtf8](./encodeutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&, bool) | Esegue l'escape di un intervallo di input UTF-8 in un intervallo di destinazione UTF-8. |
| [FindFirstCharacterToEncode](./findfirstcharactertoencode/)(const char16_t *, int32_t) const | Trova l'indice del primo carattere UTF-16 che deve essere escapato. |
| [FindFirstCharacterToEncodeUtf8](./findfirstcharactertoencodeutf8/)(ReadOnlySpan\<uint8_t\>) const | Trova l'indice del primo byte UTF-8 che deve essere escapato. |
| static [get_Default](./get_default/)() | Restituisce l'istanza condivisa del codificatore predefinito. |
| explicit [JavaScriptEncoder](./javascriptencoder/)(bool) | Costruisce un codificatore nella modalità predefinita o rilassata. |
## Osservazioni


Sono forniti due modalità:* il codificatore predefinito esegue l'escape di tutti i caratteri non ASCII e dei caratteri sensibili all'HTML come \uXXXX;
* the relaxed encoder escapes only the characters that are mandatory for JSON ("\\", '"' and control characters) and passes everything else through.


## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Text::Encodings::Web](../)
* Library [Aspose.Font for C++](../../)
