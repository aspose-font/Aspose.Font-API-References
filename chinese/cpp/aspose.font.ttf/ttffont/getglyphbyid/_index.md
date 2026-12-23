---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphById 方法"
linktitle: "GetGlyphById"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphById 方法。根据字形 ID 返回字形。字形 ID 是字形的唯一编号，取决于字体类型。TTF 字体的字形 ID 可以是 (GlyphStringId) 类或 (GlyphUInt32Id) 类的实例。支持通过 Post 表映射使用名称（字符串）来寻址 TTF 字体的字形。若内部为 CFF 字体，则在 C++ 中使用 CFF 结构通过名称来寻址字形。"
type: docs
weight: 1800
url: /zh/cpp/aspose.font.ttf/ttffont/getglyphbyid/
---
## TtfFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


返回字形通过字形 ID。字形 ID 是字形的唯一编号，取决于字体类型。TTF [Font](../../../aspose.font/font/) 字形 ID 可以是 ([GlyphStringId](../)) 类或 ([GlyphUInt32Id](../)) 类的实例。支持通过 Post 表映射使用名称（字符串）来寻址 TTF 字体的字形。若内部为 CFF [Font](../../../aspose.font/font/)，则使用 CFF 结构通过名称来寻址字形。

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | 字形 id。 |

### ReturnValue

字形。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const System::String\&) method


通过字形名称返回字形。支持使用名称（字符串）对 TTF 字体进行字形寻址，方式为通过 Post 表映射。如果字体内部为 CFF [Font](../../../aspose.font/font/)，则使用 CFF 结构通过名称寻址字形。

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::String &glyphName)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| glyphName | const System::String\& | 字形字符串标识符。 |

### ReturnValue

字形。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const uint32_t\&) method


根据字形 ID 返回字形。

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const uint32_t &id)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | const uint32_t\& | 字形索引。 |

### ReturnValue

字形。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
