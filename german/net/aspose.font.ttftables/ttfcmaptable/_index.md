---
title: "Klasse TtfCMapTable"
second_title: "Aspose.Font für .NET API-Referenz"
description: "Aspose.Font.TtfTables.TtfCMapTable Klasse. Stellt die cmap‑Tabelle der TTF‑Schriftdatei dar"
type: docs
weight: 1040
url: /de/net/aspose.font.ttftables/ttfcmaptable/
---
## TtfCMapTable class

Stellt die "cmap"-Tabelle der TTF-Schriftdatei dar.

```csharp
public class TtfCMapTable : TtfTableBase
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Ermittelt den Offset vom Anfang von sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Verweis auf das TTF-Tabellen-Repository. |
| static [Tag](../../aspose.font.ttftables/ttfcmaptable/tag/) { get; } | Ermittelt den Tabellen-Tag. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [FindUnicodeTable](../../aspose.font.ttftables/ttfcmaptable/findunicodetable/)() | Durchsucht und gibt die Unicode‑CMap zurück. Wenn es eine UCS‑4‑CMap gibt, wird diese zuerst zurückgegeben; andernfalls wird irgendeine gefundene Unicode‑CMap zurückgegeben. |
| [GetAllSubtables](../../aspose.font.ttftables/ttfcmaptable/getallsubtables/)() | Gibt alle Untertabellen der CMap‑Tabelle zurück. |
| [GetPlatformTables](../../aspose.font.ttftables/ttfcmaptable/getplatformtables/)(ushort, ushort) | Gibt CMap‑Untertabellen für planformId und platformSpecificId zurück. |

## Weitere Mitglieder

| Name | Beschreibung |
| --- | --- |
| abstract class [TtfCMapSubtableDescription](../../aspose.font.ttftables/ttfcmaptable.ttfcmapsubtabledescription) | Liefert kurze Informationen über die CMap-Untertabelle. |

### Siehe auch

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


