---
title: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine método"
linktitle: "Combine"
second_title: "Aspose.Font para C++"
description: "System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine método. Devuelve un resolvedor combinado vacío en C++."
type: docs
weight: 100
url: /es/cpp/system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine() method


Devuelve un resolutor combinado vacío.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### ReturnValue

Un resolvedor que siempre devuelve sin metadatos.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\&) method


Combina los resolutores especificados en uno único.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| resolvedores | const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>\& | Los resolvedores a combinar. |

### ReturnValue

Un resolvedor que consulta los resolvedores especificados en orden.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
