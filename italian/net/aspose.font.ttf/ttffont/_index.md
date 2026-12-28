---
title: "Classe TtfFont"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Ttf.TtfFont. Rappresenta il font TrueType TTF"
type: docs
weight: 910
url: /it/net/aspose.font.ttf/ttffont/
---
## TtfFont class

Rappresenta il font TrueType (TTF).

```csharp
public class TtfFont : Font
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [CffFont](../../aspose.font.ttf/ttffont/cfffont/) { get; } | Ottiene il font CFF se presente. |
| override [Encoding](../../aspose.font.ttf/ttffont/encoding/) { get; } | Ottiene la codifica del font. |
| override [FontDefinition](../../aspose.font.ttf/ttffont/fontdefinition/) { get; } | Ottiene la definizione del font. |
| override [FontFamily](../../aspose.font.ttf/ttffont/fontfamily/) { get; set; } | Ottiene o imposta la famiglia del font. |
| override [FontName](../../aspose.font.ttf/ttffont/fontname/) { get; set; } | Ottiene o imposta il nome del font. |
| override [FontNames](../../aspose.font.ttf/ttffont/fontnames/) { get; } | Ottiene i nomi del font. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Ottiene la funzionalità di salvataggio del font. |
| override [FontStyle](../../aspose.font.ttf/ttffont/fontstyle/) { get; } | Ottiene lo stile del font. Questo è un valore calcolato e rappresentato in tipo generalizzato. |
| override [FontType](../../aspose.font.ttf/ttffont/fonttype/) { get; } | Ottiene il tipo di font. Restituisce il valore FontType.TTF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accessorio di glifi del font. Recupera i glifi e gli identificatori dei glifi. |
| override [GlyphIdType](../../aspose.font.ttf/ttffont/glyphidtype/) { get; } | Ottiene la specifica del tipo di ID del glifo. |
| [IsSymbolic](../../aspose.font.ttf/ttffont/issymbolic/) { get; } | Restituisce true nel caso in cui il font sia simbolico. |
| override [Metrics](../../aspose.font.ttf/ttffont/metrics/) { get; } | Ottiene le metriche del font. |
| override [NumGlyphs](../../aspose.font.ttf/ttffont/numglyphs/) { get; } | Ottiene il numero di glifi nel font. |
| override [PostscriptNames](../../aspose.font.ttf/ttffont/postscriptnames/) { get; } | Ottiene i nomi del font Postscript. |
| override [Style](../../aspose.font.ttf/ttffont/style/) { get; set; } | Ottiene o imposta lo stile del font. Questo è un valore stringa grezzo fornito dal file del font. |
| virtual [TtfTables](../../aspose.font.ttf/ttffont/ttftables/) { get; } | Ottiene le tabelle TTF. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert_2)(FontType) | Converte il Font in un altro formato. |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert)(FontType, ConversionOptions) | Converte il font in un altro formato utilizzando le opzioni di conversione specificate. |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_3)(FontType, ICollection&lt;uint&gt;) | Converte il Font in un altro formato con un set di caratteri limitato |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_1)(FontType, ICollection&lt;uint&gt;, ConversionOptions) | Converte il font in un altro formato con un set di caratteri limitato utilizzando le opzioni di conversione specificate. |
| override [GetAllGlyphIds](../../aspose.font.ttf/ttffont/getallglyphids/)() | Restituisce un array di tutti gli ID glifo disponibili nel Font. L'ID glifo è un numero univoco per un glifo, dipendente dal tipo di font. L'ID glifo del Font TTF può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font/glyphuint32id/)). L'indirizzamento dei glifi per nome (stringa) è supportato per i Font TTF tramite la mappatura della tabella Post. Nel caso di un Font CFF, le strutture CFF sono utilizzate per indirizzare i glifi per nome. |
| override [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid)(GlyphId) | Restituisce il glifo per ID glifo. L'ID glifo è un numero univoco per un glifo, dipendente dal tipo di font. L'ID glifo del Font TTF può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font/glyphuint32id/)). L'indirizzamento dei glifi per nome (stringa) è supportato per i Font TTF tramite la mappatura della tabella Post. Nel caso di un Font CFF, le strutture CFF sono utilizzate per indirizzare i glifi per nome. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_1)(string) | Restituisce il glifo per nome glifo. L'indirizzamento dei glifi per nome (stringa) è supportato per i font TTF tramite la mappatura della tabella Post. Nel caso di un Font CFF, le strutture CFF sono utilizzate per indirizzare i glifi per nome. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_2)(uint) | Restituisce il glifo per ID glifo. |
| virtual [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid)(GlyphId, GlyphIdList) | Recupera un glifo per l'identificatore di glifo fornito e riempie la lista di identificatori di glifo fornita con i componenti di questo glifo. L'ID glifo è un numero univoco per un glifo, dipendente dal tipo di font. L'ID glifo del Font TTF può essere un'istanza della classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../aspose.font/glyphuint32id/)). L'indirizzamento dei glifi per nome (stringa) è supportato per i Font TTF tramite la mappatura della tabella Post. Nel caso di un Font CFF, le strutture CFF sono utilizzate per indirizzare i glifi per nome. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_1)(string, GlyphIdList) | Recupera un glifo per il nome glifo fornito e riempie la lista di identificatori di glifo fornita con i componenti di questo glifo. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_2)(uint, GlyphIdList) | Recupera un glifo per l'indice glifo fornito e riempie la lista di identificatori di glifo fornita con i componenti di questo glifo. |
| override [GetGlyphsForText](../../aspose.font.ttf/ttffont/getglyphsfortext/)(string) | Ottieni la rappresentazione dei glifi per il testo. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Salva il Font nel formato originale. |
| virtual [Save](../../aspose.font/font/save/)(string) | Salva il Font nel formato originale. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Salva il Font nel formato specificato. |

### Vedi anche

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


