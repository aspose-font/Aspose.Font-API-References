---
title: "Classe Type1MetricFont"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Classe Aspose.Font.Type1.Type1MetricFont. Implementazione di font metrici Type1. Questo font type1 è creato utilizzando solo le metriche. Le funzioni di recupero dei glifi e altre che richiedono un font reale non sono consentite; le funzioni non consentite generano l'eccezione Type1NotSupportedException. Altre proprietà FontName, Weight, Metrics e Encoding sono prelevate dal file di metriche."
type: docs
weight: 1520
url: /it/net/aspose.font.type1/type1metricfont/
---
## Type1MetricFont class

Implementazione del font metriche Type1. Questo font type1 è creato utilizzando solo le metriche. Le funzioni di recupero dei glifi e altre che richiedono un font reale non sono consentite; le funzioni non consentite generano l'eccezione Type1NotSupportedException. Altre proprietà (FontName, Weight, Metrics e Encoding) sono prelevate dal file di metriche.

```csharp
public class Type1MetricFont : Type1Font
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1metricfont/encoding/) { get; } | La codifica è definita nel file di metriche. StandardAdobeEncoding: la codifica viene popolata automaticamente. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Ottiene la definizione del font. |
| override [FontFamily](../../aspose.font.type1/type1metricfont/fontfamily/) { get; } | Ottiene la famiglia del Font. |
| override [FontName](../../aspose.font.type1/type1metricfont/fontname/) { get; } | Ottiene il nome del Font. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Ottiene i nomi del font. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Ottiene la funzionalità di salvataggio del font. |
| override [FontStyle](../../aspose.font.type1/type1metricfont/fontstyle/) { get; } | Ottiene lo stile del font. Questo è un valore calcolato e rappresentato in tipo generalizzato. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Ottiene il tipo di Font. Restituisce il valore FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accessorio di glifi del font. Recupera i glifi e gli identificatori dei glifi. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Specificazione del tipo di ID del glifo. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Ottiene le metriche del font. |
| override [NumGlyphs](../../aspose.font.type1/type1metricfont/numglyphs/) { get; } | Ottiene il numero di glifi nel font. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Ottiene i nomi postscript del Font. |
| override [Style](../../aspose.font.type1/type1metricfont/style/) { get; } | Ottiene lo stile del Font. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/)(FontType) | Converte il Font in un altro formato. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Converte il font in un altro formato utilizzando le opzioni di conversione specificate. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1metricfont/getallglyphids/)() | Restituisce tutti gli ID dei glifi disponibili nel Font. Non supportato per il tipo `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid)(GlyphId) | Restituisce il glifo per ID glifo. Non supportato per il tipo `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid_1)(string) | Restituisce il glifo per ID glifo. Non supportato per il tipo `Type1MetricFont`. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/)(uint) | Restituisce il glifo per ID glifo. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Ottiene la rappresentazione dei glifi per il testo. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Salva il Font nel formato originale. |
| virtual [Save](../../aspose.font/font/save/)(string) | Salva il Font nel formato originale. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Salva il Font nel formato specificato. |

## Esempi

Nota: se il file di metriche definisce la codifica come "FontSpecific", l'utente deve fornire la codifica specifica nel modo seguente:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Vedi anche

* class [Type1Font](../type1font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


