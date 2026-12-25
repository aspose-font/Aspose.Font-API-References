---
title: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine méthode"
linktitle: "Combine"
second_title: "Aspose.Font pour C++"
description: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine méthode. Retourne un résolveur combiné vide en C++."
type: docs
weight: 100
url: /fr/cpp/system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine() method


Renvoie un résolveur combiné vide.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### ReturnValue

Un résolveur qui ne renvoie jamais de métadonnées.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\&) method


Combine les résolveurs spécifiés en un seul.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| résolveurs | const System::ArrayPtr\\<System::SharedPtr\\<IJsonTypeInfoResolver\\>\\>\\& | Les résolveurs à combiner. |

### ReturnValue

Un résolveur qui interroge les résolveurs spécifiés dans l’ordre.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
