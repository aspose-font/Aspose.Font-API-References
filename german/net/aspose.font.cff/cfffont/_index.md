---
title: "Klasse CffFont"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Cff.CffFont Klasse. Stellt das Compact Font Format CFF dar"
type: docs
weight: 30
url: /de/net/aspose.font.cff/cfffont/
---
## CffFont class

Stellt das Compact Font Format (CFF) dar.

```csharp
public class CffFont : Font
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CommonFontsSettings](../../aspose.font.cff/cfffont/commonfontssettings/) { get; set; } | Liest/legt Einstellungen fest, die für CFF-Schriften gemeinsam sind. Diese Einstellungen werden in verschiedenen Szenarien verwendet und können für jede einzelne Schrift geändert werden. |
| override [Encoding](../../aspose.font.cff/cfffont/encoding/) { get; } | Liefert Schriftkodierung. |
| override [FontDefinition](../../aspose.font.cff/cfffont/fontdefinition/) { get; } | Liefert Schriftdefinition. |
| override [FontFamily](../../aspose.font.cff/cfffont/fontfamily/) { get; set; } | Liest die Schriftfamilie. Der Setter für die Schriftfamilie ist noch nicht implementiert. |
| override [FontName](../../aspose.font.cff/cfffont/fontname/) { get; set; } | Liest oder legt den Schriftartnamen fest. |
| override [FontNames](../../aspose.font.cff/cfffont/fontnames/) { get; } | Schriftartnamen abrufen. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Liefert Speicherfunktionalität für Schrift. |
| override [FontStyle](../../aspose.font.cff/cfffont/fontstyle/) { get; } | Liefert Schriftstil. Dies ist ein berechneter Wert, der in einem verallgemeinerten Typ dargestellt wird. |
| override [FontType](../../aspose.font.cff/cfffont/fonttype/) { get; } | Gibt den Schriftarttyp zurück. Gibt den Wert FontType.CFF zurück. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Schriftzeichen-Zugriff. Ruft Glyphen und Glyphenkennungen ab. |
| override [GlyphIdType](../../aspose.font.cff/cfffont/glyphidtype/) { get; } | Liefert Glyphen-ID-Typenspezifikation. |
| [IsCidKeyedFont](../../aspose.font.cff/cfffont/iscidkeyedfont/) { get; } | Gibt den Wert zurück, der anzeigt, dass die Schriftart CID-basiert ist. |
| override [Metrics](../../aspose.font.cff/cfffont/metrics/) { get; } | Liefert Schriftmetriken. |
| override [NumGlyphs](../../aspose.font.cff/cfffont/numglyphs/) { get; } | Liefert die Anzahl der Glyphen in der Schrift. |
| override [PostscriptNames](../../aspose.font.cff/cfffont/postscriptnames/) { get; } | Gibt PostScript-Schriftartnamen zurück. |
| override [Style](../../aspose.font.cff/cfffont/style/) { get; set; } | Liest oder setzt den Schriftstil. Dies ist ein Rohzeichenfolgenwert, der von der Schriftdatei bereitgestellt wird. |
| [TopDictDataProvider](../../aspose.font.cff/cfffont/topdictdataprovider/) { get; } | Liefert den Zugriff auf das erste DICT der obersten Ebene in der Top DICT INDEX-Struktur. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Convert](../../aspose.font.cff/cfffont/convert/#convert_1)(FontType) | Konvertiert die Schriftart in ein anderes Format. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Konvertiert die Schriftart in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen. |
| override [GetAllGlyphIds](../../aspose.font.cff/cfffont/getallglyphids/)() | Gibt ein Array aller Glyph‑IDs zurück, die in der Schriftart verfügbar sind. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Eine CFF‑Schriftart‑Glyph‑ID kann eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) oder der Klasse ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sein. |
| override [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid)(GlyphId) | Gibt das Glyph anhand der Glyph‑ID zurück. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Eine CFF‑Schriftart‑Glyph‑ID kann eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) oder der Klasse ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sein. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_1)(string) | Gibt das Glyph anhand des Glyph‑Namens zurück. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_2)(uint) | Gibt das Glyph anhand der Glyph‑ID zurück. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Liefert die Glyph‑Darstellung für Text. |
| [GetIndexDataProvider](../../aspose.font.cff/cfffont/getindexdataprovider/)(CffIndexProviderType) | Liefert den Anbieter für den angegebenen CFF‑INDEX-Strukturtyp. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Speichert die Schriftart im Originalformat. |
| virtual [Save](../../aspose.font/font/save/)(string) | Speichert die Schriftart im Originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Speichert die Schriftart im angegebenen Format. |

### Siehe auch

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


