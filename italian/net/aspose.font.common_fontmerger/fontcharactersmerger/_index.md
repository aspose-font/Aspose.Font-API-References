---
title: "Classe FontCharactersMerger"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Common_FontMerger.FontCharactersMerger. Dichiarazione della funzionalità per unire font di tipi diversi. È necessaria una coppia di font per l'operazione di fusione. Un font di questa coppia è considerato primario. Significa che molte caratteristiche relative al font finale unito, come la struttura di codifica delle metriche e altre, saranno prese da questo font primario. L'altro font della coppia, secondario, fornisce solo i glifi per il font finale unito."
type: docs
weight: 150
url: /it/net/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class

Dichiara la funzionalità per unire font di tipi diversi. È necessario una coppia di font per l'operazione di unione. Un font di questa coppia è considerato primario. Ciò significa che molte caratteristiche, relative al font finale unito, come metriche, struttura di codifica e altre, saranno prese da questo font primario. L'altro font della coppia (secondario) fornisce solo i glifi per il font finale unito.

```csharp
public abstract class FontCharactersMerger
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| abstract [PrimaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/primaryfont/) { get; } | Ottiene il font primario. |
| abstract [SecondaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/secondaryfont/) { get; } | Ottiene il font secondario. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Unisce i font in base alle liste di glifi fornite. Cerca un codice carattere per ogni glifo fornito e aggiunge il codice carattere trovato con il glifo corrispondente nel nuovo font risultante. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Questa versione del metodo è progettata per i casi in cui si desidera impostare esplicitamente i codici carattere per i glifi nel font risultante. Non è obbligatorio che il codice per il glifo fornito sia incluso nel font originale. Il significato del codice passato è che verrà associato all'identificatore del glifo corrispondente nel font risultante. Pertanto, la regola per elaborare ogni coppia passata tramite il parametro dizionario[code, glyph ideitifier] è che solo l'identificatore del glifo verrà prelevato dal font originale e poi collegato al codice corrispondente nel font risultante. Può essere utile quando alcuni codici del primo font confliggono con gli stessi codici del secondo font. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Unisce i font in base alle liste di codici carattere fornite. Per creare il font risultante desiderato, basta passare i codici dei simboli dei font originali che si desidera includere nel font risultante. I glifi relativi ai codici forniti saranno trovati automaticamente. Ad esempio, se si desidera includere nel font risultante i glifi relativi alle lettere A e B dal primo font e i glifi relativi alle lettere C e D dal secondo font, basta chiamare questo metodo così: |

### Vedi anche

* namespace [Aspose.Font.Common_FontMerger](../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../)


