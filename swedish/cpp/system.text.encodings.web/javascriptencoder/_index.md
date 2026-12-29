---
title: "System::Text::Encodings::Web::JavaScriptEncoder-klass"
linktitle: "JavaScriptEncoder"
second_title: "Aspose.Font för C++"
description: "System::Text::Encodings::Web::JavaScriptEncoder-klass. Representerar en JavaScript/JSON-textkodare som används för att escapa tecken som inte är säkra att bädda in direkt i en JavaScript- eller JSON-strängliteral i C++."
type: docs
weight: 100
url: /sv/cpp/system.text.encodings.web/javascriptencoder/
---
## JavaScriptEncoder class


Representerar en JavaScript/JSON-textkodare som används för att fly från tecken som inte är säkra att bädda in direkt i en JavaScript- eller JSON-strängliteral.

```cpp
class JavaScriptEncoder : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Encode](./encode/)(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t\&, int32_t\&, bool) | Escapar en UTF-16-indataintervall till ett UTF-16-utdataintervall. |
| [EncodeUtf8](./encodeutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&, bool) | Escapar en UTF-8-indataintervall till ett UTF-8-utdataintervall. |
| [FindFirstCharacterToEncode](./findfirstcharactertoencode/)(const char16_t *, int32_t) const | Hittar indexet för det första UTF-16-tecknet som måste escapas. |
| [FindFirstCharacterToEncodeUtf8](./findfirstcharactertoencodeutf8/)(ReadOnlySpan\<uint8_t\>) const | Hittar indexet för den första UTF-8-byte som måste escapas. |
| static [get_Default](./get_default/)() | Returnerar den delade instansen av standardkodaren. |
| explicit [JavaScriptEncoder](./javascriptencoder/)(bool) | Skapar en kodare i standard- eller avslappnat läge. |
## Anmärkningar


Två lägen tillhandahålls:* standardkodaren escapar alla icke-ASCII-tecken och HTML-känsliga tecken som \uXXXX;
* the relaxed encoder escapes only the characters that are mandatory for JSON ("\\", '"' and control characters) and passes everything else through.


## Se även

* Class [Object](../../system/object/)
* Namespace [System::Text::Encodings::Web](../)
* Library [Aspose.Font for C++](../../)
