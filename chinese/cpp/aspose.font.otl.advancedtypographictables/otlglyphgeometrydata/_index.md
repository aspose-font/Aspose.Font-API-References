---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData 类"
linktitle: "OtlGlyphGeometryData"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData 类。表示字形的几何数据（C++ 中）。"
type: docs
weight: 900
url: /zh/cpp/aspose.font.otl.advancedtypographictables/otlglyphgeometrydata/
---
## OtlGlyphGeometryData class


表示字形的几何数据。

```cpp
class OtlGlyphGeometryData : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_Width](./get_width/)() const | 字形的几何宽度 |
| [get_XAdvance](./get_xadvance/)() const | 字形的 x 方向前进量 |
| [get_XOffset](./get_xoffset/)() const | 字形的 x 偏移 |
| [get_XPlacement](./get_xplacement/)() const | 字形的 x 位置 |
| [get_YAdvance](./get_yadvance/)() const | 字形的 y 方向前进量 |
| [get_YOffset](./get_yoffset/)() const | 字形的 y 偏移 |
| [get_YPlacement](./get_yplacement/)() const | 字形的 y 位置 |
| [OtlGlyphGeometryData](./otlglyphgeometrydata/)() |  |
| [set_Width](./set_width/)(int32_t) | 字形的几何宽度 |
| [set_XAdvance](./set_xadvance/)(int32_t) | 字形的 x 方向前进量 |
| [set_XOffset](./set_xoffset/)(int32_t) | 字形的 x 偏移 |
| [set_XPlacement](./set_xplacement/)(int32_t) | 字形的 x 位置 |
| [set_YAdvance](./set_yadvance/)(int32_t) | 字形的 y 方向前进量 |
| [set_YOffset](./set_yoffset/)(int32_t) | 字形的 y 偏移 |
| [set_YPlacement](./set_yplacement/)(int32_t) | 字形的 y 位置 |
## 字段

| 字段 | 描述 |
| --- | --- |
| [OffsetsResolved](./offsetsresolved/) | 服务标志。需要在执行计算这些偏移的特殊逻辑时排除对 XOffset/YXOffset 字段的多次计算。 |
| [OriginX](./originx/) | 服务字段。它在 OTL 字体数据中不存在，但此值（x 位置）用于在应用所有定位查找后通过特殊逻辑计算 XOffset。用于计算相关标记字形的坐标。 |
| [OriginY](./originy/) | 服务字段。它在 OTL 字体数据中不存在，但此值（y 位置）用于在应用所有定位查找后通过特殊逻辑计算 YOffset。用于计算相关标记字形的坐标。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
