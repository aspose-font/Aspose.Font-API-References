---
title: "Klasse TtfPostTable"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TtfTables.TtfPostTable Klasse. Stellt die post‑Tabelle der TTF-Schriftdatei dar"
type: docs
weight: 1320
url: /de/net/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class

Stellt die "post"-Tabelle der TTF-Schriftdatei dar.

```csharp
public class TtfPostTable : TtfTableBase
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Format](../../aspose.font.ttftables/ttfposttable/format/) { get; } | Liest das feste Format (Version) dieser Tabelle. Veraltet, verwenden Sie die Eigenschaft [`TableFormat`](./tableformat/) . |
| [HasNoPostScriptNames](../../aspose.font.ttftables/ttfposttable/hasnopostscriptnames/) { get; } | Gibt an, dass keine PostScript‑Namensinformationen für die Glyphen in dieser Schriftdatei bereitgestellt werden. |
| [IsFixedPitch](../../aspose.font.ttftables/ttfposttable/isfixedpitch/) { get; } | Liest uint32 isFixedPitch. 0, wenn die Schrift proportional proportioniert ist, ungleich 0, wenn die Schrift nicht proportional proportioniert ist (d. h. monospaced). |
| [ItalicAngle](../../aspose.font.ttftables/ttfposttable/italicangle/) { get; } | Liest den festen italicAngle. Italic‑Winkel in Grad. |
| [MaxMemType1](../../aspose.font.ttftables/ttfposttable/maxmemtype1/) { get; } | Liest uint32 maxMemType1 Maximale Speichernutzung, wenn eine TrueType-Schrift als Type‑1-Schrift heruntergeladen wird. |
| [MaxMemType42](../../aspose.font.ttftables/ttfposttable/maxmemtype42/) { get; } | Liest uint32 maxMemType42 Maximale Speichernutzung, wenn eine TrueType-Schrift als Type‑42-Schrift heruntergeladen wird. |
| [MinMemType1](../../aspose.font.ttftables/ttfposttable/minmemtype1/) { get; } | Liest uint32 minMemType1 Minimale Speichernutzung, wenn eine TrueType-Schrift als Type‑1-Schrift heruntergeladen wird. |
| [MinMemType42](../../aspose.font.ttftables/ttfposttable/minmemtype42/) { get; } | Liest uint32 minMemType42 Minimale Speichernutzung, wenn eine TrueType-Schrift als Type‑42-Schrift heruntergeladen wird. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ermittelt den Offset vom Anfang von sfnt. |
| [TableFormat](../../aspose.font.ttftables/ttfposttable/tableformat/) { get; } | Liest das feste Format (Version) dieser Tabelle. Verwenden Sie die Eigenschaften MajorNumber und MinorNUmber des Objekts [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) in hexadezimaler Schreibweise, um die verwendete Version zu ermitteln. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Verweis auf das TTF-Tabellen-Repository. |
| [UnderlinePosition](../../aspose.font.ttftables/ttfposttable/underlineposition/) { get; } | Liest den Wert von FWord underlinePosition. |
| [UnderlineThickness](../../aspose.font.ttftables/ttfposttable/underlinethickness/) { get; } | Liest den Wert von FWord underlineThickness. |
| static [Tag](../../aspose.font.ttftables/ttfposttable/tag/) { get; } | Ermittelt den Tabellen-Tag. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetAllGlyphIndexesForGlyphName](../../aspose.font.ttftables/ttfposttable/getallglyphindexesforglyphname/)(string) | Liest ein Array von Glyphenindizes nach Glyphennamen. |
| [GetGlyphIndex](../../aspose.font.ttftables/ttfposttable/getglyphindex/)(string) | Liest den Glyphenindex nach Glyphennamen. |
| [GetGlyphName](../../aspose.font.ttftables/ttfposttable/getglyphname/)(uint) | Liest den Glyphennamen nach Glyphenindex. |

### Siehe auch

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


