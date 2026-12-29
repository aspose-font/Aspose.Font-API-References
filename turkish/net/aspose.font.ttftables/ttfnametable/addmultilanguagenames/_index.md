---
title: "TtfNameTable.AddMultiLanguageNames"
second_title: "Aspose.Font for .NET API Referansı"
description: "TtfNameTable yöntemi. Geçilen mlNames nesnesinden tüm çok dilli dizeleri çıkarır ve geçilen platformId, platformSpecificId ve nameId parametreleri kullanılarak çıkarılan her dize için ilgili NameRecord yapısını oluşturur. languageID alanının değeri mlNames nesnesinden alınır. Yeni oluşturulan kayıt tabloya eklenir. platformID, platformSpecificID, nameID ve langugeId alanlarıyla aynı olan bir kayıt bulunursa, yeni oluşturulan kayıt eklenmez ve yalnızca dize verisi mevcut kayıtta güncellenir."
type: docs
weight: 10
url: /tr/net/aspose.font.ttftables/ttfnametable/addmultilanguagenames/
---
## TtfNameTable.AddMultiLanguageNames method

Geçilen *mlNames* nesnesinden tüm çok dilli dizeleri çıkarır ve çıkarılan her dize için, verilen *platformId*, *platformSpecificId* ve *nameId* parametrelerini kullanarak karşılık gelen NameRecord yapısını oluşturur. languageID alanının değeri *mlNames* nesnesinden çıkarılır. Yeni oluşturulan kayıt tabloya eklenir. platformID, platformSpecificID, nameID ve, langugeId alanlarıyla aynı olan bir kayıt bulunursa, yeni oluşturulan kayıt eklenmez ve yalnızca mevcut kaydın dize verisi güncellenir.

```csharp
public void AddMultiLanguageNames(MultiLanguageString mlNames, PlatformId platformId, 
    ushort platformSpecificId, NameId nameId)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| mlNames | MultiLanguageString | Çok dilli dize |
| platformId | PlatformId | Platform tanımlayıcısı |
| platformSpecificId | UInt16 | Platforma özgü kodlama tanımlayıcısı |
| nameId | NameId | İsim tanımlayıcısı, mantıksal dize kategorisi, [`NameId`](../../ttfnametable.nameid/) enumarasyonu ile belirtilir |

### Ayrıca Bakınız

* class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


