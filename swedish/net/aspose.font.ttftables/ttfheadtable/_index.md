---
title: "Klass TtfHeadTable"
second_title: "Aspose.Font för .NET API-referens"
description: "Aspose.Font.TtfTables.TtfHeadTable-klass. Representerar huvudtabellen i TTF‑teckensnittsfilen"
type: docs
weight: 1130
url: /sv/net/aspose.font.ttftables/ttfheadtable/
---
## TtfHeadTable class

Representerar "head"-tabellen i TTF-typsnittsfilen.

```csharp
public class TtfHeadTable : TtfTableBase
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [CheckSumAdjustment](../../aspose.font.ttftables/ttfheadtable/checksumadjustment/) { get; } | Hämtar uint32 checkSumAdjustment. För att beräkna: sätt den till 0, beräkna kontrollsumman för 'head'-tabellen och placera den i tabellkatalogen, summera hela teckensnittet som uint32, och lagra sedan B1B0AFBA - summa. Kontrollsumman för 'head'-tabellen blir inte fel. Det är OK. |
| [Created](../../aspose.font.ttftables/ttfheadtable/created/) { get; } | Hämtar longDateTime för det skapade internationella datumet. |
| [Flags](../../aspose.font.ttftables/ttfheadtable/flags/) { get; } | Hämtar uint16-flaggor. |
| [FontDirectionHint](../../aspose.font.ttftables/ttfheadtable/fontdirectionhint/) { get; } | Hämtar int16 fontDirectionHint. 0 Blandade riktade glyfer; 1 Endast starkt vänster‑till‑höger glyfer; 2 Som 1 men innehåller också neutrala; -1 Endast starkt höger‑till‑vänster glyfer; -2 Som -1 men innehåller också neutrala. |
| [FontRevision](../../aspose.font.ttftables/ttfheadtable/fontrevision/) { get; } | Hämtar fast fontRevision som satts av teckensnittstillverkaren. |
| [GlyphDataFormat](../../aspose.font.ttftables/ttfheadtable/glyphdataformat/) { get; } | Hämtar int16 glyphDataFormat 0 för aktuellt format. |
| [IndexToLocFormat](../../aspose.font.ttftables/ttfheadtable/indextolocformat/) { get; } | Hämtar int16 indexToLocFormat 0 för korta offset, 1 för långa. |
| [LowestRecPPEM](../../aspose.font.ttftables/ttfheadtable/lowestrecppem/) { get; } | Hämtar uint16 lowestRecPPEM minsta läsbara storlek i pixlar. |
| [MacStyle](../../aspose.font.ttftables/ttfheadtable/macstyle/) { get; } | Hämtar uint16 macStyle. |
| [MagicNumber](../../aspose.font.ttftables/ttfheadtable/magicnumber/) { get; } | Hämtar uint32 magicNumber satt till 0x5F0F3CF5. |
| [Modified](../../aspose.font.ttftables/ttfheadtable/modified/) { get; } | Hämtar longDateTime för modifierat internationellt datum. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Hämtar förskjutning från början av sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Referens till TTF-tabellarkiv. |
| [UnitsPerEM](../../aspose.font.ttftables/ttfheadtable/unitsperem/) { get; } | Hämtar uint16 unitsPerEm intervall från 64 till 16384. |
| [Version](../../aspose.font.ttftables/ttfheadtable/version/) { get; } | Fast version 0x00010000 om (version 1.0). |
| [XMax](../../aspose.font.ttftables/ttfheadtable/xmax/) { get; } | Hämtar FWord xMax för alla glyf‑begränsningsrutor. |
| [XMin](../../aspose.font.ttftables/ttfheadtable/xmin/) { get; } | Hämtar FWord xMin för alla glyf‑begränsningsrutor. |
| [YMax](../../aspose.font.ttftables/ttfheadtable/ymax/) { get; } | Hämtar FWord yMax för alla glyf‑begränsningsrutor. |
| [YMin](../../aspose.font.ttftables/ttfheadtable/ymin/) { get; } | Hämtar FWord yMin för alla glyf‑begränsningsrutor. |
| static [Tag](../../aspose.font.ttftables/ttfheadtable/tag/) { get; } | Hämtar tabelltagg. |

### Se även

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


