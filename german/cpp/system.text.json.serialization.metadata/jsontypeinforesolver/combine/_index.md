---
title: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine Methode"
linktitle: "Combine"
second_title: "Aspose.Font für C++"
description: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine Methode. Gibt einen leeren kombinierten Resolver in C++ zurück."
type: docs
weight: 100
url: /de/cpp/system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine() method


Gibt einen leeren kombinierten Resolver zurück.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### ReturnValue

Ein Resolver, der immer keine Metadaten zurückgibt.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\&) method


Kombiniert die angegebenen Resolver zu einem einzigen.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Resolver | const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\& | Die Resolver zum Kombinieren. |

### ReturnValue

Ein Resolver, der die angegebenen Resolver in Reihenfolge abfragt.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
