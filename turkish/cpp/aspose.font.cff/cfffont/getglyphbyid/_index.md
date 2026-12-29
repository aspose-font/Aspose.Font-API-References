---
title: "Aspose::Font::Cff::CffFont::GetGlyphById yöntemi"
linktitle: "GetGlyphById"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Cff::CffFont::GetGlyphById yöntemi. Glif id'sine göre glifi döndürür. Glif id'si, font tipine bağlı benzersiz bir sayıdır. CFF Font glif id'si C++'da (GlyphStringId) sınıfının ya da (GlyphUInt32Id) sınıfının bir örneği olabilir."
type: docs
weight: 1800
url: /tr/cpp/aspose.font.cff/cfffont/getglyphbyid/
---
## CffFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Glif id'sine göre glifi döndürür. Glif id'si, font tipine bağlı benzersiz bir sayıdır. CFF [Font](../../../aspose.font/font/) glif id'si ([GlyphStringId](../)) sınıfının ya da ([GlyphUInt32Id](../)) sınıfının bir örneği olabilir.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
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
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
## CffFont::GetGlyphById(const System::String\&) method


Glifi glif adına göre döndürür.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const System::String &glyphName)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphName | const System::String\& | Glif adı. |

### ReturnValue

Glif.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
## CffFont::GetGlyphById(const uint32_t\&) method


Glif kimliğiyle glifi döndürür.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const uint32_t &id)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kimlik | const uint32_t\& | Glyph kimliği. |

### ReturnValue

Glif.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
