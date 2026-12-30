---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphById metod"
linktitle: "GetGlyphById"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphById metod. Returnerar glyph efter glyph‑id. Glyph‑id är ett unikt nummer för en glyph, som är beroende av teckensnittstyp. TTF Font glyph‑id kan vara en instans av (GlyphStringId)-klassen eller (GlyphUInt32Id)-klassen. Namn (string) glyph‑adressning stöds för TTF‑fonter via Post‑tabellmappning. Om en CFF Font finns inuti används CFF‑strukturer för att adressera glyphs efter namn i C++."
type: docs
weight: 1800
url: /sv/cpp/aspose.font.ttf/ttffont/getglyphbyid/
---
## TtfFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Returnerar glyph efter glyph‑id. Glyph‑id är ett unikt nummer för en glyph, som är beroende av teckensnittstyp. TTF [Font](../../../aspose.font/font/) glyph‑id kan vara en instans av ([GlyphStringId](../))-klassen eller ([GlyphUInt32Id](../))-klassen. Namn (string) glyph‑adressning stöds för TTF‑fonter via Post‑tabellmappning. Om en CFF [Font](../../../aspose.font/font/) finns inuti används CFF‑strukturer för att adressera glyphs efter namn.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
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
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const System::String\&) method


Returnerar glyph efter glyph‑namn. Namn (string) glyph‑adressning stöds för TTF‑fonter via Post‑tabellmappning. Om en CFF [Font](../../../aspose.font/font/) finns inuti används CFF‑strukturer för att adressera glyphs efter namn.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::String &glyphName)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphName | const System::String\& | Glyph‑strängidentifierare. |

### ReturnValue

Glyph.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const uint32_t\&) method


Returnerar glyf efter glyfid.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const uint32_t &id)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | const uint32_t\& | Glyfindex. |

### ReturnValue

Glyph.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
