---
title: "Klasse System::Text::Encodings::Web::JavaScriptEncoder"
linktitle: "JavaScriptEncoder"
second_title: "Aspose.Font für C++"
description: "Klasse System::Text::Encodings::Web::JavaScriptEncoder. Stellt einen JavaScript/JSON-Textencoder dar, der verwendet wird, um Zeichen zu escapen, die nicht sicher direkt in einem JavaScript- oder JSON-Stringliteral in C++ eingebettet werden können."
type: docs
weight: 100
url: /de/cpp/system.text.encodings.web/javascriptencoder/
---
## JavaScriptEncoder class


Stellt einen JavaScript/JSON-Textencoder dar, der verwendet wird, um Zeichen zu escapen, die nicht sicher direkt in ein JavaScript- oder JSON-String-Literal eingebettet werden können.

```cpp
class JavaScriptEncoder : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Encode](./encode/)(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t\&, int32_t\&, bool) | Wandelt einen UTF-16-Eingabebereich in einen UTF-16-Zielbereich um. |
| [EncodeUtf8](./encodeutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&, bool) | Wandelt einen UTF-8-Eingabebereich in einen UTF-8-Zielbereich um. |
| [FindFirstCharacterToEncode](./findfirstcharactertoencode/)(const char16_t *, int32_t) const | Findet den Index des ersten UTF-16-Zeichens, das escaped werden muss. |
| [FindFirstCharacterToEncodeUtf8](./findfirstcharactertoencodeutf8/)(ReadOnlySpan\<uint8_t\>) const | Findet den Index des ersten UTF-8-Bytes, das escaped werden muss. |
| static [get_Default](./get_default/)() | Gibt die gemeinsam genutzte Instanz des Standardencoders zurück. |
| explicit [JavaScriptEncoder](./javascriptencoder/)(bool) | Konstruiert einen Encoder im Standard- oder Entspannungsmodus. |
## Hinweise


Zwei Modi werden bereitgestellt:* Der Standard‑Encoder escaped alle Nicht‑ASCII‑Zeichen und HTML‑sensitiven Zeichen als \uXXXX;
* the relaxed encoder escapes only the characters that are mandatory for JSON ("\\", '"' and control characters) and passes everything else through.


## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Text::Encodings::Web](../)
* Library [Aspose.Font for C++](../../)
