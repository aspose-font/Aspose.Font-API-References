---
title: "IFontEncoding.UnicodeToGid"
second_title: "Aspose.Font für .NET API-Referenz"
description: "IFontEncoding-Methode. Dekodiert ein Unicode und gibt die Glyphen-ID zurück. Die Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Schriftarttyp abhängt. Zum Beispiel ist die ID von Type1 ein Glyphenname, eine Instanz der Klasse GlyphStringId. Die ID von TTF ist ein Integer-Index, eine Instanz der Klasse GlyphUInt32Id."
type: docs
weight: 50
url: /de/net/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding.UnicodeToGid method

Dekodiert ein Unicode und gibt die Glyphen-ID zurück. Die Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Schriftarttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyphenname, eine Instanz der ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/))‑Klasse. Die ID von TTF ist ein Integer‑Index, eine Instanz der ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/))‑Klasse.

```csharp
public GlyphId UnicodeToGid(uint unicode)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| unicode | UInt32 | Unicode, um den Glyphen-Identifikator zu erhalten. |

### Rückgabewert

Glyphen-Identifikator, der dem übergebenen Unicode entspricht.

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


