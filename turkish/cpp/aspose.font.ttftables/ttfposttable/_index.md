---
title: "Aspose::Font::TtfTables::TtfPostTable sınıfı"
linktitle: "TtfPostTable"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::TtfTables::TtfPostTable sınıfı. C++'da TTF Font dosyasının \"post\" tablosunu temsil eder."
type: docs
weight: 1500
url: /tr/cpp/aspose.font.ttftables/ttfposttable/
---
## TtfPostTable class


TTF [Font](../../aspose.font/font/) dosyasının "post" tablosunu temsil eder.

```cpp
class TtfPostTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Format](./get_format/)() | Bu tablonun sabit formatını (versiyon) alır. Kullanımdan kaldırıldı, [TableFormat](../) özelliğini kullanın. |
| [get_HasNoPostScriptNames](./get_hasnopostscriptnames/)() | Bu yazı tipi dosyasındaki glifler için PostScript adı bilgisinin sağlanmadığını gösterir. |
| [get_IsFixedPitch](./get_isfixedpitch/)() | uint32 isFixedPitch değerini alır. Yazı tipi orantılı aralıklıysa 0, orantılı aralıklı değilse (yani tek aralıklı) sıfırdan farklı bir değer döner. |
| [get_ItalicAngle](./get_italicangle/)() | Sabit italicAngle değerini alır. İtalik açısı derece cinsindendir. |
| [get_MaxMemType1](./get_maxmemtype1/)() | uint32 maxMemType1 değerini alır. TrueType yazı tipi Type 1 [Font](../../aspose.font/font/) olarak indirildiğinde azami bellek kullanımını gösterir. |
| [get_MaxMemType42](./get_maxmemtype42/)() | uint32 maxMemType42 değerini alır. TrueType yazı tipi Type 42 [Font](../../aspose.font/font/) olarak indirildiğinde azami bellek kullanımını gösterir. |
| [get_MinMemType1](./get_minmemtype1/)() | uint32 minMemType1 değerini alır. TrueType yazı tipi Type 1 [Font](../../aspose.font/font/) olarak indirildiğinde minimum bellek kullanımını gösterir. |
| [get_MinMemType42](./get_minmemtype42/)() | uint32 minMemType42 değerini alır. TrueType yazı tipi Type 42 [Font](../../aspose.font/font/) olarak indirildiğinde minimum bellek kullanımını gösterir. |
| [get_TableFormat](./get_tableformat/)() | Bu tablonun sabit formatını (versiyon) alır. Kullanılan sürümü tespit etmek için [Version16Dot16](../) nesnesinin MajorNumber ve MinorNUmber özelliklerini onaltılık gösterimde kullanın. |
| static [get_Tag](./get_tag/)() | Tablo etiketini alır. |
| [get_UnderlinePosition](./get_underlineposition/)() | FWord underlinePosition değerini alır. |
| [get_UnderlineThickness](./get_underlinethickness/)() | FWord underlineThickness değerini alır. |
| [GetAllGlyphIndexesForGlyphName](./getallglyphindexesforglyphname/)(const System::String\&) | Glif adına göre glif indekslerinin dizisini alır. |
| [GetGlyphIndex](./getglyphindex/)(const System::String\&) | Glif adına göre glif indeksini alır. |
| [GetGlyphName](./getglyphname/)(uint32_t) | Glif indeksine göre glif adını alır. |
## Ayrıca Bakınız

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
