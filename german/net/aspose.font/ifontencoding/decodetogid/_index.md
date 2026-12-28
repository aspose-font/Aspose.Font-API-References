---
title: "IFontEncoding.DecodeToGid"
second_title: "Aspose.Font für .NET API-Referenz"
description: "IFontEncoding-Methode. Dekodiert einen Zeichencode und gibt die Glyphen-ID zurück. Die Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Schriftarttyp abhängt. Zum Beispiel ist die ID von Type1 ein Glyphenname, eine Instanz der Klasse GlyphStringId. Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse GlyphUInt32Id. Hinweis: Der Zeichencode ist nicht zwingend ein Unicode. Der Zeichencode ist ein Zeichen‑Index in der Schriftart‑Kodierungstabelle."
type: docs
weight: 10
url: /de/net/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding.DecodeToGid method

Dekodiert einen Zeichencode und gibt die Glyphen-ID zurück. Die Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Schriftarttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyphenname, eine Instanz der ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/))‑Klasse. Die ID von TTF ist ein Integer‑Index, eine Instanz der ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/))‑Klasse. Hinweis: Der Zeichencode ist nicht zwingend ein Unicode. Der Zeichencode ist ein Zeichen‑Index in der Schriftart‑Kodierung \"Tabelle\".

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| charCode | UInt32 | Zeichencode, um den Glyphen-Identifikator zu erhalten. |

### Rückgabewert

Glyph‑Bezeichner bezogen auf den übergebenen charCode.

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


