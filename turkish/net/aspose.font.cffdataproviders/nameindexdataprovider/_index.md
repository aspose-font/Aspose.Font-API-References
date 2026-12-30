---
title: "Sınıf NameIndexDataProvider"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.CffDataProviders.NameIndexDataProvider sınıfı. CFF Name INDEX yapısına erişim işlevselliğini bildirir"
type: docs
weight: 90
url: /tr/net/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class

CFF Name INDEX yapısına erişim işlevselliğini bildirir.

```csharp
public abstract class NameIndexDataProvider : ICffIndexDataProvider
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| abstract [Count](../../aspose.font.cffdataproviders/nameindexdataprovider/count/) { get; } | CFF INDEX yapısındaki nesne sayısı. |
| abstract [Item](../../aspose.font.cffdataproviders/nameindexdataprovider/item/) { get; set; } | Belirtilen indeksteki font adını alır/ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| abstract [AddName](../../aspose.font.cffdataproviders/nameindexdataprovider/addname/)(string) | Name INDEX yapısına bir font adı ekler. CFF spesifikasyonuna göre CFF Name INDEX yapısındaki her font adının Top DICT indeksinde karşılık gelen bir DICT yapısına sahip olması gerektiğinden bu yöntemi dikkatle kullanın. |
| abstract [GetName](../../aspose.font.cffdataproviders/nameindexdataprovider/getname/)(int) | Belirtilen indeksteki font adını alır. |
| abstract [GetRawBytes](../../aspose.font.cffdataproviders/nameindexdataprovider/getrawbytes/)() | CFF INDEX yapısının tüm baytlarını alır. |
| abstract [RemoveName](../../aspose.font.cffdataproviders/nameindexdataprovider/removename/)(int) | Belirtilen indeksteki adı kaldırır. CFF spesifikasyonuna göre CFF Name INDEX yapısındaki her font adının Top DICT indeksinde karşılık gelen bir DICT yapısına sahip olması gerektiğinden bu yöntemi dikkatle kullanın. |
| abstract [SetName](../../aspose.font.cffdataproviders/nameindexdataprovider/setname/)(string, int) | Belirtilen indeksteki font adını ayarlar. |

### Ayrıca Bakınız

* interface [ICffIndexDataProvider](../icffindexdataprovider/)
* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


