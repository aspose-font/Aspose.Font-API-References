---
title: "Schnittstelle IFontEncoding"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.IFontEncoding Schnittstelle. Definiert eine Schnittstelle für Font-Codierung"
type: docs
weight: 530
url: /de/net/aspose.font/ifontencoding/
---
## IFontEncoding interface

Definiert eine Schnittstelle für die Font-Codierung.

```csharp
public interface IFontEncoding
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| [DecodeToGid](../../aspose.font/ifontencoding/decodetogid/)(uint) | Decodiert einen Zeichencode und gibt die Glyph-ID zurück. Die Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Font-Typ abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyph-Name, eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) . Die ID von TTF ist ein int-Index, eine Instanz der Klasse ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) . Hinweis: Der Zeichencode ist nicht unbedingt Unicode. Der Zeichencode ist ein Zeichenindex in der Font-Codierung "Tabelle". |
| [DecodeToGidParameterized](../../aspose.font/ifontencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametrisierte Decodiermethode. Einige Font-Typen können mehrere Codierungsalgorithmen/Karten haben. Daher wird die [`IEncodingParameters`](../iencodingparameters/) Schnittstelle verwendet, um konkrete Font-Codierungsparameter zu erstellen. |
| [Encode](../../aspose.font/ifontencoding/encode/)(uint, uint) | Codiert das Glyph. Bei TTF-Fonts ist der `charCode` Unicode. |
| [GidToUnicode](../../aspose.font/ifontencoding/gidtounicode/)(GlyphId) | Dekodiert Gid zu Unicode. Glyph‑ID ist eine eindeutige Nummer für eine Glyphe, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyphenname, eine Instanz der Klasse ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). Die ID von TTF ist ein Integer‑Index, eine Instanz der Klasse ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font/ifontencoding/unicodetogid/)(uint) | Dekodiert ein Unicode und gibt die Glyph-ID zurück. Die Glyph-ID ist eine eindeutige Nummer für eine Glyph, die vom Fonttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyph-Name, eine Instanz der ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) Klasse. Die ID von TTF ist ein int-Index, eine Instanz der ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) Klasse. |

### Siehe auch

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


