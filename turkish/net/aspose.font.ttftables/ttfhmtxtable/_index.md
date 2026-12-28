---
title: "Sınıf TtfHmtxTable"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfHmtxTable sınıfı. TTF Yazı tipi dosyasının hmtx tablosunu temsil eder"
type: docs
weight: 1150
url: /tr/net/aspose.font.ttftables/ttfhmtxtable/
---
## TtfHmtxTable class

TTF Yazı Tipi dosyasının "hmtx" tablosunu temsil eder.

```csharp
public class TtfHmtxTable : TtfTableBase
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [AdditionalAdvanceWidth](../../aspose.font.ttftables/ttfhmtxtable/additionaladvancewidth/) { get; } | hmtx tablosunda, gliflerin toplam sayısının hhea.numberOfHMetrics değerine eşit olmadığı durumlar olabilir. Bu durumlarda hmtx tablosu, [`LeftSidebearings`](./leftsidebearings/) özelliğine karşılık gelen ek 'leftSideBearing' dizisini içerir. Ancak hhea.numOfLongHorMetrics ile maxp.numGlyphs arasındaki indekslere sahip gliflerin de genişlikleri vardır. Ve bu genişlikler, hmtx tablosu için spesifikasyona göre şu değerlere sahiptir: "Burada advanceWidth, yukarıdaki son girişin advanceWidth'i ile aynı kabul edilir". |
| [HMetrics](../../aspose.font.ttftables/ttfhmtxtable/hmetrics/) { get; } | Yatay ölçümleri alır. |
| [LeftSidebearings](../../aspose.font.ttftables/ttfhmtxtable/leftsidebearings/) { get; } | Sol yan taşıma değerlerini alır. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | sfnt'nin başlangıcından ofseti alır. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | TTF tablo deposuna referans. |
| static [Tag](../../aspose.font.ttftables/ttfhmtxtable/tag/) { get; } | Tablo etiketini alır. |

### Ayrıca Bakınız

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


