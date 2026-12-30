---
title: "Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts metod"
linktitle: "MergeFonts"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts‑metod. Slår samman teckensnitt baserat på de överförda listorna med glyfer. Söker efter en teckenkod för varje överförd glyf och lägger till den hittade teckenkoden med motsvarande glyf i det resulterande nya teckensnittet i C++."
type: docs
weight: 300
url: /sv/cpp/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## FontCharactersMerger::MergeFonts(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) method


Slår samman typsnitt baserat på överförda glyflistor. Söker efter en teckenkod för varje överförd glyf och lägger till den hittade teckenkoden med motsvarande glyf i det resulterande nya typsnittet.

```cpp
virtual System::SharedPtr<Font> Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts(const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &primaryFontGlyphs, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &secondaryFontGlyphs, const System::String &newFontName)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| primaryFontGlyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Lista med glyfer att ta från primärt teckensnitt |
| secondaryFontGlyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Lista med glyfer att ta från sekundärt teckensnitt |
| newFontName | const System::String\& | Önskat namn för det resulterande teckensnittet |

### ReturnValue

Sammanfogat teckensnitt

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [FontCharactersMerger](../)
* Namespace [Aspose::Font::Common_FontMerger](../../)
* Library [Aspose.Font for C++](../../../)
## FontCharactersMerger::MergeFonts(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) method


Slår samman teckensnitt baserat på listor med teckenkoder som skickas in. För att skapa ett önskat resulterande teckensnitt, skicka helt enkelt symbolkoder från de ursprungliga teckensnitten du vill inkludera i det resulterande teckensnittet. [Glyphs](../../../aspose.font.glyphs/) relaterade till de skickade koderna kommer att hittas automatiskt. Till exempel, om du vill inkludera i det resulterande teckensnittet glyfer relaterade till bokstäverna A och B från det första teckensnittet och glyfer relaterade till bokstäverna C och D från det andra teckensnittet, anropa bara den här metoden så här: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**.

```cpp
virtual System::SharedPtr<Font> Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts(const System::ArrayPtr<uint32_t> &primaryFontCharCodes, const System::ArrayPtr<uint32_t> &secondaryFontCharCodes, const System::String &newFontName)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| primaryFontCharCodes | const System::ArrayPtr\<uint32_t\>\& | Koder att ta från primärt teckensnitt |
| secondaryFontCharCodes | const System::ArrayPtr\<uint32_t\>\& | Koder att ta från sekundärt teckensnitt |
| newFontName | const System::String\& | Önskat namn för det resulterande teckensnittet |

### ReturnValue

Sammanfogat teckensnitt

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../aspose.font/font/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [FontCharactersMerger](../)
* Namespace [Aspose::Font::Common_FontMerger](../../)
* Library [Aspose.Font for C++](../../../)
## FontCharactersMerger::MergeFonts(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) method


Denna metodversion är avsedd för fall där du vill ange teckenkoder för glyfer i det resulterande typsnittet explicit. Det är inte obligatoriskt att koden för den glyf du angav finns i det ursprungliga typsnittet. Meningen med den överförda koden är att den kommer att associeras med motsvarande glyfid‑identifierare i det resulterande typsnittet. Så regeln för att bearbeta varje par som skickas via ordboksparametern [code, glyph ideitifier] är att endast glyph identifer kommer att tas från det ursprungliga typsnittet och sedan länkas till motsvarande kod i det resulterande typsnittet. Detta kan vara användbart när vissa koder från det första typsnittet krockar med samma koder från det andra typsnittet.

```cpp
virtual System::SharedPtr<Font> Aspose::Font::Common_FontMerger::FontCharactersMerger::MergeFonts(const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &primaryFontDict, const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &secondaryFontDict, const System::String &newFontName)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| primaryFontDict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Ordbok med par [symbolkod, glyfid] från primärt teckensnitt |
| secondaryFontDict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Ordbok med par [symbolkod, glyfid] från sekundärt teckensnitt |
| newFontName | const System::String\& | Önskat namn för det resulterande teckensnittet |

### ReturnValue

Sammanfogat teckensnitt

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../aspose.font/font/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [FontCharactersMerger](../)
* Namespace [Aspose::Font::Common_FontMerger](../../)
* Library [Aspose.Font for C++](../../../)
