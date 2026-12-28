---
title: "IFontEncoding.GidToUnicode"
second_title: "Aspose.Font für .NET API-Referenz"
description: "IFontEncoding-Methode. Dekodiert Gid zu Unicode. Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Fonttyp abhängt. Zum Beispiel ist die ID von Type1s ein Glyph-Name, eine Instanz der Klasse GlyphStringId. Die ID von TTFs ist ein int‑Index, eine Instanz der Klasse GlyphUInt32Id class"
type: docs
weight: 40
url: /de/net/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding.GidToUnicode method

Dekodiert Gid zu Unicode. Glyph‑Id ist eine eindeutige Nummer für ein Glyph, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyph‑Name, eine Instanz der Klasse ([`GlyphStringId`](../../../aspose.font/glyphstringid/)) . Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse ([`GlyphUInt32Id`](../../../aspose.font/glyphuint32id/)) .

```csharp
public uint GidToUnicode(GlyphId gid)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| gid | GlyphId | Glyph-Identifikator des zu dekodierenden Symbols. |

### Rückgabewert

Unicode-Wert, der zur übergebenen Glyph-ID gehört.

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


