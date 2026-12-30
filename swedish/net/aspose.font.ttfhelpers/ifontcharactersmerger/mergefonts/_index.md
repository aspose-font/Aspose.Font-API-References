---
title: "IFontCharactersMerger.MergeFonts"
second_title: "Aspose.Font för .NET API-referens"
description: "IFontCharactersMerger‑metod. Slår samman teckensnitt baserat på de överförda listorna med glyfer. Söker efter en teckenkod för varje överförd glyf och lägger till den funna teckenkoden med motsvarande glyf i det resulterande nya teckensnittet"
type: docs
weight: 10
url: /sv/net/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Slår samman teckensnitt baserat på de överförda teckenlistorna. Söker efter en teckenkod för varje överfört tecken och lägger till den hittade teckenkoden med motsvarande tecken i det resulterande nya teckensnittet.

```csharp
public TtfFont MergeFonts(GlyphId[] font1Glyphs, GlyphId[] font2Glyphs, string newFontName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font1Glyphs | GlyphId[] | Lista över glyfer från första teckensnittet |
| font2Glyphs | GlyphId[] | Lista över glyfer från andra teckensnittet |
| newFontName | Sträng | Önskat namn för den resulterande fonten |

### Returvärde

Sammanfogad font

### Se även

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Slår samman fonter baserat på de överförda teckenkodlistorna. För att skapa önskad resulterande font, skicka helt enkelt symbolkoder från originalfonterna som du vill inkludera i den resulterande fonten. Glyfer som är relaterade till de överförda koderna kommer att hittas automatiskt. Till exempel, om du vill inkludera i den resulterande fonten glyfer relaterade till bokstäverna A och B från den första fonten och glyfer relaterade till bokstäverna C och D från den andra fonten, anropa bara den här metoden så här:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public TtfFont MergeFonts(uint[] font1CharCodes, uint[] font2CharCodes, string newFontName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font1CharCodes | UInt32[] | Koder att ta från första teckensnittet |
| font2CharCodes | UInt32[] | Koder att hämta från det andra teckensnittet |
| newFontName | Sträng | Önskat namn för den resulterande fonten |

### Returvärde

Sammanfogad font

### Se även

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Denna metodversion är avsedd för fall då du vill ange teckenkoder för glyfer i den resulterande fonten explicit. Det är inte obligatoriskt att koden för den glyf du angav finns i originalfonten. Meningen med den överförda koden är att den kommer att associeras med motsvarande glyfid‑identifierare i den resulterande fonten. Så regeln för att bearbeta varje par som skickas via ordboksparametern[code, glyph ideitifier] är att endast glyfid‑identifieraren tas från originalfonten och sedan länkas till motsvarande kod i den resulterande fonten. Det kan vara hjälpsamt när vissa koder från den första fonten krockar med samma koder från den andra fonten.

```csharp
public TtfFont MergeFonts(IDictionary<uint, GlyphId> font1Dict, 
    IDictionary<uint, GlyphId> font2Dict, string newFontName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| font1Dict | IDictionary`2 | Ordbok med par [symbolkod, glyfid] från första teckensnittet |
| font2Dict | IDictionary`2 | Ordbok med par [symbolkod, glyfid] från andra teckensnittet |
| newFontName | Sträng | Önskat namn för den resulterande fonten |

### Returvärde

Sammanfogad font

### Se även

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)


