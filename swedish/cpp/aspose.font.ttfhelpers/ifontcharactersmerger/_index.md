---
title: "Aspose::Font::TtfHelpers::IFontCharactersMerger klass"
linktitle: "IFontCharactersMerger"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfHelpers::IFontCharactersMerger klass. Deklarerar hjälpfunktionalitet för att slå samman TrueType‑fonter. Font som skickas som parameter font1 betraktas som primär. Det innebär att många egenskaper, relaterade till den slutgiltiga sammanslagna fonten, såsom metriker, kodningsstruktur och andra, kommer att tas från denna primära font i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger class


Deklarerar hjälpfunktionalitet för att slå samman TrueType‑fonter. [Font](../../aspose.font/font/) som skickas som parameter font1 betraktas som primär. Det innebär att många egenskaper, relaterade till den slutgiltiga sammanslagna fonten, såsom metriker, kodningsstruktur och andra, kommer att tas från denna primära font.

```cpp
class IFontCharactersMerger : public virtual System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Slår samman fonter baserat på de överförda glyflistorna. Söker efter en teckenkod för varje överförd glyf och lägger till den hittade teckenkoden med motsvarande glyf i den resulterande nya fonten. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Slår samman typsnitt baserat på överförda teckenkodlistor. För att skapa önskat resulterande typsnitt, skicka helt enkelt symbolkoder från de ursprungliga typsnitten du vill inkludera i det resulterande typsnittet. [Glyphs](../../aspose.font.glyphs/) relaterade till de överförda koderna kommer att hittas automatiskt. Till exempel, om du vill inkludera i det resulterande typsnittet glyfer relaterade till bokstäverna A och B från det första typsnittet och glyfer relaterade till bokstäverna C och D från det andra typsnittet, anropa bara den här metoden så här: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Denna metodversion är avsedd för fall där du vill ange teckenkoder för glyfer i det resulterande typsnittet explicit. Det är inte obligatoriskt att koden för den glyf du angav finns i det ursprungliga typsnittet. Meningen med den överförda koden är att den kommer att associeras med motsvarande glyfid‑identifierare i det resulterande typsnittet. Så regeln för att bearbeta varje par som skickas via ordboksparametern [code, glyph ideitifier] är att endast glyph identifer kommer att tas från det ursprungliga typsnittet och sedan länkas till motsvarande kod i det resulterande typsnittet. Detta kan vara användbart när vissa koder från det första typsnittet krockar med samma koder från det andra typsnittet. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::TtfHelpers](../)
* Library [Aspose.Font for C++](../../)
