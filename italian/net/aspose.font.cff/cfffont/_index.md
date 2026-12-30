---
title: "Classe CffFont"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Cff.CffFont. Rappresenta Compact Font Format CFF"
type: docs
weight: 30
url: /it/net/aspose.font.cff/cfffont/
---
## CffFont class

Rappresenta il Compact Font Format (CFF).

```csharp
public class CffFont : Font
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [CommonFontsSettings](../../aspose.font.cff/cfffont/commonfontssettings/) { get; set; } | Ottiene/imposta le impostazioni comuni ai font CFF. Queste impostazioni sono usate in diversi scenari e possono essere modificate per ogni singolo font. |
| override [Encoding](../../aspose.font.cff/cfffont/encoding/) { get; } | Ottiene la codifica del font. |
| override [FontDefinition](../../aspose.font.cff/cfffont/fontdefinition/) { get; } | Ottiene la definizione del font. |
| override [FontFamily](../../aspose.font.cff/cfffont/fontfamily/) { get; set; } | Ottiene la famiglia del Font. Il setter della famiglia del Font non è ancora implementato. |
| override [FontName](../../aspose.font.cff/cfffont/fontname/) { get; set; } | Ottiene o imposta il nome del Font face. |
| override [FontNames](../../aspose.font.cff/cfffont/fontnames/) { get; } | Ottieni i nomi del Font. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Ottiene la funzionalità di salvataggio del font. |
| override [FontStyle](../../aspose.font.cff/cfffont/fontstyle/) { get; } | Ottiene lo stile del font. Questo è un valore calcolato e rappresentato in tipo generalizzato. |
| override [FontType](../../aspose.font.cff/cfffont/fonttype/) { get; } | Ottiene il tipo di Font. Restituisce il valore FontType.CFF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accessorio di glifi del font. Recupera i glifi e gli identificatori dei glifi. |
| override [GlyphIdType](../../aspose.font.cff/cfffont/glyphidtype/) { get; } | Ottiene la specifica del tipo di ID del glifo. |
| [IsCidKeyedFont](../../aspose.font.cff/cfffont/iscidkeyedfont/) { get; } | Ottiene il valore che indica che il Font è cid-keyed. |
| override [Metrics](../../aspose.font.cff/cfffont/metrics/) { get; } | Ottiene le metriche del font. |
| override [NumGlyphs](../../aspose.font.cff/cfffont/numglyphs/) { get; } | Ottiene il numero di glifi nel font. |
| override [PostscriptNames](../../aspose.font.cff/cfffont/postscriptnames/) { get; } | Ottiene i nomi postscript del Font. |
| override [Style](../../aspose.font.cff/cfffont/style/) { get; set; } | Ottiene o imposta lo stile del Font. Questo è un valore stringa grezzo fornito dal file Font. |
| [TopDictDataProvider](../../aspose.font.cff/cfffont/topdictdataprovider/) { get; } | Ottiene l'accessor per il primo DICT di livello superiore nella struttura Top DICT INDEX. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Convert](../../aspose.font.cff/cfffont/convert/#convert_1)(FontType) | Converte il Font in un altro formato. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Converte il font in un altro formato utilizzando le opzioni di conversione specificate. |
| override [GetAllGlyphIds](../../aspose.font.cff/cfffont/getallglyphids/)() | Restituisce un array di tutti gli ID glifo, disponibili nel Font. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di font. L'ID glifo del Font CFF può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| override [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid)(GlyphId) | Restituisce il glifo per ID glifo. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di font. L'ID glifo del Font CFF può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_1)(string) | Restituisce il glifo per nome glifo. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_2)(uint) | Restituisce il glifo per ID glifo. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Ottiene la rappresentazione dei glifi per il testo. |
| [GetIndexDataProvider](../../aspose.font.cff/cfffont/getindexdataprovider/)(CffIndexProviderType) | Ottiene il provider per il tipo di struttura CFF INDEX specificato. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Salva il Font nel formato originale. |
| virtual [Save](../../aspose.font/font/save/)(string) | Salva il Font nel formato originale. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Salva il Font nel formato specificato. |

### Vedi anche

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


