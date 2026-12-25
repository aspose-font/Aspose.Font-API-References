---
title: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine metodo"
linktitle: "Combine"
second_title: "Aspose.Font per C++"
description: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine metodo. Restituisce un risolutore combinato vuoto in C++."
type: docs
weight: 100
url: /it/cpp/system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine() method


Restituisce un resolver combinato vuoto.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### ReturnValue

Un risolutore che restituisce sempre nessun metadato.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\&) method


Combina i resolver specificati in uno unico.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| risolutori | const System::ArrayPtr\\<System::SharedPtr\\<IJsonTypeInfoResolver\\>\\>\\& | I risolutori da combinare. |

### ReturnValue

Un risolutore che interroga i risolutori specificati in ordine.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
