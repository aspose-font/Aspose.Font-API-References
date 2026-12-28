---
title: "Klass FontCharactersMerger"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Common_FontMerger.FontCharactersMerger-klass. Deklarerar funktionalitet för att slå samman fonter av olika typer. Ett fontpar behövs för sammanslagningsoperationen. En font i detta par betraktas som primär. Det innebär att många egenskaper relaterade till den slutliga sammanslagna fonten, såsom metrisk kodningsstruktur och andra, tas från denna primära font. En annan font i detta par, sekundär, tillhandahåller endast glyfer för den slutliga sammanslagna fonten."
type: docs
weight: 150
url: /sv/net/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class

Deklarerar funktionalitet för att slå samman teckensnitt av olika typer. Ett teckensnittspar behövs för sammanslagningsoperationen. Ett teckensnitt i detta par betraktas som primärt. Det innebär att många egenskaper relaterade till det slutliga sammanslagna teckensnittet, såsom metriker, kodningsstruktur och annat, tas från detta primära teckensnitt. Det andra teckensnittet i paret (sekundärt) tillhandahåller endast glyfer för det slutliga sammanslagna teckensnittet.

```csharp
public abstract class FontCharactersMerger
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| abstract [PrimaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/primaryfont/) { get; } | Hämtar primär font. |
| abstract [SecondaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/secondaryfont/) { get; } | Hämtar sekundär font. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Slår samman fonter baserat på de överförda glyflistorna. Söker efter en teckenkod för varje överförd glyf och lägger till den funna teckenkoden med motsvarande glyf i den resulterande nya fonten. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Denna metodversion är avsedd för fall då du vill ange teckenkoder för glyfer i den resulterande fonten explicit. Det är inte obligatoriskt att koden för den glyf du angav finns i originalfonten. Meningen med den överförda koden är att den kommer att associeras med motsvarande glyfid‑identifierare i den resulterande fonten. Så regeln för att bearbeta varje par som skickas via ordboksparametern[code, glyph ideitifier] är att endast glyfid‑identifieraren tas från originalfonten och sedan länkas till motsvarande kod i den resulterande fonten. Det kan vara hjälpsamt när vissa koder från den första fonten krockar med samma koder från den andra fonten. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Slår samman fonter baserat på de överförda teckenkodlistorna. För att skapa önskad resulterande font, skicka helt enkelt symbolkoder från originalfonterna som du vill inkludera i den resulterande fonten. Glyfer som är relaterade till de överförda koderna kommer att hittas automatiskt. Till exempel, om du vill inkludera i den resulterande fonten glyfer relaterade till bokstäverna A och B från den första fonten och glyfer relaterade till bokstäverna C och D från den andra fonten, anropa bara den här metoden så här: |

### Se även

* namespace [Aspose.Font.Common_FontMerger](../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../)


