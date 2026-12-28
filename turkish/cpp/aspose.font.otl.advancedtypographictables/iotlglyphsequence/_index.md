---
title: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class"
linktitle: "IOtlGlyphSequence"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class. C++'da OTL yazı tipleri için metin şekillendirilirken tek bir blok olarak işlenecek glif kümesini bildirir."
type: docs
weight: 400
url: /tr/cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


OTL yazı tipleri için metin şekillendirilirken tek blok olarak işlenecek glif kümesini bildirir.

```cpp
class IOtlGlyphSequence : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | Tüm glyph'ların sayısı. |
| virtual [get_Glyphs](./get_glyphs/)() | Tüm glyph'ların koleksiyonunu alır. |
| virtual [idx_get](./idx_get/)(int32_t) | Belirtilen indekste [OtlContextGlyphData](../otlcontextglyphdata/) alır. |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Belirtilen indeksteki [OtlContextGlyphData](../otlcontextglyphdata/) ayarlar. |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | Belirtilen indekste [OtlContextGlyphData](../otlcontextglyphdata/) tipinde öğeler koleksiyonunu ekler. |
| virtual [RemoveAt](./removeat/)(int32_t) | Belirtilen indeksteki glifi kaldırır. |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Belirtilen indeksteki glif bağlamı verilerini günceller. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
