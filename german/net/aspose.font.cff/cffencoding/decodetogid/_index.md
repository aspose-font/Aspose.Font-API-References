---
title: "CffEncoding.DecodeToGid"
second_title: "Aspose.Font für .NET API-Referenz"
description: "CffEncoding-Methode. Gibt die Gid für den übergebenen charCode zurück. Diese Methode ist für CFF‑CIDFonts konzipiert, bei denen der charCode ein gültiger CID‑Wert sein muss. Die Glyph‑ID ist eine eindeutige Nummer für eine Glyph, die vom Font‑Typ abhängt. Die CFF‑Font‑Glyph‑ID kann eine Instanz der Klasse GlyphStringId oder der Klasse GlyphUInt32Id sein."
type: docs
weight: 10
url: /de/net/aspose.font.cff/cffencoding/decodetogid/
---
## CffEncoding.DecodeToGid method

Gibt die Gid für den übergebenen charCode zurück. Diese Methode ist für CFF‑CIDFonts vorgesehen, bei denen der charCode ein gültiger CID‑Wert sein muss. Die Glyph‑ID ist eine eindeutige Nummer für eine Glyph, die vom Font‑Typ abhängt. Die CFF‑Font‑Glyph‑ID kann eine Instanz der Klasse ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) oder der Klasse ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) sein.

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| charCode | UInt32 | Zeichencode (CID), für den die Glyph‑ID ermittelt werden soll. |

### Rückgabewert

Glyph‑Bezeichner bezogen auf den übergebenen CID.

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [CffEncoding](../)
* namespace [Aspose.Font.Cff](../../../aspose.font.cff/)
* assembly [Aspose.Font](../../../)


