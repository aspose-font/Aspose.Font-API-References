---
title: "Klasse TtfFont"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Ttf.TtfFont class. Stellt TrueType Font TTF dar"
type: docs
weight: 910
url: /de/net/aspose.font.ttf/ttffont/
---
## TtfFont class

Stellt die TrueType-Schrift (TTF) dar.

```csharp
public class TtfFont : Font
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [CffFont](../../aspose.font.ttf/ttffont/cfffont/) { get; } | Liefert CFF-Schrift, falls vorhanden. |
| override [Encoding](../../aspose.font.ttf/ttffont/encoding/) { get; } | Liefert Schriftkodierung. |
| override [FontDefinition](../../aspose.font.ttf/ttffont/fontdefinition/) { get; } | Liefert Schriftdefinition. |
| override [FontFamily](../../aspose.font.ttf/ttffont/fontfamily/) { get; set; } | Liefert oder setzt Schriftfamilie. |
| override [FontName](../../aspose.font.ttf/ttffont/fontname/) { get; set; } | Liefert oder setzt Schriftartnamen. |
| override [FontNames](../../aspose.font.ttf/ttffont/fontnames/) { get; } | Liefert Schriftnamen. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Liefert Speicherfunktionalität für Schrift. |
| override [FontStyle](../../aspose.font.ttf/ttffont/fontstyle/) { get; } | Liefert Schriftstil. Dies ist ein berechneter Wert, der in einem verallgemeinerten Typ dargestellt wird. |
| override [FontType](../../aspose.font.ttf/ttffont/fonttype/) { get; } | Liefert Schriftart. Gibt den Wert FontType.TTF zurück. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Schriftzeichen-Zugriff. Ruft Glyphen und Glyphenkennungen ab. |
| override [GlyphIdType](../../aspose.font.ttf/ttffont/glyphidtype/) { get; } | Liefert Glyphen-ID-Typenspezifikation. |
| [IsSymbolic](../../aspose.font.ttf/ttffont/issymbolic/) { get; } | Gibt true zurück, falls die Schrift symbolisch ist. |
| override [Metrics](../../aspose.font.ttf/ttffont/metrics/) { get; } | Liefert Schriftmetriken. |
| override [NumGlyphs](../../aspose.font.ttf/ttffont/numglyphs/) { get; } | Liefert die Anzahl der Glyphen in der Schrift. |
| override [PostscriptNames](../../aspose.font.ttf/ttffont/postscriptnames/) { get; } | Liefert Postscript-Schriftnamen. |
| override [Style](../../aspose.font.ttf/ttffont/style/) { get; set; } | Liefert oder setzt Schriftstil. Dies ist ein Rohzeichenkettenwert, der von der Schriftdatei bereitgestellt wird. |
| virtual [TtfTables](../../aspose.font.ttf/ttffont/ttftables/) { get; } | Liefert TTF-Tabellen. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert_2)(FontType) | Konvertiert die Schriftart in ein anderes Format. |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert)(FontType, ConversionOptions) | Konvertiert die Schriftart in ein anderes Format unter Verwendung der angegebenen Konvertierungsoptionen. |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_3)(FontType, ICollection&lt;uint&gt;) | Konvertiert die Schriftart in ein anderes Format mit eingeschränktem Zeichensatz |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_1)(FontType, ICollection&lt;uint&gt;, ConversionOptions) | Konvertiert die Schriftart in ein anderes Format mit eingeschränktem Zeichensatz unter Verwendung der angegebenen Konvertierungsoptionen. |
| override [GetAllGlyphIds](../../aspose.font.ttf/ttffont/getallglyphids/)() | Gibt ein Array aller Glyph‑IDs zurück, die in der Schriftart verfügbar sind. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Eine TTF‑Schriftart‑Glyph‑ID kann eine Instanz der ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) Klasse oder der ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) Klasse sein. Die Namens‑(String‑)Glyph‑Adressierung wird für TTF‑Schriftarten über die Post‑Tabellenzuordnung unterstützt. Im Fall einer CFF‑Schriftart werden die CFF‑Strukturen verwendet, um Glyphs per Name zu adressieren. |
| override [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid)(GlyphId) | Gibt das Glyph anhand der Glyph‑ID zurück. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Eine TTF‑Schriftart‑Glyph‑ID kann eine Instanz der ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) Klasse oder der ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) Klasse sein. Die Namens‑(String‑)Glyph‑Adressierung wird für TTF‑Schriftarten über die Post‑Tabellenzuordnung unterstützt. Im Fall einer CFF‑Schriftart werden die CFF‑Strukturen verwendet, um Glyphs per Name zu adressieren. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_1)(string) | Gibt das Glyph anhand des Glyph‑Namens zurück. Die Namens‑(String‑)Glyph‑Adressierung wird für TTF‑Schriftarten über die Post‑Tabellenzuordnung unterstützt. Im Fall einer CFF‑Schriftart werden die CFF‑Strukturen verwendet, um Glyphs per Name zu adressieren. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_2)(uint) | Gibt das Glyph anhand der Glyph‑ID zurück. |
| virtual [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid)(GlyphId, GlyphIdList) | Liefert ein Glyph anhand der übergebenen Glyph‑Kennung und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Eine TTF‑Schriftart‑Glyph‑ID kann eine Instanz der ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) Klasse oder der ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) Klasse sein. Die Namens‑(String‑)Glyph‑Adressierung wird für TTF‑Schriftarten über die Post‑Tabellenzuordnung unterstützt. Im Fall einer CFF‑Schriftart werden die CFF‑Strukturen verwendet, um Glyphs per Name zu adressieren. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_1)(string, GlyphIdList) | Liefert ein Glyph anhand des übergebenen Glyph‑Namens und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_2)(uint, GlyphIdList) | Liefert ein Glyph anhand des übergebenen Glyph‑Index und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs. |
| override [GetGlyphsForText](../../aspose.font.ttf/ttffont/getglyphsfortext/)(string) | Erhalte die Glyph‑Darstellung für Text. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Speichert die Schriftart im Originalformat. |
| virtual [Save](../../aspose.font/font/save/)(string) | Speichert die Schriftart im Originalformat. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Speichert die Schriftart im angegebenen Format. |

### Siehe auch

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


