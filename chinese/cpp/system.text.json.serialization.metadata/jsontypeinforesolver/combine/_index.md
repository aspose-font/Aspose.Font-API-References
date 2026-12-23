---
title: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine 方法"
linktitle: "Combine"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine 方法。返回在 C++ 中的空组合解析器。"
type: docs
weight: 100
url: /zh/cpp/system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine() method


返回一个空的组合解析器。

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### ReturnValue

一个始终返回无元数据的解析器。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\&) method


将指定的解析器组合为一个。

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 解析器 | const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\& | 要组合的解析器。 |

### ReturnValue

按顺序查询指定解析器的解析器。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
