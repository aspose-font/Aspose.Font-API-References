---
title: "System::Buffers::Text::Base64 فئة"
linktitle: "Base64"
second_title: "Aspose.Font لـ C++"
description: "System::Buffers::Text::Base64 فئة. يوفر طرقًا لتحويل البيانات الثنائية إلى نص مشفر بـ UTF-8 بصيغة base-64 في C++."
type: docs
weight: 100
url: /ar/cpp/system.buffers.text/base64/
---
## Base64 class


يوفر طرقًا لتحويل البيانات الثنائية إلى نص مشفر بـ UTF-8 بصيغة base-64 والعكس.

```cpp
class Base64
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [DecodeFromUtf8](./decodefromutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | يفك تشفير النص المشفر بـ UTF-8 بصيغة base-64 إلى مقطع من البايتات. |
| static [DecodeFromUtf8InPlace](./decodefromutf8inplace/)(Span\<uint8_t\>, int32_t\&) | يفك تشفير النص المشفر بـ UTF-8 بصيغة base-64 في الموقع. |
| static [EncodeToUtf8](./encodetoutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | يقوم بترميز مقطع البايتات إلى نص مشفر بـ UTF-8 بصيغة base-64. |
| static [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(int32_t) | يحصل على الحد الأقصى لعدد البايتات الناتجة عن فك تشفير العدد المحدد من بايتات UTF-8 base-64. |
| static [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(int32_t) | يحصل على الحد الأقصى لعدد بايتات UTF-8 الناتجة عن ترميز العدد المحدد من البايتات. |
## انظر أيضًا

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Font for C++](../../)
