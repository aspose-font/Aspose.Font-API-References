---
title: "FontCharactersMerger.MergeFonts"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo FontCharactersMerger. Unisce i font in base alle liste di glifi fornite. Cerca un codice carattere per ogni glifo passato e aggiunge il codice carattere trovato con il glifo corrispondente nel nuovo font risultante"
type: docs
weight: 30
url: /it/net/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Unisce i font in base alle liste di glifi fornite. Cerca un codice carattere per ogni glifo fornito e aggiunge il codice carattere trovato con il glifo corrispondente nel nuovo font risultante.

```csharp
public abstract Font MergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, 
    string newFontName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| primaryFontGlyphs | GlyphId[] | Elenco di glifi da prendere dal font primario |
| secondaryFontGlyphs | GlyphId[] | Elenco dei glifi da prendere dal font secondario |
| newFontName | Stringa | Nome desiderato per il font risultante |

### Valore di ritorno

Font unito

### Vedi anche

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Unisce i font in base alle liste di codici carattere fornite. Per creare il font risultante desiderato, basta passare i codici dei simboli dei font originali che si desidera includere nel font risultante. I glifi relativi ai codici forniti saranno trovati automaticamente. Ad esempio, se si desidera includere nel font risultante i glifi relativi alle lettere A e B dal primo font e i glifi relativi alle lettere C e D dal secondo font, basta chiamare questo metodo così:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public abstract Font MergeFonts(uint[] primaryFontCharCodes, uint[] secondaryFontCharCodes, 
    string newFontName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| primaryFontCharCodes | UInt32[] | Codici da prendere dal font primario |
| secondaryFontCharCodes | UInt32[] | Codici da prendere dal font secondario |
| newFontName | Stringa | Nome desiderato per il font risultante |

### Valore di ritorno

Font unito

### Vedi anche

* class [Font](../../../aspose.font/font/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Questa versione del metodo è progettata per i casi in cui si desidera impostare esplicitamente i codici carattere per i glifi nel font risultante. Non è obbligatorio che il codice per il glifo fornito sia incluso nel font originale. Il significato del codice passato è che verrà associato all'identificatore del glifo corrispondente nel font risultante. Pertanto, la regola per elaborare ogni coppia passata tramite il parametro dizionario[code, glyph ideitifier] è che solo l'identificatore del glifo verrà prelevato dal font originale e poi collegato al codice corrispondente nel font risultante. Può essere utile quando alcuni codici del primo font confliggono con gli stessi codici del secondo font.

```csharp
public abstract Font MergeFonts(IDictionary<uint, GlyphId> primaryFontDict, 
    IDictionary<uint, GlyphId> secondaryFontDict, string newFontName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| primaryFontDict | IDictionary`2 | Dizionario con coppie [codice simbolo, identificatore glifo] dal font primario |
| secondaryFontDict | IDictionary`2 | Dizionario con coppie [codice simbolo, identificatore glifo] dal font secondario |
| newFontName | Stringa | Nome desiderato per il font risultante |

### Valore di ritorno

Font unito

### Vedi anche

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)


