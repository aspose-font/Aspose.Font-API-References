---
title: "Sınıf TtfNameTable"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfNameTable sınıfı. TTF Font dosyasının ad tablosunu temsil eder."
type: docs
weight: 1220
url: /tr/net/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class

TTF Yazı Tipi dosyasının "name" tablosunu temsil eder.

```csharp
public class TtfNameTable : TtfTableBase
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | sfnt'nin başlangıcından ofseti alır. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | TTF tablo deposuna referans. |
| static [Tag](../../aspose.font.ttftables/ttfnametable/tag/) { get; } | Tablo etiketini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AddMultiLanguageNames](../../aspose.font.ttftables/ttfnametable/addmultilanguagenames/)(MultiLanguageString, PlatformId, ushort, NameId) | Geçilen *mlNames* nesnesinden tüm çok dilli dizeleri çıkarır ve çıkarılan her dize için, verilen *platformId*, *platformSpecificId* ve *nameId* parametrelerini kullanarak karşılık gelen NameRecord yapısını oluşturur. languageID alanının değeri *mlNames* nesnesinden çıkarılır. Yeni oluşturulan kayıt tabloya eklenir. platformID, platformSpecificID, nameID ve, langugeId alanlarıyla aynı olan bir kayıt bulunursa, yeni oluşturulan kayıt eklenmez ve yalnızca mevcut kaydın dize verisi güncellenir. |
| [AddName](../../aspose.font.ttftables/ttfnametable/addname/)(NameId, PlatformId, int, int, string) | Tabloya bir giriş ekler. Eklenecek dize veri kategorisi *name* parametresiyle belirtilir. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords)(PlatformId, ushort) | Belirtilen platformla ilgili tüm kayıtları siler. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_1)(PlatformId, ushort, NameId) | Geçilen parametrelere ilgili tüm kayıtları siler. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_2)(PlatformId, ushort, NameId, ushort) | Belirtilen parametrelere ilgili kayıt(ları) siler. |
| [DeleteRecordsByNameId](../../aspose.font.ttftables/ttfnametable/deleterecordsbynameid/)(NameId) | Geçilen nameId parametresiyle ilgili tüm kayıtları siler. |
| [GetAllNameRecords](../../aspose.font.ttftables/ttfnametable/getallnamerecords/)() | Tablodan tüm [`NameRecord`](../ttfnametable.namerecord/) yapılarını döndürür. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid)(NameId) | nameId ile bir adı döndürür. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_1)(NameId, PlatformId) | Geçilen platform tanımlayıcısını kullanarak nameId ile bir adı döndürür. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_2)(NameId, PlatformId, ushort) | Bir adı, [`MultiLanguageString`](../../aspose.font/multilanguagestring/) tipinde bir nesne olarak döndürür. Metod, verilen nameId, platformId ve platformSpecificId parametreleriyle aynı olan tüm NameRecord yapılarını toplar ve ardından bu yapı listesine dayanarak sonuç nesnesini oluşturur. |
| [GetNameById](../../aspose.font.ttftables/ttfnametable/getnamebyid/)(NameId) | Bulunursa nameId ile bir adı döndürür, aksi takdirde null döner. |
| [GetNameRecordsByNameId](../../aspose.font.ttftables/ttfnametable/getnamerecordsbynameid/)(NameId) | NameId alanı verilen *nameId* değerine eşit olan tüm [`NameRecord`](../ttfnametable.namerecord/) yapılarını döndürür. Kayıt bulunamazsa boş dizi döndürülür. |
| [UpdateName](../../aspose.font.ttftables/ttfnametable/updatename/)(PlatformId, ushort, NameId, ushort, string) | Belirtilen platform (platformId ve platformSpecificId kombinasyonu), kategori (nameId) ve dil (languageId) ile ilgili kayıt(larda) adı günceller. |
| [UpdateNamesByNameId](../../aspose.font.ttftables/ttfnametable/updatenamesbynameid/)(NameId, string) | Parametre *nameId* ile belirtilen mantıksal dize kategorisiyle ilgili tüm kayıtları seçer ve bu kayıtlardaki name alanını (dize verisi) günceller. Platform (platformID, Platform-specific encoding ID) ve dil (Language ID) ile ilgili alanlar bu yöntem tarafından etkilenmez. Yalnızca name dize verisi yeni bir adla değiştirilir. Bu yöntemi dikkatli kullanın, çünkü *nameId* ile ilişkili tüm platform ve dillerdeki orijinal adları değiştirecektir. Orijinal adlar farklı değerlerde olduğunda, değiştirme işlemi bu değerlerin tümünü tek bir yeni değerle değiştirdiği için çakışmalara yol açabilir. Ve bu yeni değer bazı platform ve dillerle mantıksal tutarsızlık gösterebilir. Bu yöntem, orijinal adın tüm platform ve diller için tek bir temsiline sahip olduğu durumlarda faydalıdır; örneğin, ad dize verisi İngilizce olduğunda. |

## Diğer Üyeler

| Ad | Açıklama |
| --- | --- |
| enum [MacLanguageId](../../aspose.font.ttftables/ttfnametable.maclanguageid) | Macintosh platform dil kimliği numaralandırması. |
| enum [MacPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.macplatformspecificid) | Macintosh platform PlatformSpecificId sıralamasını temsil eder. |
| enum [MSLanguageId](../../aspose.font.ttftables/ttfnametable.mslanguageid) | Microsoft platform dil kimliği numaralandırması. |
| enum [MSPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.msplatformspecificid) | Microsoft platformu PlatformSpecificId sayımını temsil eder. |
| enum [NameId](../../aspose.font.ttftables/ttfnametable.nameid) | NameId'yi temsil eder. |
| class [NameRecord](../../aspose.font.ttftables/ttfnametable.namerecord) | 'name' tablosunun NameRecord yapısını temsil eder. |
| enum [PlatformId](../../aspose.font.ttftables/ttfnametable.platformid) | PlatformId enumarasyonunu temsil eder. |
| enum [UnicodePlatformSpecificId](../../aspose.font.ttftables/ttfnametable.unicodeplatformspecificid) | Unicode platforma özgü enumarasyonu temsil eder. |

### Ayrıca Bakınız

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


