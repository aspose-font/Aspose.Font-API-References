---
title: "System::Text::Encodings::Web::JavaScriptEncoder sınıfı"
linktitle: "JavaScriptEncoder"
second_title: "Aspose.Font C++ için"
description: "System::Text::Encodings::Web::JavaScriptEncoder sınıfı. C++'ta doğrudan bir JavaScript veya JSON dize sabitine gömülmesi güvenli olmayan karakterleri kaçırmak için kullanılan bir JavaScript/JSON metin kodlayıcısını temsil eder."
type: docs
weight: 100
url: /tr/cpp/system.text.encodings.web/javascriptencoder/
---
## JavaScriptEncoder class


JavaScript/JSON metin kodlayıcısını temsil eder; bu kodlayıcı, JavaScript veya JSON dizesi literaline doğrudan yerleştirildiğinde güvenli olmayan karakterleri kaçırmak için kullanılır.

```cpp
class JavaScriptEncoder : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Encode](./encode/)(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t\&, int32_t\&, bool) | Bir UTF-16 giriş aralığını UTF-16 hedef aralığına kaçırır. |
| [EncodeUtf8](./encodeutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&, bool) | Bir UTF-8 giriş aralığını UTF-8 hedef aralığına kaçırır. |
| [FindFirstCharacterToEncode](./findfirstcharactertoencode/)(const char16_t *, int32_t) const | Kaçırılması gereken ilk UTF-16 karakterinin dizinini bulur. |
| [FindFirstCharacterToEncodeUtf8](./findfirstcharactertoencodeutf8/)(ReadOnlySpan\<uint8_t\>) const | Kaçırılması gereken ilk UTF-8 baytının dizinini bulur. |
| static [get_Default](./get_default/)() | Varsayılan kodlayıcının paylaşılan örneğini döndürür. |
| explicit [JavaScriptEncoder](./javascriptencoder/)(bool) | Kodlayıcıyı varsayılan veya gevşek modda oluşturur. |
## Açıklamalar


İki mod sağlanır:* varsayılan kodlayıcı, tüm ASCII dışı karakterleri ve HTML duyarlı karakterleri \uXXXX olarak kaçırır;
* the relaxed encoder escapes only the characters that are mandatory for JSON ("\\", '"' and control characters) and passes everything else through.


## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Text::Encodings::Web](../)
* Library [Aspose.Font for C++](../../)
