---
title: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine метод"
linktitle: "Combine"
second_title: "Aspose.Font для C++"
description: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine метод. Возвращает пустой комбинированный резолвер в C++."
type: docs
weight: 100
url: /ru/cpp/system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine() method


Возвращает пустой объединённый резолвер.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### ReturnValue

Резолвер, который всегда возвращает отсутствие метаданных.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\&) method


Объединяет указанные резолверы в один.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| резолверы | const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\& | Резолверы для комбинирования. |

### ReturnValue

Резолвер, который запрашивает указанные резолверы по порядку.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
