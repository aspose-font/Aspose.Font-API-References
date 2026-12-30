---
title: "Classe Font"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Font. Rappresenta la classe Font di base"
type: docs
weight: 310
url: /it/net/aspose.font/font/
---
## Font class

Rappresenta la classe base Font.

```csharp
public abstract class Font : IFont, IFontSaver, IGlyphAccessor
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| abstract [Encoding](../../aspose.font/font/encoding/) { get; } | Ottiene la codifica del font. |
| abstract [FontDefinition](../../aspose.font/font/fontdefinition/) { get; } | Ottiene la definizione del font. |
| abstract [FontFamily](../../aspose.font/font/fontfamily/) { get; set; } | Ottiene o imposta la famiglia del font. |
| abstract [FontName](../../aspose.font/font/fontname/) { get; set; } | Ottiene o imposta il nome del font. |
| abstract [FontNames](../../aspose.font/font/fontnames/) { get; } | Ottiene i nomi del font. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Ottiene la funzionalità di salvataggio del font. |
| abstract [FontStyle](../../aspose.font/font/fontstyle/) { get; } | Ottiene lo stile del font. Questo è un valore calcolato e rappresentato in tipo generalizzato. |
| abstract [FontType](../../aspose.font/font/fonttype/) { get; } | Restituisce il tipo di Font. Type1, TrueType ecc. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accessorio di glifi del font. Recupera i glifi e gli identificatori dei glifi. |
| abstract [GlyphIdType](../../aspose.font/font/glyphidtype/) { get; } | Specificazione del tipo di ID glifo. Per i consumatori che hanno bisogno di conoscere il tipo reale di 'bytes[]'. |
| abstract [Metrics](../../aspose.font/font/metrics/) { get; } | Ottiene le metriche del font. |
| abstract [NumGlyphs](../../aspose.font/font/numglyphs/) { get; } | Ottiene il numero di glifi nel font. |
| abstract [PostscriptNames](../../aspose.font/font/postscriptnames/) { get; } | Ottiene i nomi postscript del Font. |
| abstract [Style](../../aspose.font/font/style/) { get; set; } | Ottiene o imposta lo stile del font. Questo è un valore stringa grezzo fornito dal file del font. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Open](../../aspose.font/font/open/#open_3)(FontDefinition) | Apre un font, utilizzando l'oggetto FontDefinition. |
| static [Open](../../aspose.font/font/open/#open_1)(FontType, byte[]) | Apre un font, utilizzando il tipo di font e l'array di byte dei dati del font. |
| static [Open](../../aspose.font/font/open/#open)(FontType, StreamSource) | Apre un font, utilizzando il tipo di font e la sorgente dello stream. |
| static [Open](../../aspose.font/font/open/#open_2)(FontType, string) | Apre un font, utilizzando il tipo di font e il nome del file del font. |
| abstract [Convert](../../aspose.font/font/convert/#convert_1)(FontType) | Converte il Font in un altro formato. |
| virtual [Convert](../../aspose.font/font/convert/#convert)(FontType, ConversionOptions) | Converte il font in un altro formato utilizzando le opzioni di conversione specificate. |
| abstract [GetAllGlyphIds](../../aspose.font/font/getallglyphids/)() | Restituisce tutti gli ID glifo disponibili nel Font. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di font. Ad esempio: l'ID di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| abstract [GetGlyphById](../../aspose.font/font/getglyphbyid/)(GlyphId) | Restituisce il glifo per ID glifo. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di font. GlyphId - oggetto derivato. Ad esempio: l'ID di Type1 è un nome di glifo, istanza della classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Ottiene la rappresentazione dei glifi per il testo. |
| virtual [Save](../../aspose.font/font/save/#save)(Stream) | Salva il Font nel formato originale. |
| virtual [Save](../../aspose.font/font/save/#save_1)(string) | Salva il Font nel formato originale. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Salva il Font nel formato specificato. |

### Vedi anche

* interface [IFont](../ifont/)
* interface [IFontSaver](../ifontsaver/)
* interface [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


