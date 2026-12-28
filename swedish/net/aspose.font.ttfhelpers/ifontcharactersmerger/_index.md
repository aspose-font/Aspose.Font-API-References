---
title: "Gränssnitt IFontCharactersMerger"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfHelpers.IFontCharactersMerger‑gränssnitt. Deklarerar hjälpfunktionalitet för att slå samman TrueType‑teckensnitt. Teckensnittet som skickas som parameter font1 betraktas som primärt. Det innebär att många egenskaper relaterade till det slutliga sammanslagna teckensnittet, såsom metrisk kodningsstruktur och andra, tas från detta primära teckensnitt."
type: docs
weight: 1030
url: /sv/net/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger interface

Deklarerar hjälpfunktionalitet för att slå samman TrueType-teckensnitt. Teckensnittet som skickas som parameter font1 betraktas som primärt. Det innebär att många egenskaper, relaterade till det slutliga sammanslagna teckensnittet, såsom mått, kodningsstruktur och andra, kommer att tas från detta primära teckensnitt.

```csharp
public interface IFontCharactersMerger
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Slår samman teckensnitt baserat på de överförda teckenlistorna. Söker efter en teckenkod för varje överfört tecken och lägger till den hittade teckenkoden med motsvarande tecken i det resulterande nya teckensnittet. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Denna metodversion är avsedd för fall då du vill ange teckenkoder för glyfer i den resulterande fonten explicit. Det är inte obligatoriskt att koden för den glyf du angav finns i originalfonten. Meningen med den överförda koden är att den kommer att associeras med motsvarande glyfid‑identifierare i den resulterande fonten. Så regeln för att bearbeta varje par som skickas via ordboksparametern[code, glyph ideitifier] är att endast glyfid‑identifieraren tas från originalfonten och sedan länkas till motsvarande kod i den resulterande fonten. Det kan vara hjälpsamt när vissa koder från den första fonten krockar med samma koder från den andra fonten. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Slår samman fonter baserat på de överförda teckenkodlistorna. För att skapa önskad resulterande font, skicka helt enkelt symbolkoder från originalfonterna som du vill inkludera i den resulterande fonten. Glyfer som är relaterade till de överförda koderna kommer att hittas automatiskt. Till exempel, om du vill inkludera i den resulterande fonten glyfer relaterade till bokstäverna A och B från den första fonten och glyfer relaterade till bokstäverna C och D från den andra fonten, anropa bara den här metoden så här: |

### Se även

* namespace [Aspose.Font.TtfHelpers](../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../)


