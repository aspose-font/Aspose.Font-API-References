---
title: "Klasse TtfEncoding"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Ttf.TtfEncoding Klasse. Stellt die TTF-Schriftkodierung dar"
type: docs
weight: 890
url: /de/net/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class

Stellt die TTF-Schriftkodierung dar.

```csharp
public class TtfEncoding : IFontEncoding
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| [DecodeToGid](../../aspose.font.ttf/ttfencoding/decodetogid/)(uint) | Die DecodeToGlyphId-Implementierung der TTF-Schrift findet die Unicode-Tabelle und gibt die Glyphen-ID für ein Unicode‑Zeichen zurück. Die Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyphenname, eine Instanz der ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) Klasse. Die ID von TTF ist ein int‑Index, eine Instanz der ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) Klasse. |
| [DecodeToGidParameterized](../../aspose.font.ttf/ttfencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametrisierte Version ermöglicht die Verwendung einer spezifischen CMap‑Tabelle (nicht Unicode). |
| [Encode](../../aspose.font.ttf/ttfencoding/encode/)(uint, uint) | Kodiert die Glyphe. Für TTF‑Schriften ist der Zeichencode Unicode. |
| [GidToUnicode](../../aspose.font.ttf/ttfencoding/gidtounicode/)(GlyphId) | Dekodiert die Glyphen-ID zu Unicode. Die Glyphen-ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyphenname, eine Instanz der ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) Klasse. Die ID von TTF ist ein int‑Index, eine Instanz der ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) Klasse. |
| [UnicodeToGid](../../aspose.font.ttf/ttfencoding/unicodetogid/)(uint) | Dekodiert ein Unicode‑Zeichen und gibt die Glyphen-ID zurück. |

### Siehe auch

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


