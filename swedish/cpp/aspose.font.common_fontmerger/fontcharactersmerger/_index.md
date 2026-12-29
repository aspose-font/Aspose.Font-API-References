---
title: "Aspose::Font::Common_FontMerger::FontCharactersMerger klass"
linktitle: "FontCharactersMerger"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Common_FontMerger::FontCharactersMerger-klass. Deklarerar funktionalitet för att slå samman typsnitt av olika typer. Ett par typsnitt behövs för sammanslagningsoperationen. Ett typsnitt i detta par betraktas som primärt. Det innebär att många egenskaper, relaterade till det slutliga sammanslagna typsnittet, såsom metriker, kodningsstruktur och andra, kommer att tas från detta primära typsnitt. Ett annat typsnitt i detta par (sekundärt) tillhandahåller endast glyfer för det slutliga sammanslagna typsnittet i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class


Deklarerar funktionalitet för att slå samman teckensnitt av olika typer. Ett teckensnittspar behövs för sammanslagningsoperationen. Ett teckensnitt i paret betraktas som primärt. Det innebär att många egenskaper som relaterar till det slutliga sammanslagna teckensnittet, såsom metriker, kodningsstruktur och andra, tas från detta primära teckensnitt. Det andra teckensnittet i paret (sekundärt) tillhandahåller endast glyfer för det slutliga sammanslagna teckensnittet.

```cpp
class FontCharactersMerger : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [get_PrimaryFont](./get_primaryfont/)() | Hämtar primärt typsnitt. |
| virtual [get_SecondaryFont](./get_secondaryfont/)() | Hämtar sekundärt typsnitt. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Slår samman typsnitt baserat på överförda glyflistor. Söker efter en teckenkod för varje överförd glyf och lägger till den hittade teckenkoden med motsvarande glyf i det resulterande nya typsnittet. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Slår samman typsnitt baserat på överförda teckenkodlistor. För att skapa önskat resulterande typsnitt, skicka helt enkelt symbolkoder från de ursprungliga typsnitten du vill inkludera i det resulterande typsnittet. [Glyphs](../../aspose.font.glyphs/) relaterade till de överförda koderna kommer att hittas automatiskt. Till exempel, om du vill inkludera i det resulterande typsnittet glyfer relaterade till bokstäverna A och B från det första typsnittet och glyfer relaterade till bokstäverna C och D från det andra typsnittet, anropa bara den här metoden så här: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Denna metodversion är avsedd för fall där du vill ange teckenkoder för glyfer i det resulterande typsnittet explicit. Det är inte obligatoriskt att koden för den glyf du angav finns i det ursprungliga typsnittet. Meningen med den överförda koden är att den kommer att associeras med motsvarande glyfid‑identifierare i det resulterande typsnittet. Så regeln för att bearbeta varje par som skickas via ordboksparametern [code, glyph ideitifier] är att endast glyph identifer kommer att tas från det ursprungliga typsnittet och sedan länkas till motsvarande kod i det resulterande typsnittet. Detta kan vara användbart när vissa koder från det första typsnittet krockar med samma koder från det andra typsnittet. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Common_FontMerger](../)
* Library [Aspose.Font for C++](../../)
