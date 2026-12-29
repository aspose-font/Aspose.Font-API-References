---
title: "Aspose::Font::TtfTables::TtfNameTable sınıfı"
linktitle: "TtfNameTable"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::TtfTables::TtfNameTable sınıfı. C++'ta TTF Font dosyasının \"name\" tablosunu temsil eder."
type: docs
weight: 1300
url: /tr/cpp/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class


TTF [Font](../../aspose.font/font/) dosyasının "name" tablosunu temsil eder.

```cpp
class TtfNameTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Nested classes

* Class [NameRecord](./namerecord/)
## Enums

| Enum | Açıklama |
| --- | --- |
| [MacLanguageId](./maclanguageid/) | Macintosh platformu dil kimliği enum'ı. |
| [MacPlatformSpecificId](./macplatformspecificid/) | Macintosh platformu PlatformSpecificId enum'ını temsil eder. |
| [MSLanguageId](./mslanguageid/) | Microsoft platformu dil kimliği enum'ı. |
| [MSPlatformSpecificId](./msplatformspecificid/) | Microsoft platformu PlatformSpecificId enum'ını temsil eder. |
| [NameId](./nameid/) | [NameId](./nameid/) öğesini temsil eder. |
| [PlatformId](./platformid/) | [PlatformId](./platformid/) sayımını temsil eder. |
| [UnicodePlatformSpecificId](./unicodeplatformspecificid/) | Unicode platforma özgü sayımını temsil eder. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [AddMultiLanguageNames](./addmultilanguagenames/)(const System::SharedPtr\<MultiLanguageString\>\&, TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId) | Geçilen *mlNames* nesnesinden tüm çok dilli dizeleri çıkarır ve çıkarılan her dize için, verilen *platformId*, *platformSpecificId* ve *nameId* parametreleri kullanılarak karşılık gelen [NameRecord](./namerecord/) yapısını oluşturur. languageID alanının değeri *mlNames* nesnesinden elde edilir. Yeni oluşturulan kayıt tabloya eklenir. platformID, platformSpecificID, nameID ve languageId alanlarıyla aynı olan bir kayıt bulunursa, yeni oluşturulan kayıt eklenmez ve yalnızca mevcut kaydın dize verisi güncellenir. |
| [AddName](./addname/)(TtfNameTable::NameId, TtfNameTable::PlatformId, int32_t, int32_t, const System::String\&) | Tabloya bir giriş ekler. Eklenecek dize veri kategorisi *name* parametresiyle belirtilir. |
| [DeleteRecords](./deleterecords/)(TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId) | Geçilen parametrelere ilişkin tüm kayıtları siler. |
| [DeleteRecords](./deleterecords/)(TtfNameTable::PlatformId, uint16_t) | Belirtilen platformla ilgili tüm kayıtları siler. |
| [DeleteRecords](./deleterecords/)(TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId, uint16_t) | Belirtilen parametrelere ilişkin kayıt(ları) siler. |
| [DeleteRecordsByNameId](./deleterecordsbynameid/)(TtfNameTable::NameId) | Geçilen nameId parametresiyle ilgili tüm kayıtları siler. |
| static [get_Tag](./get_tag/)() | Tablo etiketini alır. |
| [GetAllNameRecords](./getallnamerecords/)() | Tablodan tüm [NameRecord](./namerecord/) yapılarını döndürür. |
| [GetMultiLanguageNameById](./getmultilanguagenamebyid/)(TtfNameTable::NameId) | nameId ile bir adı döndürür. |
| [GetMultiLanguageNameById](./getmultilanguagenamebyid/)(TtfNameTable::NameId, TtfNameTable::PlatformId) | Geçilen platform tanımlayıcısını kullanarak nameId ile bir adı döndürür. |
| [GetMultiLanguageNameById](./getmultilanguagenamebyid/)(TtfNameTable::NameId, TtfNameTable::PlatformId, uint16_t) | Bir adı, [MultiLanguageString](../../aspose.font/multilanguagestring/) tipinde bir nesne olarak döndürür. Metot, verilen nameId, platformId ve platformSpecificId parametreleriyle aynı olan tüm [NameRecord](./namerecord/) yapılarını toplar ve ardından bu yapı listesine dayanarak sonuç nesnesini oluşturur. |
| [GetNameById](./getnamebyid/)(TtfNameTable::NameId) | nameId bulunursa bir adı döndürür, aksi takdirde null döndürür. |
| [GetNameRecordsByNameId](./getnamerecordsbynameid/)(TtfNameTable::NameId) | Geçilen *nameId* değerine eşit [NameId](./nameid/) alanına sahip tüm [NameRecord](./namerecord/) yapılarını döndürür. Kayıt bulunamazsa boş bir dizi döndürülür. |
| [UpdateName](./updatename/)(TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId, uint16_t, const System::String\&) | Belirtilen platform (platformId ve platformSpecificId birleşimi), kategori (nameId) ve dil (languageId) ile ilgili kayıt(larda) adı günceller. |
| [UpdateNamesByNameId](./updatenamesbynameid/)(TtfNameTable::NameId, const System::String\&) | Parametre nameId ile belirtilen mantıksal dize kategorisiyle ilgili tüm kayıtları seçer ve bu kayıtlardaki name alanını (dize verisi) günceller. Platform (platformID, Platform-specific encoding ID) ve dil (Language ID) ile ilgili alanlar bu yöntem tarafından etkilenmez. Yalnızca ad dize verisi yeni bir adla değiştirilir. Bu yöntemi dikkatli kullanın; çünkü nameId ile ilişkili tüm platform ve dillerdeki orijinal adları değiştirir. Orijinal adların farklı değerleri olduğu durumlarda çakışmalara yol açabilir, çünkü değiştirme işlemi bu değerlerin tümünü tek bir yeni değerle değiştirir. Ve bu yeni değer bazı platform ve dillerle mantıksal tutarsızlık gösterebilir. Bu yöntem, orijinal adın tüm platform ve diller için tek bir temsiline sahip olduğu durumlarda faydalıdır; örneğin, ad dize verisi İngilizce olduğunda. |
## Ayrıca Bakınız

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
