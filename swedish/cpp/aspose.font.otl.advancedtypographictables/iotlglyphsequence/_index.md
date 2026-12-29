---
title: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class"
linktitle: "IOtlGlyphSequence"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class. Deklarerar en uppsättning glyphs som ska hanteras som ett enda block vid formning av text för OTL‑fonter i C++."
type: docs
weight: 400
url: /sv/cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


Deklarerar en uppsättning av glyfer som ska hanteras som ett enda block under formning av text för OTL‑teckensnitt.

```cpp
class IOtlGlyphSequence : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | Antal av alla glyphs. |
| virtual [get_Glyphs](./get_glyphs/)() | Hämtar samling av alla glyphs. |
| virtual [idx_get](./idx_get/)(int32_t) | Hämtar [OtlContextGlyphData](../otlcontextglyphdata/) på det angivna indexet. |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Ställer in [OtlContextGlyphData](../otlcontextglyphdata/) på det angivna indexet. |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | Infogar en samling element av typen [OtlContextGlyphData](../otlcontextglyphdata/) på det angivna indexet. |
| virtual [RemoveAt](./removeat/)(int32_t) | Tar bort glyph på angivet index. |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Uppdaterar glyph‑kontextdata på angivet index. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
