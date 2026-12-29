---
title: "Klass TtfCMapTable"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfTables.TtfCMapTable klass. Representerar cmap-tabell i TTF-typsnittsfilen"
type: docs
weight: 1040
url: /sv/net/aspose.font.ttftables/ttfcmaptable/
---
## TtfCMapTable class

Representerar "cmap"-tabellen i TTF-typsnittsfilen.

```csharp
public class TtfCMapTable : TtfTableBase
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Hämtar förskjutning från början av sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referens till TTF-tabellarkiv. |
| static [Tag](../../aspose.font.ttftables/ttfcmaptable/tag/) { get; } | Hämtar tabelltagg. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [FindUnicodeTable](../../aspose.font.ttftables/ttfcmaptable/findunicodetable/)() | Söker och returnerar unicode CMap. om det finns en ucs-4 CMap - returnerar den först; annars - returnerar någon unicode CMap den kan hitta. |
| [GetAllSubtables](../../aspose.font.ttftables/ttfcmaptable/getallsubtables/)() | Returnerar alla deltabeller från CMap-tabellen. |
| [GetPlatformTables](../../aspose.font.ttftables/ttfcmaptable/getplatformtables/)(ushort, ushort) | Returnerar CMap-deltabeller för planformId och platformSpecificId. |

## Övriga medlemmar

| Namn | Beskrivning |
| --- | --- |
| abstract class [TtfCMapSubtableDescription](../../aspose.font.ttftables/ttfcmaptable.ttfcmapsubtabledescription) | Tillhandahåller kort information om CMap-subtabell. |

### Se även

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


