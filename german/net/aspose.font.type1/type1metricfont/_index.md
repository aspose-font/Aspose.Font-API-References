---
title: "Klasse Type1MetricFont"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Type1.Type1MetricFont‑Klasse. Implementierung einer Type‑1‑Metrikschrift. Diese Type‑1‑Schrift wird ausschließlich anhand von Metriken erstellt. Funktionen zum Abrufen von Glyphen und einige andere, die eine echte Schrift benötigen, sind nicht erlaubt; nicht erlaubte Funktionen werfen die Ausnahme Type1NotSupportedException. Weitere Eigenschaften FontName, Weight, Metrics und Encoding werden aus der Metrikdatei verwendet."
type: docs
weight: 1520
url: /de/net/aspose.font.type1/type1metricfont/
---
## Type1MetricFont class

Type1-Metrik-Schriftimplementierung. Diese type1-Schrift wird ausschließlich mit Metriken erstellt. Funktionen zum Abrufen von Glyphen und einige andere, die eine echte Schrift erfordern, sind nicht erlaubt; nicht erlaubte Funktionen werfen die Ausnahme Type1NotSupportedException. Andere Eigenschaften (FontName, Weight, Metrics und Encoding) werden aus der Metrikdatei verwendet.

```csharp
public class Type1MetricFont : Type1Font
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1metricfont/encoding/) { get; } | Kodierung ist in der Metrikdatei definiert. StandardAdobeEncoding: Die Kodierung wird automatisch befüllt. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Liefert Schriftdefinition. |
| override [FontFamily](../../aspose.font.type1/type1metricfont/fontfamily/) { get; } | Liefert die Schriftfamilie. |
| override [FontName](../../aspose.font.type1/type1metricfont/fontname/) { get; } | Liefert den Schriftartnamen. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Liefert Schriftnamen. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Liefert Speicherfunktionalität für Schrift. |
| override [FontStyle](../../aspose.font.type1/type1metricfont/fontstyle/) { get; } | Liefert Schriftstil. Dies ist ein berechneter Wert, der in einem verallgemeinerten Typ dargestellt wird. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Liest den Schrifttyp. Gibt den Wert FontType.Type1 zurück. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Schriftzeichen-Zugriff. Ruft Glyphen und Glyphenkennungen ab. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Spezifikation des Glyph-ID-Typs. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Liefert Schriftmetriken. |
| override [NumGlyphs](../../aspose.font.type1/type1metricfont/numglyphs/) { get; } | Liefert die Anzahl der Glyphen in der Schrift. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Gibt PostScript-Schriftartnamen zurück. |
| override [Style](../../aspose.font.type1/type1metricfont/style/) { get; } | Liefert den Schriftstil. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/)(FontType) | Konvertiert die Schriftart in ein anderes Format. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Konvertiert die Schriftart in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1metricfont/getallglyphids/)() | Gibt alle Glyph‑IDs zurück, die in der Schrift verfügbar sind. Nicht unterstützt für den Typ `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid)(GlyphId) | Gibt die Glyph anhand ihrer Glyph‑ID zurück. Nicht unterstützt für den Typ `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid_1)(string) | Gibt die Glyph anhand ihrer Glyph‑ID zurück. Nicht unterstützt für den Typ `Type1MetricFont`. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/)(uint) | Gibt das Glyph anhand der Glyph‑ID zurück. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Liefert die Glyph‑Darstellung für Text. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Speichert die Schriftart im Originalformat. |
| virtual [Save](../../aspose.font/font/save/)(string) | Speichert die Schriftart im Originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Speichert die Schriftart im angegebenen Format. |

## Beispiele

Hinweis: Wenn die Metrikdatei die Kodierung als "FontSpecific" definiert, sollte der Benutzer die spezifische Kodierung wie folgt bereitstellen:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Siehe auch

* class [Type1Font](../type1font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


