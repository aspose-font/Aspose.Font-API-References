---
title: "الفئة System::Text::Encodings::Web::JavaScriptEncoder"
linktitle: "JavaScriptEncoder"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::Text::Encodings::Web::JavaScriptEncoder. تمثل مشفر نص JavaScript/JSON يُستخدم للهروب من الأحرف التي لا تكون آمنة للتضمين مباشرةً في نص JavaScript أو JSON في C++."
type: docs
weight: 100
url: /ar/cpp/system.text.encodings.web/javascriptencoder/
---
## JavaScriptEncoder class


يمثل مشفر نص JavaScript/JSON يُستخدم للهروب من الأحرف غير الآمنة لتضمينها مباشرةً في سلسلة نصية من JavaScript أو JSON.

```cpp
class JavaScriptEncoder : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Encode](./encode/)(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t\&, int32_t\&, bool) | يهرب نطاق إدخال UTF-16 إلى نطاق هدف UTF-16. |
| [EncodeUtf8](./encodeutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&, bool) | يهرب نطاق إدخال UTF-8 إلى نطاق هدف UTF-8. |
| [FindFirstCharacterToEncode](./findfirstcharactertoencode/)(const char16_t *, int32_t) const | يبحث عن فهرس أول حرف UTF-16 يحتاج إلى الهروب. |
| [FindFirstCharacterToEncodeUtf8](./findfirstcharactertoencodeutf8/)(ReadOnlySpan\<uint8_t\>) const | يبحث عن فهرس أول بايت UTF-8 يحتاج إلى الهروب. |
| static [get_Default](./get_default/)() | يعيد النسخة المشتركة من المشفر الافتراضي. |
| explicit [JavaScriptEncoder](./javascriptencoder/)(bool) | ينشئ مشفرًا في الوضع الافتراضي أو الوضع المسترخي. |
## ملاحظات


توفر وضعان:* المشفر الافتراضي يهرب جميع الأحرف غير ASCII والأحرف الحساسة لـ HTML كـ \uXXXX;
* the relaxed encoder escapes only the characters that are mandatory for JSON ("\\", '"' and control characters) and passes everything else through.


## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Text::Encodings::Web](../)
* Library [Aspose.Font for C++](../../)
