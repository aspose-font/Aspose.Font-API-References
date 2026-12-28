---
title: "Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts metod"
linktitle: "MergeFonts"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts metod. Slår ihop teckensnitt baserat på de överförda listorna med glyfer. Söker efter en teckenkod för varje överförd glyf och lägger till den hittade teckenkoden med motsvarande glyf i det resulterande nya teckensnittet i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) method


Slår samman fonter baserat på de överförda glyflistorna. Söker efter en teckenkod för varje överförd glyf och lägger till den hittade teckenkoden med motsvarande glyf i den resulterande nya fonten.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font1Glyphs, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font2Glyphs, const System::String &newFontName)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font1Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Lista med glyfer från första teckensnittet |
| font2Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Lista med glyfer från andra teckensnittet |
| newFontName | const System::String\& | Önskat namn för det resulterande teckensnittet |

### ReturnValue

Sammanfogat teckensnitt

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) method


Slår samman teckensnitt baserat på listor med teckenkoder som skickas in. För att skapa ett önskat resulterande teckensnitt, skicka helt enkelt symbolkoder från de ursprungliga teckensnitten du vill inkludera i det resulterande teckensnittet. [Glyphs](../../../aspose.font.glyphs/) relaterade till de skickade koderna kommer att hittas automatiskt. Till exempel, om du vill inkludera i det resulterande teckensnittet glyfer relaterade till bokstäverna A och B från det första teckensnittet och glyfer relaterade till bokstäverna C och D från det andra teckensnittet, anropa bara den här metoden så här: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<uint32_t> &font1CharCodes, const System::ArrayPtr<uint32_t> &font2CharCodes, const System::String &newFontName)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font1CharCodes | const System::ArrayPtr\<uint32_t\>\& | Koder att ta från första teckensnittet |
| font2CharCodes | const System::ArrayPtr\<uint32_t\>\& | Koder att ta från andra teckensnittet |
| newFontName | const System::String\& | Önskat namn för det resulterande teckensnittet |

### ReturnValue

Sammanfogat teckensnitt

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) method


Denna metodversion är avsedd för fall där du vill ange teckenkoder för glyfer i det resulterande typsnittet explicit. Det är inte obligatoriskt att koden för den glyf du angav finns i det ursprungliga typsnittet. Meningen med den överförda koden är att den kommer att associeras med motsvarande glyfid‑identifierare i det resulterande typsnittet. Så regeln för att bearbeta varje par som skickas via ordboksparametern [code, glyph ideitifier] är att endast glyph identifer kommer att tas från det ursprungliga typsnittet och sedan länkas till motsvarande kod i det resulterande typsnittet. Detta kan vara användbart när vissa koder från det första typsnittet krockar med samma koder från det andra typsnittet.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font1Dict, const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font2Dict, const System::String &newFontName)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font1Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Ordbok med par [symbol code, glyph identifier] från första teckensnittet |
| font2Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Ordbok med par [symbol code, glyph identifier] från andra teckensnittet |
| newFontName | const System::String\& | Önskat namn för det resulterande teckensnittet |

### ReturnValue

Sammanfogat teckensnitt

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
