---
title: "Klasse Font"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Font Klasse. Stellt die Basis-Font-Klasse dar"
type: docs
weight: 310
url: /de/net/aspose.font/font/
---
## Font class

Stellt die Basis‑Font‑Klasse dar.

```csharp
public abstract class Font : IFont, IFontSaver, IGlyphAccessor
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| abstract [Encoding](../../aspose.font/font/encoding/) { get; } | Liefert Schriftkodierung. |
| abstract [FontDefinition](../../aspose.font/font/fontdefinition/) { get; } | Liefert Schriftdefinition. |
| abstract [FontFamily](../../aspose.font/font/fontfamily/) { get; set; } | Liefert oder setzt Schriftfamilie. |
| abstract [FontName](../../aspose.font/font/fontname/) { get; set; } | Liefert oder setzt Schriftartnamen. |
| abstract [FontNames](../../aspose.font/font/fontnames/) { get; } | Liefert Schriftnamen. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Liefert Speicherfunktionalität für Schrift. |
| abstract [FontStyle](../../aspose.font/font/fontstyle/) { get; } | Liefert Schriftstil. Dies ist ein berechneter Wert, der in einem verallgemeinerten Typ dargestellt wird. |
| abstract [FontType](../../aspose.font/font/fonttype/) { get; } | Ermittelt den Font-Typ. Type1, TrueType usw. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Schriftzeichen-Zugriff. Ruft Glyphen und Glyphenkennungen ab. |
| abstract [GlyphIdType](../../aspose.font/font/glyphidtype/) { get; } | Glyph-ID-Typenspezifikation. Für Verbraucher, die den tatsächlichen Typ von 'bytes[]' kennen müssen. |
| abstract [Metrics](../../aspose.font/font/metrics/) { get; } | Liefert Schriftmetriken. |
| abstract [NumGlyphs](../../aspose.font/font/numglyphs/) { get; } | Liefert die Anzahl der Glyphen in der Schrift. |
| abstract [PostscriptNames](../../aspose.font/font/postscriptnames/) { get; } | Gibt PostScript-Schriftartnamen zurück. |
| abstract [Style](../../aspose.font/font/style/) { get; set; } | Liefert oder setzt Schriftstil. Dies ist ein Rohzeichenkettenwert, der von der Schriftdatei bereitgestellt wird. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [Open](../../aspose.font/font/open/#open_3)(FontDefinition) | Öffnet eine Schriftart unter Verwendung eines FontDefinition-Objekts. |
| static [Open](../../aspose.font/font/open/#open_1)(FontType, byte[]) | Öffnet eine Schriftart unter Verwendung von Schriftarttyp und Byte-Array der Schriftartdaten. |
| static [Open](../../aspose.font/font/open/#open)(FontType, StreamSource) | Öffnet eine Schriftart unter Verwendung von Schriftarttyp und Stream-Quelle. |
| static [Open](../../aspose.font/font/open/#open_2)(FontType, string) | Öffnet eine Schriftart, wobei Schriftarttyp und Schriftdateiname verwendet werden. |
| abstract [Convert](../../aspose.font/font/convert/#convert_1)(FontType) | Konvertiert die Schriftart in ein anderes Format. |
| virtual [Convert](../../aspose.font/font/convert/#convert)(FontType, ConversionOptions) | Konvertiert die Schriftart in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen. |
| abstract [GetAllGlyphIds](../../aspose.font/font/getallglyphids/)() | Gibt alle Glyph-IDs zurück, die im Font verfügbar sind. Eine Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Font-Typ abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyph-Name, eine Instanz der ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) Klasse. Die ID von TTF ist ein int-Index, eine Instanz der ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) Klasse. |
| abstract [GetGlyphById](../../aspose.font/font/getglyphbyid/)(GlyphId) | Gibt ein Glyph anhand seiner Glyph-ID zurück. Eine Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Font-Typ abhängt. GlyphId – abgeleitetes Objekt. Zum Beispiel: Die ID von Type1 ist ein Glyph-Name, eine Instanz der ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) Klasse. Die ID von TTF ist ein int-Index, eine Instanz der ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) Klasse. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Liefert die Glyph‑Darstellung für Text. |
| virtual [Save](../../aspose.font/font/save/#save)(Stream) | Speichert die Schriftart im Originalformat. |
| virtual [Save](../../aspose.font/font/save/#save_1)(string) | Speichert die Schriftart im Originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Speichert die Schriftart im angegebenen Format. |

### Siehe auch

* interface [IFont](../ifont/)
* interface [IFontSaver](../ifontsaver/)
* interface [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


