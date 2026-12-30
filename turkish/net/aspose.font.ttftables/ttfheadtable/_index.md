---
title: "Sınıf TtfHeadTable"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfHeadTable sınıfı. TTF Font dosyasının head (baş) tablosunu temsil eder."
type: docs
weight: 1130
url: /tr/net/aspose.font.ttftables/ttfheadtable/
---
## TtfHeadTable class

TTF Yazı Tipi dosyasının "head" tablosunu temsil eder.

```csharp
public class TtfHeadTable : TtfTableBase
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CheckSumAdjustment](../../aspose.font.ttftables/ttfheadtable/checksumadjustment/) { get; } | uint32 checkSumAdjustment değerini alır. Hesaplamak için: 0 olarak ayarlayın, 'head' tablosu için sağlama toplamını hesaplayın ve tablo dizinine yerleştirin, tüm fontu uint32 olarak toplayın, ardından B1B0AFBA - toplamı saklayın. 'head' tablosu için sağlama toplamı yanlış olmayacaktır. Bu kabul edilebilir. |
| [Created](../../aspose.font.ttftables/ttfheadtable/created/) { get; } | Oluşturulmuş uluslararası tarihi temsil eden longDateTime değerini alır. |
| [Flags](../../aspose.font.ttftables/ttfheadtable/flags/) { get; } | uint16 bayraklarını alır. |
| [FontDirectionHint](../../aspose.font.ttftables/ttfheadtable/fontdirectionhint/) { get; } | int16 fontDirectionHint değerini alır. 0 Karışık yönlü glifler; 1 Yalnızca güçlü şekilde soldan sağa glifler; 2 1 gibi ancak nötrler de içerir; -1 Yalnızca güçlü şekilde sağdan sola glifler; -2 -1 gibi ancak nötrler de içerir. |
| [FontRevision](../../aspose.font.ttftables/ttfheadtable/fontrevision/) { get; } | Yazı tipi üreticisi tarafından ayarlanan sabit fontRevision değerini alır. |
| [GlyphDataFormat](../../aspose.font.ttftables/ttfheadtable/glyphdataformat/) { get; } | int16 glyphDataFormat değerini alır, mevcut format için 0. |
| [IndexToLocFormat](../../aspose.font.ttftables/ttfheadtable/indextolocformat/) { get; } | int16 indexToLocFormat değerini alır, kısa ofsetler için 0, uzunlar için 1. |
| [LowestRecPPEM](../../aspose.font.ttftables/ttfheadtable/lowestrecppem/) { get; } | uint16 lowestRecPPEM en küçük okunabilir piksel boyutunu alır. |
| [MacStyle](../../aspose.font.ttftables/ttfheadtable/macstyle/) { get; } | uint16 macStyle değerini alır. |
| [MagicNumber](../../aspose.font.ttftables/ttfheadtable/magicnumber/) { get; } | 0x5F0F3CF5 olarak ayarlanan uint32 magicNumber değerini alır. |
| [Modified](../../aspose.font.ttftables/ttfheadtable/modified/) { get; } | Değiştirilmiş uluslararası tarihi temsil eden longDateTime değerini alır. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | sfnt'nin başlangıcından ofseti alır. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | TTF tablo deposuna referans. |
| [UnitsPerEM](../../aspose.font.ttftables/ttfheadtable/unitsperem/) { get; } | 64 ile 16384 arasında değişen uint16 unitsPerEm değerini alır. |
| [Version](../../aspose.font.ttftables/ttfheadtable/version/) { get; } | Sürüm 1.0 ise sabit sürüm 0x00010000. |
| [XMax](../../aspose.font.ttftables/ttfheadtable/xmax/) { get; } | Tüm glif sınırlama kutuları için FWord xMax değerini alır. |
| [XMin](../../aspose.font.ttftables/ttfheadtable/xmin/) { get; } | Tüm glif sınırlama kutuları için FWord xMin değerini alır. |
| [YMax](../../aspose.font.ttftables/ttfheadtable/ymax/) { get; } | Tüm glif sınırlama kutuları için FWord yMax değerini alır. |
| [YMin](../../aspose.font.ttftables/ttfheadtable/ymin/) { get; } | Tüm glif sınırlama kutuları için FWord yMin değerini alır. |
| static [Tag](../../aspose.font.ttftables/ttfheadtable/tag/) { get; } | Tablo etiketini alır. |

### Ayrıca Bakınız

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


