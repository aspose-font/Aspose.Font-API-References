---
title: "IMorseEncoder.Encode"
second_title: "مرجع API لـ Aspose.Font لـ .NET"
description: "طريقة IMorseEncoder. تشفر النص بشيفرة مورس"
type: docs
weight: 10
url: /ar/net/aspose.font.textutils/imorseencoder/encode/
---
## Encode(string, MorseAlphabets, char, char) {#encode}

يقوم بترميز النص باستخدام شفرة مورس.

```csharp
public string Encode(string text, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| text | سلسلة | نص لتشفيره بشيفرة مورس |
| أبجدية | MorseAlphabets | أبجدية شيفرة مورس |
| inputSeparator | Char | رمز يُستخدم لفصل الكلمات في نص الإدخال |
| outputSeparator | Char | رمز يُستخدم لفصل الكلمات في النص المشفر |

### قيمة الإرجاع

نص مشفر، أي "... --- ..." للنص الإدخالي "SOS"

### انظر أيضًا

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, char, char) {#encode_1}

يشفر النص بشفرة مورس. يتم استخدام التحليل الاستدلالي لحساب أبجدية النص المدخل. يتم اختيار الأبجدية بناءً على الكلمة الأولى.

```csharp
public string Encode(string text, char inputSeparator = ' ', char outputSeparator = '/')
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| text | سلسلة | نص لتشفيره بشيفرة مورس |
| inputSeparator | Char | رمز يُستخدم لفصل الكلمات في نص الإدخال |
| outputSeparator | Char | رمز يُستخدم لفصل الكلمات في النص المشفر |

### قيمة الإرجاع

نص مشفر، أي "... --- ..." للنص الإدخالي "SOS"

### انظر أيضًا

* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


