---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById 方法"
linktitle: "GetGlyphComponentsById"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById 方法。根据提供的字形标识符获取字形，并将该字形的组成字形标识符填充到提供的列表中。字形 id 是字形的唯一编号，取决于字体类型。TTF 字体的字形 id 可以是 (GlyphStringId) 类或 (GlyphUInt32Id) 类的实例。支持通过 Post 表映射使用名称（字符串）来寻址 TTF 字体的字形。若字体为 CFF，则在 C++ 中使用 CFF 结构通过名称寻址字形。"
type: docs
weight: 1900
url: /zh/cpp/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## TtfFont::GetGlyphComponentsById(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


获取提供的字形标识符对应的字形，并将该字形的组成字形标识符填充到提供的列表中。字形 id 是字形的唯一编号，取决于字体类型。TTF [Font](../../../aspose.font/font/) 字形 id 可以是 ([GlyphStringId](../)) 类或 ([GlyphUInt32Id](../)) 类的实例。支持通过 Post 表映射使用名称（字符串）来寻址 TTF 字体。若字体为 CFF [Font](../../../aspose.font/font/)，则使用 CFF 结构通过名称寻址字形。

```cpp
virtual void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::SharedPtr<Glyphs::GlyphId> &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | 字形 id。 |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | 要填充的字形标识符列表。 |
## 备注


应传递空集合 componentsToPopulate，以便其中包含字形组件 ID 列表。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


获取传入的字形名称对应的字形，并用该字形的组成部分填充传入的字形标识符列表。

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::String &glyphName, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| glyphName | const System::String\& | 字形名称。 |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | 要填充的字形标识符列表。 |
## 备注


应传递空集合 componentsToPopulate，以便其中包含字形组件 ID 列表。

## 另请参阅

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


获取传入的字形索引对应的字形，并用该字形的组成部分填充传入的字形标识符列表。

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const uint32_t &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | const uint32_t\& | 字形索引。 |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | 要填充的字形标识符列表。 |
## 备注


应传递空集合 componentsToPopulate，以便其中包含字形组件 ID 列表。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
