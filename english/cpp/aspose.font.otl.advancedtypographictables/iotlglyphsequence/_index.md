---
title: Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class
linktitle: IOtlGlyphSequence
second_title: Aspose.Font for C++
description: 'Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class. Declares set of glyphs that shall be handled as single block while shaping text for OTL fonts in C++.'
type: docs
weight: 400
url: /cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


Declares set of glyphs that shall be handled as single block while shaping text for OTL fonts.

```cpp
class IOtlGlyphSequence : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | Count of all glyphs. |
| virtual [get_Glyphs](./get_glyphs/)() | Gets collection of all glyphs. |
| virtual [idx_get](./idx_get/)(int32_t) | Gets the [OtlContextGlyphData](../otlcontextglyphdata/) at the specified index. |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Sets the [OtlContextGlyphData](../otlcontextglyphdata/) at the specified index. |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | Inserts collection of elements of [OtlContextGlyphData](../otlcontextglyphdata/) type at the specified index. |
| virtual [RemoveAt](./removeat/)(int32_t) | Removes glyph at specified index. |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Updates glyph context data at specified index. |
## See Also

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
