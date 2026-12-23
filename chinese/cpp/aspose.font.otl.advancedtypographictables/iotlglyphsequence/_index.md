---
title: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence 类"
linktitle: "IOtlGlyphSequence"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence 类。声明在 C++ 中为 OTL 字体排版时应作为单个块处理的一组字形。"
type: docs
weight: 400
url: /zh/cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


声明在 OTL 字体排版时应作为单块处理的一组字形。

```cpp
class IOtlGlyphSequence : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | 所有字形的计数。 |
| virtual [get_Glyphs](./get_glyphs/)() | 获取所有字形的集合。 |
| virtual [idx_get](./idx_get/)(int32_t) | 获取指定索引处的 [OtlContextGlyphData](../otlcontextglyphdata/)。 |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | 设置指定索引处的 [OtlContextGlyphData](../otlcontextglyphdata/)。 |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | 在指定索引处插入一组 [OtlContextGlyphData](../otlcontextglyphdata/) 类型的元素。 |
| virtual [RemoveAt](./removeat/)(int32_t) | 移除指定索引处的字形。 |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | 更新指定索引处的字形上下文数据。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
