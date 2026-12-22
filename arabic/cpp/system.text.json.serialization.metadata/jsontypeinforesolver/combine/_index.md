---
title: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine طريقة"
linktitle: "Combine"
second_title: "Aspose.Font لـ C++"
description: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine طريقة. تُرجع محللًا مركبًا فارغًا في C++."
type: docs
weight: 100
url: /ar/cpp/system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine() method


يرجع محللًا مركبًا فارغًا.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### ReturnValue

محلل يُعيد دائمًا لا توجد بيانات وصفية.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\&) method


يجمع المحللات المحددة في محلل واحد.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| محللات | const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\& | المحللات المراد دمجها. |

### ReturnValue

محلل يستعلم عن المحللات المحددة بالترتيب.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
