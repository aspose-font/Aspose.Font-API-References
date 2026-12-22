---
title: "فئة Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence"
linktitle: "IOtlGlyphSequence"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence. يعلن عن مجموعة من الرموز التي يجب معالجتها ككتلة واحدة أثناء تشكيل النص لخطوط OTL في C++."
type: docs
weight: 400
url: /ar/cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


يعلن عن مجموعة من glyphs التي يجب معالجتها ككتلة واحدة أثناء تشكيل النص لخطوط OTL.

```cpp
class IOtlGlyphSequence : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | عدد جميع الرموز. |
| virtual [get_Glyphs](./get_glyphs/)() | يحصل على مجموعة جميع الرموز. |
| virtual [idx_get](./idx_get/)(int32_t) | يحصل على [OtlContextGlyphData](../otlcontextglyphdata/) في الفهرس المحدد. |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | يضبط [OtlContextGlyphData](../otlcontextglyphdata/) في الفهرس المحدد. |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | يدرج مجموعة من العناصر من نوع [OtlContextGlyphData](../otlcontextglyphdata/) في الفهرس المحدد. |
| virtual [RemoveAt](./removeat/)(int32_t) | يزيل الرمز في الفهرس المحدد. |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | يحدّث بيانات سياق الرمز في الفهرس المحدد. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
