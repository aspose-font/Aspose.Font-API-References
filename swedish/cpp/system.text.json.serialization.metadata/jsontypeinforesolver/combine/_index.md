---
title: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine metod"
linktitle: "Combine"
second_title: "Aspose.Font för C++"
description: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine metod. Returnerar en tom kombinerad resolver i C++."
type: docs
weight: 100
url: /sv/cpp/system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine() method


Returnerar en tom kombinerad resolver.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### ReturnValue

En resolver som alltid returnerar ingen metadata.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\&) method


Kombinerar de angivna resolvern till en enda.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| resolvers | const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\& | Resolverna att kombinera. |

### ReturnValue

En resolver som frågar de angivna resolvers i ordning.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
