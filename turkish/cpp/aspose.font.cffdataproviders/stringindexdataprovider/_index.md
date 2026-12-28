---
title: "Aspose::Font::CffDataProviders::StringIndexDataProvider class"
linktitle: "StringIndexDataProvider"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::CffDataProviders::StringIndexDataProvider sınıfı. C++'ta CFF String INDEX yapısına erişim işlevselliğini bildirir."
type: docs
weight: 700
url: /tr/cpp/aspose.font.cffdataproviders/stringindexdataprovider/
---
## StringIndexDataProvider class


CFF String INDEX yapısına erişim işlevselliğini bildirir.

```cpp
class StringIndexDataProvider : public Aspose::Font::CffDataProviders::ICffIndexDataProvider
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [AddString](./addstring/)(const System::String\&) | CFF String INDEX yapısına bir dize ekler. |
| virtual [get_Count](./get_count/)() | CFF INDEX yapısındaki nesne sayısı. |
| virtual [GetRawBytes](./getrawbytes/)() | CFF INDEX yapısının tüm baytlarını alır. |
| virtual [GetString](./getstring/)(int32_t) | CFF String INDEX yapısından belirtilen indeksteki dizeyi alır. |
| virtual [idx_get](./idx_get/)(int32_t) | Belirtilen indeksteki dizeyi alır/ayar. |
| virtual [idx_set](./idx_set/)(int32_t, System::String) | Belirtilen indeksteki dizeyi alır/ayar. |
| virtual [RemoveString](./removestring/)(int32_t) | Belirtilen indeksteki dizeyi CFF String Index yapısından kaldırır. |
| virtual [SetString](./setstring/)(const System::String\&, int32_t) | Belirtilen indeksteki dizeyi CFF String Index yapısına ayarlar. |
## Ayrıca Bakınız

* Class [ICffIndexDataProvider](../icffindexdataprovider/)
* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
