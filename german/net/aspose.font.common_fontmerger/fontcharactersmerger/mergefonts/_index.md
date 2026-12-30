---
title: "FontCharactersMerger.MergeFonts"
second_title: "Aspose.Font für .NET API-Referenz"
description: "FontCharactersMerger-Methode. Fügt Fonts basierend auf übergebenen Glyphenlisten zusammen. Sucht für jede übergebene Glyphe nach einem Zeichencode und fügt den gefundenen Zeichencode mit der entsprechenden Glyphe in den resultierenden neuen Font ein."
type: docs
weight: 30
url: /de/net/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Führt Schriften basierend auf übergebenen Glyphenlisten zusammen. Sucht für jede übergebene Glyphe nach einem Zeichencode und fügt den gefundenen Zeichencode mit der entsprechenden Glyphe in die resultierende neue Schrift ein.

```csharp
public abstract Font MergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, 
    string newFontName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| primaryFontGlyphs | GlyphId[] | Liste von Glyphen, die aus dem primären Font übernommen werden sollen |
| secondaryFontGlyphs | GlyphId[] | Liste der Glyphen, die aus der sekundären Schriftart übernommen werden sollen |
| newFontName | String | Gewünschter Name für die resultierende Schriftart |

### Rückgabewert

Zusammengeführte Schriftart

### Siehe auch

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Führt Schriftarten basierend auf übergebenen Listen von Zeichenkodierungen zusammen. Um die gewünschte Ergebnis‑Schriftart zu erstellen, übergeben Sie einfach die Symbolcodes der Originalschriftarten, die Sie in die Ergebnis‑Schriftart aufnehmen möchten. Glyphen, die zu den übergebenen Codes gehören, werden automatisch gefunden. Zum Beispiel, wenn Sie Glyphen für die Buchstaben A und B aus der ersten Schriftart und Glyphen für die Buchstaben C und D aus der zweiten Schriftart in die Ergebnis‑Schriftart aufnehmen möchten, rufen Sie diese Methode einfach wie folgt auf:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public abstract Font MergeFonts(uint[] primaryFontCharCodes, uint[] secondaryFontCharCodes, 
    string newFontName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| primaryFontCharCodes | UInt32[] | Codes, die aus der primären Schriftart übernommen werden sollen |
| secondaryFontCharCodes | UInt32[] | Codes, die aus der sekundären Schriftart übernommen werden sollen |
| newFontName | String | Gewünschter Name für die resultierende Schriftart |

### Rückgabewert

Zusammengeführte Schriftart

### Siehe auch

* class [Font](../../../aspose.font/font/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Diese Methodenversion ist für Fälle gedacht, in denen Sie Zeichencodes für Glyphen in der resultierenden Schrift explizit festlegen möchten. Es ist nicht zwingend erforderlich, dass der für die Glyphe angegebene Code in der Originalschrift enthalten ist. Der Sinn des übergebenen Codes besteht darin, dass er mit dem entsprechenden Glyphe‑Identifikator in der resultierenden Schrift verknüpft wird. Daher lautet die Regel zur Verarbeitung jedes Paars, das über den dictionary parameter[code, glyph ideitifier] übergeben wird: Es wird nur der Glyphe‑Identifikator aus der Originalschrift genommen und anschließend mit dem entsprechenden Code in der resultierenden Schrift verknüpft. Dies kann hilfreich sein, wenn einige Codes der ersten Schrift mit denselben Codes der zweiten Schrift kollidieren.

```csharp
public abstract Font MergeFonts(IDictionary<uint, GlyphId> primaryFontDict, 
    IDictionary<uint, GlyphId> secondaryFontDict, string newFontName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| primaryFontDict | IDictionary`2 | Wörterbuch mit Paaren [Symbolcode, Glyphenkennung] aus der primären Schriftart |
| secondaryFontDict | IDictionary`2 | Wörterbuch mit Paaren [Symbolcode, Glyphenkennung] aus der sekundären Schriftart |
| newFontName | String | Gewünschter Name für die resultierende Schriftart |

### Rückgabewert

Zusammengeführte Schriftart

### Siehe auch

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)


