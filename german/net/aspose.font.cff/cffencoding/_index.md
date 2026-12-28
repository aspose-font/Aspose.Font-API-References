---
title: "Klasse CffEncoding"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Cff.CffEncoding‑Klasse. Repräsentiert die CFF‑Schriftkodierung"
type: docs
weight: 20
url: /de/net/aspose.font.cff/cffencoding/
---
## CffEncoding class

Stellt die CFF‑Font‑Kodierung dar.

```csharp
public class CffEncoding : IFontEncoding, ISupportsNameAddressing
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| [DecodeToGid](../../aspose.font.cff/cffencoding/decodetogid/)(uint) | Liefert die Gid für den übergebenen charCode. Diese Methode ist für CFF‑CIDFonts konzipiert, bei denen charCode einen gültigen CID‑Wert darstellen muss. Eine Glyph‑ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Eine CFF‑Schriftart‑Glyph‑ID kann eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) oder der Klasse ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sein. |
| [DecodeToGidParameterized](../../aspose.font.cff/cffencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametrisierte Dekodiermethode. Nicht unterstützt für CFF‑Schriftarttypen. |
| [Encode](../../aspose.font.cff/cffencoding/encode/)(uint, uint) | Kodiert das Glyph. Nicht unterstützt für CFF-Schrifttypen. |
| [GetNameToCharCodeIndex](../../aspose.font.cff/cffencoding/getnametocharcodeindex/)() | Gibt die Zuordnung von Namen zu Zeichencode‑Kodierung zurück. Hinweis: Der Zeichencode ist kein Unicode. Der Zeichencode ist ein Zeichenindex in der Font‑Kodierung "table". |
| [GetNameToGidIndex](../../aspose.font.cff/cffencoding/getnametogidindex/)() | Gibt die Zuordnung von Namen zu Zeichencode‑Kodierung zurück. Hinweis: Der Zeichencode ist kein Unicode. Der Zeichencode ist ein Zeichenindex in der Font‑Kodierung "table". |
| [GetNameToSidIndex](../../aspose.font.cff/cffencoding/getnametosidindex/)() | Gibt die Zuordnung von Namen zu Zeichencode‑Kodierung zurück. Hinweis: Der Zeichencode ist kein Unicode. Der Zeichencode ist ein Zeichenindex in der Font‑Kodierung "table". |
| [GetSidName](../../aspose.font.cff/cffencoding/getsidname/)(int) | Liefert den Namen für die angegebene SID. |
| [GidToUnicode](../../aspose.font.cff/cffencoding/gidtounicode/)(GlyphId) | Dekodiert Gid zu Unicode. Glyph‑ID ist eine eindeutige Nummer für ein Glyph, das vom Schrifttyp abhängt. CFF‑Font‑Glyph‑ID kann eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) oder der Klasse ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sein. |
| [UnicodeToGid](../../aspose.font.cff/cffencoding/unicodetogid/)(uint) | Dekodiert ein Unicode und gibt die Glyph‑ID zurück. Glyph‑ID ist eine eindeutige Nummer für ein Glyph, das vom Schrifttyp abhängt. CFF‑Font‑Glyph‑ID kann eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) oder der Klasse ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sein. |

### Siehe auch

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


