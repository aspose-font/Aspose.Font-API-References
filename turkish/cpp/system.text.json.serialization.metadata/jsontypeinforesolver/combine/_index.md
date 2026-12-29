---
title: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine yöntemi"
linktitle: "Combine"
second_title: "Aspose.Font C++ için"
description: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine yöntemi. C++'ta boş birleştirilmiş çözücü döndürür."
type: docs
weight: 100
url: /tr/cpp/system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine() method


Boş birleştirilmiş bir çözücü döndürür.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### ReturnValue

Her zaman meta veri döndürmeyen bir çözücü.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\&) method


Belirtilen çözücüleri tek bir çözücüde birleştirir.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| çözücüler | const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\& | Birleştirilecek çözücüler. |

### ReturnValue

Belirtilen çözücüleri sırayla sorgulayan bir çözücü.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
