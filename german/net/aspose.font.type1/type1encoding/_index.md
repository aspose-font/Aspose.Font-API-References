---
title: "Klasse Type1Encoding"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Type1.Type1Encoding‑Klasse. Stellt die Type1‑Schriftart‑Kodierung dar"
type: docs
weight: 1490
url: /de/net/aspose.font.type1/type1encoding/
---
## Type1Encoding class

Stellt die Type1-Font-Kodierung dar.

```csharp
public class Type1Encoding : IFontEncoding, ISupportsNameAddressing
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| [DecodeToGid](../../aspose.font.type1/type1encoding/decodetogid/)(uint) | Dekodiert Gid zu Unicode. Glyph‑ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyphenname, eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.type1/type1encoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametrisierte Dekodiermethode. Nicht unterstützt für Type1‑Schriftart‑Typ. |
| [Encode](../../aspose.font.type1/type1encoding/encode/)(uint, uint) | Kodiert die Glyphe. Für TTF‑Schriftarten ist der Zeichencode Unicode. Nicht unterstützt für Type1‑Schriftart‑Typen. |
| [GetNameToCharCodeIndex](../../aspose.font.type1/type1encoding/getnametocharcodeindex/)() | Gibt die Zuordnung von Namen zu Zeichencode‑Kodierung zurück. Hinweis: Der Zeichencode ist kein Unicode. Der Zeichencode ist ein Zeichenindex in der Font‑Kodierung "table". |
| [GidToUnicode](../../aspose.font.type1/type1encoding/gidtounicode/)(GlyphId) | Dekodiert Gid zu Unicode. Glyph‑ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyphenname, eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.type1/type1encoding/unicodetogid/)(uint) | Gibt GlyphId für Unicode zurück. Oder notdef, falls die Schriftart keine Glyphe für das Unicode enthält. Glyph‑ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyphenname, eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |

### Siehe auch

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


