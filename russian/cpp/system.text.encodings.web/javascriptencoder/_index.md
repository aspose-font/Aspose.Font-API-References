---
title: "Класс System::Text::Encodings::Web::JavaScriptEncoder"
linktitle: "JavaScriptEncoder"
second_title: "Aspose.Font для C++"
description: "Класс System::Text::Encodings::Web::JavaScriptEncoder. Представляет кодировщик текста JavaScript/JSON, используемый для экранирования символов, которые небезопасно вставлять напрямую в литерал строки JavaScript или JSON в C++."
type: docs
weight: 100
url: /ru/cpp/system.text.encodings.web/javascriptencoder/
---
## JavaScriptEncoder class


Представляет кодировщик текста JavaScript/JSON, используемый для экранирования символов, которые небезопасно вставлять напрямую в литерал строки JavaScript или JSON.

```cpp
class JavaScriptEncoder : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| [Encode](./encode/)(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t\&, int32_t\&, bool) | Экранирует входной диапазон UTF-16 в целевой диапазон UTF-16. |
| [EncodeUtf8](./encodeutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&, bool) | Экранирует входной диапазон UTF-8 в целевой диапазон UTF-8. |
| [FindFirstCharacterToEncode](./findfirstcharactertoencode/)(const char16_t *, int32_t) const | Находит индекс первого символа UTF-16, который необходимо экранировать. |
| [FindFirstCharacterToEncodeUtf8](./findfirstcharactertoencodeutf8/)(ReadOnlySpan\<uint8_t\>) const | Находит индекс первого байта UTF-8, который необходимо экранировать. |
| static [get_Default](./get_default/)() | Возвращает общий экземпляр кодировщика по умолчанию. |
| explicit [JavaScriptEncoder](./javascriptencoder/)(bool) | Создаёт кодировщик в режиме по умолчанию или в расслабленном режиме. |
## Примечания


Предоставляются два режима:* кодировщик по умолчанию экранирует все не-ASCII символы и символы, чувствительные к HTML, как \uXXXX;
* the relaxed encoder escapes only the characters that are mandatory for JSON ("\\", '"' and control characters) and passes everything else through.


## См. также

* Class [Object](../../system/object/)
* Namespace [System::Text::Encodings::Web](../)
* Library [Aspose.Font for C++](../../)
