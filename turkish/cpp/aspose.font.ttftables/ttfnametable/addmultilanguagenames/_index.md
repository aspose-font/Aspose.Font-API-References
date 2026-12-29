---
title: "Aspose::Font::TtfTables::TtfNameTable::AddMultiLanguageNames metodu"
linktitle: "AddMultiLanguageNames"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::TtfTables::TtfNameTable::AddMultiLanguageNames metodu. Geçilen mlNames nesnesinden tüm çok dilli dizeleri çıkarır ve çıkarılan her dize için, geçirilen platformId, platformSpecificId ve nameId parametreleri kullanılarak karşılık gelen NameRecord yapısını oluşturur. languageID alanının değeri mlNames nesnesinden alınır. Yeni oluşturulan kayıt tabloya eklenir. platformID, platformSpecificID, nameID ve languageId alanlarıyla aynı olan bir kayıt bulunursa, yeni oluşturulan kayıt eklenmez ve yalnızca dize verisi mevcut kayıt için güncellenir. C++'ta."
type: docs
weight: 200
url: /tr/cpp/aspose.font.ttftables/ttfnametable/addmultilanguagenames/
---
## TtfNameTable::AddMultiLanguageNames method


Geçilen *mlNames* nesnesinden tüm çok dilli dizeleri çıkarır ve çıkarılan her dize için, geçirilen *platformId*, *platformSpecificId* ve *nameId* parametreleri kullanılarak karşılık gelen [NameRecord](../namerecord/) yapısını oluşturur. languageID alanının değeri *mlNames* nesnesinden alınır. Yeni oluşturulan kayıt tabloya eklenir. platformID, platformSpecificID, nameID ve languageId alanlarıyla aynı olan bir kayıt bulunursa, yeni oluşturulan kayıt eklenmez ve yalnızca dize verisi mevcut kayıt için güncellenir.

```cpp
void Aspose::Font::TtfTables::TtfNameTable::AddMultiLanguageNames(const System::SharedPtr<MultiLanguageString> &mlNames, TtfNameTable::PlatformId platformId, uint16_t platformSpecificId, TtfNameTable::NameId nameId)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| mlNames | const System::SharedPtr\<MultiLanguageString\>\& | Çok dilli dize |
| platformId | TtfNameTable::PlatformId | Platform tanımlayıcısı |
| platformSpecificId | uint16_t | Platforma özgü kodlama tanımlayıcısı |
| nameId | TtfNameTable::NameId | Ad tanımlayıcısı, mantıksal dize kategorisi, [NameId](../nameid/) sayımıyla belirtilir |

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* Enum [PlatformId](../platformid/)
* Enum [NameId](../nameid/)
* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
