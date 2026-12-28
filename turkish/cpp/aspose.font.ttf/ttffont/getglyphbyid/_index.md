---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphById metodu"
linktitle: "GetGlyphById"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphById metodu. Glifi glyph kimliğiyle döndürür. Glyph kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. TTF Font glyph kimliği (GlyphStringId) sınıfının ya da (GlyphUInt32Id) sınıfının bir örneği olabilir. Ad (string) glyph adreslemesi, TTF Font'lar için Post tablo eşlemesi aracılığıyla desteklenir. CFF Font içinde ise, CFF yapıları glifleri isimle adreslemek için kullanılır C++'da."
type: docs
weight: 1800
url: /tr/cpp/aspose.font.ttf/ttffont/getglyphbyid/
---
## TtfFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Glifi glyph kimliğiyle döndürür. Glyph kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. TTF [Font](../../../aspose.font/font/) glyph kimliği ([GlyphStringId](../)) sınıfının ya da ([GlyphUInt32Id](../)) sınıfının bir örneği olabilir. Ad (string) glyph adreslemesi, TTF Font'lar için Post tablo eşlemesi aracılığıyla desteklenir. CFF [Font](../../../aspose.font/font/) içinde ise, CFF yapıları glifleri isimle adreslemek için kullanılır.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kimlik | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph kimliği. |

### ReturnValue

Glif.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const System::String\&) method


Glifi glyph adıyla döndürür. Ad (string) glyph adreslemesi, TTF fontları için Post tablo eşlemesi aracılığıyla desteklenir. CFF [Font](../../../aspose.font/font/) içinde ise, CFF yapıları glifleri isimle adreslemek için kullanılır.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::String &glyphName)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphName | const System::String\& | Glyph dize tanımlayıcısı. |

### ReturnValue

Glif.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const uint32_t\&) method


Glif kimliğiyle glifi döndürür.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const uint32_t &id)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kimlik | const uint32_t\& | Glif indeksi. |

### ReturnValue

Glif.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
