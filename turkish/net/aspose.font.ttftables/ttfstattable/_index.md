---
title: "Sınıf TtfStatTable"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfStatTable sınıf. OpenType yazı tipinin Style Attributes TableSTAT'ını temsil eder."
type: docs
weight: 1340
url: /tr/net/aspose.font.ttftables/ttfstattable/
---
## TtfStatTable class

OpenType yazı tipinin Style Attributes Table(STAT) tablosunu temsil eder.

```csharp
public class TtfStatTable : TtfTableBase
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [AxisRecords](../../aspose.font.ttftables/ttfstattable/axisrecords/) { get; } | Tasarım eksenleri dizisini döndürür. Eksenler dizisi, Axis Record türünde yapıların dizisidir. Spec: eksen kaydı tek bir tasarım ekseni hakkında bilgi sağlar. |
| [AxisValueCount](../../aspose.font.ttftables/ttfstattable/axisvaluecount/) { get; } | Eksen değer tablolarının sayısını döndürür. |
| [AxisValueTables](../../aspose.font.ttftables/ttfstattable/axisvaluetables/) { get; } | Axis Value Tables dizisini döndürür. Spec: Axis Value Tables, tasarım varyasyonunun belirli bir eksenindeki belirli bir stil-öznitelik değerine ilişkin ayrıntıları, tasarım-varyasyon eksen değerlerinin bir kombinasyonunu ve bu değerlerin alt aile adlarındaki öğe olarak kullanılan etiketlerle ilişkisini sağlar. |
| [DesignAxisCount](../../aspose.font.ttftables/ttfstattable/designaxiscount/) { get; } | Eksen kayıtlarının sayısını döndürür. Spec: 'fvar' tablosu içeren bir fontta, bu değer 'fvar' tablosundaki axisCount değerine eşit veya daha büyük olmalıdır. Tüm fontlarda, axisValueCount sıfırdan büyükse, bu değer sıfırdan büyük olmalıdır. |
| [ElidedFallbackName](../../aspose.font.ttftables/ttfstattable/elidedfallbackname/) { get; } | Spec: İsimlerin belirli bir font modeline projeksiyonu yalnızca elide edilebilir öğeler içeren bir alt aile adı ürettiğinde yedek olarak kullanılan isim. |
| [ElidedFallbackNameId](../../aspose.font.ttftables/ttfstattable/elidedfallbacknameid/) { get; } | Spec: İsimlerin belirli bir font modeline projeksiyonu yalnızca elide edilebilir öğeler içeren bir alt aile adı ürettiğinde yedek olarak kullanılan İsim Kimliği. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | sfnt'nin başlangıcından ofseti alır. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | TTF tablo deposuna referans. |
| static [Tag](../../aspose.font.ttftables/ttfstattable/tag/) { get; } | Tablo etiketini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AddAxisRecord](../../aspose.font.ttftables/ttfstattable/addaxisrecord/)(AxisRecord) | Tabloya bir Axis Record yapısı ekler. |
| [AddAxisValueTable](../../aspose.font.ttftables/ttfstattable/addaxisvaluetable/)(AxisValueTableBase) | Tabloya bir Axis Value Table yapısı ekler. |
| [ClearAxisRecords](../../aspose.font.ttftables/ttfstattable/clearaxisrecords/)() | Tablodan tüm eksen kayıtlarını kaldırır. |
| [ClearAxisValueTables](../../aspose.font.ttftables/ttfstattable/clearaxisvaluetables/)() | Tablodan tüm eksen değer tablolarını kaldırır. |

## Diğer Üyeler

| Ad | Açıklama |
| --- | --- |
| class [AxisRecord](../../aspose.font.ttftables/ttfstattable.axisrecord) | Axis Record yapısını temsil eder. Spec: eksen kaydı tek bir tasarım ekseni hakkında bilgi sağlar. |
| class [AxisValue](../../aspose.font.ttftables/ttfstattable.axisvalue) | AxisValue kaydını temsil eder. |
| abstract class [AxisValueTableBase](../../aspose.font.ttftables/ttfstattable.axisvaluetablebase) | Axis Value Table yapısı için temel sınıf. Spec: Axis Value Tables, tasarım varyasyonunun belirli bir eksenindeki belirli bir stil-öznitelik değerine ilişkin ayrıntıları, tasarım-varyasyon eksen değerlerinin bir kombinasyonunu ve bu değerlerin alt aile adlarındaki öğe olarak kullanılan etiketlerle ilişkisini sağlar. |
| [Flags] enum [AxisValueTableFlags](../../aspose.font.ttftables/ttfstattable.axisvaluetableflags) | Eksen değer tablosu bayraklarını belirtir |
| class [AxisValueTableFormat1](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat1) | Axis değer tablosu formatı 1'i temsil eder |
| class [AxisValueTableFormat2](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat2) | Axis value table format 2'yi temsil eder. |
| class [AxisValueTableFormat3](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat3) | Eksen değer tablosu formatı 3'ü temsil eder |
| class [AxisValueTableFormat4](../../aspose.font.ttftables/ttfstattable.axisvaluetableformat4) | Axis değer tablosu formatı 4'ü temsil eder |

### Ayrıca Bakınız

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


