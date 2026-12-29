---
title: "TtfEncoding.DecodeToGid"
second_title: "Aspose.Font für .NET API-Referenz"
description: "TtfEncoding-Methode. Die DecodeToGlyphId-Implementierung für TTF-Schriften findet die Unicode-Tabelle und gibt die Glyphen-ID für das Unicode-Zeichen zurück. Die Glyphen-ID ist eine eindeutige Nummer für ein Glyph, die vom Schrifttyp abhängt. Zum Beispiel ist die ID von Type1 ein Glyphenname, eine Instanz der Klasse GlyphStringId. Die ID von TTF ist ein Integer-Index, eine Instanz der Klasse GlyphUInt32Id."
type: docs
weight: 10
url: /de/net/aspose.font.ttf/ttfencoding/decodetogid/
---
## TtfEncoding.DecodeToGid method

Die DecodeToGlyphId-Implementierung der TTF-Schrift findet die Unicode-Tabelle und gibt die Glyphen-ID für das Unicode-Zeichen zurück. Die Glyphen-ID ist eine eindeutige Nummer für ein Glyph, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyphenname, eine Instanz der ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) Klasse. Die ID von TTF ist ein Integer-Index, eine Instanz der ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) Klasse.

```csharp
public GlyphId DecodeToGid(uint unicode)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| unicode | UInt32 | Zeichencode, um den Glyphen-Identifikator zu erhalten. |

### Rückgabewert

Glyphen-Identifikator, der dem übergebenen Zeichencode entspricht.

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


