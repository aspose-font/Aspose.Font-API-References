---
title: "Sınıf StringIndexDataProvider"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.CffDataProviders.StringIndexDataProvider class. CFF String INDEX yapısına erişim işlevselliğini bildirir."
type: docs
weight: 110
url: /tr/net/aspose.font.cffdataproviders/stringindexdataprovider/
---
## StringIndexDataProvider class

CFF String INDEX yapısına erişim işlevselliğini bildirir.

```csharp
public abstract class StringIndexDataProvider : ICffIndexDataProvider
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| abstract [Count](../../aspose.font.cffdataproviders/stringindexdataprovider/count/) { get; } | CFF INDEX yapısındaki nesne sayısı. |
| abstract [Item](../../aspose.font.cffdataproviders/stringindexdataprovider/item/) { get; set; } | Belirtilen indeksdeki dizeyi alır/ayar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| abstract [AddString](../../aspose.font.cffdataproviders/stringindexdataprovider/addstring/)(string) | CFF String INDEX yapısına dize ekler. |
| abstract [GetRawBytes](../../aspose.font.cffdataproviders/stringindexdataprovider/getrawbytes/)() | CFF INDEX yapısının tüm baytlarını alır. |
| abstract [GetString](../../aspose.font.cffdataproviders/stringindexdataprovider/getstring/)(int) | CFF String INDEX yapısından belirtilen indeksdeki dizeyi alır. |
| abstract [RemoveString](../../aspose.font.cffdataproviders/stringindexdataprovider/removestring/)(int) | Belirtilen indeksde CFF String Index yapısından dizeyi kaldırır. |
| abstract [SetString](../../aspose.font.cffdataproviders/stringindexdataprovider/setstring/)(string, int) | Belirtilen indeksde CFF String Index yapısına dizeyi ayarlar. |

### Ayrıca Bakınız

* interface [ICffIndexDataProvider](../icffindexdataprovider/)
* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


