---
title: "IFontCharactersMerger.MergeFonts"
second_title: "Aspose.Font für .NET API-Referenz"
description: "IFontCharactersMerger Methode. Fügt Schriftarten basierend auf übergebenen Glyphenlisten zusammen. Sucht für jedes übergebene Glyphenzeichen nach einem Zeichencode und fügt den gefundenen Zeichencode mit dem entsprechenden Glyphen in die resultierende neue Schriftart ein."
type: docs
weight: 10
url: /de/net/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Führt Fonts basierend auf übergebenen Glyph-Listen zusammen. Sucht für jedes übergebene Glyph nach einem Zeichencode und fügt den gefundenen Zeichencode mit dem entsprechenden Glyph in den resultierenden neuen Font ein.

```csharp
public TtfFont MergeFonts(GlyphId[] font1Glyphs, GlyphId[] font2Glyphs, string newFontName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font1Glyphs | GlyphId[] | Liste der Glyphen der ersten Schriftart |
| font2Glyphs | GlyphId[] | Liste der Glyphen der zweiten Schriftart |
| newFontName | String | Gewünschter Name für die resultierende Schriftart |

### Rückgabewert

Zusammengeführte Schriftart

### Siehe auch

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Führt Schriftarten basierend auf übergebenen Listen von Zeichenkodierungen zusammen. Um die gewünschte Ergebnis‑Schriftart zu erstellen, übergeben Sie einfach die Symbolcodes der Originalschriftarten, die Sie in die Ergebnis‑Schriftart aufnehmen möchten. Glyphen, die zu den übergebenen Codes gehören, werden automatisch gefunden. Zum Beispiel, wenn Sie Glyphen für die Buchstaben A und B aus der ersten Schriftart und Glyphen für die Buchstaben C und D aus der zweiten Schriftart in die Ergebnis‑Schriftart aufnehmen möchten, rufen Sie diese Methode einfach wie folgt auf:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public TtfFont MergeFonts(uint[] font1CharCodes, uint[] font2CharCodes, string newFontName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font1CharCodes | UInt32[] | Codes, die aus der ersten Schriftart übernommen werden sollen |
| font2CharCodes | UInt32[] | Codes, die aus der zweiten Schriftart übernommen werden sollen |
| newFontName | String | Gewünschter Name für die resultierende Schriftart |

### Rückgabewert

Zusammengeführte Schriftart

### Siehe auch

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Diese Methodenversion ist für Fälle gedacht, in denen Sie Zeichencodes für Glyphen in der resultierenden Schrift explizit festlegen möchten. Es ist nicht zwingend erforderlich, dass der für die Glyphe angegebene Code in der Originalschrift enthalten ist. Der Sinn des übergebenen Codes besteht darin, dass er mit dem entsprechenden Glyphe‑Identifikator in der resultierenden Schrift verknüpft wird. Daher lautet die Regel zur Verarbeitung jedes Paars, das über den dictionary parameter[code, glyph ideitifier] übergeben wird: Es wird nur der Glyphe‑Identifikator aus der Originalschrift genommen und anschließend mit dem entsprechenden Code in der resultierenden Schrift verknüpft. Dies kann hilfreich sein, wenn einige Codes der ersten Schrift mit denselben Codes der zweiten Schrift kollidieren.

```csharp
public TtfFont MergeFonts(IDictionary<uint, GlyphId> font1Dict, 
    IDictionary<uint, GlyphId> font2Dict, string newFontName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| font1Dict | IDictionary`2 | Wörterbuch mit Paaren [Symbolcode, Glyphenkennzeichen] aus der ersten Schriftart |
| font2Dict | IDictionary`2 | Wörterbuch mit Paaren [Symbolcode, Glyphenkennzeichen] aus der zweiten Schriftart |
| newFontName | String | Gewünschter Name für die resultierende Schriftart |

### Rückgabewert

Zusammengeführte Schriftart

### Siehe auch

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)


