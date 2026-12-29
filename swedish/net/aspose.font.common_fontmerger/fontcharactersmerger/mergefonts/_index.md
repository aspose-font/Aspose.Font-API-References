---
title: "FontCharactersMerger.MergeFonts"
second_title: "Aspose.Font för .NET API-referens"
description: "FontCharactersMerger‑metod. Slår ihop fonter baserat på de överförda glyflistorna. Söker efter en teckenkod för varje överförd glyf och lägger till den hittade teckenkoden med motsvarande glyf i den resulterande nya fonten."
type: docs
weight: 30
url: /sv/net/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Slår samman fonter baserat på de överförda glyflistorna. Söker efter en teckenkod för varje överförd glyf och lägger till den funna teckenkoden med motsvarande glyf i den resulterande nya fonten.

```csharp
public abstract Font MergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, 
    string newFontName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| primaryFontGlyphs | GlyphId[] | Lista med glyfer att hämta från primärfonten |
| secondaryFontGlyphs | GlyphId[] | Lista med glyfer att hämta från sekundärfonten |
| newFontName | Sträng | Önskat namn för den resulterande fonten |

### Returvärde

Sammanfogad font

### Se även

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Slår samman fonter baserat på de överförda teckenkodlistorna. För att skapa önskad resulterande font, skicka helt enkelt symbolkoder från originalfonterna som du vill inkludera i den resulterande fonten. Glyfer som är relaterade till de överförda koderna kommer att hittas automatiskt. Till exempel, om du vill inkludera i den resulterande fonten glyfer relaterade till bokstäverna A och B från den första fonten och glyfer relaterade till bokstäverna C och D från den andra fonten, anropa bara den här metoden så här:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public abstract Font MergeFonts(uint[] primaryFontCharCodes, uint[] secondaryFontCharCodes, 
    string newFontName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| primaryFontCharCodes | UInt32[] | Koder att hämta från primärfonten |
| secondaryFontCharCodes | UInt32[] | Koder att hämta från sekundär teckensnitt |
| newFontName | Sträng | Önskat namn för den resulterande fonten |

### Returvärde

Sammanfogad font

### Se även

* class [Font](../../../aspose.font/font/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Denna metodversion är avsedd för fall då du vill ange teckenkoder för glyfer i den resulterande fonten explicit. Det är inte obligatoriskt att koden för den glyf du angav finns i originalfonten. Meningen med den överförda koden är att den kommer att associeras med motsvarande glyfid‑identifierare i den resulterande fonten. Så regeln för att bearbeta varje par som skickas via ordboksparametern[code, glyph ideitifier] är att endast glyfid‑identifieraren tas från originalfonten och sedan länkas till motsvarande kod i den resulterande fonten. Det kan vara hjälpsamt när vissa koder från den första fonten krockar med samma koder från den andra fonten.

```csharp
public abstract Font MergeFonts(IDictionary<uint, GlyphId> primaryFontDict, 
    IDictionary<uint, GlyphId> secondaryFontDict, string newFontName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| primaryFontDict | IDictionary`2 | Ordbok med par [symbolkod, glyfid] från primärt teckensnitt |
| secondaryFontDict | IDictionary`2 | Ordbok med par [symbolkod, glyfid] från sekundärt teckensnitt |
| newFontName | Sträng | Önskat namn för den resulterande fonten |

### Returvärde

Sammanfogad font

### Se även

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)


