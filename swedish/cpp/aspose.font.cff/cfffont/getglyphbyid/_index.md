---
title: "Aspose::Font::Cff::CffFont::GetGlyphById metod"
linktitle: "GetGlyphById"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Cff::CffFont::GetGlyphById metod. Returnerar glyf efter glyfid. Glyfid är ett unikt nummer för en glyf, som beror på teckensnittstyp. CFF Font glyfid kan vara en instans av klassen (GlyphStringId) eller klassen (GlyphUInt32Id) i C++."
type: docs
weight: 1800
url: /sv/cpp/aspose.font.cff/cfffont/getglyphbyid/
---
## CffFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Returnerar glyf efter glyfid. Glyfid är ett unikt nummer för en glyf, som beror på teckensnittstyp. CFF [Font](../../../aspose.font/font/) glyfid kan vara en instans av ([GlyphStringId](../)) klass eller ([GlyphUInt32Id](../)) klass.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyfid. |

### ReturnValue

Glyph.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
## CffFont::GetGlyphById(const System::String\&) method


Returnerar en glyf med glyfnamn.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const System::String &glyphName)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphName | const System::String\& | Glyfnamn. |

### ReturnValue

Glyph.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
## CffFont::GetGlyphById(const uint32_t\&) method


Returnerar glyf efter glyfid.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const uint32_t &id)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | const uint32_t\& | Glyfid. |

### ReturnValue

Glyph.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
