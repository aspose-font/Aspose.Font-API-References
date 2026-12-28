---
title: "Aspose::Font::CffDataProviders::NameIndexDataProvider sınıfı"
linktitle: "NameIndexDataProvider"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::CffDataProviders::NameIndexDataProvider sınıfı. C++'ta CFF Name INDEX yapısına erişim işlevselliğini bildirir."
type: docs
weight: 500
url: /tr/cpp/aspose.font.cffdataproviders/nameindexdataprovider/
---
## NameIndexDataProvider class


CFF Name INDEX yapısına erişim işlevselliğini bildirir.

```cpp
class NameIndexDataProvider : public Aspose::Font::CffDataProviders::ICffIndexDataProvider
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [AddName](./addname/)(const System::String\&) | Bir font adını Name INDEX yapısına ekler. Bu yöntemi dikkatli kullanın; çünkü CFF Name INDEX yapısındaki her font adı, CFF spesifikasyonuna göre Top DICT indeksinde karşılık gelen bir DICT yapısına sahip olmalıdır. |
| virtual [get_Count](./get_count/)() | CFF INDEX yapısındaki nesne sayısı. |
| virtual [GetName](./getname/)(int32_t) | Belirtilen indeksteki yazı tipinin adını alır. |
| virtual [GetRawBytes](./getrawbytes/)() | CFF INDEX yapısının tüm baytlarını alır. |
| virtual [idx_get](./idx_get/)(int32_t) | Belirtilen indeksteki yazı tipi adını alır/ayar. |
| virtual [idx_set](./idx_set/)(int32_t, System::String) | Belirtilen indeksteki yazı tipi adını alır/ayar. |
| virtual [RemoveName](./removename/)(int32_t) | Belirtilen indeksteki adı kaldırır. CFF spesifikasyonuna göre CFF Name INDEX yapısındaki her yazı tipi adının Top DICT indeksindeki karşılık gelen DICT yapısına sahip olması gerektiğinden, bu yöntemi dikkatli kullanın. |
| virtual [SetName](./setname/)(const System::String\&, int32_t) | Belirtilen indeksteki yazı tipi adını ayarlar. |
## Ayrıca Bakınız

* Class [ICffIndexDataProvider](../icffindexdataprovider/)
* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
