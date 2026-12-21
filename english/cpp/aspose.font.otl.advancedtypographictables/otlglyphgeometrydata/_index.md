---
title: Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData class
linktitle: OtlGlyphGeometryData
second_title: Aspose.Font for C++
description: 'Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData class. Represents glyph''s geometry data in C++.'
type: docs
weight: 900
url: /cpp/aspose.font.otl.advancedtypographictables/otlglyphgeometrydata/
---
## OtlGlyphGeometryData class


Represents glyph's geometry data.

```cpp
class OtlGlyphGeometryData : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| [get_Width](./get_width/)() const | glyph's geometry width |
| [get_XAdvance](./get_xadvance/)() const | glyph's advance for x |
| [get_XOffset](./get_xoffset/)() const | glyph's x offset |
| [get_XPlacement](./get_xplacement/)() const | glyph's x position |
| [get_YAdvance](./get_yadvance/)() const | glyph's advance for y |
| [get_YOffset](./get_yoffset/)() const | glyph's y offset |
| [get_YPlacement](./get_yplacement/)() const | glyph's y position |
| [OtlGlyphGeometryData](./otlglyphgeometrydata/)() |  |
| [set_Width](./set_width/)(int32_t) | glyph's geometry width |
| [set_XAdvance](./set_xadvance/)(int32_t) | glyph's advance for x |
| [set_XOffset](./set_xoffset/)(int32_t) | glyph's x offset |
| [set_XPlacement](./set_xplacement/)(int32_t) | glyph's x position |
| [set_YAdvance](./set_yadvance/)(int32_t) | glyph's advance for y |
| [set_YOffset](./set_yoffset/)(int32_t) | glyph's y offset |
| [set_YPlacement](./set_yplacement/)(int32_t) | glyph's y position |
## Fields

| Field | Description |
| --- | --- |
| [OffsetsResolved](./offsetsresolved/) | Service flag. Needed to exclude multiple calculations of XOffset/YXOffset fields when executing special logic to calculate these offsets. |
| [OriginX](./originx/) | Service field. It doesn't present in OTL font data, but this value (x position) is used to calculate XOffset by special logic after all positioning lookups applied. Needed for calculation of coordinate for related mark glyph. |
| [OriginY](./originy/) | Service field. It doesn't present in OTL font data, but this value (y position) is used to calculate YOffset by special logic after all positioning lookups applied. Needed for calculation of coordinate for related mark glyph. |
## See Also

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
