---
title: "Klass Type1MetricFont"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.Type1.Type1MetricFont-klass. Type1-metrisk typsnittimplementation. Detta type1-typsnitt skapas enbart med hjälp av metrik. Funktioner för hämtning av glyphs och vissa andra som kräver ett riktigt typsnitt är inte tillåtna; otillåtna funktioner kastar undantaget Type1NotSupportedException. Övriga egenskaper FontName, Weight, Metrics och Encoding hämtas från metrikfilen."
type: docs
weight: 1520
url: /sv/net/aspose.font.type1/type1metricfont/
---
## Type1MetricFont class

Type1-måtttypsnittimplementation. Detta type1-typsnitt skapas endast med hjälp av mått. Funktioner för hämtning av glyfer och vissa andra som kräver ett riktigt typsnitt är inte tillåtna, otillåtna funktioner kastar undantaget Type1NotSupportedException. Andra egenskaper (FontName, Weight, Metrics och Encoding) används från måttfilen.

```csharp
public class Type1MetricFont : Type1Font
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1metricfont/encoding/) { get; } | Kodning definieras i metrikfilen. StandardAdobeEncoding: kodningen fylls i automatiskt. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Hämtar Font‑definition. |
| override [FontFamily](../../aspose.font.type1/type1metricfont/fontfamily/) { get; } | Hämtar teckensnittsfamilj. |
| override [FontName](../../aspose.font.type1/type1metricfont/fontname/) { get; } | Hämtar teckensnittsnamn. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Hämtar Font‑namn. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Hämtar Font‑sparfunktion. |
| override [FontStyle](../../aspose.font.type1/type1metricfont/fontstyle/) { get; } | Hämtar Font‑stil. Detta är ett värde som beräknas och representeras i en generaliserad typ. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Hämtar teckensnittstyp. Returnerar värdet FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Font‑glyph‑åtkomst. Hämtar glyphs och glyph‑identifierare. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Specifikation av glyfid-typ. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Hämtar Font‑metrik. |
| override [NumGlyphs](../../aspose.font.type1/type1metricfont/numglyphs/) { get; } | Hämtar antalet glyphs i Font. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Hämtar PostScript Font‑namn. |
| override [Style](../../aspose.font.type1/type1metricfont/style/) { get; } | Hämtar teckensnittsstil. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/)(FontType) | Konverterar Font till ett annat format. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Konverterar font till ett annat format med de angivna konverteringsalternativen. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1metricfont/getallglyphids/)() | Returnerar alla glyph‑id:n, tillgängliga i teckensnittet. Stöds inte för `Type1MetricFont`‑typen. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid)(GlyphId) | Returnerar glyph efter glyph‑id. Stöds inte för `Type1MetricFont`‑typen. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid_1)(string) | Returnerar glyph efter glyph‑id. Stöds inte för `Type1MetricFont`‑typen. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/)(uint) | Returnerar glyph efter glyph‑id. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Hämtar glyfrepresentation för text. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Sparar Font i originalformat. |
| virtual [Save](../../aspose.font/font/save/)(string) | Sparar Font i originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Sparar Font i angivet format. |

## Exempel

Obs: Om metrikfilen definierar Encoding som "FontSpecific" bör användaren tillhandahålla den specifika kodningen på följande sätt:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Se även

* class [Type1Font](../type1font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


