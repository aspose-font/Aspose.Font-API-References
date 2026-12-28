---
title: "Klasse Type1Font"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Type1.Type1Font‑Klasse. Stellt eine Type1‑Schriftart dar"
type: docs
weight: 1500
url: /de/net/aspose.font.type1/type1font/
---
## Type1Font class

Stellt Type1 Font dar.

```csharp
public class Type1Font : Font
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1font/encoding/) { get; } | Liefert Schriftkodierung. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Liefert Schriftdefinition. |
| override [FontFamily](../../aspose.font.type1/type1font/fontfamily/) { get; set; } | Liest die Schriftfamilie. Der Setter für die Schriftfamilie ist noch nicht implementiert. |
| override [FontName](../../aspose.font.type1/type1font/fontname/) { get; set; } | Liest den Schriftart‑Face‑Namen. Der Setter für den Schriftart‑Face‑Namen ist noch nicht implementiert. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Liefert Schriftnamen. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Liefert Speicherfunktionalität für Schrift. |
| override [FontStyle](../../aspose.font.type1/type1font/fontstyle/) { get; } | Liefert Schriftstil. Dies ist ein berechneter Wert, der in einem verallgemeinerten Typ dargestellt wird. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Liest den Schrifttyp. Gibt den Wert FontType.Type1 zurück. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Schriftzeichen-Zugriff. Ruft Glyphen und Glyphenkennungen ab. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Spezifikation des Glyph-ID-Typs. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Liefert Schriftmetriken. |
| override [NumGlyphs](../../aspose.font.type1/type1font/numglyphs/) { get; } | Liefert die Anzahl der Glyphen in der Schrift. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Gibt PostScript-Schriftartnamen zurück. |
| override [Style](../../aspose.font.type1/type1font/style/) { get; set; } | Liest den Schriftstil. Dies ist ein Roh‑String‑Wert, der von der Schriftdatei bereitgestellt wird. Der Setter für Style ist noch nicht implementiert. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/#convert_1)(FontType) | Konvertiert die Schriftart in ein anderes Format. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Konvertiert die Schriftart in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1font/getallglyphids/)() | Gibt ein Array aller Glyph‑IDs zurück, die in der Schriftart verfügbar sind. Glyph‑ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Die Glyph‑ID einer Type1‑Schriftart kann eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) oder der Klasse ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) sein. |
| override [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid)(GlyphId) | Gibt die Glyphe anhand der Glyph‑ID zurück. Glyph‑ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Die Glyph‑ID einer Type1‑Schriftart kann eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) oder der Klasse ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) sein. |
| virtual [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_1)(string) | Gibt das Glyph anhand der Glyph‑ID zurück. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_2)(uint) | Gibt das Glyph anhand der Glyph‑ID zurück. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Liefert die Glyph‑Darstellung für Text. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Speichert die Schriftart im Originalformat. |
| virtual [Save](../../aspose.font/font/save/)(string) | Speichert die Schriftart im Originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Speichert die Schriftart im angegebenen Format. |

### Siehe auch

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


