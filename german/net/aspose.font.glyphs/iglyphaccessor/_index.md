---
title: "Schnittstelle IGlyphAccessor"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.Glyphs.IGlyphAccessor Schnittstelle. Definiert die Funktionalität zum Abrufen bestimmter Glyph-Identifikatoren und Glyphs."
type: docs
weight: 500
url: /de/net/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor interface

Definiert die Funktionalität zum Abrufen angegebenen Glyph‑Bezeichnern und Glyphs.

```csharp
public interface IGlyphAccessor
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [GlyphIdType](../../aspose.font.glyphs/iglyphaccessor/glyphidtype/) { get; } | Spezifikation des Glyph-ID-Typs. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetAllGlyphIds](../../aspose.font.glyphs/iglyphaccessor/getallglyphids/)() | Gibt alle Glyph-IDs zurück, die in der Schrift verfügbar sind. Eine Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schrifttyp abhängt. Zum Beispiel: Die ID von Type1 ist ein Glyph-Name, eine Instanz der Klasse ([`GlyphStringId`](../glyphstringid/)). Die ID von TTF ist ein int-Index, eine Instanz der Klasse ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphById](../../aspose.font.glyphs/iglyphaccessor/getglyphbyid/)(GlyphId) | Gibt das Glyph anhand der Glyph-ID zurück. Eine Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schrifttyp abhängt. GlyphId – abgeleitetes Objekt. Zum Beispiel: Die ID von Type1 ist ein Glyph-Name, eine Instanz der Klasse ([`GlyphStringId`](../glyphstringid/)). Die ID von TTF ist ein int-Index, eine Instanz der Klasse ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphsForText](../../aspose.font.glyphs/iglyphaccessor/getglyphsfortext/)(string) | Erhalte die Glyph‑Darstellung für Text. |

### Siehe auch

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


