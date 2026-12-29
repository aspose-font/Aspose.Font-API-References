---
title: "TtfNameTable.AddName"
second_title: "Aspose.Font for .NET API Referansı"
description: "TtfNameTable yöntemi. Tabloya bir giriş ekler. Eklenecek dize veri kategorisi name parametresiyle belirtilir"
type: docs
weight: 20
url: /tr/net/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable.AddName method

Tabloya bir giriş ekler. Eklenecek dize veri kategorisi *name* parametresiyle belirtilir.

```csharp
public void AddName(NameId nameId, PlatformId platformId, int platformSpecificId, int languageId, 
    string name)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | NameId | İsim tanımlayıcısı, mantıksal dize kategorisi, [`NameId`](../../ttfnametable.nameid/) enumarasyonu ile belirtilir |
| platformId | PlatformId | Platform tanımlayıcısı |
| platformSpecificId | Int32 | Platforma özgü kodlama tanımlayıcısı. Lütfen aşağıdaki enumarasyonlardan birinin değerini kullanın - [`UnicodePlatformSpecificId`](../../ttfnametable.unicodeplatformspecificid/), [`MacPlatformSpecificId`](../../ttfnametable.macplatformspecificid/), [`MSPlatformSpecificId`](../../ttfnametable.msplatformspecificid/). Hangi enumarasyonun kullanılacağı bağlam tarafından tanımlanır (*platformId* parametresi). |
| languageId | Int32 | Dil tanımlayıcısı. Lütfen bağlama bağlı olarak [`MSLanguageId`](../../ttfnametable.mslanguageid/) veya [`MacLanguageId`](../../ttfnametable.maclanguageid/) enumarasyonlarından bir değer kullanın, *platformId* parametresi tarafından tanımlanır. |
| name | Dize | Gerçek dize verisi |

### Ayrıca Bakınız

* enum [NameId](../../ttfnametable.nameid/)
* enum [PlatformId](../../ttfnametable.platformid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


