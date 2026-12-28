---
title: "Klasse TtfHeadTable"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Klasse Aspose.Font.TtfTables.TtfHeadTable. Stellt die Kopf‑Tabelle der TTF‑Schriftdatei dar"
type: docs
weight: 1130
url: /de/net/aspose.font.ttftables/ttfheadtable/
---
## TtfHeadTable class

Stellt die "head"-Tabelle der TTF-Schriftdatei dar.

```csharp
public class TtfHeadTable : TtfTableBase
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CheckSumAdjustment](../../aspose.font.ttftables/ttfheadtable/checksumadjustment/) { get; } | Liest uint32 checkSumAdjustment. Zur Berechnung: Auf 0 setzen, die Prüfsumme für die 'head'-Tabelle berechnen und im Tabellendirectory ablegen, die gesamte Schriftart als uint32 summieren und dann B1B0AFBA – Summe speichern. Die Prüfsumme für die 'head'-Tabelle wird nicht falsch sein. Das ist in Ordnung. |
| [Created](../../aspose.font.ttftables/ttfheadtable/created/) { get; } | Liest das longDateTime‑Erstellungsdatum (international). |
| [Flags](../../aspose.font.ttftables/ttfheadtable/flags/) { get; } | Liest uint16‑Flags. |
| [FontDirectionHint](../../aspose.font.ttftables/ttfheadtable/fontdirectionhint/) { get; } | Liest int16 fontDirectionHint. 0 Gemischte Richtungs‑Glyphen; 1 Nur stark von links nach rechts gerichtete Glyphen; 2 Wie 1, enthält aber auch neutrale; -1 Nur stark von rechts nach links gerichtete Glyphen; -2 Wie -1, enthält aber auch neutrale. |
| [FontRevision](../../aspose.font.ttftables/ttfheadtable/fontrevision/) { get; } | Liest die feste fontRevision, die vom Schriftartenhersteller festgelegt wurde. |
| [GlyphDataFormat](../../aspose.font.ttftables/ttfheadtable/glyphdataformat/) { get; } | Liest int16 glyphDataFormat, 0 für das aktuelle Format. |
| [IndexToLocFormat](../../aspose.font.ttftables/ttfheadtable/indextolocformat/) { get; } | Liest int16 indexToLocFormat, 0 für kurze Offsets, 1 für lange. |
| [LowestRecPPEM](../../aspose.font.ttftables/ttfheadtable/lowestrecppem/) { get; } | Liest uint16 lowestRecPPEM, die kleinste lesbare Größe in Pixeln. |
| [MacStyle](../../aspose.font.ttftables/ttfheadtable/macstyle/) { get; } | Liest uint16 macStyle. |
| [MagicNumber](../../aspose.font.ttftables/ttfheadtable/magicnumber/) { get; } | Liest uint32 magicNumber, gesetzt auf 0x5F0F3CF5. |
| [Modified](../../aspose.font.ttftables/ttfheadtable/modified/) { get; } | Liest das longDateTime‑Änderungsdatum (international). |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ermittelt den Offset vom Anfang von sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Verweis auf das TTF-Tabellen-Repository. |
| [UnitsPerEM](../../aspose.font.ttftables/ttfheadtable/unitsperem/) { get; } | Liest uint16 unitsPerEm, Bereich von 64 bis 16384. |
| [Version](../../aspose.font.ttftables/ttfheadtable/version/) { get; } | Feste Version 0x00010000, falls (Version 1.0). |
| [XMax](../../aspose.font.ttftables/ttfheadtable/xmax/) { get; } | Liest FWord xMax für alle Glyph‑Begrenzungsrahmen. |
| [XMin](../../aspose.font.ttftables/ttfheadtable/xmin/) { get; } | Liest FWord xMin für alle Glyph‑Begrenzungsrahmen. |
| [YMax](../../aspose.font.ttftables/ttfheadtable/ymax/) { get; } | Liest FWord yMax für alle Glyph‑Begrenzungsrahmen. |
| [YMin](../../aspose.font.ttftables/ttfheadtable/ymin/) { get; } | Liefert FWord yMin für alle Glyph-Bounding-Boxen. |
| static [Tag](../../aspose.font.ttftables/ttfheadtable/tag/) { get; } | Ermittelt den Tabellen-Tag. |

### Siehe auch

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


