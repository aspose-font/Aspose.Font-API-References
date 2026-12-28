---
title: "TtfNameTable.UpdateName"
second_title: "Aspose.Font for .NET API Referansı"
description: "TtfNameTable yöntemi. Belirtilen platformId ve platformSpecificId kombinasyonu, kategori nameId ve dil languageId ile ilişkili kayıtlardaki adı günceller."
type: docs
weight: 90
url: /tr/net/aspose.font.ttftables/ttfnametable/updatename/
---
## TtfNameTable.UpdateName method

Belirtilen platform (platformId ve platformSpecificId kombinasyonu), kategori (nameId) ve dil (languageId) ile ilgili kayıt(larda) adı günceller.

```csharp
public void UpdateName(PlatformId platformId, ushort platformSpecificId, NameId nameId, 
    ushort languageId, string newName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| platformId | PlatformId | Platform tanımlayıcısı |
| platformSpecificId | UInt16 | Platforma özgü kodlama tanımlayıcısı |
| nameId | NameId | İsim tanımlayıcısı, mantıksal dize kategorisi, [`NameId`](../../ttfnametable.nameid/) enumarasyonu ile belirtilir |
| languageId | UInt16 | Dil tanımlayıcısı |
| newName | Dize | Yeni ad veya yeni dize verisi |

### Ayrıca Bakınız

* enum [PlatformId](../../ttfnametable.platformid/)
* enum [NameId](../../ttfnametable.nameid/)
* class [TtfNameTable](../)
* namespace [Aspose.Font.TtfTables](../../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../../)


