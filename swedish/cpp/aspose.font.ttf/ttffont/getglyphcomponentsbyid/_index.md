---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById metod"
linktitle: "GetGlyphComponentsById"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById‑metod. Hämtar ett glyf med det angivna glyfid‑identifieraren och fyller den angivna listan med glyfid‑identifierare med komponenterna för detta glyf. Glyfid är ett unikt nummer för ett glyf, som är beroende av teckensnittstyp. TTF‑glyfid kan vara en instans av (GlyphStringId) klass eller (GlyphUInt32Id) klass. Namn (string) glyf‑adressering stöds för TTF‑teckensnitt via Post‑tabellmappning. Om ett CFF‑teckensnitt finns inuti används CFF‑strukturerna för att adressera glyfer efter namn i C++."
type: docs
weight: 1900
url: /sv/cpp/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## TtfFont::GetGlyphComponentsById(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Hämtar ett glyf med det angivna glyfid‑identifieraren och fyller den angivna listan med glyfid‑identifierare med komponenterna för detta glyf. Glyfid är ett unikt nummer för ett glyf, som är beroende av teckensnittstyp. TTF [Font](../../../aspose.font/font/) glyfid kan vara en instans av ([GlyphStringId](../))‑klassen eller ([GlyphUInt32Id](../))‑klassen. Namn (string) glyf‑adressering stöds för TTF‑teckensnitt via Post‑tabellmappning. Om ett CFF [Font](../../../aspose.font/font/) finns inuti används CFF‑strukturerna för att adressera glyfer efter namn.

```cpp
virtual void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::SharedPtr<Glyphs::GlyphId> &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyfid. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Lista med glyfid‑identifierare att fylla. |
## Anmärkningar


Tom samling componentsToPopulate bör skickas som kommer att innehålla listan med glyfkomponent‑id.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Hämtar ett tecken med det angivna teckennamnet och fyller den angivna listan med teckenidentifierare med komponenter av detta tecken.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::String &glyphName, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphName | const System::String\& | Glyfnamn. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Lista med glyfid‑identifierare att fylla. |
## Anmärkningar


Tom samling componentsToPopulate bör skickas som kommer att innehålla listan med glyfkomponent‑id.

## Se även

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Hämtar ett tecken med det angivna teckenindexet och fyller den angivna listan med teckenidentifierare med komponenter av detta tecken.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const uint32_t &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | const uint32_t\& | Glyfindex. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Lista med glyfid‑identifierare att fylla. |
## Anmärkningar


Tom samling componentsToPopulate bör skickas som kommer att innehålla listan med glyfkomponent‑id.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
