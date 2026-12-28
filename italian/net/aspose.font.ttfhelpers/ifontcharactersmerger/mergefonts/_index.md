---
title: "IFontCharactersMerger.MergeFonts"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo IFontCharactersMerger. Unisce i font in base alle liste di glifi passate. Cerca un codice di carattere per ogni glifo passato e aggiunge il codice di carattere trovato con il glifo corrispondente nel nuovo font risultante"
type: docs
weight: 10
url: /it/net/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Unisce i font in base alle liste di glifi fornite. Cerca un codice carattere per ogni glifo passato e aggiunge il codice carattere trovato con il glifo corrispondente nel nuovo font risultante.

```csharp
public TtfFont MergeFonts(GlyphId[] font1Glyphs, GlyphId[] font2Glyphs, string newFontName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font1Glyphs | GlyphId[] | Elenco di glifi dal primo font |
| font2Glyphs | GlyphId[] | Elenco di glifi dal secondo font |
| newFontName | Stringa | Nome desiderato per il font risultante |

### Valore di ritorno

Font unito

### Vedi anche

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Unisce i font in base alle liste di codici carattere fornite. Per creare il font risultante desiderato, basta passare i codici dei simboli dei font originali che si desidera includere nel font risultante. I glifi relativi ai codici forniti saranno trovati automaticamente. Ad esempio, se si desidera includere nel font risultante i glifi relativi alle lettere A e B dal primo font e i glifi relativi alle lettere C e D dal secondo font, basta chiamare questo metodo così:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public TtfFont MergeFonts(uint[] font1CharCodes, uint[] font2CharCodes, string newFontName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font1CharCodes | UInt32[] | Codici da prendere dal primo font |
| font2CharCodes | UInt32[] | Codici da prendere dal secondo font |
| newFontName | Stringa | Nome desiderato per il font risultante |

### Valore di ritorno

Font unito

### Vedi anche

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Questa versione del metodo è progettata per i casi in cui si desidera impostare esplicitamente i codici carattere per i glifi nel font risultante. Non è obbligatorio che il codice per il glifo fornito sia incluso nel font originale. Il significato del codice passato è che verrà associato all'identificatore del glifo corrispondente nel font risultante. Pertanto, la regola per elaborare ogni coppia passata tramite il parametro dizionario[code, glyph ideitifier] è che solo l'identificatore del glifo verrà prelevato dal font originale e poi collegato al codice corrispondente nel font risultante. Può essere utile quando alcuni codici del primo font confliggono con gli stessi codici del secondo font.

```csharp
public TtfFont MergeFonts(IDictionary<uint, GlyphId> font1Dict, 
    IDictionary<uint, GlyphId> font2Dict, string newFontName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| font1Dict | IDictionary`2 | Dizionario con coppie [symbol code, glyph identifier] dal primo font |
| font2Dict | IDictionary`2 | Dizionario con coppie [symbol code, glyph identifier] dal secondo font |
| newFontName | Stringa | Nome desiderato per il font risultante |

### Valore di ritorno

Font unito

### Vedi anche

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)


