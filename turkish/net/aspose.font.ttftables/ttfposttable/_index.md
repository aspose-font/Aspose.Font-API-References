---
title: "Sınıf TtfPostTable"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfPostTable sınıfı. TTF Yazı tipi dosyasının post tablosunu temsil eder"
type: docs
weight: 1320
url: /tr/net/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class

TTF Yazı Tipi dosyasının "post" tablosunu temsil eder.

```csharp
public class TtfPostTable : TtfTableBase
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Format](../../aspose.font.ttftables/ttfposttable/format/) { get; } | Bu tablonun sabit formatını (versiyonunu) alır. Kullanımdan kaldırıldı, [`TableFormat`](./tableformat/) özelliğini kullanın |
| [HasNoPostScriptNames](../../aspose.font.ttftables/ttfposttable/hasnopostscriptnames/) { get; } | Bu yazı tipi dosyasındaki glifler için PostScript adı bilgisinin sağlanmadığını gösterir. |
| [IsFixedPitch](../../aspose.font.ttftables/ttfposttable/isfixedpitch/) { get; } | uint32 isFixedPitch değerini alır. Yazı tipi orantılı aralıklı ise 0, orantılı aralıklı değilse (yani tek aralıklı) sıfırdan farklı bir değer döner. |
| [ItalicAngle](../../aspose.font.ttftables/ttfposttable/italicangle/) { get; } | Sabit italicAngle değerini alır. Italic açısı dereceler cinsindendir. |
| [MaxMemType1](../../aspose.font.ttftables/ttfposttable/maxmemtype1/) { get; } | uint32 maxMemType1 maksimum bellek kullanımını alır; TrueType yazı tipi Type 1 Yazı Tipi olarak indirildiğinde. |
| [MaxMemType42](../../aspose.font.ttftables/ttfposttable/maxmemtype42/) { get; } | uint32 maxMemType42 maksimum bellek kullanımını alır; TrueType yazı tipi Type 42 Yazı Tipi olarak indirildiğinde. |
| [MinMemType1](../../aspose.font.ttftables/ttfposttable/minmemtype1/) { get; } | uint32 minMemType1 minimum bellek kullanımını alır; TrueType yazı tipi Type 1 Yazı Tipi olarak indirildiğinde. |
| [MinMemType42](../../aspose.font.ttftables/ttfposttable/minmemtype42/) { get; } | uint32 minMemType42 minimum bellek kullanımını alır; TrueType yazı tipi Type 42 Yazı Tipi olarak indirildiğinde. |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | sfnt'nin başlangıcından ofseti alır. |
| [TableFormat](../../aspose.font.ttftables/ttfposttable/tableformat/) { get; } | Bu tablonun sabit biçimini (sürüm) alır. Kullanılan sürümü tespit etmek için nesnenin MajorNumber ve MinorNUmber özelliklerini onaltılık gösterimde kullanın [`Version16Dot16`](../../aspose.font.ttfcommon/version16dot16/). |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | TTF tablo deposuna referans. |
| [UnderlinePosition](../../aspose.font.ttftables/ttfposttable/underlineposition/) { get; } | FWord underlinePosition değerini alır. |
| [UnderlineThickness](../../aspose.font.ttftables/ttfposttable/underlinethickness/) { get; } | FWord underlineThickness değerini alır. |
| static [Tag](../../aspose.font.ttftables/ttfposttable/tag/) { get; } | Tablo etiketini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [GetAllGlyphIndexesForGlyphName](../../aspose.font.ttftables/ttfposttable/getallglyphindexesforglyphname/)(string) | Glif adına göre glif indekslerinin dizisini alır. |
| [GetGlyphIndex](../../aspose.font.ttftables/ttfposttable/getglyphindex/)(string) | Glif adına göre glif indeksini alır. |
| [GetGlyphName](../../aspose.font.ttftables/ttfposttable/getglyphname/)(uint) | Glif indeksine göre glif adını alır. |

### Ayrıca Bakınız

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


