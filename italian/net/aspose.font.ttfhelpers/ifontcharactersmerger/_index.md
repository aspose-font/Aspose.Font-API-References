---
title: "Interfaccia IFontCharactersMerger"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Interfaccia Aspose.Font.TtfHelpers.IFontCharactersMerger. Dichiarazione delle funzionalità di supporto per unire i font TrueType. Il font passato come parametro font1 è considerato primario. Ciò significa che molte caratteristiche relative al font finale unito, come metriche, codifica, struttura e altre, saranno prese da questo font primario."
type: docs
weight: 1030
url: /it/net/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger interface

Dichiara la funzionalità di helper per unire i font TrueType. Il font passato come parametro font1 è considerato primario. Ciò significa che molte caratteristiche, relative al font finale unito, come metriche, struttura di codifica e altre, saranno prese da questo font primario.

```csharp
public interface IFontCharactersMerger
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Unisce i font in base alle liste di glifi fornite. Cerca un codice carattere per ogni glifo passato e aggiunge il codice carattere trovato con il glifo corrispondente nel nuovo font risultante. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Questa versione del metodo è progettata per i casi in cui si desidera impostare esplicitamente i codici carattere per i glifi nel font risultante. Non è obbligatorio che il codice per il glifo fornito sia incluso nel font originale. Il significato del codice passato è che verrà associato all'identificatore del glifo corrispondente nel font risultante. Pertanto, la regola per elaborare ogni coppia passata tramite il parametro dizionario[code, glyph ideitifier] è che solo l'identificatore del glifo verrà prelevato dal font originale e poi collegato al codice corrispondente nel font risultante. Può essere utile quando alcuni codici del primo font confliggono con gli stessi codici del secondo font. |
| [MergeFonts](../../aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Unisce i font in base alle liste di codici carattere fornite. Per creare il font risultante desiderato, basta passare i codici dei simboli dei font originali che si desidera includere nel font risultante. I glifi relativi ai codici forniti saranno trovati automaticamente. Ad esempio, se si desidera includere nel font risultante i glifi relativi alle lettere A e B dal primo font e i glifi relativi alle lettere C e D dal secondo font, basta chiamare questo metodo così: |

### Vedi anche

* namespace [Aspose.Font.TtfHelpers](../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../)


