---
title: "Classe Type1Font"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Type1.Type1Font. Rappresenta il Font Type1"
type: docs
weight: 1500
url: /it/net/aspose.font.type1/type1font/
---
## Type1Font class

Rappresenta il font Type1.

```csharp
public class Type1Font : Font
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1font/encoding/) { get; } | Ottiene la codifica del font. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Ottiene la definizione del font. |
| override [FontFamily](../../aspose.font.type1/type1font/fontfamily/) { get; set; } | Ottiene la famiglia del Font. Il setter della famiglia del Font non è ancora implementato. |
| override [FontName](../../aspose.font.type1/type1font/fontname/) { get; set; } | Ottiene il nome del Font face. Il setter del nome del Font face non è ancora implementato. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Ottiene i nomi del font. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Ottiene la funzionalità di salvataggio del font. |
| override [FontStyle](../../aspose.font.type1/type1font/fontstyle/) { get; } | Ottiene lo stile del font. Questo è un valore calcolato e rappresentato in tipo generalizzato. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Ottiene il tipo di Font. Restituisce il valore FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accessorio di glifi del font. Recupera i glifi e gli identificatori dei glifi. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Specificazione del tipo di ID del glifo. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Ottiene le metriche del font. |
| override [NumGlyphs](../../aspose.font.type1/type1font/numglyphs/) { get; } | Ottiene il numero di glifi nel font. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Ottiene i nomi postscript del Font. |
| override [Style](../../aspose.font.type1/type1font/style/) { get; set; } | Ottiene lo stile del Font. Questo è un valore stringa grezzo fornito dal file Font. Il setter dello Style non è ancora implementato. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/#convert_1)(FontType) | Converte il Font in un altro formato. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Converte il font in un altro formato utilizzando le opzioni di conversione specificate. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1font/getallglyphids/)() | Restituisce un array di tutti gli id dei glifi disponibili nel Font. L'id del glifo è un numero unico per un glifo, dipendente dal tipo di font. L'id dei glifi del Font Type1 può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| override [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid)(GlyphId) | Restituisce il glifo per id glifo. L'id del glifo è un numero unico per un glifo, dipendente dal tipo di font. L'id dei glifi del Font Type1 può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| virtual [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_1)(string) | Restituisce il glifo per ID glifo. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_2)(uint) | Restituisce il glifo per ID glifo. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Ottiene la rappresentazione dei glifi per il testo. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Salva il Font nel formato originale. |
| virtual [Save](../../aspose.font/font/save/)(string) | Salva il Font nel formato originale. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Salva il Font nel formato specificato. |

### Vedi anche

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


