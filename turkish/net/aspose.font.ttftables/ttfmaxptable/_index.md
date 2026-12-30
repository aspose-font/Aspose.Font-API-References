---
title: "Sınıf TtfMaxpTable"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfMaxpTable sınıf. TTF Font dosyasının maxp tablosunu temsil eder."
type: docs
weight: 1210
url: /tr/net/aspose.font.ttftables/ttfmaxptable/
---
## TtfMaxpTable class

TTF Yazı Tipi dosyasının "maxp" tablosunu temsil eder.

```csharp
public class TtfMaxpTable : TtfTableBase
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [MaxComponentContours](../../aspose.font.ttftables/ttfmaxptable/maxcomponentcontours/) { get; } | uint16 maxComponentContours konturlarını bileşik glifte alır. |
| [MaxComponentDepth](../../aspose.font.ttftables/ttfmaxptable/maxcomponentdepth/) { get; } | uint16 maxComponentDepth özyineleme seviyelerini alır, font yalnızca basit glifler içeriyorsa 0 olarak ayarlanır. |
| [MaxComponentElements](../../aspose.font.ttftables/ttfmaxptable/maxcomponentelements/) { get; } | uint16 maxComponentElements üst seviyede referans verilen glif sayısını alır. |
| [MaxComponentPoints](../../aspose.font.ttftables/ttfmaxptable/maxcomponentpoints/) { get; } | Bileşik glifte uint16 maxComponentPoints noktasını alır. |
| [MaxContours](../../aspose.font.ttftables/ttfmaxptable/maxcontours/) { get; } | Bileşik olmayan glifte uint16 maxContours konturunu alır. |
| [MaxFunctionDefs](../../aspose.font.ttftables/ttfmaxptable/maxfunctiondefs/) { get; } | FDEF sayısı olan uint16 maxFunctionDefs değerini alır. |
| [MaxInstructionDefs](../../aspose.font.ttftables/ttfmaxptable/maxinstructiondefs/) { get; } | IDEF sayısı olan uint16 maxInstructionDefs değerini alır. |
| [MaxPoints](../../aspose.font.ttftables/ttfmaxptable/maxpoints/) { get; } | Bileşik olmayan glifte uint16 maxPoints noktasını alır. |
| [MaxSizeOfInstructions](../../aspose.font.ttftables/ttfmaxptable/maxsizeofinstructions/) { get; } | Glif talimatları için byte sayısı olan uint16 maxSizeOfInstructions değerini alır. |
| [MaxStackElements](../../aspose.font.ttftables/ttfmaxptable/maxstackelements/) { get; } | Maksimum yığın derinliği olan uint16 maxStackElements değerini alır. |
| [MaxStorage](../../aspose.font.ttftables/ttfmaxptable/maxstorage/) { get; } | Depolama Alanı konum sayısı olan uint16 maxStorage değerini alır. |
| [MaxTwilightPoints](../../aspose.font.ttftables/ttfmaxptable/maxtwilightpoints/) { get; } | Twilight Zone (Z0)'da kullanılan uint16 maxTwilightPoints noktasını alır. |
| [MaxZones](../../aspose.font.ttftables/ttfmaxptable/maxzones/) { get; } | 2 olarak ayarlanan uint16 maxZones değerini alır. |
| [NumGlyphs](../../aspose.font.ttftables/ttfmaxptable/numglyphs/) { get; } | Yazı tipindeki glif sayısı olan uint16 numGlyphs değerini alır. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | sfnt'nin başlangıcından ofseti alır. |
| [TableVersion](../../aspose.font.ttftables/ttfmaxptable/tableversion/) { get; } | Biçim sürümünü alır. Kullanılan sürümü tespit etmek için nesnenin [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/) nesnesinin MajorNumber ve MinorNUmber özelliklerini onaltılık gösterimde kullanın. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | TTF tablo deposuna referans. |
| [Version](../../aspose.font.ttftables/ttfmaxptable/version/) { get; } | Sürüm 1.0 ise sabit sürüm 0x00010000 değerini alır. Kullanımdan kaldırıldı, bunun yerine [`TableVersion`](./tableversion/) özelliğini kullanın. |
| static [Tag](../../aspose.font.ttftables/ttfmaxptable/tag/) { get; } | Tablo etiketini alır. |

### Ayrıca Bakınız

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


